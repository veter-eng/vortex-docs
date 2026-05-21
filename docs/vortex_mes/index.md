# Vortex MES

<div style="text-align: left;">
  <img src="../assets/vortex.png" alt="Vortex" width="100" height="100">
</div>

O Vortex MES (Manufacturing Execution System) é o sistema de execução de manufatura da Plataforma Vortex. Ele conecta o chão de fábrica às camadas de gestão, registrando dados de produção em tempo real, calculando indicadores e integrando-se a fontes de dados industriais como OPC UA e OPC DA.

## 📋 Visão Geral

O Vortex MES atua como o ponto de convergência entre a coleta de dados industriais e a gestão da produção. Operators registram apontamentos, o sistema captura dados automaticamente de PLCs e sensores, e motores de fórmulas e condições calculam e consolidam as informações em tabelas estruturadas.

### Principais Funcionalidades

- **Gestão de Produção**: Tabelas de produção configuráveis com campos manuais, automáticos e calculados
- **Hierarquia ISA-95**: Organização da planta em Empresa → Site → Área → Célula de Processo → Unidade
- **Canvas Visual**: Editor visual de fluxos e modelos de dados com versionamento e publicação
- **Integrações Industriais**: OPC UA, OPC DA e conexões a bancos de dados externos (PostgreSQL, MySQL, Oracle)
- **Motor de Fórmulas**: Expressões e cálculos sobre campos da tabela de produção
- **Motor de Condições**: Regras de negócio e gatilhos condicionais
- **Motor de Sumarização**: Agregações (SUM, AVG, COUNT, MIN, MAX) sobre dados coletados
- **Controle de Acesso**: RBAC com usuários, perfis e permissões granulares por módulo
- **Armazenamento de Arquivos**: Integração com MinIO (S3-compatível) para upload e preview de arquivos

### Arquitetura

O Vortex MES segue uma arquitetura em camadas com separação clara de responsabilidades:

1. **API (FastAPI)**: Camada de apresentação com endpoints REST e documentação Swagger automática
2. **Services**: Lógica de negócio incluindo motores de cálculo, orquestração e agendamento
3. **Repositories**: Camada de acesso a dados abstraindo o SQLAlchemy
4. **Models**: Entidades do domínio mapeadas para o PostgreSQL
5. **Frontend (React)**: Interface web com editor de canvas, sidebar de navegação e modais de configuração

O **Production Scheduler** roda em background gerenciando gatilhos baseados em tempo e condição. O **Production Orchestrator** coordena o pipeline de captura → cálculo → persistência para cada tabela de produção.

## 🛠️ Tecnologias Utilizadas

- **FastAPI**: Framework web principal do backend (Python 3.12+)
- **SQLAlchemy**: ORM para acesso ao PostgreSQL
- **PostgreSQL 16**: Banco de dados relacional principal
- **MinIO**: Armazenamento de objetos S3-compatível para arquivos
- **React 18 + TypeScript**: Frontend com Redux Toolkit e Redux Saga
- **Vite**: Bundler do frontend
- **OPC UA (asyncua)**: Integração com dispositivos industriais modernos
- **OPC DA (OpenOPC)**: Integração com equipamentos legados Windows
- **Docker + Docker Compose**: Containerização e orquestração

## 🚀 Instalação e Configuração

### Pré-requisitos

- Docker Desktop instalado e em execução
- Rede Docker `vortex_network` criada (compartilhada com outros componentes da plataforma)

```bash
# Criar a rede compartilhada da plataforma (se ainda não existir)
docker network create vortex_network
```

### Obtenção do Projeto

```bash
# Clonar o repositório
gh repo clone <repositorio>

# Acessar o diretório
cd vortex-mes
```

### Configuração de Variáveis de Ambiente

As variáveis de ambiente são definidas diretamente no `docker-compose.yml`. Para personalizar, edite as seguintes seções:

**Backend:**

```env
DATABASE_URL=postgresql://vortex:vortex_secret@db:5432/vortex_mes
CORS_ORIGINS_STR=http://localhost:5173,http://127.0.0.1:5173,http://localhost:3000
MINIO_ENDPOINT=minio:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=vortex-files
MINIO_SECURE=false
```

**Frontend:**

```env
VITE_API_URL=http://localhost:8001
```

