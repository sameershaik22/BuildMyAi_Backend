# BuildMyAI — Backend API

A FastAPI backend for an AI consultation workflow. The current API provides account registration and login, consultation booking, booking retrieval, and booking summary statistics.

## Technology

- Python
- FastAPI
- SQLAlchemy
- SQLite by default, with a configurable database URL
- Pydantic
- Passlib with bcrypt password hashing
- Uvicorn

## API overview

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Basic API health response |
| POST | `/api/register` | Register a user |
| POST | `/api/login` | Authenticate a user |
| GET | `/api/all-bookings` | Retrieve consultation bookings |
| POST | `/api/book` | Create a consultation booking |
| GET | `/api/bookings/summary` | Return total, daily, weekly, and monthly booking counts |

Interactive API documentation is available at `/docs` while the server is running.

## Run locally

### 1. Create a virtual environment

```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS / Linux
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment

Create a local `.env` file based on `.env.example`. Set `DATABASE_URL` to the database you intend to use. Keep real credentials out of version control.

### 4. Start the API

```bash
uvicorn main:app --reload
```

The API is available at [http://127.0.0.1:8000](http://127.0.0.1:8000), with Swagger UI at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

## Repository contents

- `main.py` — FastAPI application, SQLAlchemy models, and route handlers.
- `database.py` — database setup and session utilities.
- `improved_booking.ts` — TypeScript booking-related implementation.
- `requirements.txt` — Python dependencies.
- `.env.example` — environment configuration template.

## Security and production notes

This repository is a development-stage backend. Before production use, review authentication/session design, authorization for booking administration, CORS origins, input validation, database migrations, and secret management. Do not expose a public all-bookings endpoint without appropriate access control.
