# Service 3: Query

Serves transformed data from Service 2 via a read API.

## Endpoints

- `GET /report` — return transformed records
- `GET /health` — health check

## Run

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8003 --reload
```
