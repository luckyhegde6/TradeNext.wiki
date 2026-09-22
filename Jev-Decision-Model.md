# Jev & the TradeNext Decision Engine

> **Status**: **Docs-only reference** — Jev is NOT implemented. The TradeNext decision engine is built on its local Apache-2.0 counterpart **Laya** (see [Decision Engine](Decision-Engine) + [Laya → JS Porting Guide](Laya-Porting-Guide)). This page documents the Jev concepts (primitives, confidence routing, SDK) that motivated the engine.
> **Source of truth**: https://docs.typesafe.ai · https://huggingface.co/convaiinnovations/laya

Jev is TypeSafe AI's **System One decision model** — a hosted, non-text-generative model that turns a **state** plus **atomic questions** into typed answers with calibrated probabilities. It documents the design language of TradeNext's decision layer (`lib/services/decision/`, Laya-based): Choice/Score/Noul primitives, confidence-gated ACT/REVIEW/ESCALATE routing.

---

## What Jev is

| Property | Value |
|----------|-------|
| Vendor | TypeSafe AI (cofounder co-invented RLHF; RLCD training) |
| Model | `jev-1.13.0` / `jev-latest` (SDK default) |
| Endpoint | `POST https://api.typesafe.ai/v1/systemone` |
| Access | **Hosted proprietary API** — NOT open source (the `github.com/answers-ai/jev` repo is 404) |
| Paradigm | **Judge, not generator** — typed answers + calibrated probabilities in one pass, no free text |
| Latency | ~100–150 ms per decision (marketing claims vary) |
| License of local alternative | **Laya** (`convaiinnovations/laya`, Apache-2.0, ~33 ms/pass) |
| SDK | `@typesafe-ai/sdk` v0.6.0 (Node 20+, env `TYPESAFE_API_KEY`, model `jev-latest`) |

### Key principle

> The model **never decides what to do next** — it answers the questions you ask. All routing, thresholds and actions live in YOUR code.

---

## How it works

One request = one **state** (string / JSON / array) + `questions[]` (atomic decisions). The model evaluates every question against the same state in parallel (fan-out), returning typed answers with probabilities + a **confidence** derived from probability shape (peaked = confident, flat = uncertain).

```mermaid
flowchart LR
    S["YOUR code<br/>state + questions[]"] -->|"POST /v1/systemone"| API["api.typesafe.ai<br/>System One"]
    API --> J["Jev jev-latest"]
    J --> A["typed answers<br/>+ probabilities<br/>+ confidence"]
    A --> G["gate.decide(conf, risk)"]
    G -->|"high"| ACT["ACT<br/>auto-apply"]
    G -->|"medium"| REV["REVIEW<br/>pending queue"]
    G -->|"low"| ESC["ESCALATE<br/>OpenRouter agent / human"]
```

### The three primitives

| Primitive | Answer shape | Use for |
|-----------|--------------|---------|
| `choice` | `{ choice, probabilities[], confidence }` | Pick one of N named options |
| `score` | `{ score, probabilities[], confidence }` | Position on an ordered rubric (non-integer allowed) |
| `noul` | `{ noul: 0–1 }` | Truth value ("is X true?") |

```mermaid
flowchart TB
    subgraph REQ["Decision request"]
        QC["choice: bias<br/>options: bullish | neutral | bearish"]
        QS["score: setup_quality<br/>criteria: poor → excellent (ordered tuple)"]
        QN["noul: above_ma20"]
    end
    subgraph ANS["Typed answers"]
        AC["{ choice, probabilities[], confidence }"]
        AS["{ score, probabilities[], confidence }"]
        AN["{ noul }"]
    end
    QC --> AC
    QS --> AS
    QN --> AN
```

### SDK toolcalls (copy-paste)

```ts
import { TypeSafeClient, choice, score, noul } from "@typesafe-ai/sdk";

const client = new TypeSafeClient();              // reads TYPESAFE_API_KEY + defaults

const res = await client.systemOne({
  state: { symbol: "RELIANCE", price: 2950.4, changePct: 2.8, ma20: 2840.0 },
  questions: [
    choice({ name: "bias", options: ["bullish", "neutral", "bearish"] }),
    score({ name: "setup_quality", criteria: ["poor", "average", "good", "excellent"] }),
    noul({ name: "above_ma20" }),
  ],
});

console.log(res.answers["bias"]);           // { choice: "bullish", probabilities: [0.62, 0.24, 0.14], confidence: 0.71 }
console.log(res.answers["setup_quality"]);  // { score: 2.3, probabilities: [...], confidence: 0.55 }
console.log(res.answers["above_ma20"]);     // { noul: 0.97 }
```