### Execução da Aplicação

```bash
# Construir e iniciar todos os serviços
docker-compose up -d

# Verificar status dos containers
docker-compose ps

# Acompanhar logs do backend
docker-compose logs -f backend

# Acompanhar logs do frontend
docker-compose logs -f frontend
```

### Portas e Acesso

Após a execução, os seguintes serviços estarão disponíveis:

| Serviço | Porta | URL de Acesso | Descrição |
|---------|-------|---------------|-----------|
| **Frontend** | 5173 | http://localhost:5173 | Interface web do MES |
| **Backend API** | 8001 | http://localhost:8001 | API REST |
| **Swagger UI** | 8001 | http://localhost:8001/docs | Documentação interativa |
| **MinIO Console** | 9001 | http://localhost:9001 | Gerenciamento de arquivos |
| **MinIO API** | 9000 | http://localhost:9000 | API S3 do MinIO |
| **PostgreSQL** | 5430 | localhost:5430 | Banco de dados |

### Verificação da Instalação

```bash
# Verificar saúde da API
curl http://localhost:8001/health

# Verificar status dos containers
docker-compose ps
```

**Indicadores de Sucesso:**

- ✅ `{"status": "healthy"}` retornado pelo endpoint de saúde
- ✅ Frontend acessível em http://localhost:5173
- ✅ Swagger UI acessível em http://localhost:8001/docs
- ✅ Todos os containers com status `Up`

### Estrutura do Docker Compose

O `docker-compose.yml` define quatro serviços:

- **db**: PostgreSQL 16 — banco de dados principal (porta 5430)
- **minio**: Armazenamento de objetos para uploads de arquivos (portas 9000 e 9001)
- **backend**: API FastAPI com hot-reload habilitado (porta 8001)
- **frontend**: Interface React servida pelo Vite (porta 5173)

## 👥 Usuários e Controle de Acesso

O Vortex MES utiliza RBAC (Role-Based Access Control) com três níveis:

- **Super Administrador**: Acesso total, incluindo exclusão permanente de registros
- **Administrador**: Gerenciamento de usuários, perfis e configurações
- **Viewer**: Acesso somente leitura às funcionalidades de canvas e produção

Na inicialização, o sistema cria automaticamente o perfil de Super Admin e sincroniza as permissões padrão do perfil Viewer.

### Endpoints de Autenticação (`/api/v1/auth`)

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `POST` | `/auth/login` | Autenticação com usuário e senha |
| `POST` | `/auth/refresh` | Renovar token de acesso |
| `POST` | `/auth/logout` | Encerrar sessão |

### Exemplo de Login

```bash
curl -X POST "http://localhost:8001/api/v1/auth/login" \
     -H "Content-Type: application/json" \
     -d '{"username": "admin", "password": "sua_senha"}'
```

**Resposta:**

```json
{
  "access_token": "eyJ...",
  "token_type": "bearer",
  "refresh_token": "eyJ..."
}
```

## 🏭 Hierarquia de Produção (ISA-95)

A hierarquia de produção segue o padrão ISA-95, organizando a planta em níveis aninhados:

```
Empresa (Enterprise)
└── Site (Planta / Unidade de Negócio)
    └── Área (Departamento / Setor)
        └── Célula de Processo (Linha / Seção)
            └── Unidade (Equipamento / Estação)
```

### Endpoints da Hierarquia (`/api/v1/production-hierarchy`)

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/production-hierarchy/tree` | Árvore completa da hierarquia |
| `GET` | `/production-hierarchy/enterprises` | Lista empresas |
| `POST` | `/production-hierarchy/enterprises` | Cria empresa |
| `PATCH` | `/production-hierarchy/enterprises/{id}` | Atualiza empresa |
| `DELETE` | `/production-hierarchy/enterprises/{id}` | Remove empresa |
| `GET` | `/production-hierarchy/sites` | Lista sites (filtro por `enterprise_id`) |
| `POST` | `/production-hierarchy/sites` | Cria site |
| `GET` | `/production-hierarchy/areas` | Lista áreas (filtro por `site_id`) |
| `POST` | `/production-hierarchy/areas` | Cria área |
| `GET` | `/production-hierarchy/process-cells` | Lista células (filtro por `area_id`) |
| `POST` | `/production-hierarchy/process-cells` | Cria célula de processo |
| `GET` | `/production-hierarchy/units` | Lista unidades (filtro por `process_cell_id`) |
| `POST` | `/production-hierarchy/units` | Cria unidade |

### Exemplo de Payload — Criar Empresa

```json
{
  "name": "Veter Manufacturing",
  "description": "Unidade principal de fabricação"
}
```

### Árvore Completa

```bash
curl -X GET "http://localhost:8001/api/v1/production-hierarchy/tree" \
     -H "Authorization: Bearer {token}"
