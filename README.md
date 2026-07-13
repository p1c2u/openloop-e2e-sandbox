# OpenLoop E2E Sandbox

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running locally

```bash
uvicorn app.main:app --reload
```

The API will be available at `http://localhost:8000`.

### Endpoints

- `GET /` — returns `{"message": "Hello from OpenLoop!"}`
- `GET /health` — returns `{"status": "ok"}`
