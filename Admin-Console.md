# Admin Console

The **Admin Console** (`/admin`) is the control plane for TradeNext — user
administration, AI configuration, cron/workers, market-data management,
ingestion, monitoring, and audit. It is a **client-side role gate** over
`app/admin/layout.tsx`.

---

## Access control

- **Role check** — `app/admin/layout.tsx` checks the session user's `role ===
  "admin"`; non-admins are redirected to `/admin/access-denied` (a standalone
  page, not an error).
- **Session-based auth** — httpOnly cookies + `UserSession` tracking
  (`lib/auth.ts`); admin sessions can be viewed/invalidated from the console.
- **Role model** — users arrive via the secure **join-request flow**: an admin
  approves a join request, the applicant then logs in with the `DEFAULT_PASSWORD`
  env value (never hardcoded in the repo).

## Layout & navigation

The left sidebar lists **24 sections**:

| Section | Page | What it does |
|---------|------|--------------|
| Dashboard | `/admin` | Overview — stats, recent activity, quick links |
| AI Agents | `/admin/ai` | Configure AI model/provider, run agents, circuit-breaker state |
| AI Monitoring | `/admin/utils/ai-monitoring` | AI call logs, latency, token usage, model fallback events |
| Users | `/admin/users` | User list, roles, join requests (approve/reject), **password-reset requests** tab, Telegram linking |
| Sessions | `/admin/sessions` | Active sessions, force-invalidate |
| Alerts | `/admin/alerts` | Alert rules/channels/events, Telegram bot status |
| Daily Recommendations | `/admin/recommendations` | Trigger runs, run history, stock lists |
| Stock Picks | `/admin/stock-recommendations` | Manually curated stock picks |
| Holdings | `/admin/holdings` | User portfolio holdings management |
| Audit Logs | `/admin/audit` | Unified audit/event stream (search + filters) |
| Dividend Mgmt | `/admin/dividends` | Dividend records, sync status, manual entry |
| Live Prices | `/admin/live-prices` | SSE price stream status, connected clients |
| Tax Mgmt | `/admin/tax` | Tax rates config, aggregate STCG/LTCG |
| Rebalancer | `/admin/rebalance` | User target allocations, category presets |
| Corporate Actions | `/admin/corporate-actions` | Dividend/bonus/split/rights/buyback records |
| Tasks | `/admin/utils/tasks` | Task queue, run now / retry / cancel / delete |
| Monitoring | `/admin/utils/monitoring` | System health, service status |
| Workers | `/admin/utils/workers` | Background worker engine, logs |
| Cron Config | `/admin/utils/cron` | Cron schedule editor + run ledger (last run, success/failure counts) |
| Announcements | `/admin/utils/announcements` | Corporate announcements cache management |
| NSE Sync | `/admin/utils/nse-sync` | Trigger stock-list / corp-actions / data sync |
| Ingest ZIP | `/admin/utils/ingest-zip` | Bulk ingest of historical data ZIP files |
| Ingest CSV | `/admin/utils/ingest-csv` | CSV import of transactions/prices |
| Docs | `/admin/utils/docs` | In-console documentation links |

**Sub-layouts** — `/admin/utils/*` groups the operational tooling (Tasks,
Monitoring, Workers, Cron Config, Announcements, NSE Sync, Ingest ZIP, Ingest
CSV, AI Monitoring) and `/admin/telegram/*` hosts the **Telegram bot
administration** (verification, subscriptions, broadcasts, rate-limit stats —
5 pages, v3.4.0).

## Key subsystems an admin can drive

| Subsystem | What admins can do |
|-----------|--------------------|
| **Daily Recommendations** | Force-run the AI pipeline, view run history (manual/system badge), see per-stock verdicts, target/SL levels |
| **AI Config** | Set model/provider, model list, fallback chain, circuit-breaker thresholds, prompt versioning; DB `ai_config` Secret overrides env |
| **Cron jobs** | Schedule 10:00 IST generation, 15:30 IST performance checks, daily market-sync; **run ledger** records every run (success/failure) |
| **Workers/Tasks** | Inspect worker state, re-run/cancel jobs, read worker logs (Blob-store aware on Netlify) |
| **Monitoring** | Health checks, AI monitoring, SSE live-price stats, server logs (`logs/` dir locally, `server-logs` Blob store on Netlify), web vitals |
| **Audit** | Unified event log with severity filters (info/warning/critical) and anomaly detection |
| **Market data** | Trigger NSE sync (stocks, corporate actions, screeners), manage announcements cache |
| **Ingestion** | ZIP/CSV bulk imports with per-file status |
| **Users** | Roles, approve/reject join requests, approve/reject password-reset requests, invalidate sessions, link Telegram |

## Admin API surface

28 route groups under `app/api/admin/`:

`active-users`, `ai`, `alerts`, `announcements`, `audit`, `corporate-actions`,
`cron`, `dividends`, `holdings`, `ingest`, `join-requests`, `logs`,
`monitoring`, `notifications`, `nse`, `password-reset-requests`, `rebalance`,
`recommendations`, `sessions`, `sse`, `stats`, `stock-recommendations`,
`symbols`, `tax`, `telegram`, `upload`, `users`, `workers`.

All are protected by `getCurrentUser()` + `role === "admin"` checks, use
`runtime = 'nodejs'`, and log to the unified audit service with
`admin:*` action tags.

---

## Agent Hints

- **Never put admin routes behind the global middleware** — auth is enforced in
  the route handler / layout, not middleware (Netlify 502 lesson, v1.8.x).
- **All admin APIs must be nodejs runtime** (Prisma/crypto).
- **Sensitive admin actions** (approve requests, invalidate sessions, trigger
  sync) must write an audit event with the acting admin's id — the Audit Logs
  tab is the primary forensic surface.
- **Password-reset approval returns the temp password to the admin only** — it
  is derived from `DEFAULT_PASSWORD` env at approval time; never store/return a
  literal elsewhere.
- **Cron run ledger** is written by `recordCronRun()` — including from the
  Netlify scheduled-function path — so the Cron Config page always shows real
  last-run data.

## Sources

- `app/admin/layout.tsx` (role gate + nav)
- `app/admin/*` (console pages)
- `app/api/admin/*` (28 route groups)
- `lib/auth.ts`, `lib/audit.ts`
- `lib/services/worker/*`, `lib/services/recommendationCronService.ts`
- `.agents/docs/monitoring.md`, `.agents/docs/tasks-cron-workers.md`
