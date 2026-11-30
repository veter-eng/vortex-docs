# Arquitetura do Vortex Historian SaaS

No perfil SaaS, a Veter opera a Plataforma Vortex na nuvem e atende vários clientes na mesma instalação
(multi-tenant). O cliente instala na planta só o que precisa para coletar e acessa a plataforma pela internet.

Cada cliente é uma **organização** (tenant). Os dados de uma organização ficam isolados das demais em todas as
camadas: broker, banco de configuração, histórico e OPC UA.

## Visão geral

```mermaid
flowchart LR
    subgraph planta["Planta do cliente (Windows)"]
        OPC["Servidor OPC DA/UA"]
        COL["VortexCollector.exe"]
        RMQP["RabbitMQ local<br/>+ plugin Shovel"]
    end

    subgraph aws["AWS us-east-2"]
        subgraph ec2["EC2 (Docker)"]
            RMQC["RabbitMQ<br/>AMQPS :5671<br/>vhost por tenant"]
            SRV["vortex_server<br/>OPC UA :4840"]
            API["vortex_server_api<br/>:5000"]
            WEB["vortex_web_interface<br/>:8080"]
            PG[("PostgreSQL<br/>RLS por tenant")]
            INF[("InfluxDB<br/>org por tenant")]
        end
        S3[("S3<br/>Iceberg por tenant")]
        ATH["Athena"]
    end

    USR["Usuários do cliente<br/>(navegador)"]

    OPC --> COL
    COL -->|"login, tags<br/>e coletores"| API
    COL -->|"fila = nome do coletor"| RMQP
    RMQP -->|"Shovel AMQPS (TLS)<br/>conexão de saída"| RMQC
    RMQC --> SRV
    SRV --> PG
    SRV --> INF
    SRV --> S3
    API --> PG
    API -->|"histórico do tenant"| ATH
    ATH --> S3
    USR --> WEB --> API
```

## Fluxo do dado

1. A Veter cria a organização do cliente e o primeiro administrador (TenantAdmin).
2. O TenantAdmin cadastra coletores, gateways, equipamentos e tags na interface web e gera a **credencial do
   Collector** (tela Organização, cartão Credencial do Collector). A API cria, no RabbitMQ da EC2, o vhost
   `vortex_tenant_<tenant>` e o usuário `collector_<tenant>`, com permissão só nesse vhost.
3. Na planta, o `VortexCollector.exe` faz login na API da plataforma, lê as tags do seu coletor e publica cada
   leitura no **RabbitMQ local da planta**, na fila com o nome do coletor.
4. Um **Shovel** no RabbitMQ da planta encaminha as mensagens dessa fila para a fila de mesmo nome no vhost do tenant,
   no RabbitMQ da EC2, por AMQPS (porta 5671, TLS). A conexão sai da planta; a planta não precisa abrir nenhuma porta
   de entrada.
5. O `vortex_server` consome a fila do coletor no vhost do tenant. O tenant é identificado pelo vhost, não pelo
   conteúdo da mensagem.
6. O `vortex_server` grava o ponto no histórico do tenant, calcula as tags calculadas do tenant e grava o resultado
   no mesmo lote.
7. Os usuários do cliente consultam o histórico pela interface e pela API, que só devolvem dados da organização do
   usuário logado.

### Por que um RabbitMQ na planta

O Collector v1 publica sem confirmação e não guarda leituras em disco. O RabbitMQ local é o buffer da planta: se a
internet cair, as leituras se acumulam na fila local e o Shovel as entrega quando a conexão voltar. O Shovel usa
`ack-mode=on-confirm`, então só retira a mensagem da planta depois que o broker da EC2 a confirma.

## Isolamento entre organizações