> ⚠️ **SDK v0.6.0 gotcha**: `Score.criteria` is an **ordered tuple** — pass levels from worst → best.

---

## How it helps TradeNext

TradeNext today classifies with either hardcoded rules (cheap, brittle) or full OpenRouter text-agent calls (expensive, slow). Jev/Laya fill the **middle band**: ~ms calibrated judgments for guardrails, ranking and gating.

| Surface | Decision | Primitive | Example question |
|---------|----------|-----------|------------------|
| Screener rank fusion (POC A) | Rank screened stocks by rubric | `score` ×4 → weighted sum | "Rate setup/trend/momentum/risk vs rubric" |
| Swing AI gatecheck (POC B) | Valid to auto-generate targets now? | `noul` + `choice` | "Is it valid to auto-generate now? Regime?" |
| Alerts guardrails | Real anomaly or noise? | `noul` | "Is this a real breakout, not noise?" |
| Recommendation checks | Pick still valid? | `noul` | "Is this recommendation still active?" |

### Planned architecture

```mermaid
flowchart LR
    subgraph SVC["TradeNext services"]
        SCR["screenerEngine"]; SWG["swingAutoSeedService"]; ALR["alerts / guardrails"]
    end
    SCR -->|"POC A"| DEC["lib/services/decision/client.ts"]
    SWG -->|"POC B"| DEC
    ALR --> DEC
    DEC -->|"typesafe"| TSP["typesafeProvider.ts<br/>@typesafe-ai/sdk → Jev"]
    DEC -->|"laya"| LAYA["layaProvider.ts<br/>local, Apache-2.0"]
    TSP --> AUD["lib/audit.ts<br/>DECISION_EVALUATED"]
    LAYA --> AUD
```

### Confidence-gated routing (end to end)

```mermaid
sequenceDiagram
    participant APP as TradeNext service
    participant CL as decision/client.ts
    participant TP as TypeSafeProvider
    participant JEV as Jev (api.typesafe.ai)
    APP->>CL: evaluate(state, questions[])
    CL->>TP: provider.evaluate(request)
    TP->>JEV: POST /v1/systemone <br/> { state, questions }
    JEV-->>TP: answers + probabilities + confidence
    TP-->>CL: EvaluateResponse (typed, latencyMs)
    CL->>CL: decide(confidence, risk) <br/> ACT | REVIEW | ESCALATE
    CL-->>APP: EvaluateResponse (or null when disabled)
    APP->>APP: rank / gate / emit / escalate
```

- **Default inert**: `DECISION_PROVIDER=none` — engine off, existing rule-based paths unchanged. Rollback = remove env.
- **Failover**: `DECISION_PROVIDER=auto` → Laya local first, Jev cloud on error (retry ≤3, exp backoff, `DECISION_PROVIDER_FALLBACK` audit).
- **Zero schema pressure**: decisions are stateless; audit via `DECISION_EVALUATED` metadata — no new Prisma models in the POC.
- **Security**: `TYPESAFE_API_KEY` server-only; never in client, never in logs; admin-only routes.

---

## Related

| Link | Purpose |
|------|---------|
| [Decision Engine](Decision-Engine) | **The implemented engine** — Laya-based architecture + how it powers daily recommendations, Swing, IPO, stock AI analysis and watchlist |
| [Laya → JS Porting Guide](Laya-Porting-Guide) | How the Laya Python runtime is ported to TypeScript (what references what) |
| [ph22 design doc](https://github.com/luckyhegde6/TradeNext/blob/main/docs/designDoc/ph22-laya-decision-engine-design.md) | Engine design: lifecycle, API, tests, rollout |
| [docs/jev.md](https://github.com/luckyhegde6/TradeNext/blob/main/docs/jev.md) | Full Jev reference (contract, primitives, from-scratch guide) |
| [docs/jev-tradenext-integration.md](https://github.com/luckyhegde6/TradeNext/blob/main/docs/jev-tradenext-integration.md) | TradeNext SDK integration guide (reference only) |
| [docs/laya.md](https://github.com/luckyhegde6/TradeNext/blob/main/docs/laya.md) | Laya — the local Apache-2.0 counterpart (implementation basis) |
| [TypeSafe docs](https://docs.typesafe.ai) | Authoritative docs (primitives, patterns, SDK) |
| [Laya model card](https://huggingface.co/convaiinnovations/laya) | Local model weights + spec |
| [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) | Laya source repo (implementation basis) |

---

## Sources

Single source of truth: `docs/jev.md` + `docs/designDoc/ph22-laya-decision-engine-design.md` in the TradeNext repository (research extracted from TypeSafe docs + HuggingFace, 2026-09-22).