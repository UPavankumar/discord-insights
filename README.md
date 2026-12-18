# Discord Insights

Ask questions about a Discord community in plain English and get a table, a chart or a short summary back. The model writes the SQL; a validation layer decides whether that SQL is allowed to run.

Built over a synthetic Discord analytics dataset (10 servers, 62 channels, 2,827 members, 5,000 sampled messages, 180 days of daily stats), loaded into PostgreSQL.

## What it does

- **Conversational analytics.** "Which channels drove the most messages last month?" becomes a single `SELECT`, executed against Postgres and rendered as a table or chart.
- **Three plugins, discovered at runtime.** `query` runs SQL, `chart` turns rows into a line, bar or pie spec, `summary` writes an executive summary. A new plugin is one file in `backend/app/plugins/`; the registry picks it up on start and the LLM sees it as a tool.
- **Plugin switchboard in the UI.** Plugins can be toggled per conversation, and the agent tells you which one would have helped when you ask for a chart with the chart plugin off.
- **Pinned dashboard.** Any chart can be pinned to a dashboard that persists in the browser.
- **Streamed answers.** The agent emits reasoning, tool call, tool result and prose stages over SSE, so the UI fills in as it works instead of waiting for the last token.

## How a question flows

1. `POST /api/chat/stream` hands the message to the orchestrator.
2. The orchestrator calls the LLM provider chain with the plugin tool definitions.
3. The model returns a tool call, usually `query` with a `SELECT`.
4. `validate_sql` parses it with sqlglot and rejects anything that is not exactly one `SELECT` on the six whitelisted tables (`servers`, `channels`, `members`, `daily_stats`, `channel_daily_stats`, `messages`). Semicolon-separated multi-statements, `DROP`, `DELETE` and unknown tables come back to the model as structured, retryable errors rather than reaching the database.
5. The query runs with a 5 second `statement_timeout` and a 500 row cap.
6. For a chart request, the model calls `chart` with the rows it just received, and the spec streams to the frontend.

Every stage above is a separate SSE event, so a slow model shows up as a slow stage, not a frozen page.

## Model failover

`SmartFallbackProvider` tries providers in order and moves to the next on any error, which in practice means on a 429:

```
Groq llama-3.3-70b-versatile → Gemini 2.5 Flash → GPT-4o-mini → offline rule engine
```

The offline engine is deterministic: it matches the question against a few known shapes (day-of-week totals, top channels, top servers) and returns the same JSON contract as a model, so the app is demoable with no API key at all. The UI is told which tier answered.

## Stack

| Layer | Choice |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy (async), Pydantic, sse-starlette |
| Guard | sqlglot AST validation, statement timeout, row cap |
| Database | PostgreSQL 16 |
| Frontend | React 19, Vite, Chart.js |
| LLMs | Groq, Google Gemini, OpenAI, offline fallback |

## Run it

```bash
cp .env.example .env          # add a Groq and/or Gemini key; both have free tiers
docker compose up --build
```

- App: http://localhost:3000
- API docs: http://localhost:8000/docs
- Health: http://localhost:8000/health

Compose starts Postgres, applies `db/schema.sql`, loads the CSVs, then starts the API and the frontend. Only one key is needed; with no key the offline engine answers.

## Tests

14 tests across `backend/tests/`: the agent orchestrator, the `/chat` and `/chat/stream` endpoints, plugin discovery, OpenAI tool formatting, and the SQL guard (valid select accepted; `DROP`, `DELETE`, multi-statement and non-whitelisted tables rejected), plus the query and chart plugins against a real session.

```bash
cd backend && pytest
```

## Limits

- The dataset is synthetic and fixed to 2025-12-18 → 2026-06-16; the system prompt tells the model to stay inside that range.
- The guard is a whitelist, not a full sandbox: the database user should still be read-only in any real deployment.
- The offline engine covers a handful of question shapes, not arbitrary questions.