| Camada | Mecanismo |
|---|---|
| Ingestão | Vhost do RabbitMQ por tenant; o usuário `collector_<tenant>` só publica no próprio vhost |
| Banco de configuração | Row Level Security (RLS) no PostgreSQL. O `vortex_server` e a API acessam com um papel sem privilégio de dono (`POSTGRES_APP_USERNAME`), sujeito à RLS |
| Histórico no InfluxDB | Org e bucket por tenant (`tenant_<tenant>` / `vortex_data_<tenant>`), com retenção por plano |
| Histórico no S3 | Tabela Iceberg `pontos_<tenant>` por tenant, lida pelo Athena com uma role assumida com a tag de sessão do tenant |
| Interface web | Login com JWT que carrega o tenant; menus de Usuários, Organização e Agentes; Vortex IO e Airflow bloqueados, porque não separam organizações |
| OPC UA | Consulta restrita a um tenant por instância (`OPCUA_TENANT_ID`) |

## Destino do histórico

O SaaS aceita dois destinos, escolhidos pela variável `DATABASE_TYPE`:

| `DATABASE_TYPE` | Onde fica | Como é consultado |
|---|---|---|
| `InfluxDB` | InfluxDB da EC2, org e bucket por tenant | Interface, Grafana e acesso de leitura ao InfluxDB por usuário convidado |
| `S3` | Bucket S3 em Apache Iceberg (ou Parquet), tabela por tenant | API de histórico (`GET /api/history`) pelo Athena |

Com `S3`, o `vortex_server` guarda os pontos confirmados em um buffer em disco (volume `historico_spool`) e os envia ao
bucket em intervalos de alguns minutos. As credenciais da AWS vêm da role da instância EC2, nunca de chave em
variável. A infraestrutura de nuvem (bucket, Athena, IAM) é criada por Terraform, no diretório `infra/` do
`vortex_server`.

## Componentes na EC2

| Peça | Onde | Observação |
|---|---|---|
| RabbitMQ | Instalado no host Ubuntu, fora do Docker | Listener TLS 5671 aplicado pelo deploy; 5672 e 15672 ficam fechados para a internet |
| `vortex_server`, API, interface, PostgreSQL, InfluxDB, Grafana | Docker | Compose base somado ao `docker-compose.saas.yml` |
| Airflow, Spark e backend do Vortex IO | Docker | Sobem com o compose, mas ficam bloqueados na interface em multi-tenant |
| Bucket S3, Athena, IAM | AWS | Terraform em `infra/` |

## Configuração do perfil

O deploy sempre combina dois arquivos:

```bash
docker compose -f docker-compose.yml -f docker-compose.saas.yml up -d --build
```

O `docker-compose.saas.yml` soma ao perfil local só o que é do SaaS e fixa:

- `Deployment__Mode=saas`;
- multi-tenant ligado no `vortex_server` (`RabbitMQ__MultiTenantEnabled=true`), sem variável para desligar;
- papel com RLS obrigatório (`POSTGRES_APP_USERNAME` e `POSTGRES_APP_PASSWORD`); sem ele o compose falha;
- credencial do Collector por tenant na API (`IngestBroker__*`) e destino AMQPS entregue ao Collector;
- acesso ao InfluxDB por tenant, API de histórico pelo Athena e histórico em S3;
- `MULTITENANT_ENABLED=true` na interface.

Se a configuração não combinar com o modo SaaS, o `vortex_server` recusa a partida e lista todas as divergências.
A decisão está registrada no ADR 0007 do repositório `vortex_server`.

## Evolução prevista

- **Shovel automático**: o Collector v1 passará a buscar na API o destino do Shovel e a criar e reconciliar os
  Shovels no RabbitMQ local sozinho. Até lá, o Shovel é criado à mão na instalação da planta.
- **Agente v2** (`vortex_agent`): substitui o par Collector v1 + RabbitMQ local. O agente guarda as leituras em
  buffer próprio e publica direto no broker central por AMQPS com certificado de cliente (mTLS), com identidade por
  agente. Ainda não foi validado em planta real.
