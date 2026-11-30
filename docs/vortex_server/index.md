# Vortex Server

<div style="text-align: left;">
  <img src="../assets/vortex.png" alt="Vortex" width="100" height="100">
</div>

O Vortex Server é o núcleo orquestrador dos microsserviços da Plataforma Vortex. Este componente é responsável por gerenciar e coordenar toda a infraestrutura de coleta, processamento e armazenamento de dados industriais.

## 📋 Visão Geral

O Vortex Server atua como o maestro de uma orquestra, coordenando múltiplos coletores de dados e garantindo que todas as informações sejam processadas e armazenadas adequadamente nos bancos de dados apropriados.

### Principais Funcionalidades

- **Orquestração de Microsserviços**: Gerencia e coordena todos os componentes da plataforma
- **Descoberta Automática de Coletores**: Identifica e configura automaticamente os coletores disponíveis
- **Gerenciamento de Filas**: Processa mensagens dos coletores através do RabbitMQ
- **Persistência de Dados**: Armazena dados em InfluxDB (time series) e PostgreSQL (configurações)
- **Configuração Centralizada**: Gerencia configurações de toda a plataforma

### Arquitetura

O servidor utiliza uma arquitetura baseada em filas de mensagens, onde:

1. **Inicialização**: Verifica e inicializa as conexões com os bancos de dados
2. **Descoberta**: Busca coletores configurados no banco de dados
3. **Orquestração**: Inicia serviços de fila para cada coletor descoberto
4. **Processamento**: Processa continuamente as mensagens recebidas dos coletores

## 🛠️ Tecnologias Utilizadas

- **.NET 9**: Framework principal da aplicação
- **PostgreSQL**: Banco de dados para configurações
- **InfluxDB**: Banco de dados time series para dados coletados
- **RabbitMQ**: Broker de mensagens
- **Erlang**: Runtime necessário para o RabbitMQ
- **Grafana**: Observabilidade e dashboards para visualização de métricas
- **Docker**: Containerização da aplicação

## Instalação, operação e monitoramento

A instalação depende do perfil de implantação. Cada perfil tem sua própria aba nesta documentação:

- **[Vortex Historian Local](../local/instalacao.md)**: instalação completa no servidor Windows do cliente (single-tenant).
- **[Vortex Historian SaaS](../saas/implantacao-ec2.md)**: implantação da plataforma multi-tenant na EC2 e
  [instalação na planta do cliente](../saas/instalacao-planta.md).

A visão comparativa dos dois perfis está em [Arquitetura](../arquitetura/resumo.md).
