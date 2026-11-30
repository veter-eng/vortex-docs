# Arquitetura da Plataforma Vortex

A Plataforma Vortex coleta dados de equipamentos industriais, guarda o histórico em um banco de séries temporais e
devolve esses dados ao chão de fábrica e aos sistemas de gestão (SCADA via OPC UA, interface web, Grafana e API).

A mesma base de código atende a dois perfis de implantação. Eles saem do mesmo repositório e da mesma imagem; o que
os separa é a configuração de implantação.

| | Local (servidor do cliente) | SaaS (nuvem da Veter) |
|---|---|---|
| Onde roda | Servidor Windows dentro da planta do cliente | Instância EC2 na AWS (região us-east-2), operada pela Veter |
| Clientes por instalação | Um só (single-tenant) | Vários, isolados entre si (multi-tenant) |
| Caminho do dado | Collector -> RabbitMQ do servidor -> `vortex_server` -> InfluxDB | Collector na planta -> RabbitMQ da planta -> Shovel AMQPS -> RabbitMQ da EC2 -> `vortex_server` -> InfluxDB por tenant ou S3 |
| Isolamento | Não se aplica | Vhost do RabbitMQ por tenant, RLS no PostgreSQL, org do InfluxDB ou tabela Iceberg por tenant |
| Como sobe | `docker compose up -d --build` | Workflow de deploy do GitHub a cada push na `main` |
| Infraestrutura de nuvem | Nenhuma | Terraform (bucket S3, Athena, IAM) |

Escolha a aba do perfil que você vai instalar:

- **[Vortex Historian Local](../local/arquitetura.md)**: o cliente hospeda tudo no próprio servidor, sem dependência de internet.
- **[Vortex Historian SaaS](../saas/arquitetura.md)**: o cliente instala só o coletor na planta e acessa a plataforma pela internet.

## Componentes comuns aos dois perfis

| Componente | Papel |
|---|---|
| **Vortex Collector** (`VortexCollector.exe`) | Lê as tags dos servidores OPC da planta e publica cada leitura no RabbitMQ |
| **RabbitMQ** | Fila entre o coletor e o servidor; segura os dados enquanto o servidor estiver indisponível |
| **`vortex_server`** | Consome as filas, grava o histórico, calcula as tags calculadas e publica os valores em OPC UA (porta 4840) |
| **`vortex_server_api`** | API REST de cadastro (coletores, gateways, equipamentos, tags, usuários, licença) |
| **`vortex_web_interface`** | Interface web do Historian (React), servida por nginx |
| **PostgreSQL** | Banco de configuração (cadastros e usuários) |
| **InfluxDB 2.7** | Banco de séries temporais com o histórico das tags |
| **Grafana** | Dashboards sobre o InfluxDB |
| **Vortex IO** (Airflow, Spark, backend) | Integrações e pipelines de dados; disponível só no perfil local |

## Modelo de cadastro

Os dados são organizados em uma hierarquia, cadastrada pela interface web ou pela API:

```mermaid
flowchart LR
    C[Coletor] --> G[Gateway] --> E[Equipamento] --> T[Tag]
    E --> TC[Tag calculada]
```

- **Coletor**: uma instância do Vortex Collector. O nome do coletor é o nome da fila no RabbitMQ.
- **Gateway**: o servidor OPC de onde o coletor lê.
- **Equipamento**: agrupamento lógico de tags (máquina, linha, painel).
- **Tag**: um ponto lido do equipamento.
- **Tag calculada**: expressão sobre outras tags, calculada pelo `vortex_server` no momento da ingestão.

## Garantias e limites

- O `vortex_server` confere na partida se a configuração combina com o perfil (`Deployment__Mode`). No perfil local
  ele recusa multi-tenant e histórico em S3; no SaaS ele exige multi-tenant e o papel do banco sujeito à RLS. Uma
  variável esquecida não troca o perfil sem aviso.
- A aplicação não inicia sem uma licença válida. A licença também limita o número de tags gravadas.
- O RabbitMQ é a proteção contra perda de dados entre o coletor e o servidor: enquanto o servidor estiver parado, as
  leituras ficam na fila.
