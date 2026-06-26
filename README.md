# Microservices Learning Project

A hands-on walkthrough building three communicating microservices in Python (FastAPI).

## Services

| Service | Port | Responsibility |
|---|---|---|
| `service-1-ingestion` | 8001 | Accept raw data via POST, store to its own DB |
| `service-2-transform` | 8002 | Poll ingestion service, apply transforms, store results |
| `service-3-query` | 8003 | Serve transformed data via a read API |

## Architecture

```
 Client
   │
   │ POST /ingest
   ▼
┌─────────────────┐    polls GET /data    ┌──────────────────┐    GET /report
│   Ingestion     │ ─────────────────────▶│   Transform      │◀──────────────── Client
│   Service       │                       │   Service        │
│   (SQLite DB)   │                       │   (SQLite DB)    │
└─────────────────┘                       └──────────────────┘
                                                   │
                                          writes results
                                                   ▼
                                          ┌────────────────┐
                                          │  Query Service │
                                          │  (reads from   │
                                          │  Transform DB) │
                                          └────────────────┘
```

## Running Locally

```bash
# Each service runs independently
cd service-1-ingestion && uvicorn app.main:app --port 8001 --reload
cd service-2-transform && uvicorn app.main:app --port 8002 --reload
cd service-3-query    && uvicorn app.main:app --port 8003 --reload

# Or all at once with Docker Compose (added later)
docker-compose up
```

## Tech Stack

- **FastAPI** — HTTP framework
- **SQLite** — per-service database (no shared state)
- **httpx** — async HTTP client for service-to-service calls
- **Docker Compose** — local orchestration
