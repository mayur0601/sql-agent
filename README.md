# SQL Agents — Financial Analysis Agent

An AI agent service that answers financial/cash-flow questions over a PostgreSQL transactions
database. Built with **FastAPI**, **LangGraph**, and **Anthropic's Claude**, with full request
tracing via **LangSmith**.

The agent is given tools to inspect the database schema, validate SQL, and run queries, then
reasons in a loop (LangGraph ReAct-style graph) until it can produce a cash-flow / spending
analysis for a given user id.

## Project structure

```
SQL_Agents/
├── TablesData/                      # Sample CSV data (cards, transactions, users) — gitignored
└── Langsmith_Debugging_Anthropic/   # Main service
    ├── main.py                      # FastAPI app entrypoint
    ├── src/
    │   ├── agents/financial_agent.py    # LangGraph agent (model + tool loop)
    │   ├── routes/                      # /api/analysis, /api/health
    │   ├── tools/                       # sql_db_schema, sql_db_query, sql_db_checker
    │   ├── database/postgres_db.py      # SQLAlchemy connection pool (singleton)
    │   ├── prompts/                     # System prompt construction
    │   ├── dtos/                        # Pydantic request/response + graph state models
    │   ├── configs/schema.json          # Declarative DB schema fed to the agent
    │   └── evaluations.py
    └── pyproject.toml
```

## Prerequisites

- Python >= 3.11
- [uv](https://docs.astral.sh/uv/) for dependency management
- A running PostgreSQL instance with the transaction data loaded
- API keys: [Anthropic](https://console.anthropic.com/), [LangSmith](https://smith.langchain.com/) (optional but recommended for tracing)

## Setup

```bash
cd Langsmith_Debugging_Anthropic
uv sync

cp .env.example .env
# fill in ANTHROPIC_API_KEY, LANGSMITH_API_KEY, POSTGRES_* etc.
```

## Running

```bash
cd Langsmith_Debugging_Anthropic
uv run main.py
# or
uv run uvicorn main:app --reload
```

The API is served at `http://localhost:8000`.

## API

| Method | Endpoint                          | Description                                  |
|--------|------------------------------------|-----------------------------------------------|
| GET    | `/api/health/`                    | Checks service + database connectivity        |
| POST   | `/api/analysis/cashflow`          | Body `{ "id": <user_id> }` — runs analysis    |
| GET    | `/api/analysis/cashflow/{id}`     | Runs cash-flow analysis for a given user id    |

Both analysis endpoints invoke the LangGraph agent, which explores the schema, writes/validates
SQL, queries Postgres, and returns a natural-language cash-flow/spending analysis.

## Environment variables

See [`Langsmith_Debugging_Anthropic/.env.example`](Langsmith_Debugging_Anthropic/.env.example) for the full list:

- `ANTHROPIC_API_KEY` — Claude model access
- `LANGSMITH_API_KEY`, `LANGCHAIN_PROJECT` — tracing (LangSmith)
- `GOOGLE_API_KEY` — reserved for Gemini-based components
- `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` — database connection

## Data

`TablesData/` holds sample CSVs (`cards_data.csv`, `transactions_data.csv`, `users_data.csv`)
used to populate the Postgres database. These are excluded from version control (the
transactions file alone is over 1GB). Load them into Postgres locally following the schema in
`src/configs/schema.json` before running the service.

## Security note

Never commit a populated `.env` file. `.gitignore` already excludes it — use `.env.example` as
the template for local setup.
