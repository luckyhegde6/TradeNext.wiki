# Architecture Overview

> End-to-end architecture of TradeNext — how the Next.js app, NSE data pipeline, background workers, AI agents, alert engine, and database fit together. This page is the **big picture**; each subsystem has its own deep-dive page ([Daily Recommendations Engine](Daily-Recommendations-Engine), [Tasks, Cron & Workers](Tasks-Cron-Workers), [Monitoring & Logging](Monitoring-And-Logging), [Alerts System](Alerts-System)).

---

## 1. System Diagram (All Subsystem Flows)

```mermaid
flowchart TB
    subgraph Clients
        B[Browser / React App]
        TG["Telegram Bot @tradenext6Bot"]
        EXT["External Consumers<br/>MCP API /api/mcp"]
    end

    subgraph "Next.js 16 (Node.js runtime)"
        subgraph Pages
            UI["Dashboard, Markets, Portfolio,<br/>Analytics, Screener, Recommendations,<br/>Alerts, Watchlist, Admin"]
        end
        subgraph "API Routes"
            PUB["Public APIs<br/>/api/market /api/announcements ..."]
            AUTH["Authenticated APIs<br/>/api/portfolio /api/alerts ..."]
            ADM["Admin APIs<br/>/api/admin/*"]
            MCP[MCP API 23 functions]
            SSE[SSE stream /api/prices/stream]
        end
    end

    subgraph "Data Ingestion"
        NSE["NSE India APIs<br/>quotes/charts/historical/corp actions"]
        CHART[Chartink screeners]
        TV[TradingView advancedScan]
    end

    subgraph "Background Systems"
        WORKER["Worker Engine 5s poll<br/>worker_tasks queue"]
        CRON["Cron Scheduler 60s<br/>cron_jobs + heartbeat"]
        RECS["Daily Recommendations<br/>10:00 AM IST gen · 3:30 PM IST perf"]
        AI["AI Agent (OpenRouter)<br/>circuit breaker + fallback"]
        ALERT["Alert Engine<br/>rules → channels → delivery"]
    end

    subgraph "Data Layer"
        DB[("PostgreSQL + TimescaleDB<br/>Prisma 7 · ~80 models")]
        CACHE["In-memory NodeCache<br/>quotes 60s · market 2m · recs 23h"]
    end

    B --> UI
    B --> PUB
    B --> AUTH
    B --> ADM
    B --> SSE
    TG --> PUB
    EXT --> MCP

    UI --> DB
    PUB --> DB
    AUTH --> DB
    ADM --> DB
    MCP --> DB

    PUB --> NSE
    PUB --> CACHE
    NSE --> CACHE --> DB
    ADM --> WORKER
    ADM --> CRON

    CRON --> RECS
    WORKER --> RECS
    RECS --> CHART
    RECS --> TV
    RECS --> AI
    AI --> DB
    RECS --> DB
    RECS --> TG

    WORKER --> DB
    CRON --> DB
    ALERT --> DB
    ALERT --> TG
    AUTH --> ALERT
```

---

## 2. Request & Data Flow

### 2.1 Live market data (browser → NSE)

```
Browser → /api/market/quote/:symbol → enhancedCache (mc: key, TTL 60s)
                                     → market_cache DB (TTL 3600s)
                                     → NSE (nseFetch, cookie + rate-limit + retry)
```

- Server-side proxy **only** — the browser never calls NSE directly.
- `getOrFetchNseData()` returns `source: "cache"` on memory hit.
- Historical data uses the backtest chain: memory → `backtest_history` temp table (≤24h) → `daily_prices` (read-only) → NSE live (never written to main `daily_prices`).

### 2.2 Recommendations pipeline (daily)

```
Cron 10:00 IST → WorkerTask → runDailyRecommendations
  → 7 Chartink screeners (TradingView fallback each)
  → deduplicate by symbol → rankAndCap (top 50)
  → upsert RecommendationTracker / DailyRecommendationStock
  → AI analyze (5/batch, circuit breaker) → update stocks + trackers
  → invalidate cache → Telegram broadcast
Cron 3:30 IST → checkRecommendationPerformance (prices, status transitions)
```

