# Service 1: Ingestion

Accepts raw occupancy data via HTTP POST, validates it, and stores it to a local SQLite database.

## Endpoints

- `POST /ingest` — submit a data record
- `GET /data` — retrieve stored records (used by Service 2)
- `GET /health` — health check

## Run

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8001 --reload
```

## Docs

Once running, visit http://localhost:8001/docs for auto-generated API docs.
