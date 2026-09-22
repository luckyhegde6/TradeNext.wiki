# TradeNext Wiki

Welcome to the **TradeNext** wiki — architecture & subsystem documentation for [TradeNext](https://github.com/luckyhegde6/TradeNext), a Next.js 16 + Prisma 7 + PostgreSQL (TimescaleDB) app for NSE (India) market data, portfolio management, capital gains tax, F&O analytics, dividends, rebalancing, alerts, and AI-driven daily recommendations.

> These wiki pages mirror the subsystem deep-dives in `.agents/docs/` of the TradeNext repository. If code and wiki disagree, **trust the code** — then update the source doc.

## Subsystem Deep-Dives

| Page | Covers | Key Files |
|------|--------|-----------|
| [Architecture Overview](Architecture-Overview) | Whole-system flow: all subsystem flows, data pipeline, caching, security, deployment | `app/`, `lib/services/*`, `lib/nse-*` |
| [Database ER Diagram](Database-ER-Diagram) | Complete ER diagram of all ~80 Prisma models + relationship clusters | `prisma/schema.prisma` |
| [Daily Recommendations Engine](Daily-Recommendations-Engine) | Screener pipeline → dedup → ranking/cap → AI analysis → storage → Telegram broadcast → performance tracking | `lib/services/dailyRecommendationService.ts`, `lib/services/chartinkService.ts`, `lib/services/ai/recommendation-agent.ts`, `lib/services/ai/*` |
| [Tasks, Cron & Workers](Tasks-Cron-Workers) | CronJob scheduling, WorkerTask queue, worker engine loop, heartbeat, task orchestration, task actions | `lib/services/worker/worker-engine.ts`, `lib/services/worker/worker-service.ts`, `lib/services/worker/task-orchestrator.ts`, `app/api/admin/workers/*`, `app/api/admin/cron/route.ts` |
| [Monitoring & Logging](Monitoring-And-Logging) | DB-backed logs (serverless-safe), worker file logs, monitoring API tabs, AI monitoring, unified events, health metrics | `lib/services/db-logger.ts`, `lib/services/worker/worker-logger.ts`, `lib/services/ai/ai-monitoring.ts`, `app/api/admin/monitoring/route.ts`, `app/api/admin/ai/monitoring/route.ts`, `lib/services/unifiedEventService.ts`, `lib/services/systemHealthService.ts` |
| [Alerts System](Alerts-System) | Price alerts (simple), rule engine (FilterGroup), delivery channels (email/webhook/telegram/in-app), events & delivery logs | `lib/alerts/alert-engine.ts`, `lib/alerts/delivery/index.ts`, `lib/alerts/delivery/{email,webhook,telegram}.ts`, `app/api/alerts/*` |
| [F&O Analytics](F&O-Analytics) | F&O positions dashboard (`/fo`), option chain viewer, expiry calendar, Greeks, P&L — plus the NSE **option-chain-v3** migration & parsers | `app/fo/`, `app/components/fo/*`, `lib/services/nse-fo-api.ts`, `app/api/fo/*` |
| [Stock Screener](Stock-Screener) | Chartink integration (117-rule registry, live `/screener/process` fetch, row normalization & calculations), Chartink-primary + TradingView-fallback source chain, capture/extraction tooling, DB persistence, API routes | `lib/services/chartink*.ts`, `lib/services/chartink-scans/*.json`, `scripts/chartink-capture/*`, `lib/services/tradingview-service.ts`, `lib/screener/*`, `app/api/screener/*` |
| [Market Analytics](Market-Analytics) | `/markets/analytics` — 14 sections (advance/decline, corporate info/announcements/events/actions, insider trading, results comparison, block/bulk/short-sell deals, movers), `?tab=` deep-linking, 20s polling, NSE server-proxy pattern | `app/components/MarketAnalyticsTabs.tsx`, `app/components/analytics/*`, `app/api/nse/*` |
| [Admin Console](Admin-Console) | `/admin` role gate, 24-section sidebar, utils/telegram sub-consoles, subsystems admins can drive (AI, cron ledger, workers, monitoring, ingestion, users), 28 admin API route groups | `app/admin/layout.tsx`, `app/admin/*`, `app/api/admin/*` |
| [Jev & the Decision Engine](Jev-Decision-Model) | What TypeSafe **Jev** (hosted System One model) is, how its primitives (Choice/Score/Noul) + confidence routing work, and how TradeNext plans a provider-agnostic decision layer (`lib/services/decision/`) with its local counterpart **Laya** | `lib/services/decision/*` (planned), `docs/jev.md`, `docs/designDoc/ph22-laya-decision-engine-design.md` |

## Guides (for users)

| Page | Covers |
|------|--------|
| [Getting Started](Getting-Started) | Join → admin approval → login, password-reset flow, linking Telegram (@tradenext6Bot) |
| [New User Guide](User-Guide) | Screenshot tour: dashboard, recommendations, portfolio, alerts, F&O, first-time checklist |

## What's New

- **Sep 22 2026** — New wiki page: [Jev & the Decision Engine](Jev-Decision-Model) — TypeSafe's hosted System One model + the proposed TradeNext decision layer (Laya + Jev behind `lib/services/decision/`), with primitives, confidence routing, SDK toolcalls and mermaid flows.
- **v3.40.3 (Sep 19 2026)** — **Predeploy mirror-preservation guard**: the production Netlify build now calls the live app (`POST /api/admin/predeploy/preserve`) before `quickbuild` to snapshot, versioned-backup (Blobs `backups/sqlite-mirror-<ISO>.sqlite`, keep 5) and breaker-gated drain of the SQLite mirror, so a deploy can never cold-start with an empty mirror (P6003 plan-limit hold). Soft-fail exit 0. See [Architecture Overview](Architecture-Overview).
- **Aug 13 2026** — Wiki docs added for the **Stock Screener** (Chartink logic + all 117 rules + calculations + data extraction), **Market Analytics** (14 sections & how they work) and the **Admin Console** (features & access). See [Stock Screener](Stock-Screener), [Market Analytics](Market-Analytics), [Admin Console](Admin-Console).
- **v3.7.0 (Aug 13 2026)** — F&O Analytics UI complete + NSE **option-chain-v3** migration (`nse-fo-api.ts` rewritten with pure parsers, `type=Indices|Stocks`, top-level `filtered`, empty-`{}` strike guard) + MCP `getOptionChain`/`getFoExpiries` (**28 functions**). See [F&O Analytics](F&O-Analytics).
- **v3.6.4 (Aug 12 2026)** — IPO **Issue Size** (shares/lot · ₹/lot), NSE events feed widget, AI IPO report v2 (JSON), MCP `getIpoAnalysis`/`getIpoIssueDetail`/`getNseEvents`, Telegram `/ipo` `/ipo-analysis` `/events`.
- **v3.6.3 (Aug 12 2026)** — Direction-aware target/SL evaluation (ITC SELL bug) + Recommendations page redesign (sections sidebar, IPO status sections).

## How to Use These Docs

### For humans
- Start with the **System Overview** and **Mermaid diagram** at the top of each page.
- Read the **Step-by-step flow** for the exact sequence.
- Jump to **Design Reasoning** for *why* decisions were made (e.g. why `runInChunks` instead of `$transaction`).

### For AI agents
- Read the doc **before editing** any file listed under "Key Files".
- The **"Agent Hints"** sections list traps, gotchas, and naming conventions you must respect.
- After changes, re-run: `npx tsc --noEmit -p tsconfig.json` and `npm run test`.

## Diagram Conventions

Mermaid diagrams in this repo use these conventions:

```mermaid
graph LR
    A["Cron Scheduler<br/>60s loop"] -->|"due job"| B["Spawn WorkerTask"]
```

- `<br/>` for line breaks inside labels
- `"quoted label"` when the label contains special chars like `|` or `→`
- Sequence diagrams use `participant` aliases to keep names short

## Related Repo Docs

- [README](https://github.com/luckyhegde6/TradeNext/blob/main/README.md) — project overview, quick start, credentials
- [AGENTS.md](https://github.com/luckyhegde6/TradeNext/blob/main/AGENTS.md) — agent development guide, version history, commands
- [ARCHITECTURE.md](https://github.com/luckyhegde6/TradeNext/blob/main/ARCHITECTURE.md) — technical architecture
- [docs/architecture.html](https://github.com/luckyhegde6/TradeNext/blob/main/docs/architecture.html) — interactive architecture doc with Mermaid
- [TODO.md](https://github.com/luckyhegde6/TradeNext/blob/main/TODO.md) — implementation status checklist
