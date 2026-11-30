# MPLADS Risk Intelligence Platform (SIH26102)

AI-powered risk intelligence, anomaly detection and early-warning platform for projects funded under
the Members of Parliament Local Area Development Scheme (MPLADS). Built for Smart India Hackathon 2026.

The platform scores every project on explainable risk factors, surfaces the highest-risk ones in a
review queue, and gives officers a case workspace to investigate and close out flagged projects.

## Features

- **Explainable risk engine** - seven detectors feed a weighted score, and every score comes with the
  factors that produced it. Scores are immutable: each recompute creates a new run instead of overwriting history.
- **Detectors** - cost deviation, progress vs. expenditure mismatch, delay/stall, payment anomaly,
  peer-group deviation, ML anomaly detection (scikit-learn) and duplicate-project similarity.
- **Role-based access control** - national, state and district scopes for admins, officers, reviewers and auditors.
- **Case workspace** - open cases from alerts, track status, comment, and generate a case brief.
- **Import console** - upload, preview and confirm bulk project data.
- **Map intelligence** - projects plotted by location and colored by risk level.
- **Audit and compliance views** - an audit trail of actions and compliance reporting.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy 2, Alembic, Pydantic v2 |
| Database | MySQL 8 |
| Auth | JWT (python-jose), Argon2 password hashing (passlib) |
| ML / data | scikit-learn, pandas, NumPy |
| Frontend | React 19, Vite, Tailwind CSS 4, React Router, TanStack Query, Recharts, Leaflet |
| Testing | pytest |

## Screens

| Screen | Route |
|---|---|
| Login | `/login` |
| Executive dashboard | `/dashboard` |
| Risk queue | `/queue` |
| Project risk profile | `/projects/:id` |
| Map intelligence | `/map` |
| Import console | `/import` |
| Cases | `/cases`, `/cases/:id` |

## Getting started

### Prerequisites
- Python 3 (3.10+ recommended)
- Node.js 20+
- MySQL 8

### Backend
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# create a .env file (see "Configuration" below), then:
alembic upgrade head
python3 -m app.seeds.generate_synthetic_data   # deterministic synthetic dataset
python3 -m app.seeds.seed_users                # local demo users (development only)
python3 -m uvicorn app.main:app --reload       # http://127.0.0.1:8000
```

### Frontend
```bash
npm install
npm run dev        # http://localhost:5173
```
The Vite dev server proxies `/api/*` to `http://127.0.0.1:8000`, so start the backend first.
Local demo accounts are defined in `seed_users.py` and are for development only.

### Tests
```bash
pytest
```

## Configuration

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | SQLAlchemy URL, e.g. `mysql+pymysql://user:pass@localhost:3306/sih26102` |
| `JWT_SECRET_KEY` | Secret used to sign tokens - use a long random value |
| `JWT_ALGORITHM` | Token signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Access token lifetime |
| `CORS_ORIGINS` | Comma-separated allowed origins (default `http://localhost:5173`) |

Never commit your `.env` file.

## Production build
```bash
npm run build      # outputs to dist/
```

## Roadmap
- Dedicated analytics endpoint so dashboard KPIs are computed server-side instead of in the browser
- Pagination for the risk queue and case lists
- Visible indicator for projects missing location data on the map
- Global toast notifications for mutations (recompute, status change, comments)
- Screenshots and a short demo video in this README

## Context
Developed for Smart India Hackathon 2026 (problem statement SIH26102).
