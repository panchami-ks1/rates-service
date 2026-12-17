# Freight Rates Service

A containerized **Flask** REST API backed by **PostgreSQL** and **Redis** that computes daily average freight shipping prices between ports or nested geographic regions. Uses PostgreSQL **recursive Common Table Expressions (CTEs)** to resolve region hierarchies into port codes and **Flask-Caching (Redis)** to cache query-string-specific responses.

---

## Key Features

- **Hierarchical Region Resolution:** Accepts either 5-character port codes (e.g., `CNSGH`) or region slugs (e.g., `north_europe_main`) and recursively traverses `regions(slug, parent_slug)` via `WITH RECURSIVE` to collect all leaf ports.
- **Minimum Sample Threshold & Contiguous Time Series:** Calculates rounded daily average prices (`ROUND(AVG(price))`) using `GROUP BY day HAVING COUNT(price) >= 3`, and fills in every date across `[date_from, date_to]` with `null` when fewer than 3 price points exist.
- **Query-Aware Redis Caching:** Caches `GET /rates` responses in Redis keyed by full query string (`CACHE_DEFAULT_TIMEOUT=300` seconds).
- **Parameterized SQL:** Uses parameterized `psycopg2` queries to prevent SQL injection across both recursive CTE lookups and dynamic port `IN` filters.
- **OpenAPI Contract & Containerized Workflow:** Includes an OpenAPI 3.0.3 specification ([`assets/api-spec.yml`](./assets/api-spec.yml)), `Dockerfile`, `docker-compose.yml`, `Makefile`, and mocked `pytest` unit tests.

---

## Architecture

![Project Architecture Diagram](./assets/project_architecture_diagram.jpeg)

```mermaid
flowchart LR
    Client["Client"] -->|"GET /rates?date_from=...&date_to=...&origin=...&destination=..."| API["Flask API (port 8080)"]
    API -->|"1. Cache lookup (query_string=True, TTL 300s)"| Redis[("Redis Cache")]
    API -->|"2. Cache miss -> Recursive CTE + Daily Avg SQL"| PG[("PostgreSQL (regions, ports, prices)")]
```

### Request Lifecycle
1. `Flask-Caching` checks Redis for the exact query string; on a hit, returns the cached JSON response immediately.
2. On a miss, `Validator.validate_input_arguments()` verifies all 4 query parameters exist and conform to `YYYY-MM-DD`.
3. `RateService.get_ports()` resolves `origin` and `destination` — returning `[CODE]` directly for 5-character port codes or executing a recursive CTE over `regions` and `ports` for region slugs.
4. `RateService.get_average_price()` queries `prices` for matching origin/destination port pairs within the date range (`HAVING COUNT(price) >= 3`) and constructs a contiguous day-by-day response array.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **API Framework** | Python `3.9`, Flask `3.0.3` |
| **Database** | PostgreSQL (`psycopg2-binary==2.9.9`, pre-seeded image `panchami34/ratestask`) |
| **Caching** | Redis (`redis==5.0.8`, `Flask-Caching==2.3.0`) |
| **API Spec & Docs** | OpenAPI `3.0.3` ([`assets/api-spec.yml`](./assets/api-spec.yml)) |
| **Testing & Tooling** | `pytest==7.1.2`, Docker, Docker Compose, GNU `Makefile` |

---

## Project Structure

```text
rates-service/
├── assets/
│   ├── api-spec.yml                     # OpenAPI 3.0.3 specification
│   └── project_architecture_diagram.jpeg
├── src/
│   ├── app.py                           # Flask entrypoint, Redis cache setup, /rates route & error handlers
│   ├── config/config.py                 # Environment-backed configuration
│   ├── services/service.py              # PostgreSQL recursive CTE & daily average aggregation logic
│   └── validators/validator.py          # Query parameter & YYYY-MM-DD date validation
├── tests/
│   ├── service/test_service.py          # Unit tests for RateService (mocked psycopg2)
│   └── validator/test_validator.py      # Unit tests for input validation
├── Dockerfile
├── docker-compose.yml
├── Makefile
└── requirements.txt
```

---

## API Reference

See [`assets/api-spec.yml`](./assets/api-spec.yml) for the OpenAPI contract.

### `GET /rates`

Returns daily average freight prices for the requested date range and origin/destination pair.

