# BAS Platform MVP

Lab-only **Breach & Attack Simulation** platform for Windows endpoints. All simulations are **benign** (create dummy file, list processes, list local users). For use in isolated lab environments only.

## Tech Stack

- **Backend**: Python FastAPI, SQLAlchemy, Pydantic
- **DB**: PostgreSQL
- **Queue**: Redis
- **UI**: React + Vite + TypeScript
- **Agent**: Python (Windows), runs as normal process
- **AI**: Ollama (localhost:11434) for run explanation

## Quick Start

### 1. Start services

```bash
cd bas-platform
docker compose up
```

- Backend: http://localhost:8000  
- UI: http://localhost:5173  
- Prometheus: http://localhost:9090 (when observability is enabled)  
- PostgreSQL: localhost:5432  
- Redis: localhost:6379  

Backend runs **Alembic migrations** on startup then seeds default tests. See [Database migrations](#database-migrations) below.

**Windows Docker build fix:** If you see `invalid file request node_modules/.bin/...` when building the UI, ensure `ui/.dockerignore` and (optionally) the repo-root `.dockerignore` exist so `node_modules` are not sent in the build context. Then run `docker compose build --no-cache ui` and try again.

### 2. Enroll an agent (Windows)

From any machine that can reach the backend (e.g. your Windows lab host):

```bash
curl -X POST http://localhost:8000/agents/enroll
```

Response example:

```json
{"agent_id":"<uuid>","api_key":"<plain-api-key>"}
```

Save `agent_id` and `api_key`; you need them for the agent config.

### 3. Configure and run the Windows agent

On the Windows endpoint:

1. Copy `agent-win/config.example.json` to `agent-win/config.json`.
2. Edit `config.json`:

```json
{
  "server_url": "http://localhost:8000",
  "agent_id": "<agent_id from enroll>",
  "api_key": "<api_key from enroll>",
  "poll_interval_seconds": 30
}
```

3. Install dependencies and run (recommended: use a venv):

```bash
cd agent-win
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python agent.py
```

If `pip install pywin32` succeeds but importing fails, run: `python -m pywin32_postinstall` (sometimes needed on Windows).

The agent will heartbeat and poll for jobs. Keep it running while you run tests from the UI.

### 4. Use the UI

1. Open http://localhost:5173  
2. **Agents**: View enrolled agents and last seen.  
3. **Tests**: Pick a test, choose an agent from the dropdown, click **Run**.  
4. **Runs**: See run list; click a run for detail (output, artifacts, timestamps).  
5. **Explain with AI**: On run detail, click to get a plain-English summary, telemetry hints, and defensive checks (requires Ollama).

### 5. Ollama (optional, for "Explain with AI")

1. Install Ollama: https://ollama.ai  
2. Start Ollama and pull the model:

```bash
ollama run llama3
```

3. Ensure Ollama is reachable at http://localhost:11434 (backend calls it from inside Docker; if backend runs in Docker, use host.docker.internal or run backend locally).  
4. Set `CHAT_MODEL` in `.env` if you use a different model (default: `llama3`).

## Database migrations

Schema changes are managed with **Alembic**. The backend runs `alembic upgrade head` on startup (and in Docker via `python -m app.migrate` before uvicorn).

### How to run migrations

- **Option A – Let the app run them (default)**  
  Start the backend as usual; `init_db()` runs `alembic upgrade head` before seeding.

- **Option B – From the backend directory:**  
  `cd bas-platform/backend && alembic upgrade head`

- **Option C – Migrate helper:**  
  `cd bas-platform/backend && python -m app.migrate`

### Fresh DB vs existing DB

- **Fresh DB:** Start the app or run `alembic upgrade head` once. The initial migration creates all tables. No extra steps.
- **Existing DB (tables already created by an older `create_all`):** Run once:  
  `cd bas-platform/backend && alembic stamp head`  
  Then start the app. Future migrations apply normally; data is not dropped.

### Adding new migrations

After changing `app/models.py`:  
`cd backend && alembic revision --autogenerate -m "description" && alembic upgrade head`

### Short test plan

- **Fresh DB → migrate → app starts:** Start Postgres, run `alembic upgrade head` (or start the app). Tables and `alembic_version` exist; app starts and seeds tests.
- **Existing DB → migrate → app starts without dropping data:** Use a DB that already has tables. Run once: `alembic stamp head`. Start the app; data unchanged.

## API Overview

| Method | Path | Description |
|--------|------|-------------|
| POST | /agents/enroll | Enroll new agent; returns `agent_id`, `api_key` |
| POST | /agents/heartbeat | Agent heartbeat (header: `X-AGENT-KEY`) |
| GET | /agents | List agents |
| POST | /agents/pull-job | Agent long-poll for next job |
| POST | /agents/report-result | Agent submit run result |
| POST | /tests | Create test definition |
| GET | /tests | List tests |
| POST | /runs | Create run (test_id, agent_id); enqueues job |
| GET | /runs | List runs |
| GET | /runs/{id} | Run detail + result |
| POST | /ai/explain-run | Explain run via Ollama (body: `{run_id}`) |

## Observability

- **GET /health** – Liveness/readiness: checks DB (`SELECT 1`) and Redis (`PING`). Returns JSON: `{ "ok": true|false, "db": "ok"|"error", "redis": "ok"|"error", "version": "0.1.0" }`.
- **GET /metrics** – Prometheus scrape endpoint. **Not protected by RBAC** so Prometheus (or other scrapers) can access it without API keys. Exposes: `bas_runs_created_total`, `bas_runs_completed_total{status=success|fail|canceled}`, `bas_agents_active`, `bas_queue_depth{agent_id}`, `bas_mttd_seconds`.

With `docker compose up`, the **Prometheus** service (port 9090) scrapes `backend:8000/metrics` every 15s. Config: `prometheus.yml` in the project root.

### Test plan (observability)

- `curl http://localhost:8000/health` – expect `ok`, `db`, `redis`, `version`.
- `curl http://localhost:8000/metrics` – expect Prometheus text; after creating/running/canceling runs, counters and gauges should change.

## Safety

- Only allowlisted, benign modules run on the agent (create_dummy_file, list_processes, list_users).
- No exploit code, malware, persistence, credential theft, or real-system attacks.
- Intended for **local lab use only**.

## Screenshots

| Asset | Description |
|-------|-------------|
| [docs/images/architecture.png](docs/images/architecture.png) | High-level architecture (export from Mermaid in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)). |
| [docs/images/run_detail_timeline.png](docs/images/run_detail_timeline.png) | Run detail: Timeline and Validation. |
| [docs/images/attack_report.png](docs/images/attack_report.png) | ATT&CK Coverage Report (summary cards and by technique). |
| [docs/images/report_pdf.png](docs/images/report_pdf.png) | Run PDF report (download from Run detail). |

See [docs/images/README.md](docs/images/README.md) for how to capture or regenerate these images.

## Docs

- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** — One-page overview: components, flow, scenario run sequence (UI → API → Redis → Agent → Evidence → Correlation → Reports), safety controls and where enforced.
- **[docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md)** — Two-minute demo walkthrough using `scripts/demo.ps1` or `scripts/demo.sh`: exact URLs and clicks (Runs → Run Detail → Timeline → Validation → Reports), optional Elastic pull.
- **[docs/THREAT_MODEL.md](docs/THREAT_MODEL.md)** — Abuse cases and mitigations (allowlist, no arbitrary exec, RBAC, consent, policy, audit, timeouts, rate limit); lab-only intent and safe-by-default design.

## Project layout

```
bas-platform/
  docker-compose.yml   # postgres, redis, backend, ui
  backend/             # FastAPI app
    alembic.ini        # Alembic config
    alembic/            # migrations (versions/)
    app/
      migrate.py       # CLI: python -m app.migrate
  agent-win/           # Windows agent + safe modules
  ui/                  # React + Vite frontend
```
