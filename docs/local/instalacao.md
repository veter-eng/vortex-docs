# Instalação do Vortex Historian Local

Este guia instala a Plataforma Vortex completa em um servidor Windows do cliente, no perfil local (single-tenant).
A arquitetura está descrita em [Arquitetura local](arquitetura.md).

!!! info "Resumo"

    1. Instalar Docker Desktop (com WSL 2), Erlang e RabbitMQ no Windows.
    2. Clonar os repositórios `vortex_server`, `vortex_server_api` e `vortex_io` lado a lado.
    3. Copiar a licença para `vortex_server/license/`.
    4. Definir as variáveis de ambiente obrigatórias.
    5. Subir a stack com `docker compose up -d --build`.
    6. Cadastrar coletor, gateway, equipamento e tags na interface.
    7. Configurar e iniciar o `VortexCollector.exe`.

## 1. Requisitos do servidor

| Item | Mínimo recomendado |
|---|---|
| Sistema operacional | Windows 10/11 Pro ou Windows Server com suporte a WSL 2 e virtualização habilitada na BIOS |
| CPU e memória | 4 vCPU e 16 GB de RAM para a stack completa (Vortex IO com Airflow e Spark é a parte mais pesada) |
| Disco | 50 GB livres, em SSD; o histórico do InfluxDB cresce com o número de tags e a frequência de leitura |
| Rede | Acesso ao servidor OPC da planta; acesso à internet só durante a instalação (imagens Docker e repositórios) |
| Conta | Administrador local para instalar Docker, RabbitMQ e o serviço |

## 2. Pré-requisitos no Windows

O script `setup-windows.ps1`, na raiz do repositório `vortex_server`, automatiza este passo e o 5 (Chocolatey, WSL 2,
Docker Desktop, RabbitMQ, usuário do RabbitMQ, conferência das variáveis e `docker compose up`). Ele exige PowerShell
como administrador. Os passos abaixo são o equivalente manual.

### 2.1 WSL 2 e Docker Desktop

```powershell
# PowerShell como administrador
wsl --install
wsl --set-default-version 2
```

