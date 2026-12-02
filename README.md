# Incident Lifecycle Manager

**A self-hosted incident response platform: from the moment a monitor fires to the moment an engineer resolves it, with every step routed, escalated and measured.**

![React 19](https://img.shields.io/badge/React_19-61DAFB?logo=react&logoColor=black)
![NestJS 11](https://img.shields.io/badge/NestJS_11-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL_18-4169E1?logo=postgresql&logoColor=white)
![Prisma 7](https://img.shields.io/badge/Prisma_7-2D3748?logo=prisma&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
![Vault](https://img.shields.io/badge/HashiCorp_Vault-FFD814?logo=vault&logoColor=black)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)

[Features](#features) · [Engineering highlights](#engineering-highlights) · [Architecture](#architecture) · [Quick start](#quick-start) · [Team](#team)

**[Watch the interactive 3D presentation](https://ilm-presentation.vercel.app)**: the alert's journey through the system, told by the four engineers who built it.

![Tour of the app: overview dashboard, incidents, incident timeline, team on-call, delivery log and integrations](docs/screenshots/overview.gif)

---

## The problem

When production breaks, on-call teams lose time in predictable ways. Alerts go unseen. The same alert fires fifty times and gets handled twice. The person paged is on holiday. And afterwards, nobody can say how long the outage lasted or how fast the team responded.

## The solution

Incident Lifecycle Manager puts the whole path in one system:

1. **An alert arrives** from a monitoring tool such as Prometheus.
2. **Duplicates collapse** into a single incident, so there is one thing to work on.
3. **It reaches the right person**: whoever is on call right now, skipping anyone on leave.
4. **Nobody answers? It escalates** automatically, up the on-call chain to the team owner.
5. **Everyone sees it live**, and response metrics (time to acknowledge and time to resolve) are recorded as it happens.

It ships as a single `docker compose up`, with a web application firewall, centralised secrets, monitoring dashboards and automated backups included.

---

## Features

### 🚨 Incident response

| Feature                  | What it does                                                                                                                                                                                                                                        |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Alert ingestion**      | Monitoring tools post alerts with a per-account API key. Pluggable provider adapters normalise each payload (the Prometheus Alertmanager webhook format is included), and every alert is kept with its raw payload in a paginated **delivery log**. |
| **Smart deduplication**  | Repeat alerts for the same problem attach to the open incident instead of creating new ones, even when dozens arrive in the same second.                                                                                                            |
| **Automatic routing**    | New incidents are assigned to the team's current on-call engineer.                                                                                                                                                                                  |
| **Automatic escalation** | Unacknowledged incidents move from the primary on-call to the secondary, then to the team owner, on a timeout each team configures.                                                                                                                 |
| **Incident workspace**   | Status tabs, filters, cursor pagination, and a detail view with a full timeline, notes, reassignment, acknowledge and resolve.                                                                                                                      |
| **Response metrics**     | MTTA and MTTR are captured at the moment of each transition and charted on the Overview dashboard.                                                                                                                                                  |
| **Real-time updates**    | Every change appears on every connected screen instantly, without a refresh.                                                                                                                                                                        |

### 👥 Teams & on-call

| Feature                    | What it does                                                                                                                        |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Team management**        | Create teams, declare the services they own, and set the rotation length and escalation timeout.                                    |
| **On-call rotation**       | Shifts rotate automatically on each team's schedule. Engineers see their current shift and the upcoming ones.                       |
| **Leave-aware scheduling** | Engineers request time off and owners approve or reject it. Approved leave is skipped automatically, so nobody is paged on holiday. |
| **Invitations**            | Owners invite engineers by secure link, and new users join straight into the right team.                                            |
| **Import / export**        | Team data moves in and out as JSON or CSV, with validated uploads.                                                                  |
| **Sort & paginate**        | Server-side sorting and pagination across teams, members and leave requests, with name search on teams.                             |

### 🔐 Security

| Feature                      | What it does                                                                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Authentication**           | Email/password or **Google sign-in** (OAuth 2.0), with short-lived JWTs and refresh tokens in HTTP-only cookies.                                                   |
| **Role-based access**        | `SRE` (team owners) and `ENGINEER` roles, enforced by a global guard, plus per-resource ownership checks.                                                          |
| **Web application firewall** | ModSecurity with the OWASP Core Rule Set, in blocking mode, terminating HTTPS in front of the whole stack. The app, API and Grafana are reachable only through it. |
| **Secrets management**       | HashiCorp Vault is the single source of truth. Each service gets its own token, scoped to only the secrets it needs, and no plaintext secret is written to disk.   |
| **Hashed API keys**          | Ingestion keys are shown once, stored only as SHA-256 hashes, expire, and can be disabled, re-enabled or deleted at any time.                                      |

### 📈 Reliability & observability

| Feature                | What it does                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Monitoring**         | Prometheus metrics for HTTP latency and the database, with Grafana dashboards and alert rules provisioned as code.                                |
| **Status page**        | A public `/status` page that polls the health-check endpoint every 30 seconds.                                                                    |
| **Backups & recovery** | Nightly database backups that can't leave a half-written file, a scripted restore, and a [recovery runbook](infra/database/DISASTER_RECOVERY.md). |
| **Fail-fast config**   | Backend and frontend validate their configuration at startup and refuse to run with a missing or malformed value.                                 |

### 🎨 User experience

| Feature                   | What it does                                                                                                          |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Design system**         | 30 reusable UI components with a shared colour palette defined as CSS custom properties, and a consistent type scale. |
| **Landing & legal pages** | Public landing page with FAQ, Privacy Policy and Terms of Service.                                                    |

---

## Engineering highlights

The hard part of an incident tool is not the screens. It is staying correct when many things happen at once.

### One incident per problem, even under a burst

Monitoring tools often send the same alert several times within a second. A read-then-insert would let two concurrent requests both see "no open incident" and both create one.

The decision is pushed into PostgreSQL instead. Each alert gets a fingerprint, a SHA-256 hash of its normalised provider, service and title. Each incident has an `openFingerprint` column with a unique index on `(teamId, openFingerprint)`, and creation is an `upsert` on that index. Resolving an incident sets `openFingerprint` to `NULL`. PostgreSQL leaves NULLs out of uniqueness checks, so a team can have any number of _resolved_ incidents with the same fingerprint, but at most one _open_ one.

→ [`incidents.service.ts`](backend/src/modules/incidents/incidents.service.ts), [`incident-fingerprint.ts`](backend/src/modules/incidents/utils/incident-fingerprint.ts)

### Transitions that can't overwrite each other

The escalation job might reassign an incident at the same moment its engineer clicks _Acknowledge_. Every transition is a conditional `updateMany` whose `where` clause includes the expected current status, and the expected assignee where it matters. The returned row count says whether this write won. A user who loses the race gets `409 Conflict`, and the job skips that incident. This stays correct with several backend instances running the same job. The same pattern protects leave approvals from double-clicks.

### On-call rotation without drift

The first version recorded `now` as the last rotation time. Because the scheduler runs every minute, every handover landed a little late, and the error compounded until shifts were off by hours. The fix records each handover at its _scheduled_ time (previous handover + rotation period), so the schedule stays anchored to its start date. The rotation write is also conditional on the previously read state, so a team advances exactly once per period, however many instances run.

→ [`on-call.service.ts`](backend/src/modules/on-call/on-call.service.ts)

### Live updates that leak nothing

All incident changes flow through one RxJS `Subject`. When a client opens the Server-Sent Events stream, the server resolves that user's teams once and filters the shared stream down to incidents they can see. Only the incident **id** is sent. The client invalidates its TanStack Query cache and refetches through the normal API, so the regular access rules decide what the user sees. SSE was chosen over WebSockets because traffic flows one way, and as a plain `GET` it reuses the existing JWT guard, cookies and CORS.

→ [`useIncidentEvents.ts`](frontend/src/features/incidents/hooks/useIncidentEvents.ts)

### Secrets never touch disk

Vault bootstraps itself on first boot: it initialises, unseals, loads secrets into KV v2, then writes **one policy and one token per service**, each scoped to a single path. Six services (backend, Postgres, Grafana, metrics exporter, migration job, backup job) fetch their credentials at startup straight into memory. Images that ship no HTTP client get a thin entrypoint wrapper that calls Vault, then hands off to the stock entrypoint.

→ [`load-secrets.ts`](backend/src/vault/load-secrets.ts), [`vault-fetch.sh`](infra/vault/vault-fetch.sh), [`init.sh`](infra/vault/init.sh)

### A WAF that blocks, without breaking the app

The OWASP rule set flagged some of the app's own legitimate requests (`PUT`, `PATCH`, `DELETE`). Switching to detection-only would have hidden the problem, so the engine stays in blocking mode and the configuration was relaxed only where the application needed it.

---

## Architecture

```mermaid
flowchart LR
    M[Monitoring tool] -->|alert + API key| W[WAF<br/>ModSecurity + HTTPS]
    U[Browser] --> W
    W --> F[Frontend<br/>React]
    W --> B[Backend<br/>NestJS]
    W -->|"live events (SSE)"| U
    B --> P[(PostgreSQL)]
    B -. secrets .-> V[Vault]
    PR[Prometheus] -->|scrape| B
    G[Grafana] --> PR
    BK[Backup job] --> P
```

The backend is a **modular monolith**. It started as microservices and was consolidated once it was clear the domain didn't justify the operational cost of separate services. Module boundaries match four PostgreSQL schemas:

| Domain       | Schema         | Modules                                         |
| ------------ | -------------- | ----------------------------------------------- |
| Identity     | `auth`         | auth (password + Google), users, invitations    |
| Organization | `organization` | teams, members, leave, on-call                  |
| Incidents    | `incident`     | incidents, correlation, escalation, live events |
| Ingestion    | `ingestion`    | API keys, alerts, provider adapters             |

[![Database schema](./docs/db-diagram.png)](https://dbdiagram.io/d/6af3602b04c7e97b1d24f9ec)

_Simplified view, with audit columns and indexes omitted. [Open the full interactive diagram →](https://dbdiagram.io/d/6af3602b04c7e97b1d24f9ec)_

PostgreSQL features chosen on purpose: `timestamptz` (UTC) so MTTA/MTTR arithmetic is timezone-safe, `text[]` for a team's services, `jsonb` for raw provider payloads, partial uniqueness via NULLs for deduplication, and native schemas to isolate domains in one database.

### Tech stack

| Layer          | Technology                                                                                                       |
| -------------- | ---------------------------------------------------------------------------------------------------------------- |
| Frontend       | React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, React Router, Recharts, Zod                 |
| Backend        | NestJS 11, Passport (JWT + Google OAuth 2.0), RxJS, class-validator, Joi, `@nestjs/schedule`, `@nestjs/terminus` |
| Data           | PostgreSQL 18, Prisma 7                                                                                          |
| Infrastructure | Docker Compose, nginx + ModSecurity (OWASP CRS), HashiCorp Vault, Prometheus, Grafana, postgres_exporter         |
| Quality        | Jest (~190 unit tests), ESLint, Prettier, Conventional Commits (commitlint + Husky), GitHub Actions CI           |

---

## Quick start

### Prerequisites

- Docker with **Compose v2** (`docker compose version`)
- Free host ports: **8443, 8080, 8200**
- Node.js 22+ (only to run the tests outside Docker)

### 1. Configure

```bash
cp infra/vault/.env.example infra/vault/.env
cp backend/.env.example     backend/.env
cp frontend/.env.example    frontend/.env
```

Then fill them in. These values work for a local run:

**`infra/vault/.env`** holds the secrets, which are loaded into Vault on first boot:

```dotenv
POSTGRES_USER=incident
POSTGRES_PASSWORD=change-me
POSTGRES_DB=incident
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=change-me
JWT_SECRET=<long random string>          # e.g. openssl rand -hex 32
JWT_REFRESH_SECRET=<another random string>
GOOGLE_CLIENT_ID=<see below>
GOOGLE_CLIENT_SECRET=<see below>
```

> **Google sign-in:** both Google values are required for the backend to start. For real Google login, create an OAuth client in Google Cloud Console with redirect URI `https://localhost:8443/api/v1/auth/google/callback`. To skip Google, any non-empty placeholder lets the app start, and email/password login still works.

**`backend/.env`** holds non-secret config, validated at startup:

```dotenv
TZ=UTC                       # must be exactly UTC
NODE_ENV=production          # Secure cookies, terse 400 errors; use development for detailed validation messages
PORT=3000
VAULT_ADDR=http://vault:8200
FRONTEND_URL=https://localhost:8443          # also the CORS origin
GOOGLE_CALLBACK_URL=https://localhost:8443/api/v1/auth/google/callback
IMPORT_MAX_FILE_BYTES=1048576
# Optional: JWT_ACCESS_TOKEN_TTL=3600, JWT_REFRESH_TOKEN_TTL=604800 (seconds)
```

**`frontend/.env`** is inlined at build time, so rebuild after any change:

```dotenv
VITE_API_URL=https://localhost:8443/api/v1
VITE_IMPORT_MAX_FILE_BYTES=1048576           # must match the backend
```

### 2. Start

```bash
docker compose up --build
```

First boot takes a few minutes. Healthchecks enforce the order: Vault → Postgres → schema migration → backend → frontend → WAF.

### 3. Load demo data (optional)

```bash
docker compose exec backend npx prisma generate
docker compose exec backend npm run db:seed
```

This adds 10 teams, 54 users and about 120 incidents from the last 30 days, with metrics, alerts, notes and leave. It is deterministic and safe to re-run. Log in with password `Password123!`:

- `sre@example.com`: owner of the _frontend_, _data_ and _payments_ teams
- `engineer@example.com`: an engineer currently on call

### 4. Open

| URL                               | What                                                                 |
| --------------------------------- | -------------------------------------------------------------------- |
| `https://localhost:8443`          | The app (self-signed certificate; accept the browser warning)        |
| `https://localhost:8443/status`   | Public status page                                                   |
| `https://localhost:8443/grafana/` | Grafana; log in with `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` |

### 5. Fire an alert

Log in as `sre@example.com`, create an API key on the **Integrations** page, then send an alert for a service one of your teams owns:

```bash
curl -k https://localhost:8443/api/v1/ingestion/alerts/prometheus \
  -H "Content-Type: application/json" \
  -H "x-api-key: <your-key>" \
  -d '{"alerts":[{"status":"firing","labels":{"alertname":"HighErrorRate","service":"frontend-app","severity":"critical"},"annotations":{"summary":"5xx rate above 5%"}}]}'
```

Expected response (`201`, abbreviated):

```json
{
  "provider": "prometheus",
  "title": "HighErrorRate",
  "serviceName": "frontend-app",
  "severity": "critical",
  "id": "…",
  "receivedAt": "…",
  "incidentId": "…"
}
```

Send it again and you get the **same `incidentId`**: the alert was deduplicated. Leave the incident unacknowledged: the frontend team's escalation timeout is 5 minutes, after which the Incidents page shows it handed to the secondary on-call. If `incidentId` is `null`, no team owned by this API key's account lists that service.

### Tests

```bash
cd backend && npm ci && npx prisma generate && TZ=UTC npm test
```

### Stop

```bash
docker compose down      # keep data
docker compose down -v   # also wipe the database and Vault state
```

---

## Operations

| Service                 | Host port                  | Notes                                                     |
| ----------------------- | -------------------------- | --------------------------------------------------------- |
| WAF (app, API, Grafana) | 8443 (HTTPS), 8080 → HTTPS | The single entry point for users and monitoring tools     |
| Vault                   | 8200                       | Unseal key and root token live in the `vault_init` volume |

PostgreSQL, the backend, the frontend, Prometheus and Grafana are reachable only on the internal Docker network.

- **Backups:** `pg_dump` every night at 00:00 UTC into `./backups` on the host. Restore with the [disaster recovery runbook](infra/database/DISASTER_RECOVERY.md).
- **Metrics:** `/api/metrics` is scraped by Prometheus with `postgres_exporter`. Dashboards and alert rules are provisioned from `infra/monitoring/grafana/`.

---

## Team

Built by four engineers in 3-day sprints, with code review on every pull request and CI running the test suite.

### Youssef Ahrour

[GitHub](https://github.com/yahrour) · [LinkedIn](https://www.linkedin.com/in/youssef-ahrour)

**Tech Lead & Architect · Full-stack**

- Led the move from microservices to a **modular monolith**, and aligned code modules with database schemas across four domains.
- Built the **organization domain**, the largest share of the codebase: teams, members, leave requests with overlap detection, and team import/export in JSON/CSV.
- Designed the **on-call rotation engine**: drift-free scheduling, leave-aware coverage and a shift forecast.
- Fixed a **race condition** in leave approvals with conditional writes.
- Built the health endpoint, status page, **backup and disaster-recovery** tooling, and the frontend foundation (Vite, Tailwind, data layer, layout, theme).
- Set the repository workflow: branch rules, lint and commit conventions.

### Ayoub Aitabderrahmane

[GitHub](https://github.com/ayouz0) · [LinkedIn](https://www.linkedin.com/in/aaitabde/)

**Backend & Frontend Engineer · Incident engine**

- Built the **incident lifecycle**: a race-safe state machine (open → acknowledged → resolved) with `409 Conflict` on lost races.
- Designed **alert correlation**: fingerprint-based deduplication enforced by a database unique index, safe under concurrent bursts.
- Built **automatic escalation**: a scheduled job that walks primary → secondary → owner.
- Built **real-time updates** over Server-Sent Events, filtered per user and leaking only ids.
- Captured MTTA/MTTR at transition time, and built the Incidents, Incident detail and Overview pages.

### Abderrahmane Sebban

[GitHub](https://github.com/abdo-sebban) · [LinkedIn](https://www.linkedin.com/in/abderrahman-sebban)

**Full-stack & Security Engineer · Ingestion**

- Built **alert ingestion** end to end: hashed, expiring API keys; provider adapters; raw-payload storage; and the hand-off to incident creation.
- Built the **Integrations** and **Delivery Log** pages.
- Deployed the **ModSecurity WAF** with the OWASP Core Rule Set and HTTPS termination, and tuned it in blocking mode rather than disabling rules.
- Integrated **HashiCorp Vault**: automated init and unseal, per-service policies and tokens, and startup secret fetching for six services.

### Soufiane Ait Naceur

[GitHub](https://github.com/fiansoo) · [LinkedIn](https://www.linkedin.com/in/sofianeaitnaceur)

**Project Manager · Backend & Frontend Engineer**

- Ran planning in 3-day sprints, organised meetings and kept work unblocked across the team.
- Built **authentication**: sign-up/sign-in, refresh tokens in HTTP-only cookies, and a frontend that retries transparently after refresh.
- Integrated **Google OAuth 2.0**, with account linking and the same token flow as password login.
- Built **invite-based onboarding**, which registers new engineers straight into the right team.
- Set up **Prometheus and Grafana**: HTTP and database metrics, dashboards and alert rules provisioned as code.
