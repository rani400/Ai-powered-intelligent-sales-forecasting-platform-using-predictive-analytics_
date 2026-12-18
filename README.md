# SalesGenie AI

**AI-Powered Intelligent Sales Forecasting Platform Using Predictive Analytics**

SalesGenie AI is a Python-based sales lead management and decision-support platform. It turns recorded lead details into explainable intelligence, review-only outreach drafts, lead scores and CRM-ready data.

> **Important:** The ML model is trained on **synthetic demonstration data** and is not validated real sales-performance software. The platform does not verify companies, send email, or produce real-world sales forecasts. See [Known limitations](#known-limitations).

Repository: https://github.com/rani400/Ai-powered-intelligent-sales-forecasting-platform-using-predictive-Analytics (branch: `main`)

---

## Contents

1. [Features](#features)
2. [Technology stack](#technology-stack)
3. [Project structure](#project-structure)
4. [Quick start](#quick-start)
5. [Configuration](#configuration)
6. [API overview](#api-overview)
7. [Machine learning](#machine-learning)
8. [Testing](#testing)
9. [Security](#security)
10. [Known limitations](#known-limitations)
11. [Known defects and roadmap](#known-defects-and-roadmap)
12. [Documentation](#documentation)

---

## Features

| Module | What it does |
|---|---|
| **1. Lead Management** | Lead CRUD, search, filtering, pagination, CSV import (`reject`, `skip` or `update_existing` duplicate policy), duplicate detection |
| **2. Lead Intelligence** | Evidence-bounded analysis of stored lead fields, qualification score and band, saved insights. No external company lookup |
| **3. AI Outreach** | Review-only email drafts (tone, goal, length). Uses an OpenAI-compatible provider when configured, otherwise a local template. Drafts are never sent |
| **4. Lead Scoring** | Explainable 0-100 priority score, a separate demonstration conversion probability, and a next-best-action recommendation |
| **5. CRM and Conversation Intelligence** | Salesforce and HubSpot field mapping and preview, controlled live sync with audit logs, conversation summaries, sales activities, deal-stage utilities |
| **Authentication** | Local login, sessions, Google OAuth, access requests, role checks and administrator approval |
| **HubSpot integration** | OAuth, webhooks, synchronization, reconciliation and job retries. Live operation is off unless explicitly configured |
| **Analytics and UI** | Lead summary and response-time endpoints; Streamlit screens for leads, intelligence, outreach, scoring, CRM and access |

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | Python, Streamlit, Pandas |
| REST API | FastAPI, Uvicorn, Pydantic |
| Database | SQLite (default), PostgreSQL via SQLAlchemy and Psycopg |
| Persistence | SQLAlchemy 2, Alembic migrations (0001-0008) |
| Machine learning | scikit-learn, Pandas, NumPy, Joblib |
| Text generation (optional) | OpenAI-compatible provider (for example Groq); local template fallback |
| Testing | pytest, FastAPI TestClient, HTTPX, Locust (load) |
| Deployment | Docker, Docker Compose, Windows batch scripts |

## Project structure

```text
app/
  main.py                 FastAPI entry point
  auth.py, google_auth.py, access_management.py
  database.py, config.py
  routers/                Modules 1-5, analytics
  services/               Business logic
  models/                 SQLAlchemy entities
  schemas/                Pydantic request/response models
  ml/                     Training, preprocessing, prediction
  api/hubspot_routes.py   HubSpot OAuth, webhook, sync APIs
  integrations/hubspot/   Client, mapper, sync implementation
  workers/                Sync and bridge workers
frontend/
  Home.py                 Streamlit entry point
  pages/, components/
migrations/versions/      Alembic migrations
data/                     CSV examples and synthetic training data
artifacts/                Trained demo model and metrics
tests/                    Backend and behavior tests
qa_reports/, QA_Final_Validation/, QA_Milestone_4/, aiml_reports/
docs/                     Architecture and technical documents
```

`app/schemas.py` and `app/services.py` are legacy files shadowed by the `app/schemas/` and `app/services/` packages and are candidates for removal.

## Quick start

### Prerequisites

- Python 3.12 (recommended)
- Windows PowerShell or Command Prompt (batch scripts provided)
- Optional: PostgreSQL or Docker

### 1. Create the environment

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install --upgrade pip
.venv\Scripts\python.exe -m pip install -r requirements.txt
copy .env.example .env
```

### 2. Run database migrations

```powershell
.venv\Scripts\python.exe -m alembic upgrade head
.venv\Scripts\python.exe -m alembic current
```

Run migrations before starting the app. Do not rely on `create_all()` in production.

### 3. Start the backend

```powershell
.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

- Health: http://127.0.0.1:8000/health
- Swagger UI: http://127.0.0.1:8000/docs
- OpenAPI JSON: http://127.0.0.1:8000/openapi.json

### 4. Start the frontend (second terminal)

```powershell
.venv\Scripts\python.exe -m streamlit run frontend/Home.py
```

Open http://localhost:8501. Do not start `frontend.py`; it is a legacy entry point.

You can also use `run_backend.bat` and `run_frontend.bat` (run migrations first).

### Docker

```powershell
docker compose up --build
```

Compose provides PostgreSQL, FastAPI and Streamlit services. Set private credentials in `.env` first.

## Configuration

Settings are read from environment variables and a `.env` file. Use `.env.example` as the reference. Never commit `.env`, tokens or real customer data.

| Group | Examples |
|---|---|
| Database | Database URL (SQLite default `salesgenie.db`, or PostgreSQL) |
| Application | App name, CORS origins, signing key |
| Authentication | Session settings, Google OAuth client ID, secret and callback |
| LLM provider | Provider, endpoint, API key (for example `GROQ_API_KEY`) |
| HubSpot | OAuth credentials, webhook signing, sync settings |
| CRM | Live-sync enablement, administrator key, Salesforce instance URL and token |
| Model | Model and metrics paths |

If no LLM key is set, outreach and conversation summaries fall back to local templates and rule-based extraction.

## API overview

Interactive documentation is at `/docs`. Main groups:

| Area | Endpoints |
|---|---|
| System | `GET /health` |
| Leads | `GET/POST /api/leads`, `POST /api/leads/import`, `GET/PATCH/DELETE /api/leads/{lead_id}` (delete requires admin) |
| Intelligence | `POST /api/intelligence/{lead_id}/analyze`, `GET /api/intelligence/{lead_id}` |
| Outreach | `POST /api/outreach/generate`, `GET /api/outreach/leads/{lead_id}/drafts` |
| Scoring | `POST /api/scoring/{lead_id}/score`, `GET /api/scoring/{lead_id}`, `GET /api/scoring/model/status` |
| CRM | `/api/crm/mappings/{provider}`, `/api/crm/preview/{provider}/{lead_id}`, `/api/crm/sync/{provider}/{lead_id}`, `/api/crm/logs/{lead_id}`, `/api/crm/activities/{lead_id}`, `/api/crm/deal-stages` |
| Conversations | `POST /api/conversations/summarize`, `GET /api/interactions` |
| Others | `/api/auth`, `/api/google`, `/api/access-requests`, `/api/analytics`, `/api/hubspot` and admin routes |

Treat the live Swagger schema as the exact contract for field names and enum values.

### Example: create a lead

```json
POST /api/leads
{
  "company_name": "Northstar Retail",
  "industry": "Retail",
  "contact_name": "Asha Menon",
  "email": "asha@northstar.example",
  "lead_status": "Qualified",
  "company_size": "51-200",
  "engagement_score": 82
}
```

### Example: generate an outreach draft

```json
POST /api/outreach/generate
{
  "lead_id": 1,
  "tone": "Professional",
  "communication_goal": "Discovery call",
  "email_length": "Medium"
}
```

## Machine learning

The Module 4 classifier demonstrates **lead-conversion classification**. It is not a revenue forecast.

- **Data:** 600 reproducible synthetic rows (`data/sample_training_data.csv`, NumPy seed 42). No real customer data.
- **Features:** industry, company size, lead status, engagement score, has email, has phone, has named contact.
- **Pipeline:** stratified 75/25 split, median and most-frequent imputation, scaling, one-hot encoding, logistic regression (`max_iter=1200`), saved with Joblib. Model version `demo-logreg-v1`.
- **Fallback:** if the artifact is missing or errors, a labeled heuristic (`heuristic_not_ml`) is used. It is coarse and not a calibrated probability.
- **Priority score:** a separate hand-authored 0-100 rules system, not learned by ML.

Held-out synthetic metrics (Milestone 4 clean baseline, 150 test records):

| Metric | Value |
|---|---:|
| Accuracy | 64.67% |
| Balanced accuracy | 57.07% |
| Precision | 47.22% |
| Recall | 33.33% |
| F1 | 39.08% |
| ROC-AUC | 0.6803 |
| Brier score | 0.2083 |

The 85% accuracy target is **not** achieved. A tuned candidate was evaluated and rejected (higher recall, but more false positives and worse probability quality).

Recreate the demo model:

```powershell
python -m data.generate_demo_data
python -m app.ml.train
python -m pytest tests/ -q
```

## Testing

```powershell
.venv\Scripts\python.exe -m pytest tests/ -q
.venv\Scripts\python.exe -m pytest tests/ --cov=app --cov-report=term-missing
```

Latest gap-audit evidence: **182 tests passed, 0 failed**; combined coverage about **73%** (statement 77.26%, branch 53.63%). Coverage figures are historical; re-run them on the current commit before making release claims.

QA evidence is in `qa_reports/`, `QA_Final_Validation/` and `QA_Milestone_4/` (regression, frontend, end-to-end, security and Locust load tests).

## Security

Existing controls: local authentication and role checks, Google OAuth state handling, administrator guards for sensitive operations, CRM live sync disabled by default and requiring explicit confirmation, CSV upload size limits, sanitized upstream CRM errors, and no secrets in CRM audit logs.

Still required before production: a secret manager, HTTPS/TLS, session and cookie hardening, CSRF protection where needed, object-level authorization tests, rate limiting, security logging, encrypted backups, credential rotation, dependency and container scanning, and a privacy review. CORS is not access control.

## Known limitations

- Lead intelligence uses submitted fields and templates; it does no independent research.
- Outreach drafts are not delivered; there is no send or SMTP endpoint.
- Synthetic model metrics cannot support real-business accuracy claims.
- CRM support is partially complete; Salesforce activity sync, HubSpot engagement sync and deal-stage sync need provider testing.
- SQLite suits local use; validate PostgreSQL for concurrent production writes.
- Cascade deletes rely on database-level `ON DELETE` constraints; verify them on non-SQLite backends.
- No production telemetry, disaster recovery or capacity plan is included.

## Known defects and roadmap

| ID | Defect | Status |
|---|---|---|
| DEF-06 | ML scoring above 5 ms (cold start; warm inference is under 2 ms) | Open |
| DEF-07 | Concurrent load above 5 ms | Open |
| DEF-08 | Model accuracy below 85% (synthetic data) | Open |
| DEF-09 | HubSpot bridge worker coverage gap (180 uncovered statements) | Open |

Roadmap: real labeled data and temporal validation, probability calibration, finish CRM activity and deal sync, authentication hardening, remove legacy `schemas.py` and `services.py`, browser automation tests, durable queue-based reconciliation, per-node timing and timeout budget (5 s worst case), and email sending only after consent and transport controls exist.

## Documentation

| Document | Purpose |
|---|---|
| `docs/SRS.md` | Initial requirements draft |
| `docs/ARCHITECTURE.md` | Runtime topology and decisions |
| `docs/DATABASE_SCHEMA.md` | Entities and migrations |
| `docs/API_CONTRACTS.md` | REST contract summary |
| `docs/ML_METHODOLOGY.md` | Synthetic model methodology and metrics |
| `docs/crm-api-documentation.md` | CRM API implementation notes |
| `README_MODULE5.md` | Module 5 and CRM overlay |
| `START_HERE.md`, `GOOGLE_AUTH_SETUP.md`, `TIMING_README.md` | Setup and timing references |

Where older README or SRS text describes only Modules 1-4, treat the source code and migration state as the implementation authority.
