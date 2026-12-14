# Sentinel AI

[![CI](https://github.com/quoctuan364/sentinel-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/quoctuan364/sentinel-ai/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Code security review platform built with FastAPI and Next.js. Static analysis runs first to locate verifiable issues and export SARIF 2.1.0 reports; an optional LLM step then triages findings and drafts fix suggestions within strict schema boundaries.

## Architecture

```text
GitHub PR Webhook (HMAC-SHA256 + Delivery ID)
        │
        ▼
FastAPI Backend + Background Queue (In-Memory / Redis)
        │
        ▼
Static Scanners
  ├─ Python AST scanner (SQLi, command injection, pickle, eval/exec, weak hashes)
  ├─ Secret scanner (regex patterns + Shannon entropy)
  └─ Fingerprint generator + SARIF 2.1.0 exporter
        │
        ▼
Bounded AI Triage (Mock offline or OpenAI gpt-4o-mini)
  ├─ Code snippets wrapped in untrusted delimiters
  └─ Structured Pydantic output (no code execution)
        │
        ▼
Next.js Dashboard (Findings, Scans, Audit Log) / Optional PR Notes
```

## What is implemented

- **Python AST & secret scanning:** Checks for SQL injection (CWE-89), command injection (CWE-78), unsafe `pickle` deserialization (CWE-502), `eval`/`exec` (CWE-95), weak hashes (CWE-328), and exposed credentials (AWS keys, GitHub tokens, private keys, DB URLs).
- **Stable findings & SARIF 2.1.0:** Findings are hashed deterministically so they remain traceable across line shifts (`first_seen_at` / `last_seen_at`) and can be exported as SARIF 2.1.0.
- **Bounded triage step:** Diffs and findings are delimited as untrusted input and validated against Pydantic models (`AIPullRequestSummary`, `AITriagedFinding`). Defaults to a local `mock` provider so everything runs without an API key; can be switched to `openai`.
- **Workspace RBAC & observability:** Scoped workspaces (`OWNER`, `ADMIN`, `DEVELOPER`, `VIEWER`), audit log history, `/api/v1/healthz`, `/api/v1/ready`, and Prometheus metrics at `/api/v1/metrics`.

## Running locally

### Local dev (SQLite + mock AI, no Docker needed)

```bash
git clone https://github.com/quoctuan364/sentinel-ai.git
cd sentinel-ai
cp .env.example .env
```

Start the FastAPI backend:

```bash
python -m venv services/api/.venv
# Windows: .\servicespi\.venv\Scriptsctivate
# Linux/macOS: source services/api/.venv/bin/activate
pip install -r services/api/requirements.txt
cd services/api && uvicorn app.main:app --reload --port 8000
```

On first start, the API runs migrations and seeds a default workspace along with local sample fixtures (`fixtures/vulnerable-repo` and `fixtures/safe-repo`).

Start the Next.js web UI in another terminal:

```bash
cd apps/web
npm install
npm run dev
```

Open:
- Web UI: `http://localhost:3000`
- Swagger docs: `http://localhost:8000/api/v1/docs`
- Metrics: `http://localhost:8000/api/v1/metrics`

### Docker Compose (FastAPI + Next.js + PostgreSQL + Redis + Prometheus + Grafana)

```bash
docker compose up -d
```

Grafana is available at `http://localhost:3001` (default dev credentials in `docker-compose.yml`).

## Tests

```bash
pytest -v
```

Covers the AST and secret scanners, SARIF output, JWT auth, workspace isolation, webhook HMAC/idempotency, path traversal checks, and prompt-injection tests on the triage layer.

## Notes & limitations

- Static analysis currently targets Python source files and secret patterns; it does not perform dynamic fuzzing (DAST).
- Change default secrets in `.env` (`SECRET_KEY`, database password) before deploying outside local development.
- Posting inline GitHub PR reviews requires a configured GitHub App with `pull_requests: write` permission.

## License

Apache License 2.0. See [LICENSE](LICENSE).