Baixe e instale o [Docker Desktop](https://www.docker.com/products/docker-desktop/), marcando
"Use WSL 2 instead of Hyper-V". Reinicie o computador e confirme:

```powershell
docker version
docker compose version
```

### 2.2 Erlang e RabbitMQ

O RabbitMQ roda como serviço do Windows, fora do Docker. A versão usada é a **4.0.9**, que exige **Erlang/OTP 27**.

```powershell
# PowerShell como administrador, com Chocolatey instalado
choco install erlang
choco install rabbitmq --version=4.0.9
```

Ou instale manualmente o Erlang/OTP 27 (<https://www.erlang.org/downloads>) e depois o
`rabbitmq-server-4.0.9.exe` (<https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.0.9>).

Adicione a pasta `sbin` ao `PATH` do sistema
(`C:\Program Files\RabbitMQ Server\rabbitmq_server-4.0.9\sbin`), abra um novo terminal como administrador e
configure o broker:

```powershell
rabbitmqctl status

# Painel web em http://localhost:15672
rabbitmq-plugins enable rabbitmq_management

# Usuário que o vortex_server usa para consumir as filas
rabbitmqctl add_user vortex '<senha forte>'
rabbitmqctl set_user_tags vortex administrator
rabbitmqctl set_permissions -p / vortex ".*" ".*" ".*"
```

!!! warning "Senha do RabbitMQ"

    O `setup-windows.ps1` cria o usuário `vortex` com a senha padrão `vortex123`. Troque-a em toda instalação de
    cliente (`rabbitmqctl change_password vortex '<senha forte>'`) e use o mesmo valor em `RABBITMQ_PASSWORD`.
    O usuário `guest` só funciona a partir do próprio servidor; não o use para o coletor.

## 3. Obter o código

Os três repositórios precisam ficar **lado a lado na mesma pasta**, porque o compose do `vortex_server` constrói as
imagens da API, da interface e do Vortex IO a partir das pastas vizinhas.

```powershell
mkdir C:\Vortex
cd C:\Vortex
git clone https://github.com/veter-eng/vortex_server.git
git clone https://github.com/veter-eng/vortex_server_api.git
git clone https://github.com/veter-eng/vortex_io.git
```

Os repositórios são privados: use uma conta com acesso ou um token fornecido pela Veter.

```text
C:\Vortex\
├── vortex_server\       # compose, servidor e licença
├── vortex_server_api\   # API e interface web
└── vortex_io\           # Airflow, Spark e backend do Vortex IO
```

## 4. Licença

A aplicação **não inicia** sem uma licença válida. A Veter entrega dois arquivos, que vão para
`C:\Vortex\vortex_server\license\`:

| Arquivo | Conteúdo |
|---|---|
| `license.json` | Licença assinada, com validade e limite de tags |
| `machine-id` | Identificador de máquina para o qual a licença foi emitida |

O compose monta os dois arquivos somente leitura nos containers. Sem eles, o log do `vortex_server` mostra
`ERRO CRÍTICO` na validação da licença e o container encerra.

## 5. Variáveis de ambiente

A stack **não usa arquivo `.env`**. O `docker compose` lê cada valor das variáveis de ambiente do terminal em que
roda. No Windows, defina-as como variáveis de usuário, uma vez:

```powershell
[Environment]::SetEnvironmentVariable('POSTGRES_PASSWORD', '<valor>', 'User')
[Environment]::SetEnvironmentVariable('INFLUXDB_PASSWORD', '<valor>', 'User')
[Environment]::SetEnvironmentVariable('INFLUXDB_TOKEN', '<valor>', 'User')
[Environment]::SetEnvironmentVariable('GRAFANA_ADMIN_PASSWORD', '<valor>', 'User')
[Environment]::SetEnvironmentVariable('ENCRYPTION_KEY', '<valor>', 'User')
[Environment]::SetEnvironmentVariable('JWT_KEY', '<valor com 32 caracteres ou mais>', 'User')
[Environment]::SetEnvironmentVariable('RABBITMQ_USERNAME', 'vortex', 'User')
[Environment]::SetEnvironmentVariable('RABBITMQ_PASSWORD', '<senha do passo 2.2>', 'User')
[Environment]::SetEnvironmentVariable('SEED_ADMIN_PASSWORD', '<senha inicial do admin>', 'User')
```

### Obrigatórias

O compose falha com a mensagem `defina a variável de ambiente ...` se faltar alguma destas:

| Variável | Uso |
|---|---|
| `POSTGRES_PASSWORD` | Senha do PostgreSQL de configuração |
| `INFLUXDB_PASSWORD` | Senha do usuário administrador do InfluxDB |
| `INFLUXDB_TOKEN` | Token de administrador do InfluxDB, usado pelo `vortex_server` e pelo Grafana |
| `GRAFANA_ADMIN_PASSWORD` | Senha do `admin` do Grafana |
| `ENCRYPTION_KEY` | Chave de criptografia do backend do Vortex IO |
| `JWT_KEY` | Chave de assinatura dos tokens de login da API; mínimo de 32 caracteres |

### Recomendadas

| Variável | Padrão | Uso |
|---|---|---|
| `RABBITMQ_USERNAME` / `RABBITMQ_PASSWORD` | vazio | Usuário do RabbitMQ do Windows (passo 2.2). Sem eles, o servidor não consome as filas |
| `SEED_ADMIN_USERNAME` / `SEED_ADMIN_PASSWORD` | `admin` / `admin` | Usuário criado no primeiro acesso à interface. Troque a senha padrão |
| `HTTP_PORT` | `80` | Porta da interface web no servidor |
| `OPC_UA_ADVERTISED_HOST` | `vortex_server` | Nome ou IP que o OPC UA anuncia aos clientes. Defina com o nome ou IP do servidor na rede da planta para o SCADA reconectar |
| `INFLUXDB_ORG` / `INFLUXDB_BUCKET` | `vortex` / `vortex_data` | Organização e bucket do histórico |
| `CALCULATED_TAGS_ENABLED` | `true` | Liga o cálculo das tags calculadas |

A lista completa, comentada, está no arquivo `.env.example` do `vortex_server`. Ele é só referência: não o copie
para `.env`.

!!! note "Cuidados com as variáveis"

    - Só terminais e IDEs abertos **depois** de definir a variável a enxergam. Feche e reabra o PowerShell antes do
      `docker compose up`.
    - Mudou um valor? Recrie o container afetado (`docker compose up -d <serviço>`). Um container em execução
      mantém o valor com que foi criado.
    - Se existir um arquivo `.env` na pasta `vortex_server`, apague-o: o compose ainda o lê e ele completa em
      silêncio o que faltar no ambiente.
    - Variáveis de usuário ficam em texto puro no registro do Windows. Restrinja o acesso ao servidor.

Para conferir as obrigatórias sem subir nada, rode `bash setup.sh` no Git Bash ou o passo 7 do
`setup-windows.ps1`.

## 6. Subir a stack

```powershell
cd C:\Vortex\vortex_server
docker compose up -d --build
```

A primeira execução constrói as imagens e pode levar vários minutos. Acompanhe:

```powershell
docker compose ps
docker compose logs -f vortex_server
```

### Verificação

| Verificação | Resultado esperado |
|---|---|
| `docker compose ps` | Serviços `running`; `postgres`, `influxdb` e `vortex_server_api` como `healthy` |
| Log do `vortex_server` | `Licença válida carregada` e o endpoint OPC UA, sem `ERRO CRÍTICO` |
| <http://127.0.0.1/> | Tela de login da interface |
| <http://127.0.0.1:5000/swagger> | Documentação da API |
| <http://127.0.0.1:3002/> | Login do Grafana |
| <http://localhost:15672/> | Painel do RabbitMQ |

!!! tip "Use 127.0.0.1 no próprio servidor"

    No Windows, `http://localhost` pode tentar primeiro o IPv6 (`::1`) e deixar a interface lenta. Use
    `http://127.0.0.1` no próprio servidor ou o IP do servidor a partir de outra máquina.

Sem nenhum coletor cadastrado, o log do `vortex_server` repete que encontrou 0 coletores e o OPC UA fica vazio. Isso
é esperado em uma instalação nova.

## 7. Primeiro acesso e cadastro

1. Acesse a interface e entre com o usuário semente (`SEED_ADMIN_USERNAME`, padrão `admin`). Troque a senha.
2. Cadastre, nesta ordem:
    1. **Coletor**: dê um nome sem ambiguidade. Ele vira o nome da fila no RabbitMQ.
    2. **Gateway**: o servidor OPC que o coletor vai ler (IP e instância OPC).
    3. **Equipamento**: o agrupamento das tags.
    4. **Tags**: os pontos a ler.
    5. **Tags calculadas**, se houver.
3. Confira na barra superior o uso da licença (tags usadas / permitidas). Leituras de tags além do limite são
   descartadas.

## 8. Configurar o Vortex Collector

O `VortexCollector.exe` roda no Windows, fora do Docker, e não precisa de instalação do .NET. Copie-o para uma pasta
fixa (por exemplo `C:\Vortex\Collector\`) e abra-o. Preencha:

| Grupo | Campo | Valor no perfil local |
|---|---|---|
| API do vortex_server | URL | `http://127.0.0.1:5000` (ou o IP do servidor, se o coletor estiver em outra máquina) |
| | Usuário e senha | Um usuário da interface |
| RabbitMQ | Endereço e porta | `127.0.0.1` e `5672` |
| | Virtual host | `/` |
| | Usuário e senha | Usuário do RabbitMQ com permissão no vhost `/` (passo 2.2) |
| OPC DA | Servidor | Servidor OPC da planta |

1. Clique em **Testar conexões**: a API (login, tags e coletores) e o RabbitMQ devem aparecer como OK.
2. Clique em **Iniciar coleta**.

A configuração fica em `%AppData%\Vortex\Collector\settings.json`, com as senhas protegidas pelo DPAPI do usuário do
Windows. Outro usuário ou outra máquina precisa digitá-las de novo.

### Verificação ponta a ponta

| Onde | O que conferir |
|---|---|
| Painel do RabbitMQ, aba Queues | A fila com o nome do coletor existe, tem consumidor e não acumula mensagens |
| Log do `vortex_server` | O coletor é encontrado e as mensagens são processadas |
| Interface web ou Grafana | Os valores das tags aparecem com o horário da leitura |
| Cliente OPC UA (por exemplo UaExpert) em `opc.tcp://<servidor>:4840` | Os nós das tags aparecem com o valor atual |

## 9. Operação

### Atualizar a versão

```powershell
cd C:\Vortex
git -C vortex_server pull
git -C vortex_server_api pull
git -C vortex_io pull

cd C:\Vortex\vortex_server
docker compose up -d --build
```

O RabbitMQ segura as leituras na fila enquanto o `vortex_server` reinicia; o coletor não precisa ser parado.

### Backup

- PostgreSQL: `docker exec vortex_postgres pg_dump -U postgres vortex_server_config > config.sql`
- InfluxDB: `docker exec vortex_influxdb influx backup /tmp/backup -t <INFLUXDB_TOKEN>` e copie a pasta com
  `docker cp vortex_influxdb:/tmp/backup .`
- Guarde também os arquivos de `license/` e o valor das variáveis de ambiente em local seguro.

### Comandos úteis

```powershell
docker compose ps                       # estado dos serviços
docker compose logs --tail=100 vortex_server
docker compose restart vortex_server    # reinicia mantendo a configuração
docker stats --no-stream                # uso de CPU e memória
docker system df                        # espaço usado pelo Docker
```

!!! danger "Volumes"

    `docker compose down -v` e `docker volume prune` apagam os volumes, inclusive o histórico do InfluxDB e os
    cadastros do PostgreSQL. Não use esses comandos em uma instalação de cliente sem backup.

## 10. Solução de problemas

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `docker compose up` falha com `defina a variável de ambiente ...` | Variável obrigatória ausente ou terminal aberto antes de defini-la | Defina a variável (passo 5) e reabra o terminal |
| `vortex_server` reinicia em loop com erro de licença | `license.json` ou `machine-id` ausente, vencido ou de outra instalação | Confira os arquivos em `license/` e peça uma nova licença à Veter |
| `vortex_server` recusa subir citando `Deployment__Mode` | Variável de recurso do SaaS definida na máquina (por exemplo `DATABASE_TYPE=S3`) | Remova a variável; o perfil local usa InfluxDB |
| Fila do coletor acumula mensagens sem consumidor | RabbitMQ sem o usuário de `RABBITMQ_USERNAME`, senha errada ou serviço parado | `Get-Service RabbitMQ`, confira o usuário e recrie o `vortex_server` |
| Fila não aparece no RabbitMQ | Coletor não iniciado ou nome do coletor diferente do cadastro | Confira o coletor escolhido no `VortexCollector.exe` e o log dele |
| Valores de algumas tags não são gravados | Limite de tags da licença atingido | Confira o uso na barra superior da interface |
| Interface lenta em `http://localhost` | IPv6 `::1` no Windows | Use `http://127.0.0.1` |
| SCADA conecta no OPC UA, mas não reconecta | Endpoint anunciado com o nome do container | Defina `OPC_UA_ADVERTISED_HOST` com o nome ou IP do servidor e recrie o `vortex_server` |
