# CI Checks

> TradeNext's GitHub Actions gates protect `main`: every pull request is checked by the quality, test, security and function-size workflows. This page mirrors `.github/workflows/*.yml` — **the workflow YAML is the source of truth**; if code and wiki disagree, trust the repo.

---

## 1. Workflow inventory

| Workflow | File | Trigger | Jobs / what it checks |
|----------|------|---------|-----------------------|
| Quality Gate | `.github/workflows/quality-gate.yml` | PR → `main` | `context-budget`, `tsc-baseline`, `quality-gate` |
| Playwright Tests | `.github/workflows/playwright.yml` | push + PR → `main`/`master`, manual dispatch | TimescaleDB service, migrate + seed, browser suite, report artifact + GitHub Pages |
| Security Scan | `.github/workflows/security.yml` | weekly cron (Mon 03:00 UTC) + PR → `main` | `security-scan` (npm audit / Trivy / lint), `secrets-scan` (TruffleHog) |
| Netlify Function Size | `.github/workflows/netlify-function-size.yml` | PR → `main` | Full Netlify build, then every function ZIP asserted < 250 MB |
| Performance Monitoring | `.github/workflows/performance.yml` | daily cron (02:00 UTC) + manual dispatch | Lighthouse CI + Artillery API load test |
| Deploy | `.github/workflows/deploy.yml` | push → `main`, or Quality Gate completion | Client generation, tests, build, Netlify deploy action |
| Update Changelog | `.github/workflows/changelog.yml` | push → `main`, or merged PR | Conventional-commit changelog + optional release tag / GitHub release |

### Gate flow

```mermaid
flowchart TD
    PR["Pull request to main"] --> QG["Quality Gate"]
    PR --> PW["Playwright Tests"]
    PR --> SEC["Security Scan"]
    PR --> SIZE["Netlify Function Size"]

    subgraph QGJ["Quality Gate jobs"]
        CTX["context-budget<br/>check-doc-sizes.mjs"]
        TSC["tsc-baseline<br/>check-tsc-baseline.mjs"]
        QT["quality-gate<br/>Jest + quickbuild + static checks"]
    end

    QG --> CTX
    QG --> TSC
    QG --> QT

    CTX --> GATE{"All gates green?"}
    TSC --> GATE
    QT --> GATE
    PW --> GATE
    SEC --> GATE
    SIZE --> GATE

    GATE -->|"yes"| OK["Eligible to merge"]
    GATE -->|"no"| FIX["Blocked: fix and re-run"]

    OK --> DEP["Deploy workflow on main<br/>Netlify production"]
    OK --> PG["Publish Playwright report<br/>to GitHub Pages"]
```

---

## 2. Quality Gate — the three jobs

| Job | Dependencies | Check | Notes |
|-----|--------------|-------|-------|
| `context-budget` | none (no `npm ci`) | `node scripts/dev-checks/check-doc-sizes.mjs` | Uses Node built-ins only — runs in seconds |
| `tsc-baseline` | `npm ci` | `node scripts/dev-checks/check-tsc-baseline.mjs` | TypeScript baseline gate (46 exact errors allowed; production 0) |
| `quality-gate` | `npm ci` | Jest (`--watchAll=false --passWithNoTests`), `quickbuild`, 4 static checks | Build warnings must be 0 |

**Build warning gate:** `npm run quickbuild` output is teed to a log, then `awk` counts lines matching `warn` but not starting with `npm warn`. A clean build is 0 warnings. `awk` is used deliberately — `grep` exits 1 on zero matches, which under `bash -e` would abort before the count prints.

**Static checks inside `quality-gate`:**

| Check | Rule |
|-------|------|
| Prisma placement | no `new PrismaClient` under `app/` (excluding `api/`) |
| Secrets | no `process.env.NEXT_PUBLIC_.*KEY` anywhere (excluding `.github`, `node_modules`, `.next`) |
| Swagger | `app/api/openapi/route.ts` must exist |
| Logger | `lib/logger` must be referenced under `app/api` and `lib` |

Node version: 22 for all three Quality Gate jobs.

---

## 3. Playwright Tests

| Aspect | Value |
|--------|-------|
| Services | `timescale/timescaledb:latest-pg16` — a plain Postgres container will **not** work (`create_hypertable` extension required) |
| Node | 22, `cache: npm` |
| Install | `npm ci` — `postinstall` runs `prisma contract emit`, so the contract is ready |
| DB setup | `npx prisma db migrate` then `npx tsx prisma/seed.ts` |
| Browsers | `npx playwright install --with-deps` |
| Run | `npx playwright test`; `playwright.config.ts` `webServer` starts `npm run dev` on `:3000` |
| CI secrets (non-sensitive) | `AUTH_SECRET`, `DEMO_PASSWORD`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` set explicitly for reproducibility |
| Artifact | `playwright-report/`, 30-day retention |
| Pages | On `main` push, report (incl. trace viewer) published to `https://luckyhegde6.github.io/TradeNext/` |

