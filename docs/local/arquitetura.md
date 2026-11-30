# Arquitetura do Vortex Historian Local

No perfil local, toda a Plataforma Vortex roda em um servidor Windows dentro da planta do cliente. A instalação
atende a um único cliente (single-tenant) e não depende de internet nem de recursos de nuvem.

## Visão geral

```mermaid
flowchart LR
    subgraph planta["Rede industrial"]
        OPC["Servidor OPC DA/UA<br/>(PLCs e sensores)"]
        SCADA["SCADA / clientes OPC UA"]
    end

    subgraph host["Servidor do cliente (Windows)"]
        COL["VortexCollector.exe"]
        RMQ["RabbitMQ 4.0.9<br/>(serviço do Windows)"]

        subgraph docker["Docker Desktop"]
            SRV["vortex_server<br/>OPC UA :4840"]
            API["vortex_server_api<br/>:5000"]
            WEB["vortex_web_interface<br/>:80"]
            PG[("PostgreSQL<br/>configuração")]
            INF[("InfluxDB 2.7<br/>histórico")]
            GRA["Grafana :3002"]
            IO["Vortex IO<br/>Airflow, Spark, backend"]
        end
    end

    OPC -->|leitura| COL
    COL -->|"lê tags e coletores"| API
    COL -->|"publica leituras<br/>fila = nome do coletor"| RMQ
    RMQ -->|"host.docker.internal:5672"| SRV
    SRV --> INF
    SRV --> PG
    API --> PG
    WEB --> API
    GRA --> INF
    SRV -->|"valor atual e histórico (HDA)"| SCADA
```

## Fluxo do dado

1. O operador cadastra coletor, gateway, equipamento e tags na interface web. O cadastro fica no PostgreSQL.
2. O `VortexCollector.exe` faz login na API, lê as tags do seu coletor e passa a ler esses pontos no servidor OPC.
3. Cada leitura é publicada no RabbitMQ do servidor, no vhost `/`, na fila com o nome do coletor. A mensagem leva o
   valor e, quando o OPC informa, o timestamp e a qualidade de origem.
4. O `vortex_server` descobre periodicamente os coletores cadastrados e consome a fila de cada um.
5. Para cada leitura, o `vortex_server` grava o ponto no InfluxDB (bucket `vortex_data`, measurement
   `dados_rabbitmq`), calcula as tags calculadas que dependem dela e grava o resultado no mesmo lote.
6. O valor é espelhado no servidor OPC UA do `vortex_server` (`opc.tcp://<servidor>:4840`), de onde o SCADA lê o valor
   atual e o histórico.
7. A interface web e o Grafana consultam o histórico.

## Onde cada peça roda

| Peça | Onde | Por quê |
|---|---|---|
| `VortexCollector.exe` | Windows, fora do Docker | O OPC DA depende de COM/DCOM do Windows |
| RabbitMQ 4.0.9 e Erlang 27 | Windows, como serviço | Fica de pé mesmo com o Docker parado e segura as leituras na fila |
| `vortex_server`, API, interface, PostgreSQL, InfluxDB, Grafana | Docker | Instalação e atualização reproduzíveis por `docker compose` |
| Vortex IO (Airflow, Spark, `vortex-io-backend`, PostgreSQL e MySQL de dados) | Docker | Integrações e pipelines; sobem com o mesmo compose |

## Portas

| Porta | Serviço | Escuta em |
|---|---|---|
| 80 (`HTTP_PORT`) | Interface web | todas as interfaces |
| 5000 | API REST (`/swagger`) | todas as interfaces |
| 4840 | OPC UA do `vortex_server` | todas as interfaces |
| 3002 | Grafana | todas as interfaces |
| 8082 | Airflow | todas as interfaces |
| 8083 / 7077 | Spark (UI / master) | todas as interfaces |
| 8000 | Backend do Vortex IO | todas as interfaces |
| 5672 / 15672 | RabbitMQ (AMQP / painel) | host Windows |
| 5432 | PostgreSQL de configuração | só `127.0.0.1` |
| 8086 | InfluxDB | só `127.0.0.1` |
| 5433 / 5434 / 3306 | Bancos do Airflow e do Vortex IO | só `127.0.0.1` |

Libere no firewall do Windows apenas o que outros computadores da rede precisam acessar, normalmente 80 (interface),
4840 (SCADA) e 3002 (Grafana).

## Configuração do perfil

O `docker-compose.yml` do repositório `vortex_server`, sozinho, é a instalação local. Ele fixa:

- `Deployment__Mode=local`;
- multi-tenant, isolamento por tenant, credencial do Collector por tenant e acesso ao InfluxDB por tenant
  desligados, sem ler variável;
- `MULTITENANT_ENABLED=false` na interface, que mostra Vortex IO e Airflow no menu.

Se alguém tentar ligar um recurso do SaaS (por exemplo `DATABASE_TYPE=S3`), o `vortex_server` recusa a partida e
lista o motivo no log.

A configuração não usa arquivo `.env`: cada valor vem de uma variável de ambiente do Windows. O passo a passo está em
[Instalação local](instalacao.md).

## Dados persistidos

| Volume Docker | Conteúdo |
|---|---|
| `postgres_data` | Cadastros, usuários e configuração |
| `influxdb_data` | Histórico das tags |
| `grafana_data` | Dashboards e usuários do Grafana |
| `postgres_airflow_data`, `postgres_data_io`, `mysql_data_io` | Dados do Vortex IO |

As filas do RabbitMQ ficam na instalação do RabbitMQ no Windows, fora do Docker.
