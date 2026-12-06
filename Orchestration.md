# Orchestration (Canonical Harness)

> This page mirrors `.agents/orchestration-loop.md` — the **single source of truth** for TradeNext's dispatch → monitor → recover → hand-off loop. It is **harness only**: no app-code edits, no schema/package/env/prod changes. If code and wiki disagree, trust the repo.

---

## 1. Scope and non-goals

- **Harness only.** Implement the orchestration loop, tool/permission wiring and stream conventions. No app features, tests or schema changes.
- **Canonical skills live in `.agents/skills/<name>/SKILL.md`.** Never create `.opencode/skills`; no duplicates.
- **No nested subagents.** A dispatched child never spawns another subagent; a task from another agent counts as a user request with no extra authority. No `experimental.subagent_depth`.
- **No auto git.** No auto-commit, push, PR, merge or deploy. Git ops only on explicit user request; `git status` / `git diff` are read-only and safe. No `gh` unasked.
- **No sensitive ops without explicit grant.** No schema/package/env/prod changes, no package installs, no `.env*` access, no secrets/PII in output, no `rm -rf`, no DB modifications, no auth/admin changes. No Prisma in the harness.
- **No silent failures.** Record blockers; `blocked` + owner + next; closed outcomes only; no retry loop; safe fallback. **No tested claim** unless commands were run and outputs observed.
- **Serialize shared files.** Canonical writes are orchestrator-owned; shared files are never edited in parallel. Subagents append only to a unique `## Stream <id>`.

### The loop (no-deadlock)

```mermaid
flowchart TD
    START["Dispatch:<br/>timeout budget + stream id + agent + scope"] --> PROBE{"Capability probe<br/>Tier A available?"}
    PROBE -->|"yes"| TA["Tier A<br/>parallel subagents"]
    PROBE -->|"provider-blocked"| TB["Tier B<br/>chunked sequential inline"]

    TA --> DECOMP["Decompose:<br/>independent or depends-on"]
    TB --> DECOMP
    DECOMP --> MON["Monitor:<br/>liveness + budget"]

    MON --> OUT{"Closed outcome"}
    OUT -->|"completed"| VERIFY["Verify diff + required checks"]
    OUT -->|"error / timeout / stalled"| RETRY["Max 1 retry,<br/>then downgrade stream"]
    OUT -->|"blocked / needs context"| ASK["Orchestrator asks user"]

    RETRY --> MON
    ASK --> MON
    VERIFY --> HAND["Handoff: files, not prose<br/>append-only stream"]
```

**Closed outcomes** (nothing else): `provider-blocked | timeout | stalled | error | completed`. Max **1 retry** per stream for transient `error|timeout|stalled`; **never retry `provider-blocked`**. Second failure downgrades that stream to Tier B; other streams keep running.

Capability probe: one trivial read-only dispatch per session/turn. Success → Tier A; deterministic provider block → `provider-blocked`, switch the whole turn to Tier B, say once, no retry. Never block on Tier A; every stream needs a Tier B path. No sleep/poll — use `<background-result>`. Turn budget ≤ ~50% on dispatches.

---

## 2. Hard rules at a glance

| Rule | Meaning |
|------|---------|
| Unique stream id | Append-only `## Stream <id>`; never rewrite another stream's section |
| No shared-file parallel | Shared files (`.opencode/opencode.json`, `.agents/AGENT-SKILL-MATRIX.md`, agents, handoffs, root `*.md`, `prisma/`, `package.json`, `.env*`) serialized by orchestrator |
| No nested `subagent` | Children use `read`/`edit`/`write`/`shell`/`execute`/`skill`/`question` + `memory`/`filesystem`/`sequential-thinking` |
| Merge / deploy are user-only | PR merge, deploy, production and release are never agent actions; `gh pr merge` stays denied |
| Secrets / PII | Never read/print/write `.env*`; redact tokens, passwords, connection strings; no PII in examples |
| Grant escalation | Child cannot self-grant; orchestrator asks user, updates permissions/todo, then respawns/follows up |
| Verification before claims | `npx tsc --noEmit`, `npm run test` **alone**, `npm run lint`, `npm run quickbuild`, Playwright, `git diff`/`git status` — report observed output or `not tested` |
| Session records | `.agents/sessions/<YYYY-MM-DD>-<hash>/{decisions.md,flow.md}` mandatory, no secrets |

