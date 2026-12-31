# DataTalk AI

[![CI](https://github.com/marcoaurelioleal-AI/DataTalk-AI/actions/workflows/ci.yml/badge.svg)](https://github.com/marcoaurelioleal-AI/DataTalk-AI/actions/workflows/ci.yml)

Quais produtos venderam mais neste mês? O DataTalk converte a pergunta em SQL, valida a consulta e apresenta os resultados em tabela ou gráfico. A demonstração usa dados de comércio eletrônico e funciona com o provedor local `mock`.

[Execução com Docker](#execução-com-docker) · [Segurança SQL](#segurança-sql) · [Testes e verificação](#testes-e-verificação)

## Por que este projeto existe

Equipes de negócio precisam responder perguntas como "quais produtos venderam mais?", mas nem sempre contam com alguém para escrever SQL. Permitir que uma IA execute SQL livremente, por outro lado, cria um risco operacional sério.

O DataTalk AI foi construído para demonstrar esse equilíbrio: experiência de linguagem natural sem abrir mão de validação, rastreabilidade e execução controlada.

## O que está implementado

- Backend FastAPI com PostgreSQL, SQLAlchemy e migrations Alembic.
- Autenticação JWT, cadastro, login e rotas protegidas.
- Seed idempotente com usuários demo e dados de e-commerce.
- Catálogo de tabelas e schemas que respeita a allowlist de consulta.
- Providers `mock` e Gemini selecionáveis por ambiente, com timeout, retry controlado e telemetria segura no provider real.
- Cadeia LangChain LCEL com etapas nomeadas para contexto, geração e validação de SQL.
- Orquestração de perguntas, validação SQL, execução controlada, resumo, tabela e recomendação de gráfico.
- Histórico de consultas, feedback e métricas por usuário.
- Frontend React com dashboard, consulta, catálogo, histórico e métricas.
- Visualização responsiva dos resultados em barras, linha, pizza, métrica ou tabela, conforme a recomendação do backend.
- Ambiente Docker com banco, API e frontend.
- 188 testes automatizados para backend e frontend.

## Arquitetura

```text
Usuário
  |
  v
React + Vite (frontend)
  |
  v
FastAPI (API REST + JWT)
  |
  v
Query Orchestrator
  |
  +--> LangChain SQL Agent (LCEL)
  |       contexto -> provider -> validator
  |                              |
  +------------------------------+
                   |
                   v
             PostgreSQL (dados demo)
                   |
                   v
       Result Summarizer + Chart Recommender
                   |
                   v
  Resposta, gráfico, tabela, histórico, feedback e métricas
```

O backend separa rotas, schemas, repositories, services, providers, agentes e modelos. Essa divisao reduz o acoplamento entre a camada HTTP, as regras de segurança e o acesso aos dados.

## Segurança SQL

O SQL nunca é executado sem passar pelo `SqlSafetyService`. A validação aplica regras explícitas:

- aceita somente consultas iniciadas por `SELECT`;
- bloqueia `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`, `CREATE`, `REPLACE`, `GRANT`, `REVOKE`, `MERGE`, `CALL` e `EXEC`;
- bloqueia comentários e múltiplas instruções;
- bloqueia `SELECT *`;
- exige exatamente um `LIMIT` inteiro e limita o resultado a `QUERY_MAX_ROWS`;
- aceita somente as tabelas `customers`, `products`, `orders`, `order_items`, `campaigns` e `sales_channels`;
- bloqueia tabelas internas, incluindo `users`, `query_logs` e `query_feedback`;
- registra consultas aprovadas e bloqueadas para formar o histórico e as métricas.

Essas regras são uma segunda camada de defesa: mesmo que um provider gere uma consulta inadequada, ela não deve chegar ao banco.

## Stack

| Camada | Tecnologias |
| --- | --- |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy, Alembic, Psycopg |
| Banco | PostgreSQL 16 |
| Autenticação | JWT e hash PBKDF2 |
| IA no MVP | LangChain Core (LCEL), providers `mock` e Gemini com saída estruturada |
| Frontend | React, TypeScript, Vite, Tailwind CSS, Axios, Recharts, Lucide |
| Qualidade | Pytest, Vitest, React Testing Library |
| Infraestrutura | Docker e Docker Compose |

## Execução com Docker

### Pré-requisitos

- Docker Desktop com Docker Compose ativo.

### Subir o ambiente

```powershell
docker compose up --build
```

O ambiente disponibiliza:

| Serviço | URL |
| --- | --- |
| Frontend | http://localhost:5173 |
| API | http://localhost:8000 |
| Documentação OpenAPI | http://localhost:8000/docs |
| PostgreSQL | `localhost:5432` |

Na inicialização da API, as migrations são aplicadas e o banco recebe os dados demo de forma idempotente.

Para encerrar os containers:

```powershell
docker compose down
```

## Execução local

### Backend

```powershell
Copy-Item .env.example .env
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
alembic upgrade head
python -m app.db.seed
uvicorn app.main:app --reload
```

Em um ambiente local, ajuste `DATABASE_URL` no `.env` para apontar para uma instância PostgreSQL disponível.

### Ativar o Gemini

O provider `mock` permanece como padrão. Para usar sua chave do Google Gemini, configure somente o arquivo local `.env`:

```dotenv
LLM_PROVIDER=gemini
GEMINI_API_KEY=sua_chave_aqui
GEMINI_CHAT_MODEL=gemini-2.5-flash
LLM_REQUEST_TIMEOUT_SECONDS=30
LLM_MAX_RETRIES=2
LLM_RETRY_BACKOFF_SECONDS=0.25
```

O mesmo `.env` é interpolado pelo Docker Compose. A chave é usada apenas pela API, nunca é enviada ao frontend e não deve ser adicionada ao Git. O arquivo `.gitignore` bloqueia `.env` e suas variações locais.

O provider tenta novamente apenas falhas transitórias, como timeout, limite de requisições (`429`) e indisponibilidade (`5xx`). Erros permanentes de autenticação ou requisição não são repetidos. Cada chamada emite um evento JSON com provider, modelo, status, tentativas, latência e categoria do erro, sem registrar a pergunta, o prompt, o SQL ou a chave.

### Frontend

Em outro terminal:

```powershell
Set-Location frontend
npm install
npm run dev
```

Por padrão, o frontend consulta a API em `http://localhost:8000`. Para outro endereço, configure `VITE_API_URL` em `frontend/.env` a partir de `frontend/.env.example`.

## Usuários demo

| Perfil | E-mail | Senha |
| --- | --- | --- |
| Admin | `admin@datatalk.ai` | `admin123` |
| Analista | `analyst@datatalk.ai` | `analyst123` |
| Visualizador | `viewer@datatalk.ai` | `viewer123` |

Essas credenciais existem apenas para a base demo. Nunca use senhas de exemplo em ambientes públicos.

## API

As rotas protegidas exigem `Authorization: Bearer <token>` obtido em `POST /auth/login`.

| Grupo | Endpoints |
| --- | --- |
| Health | `GET /`, `GET /health` |
| Autenticação | `POST /auth/register`, `POST /auth/login`, `GET /users/me` |
| Catálogo | `GET /catalog/tables`, `GET /catalog/tables/{table_name}/schema` |
| Consultas | `POST /queries/ask`, `GET /queries/history`, `GET /queries/{query_id}` |
| Feedback | `POST /queries/{query_id}/feedback`, `GET /queries/{query_id}/feedback` |
| Métricas | `GET /metrics/overview`, `GET /metrics/queries`, `GET /metrics/tables` |

Exemplos de perguntas para a tela de consulta:

- `Quais produtos venderam mais este mês?`
- `Qual canal trouxe mais receita?`
- `Quais clientes compraram mais?`

## Testes e verificação

Backend:

```powershell
python -m pytest -q
```

Frontend:

```powershell
Set-Location frontend
npm run test
npm run typecheck
npm run build
```

Infraestrutura:

```powershell
docker compose config
```

O GitHub Actions executa essas verificações automaticamente em cada push e pull request, com jobs independentes para backend, frontend e Docker Compose.

A suíte atual possui 188 testes: 163 no backend e 25 no frontend. Ela cobre health check, autenticação, catálogo, validator SQL, providers mock e Gemini, resiliência e telemetria do provider, cadeia LangChain, agente, execução controlada, orquestração, histórico, feedback e métricas no backend. No frontend, cobre restauração e invalidação de sessão, login, navegação protegida, estados de carregamento, consultas aprovadas, bloqueadas e ambíguas, falhas de API, feedback, formatação e visualizações em barras, linha, pizza, métrica e tabela.

## Limites atuais e roadmap

O projeto implementa uma cadeia LangChain LCEL e os providers `mock` e Gemini. A cadeia prepara o schema permitido, monta o prompt seguro, chama o provider e encerra no `SqlSafetyService`. A execução permanece fora da cadeia e passa por uma segunda validação no `SqlExecutionService`. OpenAI, LangGraph e LlamaIndex ainda não estão integrados.

Próximas evoluções planejadas:

1. Integração do provider OpenAI com configuração por ambiente.
2. Fluxo LangGraph para classificar, gerar, validar, executar e resumir consultas como etapas observáveis.
3. Recuperação de conhecimento não estruturado com LlamaIndex.
4. Observabilidade avançada, tracing e monitoramento de erros.
5. Preparação para deploy cloud com ambientes e secrets gerenciados.