### 2.3 Alerts

```
AlertRule (FilterGroup) → alert-engine → AlertEvent
  → delivery manager → email / webhook / telegram / in-app
  → DeliveryLog + unified events + audit
```

### 2.4 Auth & sessions

```
NextAuth credentials → bcrypt → UserSession (httpOnly cookie)
  → middleware/proxy guards /admin + /api/admin
  → audit log on sign-in/out
```

---

## 3. Subsystem Responsibilities

| Subsystem | Owns | Entry points |
|-----------|------|--------------|
| App / UI | Pages, components, client state (SWR) | `app/` |
| API layer | Route handlers, zod validation, auth gating | `app/api/**` |
| NSE integration | nseFetch, caching, rate limits, retries | `lib/nse-client.ts`, `lib/nse-api.ts` |
| Market cache | In-memory + DB cache chain | `lib/market-cache.ts`, `lib/enhanced-cache.ts` |
| Worker engine | Queue polling, task claims, heartbeats | `lib/services/worker/*` |
| Cron scheduler | cron_jobs → spawn tasks | `lib/services/worker/worker-service.ts`, `lib/services/recommendationCronService.ts` |
| Recommendations | Screeners, AI analysis, perf tracking | `lib/services/dailyRecommendationService.ts`, `lib/services/chartinkService.ts`, `lib/services/ai/*` |
| Alerts | Rules, channels, delivery, secrets | `lib/alerts/*` |
| Telegram | Bot commands, broadcasts, verification | `lib/services/telegramBotService.ts` |
| Observability | DB logs, worker logs, unified events, health | `lib/services/db-logger.ts`, `lib/services/unifiedEventService.ts`, `lib/services/systemHealthService.ts` |
| MCP API | External query surface (23 functions) | `app/api/mcp/route.ts` |
| SSE | Live price push | `lib/services/priceSyncService.ts`, `app/api/prices/stream/route.ts` |

---

## 4. Caching Strategy

| Data | Front cache | DB cache | TTL |
|------|-------------|----------|-----|
| Stock quotes | NodeCache `mc:` | `market_cache` | 60s / 3600s |
| Market indices | NodeCache | `market_cache` | 2m |
| Corp actions | NodeCache | — | 5m |
| Company info | NodeCache | — | 1h |
| Recommendations | `recommendationsCache` | — | 23h (invalidated on writes) |
| Recommendation history | `recommendationsCache` | — | 6h |
| Performance list | `recommendationsCache` | — | 15m |
| **Log/audit queue** | SQLite `wb_*` (sql.js in-memory) | — | 14-day TTL (v3.22.0) |

### 4.1 Leader Election (v3.22.0)

Scanning/batch workers, the SQLite sync, and scheduler timers are **single-writer** — coordinated so a multi-instance Netlify cold-start burst reconciles to ONE writer per role instead of multiplying Prisma ops ~5–10×.

`lib/services/leader.ts` (`LeaderRole` = `cron-daemon` | `worker` | `sqlite-sync`):
- Single-writer lock on a `worker_status` row (`leader-<role>` + heartbeat, **5-min staleness**).
- **DB down → fail-open to a local leader**; re-elect on recovery.
- `acquireLeaderLock`: create-path genuine non-conflict/unavailable errors **rethrow** (never silently stand down); generic `updateMany` claim-race failures **stand down**; DB-unavailable returns **true** (fail-open).

### 4.2 Write-Behind Log Store (v3.22.0)

SQLite (sql.js in-memory) is the **primary durable log store** — API/log/audit rows enqueue here (0 Prisma ops) and are drained on a 15-min leader-gated flush:

```
enqueueWriteBehind -> SQLite wb_* (api_request / server_log / audit_log)
  -> drainWriteBehind (up to 250 x 8 = 2000 rows)
  -> isWbImportant filter
        api_request  : is_anomaly / is_rate_limited / status_code>=500 / has error_message
        server_log   : level error|warn ONLY
        audit_log    : AUTH|JOIN|PASSWORD|ADMIN|SESSION|LOGIN|LOGOUT prefix,
                       or suffix _FAILED/_BLOCKED/_REJECTED, or response_status>=400 w/ error
  -> ONE createMany promotes the important subset (~1 op each)
  -> bulk info/api rows stay SQLite-only (0 Prisma ops) -> pruneWriteBehind (14-day TTL)
```

