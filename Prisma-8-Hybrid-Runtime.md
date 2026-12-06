# Prisma 8 Hybrid Runtime (Spec 44)

> Status: **Hybrid, not pure Prisma 8.** Planning started 2026-11-21; a **partial local implementation** is recorded in the source doc's §11 status update (2026-12-06). **Not production; no package/schema/env change by the doc-writer; no tested full-migration claim.** This page mirrors `.agents/docs/prisma-8-upgrade.md` and `.agents/docs/prisma-8-call-site-migration.md` — those files are the source of truth.

---

## 1. What "hybrid" means

TradeNext is mid-upgrade from Prisma ORM **7.10.1** to **8.0.0-rc.34** (RC used for CLI/MCP planning; final version to be re-confirmed). Both runtimes are exported from `lib/prisma.ts` during the transition:

| Export | Runtime | Call shape |
|--------|---------|-----------|
| `prisma` / `db` / default | Prisma 7 (transitional) | `prisma.<model>.<op>()` |
| `prisma8` / `db8` | Prisma 8 RC | `db8.orm.public.<Model>...`, `db8.raw`, `db8.query`, `db8.execute`, `db8.transaction` |

**Rule:** never mix both clients in one function; do not migrate a domain that has no test. `@prisma/client` packages remain until cutover.

### Runtime map

```mermaid
flowchart TD
    CALL["App call sites<br/>lib/ · app/ · scripts/"] --> P7["Prisma 7 lane<br/>prisma / db<br/>prisma.model.op()"]
    CALL --> P8["Prisma 8 lane<br/>prisma8 / db8<br/>db8.orm.public.Model"]

    P7 --> GUARD["lib/db-guard.ts<br/>shared parity: ops counter<br/>breaker · timeout · error class"]
    P8 --> GUARD

    GUARD --> RAW["lib/db-raw.ts<br/>raw lane + codecs"]
    GUARD --> MIRROR["lib/sqlite.ts<br/>SQLite mirror (separate)"]
    GUARD --> DB["PostgreSQL / TimescaleDB"]
```

---

## 2. Baseline surface (source doc §2)

| Area | State |
|------|-------|
| Packages | Prisma 7 `@prisma/client` `^7.10.1`, `@prisma/adapter-pg` `^7.10.1`, `@prisma/extension-accelerate` `^3.0.1`, `@prisma/instrumentation` `^7.10.1` retained; Prisma 8 CLI `prisma@8.0.0-rc.34` + `@prisma/orm-postgres@8.0.0-rc.24`. Verify `node_modules` before trusting |
| Schema | `prisma/schema.prisma` (v7 PSL, ~1859 lines, 85 models) **plus** native Prisma-8 contract `prisma/contract.prisma` (printed from `schema.prisma`) |
| Config | `prisma.config.ts` uses `definePrismaConfig` + `@prisma/orm-postgres/config` `ormConfig`, `contract: 'prisma/contract.prisma'`, `db.connection = DIRECT_URL || getDatabaseUrl()` (DDL requires direct non-pooled URL), `migrations.dir = 'prisma/migrations'`, `output = 'prisma/generated'` |
| Migrations | Legacy Prisma-7 `migration.sql` + Prisma-8 `prisma/migrations/app/*` baseline `20261205T1927_baseline` + `refs/db.json` + snapshots. `npm run build` = `npx prisma contract emit && npx prisma db migrate`; `postinstall` = `npx prisma contract emit`; **no `prisma generate`, no `prisma migrate deploy`** |
| Runtime | `lib/prisma.ts`: env-selected Accelerate or pg-adapter+Pool, Accelerate extension, `$allOperations` ops counting / write budget, plan-limit breaker, per-query timeout, DB error classification, benign P2002 handling |
| OTel/logging | `lib/otel.ts` opt-in instrumentation; opt-in dev query logging |
| Build/deploy | `netlify.toml` `[build] command` = `npx prisma contract emit && node scripts/predeploy/preserve-mirror.mjs && npm run quickbuild`; **no `prisma db migrate` on Netlify** (P1001), no `prisma generate`, no `prisma db update` |

---

## 3. Prisma 7 → 8 command mapping

| Prisma 7 | Prisma 8 direction | TradeNext impact |
|----------|--------------------|------------------|
| `schema.prisma` as primary schema | Contract (`.prisma`) with migration metadata | Convert schema/config and migration ownership carefully |
| `prisma generate` | `contract emit` → `prisma/generated` | Build/CI/Netlify scripts, tsconfig paths, imports |
| `prisma migrate ...` | `db sign` / `migration plan` / `db migrate` | High-risk migration runbook handoff |
| `new PrismaClient()` + `@prisma/client` | `@prisma/orm-postgres` + generated ORM | `lib/prisma.ts`, scripts, tests, mocks |
| `prisma.user.findMany()` | `db8.orm.public.User...` | Broad mechanical refactor across 100+ call sites |
| `prisma validate` | No separate validate command (emit reports invalid schema) | Developer workflow + CI checks |
| `prisma db push` | `prisma db update` (non-prod only) | Never in production |
| `prisma studio` | `npx prisma@7.10.1 studio` | Prisma-7 tooling retained |

CLI evidence: `npx prisma --version` → `8.0.0-rc.34`; `npx prisma validate` and `npx prisma migrate status` return `CLI.V7_COMMAND` — the local CLI is already v8 while repo config/workflow remain v7, so a coordinated conversion is required, not command substitution.

---

## 4. Call-site transform table (Phase 3 pilot)

