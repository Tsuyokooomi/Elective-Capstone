# Elective Capstone

AI-powered enterprise helpdesk and workflow automation system (AI-HAS) for the fictional CapstoneCompany.

An employee describes an IT problem in a chat. The assistant finds the right procedure (SOP), answers from it, and cites the source. It can also reset a password, open a ticket, or hand the chat to a human agent. Every step runs on a local model by default, so no data leaves your machine.

Stack: FastAPI, ChromaDB, LlamaIndex, Ollama (LM Studio or OpenAI optional), SQLite, Streamlit, Docker.

## What it does

- **Grounded answers.** Hybrid search (vector plus BM25) over 20 SOPs. Each answer cites its sources, and the assistant says so when it finds no matching procedure.
- **Intent routing.** A classifier sorts each message into password reset, software access, VPN troubleshooting, general IT how-to, or escalate to human.
- **Actions.** Function calling runs `reset_password`, `create_ticket`, and `escalate_to_human`. The assistant asks YES or NO before it acts. Reset links go to a mock email outbox, and events go to an optional webhook.
- **Sign-in and roles.** Login tokens, a lockout after repeated failures, and three roles: employee, agent, and admin.
- **Guardrails.** Rate limits, PII redaction, a prompt-injection check, and an output filter.
- **Memory and escalation.** The assistant keeps the last few turns of a chat. It sends a chat to a human when the user says the fix did not work after two answers.
- **Staff screens.** An agent queue, an admin dashboard with a PDF report, a knowledge base editor, account management, and an audit log.
- **Evaluation.** A scored test set, a red-team suite for the guardrails, and a load test.

## Run
1. Install Ollama, then run `ollama pull qwen3.5:4b` and `ollama pull nomic-embed-text`.
2. Copy `.env.example` to `.env`. Set `SECRET_KEY` to keep users signed in across restarts. To make a key, run `python -c "import secrets; print(secrets.token_urlsafe(32))"`.
3. Start Docker Desktop, then run `docker compose up --build`.
4. In a second terminal, run:
   - `docker compose exec api python -m app.db.seed` (demo users and SOP records)
   - `docker compose exec api python -m app.rag.indexer` (index the SOPs)
5. Open the chat interface at http://localhost:8501 and the API docs at http://localhost:8080/docs.

Docker Compose starts three services:

| Service | Port | Purpose |
|---|---|---|
| `api` | 8080 | FastAPI backend |
| `frontend` | 8501 | Streamlit interface |
| `chroma` | 8000 | ChromaDB vector store |

### Demo accounts
The login screen lists these fake accounts. Set `SHOW_DEMO_LOGINS=0` in the frontend container to hide them.

| Employee ID | Role | Password | Screens |
|---|---|---|---|
| E-1001 (Alex Employee) | employee | `Demo-Employee-123` | Chat |
| E-2001 (Ana Agent) | agent | `Demo-Agent-123` | Agent queue, Chat |
| E-3001 (Adam Admin) | admin | `Demo-Admin-123` | Dashboard, Reports, Agent queue, Knowledge base, Account Management, Chat |

### Using LM Studio instead of Ollama
1. In LM Studio, download a chat model (for example Qwen3 8B) and an embedding model (for example nomic-embed-text v1.5).
2. Open the Developer tab, load both models, and start the server (port 1234).
3. In `.env`, set `PROVIDER=lmstudio` and set `LMSTUDIO_MODEL` and `LMSTUDIO_EMBED_MODEL` to the model IDs LM Studio shows.
4. Follow steps 3 to 5 above. Re-run the indexer whenever you change the embedding model.

### Using OpenAI instead of Ollama
In `.env`, set `PROVIDER=openai` and `OPENAI_API_KEY`. The defaults are `gpt-4o-mini` and `text-embedding-3-small`. Re-run the indexer after you switch.

## Configuration
Settings live in `.env`. The defaults and comments are in `app/config.py`, and `.env.example` shows the common ones.

| Group | Settings |
|---|---|
| Model | `PROVIDER`, `OLLAMA_*`, `LMSTUDIO_*`, `OPENAI_*` |
| Vector store | `CHROMA_MODE` (`http` or `local`), `CHROMA_HOST`, `CHROMA_PORT` |
| Retrieval | `TOP_K`, `MIN_VECTOR_SCORE`, `SOFT_MIN_VECTOR_SCORE` |
| Sign-in | `SECRET_KEY`, `TOKEN_MINUTES`, `LOGIN_MAX_FAILURES`, `LOGIN_LOCK_MINUTES` |
| Rate limits | `CHAT_PER_MINUTE`, `LOGIN_PER_MINUTE`, `RESET_PER_MINUTE` |
| Memory | `HISTORY_TURNS`, `HISTORY_CHARS`, `MAX_UNRESOLVED_ANSWERS` |
| Automation | `WEBHOOK_URL`, `WEBHOOK_SECRET`, `FRONTEND_URL` |

## Project layout
```
app/
  main.py          API entry point: /health, /chat, /kb/search, mock webhook and outbox
  chat_service.py  the chat flow, from message to answer or action
  llm.py           model providers
  auth.py, deps.py tokens, current user, role checks
  rag/             chunking, indexing, hybrid search, classifier, prompts, citations
  tools/           function calling, executor, webhook, mock email
  guardrails/      PII, injection, output filter
  routers/         auth, accounts, KB admin, and the staff endpoints (ops)
  db/              models, session, seed, password hashing
  eval/            evaluation, guardrail suite, load test, report
frontend/          Streamlit app (see frontend/README.md)
kb/                the 20 SOPs, as markdown files
tests/             API tests and the evaluation sets
docs/              design notes
```

## Knowledge base
The SOPs live in `kb/` as `KB-###-name.md` files. Each file starts with a title and has `SOP ID:` and `Category:` lines. Admins can add, edit, and delete SOPs from the Knowledge base screen. If you edit the files by hand, run the seed and indexer commands again.

## Test
```
docker compose exec api python -m pytest tests -q
docker compose exec frontend python -m pytest tests -q
```
The tests use a fake embedding model and a fake LLM, so they do not need Ollama. The same tests run on every push through GitHub Actions (`.github/workflows/ci.yml`). See `docs/testing-and-ci.md`.

## Evaluate
```
docker compose exec api python -m app.eval.run_eval                     # full evaluation (several minutes)
docker compose exec api python -m app.eval.run_eval --suite guardrails  # red-team check, seconds
docker compose exec api python -m app.eval.load_test                    # stress test of the running API
```
Reports are written to `data/eval/`. See `docs/evaluation.md`.

## Documentation
- `docs/scope.md`: intents, actions, and the SOP list
- `docs/prompt-taxonomy.md`: intents, routes, and escalation rules
- `docs/database-schema.md`: tables (also `elective_capstone_database_schema.html`)
- `docs/rag-pipeline.md`: indexing, hybrid search, citations
- `docs/function-calling.md`: tools, confirmation, tickets, webhooks
- `docs/ui-and-dashboard.md`: screens, roles, metrics
- `docs/authentication.md`: login tokens, roles, password reset link, lockout
- `docs/guardrails.md`: rate limits, PII redaction, injection check, output filter
- `docs/memory-and-escalation.md`: conversation memory and the two escalation rules
- `docs/evaluation.md`: how the assistant is scored, and how to run the evaluation and the load test
- `docs/testing-and-ci.md`: the test suites and the CI pipeline

The system design is in `elective_capstone_architecture_overview.svg`.
