# TradeNext Wiki

Welcome to the **TradeNext** wiki — architecture & subsystem documentation for [TradeNext](https://github.com/luckyhegde6/TradeNext), a Next.js 16 + Prisma 8 + PostgreSQL (TimescaleDB) app for NSE (India) market data, portfolio management, capital gains tax, F&O analytics, dividends, rebalancing, alerts, and AI-driven daily recommendations.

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
| [Admin Console](Admin-Console) | `/admin` role gate, sidebar with utils/telegram sub-consoles, subsystems admins can drive (AI, cron ledger, workers, monitoring, ingestion, users, Decision Tuning, notifications), 78 admin API route files (verified Dec 2026) | `app/admin/layout.tsx`, `app/admin/*`, `app/api/admin/*` |
| [Explainers & Screenshots](Explainers-and-Screenshots) | Visual, source-verified HTML guides + full-page Chrome captures for user pages/APIs, admin pages/APIs, platform capabilities and Decision Engine Tuning | `docs/explainers/*.html`, `docs/decision-engine-tuning-explainer.html` |
| [Decision Engine](Decision-Engine) | Provider-agnostic `lib/services/decision/` layer built on **Laya** (local, free) — Choice/Score/Noul primitives + calibrated confidence, ACT/REVIEW/ESCALATE gating, and how it powers the daily recommendation engine, Swing auto-generate, IPO analysis, stock AI analysis and watchlist/alerts | `lib/services/decision/*`, `lib/services/laya/*` (P0–P3 port), `docs/designDoc/ph22-laya-decision-engine-design.md` |
| [Laya → JS Porting Guide](Laya-Porting-Guide) | How the Python `NandhaKishorM/laya` runtime is ported to TypeScript — what references what (module map), the two Python deps (tokenizer WASM + ONNX backbone), parity surfaces, phased port, risks | `docs/designDoc/ph22-laya-js-extraction-plan.md`, `docs/laya.md`, `memory.md` §1 |
| [Jev & the Decision Model](Jev-Decision-Model) | TypeSafe **Jev** (hosted System One model) — primitives, confidence routing, SDK; **docs-only reference** — implementation is Laya-based | `docs/jev.md`, `docs/jev-tradenext-integration.md` |
| [Google Sheets Tracker Setup](Google-Sheets-Tracker-Setup) | End-to-end runbook for the append-only Sheets export: Cloud project + Sheets API, OAuth consent (Internal vs Testing / 7-day token expiry), the Desktop-vs-Web client trap, the 6-tab contract, refresh-token mint, env vars, header policy, admin console operations + drain semantics, troubleshooting | `lib/services/googleSheets/*`, `scripts/dev-checks/google-oauth-consent.mjs` |
| [CI Checks](CI-Checks) | GitHub Actions gates on PR → `main`: Quality Gate (context budget, tsc baseline, Jest, build-warning + static checks), Playwright + TimescaleDB, Security Scan, Netlify 250 MB function-size guard, scheduled Lighthouse/Artillery, deploy & changelog workflows | `.github/workflows/*.yml` |
| [Prisma 8 Hybrid Runtime](Prisma-8-Hybrid-Runtime) | Spec 44 transitional dual runtime: Prisma 7 `prisma`/`db` + Prisma 8 RC `prisma8`/`db8`, native contract + `contract emit`, `db sign`/`migration plan`/`db migrate`, call-site transform table, parity hotspots, status 2026-12-06 (not production) | `lib/prisma.ts`, `lib/db-guard.ts`, `lib/db-raw.ts`, `prisma/contract.prisma`, `prisma.config.ts`, `.agents/docs/prisma-8-*.md` |
| [Orchestration](Orchestration) | Canonical harness: dispatch → capability probe (Tier A/B) → decompose → monitor → closed outcomes → verified handoff; no nested subagents, no auto git, no `.env*`, no shared-file parallel, append-only streams, DAILY/LIBRARY skills | `.agents/orchestration-loop.md`, `.agents/agents/orchestrator*.md`, `.agents/handoffs/SCHEMA.md`, `.opencode/opencode.json` |

## Guides (for users)

| Page | Covers |
|------|--------|
| [Getting Started](Getting-Started) | Join → admin approval → login, password-reset flow, linking Telegram (@tradenext6Bot) |
| [New User Guide](User-Guide) | Screenshot tour: dashboard, recommendations, portfolio, alerts, F&O, first-time checklist |

## What's New

- **Dec 12 2026** — **Decision Engine Tuning (Spec 50) shipped to the admin console**, with `select`/`slider`/numeric `input`/`chart`, transactional `Secret.metadata` persistence, audit tags and honest `INSUFFICIENT DATA`. Follow-ups: notification Zod + date filters, performance status/columns/confidence fixes, recommendation lifecycle + Swing performance scope (Spec 53), and admin API auth hardening (Spec 52: cache/ingest/results-comparison admin guards, user-scoped alert checks, admin-role DB routes, `DELETE /api/alerts`, from-zip confinement, live worker-engine state). New: [[Explainers and Screenshots]] with full-page Chrome captures. Spec 51 worker-console resilience implemented (independent panels, resilient fetches, neutral idle/standby, async Run Now, baseline mirror fallback, login-expired redirect). Verified Jest **163/163 (2,259 passed / 4 skipped)**, `tsc` clean, lint 0 errors, quickbuild **204/204**.
- **Dec 6 2026** — New wiki pages: [CI Checks](CI-Checks) (GitHub Actions gates), [Prisma 8 Hybrid Runtime](Prisma-8-Hybrid-Runtime) (Spec 44 transitional dual runtime — **hybrid, not pure Prisma 8; not production; no tested full-migration claim**), and [Orchestration](Orchestration) (canonical dispatch/monitor/hand-off harness). All mermaid labels quoted for GitHub's stricter renderer.
- **Sep 28 2026** — New wiki page: [Google Sheets Tracker Setup](Google-Sheets-Tracker-Setup) — end-to-end runbook for the append-only Google Sheets export (Cloud project, Sheets API, OAuth consent + token expiry, Desktop-vs-Web client trap, 6-tab contract, refresh-token mint, env vars, header policy, drain semantics, troubleshooting). **Live end-to-end verification is not claimed** — see the page's Verification status table.
- **Sep 25 2026** — **Decision Engine implemented (v3.41.0 → v3.41.3, all committed)**: engine core + POC A/B (v3.41.0), monitoring + admin Decision Engine tab + e2e hardening (v3.41.1), recommendations plan-limit fallbacks (v3.41.2), and the **real Laya inference runtime** — P1 pure-TS ports, P2 WASM tokenizer parity, P3 chained `encoder_q8 → head_q8` ONNX forward — behind `DECISION_LAYA_REAL=1` (mock default, byte-identical). See [Decision Engine](Decision-Engine) + [Laya → JS Porting Guide](Laya-Porting-Guide).
- **Sep 23 2026** — New wiki pages: [Decision Engine](Decision-Engine) (architecture + how Laya powers daily recommendations, Swing, IPO, stock AI analysis, watchlist) and [Laya → JS Porting Guide](Laya-Porting-Guide) (full module-by-module Python→TS extraction of [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya)). **Implementation is Laya-based**; Jev is now a docs-only reference.
- **Sep 22 2026** — New wiki page: [Jev & the Decision Model](Jev-Decision-Model) — TypeSafe's hosted System One model + the primitives/confidence-routing concepts shared by the TradeNext decision layer (now Laya-led, see [Decision Engine](Decision-Engine)).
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
