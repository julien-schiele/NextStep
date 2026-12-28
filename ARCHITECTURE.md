# Architecture — NextStep

## Overview

NextStep is a fullstack fitness coaching app built with Django (REST API) and Next.js (frontend). This document explains the infrastructure decisions made for the portfolio deployment, including trade-offs and what would change at scale.

---

## Production Stack

```
Cloudflare DNS
       ↓  (proxy + DDoS protection)
VPS Hetzner CX23  —  cheap, fixed cost
       ↓
Docker Compose
       ↓
Caddy 2  (reverse proxy + automatic SSL via Let's Encrypt)
    ├── nextstep.julien-schiele.dev              → Next.js  :3000
    ├── nextstep.julien-schiele.dev/api          → Django   :8000
    ├── admin.nextstep.julien-schiele.dev/api    → Django   :8000
    ├── julien-schiele.dev                       → static portfolio
    └── status.julien-schiele.dev                → Uptime Kuma :3001
       ↑
GitHub Actions  (v* tag → tests → images → SSH deploy)
```

---

## Key Decisions & Trade-offs

### Caddy over Nginx
Caddy handles SSL certificate provisioning and renewal automatically via Let's Encrypt. No manual cert management, no cron for renewal, declarative config. The trade-off is less ecosystem documentation than Nginx — acceptable for a single-server setup.

### Single VPS over managed services (Vercel/Render/Supabase)
A single Hetzner CX23 hosts the entire stack: frontend, API, database, reverse proxy, and monitoring. This gives predictable fixed costs with zero overage risk, full control over the environment, and the ability to host multiple projects on the same instance as the portfolio grows.

The trade-off: no auto-scaling, single point of failure. Acceptable for a portfolio with low traffic. In a production context with SLA requirements, this would move to a managed database (RDS or equivalent) and a load balancer in front of at least two app instances.

### Docker Compose over Kubernetes
Kubernetes overhead — cluster management, YAML verbosity, networking complexity — is not justified before there is real traffic and a team to operate it. Docker Compose provides the same reproducibility and service isolation at a fraction of the operational cost.

When this would change: multiple services owned by different teams, or horizontal scaling requirements.

### JWT (stateless auth) over session-based auth
JWT tokens are verified locally — no shared session store needed. This means the API is horizontally scalable without additional infrastructure (Redis, Memcached) from day one.

The trade-off: token revocation requires a denylist or short expiry windows. Implemented here with short-lived access tokens + HttpOnly refresh token cookie.

### Postgres in Docker over managed DB
For a portfolio with near-zero traffic, running Postgres in a container on the same VPS is sufficient. Daily backups run via cron and are rotated locally.

What would change in production: move to a managed Postgres instance (RDS, Supabase, or Hetzner Managed Database) for automatic backups, point-in-time recovery, and failover.

### Postgres major upgrades: dump/restore onto a new volume
The image is pinned to a major version (`postgres:18`), never `latest`: a major Postgres version cannot start on a data directory written by an older one, so an unpinned tag would turn a routine `docker compose pull` into a broken database. The same major is used in every environment (local, prod, CI) so tests run against what production runs.

Upgrades (15 → 18) are done with [`scripts/migrate-postgres-15-to-18.sh`](scripts/migrate-postgres-15-to-18.sh): stop the app to freeze writes, `pg_dump`, start the new major on a **new** volume, `pg_restore`, compare exact row counts table by table, restart. The old volume is never modified, so rollback is just pointing the compose file back to it. `pg_upgrade` would be faster, but needs both versions' binaries in the same container — dump/restore is simpler and the downtime is negligible at this data size.

What would change at scale: a managed DB's in-place major upgrade, or logical replication to the new version for a near-zero-downtime switchover.

### AI Coach: synchronous call with 4 cost guardrails
`POST /api/ai/generate-program/` calls OpenAI inside the request (timeout 30 s, one retry). Gunicorn runs threaded workers (`--workers 2 --worker-class gthread --threads 4`) so a slow generation doesn't block the rest of the API. Spend is bounded in layers: DRF throttling (5/min, 10/h per user), a global rolling-24h token cap, a per-user quota (tokens and generations), and prompt/output token caps; the OpenAI account is prepaid, which is the hard ceiling. `AIUsageLog` is the single source of truth for quotas (no Redis), with a Postgres advisory lock so concurrent requests can't overshoot. Prompts and completions are never stored or logged.

What would change at scale: generation would move to a background job with polling or streaming, and quotas to a dedicated rate-limiting store.

### Synchronous tasks over async queue
Currently, periodic tasks (demo data reset, backups) run as cron jobs on the VPS. No message queue or worker process.

What would change at scale: tasks that could block the request cycle (email sending, report generation, webhook delivery) would move to an async queue (Celery + Redis or similar). The current architecture deliberately avoids this complexity before it is needed.

---

## CI/CD Pipeline

```
pull request to develop / main
    ├── changes detected in backend/**  →  Django tests
    └── changes detected in frontend/** →  ESLint + TypeScript
        (no image build, no deploy)

v* tag
    ├── Django tests + ESLint + TypeScript
    └── if all pass
            ↓
        GitHub Actions builds and pushes the images
        VPS pulls them
```

On pull requests, path filtering runs only the checks for the submodule that changed, keeping CI fast; a tag always runs every check before deploying.

---

## Security

- No ports exposed publicly except 80 and 443 (UFW)
- Django and Next.js containers use `expose` not `ports` — only reachable via Caddy
- Postgres has no public port
- `/admin/*` blocked at the reverse proxy level
- `DEBUG=False` enforced via environment variable
- Cookies: `"AUTH_COOKIE_SECURE": not DEBUG`
- Demo accounts blocked from write actions via a dedicated DRF permission (`IsNotDemoUser`)
- AI Coach: authenticated only, per-user throttling and quotas, model output restricted to catalog exercises and re-validated server-side, AI programs private to their owner; `OPENAI_API_KEY` only in `.env.prod`
- Root SSH login disabled on the VPS

---

## Monitoring

Uptime Kuma (self-hosted) monitors:
- Frontend availability
- API health endpoint (`/api/health/`)
- SSL certificate expiry (alert at 14 days)

Alerts via email. Simple, sufficient for a portfolio. In a team context, this would plug into a shared alerting system (PagerDuty, Opsgenie, or equivalent) and aggregate logs from all services.

---

## What This Architecture Does Not Cover (Intentionally)

| Concern | Current state | Production equivalent |
|---|---|---|
| High availability | Single VPS | Load balancer + 2+ instances |
| Database failover | Local Docker volume | Managed DB with replication |
| Async task queue | Cron jobs | Celery + Redis |
| Centralized logging | Container stdout | Log aggregation (ELK, Loki, etc.) |
| Advanced metrics | Uptime Kuma only | Full metrics pipeline |
| CDN for static assets | Cloudflare edge cache | Dedicated CDN configuration |

The goal of this deployment is to demonstrate production-ready practices at an appropriate scale — not to over-engineer a portfolio project.

---

## Local Development

```bash
git clone --recurse-submodules https://github.com/julien-schiele/NextStep.git
cd NextStep
cp .env.example .env
docker compose up
```


App available at:
- Frontend: http://localhost:3000
- API: http://localhost:8000
- PgAdmin: http://localhost:8888
- Mailhog: http://localhost:8025