See [Tasks, Cron & Workers](Tasks-Cron-Workers) and the repo's `playwright-e2e` skill for the committed suite details.

---

## 4. Security Scan

| Step | Blocking? | Detail |
|------|-----------|--------|
| `npm audit --omit=dev --audit-level moderate` | **Advisory** — `continue-on-error: true` | Reports only |
| Trivy filesystem scan → SARIF | Uploaded to GitHub Security tab (`security-events: write`) | `github/codeql-action/upload-sarif@v3` when the SARIF file exists |
| Security lint | Advisory findings | Greps `eval(` (fails), `innerHTML` (warns), direct `process.env.` in client code (warns) |
| High-severity prod-dependency gate | **Blocking** | `npm audit --omit=dev --audit-level high --json` → fails if `high > 0`; dev-only tooling excluded |
| TruffleHog OSS (`secrets-scan`) | Scan of `main..HEAD` | `--only-verified` — only confirmed secrets are reported |

Install step uses `npm ci --ignore-scripts` followed by `npx prisma contract emit` with a dummy `DATABASE_URL` — no live DB is contacted. Node version: 20.

---

## 5. Netlify Function Size (250 MB guard)

Guards against `The function exceeds the maximum size of 250 MB` deploy failures.

- Builds what Netlify would with `npx --yes @netlify/build` (production `CONTEXT`, `NETLIFY_SKIP_GIT=true`).
- Uses `@netlify/build` directly instead of `npx netlify build`: a fresh GitHub checkout has no project link/site ID, so the latter errors `Could not find project ID`.
- `DATABASE_URL` / `DIRECT_URL` point at the job's local Postgres service; migration is separate from the build.
- `node scripts/dev-checks/check-function-size.mjs` asserts every `.netlify/functions/*.zip` stays under 250 MB (30-minute job timeout).
- Node version: 22.

History: v3.59.1 / v3.60.0 added this PR gate after function-size and standalone-runtime regressions; see [Architecture Overview](Architecture-Overview).

---

## 6. Performance Monitoring (scheduled, non-PR)

| Job | Threshold |
|-----|-----------|
| Lighthouse CI (`treosh/lighthouse-ci-action@v10`, 3 runs) | performance >= 0.8, accessibility >= 0.9 |
| Artillery API load test (60 s warm-up @ 5/s + 120 s sustained @ 10/s) | avg response < 1000 ms, p95 < 2000 ms |

Load-test targets: `/api/nse/stock/SBIN/quote` (weight 60), `/api/nse/index/NIFTY%2050/quote` (30), `/api/company/SBIN` (10). Results uploaded as `performance-test-results`. Node version: 20.

---

## 7. Deploy & Changelog workflows

- **Deploy** runs on `push` to `main` or successful completion of Quality Gate. It generates the API client, runs Jest, `quickbuild`, then `nwtgck/actions-netlify` with `publish-dir: "./out"`. Netlify's own build configuration lives in `netlify.toml` (see [Architecture Overview](Architecture-Overview)).
- **Update Changelog** generates entries from conventional commits since the last tag and commits `[skip ci]`. A `release`-labelled merged PR also creates a version tag + GitHub release.
- Agent rule: PR merge, deploy and release are **user-only** actions — agents prepare, never merge. See [Orchestration](Orchestration).

---

## 8. Local equivalents

| CI check | Local command |
|----------|---------------|
| Injected context budget | `node scripts/dev-checks/check-doc-sizes.mjs` |
| TypeScript baseline | `node scripts/dev-checks/check-tsc-baseline.mjs` |
| Unit/component tests | `npm run test` (run alone, never chained with `;`) |
| Build | `npm run quickbuild` (same command Netlify runs) |
| Function size | `node scripts/dev-checks/check-function-size.mjs` after a local `npx netlify build` |
| Browsers | `npm run test:e2e` / `npm run test:e2e:ui` |

## Sources

- `.github/workflows/quality-gate.yml`
- `.github/workflows/playwright.yml`
- `.github/workflows/security.yml`
- `.github/workflows/netlify-function-size.yml`
- `.github/workflows/performance.yml`
- `.github/workflows/deploy.yml`
- `.github/workflows/changelog.yml`
- `AGENTS.md` (version history v3.59.1–v3.62.1; verification commands)
