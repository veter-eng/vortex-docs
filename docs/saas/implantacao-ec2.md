# Implantação do Vortex Historian SaaS na EC2

Este guia é para a equipe da Veter que opera o Vortex Historian SaaS. Ele cobre a criação da instância, a
configuração e o deploy contínuo. A instalação na planta do cliente está em
[Instalação na planta](instalacao-planta.md).

O procedimento completo e sempre atualizado fica no `DEPLOY.md` do repositório `vortex_server`. Esta página resume o
caminho e as decisões.

## 1. Visão do deploy

```mermaid
flowchart LR
    DEV["Merge na main<br/>vortex_server ou vortex_server_api"] --> GHA["GitHub Actions<br/>deploy.yml"]
    GHA -->|"SSH"| EC2["EC2<br/>/opt/vortex"]
    EC2 --> PULL["git fetch + reset<br/>dos 3 repositórios"]
    PULL --> UP["docker compose<br/>-f docker-compose.yml<br/>-f docker-compose.saas.yml<br/>up -d --build"]
    TF["Terraform<br/>infra/"] --> AWS["S3, Athena, IAM"]
```

- Um push na `main` do `vortex_server` dispara o deploy. Um push na `main` do `vortex_server_api` também dispara o
  mesmo workflow. Um commit com `[skip ci]` na mensagem não dispara nada.
- O `vortex_io` ainda não dispara o deploy: uma mudança só nele espera o próximo deploy ou um disparo manual.
- O build das imagens acontece na própria instância; não há registry.
- `concurrency` impede dois deploys simultâneos; o segundo espera e implanta a `main` mais recente.
- Ao final, o workflow espera a interface web ficar saudável e falha se ela não subir em 120 s.

## 2. Instância

| Item | Valor |
|---|---|
| Região | us-east-2 (Ohio) |
| AMI | Ubuntu Server 24.04 LTS (x86_64), usuário `ubuntu` |
| Tipo | Mínimo `t3.large` (2 vCPU / 8 GB) para a stack completa; confortável `t3.xlarge` ou `m5.xlarge` |
| Disco | 50 GB gp3 ou mais |
| IP | Elastic IP, para que o endereço do broker, do OPC UA e da API não mude a cada parada |
| Role | Instance profile com acesso ao bucket do histórico e ao Athena, criado pelo Terraform |

Bootstrap, uma vez:

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER   # reabra a sessão SSH

