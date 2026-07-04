# Multi-Tenant SaaS CRM

Enterprise-grade Multi-Tenant SaaS CRM built with FastAPI, PostgreSQL 17, React 19, Redis, and Celery.

## Features

- **True multi-tenancy** — every record scoped by `company_id` with API-level isolation
- **Super Admin** — company lifecycle, subscriptions, limits, statistics
- **Company Admin** — branding, SMTP, WhatsApp, SMS, templates, master data
- **RBAC** — Company Admin, Sales Manager, Sales Executive, Support, Read Only
- **Customers & Smart Enquiry** — duplicate detection, auto-create flow, timeline
- **Email & WhatsApp** — company-specific SMTP and WhatsApp Business API
- **DNS & Domain** — custom domains, DNS validation, SSL status
- **Global search** — PostgreSQL full-text search, tenant-scoped, &lt; 500 ms target
- **Security** — JWT + refresh tokens, bcrypt, rate limiting, audit trail, OWASP Top 10

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python 3.13+, FastAPI, SQLAlchemy 2.x, Alembic, Pydantic v2 |
| Database | PostgreSQL 17+, connection pooling, FTS, JSONB, partitioning |
| Cache / Jobs | Redis, Celery |
| Frontend | React 19, TypeScript, MUI, React Query, Redux Toolkit |
| Infra | Nginx, Docker Compose, SSL |

## Project Structure

```
saas-crm/
├── backend/          # FastAPI clean architecture
├── frontend/         # React 19 SPA
├── nginx/            # Reverse proxy & SSL
├── docs/             # Architecture, API, security, deployment
├── scripts/          # Ops helpers
└── docker-compose.yml
```

## Quick Start (Docker)

```bash
docker compose up -d --build
```

- API: http://localhost:8000/docs
- App: http://localhost:3000
- Default Super Admin: `superadmin@saas-crm.local` / `ChangeMe@123!`

## Local Development

### Backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux:   source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Workers

```bash
cd backend
celery -A app.workers.celery_app worker -l info
celery -A app.workers.celery_app beat -l info
```

## Documentation

| Document | Path |
|----------|------|
| High-Level Architecture | [docs/architecture/high-level-architecture.md](docs/architecture/high-level-architecture.md) |
| Low-Level Design | [docs/architecture/low-level-design.md](docs/architecture/low-level-design.md) |
| ER Diagram | [docs/architecture/er-diagram.md](docs/architecture/er-diagram.md) |
| API Spec | [docs/api/api-specifications.md](docs/api/api-specifications.md) |
| Security Checklist | [docs/security/security-checklist.md](docs/security/security-checklist.md) |
| Linux Deployment | [docs/deployment/linux-deployment.md](docs/deployment/linux-deployment.md) |
| Windows Deployment | [docs/deployment/windows-deployment.md](docs/deployment/windows-deployment.md) |
| Production Checklist | [docs/deployment/production-checklist.md](docs/deployment/production-checklist.md) |

## License

Proprietary — internal enterprise use.