**Query Parameters (all required):**

| Parameter | Format / Example | Description |
| :--- | :--- | :--- |
| `date_from` | `YYYY-MM-DD` (e.g., `2016-01-01`) | Inclusive start date |
| `date_to` | `YYYY-MM-DD` (e.g., `2016-01-10`) | Inclusive end date |
| `origin` | Port code or region slug (e.g., `CNSGH`) | Origin 5-char port code or region slug |
| `destination` | Port code or region slug (e.g., `north_europe_main`) | Destination 5-char port code or region slug |

**Example Request:**

```bash
curl "http://localhost:8080/rates?date_from=2016-01-01&date_to=2016-01-10&origin=CNSGH&destination=north_europe_main"
```

**Example Response (`200 OK`):**

```json
[
  { "day": "2016-01-01", "average_price": "1112" },
  { "day": "2016-01-02", "average_price": "1112" },
  { "day": "2016-01-03", "average_price": null },
  { "day": "2016-01-04", "average_price": "1125" }
]
```

**Error Responses:**
- `400 Bad Request` — Missing required parameters or invalid `YYYY-MM-DD` date format.
- `404 Not Found` — Unknown route.
- `500 Internal Server Error` — Unhandled server/database error.

---

## Environment Variables

Configured in `src/config/config.py` (all have defaults and are wired in `docker-compose.yml`):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `DATABASE_URL` | `postgresql://postgres:ratestask@localhost:5432/ratestask` | PostgreSQL connection URI |
| `CACHE_TYPE` | `redis` | `Flask-Caching` backend type |
| `CACHE_REDIS_HOST` | `localhost` | Redis host (`redis` in Docker Compose) |
| `CACHE_REDIS_PORT` | `6379` | Redis port |
| `CACHE_DEFAULT_TIMEOUT` | `300` | Default cache TTL in seconds |

---

## Getting Started

### Prerequisites
- Docker & Docker Compose
- *(Optional)* GNU `make`

### Build & Run with Docker Compose

```bash
git clone https://github.com/panchami-ks1/rates-service.git
cd rates-service

# Build and start web (port 8080), PostgreSQL (pre-seeded), and Redis
make build-run
# or:
docker-compose up --build -d
```

Other `Makefile` commands:

| Command | Equivalent | Description |
| :--- | :--- | :--- |
| `make build` | `docker-compose build` | Build service images |
| `make run` | `docker-compose up -d` | Start services in detached mode |
| `make build-run` | `docker-compose up --build -d` | Rebuild and start services |
| `make stop` | `docker-compose down` | Stop and remove containers |
| `make test` | `docker-compose run test` | Run tests inside Docker |

---

## Testing

The unit tests mock PostgreSQL connections (`unittest.mock`), so they can run locally without a live database:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=. pytest -v
```

*(Note: When running tests via Docker, `docker-compose.yml` currently sets `PYTHONPATH=. pytest` on the `test` service environment line; fix that to `PYTHONPATH=.` before using `make test`.)*

---

## Database Schema Overview

The PostgreSQL container uses the pre-seeded Docker image `panchami34/ratestask` containing three tables:
- `regions(slug, parent_slug)` — Hierarchical geographic regions.
- `ports(code, parent_slug)` — 5-character port codes mapped to parent regions.
- `prices(day, orig_code, dest_code, price)` — Daily freight rate records.

---

## Known Limitations & Future Improvements

- **Connection Management:** Switch from per-request `psycopg2.connect()` to a context-managed connection pool (`psycopg2.pool`) to ensure connections and cursors are always closed cleanly.
- **Production WSGI Server:** Replace `flask run` in `Dockerfile` with Gunicorn and remove the deprecated `FLASK_ENV=development` variable.
- **Error Status & Caching Behavior:** Return HTTP `404`/`400` (rather than `200`) when an unknown region resolves to zero ports, avoid caching error responses in Redis, and validate `date_from <= date_to`.
- **Type Consistency:** Cast `CACHE_REDIS_PORT`/`CACHE_DEFAULT_TIMEOUT` to `int` from env vars, and serialize `average_price` as an integer to match [`assets/api-spec.yml`](./assets/api-spec.yml).
- **Schema Reproducibility:** Commit SQL schema/seed migrations to the repository rather than relying solely on a pre-seeded external Docker image.
