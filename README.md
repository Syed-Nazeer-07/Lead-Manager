<div align="center">

  <h1>Leadspace</h1>
  <p><strong>A focused lead-management application.</strong></p>
  <p>Capture prospects, organize follow-ups by status, and maintain a searchable sales pipeline.</p>
  <p><a href="#local-setup">Quick start</a> &nbsp;·&nbsp; <a href="#rest-api">API reference</a> &nbsp;·&nbsp; <a href="#assumptions-and-scope">Project scope</a></p>
  <p><sub>React · Vite · Express · PostgreSQL · SQLite</sub></p>
</div>

---

## Overview

Leadspace is a full-stack implementation of the Meru Technosoft Full Stack Developer screening assignment. It prioritizes a reliable lead lifecycle, explicit backend validation and a responsive interface with meaningful loading, empty and error states.

## Features

| Area | Functionality |
| --- | --- |
| Lead records | Create, view, edit and delete leads; confirmation before deletion |
| Pipeline | Live counts by status, search by name/email/company, status filters, sortable paginated results |
| Validation | Client and server validation of contact details, source and status |
| Interface | Mobile-friendly tables/cards, accessible forms and keyboard-closeable dialogs |
| Persistence | PostgreSQL for hosting, automatic SQLite setup locally, indexed parameterized queries |
| Tests | API integration coverage for CRUD, validation, filtering, pagination and status counts |

> [!IMPORTANT]
> This is a single-user take-home MVP, not a multi-tenant CRM. The shared hosted preview has no authentication; only fictional contact records should be used.

## Architecture

```mermaid
flowchart LR
  U[React interface] --> A[Express REST API]
  A --> V[Validation and query layer]
  V --> L[(Local SQLite)]
  V --> P[(Hosted PostgreSQL)]
```

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | React 19 + Vite 8 | Fast, component-based UI; small bundle and straightforward development |
| Backend | Node.js + Express 5 | Simple REST API with predictable middleware and error handling |
| Database | PostgreSQL on Render / SQLite locally | Persistent hosted storage and easy local development |
| UI | Custom CSS + Lucide React | Responsive design without a heavy component framework |
| Tests | Node.js built-in test runner | Lightweight API integration coverage |

**Prerequisite:** Node.js **22.16+** and npm. SQLite is provided through `node:sqlite`, which may print an experimental warning on Node 22; newer Node 24 versions reduce that concern.

## Local setup

```bash
git clone https://github.com/Syed-Nazeer-07/Lead-Manager.git
cd Lead-Manager
npm install
npm run dev
```

- Frontend: http://localhost:5173
- API: http://localhost:4000/api/health

The database is created automatically at `./data/leads.sqlite` when the backend first runs. **Do not commit** local database files or `.env` files. The app starts with an empty pipeline by design.

Note: the backend reads `PORT` and `DB_PATH` from process environment variables. `.env.example` documents supported variables; it is not automatically loaded. For non-default settings, export environment variables before starting the app.

## Build and test

```bash
npm test           # API integration tests (temporary isolated SQLite database)
npm run build      # Production frontend build
npm start          # Serve API and built frontend on port 4000
```

## REST API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Server health |
| GET | `/api/meta` | Allowed sources and statuses |
| GET | `/api/leads` | Paginated list; `search`, `status`, `sort`, `page`, `pageSize` |
| GET | `/api/leads/stats` | Total and counts by status |
| GET | `/api/leads/:id` | Get a lead |
| POST | `/api/leads` | Create a lead |
| PUT | `/api/leads/:id` | Update a lead |
| DELETE | `/api/leads/:id` | Delete a lead |

Lead payload example:

```json
{
  "name": "Aisha Khan",
  "email": "aisha@example.com",
  "phone": "+91 98765 43210",
  "company": "Aurora Labs",
  "source": "Referral",
  "status": "New"
}
```

Allowed sources: `Website`, `Referral`, `LinkedIn`, `Cold Outreach`, `Other`. Allowed statuses: `New`, `Contacted`, `Qualified`, `Lost`.

Successful creation returns **201**, deletion **204**; invalid input returns **422** with field errors, invalid query parameters **400**, and missing leads **404**.

## Assumptions and scope

- This is a **single-user** take-home MVP; authentication and permissions are intentionally deferred because they are optional in the assignment.
- Leads may share an email address (different campaigns or contacts can reference the same address).
- Server-side sorting uses a fixed allowlist, and SQL values are parameterized.
- Leads are initially empty; no fabricated demo records are inserted.
- Hosting uses `DATABASE_URL` for PostgreSQL; local development uses SQLite. The public demo is shared, unauthenticated, and must be used with fictional leads only. Render's free PostgreSQL instance expires December 22, 2026.

## Improvements with more time

1. Authentication with per-user authorization, hashed passwords, and sessions.
2. Production deployment with PostgreSQL, a migration system, backups, and observability.
3. E2E browser tests and keyboard focus trapping in dialogs.
4. Import/export CSV, duplicate detection, and richer follow-up activity history.

## Hosting

The React UI and Express API are served together by a Render Node web service using a free managed PostgreSQL database. Build: `npm install --include=dev --no-audit --no-fund && npm run build`; start: `npm start`. Set `DATABASE_URL` on the Render service using the database's internal connection URL and `VITE_PUBLIC_DEMO=true` at build time. Never commit connection secrets.