---

## 3. Scenario routing

Route each request to the smallest agent set that can finish it. Left of `/` = requested ECC role; right = TradeNext agent wired in this repo when that role is unavailable.

| Scenario | Agent(s) |
|----------|----------|
| Feature development | `feature-developer` / `orchestrator` + `plan` + `tdd` + `code-writer` + `qa` + `doc-writer` |
| Deep research | `deep-researcher` / `explore` |
| UI builder | `ui-builder` / `ux-designer` |
| E2E tester | `e2e-tester` / `e2e-agent` |
| E2E feature dev | `e2e-feature-developer` / `e2e-agent` + `code-writer` |
| DB migration | `db-migration` / `devops` |
| Bug analysis | `bug-hunter` |

Fallback: when a specialized agent is unavailable, use the general-purpose agent (`general`) with broader tools **but the same safety gates** — fallback never widens authority. If it cannot respect a gate, mark `blocked` + owner + next.

---

## 4. Output shape (bounded, no transcripts, no secrets)

| Section | Required content |
|---------|------------------|
| `## Subagent Status` | One row per dispatch: `| Dispatch | Agent | Tier | Budget | Outcome | Notes |`; closed outcomes; `none … no dispatch` when nothing dispatched |
| `## Handoff Summary` | ≤15 lines: Tier used · State · Verified (commands+outputs or `not tested`) · Blocked (+owner+next) · Next |
| Changed files | What changed, why, evidence (commands + outputs); `Ruling`; stop reason (done / needs user decision / blocked) |

Resume-from files: `@HANDOFF.md`, `.agents/handoffs/active/latest.md`, `.agents/session-todos.md`, `.agents/sessions/...`, `.agents/master-todo.md`, `memory`. Near compaction, harvest learnings into `.agents/Lessons.md`, `.agents/agent-memory.md`, `.agents/master-todo.md`, `.agents/session-todos.md`, `.agents/sessions/...`, `.agents/skills/`, `.agents/agents/`, `.agents/rules/`, `memory`.

---

## 5. DAILY / LIBRARY skill trim (`agent-sort`)

- **DAILY** (always loaded): `ecc-conventions`, `docs-workflow`, `docs-updater`, `shell`, `superpowers`, `ponytail`, `bug-finder`, `api-design`, `backend-patterns`, `frontend-patterns`, `nse-integration`, `prisma-client-api`, `playwright-e2e`, `playwright-debug`, `netlify-deploy-debug`, `security-review`, `.agents/rules`, `.agents/orchestration-loop.md`, `.githooks`, `/orchestrate`, `/docs-update`, `/pre-commit-check`.
- **LIBRARY** (reachable, not always-loaded): remaining canonical `.agents/skills/*` and occasional commands/agents. `LIBRARY` ≠ delete; no re-import.
- No batch imports, no `.opencode/skills`, no nested subagents, no `experimental.subagent_depth`, no package/schema/env/prod changes, no `.env*`, no auto git.
- Evidence-backed in `.agents/docs/agent-sort-trim.md`; **not tested**.

---

## 6. Related pages

- [CI Checks](CI-Checks) — the automated gates that run before merge/deploy
- [Prisma 8 Hybrid Runtime](Prisma-8-Hybrid-Runtime) — Spec 44 transitional dual runtime
- [Tasks, Cron & Workers](Tasks-Cron-Workers) — the runtime job system the harness may orchestrate around
- [Admin Console](Admin-Console) — operator surfaces for cron/workers/monitoring

## Sources

- `.agents/orchestration-loop.md`
- `.agents/master-todo.md`
- `.agents/agents/orchestrator.md`
- `.agents/agents/orchestrator-health.md`
- `.agents/handoffs/SCHEMA.md`
- `.agents/handoffs/flow/agent-to-agent.md`
- `.agents/commands/orchestrate.md`
- `.agents/AGENT-SKILL-MATRIX.md`
- `.agents/rules/session-memory-rules.md`
- `.agents/rules/secrets-and-pii.md`
- `.opencode/opencode.json`