- Net Prisma ops target **< 1000/day** (createMany = 1 op via `$allOperations`).
- `lastPromoted` / `lastRetained` surfaced in stats + the admin DB-Health "Last Flush" UI.

---

## 5. Security Model

- **Auth**: NextAuth credentials, bcrypt(12), httpOnly + secure + sameSite:strict cookies, `UserSession` DB tracking. **No user data in localStorage.**
- **RBAC**: `role: ADMIN|USER`; middleware/proxy guards `/admin` + `/api/admin`.
- **Serverless safety**: interactive `$transaction` expires in 5s on serverless → `runInChunks()` bounded-concurrency for bulk writes.
- **Prisma guardrails**: AI agents can't run `migrate reset`/`db drop` without explicit consent.
- **Secrets**: AES-256-GCM for AlertChannel secrets; Netlify secrets-scan with omit paths.

---

## 6. Deployment Topology

```mermaid
graph LR
    subgraph Netlify
        APP["Next.js serverless<br/>Node runtime for Prisma"]
        MCP2[MCP API]
    end
    DB2[("PostgreSQL<br/>TimescaleDB<br/>remote")]
    NSE2[NSE / Chartink / TradingView]
    TGBOT[Telegram Bot API]

    APP --> DB2
    APP --> NSE2
    APP --> TGBOT
```

- **Prod**: Netlify running the Next.js app as a **persistent Node server** (in-process node-cron daemon, no serverless scheduled functions). Background loops (worker/cron) auto-start `instrumentation.ts`; multi-instance cold-start bursts are de-duplicated by **leader election** (v3.22.0) so only ONE instance syncs SQLite / schedules crons / runs the flush timer.
- **Predeploy mirror-preservation (v3.40.3)**: the production build command is
  `node scripts/predeploy/preserve-mirror.mjs && npx prisma generate && npm run quickbuild`. The guard
  calls the LIVE `POST /api/admin/predeploy/preserve` (`x-deploy-guard-token` vs 64-hex
  `DEPLOY_GUARD_TOKEN`, `timingSafeEqual` + admin-session fallback) which: (1) snapshots the SQLite
  mirror (persist + export + Blobs upload), (2) writes a versioned backup
  (`backups/sqlite-mirror-<ISO>.sqlite`, keep 5, 200 MiB cap), (3) drains SQLite → Prisma ONLY when the
  P6003 plan-limit breaker is CLOSED (mode `backed_up` on hold), (4) audits `ADMIN_DB_SYNC`. Modes
  `pushed | backed_up | skipped`; **soft-fail exit 0** — the deploy is never blocked by the guard.
- **Dev**: `npm run local` → Docker PostgreSQL + Redis, app on host port 3000.

---

## 7. Full Database (ER Diagram)

See the dedicated page: **[Database ER Diagram](Database-ER-Diagram)** — every Prisma model, all relations, and the key relationship clusters.

---

## 8. Agent Hints

- **Entry points**: `app/api/**/route.ts` (HTTP), `lib/services/worker/*` (background), `lib/services/telegramBotService.ts` (bot).
- **Never** call NSE from the client — always `nseFetch` server-side.
- **Never** wrap bulk writes in interactive `$transaction` — use `runInChunks`.
- Cache-aware: if you change a query served from `recommendationsCache`/`market-cache`, remember invalidation or the UI shows stale data.
- Runtime: Prisma/crypto routes MUST `export const runtime = 'nodejs'`.
- After changes: `npx tsc --noEmit` + `npm run test` (see [pre-commit workflow](https://github.com/luckyhegde6/TradeNext/blob/main/.agents/pre-commit-workflow.md)).

---

## Sources

- This wiki page mirrors `ARCHITECTURE.md`, `docs/architecture.html`, and the subsystem deep-dives in `.agents/docs/` of the TradeNext repository.
- Single source of truth: `AGENTS.md` + `ARCHITECTURE.md` in the repo.