sudo mkdir -p /opt/vortex && sudo chown $USER:$USER /opt/vortex
cd /opt/vortex
git clone https://github.com/veter-eng/vortex_server.git
git clone https://github.com/veter-eng/vortex_server_api.git
git clone https://github.com/veter-eng/vortex_io.git
```

O RabbitMQ roda no host, fora do Docker:

```bash
sudo apt-get install -y rabbitmq-server
```

O deploy cria ou atualiza o usuário de `RABBITMQ_USERNAME` a cada execução e aplica o listener TLS 5671.

## 3. Configuração

Não existe arquivo `.env` na instância. Cada `${NOME}` usado nos arquivos compose é um **secret** (valor sensível)
ou uma **variable** do repositório `vortex_server` no GitHub, com o mesmo nome. Se existirem os dois, o secret vence.
No deploy, o runner envia à EC2 só os nomes que o compose usa e os exporta na sessão SSH antes do `docker compose up`.

Se existir um `.env` em `vortex_server/` na instância, o deploy para com erro em vez de apagá-lo.

### Secrets do workflow

| Secret | Valor |
|---|---|
| `EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`, `EC2_PORT` | Acesso SSH à instância |
| `REPO_PAT` | Token com acesso de leitura aos repositórios privados |
| `LICENSE_JSON`, `LICENSE_MACHINE_ID` | Arquivos da licença em base64 |
| `RABBITMQ_TLS_CA_PEM`, `RABBITMQ_TLS_CERT_PEM`, `RABBITMQ_TLS_KEY_PEM` | CA, certificado e chave do listener AMQPS 5671 |

### Obrigatórias da aplicação

`POSTGRES_PASSWORD`, `INFLUXDB_PASSWORD`, `INFLUXDB_TOKEN`, `GRAFANA_ADMIN_PASSWORD`, `ENCRYPTION_KEY`, `JWT_KEY`,
`RABBITMQ_USERNAME`, `RABBITMQ_PASSWORD` e, no perfil SaaS, `POSTGRES_APP_USERNAME` e `POSTGRES_APP_PASSWORD` (papel
do banco sujeito à RLS).

### Principais variables do perfil SaaS

| Variable | Uso |
|---|---|
| `HTTP_PORT` | Porta da interface web no host (8080 na EC2) |
| `OPC_UA_ADVERTISED_HOST` | IP ou DNS público que o OPC UA anuncia |
| `INGEST_BROKER_PUBLIC_HOST` | Host do broker exibido no cartão Credencial do Collector |
| `INGEST_BROKER_TLS_SERVER_NAME` | Nome que o Shovel confere no certificado (padrão: `INGEST_BROKER_PUBLIC_HOST`) |
| `TIMESERIES_PER_TENANT_ISOLATION` | `true`: org e bucket do InfluxDB por tenant e login de leitura no convite |
| `DATABASE_TYPE` | `InfluxDB` ou `S3` |
| `S3_HISTORY_BUCKET`, `S3_HISTORY_TABLE_FORMAT`, `S3_HISTORY_ATHENA_WORKGROUP`, `S3_HISTORY_COMMIT_MINUTES` | Histórico no S3 (Iceberg ou Parquet) |
| `HISTORY_ENABLED`, `HISTORY_TENANT_WORKGROUP`, `HISTORY_TENANT_READ_ROLE_ARN`, `HISTORY_TENANT_RESULTS_LOCATION` | API de histórico pelo Athena, por tenant |

Os valores dos recursos AWS (bucket, workgroups, role) são as saídas do Terraform em `infra/`.

**Mudar um valor:** altere o secret ou a variable e rode o workflow (*Actions > Deploy to EC2 > Run workflow*). Não
rode `docker compose up` à mão na instância: a sessão SSH comum não tem as variáveis e o compose recriaria os
containers com os padrões. `docker compose restart` e reboot são seguros, porque cada container guarda o ambiente com
que foi criado.

## 4. Security Group

| Porta | Serviço | Regra |
|---|---|---|
| 22 | SSH | Só IPs da equipe |
| 5671 | RabbitMQ AMQPS (Shovel das plantas) | IPs públicos de saída das plantas, um por regra; regra manual |
| 4840 | OPC UA | Só IPs dos clientes OPC UA. O OPC UA está sem criptografia (`SecurityPolicy=None`) |
| 8080 | Interface web | Só HTTP; o TLS da interface ainda não está pronto |
| 5000 | API | Idem |
| 3002 | Grafana | Idem |
| 5672 / 15672 | RabbitMQ sem TLS / painel | Fechadas para a internet |
| 8082 / 8083 | Airflow / Spark | Fechadas; acesso por túnel SSH |

Ao liberar uma planta nova, acrescente o IP público de saída dela na regra da 5671. Se o IP da planta mudar, o Shovel
para (sem perda: a fila da planta acumula) até a regra ser atualizada.

## 5. Certificado do broker (porta 5671)

O deploy aplica o listener TLS com `scripts/deploy/rabbitmq_tls.sh` a partir dos três secrets `RABBITMQ_TLS_*`.

- Sem os três secrets, o passo não altera nada. Com só parte deles, chave que não é do certificado ou certificado não
  assinado pela CA, o deploy falha antes de escrever.
- O `/etc/rabbitmq/rabbitmq.conf` passa a ser gerido pelo deploy; edições manuais são sobrescritas.
- O RabbitMQ só reinicia quando a configuração ou um certificado muda (cerca de 10 s sem ingestão; Shovels e
  consumidores reconectam sozinhos).
- O deploy avisa quando o certificado vence em menos de 30 dias.
- A chave da CA nunca vai para o GitHub nem para a EC2.

Se o IP público da EC2 mudar, o certificado (emitido para o IP) precisa ser reemitido. O procedimento com `openssl`
está no `DEPLOY.md`, seção 4.

## 6. Licença

A aplicação não inicia sem licença válida. O workflow grava `license/license.json` e `license/machine-id` a partir dos
secrets. O compose monta o `machine-id` fixo em `/etc/machine-id`, então a licença não depende da instância e não
precisa ser reemitida ao recriar a EC2.

## 7. Onboarding de um cliente

1. Criar a organização e o primeiro administrador na interface, com um usuário Owner.
2. O administrador da organização cadastra coletores, gateways, equipamentos e tags e gera a credencial do Collector.
3. Liberar o IP de saída da planta na regra da porta 5671.
4. Entregar ao cliente o endereço da API, o `ca.crt` do broker e o `VortexCollector.exe`.
5. Seguir a [Instalação na planta](instalacao-planta.md).

## 8. Verificação e operação

```bash
docker compose ps                    # COMPOSE_FILE já aponta para os dois arquivos do perfil SaaS
docker compose logs -f vortex_server
```

| Verificação | Resultado esperado |
|---|---|
| `docker compose ps` | Serviços `running`/`healthy`, sem reinício em loop |
| Log do `vortex_server` | `Licença válida carregada`, sem `ERRO CRÍTICO` |
| Painel do RabbitMQ (por túnel SSH) | Vhost de cada tenant com a fila de cada coletor consumida |
| Interface web | Login e dados de cada organização visíveis só para ela |

Persistência: volumes Docker (`postgres_data`, `influxdb_data`, `grafana_data`, `historico_spool`,
`api_dataprotection_keys` e os do Vortex IO) sobre o EBS. Configure snapshots do EBS. O volume
`api_dataprotection_keys` guarda as chaves que protegem as senhas do Collector: sem ele, recriar o container torna
essas senhas ilegíveis.

Rollback: reverter o merge na `main` dispara um novo deploy com a versão anterior.
