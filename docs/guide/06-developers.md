# For developers

[Overview](../../README.md) · [Why EduAI](01-why.md) · [Who it's for](02-who.md) · [What it does](03-features.md) · [How it's designed](04-design.md) · [Data & trust](05-trust.md) · **▸ For developers**

---

📖 Code-level wiki: [deepwiki.com/OCTehckie18/EduAI_Suite_v2](https://deepwiki.com/OCTehckie18/EduAI_Suite_v2)

## Repository map

| Path | What it is | Dev port |
|---|---|---|
| `apps/teacherbuddy/` | Teacher portal | 5173 |
| `apps/edugames/` | Student portal | 5174 |
| `apps/eduai/` | Master Admin portal | 5175 |
| `apps/landing/` | Front door that routes users to their portal | 5176 |
| `apps/shared/` | Theme, branding and university-profile code used by every portal | — |
| `backend/` | Django 5.1 + DRF API (REST under `/api/v1/`, websockets under `/ws/`) | 8000 |
| `business/` | Vendor marketing site and console (separate stack, see `business/README.md`) | — |
| `deploy/prod/` | Production Docker setup for one university, plus backups | — |
| `deploy/loadtest/` | Exam-day load test | — |
| `docs/` | PRD, architecture, security, test plan, design and dated plans | — |

## Tech stack

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS v4, TanStack Query, Zustand, Framer Motion, Vitest
- **Backend:** Python 3.12, Django 5.1, Django REST Framework, Channels and Daphne (websockets), Celery
- **Data:** PostgreSQL 16 and Redis 7. Local development can fall back to SQLite and an in-memory cache.
- **Integrations:** Groq LLM API, Google OAuth and Google Calendar, Supabase Storage, SMTP

## Backend modules (`backend/apps/`)

| Area | Apps |
|---|---|
| Identity and institution | `accounts`, `institution`, `master_admin`, `vendor_api` |
| Teaching | `classrooms`, `assignments`, `lessons`, `announcements`, `appointments`, `calendar_app`, `mail` |
| Assessment | `exams`, `quizzes`, `omr`, `forms_app`, `reports` |
| Engagement | `games`, `slido`, `trello_app`, `analytics` |
| AI and shared | `ai_chat`, `core` |

Module switches live in `backend/apps/institution/modules.py`. A switched-off module returns 404 from its API paths.

## Quick start

### Option A: Docker

```bash
cp .env.example backend/.env   # then fill in the keys you need
docker compose up --build
```

This starts PostgreSQL, Redis, the API on http://localhost:8000, the Celery and calendar workers, and all four portals on ports 5173–5176. Migrations run automatically.

### Option B: Run locally without Docker

**Backend** (SQLite and an in-memory cache by default, so PostgreSQL and Redis are optional):

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
cp ../.env.example .env        # set USE_SQLITE_FALLBACK=False to use PostgreSQL + Redis
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver     # http://localhost:8000
```

**Each portal**, in its own terminal:

```bash
cd apps/teacherbuddy   # or apps/edugames, apps/eduai, apps/landing
npm install
npm run dev
```

Health check: http://localhost:8000/api/v1/health/

## Environment variables

All of them are listed in [`.env.example`](../../.env.example). The backend reads `backend/.env`.

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY`, `JWT_SECRET_KEY` | Signing keys (required in production) |
| `DATABASE_URL`, `REDIS_URL` | PostgreSQL and Redis connections |
| `GROQ_API_KEY` | AI features |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `CALENDAR_TOKEN_KEY` | Google sign-in and calendar sync ([setup guide](../google-calendar-setup.md)) |
| `SUPABASE_*` | Presentation file storage |
| `SMTP_*` | Outgoing mail |
| `CORS_ALLOWED_ORIGINS` | Portal origins allowed to call the API |

## Testing

```bash
cd backend && python manage.py test        # backend
cd apps/teacherbuddy && npm test            # a portal (also edugames, landing)
```

CI ([`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)) runs Django checks and tests, builds and tests every portal, and fails if a specific university's name is hard-coded in product code.

## Deployment

One university = one installation. [`deploy/prod/`](../../deploy/prod/README.md) has the production Compose file (gunicorn API, Daphne realtime, workers, PostgreSQL, Redis), Caddy TLS, an nginx edge and a backup script. Production settings refuse to start without secret keys and allowed hosts.

## Further reading

[PRD](../PRD.md) · [Architecture](../ARCHITECTURE.md) · [Security](../SECURITY.md) · [Test plan](../TEST_PLAN.md) · [Design system](../DESIGN.md) · [Plans](../plans/)

---

← [Data & trust](05-trust.md) · Back to [Overview](../../README.md)
