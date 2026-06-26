# Service 2: Transform

Polls Service 1 for new records, applies a transformation, and stores results.

## Endpoints

- `POST /transform` — manually trigger a transform run
- `GET /health` — health check

## Run

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8002 --reload
```
