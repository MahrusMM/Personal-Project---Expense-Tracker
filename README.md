# M Budget — Full-Stack Personal Finance Tracker

A personal expense-management web app for tracking income, expenses, categories, and budgets, with interactive reporting dashboards.

> **Portfolio status:** This repository documents an existing student project. It is under active review for correctness, security, testing, and deployment readiness; it is **not** presented as production-ready.

## What it does

- Register and sign in to an account
- Record and view expenses and income
- Organize expenses by category and subcategory
- Create budgets and review spending summaries
- Explore dashboard and report views with charts
- Switch between light and dark themes

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, Axios, Chart.js |
| Backend | Python, FastAPI, Pydantic |
| Persistence | PostgreSQL, SQLAlchemy |
| Authentication | Password hashing with Passlib/bcrypt; signed JWT bearer tokens |

## Architecture

```text
Browser
  React pages / components
       |
       | Axios HTTP requests, JSON + JWT Authorization header
       v
  FastAPI router modules
       |-- /auth
       |-- /expenses
       |-- /income
       |-- /categories and /subcategories
       |-- /budgets
       |-- /reports
       |
       v
  SQLAlchemy models and sessions
       |
       v
    PostgreSQL
```

The frontend lives in `frontend/`. The FastAPI app starts in `backend/main.py`, where routers are registered. Database tables and relationships are defined in `backend/models.py`; request and response schemas are in `backend/schemas.py`. Authentication helpers live in `backend/security.py`.

### Example: adding an expense

1. The user submits the form in `frontend/src/pages/Expenses.tsx`.
2. Its handler makes `POST /expenses/` using the Axios client in `frontend/src/lib/api.ts`.
3. The API client attaches the JWT from browser storage, if present.
4. FastAPI validates the request with `ExpenseCreate`, resolves the authenticated user, and creates an `Expense` SQLAlchemy model.
5. The server commits the database transaction and returns a serialized `ExpenseResponse`.
6. The frontend re-fetches the expense list.

See [the learning guide](docs/LEARNING_GUIDE.md) to trace this flow yourself and understand each layer.

## Run locally

**Requirements:** Python 3, Node.js/npm, and a running local PostgreSQL server. The project has not yet been tested against a pinned dependency matrix. Use a virtual environment.

1. Create a PostgreSQL database named `expense_tracker` (or set the database name you prefer in the connection string).
2. Copy `.env.example` to `.env` at the repository root. Replace the placeholder PostgreSQL password with your **local development database password**. Replace `JWT_SECRET_KEY` with a strong unique random value. Never commit `.env`.
3. Install the backend dependencies and run FastAPI:

   ```bash
   cd backend
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   uvicorn main:app --reload
   ```

4. In a second terminal, start the frontend:

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

5. Open the Vite development URL printed in the terminal (typically `http://localhost:5173`). The backend uses `http://localhost:8000`. FastAPI's API docs are typically at `http://localhost:8000/docs`.

**Local setup note:** `backend/main.py` currently creates tables through SQLAlchemy metadata on startup. There is no database migration workflow yet. The current frontend API URL and backend CORS origins are hardcoded for localhost development.

## Repository structure

```text
backend/
  main.py          FastAPI entry point and router registration
  config.py        Environment-based backend settings
  database.py      SQLAlchemy engine and session dependency
  models.py        Database tables and relationships
  schemas.py       Pydantic request/response shapes
  security.py      Password hashing and JWT helpers
  routers/         Endpoint handlers
frontend/
  src/
    pages/         Dashboard, expenses, income, budgets, reports, auth
    components/    Shared UI
    lib/api.ts     Axios API client
docs/
  LEARNING_GUIDE.md
```

## Known issues and improvement roadmap

- Audit expense updates: `backend/routers/expenses.py` currently reads `expense.description`, but the `ExpenseCreate` schema has no `description` field.
- Review optional subcategories: the frontend can send `null`, while `ExpenseCreate.subcategory_id` is typed as a required integer.
- Validate amounts and category ownership; add backend tests for authentication and per-user data isolation.
- Replace floating-point amounts with a fixed-precision representation appropriate for money.
- Review storing bearer tokens in browser `localStorage` and make authentication protections deployment-ready.
- Add proper migrations, CI, screenshots, a demo deployment, and a reproducible backend dependency lock.

These are tracked learning/refinement opportunities, not claims that they have already been fixed.

## Security note

Database credentials and the JWT secret are now read from environment variables on this **review branch**. **Previously committed secrets remain in the repository's Git history.** Rotate any real or reused credentials and signing keys, then evaluate history cleanup separately. Do not deploy the project using development defaults.

## Author

Built as a computer science portfolio project focused on full-stack engineering, API design, relational databases, authentication, and data visualization.