```

**Resposta:**

```json
[
  {
    "id": 1,
    "name": "Veter Manufacturing",
    "sites": [
      {
        "id": 1,
        "name": "Planta São Paulo",
        "areas": [
          {
            "id": 1,
            "name": "Linha A",
            "process_cells": [
              {
                "id": 1,
                "name": "Célula de Solda",
                "units": [
                  { "id": 1, "name": "Robô 01" }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
]
```

## 📊 Tabelas de Produção

As tabelas de produção são o coração do Vortex MES. Cada tabela define um conjunto de campos que capturam dados de produção de múltiplas fontes.

### Tipos de Campo

| Tipo | Descrição |
|------|-----------|
| **Manual** | Preenchido pelo operador via interface |
| **Automático** | Capturado de fontes externas (OPC, banco de dados, arquivo) com função de sumarização |
| **Calculado** | Resultado de fórmula aplicada sobre outros campos |
| **Categoria** | Campo com lista de valores predefinidos |

### Endpoints das Tabelas (`/api/v1/production-tables`)

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/production-tables/` | Lista todas as tabelas |
| `POST` | `/production-tables/` | Cria nova tabela |
| `GET` | `/production-tables/{id}` | Busca tabela por ID |
| `PATCH` | `/production-tables/{id}` | Atualiza tabela |
| `DELETE` | `/production-tables/{id}` | Remove tabela (soft delete) |
| `POST` | `/production-tables/{id}/execute` | Executa consulta com paginação |
| `GET` | `/production-tables/{id}/execute/summarize` | Retorna linha sumarizada |
| `POST` | `/production-tables/{id}/fields` | Adiciona campo extra à tabela |
| `POST` | `/production-tables/{id}/campos/registro` | Registra apontamento manual |
| `GET` | `/production-tables/{id}/campos/registro/ultimo` | Último apontamento registrado |
| `POST` | `/production-tables/{id}/execute/captura` | Executa captura automática e persiste |
| `GET` | `/production-tables/{id}/execute/captura/ultima` | Última captura automática |
| `POST` | `/production-tables/{id}/integration-snapshot` | Recebe leituras de PLC/OPC e executa pipeline |

### Exemplo de Payload — Criar Tabela

```json
{
  "name": "Produção Linha A",
  "description": "Controle de produção da linha A",
  "unit_id": 1,
  "fields": [
    {
      "name": "quantidade_produzida",
      "label": "Quantidade Produzida",
      "field_type": "manual",
      "data_type": "integer"
    },
    {
      "name": "temperatura_media",
      "label": "Temperatura Média",
      "field_type": "automatic",
      "data_type": "float",
      "metadata": {
        "source": "opc_ua",
        "tag": "ns=2;i=1001",
        "summarization_function": "AVG"
      }
    },
    {
      "name": "eficiencia",
      "label": "Eficiência (%)",
      "field_type": "calculated",
      "data_type": "float",
      "metadata": {
        "formula": "quantidade_produzida / meta_diaria * 100"
      }
    }
  ]
}
```

### Funções de Sumarização Disponíveis

| Função | Descrição |
|--------|-----------|
| `SUM` | Soma de todos os valores |
| `AVG` | Média aritmética |
| `MIN` | Valor mínimo |
| `MAX` | Valor máximo |
| `COUNT` | Contagem de registros |
| `FIRST` | Primeiro valor do período |
| `LAST` | Último valor do período |
| `TOTAL` | Total acumulado |
| `MEDIAN` | Mediana dos valores |

### Registro de Apontamento Manual

```bash
curl -X POST "http://localhost:8001/api/v1/production-tables/1/campos/registro" \
     -H "Authorization: Bearer {token}" \
     -H "Content-Type: application/json" \
     -d '{
       "values": {
         "quantidade_produzida": 250,
         "observacao": "Turno manhã"
       }
     }'
```

### Integration Snapshot (Leituras de PLC)

O endpoint `/integration-snapshot` recebe leituras diretas de integrações externas (PLCs, OPC), mescla no contexto da orquestração e executa o pipeline completo (condição → campos calculados → persistência):

```bash
curl -X POST "http://localhost:8001/api/v1/production-tables/1/integration-snapshot" \
     -H "Authorization: Bearer {token}" \
     -H "Content-Type: application/json" \
     -d '{
       "values": {
         "temperatura_media": 75.3,
         "pressao": 2.1
       }
     }'
```

## 🎨 Canvas

O Canvas é o editor visual do Vortex MES. Permite criar representações visuais de fluxos de dados, esquemas de banco de dados e modelos de produção.

### Tipos de Nó

| Tipo | Descrição |
|------|-----------|
| **DatabaseNode** | Representa uma tabela ou fonte de dados |
| **TableNode** | Exibe dados tabulares no canvas |
| **LinkNode** | Conexão entre nós |
| **ShapeNode** | Formas geométricas para diagramação |
| **TextNode** | Blocos de texto e anotações |
| **NoteNode** | Notas e comentários no canvas |

### Versionamento

Cada canvas possui versionamento completo:

- **Rascunho**: Versão de trabalho em edição
- **Publicado**: Versão estável disponível para visualização
- **Histórico**: Registro de todas as versões anteriores

### Endpoints do Canvas (`/api/v1/canvas-versions`)

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/canvas-versions/` | Lista versões do canvas |
| `POST` | `/canvas-versions/` | Cria nova versão |
| `GET` | `/canvas-versions/{id}` | Busca versão por ID |
| `PATCH` | `/canvas-versions/{id}` | Atualiza versão |
| `DELETE` | `/canvas-versions/{id}` | Remove versão |

## 🔌 Integrações

### OPC UA (`/api/v1/opc`)

Integração com servidores OPC UA modernos para leitura de tags em tempo real.

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/opc/` | Lista servidores OPC UA |
| `POST` | `/opc/` | Adiciona servidor OPC UA |
| `GET` | `/opc/{id}` | Busca servidor por ID |
| `PATCH` | `/opc/{id}` | Atualiza configuração |
| `DELETE` | `/opc/{id}` | Remove servidor |

**Exemplo de Configuração OPC UA:**

```json
{
  "name": "Servidor CLP Linha A",
  "endpoint": "opc.tcp://192.168.1.100:4840",
  "username": "user",
  "password": "senha"
}
```

### OPC DA (`/api/v1/opc-da`)

Integração com servidores OPC DA clássicos (Windows COM/DCOM) para equipamentos legados.

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/opc-da/` | Lista servidores OPC DA |
| `POST` | `/opc-da/` | Adiciona servidor OPC DA |
| `GET` | `/opc-da/{id}` | Busca servidor por ID |
| `PATCH` | `/opc-da/{id}` | Atualiza configuração |
| `DELETE` | `/opc-da/{id}` | Remove servidor |

**Exemplo de Configuração OPC DA:**

```json
{
  "name": "Servidor SCADA",
  "host": "192.168.1.50",
  "server": "Matrikon.OPC.Simulation"
}
```

### Conexões a Bancos de Dados (`/api/v1/connections`)

Permite conectar o MES a bancos de dados externos como fontes de dados para campos automáticos.

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/connections/` | Lista conexões configuradas |
| `POST` | `/connections/` | Cria nova conexão |
| `GET` | `/connections/{id}` | Busca conexão por ID |
| `PATCH` | `/connections/{id}` | Atualiza conexão |
| `DELETE` | `/connections/{id}` | Remove conexão |

**Tipos de banco suportados:** PostgreSQL, MySQL, Oracle, InfluxDB

**Exemplo de Conexão:**

```json
{
  "name": "ERP Produção",
  "db_type": "postgresql",
  "host": "erp.empresa.local",
  "port": 5432,
  "database": "erp_db",
  "username": "leitura",
  "password": "senha"
}
```

### Arquivos (`/api/v1/files`)

Upload de arquivos (CSV, Excel, etc.) como fonte de dados para campos automáticos, com geração de preview.

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/files/` | Lista arquivos |
| `POST` | `/files/` | Upload de arquivo |
| `GET` | `/files/{id}` | Metadados do arquivo |
| `DELETE` | `/files/{id}` | Remove arquivo |

## 📚 Endpoints da API — Referência Completa

### Base URL

```
http://localhost:8001/api/v1
```

### Grupos de Endpoints

| Grupo | Prefixo | Descrição |
|-------|---------|-----------|
| Autenticação | `/auth` | Login, logout e refresh de token |
| Usuários | `/users` | Gerenciamento de usuários |
| Perfis | `/roles` | Gerenciamento de perfis e permissões |
| Módulos | `/modules` | Controle de acesso por módulo |
| Conexões | `/connections` | Fontes de dados externas |
| Arquivos | `/files` | Upload e gerenciamento de arquivos |
| Canvas | `/canvas-versions` | Versões e publicação do canvas |
| OPC UA | `/opc` | Servidores OPC UA |
| OPC DA | `/opc-da` | Servidores OPC DA |
| Hierarquia | `/production-hierarchy` | ISA-95: Empresa → Unidade |
| Tabelas | `/production-tables` | Tabelas e campos de produção |

## 🔒 Autenticação e Autorização

Todas as requisições (exceto `/auth/login`) requerem o header `Authorization`:

```
Authorization: Bearer {access_token}
```

As permissões são verificadas por módulo e ação. Os módulos principais são:

| Módulo | Permissões |
|--------|-----------|
| `canvas` | `view`, `edit`, `delete` |
| `users` | `view`, `edit`, `delete` |
| `roles` | `view`, `edit`, `delete` |

## 📊 Códigos de Resposta HTTP

| Código | Descrição |
|--------|-----------|
| `200 OK` | Requisição bem-sucedida |
| `201 Created` | Recurso criado com sucesso |
| `204 No Content` | Atualização ou exclusão bem-sucedida |
| `400 Bad Request` | Dados inválidos ou regra de negócio violada |
| `401 Unauthorized` | Token ausente ou inválido |
| `403 Forbidden` | Sem permissão para a operação |
| `404 Not Found` | Recurso não encontrado |
| `500 Internal Server Error` | Erro interno do servidor |

## 🧪 Testando a API

### Via Swagger UI

1. Acesse `http://localhost:8001/docs`
2. Clique em **Authorize** e insira o token Bearer
3. Expanda o endpoint desejado
4. Clique em **Try it out**
5. Preencha os parâmetros e execute

### Via CURL

```bash
# Login
TOKEN=$(curl -s -X POST "http://localhost:8001/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "senha"}' | jq -r '.access_token')

# Listar tabelas de produção
curl -X GET "http://localhost:8001/api/v1/production-tables/" \
     -H "Authorization: Bearer $TOKEN"

# Listar hierarquia completa
curl -X GET "http://localhost:8001/api/v1/production-hierarchy/tree" \
     -H "Authorization: Bearer $TOKEN"
```

## 🏗️ Estrutura do Projeto

```
vortex-mes/
├── docker-compose.yml            # Orquestração dos serviços
├── backend/                      # API FastAPI
│   ├── main.py                   # Ponto de entrada
│   ├── api/                      # Rotas e endpoints
│   │   ├── router.py             # Roteador principal
│   │   ├── auth.py               # Autenticação
│   │   ├── production_tables.py  # Tabelas de produção
│   │   ├── production_hierarchy.py  # Hierarquia ISA-95
│   │   ├── canvas_versions.py    # Canvas e versionamento
│   │   ├── opc.py                # OPC UA
│   │   ├── opc_da.py             # OPC DA
│   │   ├── connections.py        # Conexões externas
│   │   └── files.py              # Upload de arquivos
│   ├── core/                     # Configurações centrais
│   │   ├── config.py             # Variáveis de ambiente
│   │   ├── database.py           # Setup do SQLAlchemy
│   │   └── init_db.py            # Inicialização do banco
│   ├── models/                   # Modelos ORM
│   ├── repositories/             # Camada de acesso a dados
│   ├── services/                 # Lógica de negócio
│   │   ├── production_orchestrator.py   # Orquestrador
│   │   ├── production_scheduler.py      # Agendador
│   │   ├── formula_engine.py            # Motor de fórmulas
│   │   ├── condition_engine.py          # Motor de condições
│   │   └── summarization_engine.py      # Motor de sumarização
│   └── schemas/                  # Schemas Pydantic
└── frontend/                     # Interface React
    └── src/
        ├── components/           # Componentes React
        │   ├── Canvas/           # Editor de canvas
        │   └── Sidebar/          # Navegação lateral
        ├── store/                # Redux (slices + sagas)
        └── services/             # Cliente API
```

## 📊 Monitoramento

### Logs em Tempo Real

```bash
# Todos os serviços
docker-compose logs -f

# Apenas o backend
docker-compose logs -f backend

# Últimas 100 linhas
docker-compose logs --tail=100 backend
```

### Health Check

```bash
# Verificar saúde da API
curl http://localhost:8001/health
# Retorno esperado: {"status": "healthy"}
```

### Uso de Recursos

```bash
# Verificar consumo de CPU e memória
docker stats --no-stream

# Verificar espaço em disco
docker system df
```

## 🔧 Manutenção

### Atualizações

```bash
# 1. Parar os serviços
docker-compose down

# 2. Atualizar código
git pull origin main

# 3. Reconstruir imagens
docker-compose build --no-cache

# 4. Reiniciar
docker-compose up -d
```

### Backup do Banco de Dados

```bash
# Exportar banco PostgreSQL
docker exec vortex_db pg_dump -U vortex vortex_mes > backup_$(date +%Y%m%d).sql

# Restaurar backup
docker exec -i vortex_db psql -U vortex vortex_mes < backup_20240101.sql
```

### Limpeza de Recursos

```bash
# Remover containers parados
docker-compose down --remove-orphans

# Limpar volumes não utilizados (atenção: remove dados!)
docker volume prune

# Limpeza completa do sistema Docker
docker system prune -a
```

## 🐛 Troubleshooting

### Backend não inicia

```
sqlalchemy.exc.OperationalError: could not connect to server
```

**Solução:** Verificar se o container `db` está saudável antes do backend subir:

```bash
docker-compose ps db
docker-compose logs db
```

### Erro de CORS no Frontend

**Solução:** Verificar a variável `CORS_ORIGINS_STR` no `docker-compose.yml` e garantir que a URL do frontend está incluída.

### MinIO inacessível

**Solução:** Verificar se o bucket `vortex-files` foi criado automaticamente ou criar manualmente:

```bash
docker exec -it vortex_minio mc alias set local http://localhost:9000 minioadmin minioadmin
docker exec -it vortex_minio mc mb local/vortex-files
```

### Logs e Diagnóstico

```bash
# Ver logs de erro do backend
docker-compose logs backend | grep -i error

# Reiniciar serviço específico
docker-compose restart backend

# Inspecionar container
docker inspect vortex_backend
```

## 🔄 Integração com a Plataforma Vortex

O Vortex MES opera na mesma rede Docker (`vortex_network`) que os demais componentes da plataforma, permitindo integração direta:

- **Vortex Collector → MES**: O Collector pode enviar leituras de OPC DA diretamente ao endpoint `/integration-snapshot` do MES
- **Vortex Server → MES**: O Server orquestra dados coletados que alimentam campos automáticos das tabelas de produção
- **Vortex API → MES**: Configurações de equipamentos e tags da API podem ser referenciadaspelas integrações OPC UA e OPC DA do MES

### Fluxo de Dados

```
Equipamento Industrial
        ↓
Vortex Collector (OPC DA)
        ↓
Vortex Server (Fila RabbitMQ)
        ↓
Vortex MES (/integration-snapshot)
        ↓
Motor de Condições + Campos Calculados
        ↓
Tabela de Produção (PostgreSQL)
        ↓
Interface Web (React)
```

## 📈 Performance e Escalabilidade

- **Async/Await**: FastAPI opera de forma assíncrona para alto throughput
- **Connection Pooling**: SQLAlchemy gerencia pool de conexões ao PostgreSQL
- **Soft Delete**: Registros são desativados em vez de removidos, preservando histórico
- **Paginação**: Execução de tabelas suporta `page` e `limit` para evitar sobrecarga
- **Scheduler**: O Production Scheduler utiliza threads de background para não bloquear a API