| Prisma 7 | Prisma 8 (`db8`) | Note |
|----------|-------------------|------|
| `prisma.user.findUnique({ where: { email } })` | `db8.orm.public.User.first({ email })` | Namespace `public`; `first()` adds `LIMIT 1` |
| `prisma.user.findFirst({ where, orderBy })` | `db8.orm.public.User.where({...}).orderBy(...).first()` | |
| `prisma.user.findMany({ where, select, include, orderBy, take, skip })` | `db8.orm.public.User.where(...).select(...).include(...).orderBy(...).limit(...).offset(...).all()` | `all()` is single-consumption |
| `prisma.user.count({ where })` | `db8.orm.public.User.where(...).aggregate((a) => ({ total: a.count() }))` | Returns `{ total }`, not `number` |
| `prisma.user.create({ data: { ... } })` | `db8.orm.public.User.create({ ... })` | Flat values — no `data` wrapper |
| `prisma.user.update({ where, data })` | `db8.orm.public.User.where({...}).update({...})` | `where` required before `update` |
| `prisma.user.upsert({ where, create, update })` | `db8.orm.public.User.upsert({ create, update, conflictOn: { email } })` | `conflictOn` names the unique constraint |
| `prisma.$transaction(async tx => ...)` | `db8.transaction(async tx => tx.orm.public.User.create(...))` | Run every query through `tx` |
| `prisma.$queryRaw` | `db8.query(db8.raw.sql\`...\`.returnsRow({ col: 'pg/text@1' }).build())` | Declare each column's codec id |
| `prisma.$executeRaw` | `db8.execute(db8.raw.sql\`...\`.affectedCount().build())` | Resolves `{ affectedRows }` |
| `import type { Prisma, User } from '@prisma/client'` | `import type { Models } from '@/prisma/generated/contract'` (`Models.public_User`) | Plus `@prisma/orm-postgres/orm-client` input types |

**Review checklist (per file):** flat `create`/`update` payloads; no `where` wrapper left on `first()`; every `all()` consumed once; `P2002` → `23505` via `lib/db-utils.ts isBenignUniqueConflict`; plan-limit breaker and SQLite mirror fallbacks preserved; `null → HOLD` mapping untouched; tests mock `db8.orm.public.<Model>` with the same method names; `npx tsc --noEmit` + the file's Jest suite + `npx eslint <file>` pass; no other domain touched.

**Known traps:** model roots are namespaced (`db8.orm.public.*`; flat `db8.orm.*` only on SQLite); JSON columns keep the stable-stringify comparison; **Decimal columns return as `string`** (audit `.toNumber()`, `Decimal.isDecimal`, `new Decimal`, `.plus/.minus/.mul/.div/.cmp`); interactive transactions are bounded; raw codec ids fail at execution, not build; `lib/sqlite.ts` is a separate mirror — never migrate it in this phase.

---

## 5. Parity hotspots (`lib/prisma.ts`)

- URL selection (local / remote / Accelerate / direct), singleton `globalThis` behavior.
- Ops counter (IST day) and write-budget guard (`DB_WRITE_BUDGET`).
- Plan-limit breaker fast-fail / half-open recovery.
- Per-query timeout (`PRISMA_QUERY_TIMEOUT_MS`, `PrismaQueryTimeoutError`).
- DB error recording/classification and benign P2002 suppression.
- Query/ops observability and OTel initialization ordering.
- Caching semantics from `withAccelerateCache` / `cacheStrategy`.
- 85-model breadth; SQLite mirror/outbox push sinks need regression tests.

---

## 6. Status update 2026-12-06 (from source, not re-verified here)

- Native Prisma-8 contract source is `prisma/contract.prisma`; `contract emit` storage hash unchanged `9377d9db…6d16`.
- Local Docker DB signed (`db sign`), `db` ref advanced, baseline migration planned; `migration check` passed; `db migrate --show` no-op; `db verify` green.
- `lib/prisma.ts` has a Prisma-8 runtime core (`prisma8`/`db8`) + `lib/db-guard.ts` middleware parity; Prisma-7 export retained transitionally; unit parity, `tsc`, eslint clean; local smoke of raw + ORM lanes passed.
- Phase 3 pilot: `lib/services/syncedDataService.ts` migrated, 8/8 tests. Remaining domains pending.
- **Not pure Prisma 8; not all tests green; no production changes.**

### Open work / risks

- Complete Option A: migrate remaining `prisma.<model>` call sites, raw lanes, `$transaction`, direct `@prisma/client` imports, seeds/scripts/mocks; remove Prisma-7 packages — **not done**.
- Full parity (OTel, cache, `$transaction`, raw, error remap, `null → HOLD`, SQLite mirror, `runInChunks`) — **not done**.
- Migration rehearsal on non-prod + production cutover require **separate explicit approval** (backup, rollback, `DATABASE_URL` + direct non-pooled `DIRECT_URL`) — **not done**.
- Full verification (`npm ci`, `contract emit`, `tsc`, Jest, lint, `quickbuild`, `db verify`, Playwright, Netlify preview) — **not done**.
- RC risk (`8.0.0-rc.34` may change), API parity, migration baseline safety, bundle/cold-start and DB-op regressions, Jest mocks assuming current module shapes.

## Sources

- `.agents/docs/prisma-8-upgrade.md`
- `.agents/docs/prisma-8-call-site-migration.md`
- `.agents/specs/44-prisma-8-upgrade.md`
- `.agents/plans/44-prisma-8-upgrade.md`
- `docs/designDoc/ph44-prisma-8-upgrade-design.md`
- `prisma/contract.prisma`, `prisma.config.ts`, `lib/prisma.ts`, `lib/db-guard.ts`, `lib/db-raw.ts`, `AGENTS.md`
