# Dark Web Monitoring Using OSINT and Forensic Analysis for Cybersecurity Enhancement

Production-style monorepo MVP for defensive cybersecurity monitoring across surface web and legally accessible `.onion` pages.

## 1) Architecture Overview

This implementation uses **FastAPI** for backend because the crawler, threat-enrichment pipeline, and optional classifier are Python-native. That removes cross-language orchestration complexity and keeps scan logic cohesive.

### Services

- `api` (FastAPI): auth, RBAC, URL scan APIs, risk scoring, forensic records, dashboard analytics, admin settings.
- `worker` (RQ + Redis): async queue-based scan execution.
- `crawler` (FastAPI microservice): safe fetch, metadata extraction, forms/scripts/links extraction, Tor proxy for `.onion`, optional screenshot via Playwright.
- `web` (React + TypeScript + Tailwind): dashboard and analyst/admin/user workflows.
- `extension` (Chrome MV3): tab monitoring and real-time verdict popup.
- `postgres`: relational persistence.
- `redis`: queue/cache.
- `tor`: legal Tor SOCKS proxy for `.onion` research scans.

## 2) Monorepo Structure

```text
.
├─ apps/
│  ├─ api/
│  │  ├─ app/
│  │  │  ├─ api/v1/endpoints/
│  │  │  ├─ core/
│  │  │  ├─ models/
│  │  │  ├─ schemas/
│  │  │  ├─ services/
│  │  │  ├─ utils/
│  │  │  └─ workers/
│  │  ├─ scripts/
│  │  ├─ Dockerfile
│  │  ├─ requirements.txt
│  │  └─ .env.example
│  ├─ web/
│  │  ├─ src/
│  │  │  ├─ components/
│  │  │  ├─ context/
│  │  │  ├─ lib/
│  │  │  ├─ pages/
│  │  │  └─ types/
│  │  ├─ Dockerfile
│  │  └─ .env.example
│  └─ extension/
│     ├─ manifest.json
│     ├─ background.js
│     ├─ popup.html
│     ├─ popup.js
│     └─ popup.css
├─ services/
│  └─ crawler/
│     ├─ app/main.py
│     ├─ Dockerfile
│     └─ requirements.txt
├─ infra/
│  └─ db/schema.sql
├─ packages/
│  └─ contracts/README.md
├─ docker-compose.yml
└─ .env.example
```

## 3) Core Security Controls

- Input validation and URL normalization.
- SSRF protections (blocks private/loopback/link-local hosts).
- Role-based authorization (`admin`, `analyst`, `end_user`).
- JWT authentication + bcrypt password hashing.
- Security headers + CORS controls.
- SlowAPI rate limiting middleware.
- Tor routing only for `.onion` scans.
- No offensive exploitation logic.

## 4) Features Implemented (MVP)

- Authentication + roles.
- URL submission (manual + extension).
- Threat intel normalization hooks:
  - Google Safe Browsing
  - PhishTank
  - Spamhaus (configurable placeholder integration point)
  - OpenPhish free feed (no API key)
  - URLHaus free feed (no API key)
- Crawler extraction:
  - title/meta/text/forms/scripts/links/hidden links/redirects
  - optional screenshot capture
- Rule-based intent classification with explainable reasons.
- Optional ML risk model pipeline (free, scikit-learn) with train/status/predict APIs.
- Transparent 0-100 risk scoring with severity/confidence/explanation.
- Forensic artifacts and evidence timeline.
- IOC correlation graph API + dashboard page.
- Alerts for high/critical findings.
- Alert notification pipeline (webhooks, Slack webhook, SMTP email).
- Dashboard analytics + trends + category distribution.
- Browser extension real-time scan verdict card + auto-block workflow.
- Dataset pipeline: export training dataset + huge real-data dataset generator.
- Queue backends: RQ and Celery (distributed worker mode).

## 5) Database Schema

SQL schema is in `infra/db/schema.sql` and includes:

