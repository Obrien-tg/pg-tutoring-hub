# PG Tutoring Hub

Django + React/Vite tutoring platform for Patience Gwanyanya.

## Overview

PG Tutoring Hub supports multi-role workflows (Teacher / Student / Parent) for managing educational materials, assignments, progress tracking, and communication.

The project is transitioning selected UI surfaces to a modern React SPA (Vite + Tailwind + React Query + React Hook Form + Zod) while keeping a solid Django backend and REST API.

## Tech Stack

- **Backend**: Django 5.2.7, PostgreSQL, Django REST Framework, Channels (ready for Redis)
- **Frontend SPA**: React 19, Vite, TypeScript, Tailwind CSS v4, TanStack Query, React Router
- **Auth & Security**: Custom user model, django-axes, optional CSP, Clerk JWT support, file validation, environment-driven secrets
- **Infra**: Docker, docker-compose, Render blueprint, WhiteNoise, Gunicorn

## Quick Start

See [`docs/README.md`](docs/README.md) for the full developer guide and [`DEPLOYMENT.md`](DEPLOYMENT.md) for production.

```bash
# Backend
cd backend
python -m venv venv && source venv/bin/activate
pip install -r ../requirements.txt
# set up .env from .env.example
python manage.py migrate
python manage.py runserver

# Frontend
cd frontend
npm ci
npm run dev
```

## Project Structure

- `backend/` — Django project (`pg_hub`), apps (`users`, `hub`, `dashboard`, `chat`, `api`, `core`)
- `frontend/` — Vite + React SPA
- `docs/` — Detailed documentation
- `static/` — Legacy/static assets
- Deployment: `Dockerfile`, `docker-compose.yml`, `render.yaml`

## Key Features

- Role-based dashboards and permissions
- Materials hub with file/external-link support and validation
- Assignment creation, submission, grading, and revision flow
- Student progress tracking
- Parent–child linking and parent dashboard
- Chat (HTTP today; Channels/Redis ready)
- Security hardening (P0 fixes landed)

## Status

Active development. Recent work includes SPA slices for login, student dashboard, materials, assignments, chat, and parent progress views, plus production readiness (Resend email, media strategy notes, security audit).

---

For full documentation see the [`docs/`](docs/) folder and deployment guide.
