# Explainers & Screenshots

Visual, source-verified guides to the application and admin console. These are **local sandbox captures**, not production data; no live NSE value is asserted. Each HTML explainer lives in the repo under `docs/explainers/` and embeds a full-page screenshot for every documented page.

## Available explainers

| Guide | Covers |
|-------|--------|
| [Explainers index](https://github.com/luckyhegde6/TradeNext/blob/main/docs/explainers/index.html) | Entry point linking all guides below |
| [User pages & APIs](https://github.com/luckyhegde6/TradeNext/blob/main/docs/explainers/user-pages-and-apis.html) | 37 non-admin pages + 128 non-admin API routes |
| [Admin pages & APIs](https://github.com/luckyhegde6/TradeNext/blob/main/docs/explainers/admin-pages-and-apis.html) | 35 admin pages/subpages + 78 admin route files, guard matrix |
| [Platform capabilities](https://github.com/luckyhegde6/TradeNext/blob/main/docs/explainers/platform-capabilities.html) | Auth, Prisma 8, SQLite mirror, scheduler/workers, NSE/cache, AI/recommendations, notifications, Sheets/MCP/logging |
| [Decision Engine Tuning](https://github.com/luckyhegde6/TradeNext/blob/main/docs/decision-engine-tuning-explainer.html) | Spec 50 admin page: `select`, `slider`, numeric `input`, `chart`, `INSUFFICIENT DATA`, WebMCP read tools |

## Key screens

### Admin dashboard

![Admin dashboard](images/10-admin-dashboard.png)

Role-gated `/admin` control plane with the subsystem navigation.

### Decision Engine Tuning (`/admin/decision-engine-tuning`)

![Decision Engine Tuning](images/11-admin-decision-tuning.png)

Shows the approved parameter inventory, the four control types, and honest `INSUFFICIENT DATA` when no attributed samples exist. Apply/rollback stay disabled while the tuning flag is off.

### Outbound Notifications (`/admin/utils/notifications`)

![Outbound Notifications](images/12-admin-notifications.png)

Per-recipient send history backed by `OutboundNotification` (Telegram, in-app, alerts, admin sends), with filters, retry and cancel.

### Workers (`/admin/utils/workers`)

![Workers](images/13-admin-workers.png)

Worker engine, active instances, task queue and Accelerate connectivity. The engine state is now live (`isWorkerRunning()` + cron daemon status), not a cached latch.

### Cron Config (`/admin/utils/cron`)

![Cron Config](images/14-admin-cron.png)

System cron definitions and daemon status. Expressions are evaluated in UTC; `30 4 * * 1-5` = 10:00 IST Mon–Fri.

### Tasks (`/admin/utils/tasks`)

![Tasks](images/15-admin-tasks.png)

Cron, async and regular task categories with actions.

### Recommendations Performance tab

![Recommendations performance](images/16-recommendations-performance.png)

Daily trackers and Swing signals via the scope selector; `active`/`tracking` statuses, `analysisMode`, rounded confidence and filters.

### DB Health (`/admin/utils/db-health`)

![DB health](images/17-admin-db-health.png)

Database/runtime health, SQLite mirror state, ops counters and manual maintenance actions (admin role required).

## Status notes

- Captured with Chrome at 1440×900 on a local Docker PG16 database (dashboard also at 375px).
- Source-verified documentation; runtime behavior is marked unverified where it was not observed.
- The `/posts/[id]` user page is not captured because no local post exists.
- `/portfolio/new` was captured in its error state; the hook-order crash is now fixed and covered by a regression test.