- `roles`
- `users`
- `urls`
- `scans`
- `scan_results`
- `threat_sources`
- `threat_source_results`
- `intent_results`
- `forensic_artifacts`
- `alerts`
- `extension_events`
- `audit_logs`

Includes PK/FK constraints, seed data, and index strategy.

## 6) API Documentation

- Swagger: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

OpenAPI export helper:

```bash
cd apps/api
python scripts/export_openapi.py
```

## 7) Quick Start (Docker)

```bash
docker compose up --build
```

Apps:

- Web UI: `http://localhost:5173`
- API: `http://localhost:8000`
- Crawler: `http://localhost:8010`

## 8) Local Dev

### Backend API

```bash
cd apps/api
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Free Local Mode (No Paid APIs, No Crawler Service)

The backend now defaults to a local SQLite database and can auto-fallback to built-in mock crawl data if `services/crawler` is not running.

1. Start API:

```bash
cd apps/api
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

2. Seed free demo data (optional, fills dashboard immediately):

```bash
cd apps/api
python scripts/seed_demo_data.py
```

Demo admin credentials created by the seed script:
- `email`: `admin@example.com`
- `password`: `StrongPass123!`

### Worker

```bash
cd apps/api
python -m app.workers.worker
```

### Celery Worker (Distributed Queue Mode)

```bash
cd apps/api
set QUEUE_BACKEND=celery
celery -A app.workers.celery_app.celery_app worker -Q scan --loglevel=INFO
```

### Crawler

```bash
cd services/crawler
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
uvicorn app.main:app --reload --port 8010
```

### Frontend

```bash
cd apps/web
npm install
npm run dev
```

## 9) Chrome Extension Setup

1. Open `chrome://extensions`
2. Enable Developer mode
3. Click **Load unpacked**
4. Select `apps/extension`
5. Open extension popup and set API base URL (default `http://localhost:8000/api/v1`)

## 10) Example API Calls

### Register

```http
POST /api/v1/auth/register
{
  "email": "admin@example.com",
  "full_name": "Admin User",
  "password": "StrongPass123!",
  "role": "admin"
}
```

### Login

```http
POST /api/v1/auth/login
{
  "email": "admin@example.com",
  "password": "StrongPass123!"
}
```

### Submit URL Scan

```http
POST /api/v1/scans/submit?immediate=true
Authorization: Bearer <token>
{
  "url": "https://example.org",
  "requested_via": "manual"
}
```

### Extension Scan

```http
POST /api/v1/scans/extension/check
{
  "url": "https://example.org",
  "requested_via": "extension"
}
```

## 11) Environment Variables

Main backend env file: `apps/api/.env.example`

Important keys:

- `DATABASE_URL`
- `REDIS_URL`
- `CRAWLER_SERVICE_URL`
- `CRAWLER_FALLBACK_ENABLED`
- `QUEUE_BACKEND`
- `CELERY_BROKER_URL`
- `CELERY_RESULT_BACKEND`
- `JWT_SECRET_KEY`
- `GOOGLE_SAFE_BROWSING_API_KEY`
- `PHISHTANK_APP_KEY`
- `SPAMHAUS_API_KEY`
- `TOR_PROXY_URL`
- `ALERT_WEBHOOK_URLS`
- `SLACK_WEBHOOK_URL`
- `SMTP_HOST`, `SMTP_FROM`, `SMTP_TO`
- `DATASET_EXPORT_DIR`
- `ML_MODEL_DIR`

## 12) Extended Roadmap

- Add Kafka event bus option (Celery pipeline already available).
- Add WHOIS/domain age enrichment provider.
- Add analyst notes table + UI workflows.
- Add PDF forensic export endpoint.
- Add notification center (email/webhook/Slack).
- Add IOC correlation graphs.
- Add ML intent model endpoint with model versioning.
- Add tenant/project isolation for enterprise orgs.

## 13) Legal and Ethical Boundaries

- Use only public/legal data sources.
- `.onion` support is defensive monitoring through Tor only.
- No credential theft, malware deployment, exploitation, or unauthorized access logic.
- Designed for awareness, research, and cybersecurity defense.
