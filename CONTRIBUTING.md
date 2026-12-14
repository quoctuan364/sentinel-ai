# Contributing to Sentinel AI

## Local Development

### Prerequisites
- Python 3.10+
- Node.js 18+ (20+ recommended)
- Docker & Docker Compose (optional)

### 1. Backend
```bash
python -m venv services/api/.venv
# Windows:
.\services\api\.venv\Scripts\activate
# Linux/macOS:
source services/api/.venv/bin/activate

pip install -r services/api/requirements.txt
pytest -v
cd services/api && uvicorn app.main:app --reload --port 8000
```

### 2. Frontend
```bash
cd apps/web
npm install
npm run dev
```

### 3. Local Fixtures
You can run scans against `./fixtures/vulnerable-repo` and `./fixtures/safe-repo` from the UI or REST API without GitHub credentials or an OpenAI key.

## Security Reports
Please report security issues privately through GitHub Security Advisories or email `Tuanisme362004@gmail.com` rather than opening a public issue.
