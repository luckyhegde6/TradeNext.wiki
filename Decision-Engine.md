# Decision Engine (Laya-based, ph22)

> **Status**: **IMPLEMENTED & COMMITTED (v3.41.0 → v3.41.3)** — engine core + POC A/B (spec 16), monitoring + admin Decision Engine tab (v3.41.1), recommendations plan-limit fallbacks (v3.41.2), and the **real Laya inference runtime P1–P3 + real provider path** (spec 18 · v3.41.3). Real forward live behind `DECISION_LAYA_REAL=1` (chained 503 MB `encoder_q8 → head_q8` ONNX); default = Laya **mock**, byte-identical. Jev = docs-only reference. P4–P6 (full ≥189-case parity fixtures, shortlist wiring) pending.
> **Source of truth**: `docs/designDoc/ph22-laya-decision-engine-design.md` in the TradeNext repo
> **Port mechanics**: see [Laya → JS Porting Guide](Laya-Porting-Guide)
>
> **Dec 2026 correction (source-verified):** current repo source shows no verified callers of `lib/services/decision/` and no Laya provider wiring on the production prediction path. Production Daily/Swing predictions use `lib/services/ai/{recommendation-agent,swing-agent,fallbackAnalysis}` + `recommendationLevelEvaluator`. The implemented admin surface today is **Decision Engine Tuning (Spec 50)** at `/admin/decision-engine-tuning` (`Secret.metadata` persistence, `select`/`slider`/`input`/`chart`, honest `INSUFFICIENT DATA`) — see [[Explainers and Screenshots]]. Treat the "powers five surfaces" claim below as historical/unverified against current code until re-confirmed.

TradeNext adds a **provider-agnostic decision layer** built on Laya's System One paradigm: a `state` + atomic questions → **typed answers (choice / score / noul) + calibrated probabilities + confidence**, in-process and free. This page explains the engine architecture and how it powers decisions across five TradeNext surfaces.

## Why a decision engine?

Today every classification is either hardcoded rules or an expensive text-generative OpenRouter agent call. Laya fills the **middle band**: cheap (~33 ms/pass), local, Apache-2.0, non-autoregressive (never generates text), 100+ languages, calibrated probabilities on every answer.

```mermaid
flowchart LR
    A["Caller<br/>(screener / swing / IPO / stock AI / watchlist)"] --> B["lib/services/decision/client.ts<br/>DECISION_PROVIDER"]
    B --> C["decision.evaluate(state, questions)"]
    C -->|"primary (local)"| D["layaProvider (JS port, free)"]
    D --> F["typed answers + probs + confidence"]
    F --> G["confidence = shape(probs)"]
    G --> H["gate.decide(conf, risk)"]
    H -->|"high"| I["ACT: auto-rank / auto-gate / auto-alert"]
    H -->|"medium"| J["REVIEW: queue / UI confirm"]
    H -->|"low"| K["ESCALATE: OpenRouter agent"]
    I --> L["audit: DECISION_EVALUATED"]
    J --> L
    K --> L
```

**Numbered flow**

1. Caller builds a `state` (string / JSON / array) + atomic `questions[]` (choice/score/noul with instructions + criteria).
2. `client.evaluate()` selects the provider from `DECISION_PROVIDER=none|laya` (unknown → warn + coerce to `none`); default `laya` → Laya provider (mock; engine inert only when `none`). `DECISION_LAYA_REAL=1` switches the Laya provider to the **real** local forward; the mock stays byte-identical.
3. Provider evaluates questions **in parallel against the same state** (speculative fan-out — latency barely grows with question count).
4. Answers: `{ choice, probabilities[], confidence }` · `{ score, probabilities[], confidence }` · `{ noul }`.
5. `confidence` from probability shape (peaked = confident, flat = uncertain).
6. `gate.decide()` applies **per-action, risk-scaled thresholds** → ACT / REVIEW / ESCALATE.
7. Every evaluation audited (`lib/audit.ts` action `DECISION_EVALUATED`): state-hash, answers, confidence, provider, latency.
8. Result feeds back as new state (loop closure).

## State machine

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> EVALUATING: request(state, questions)
    EVALUATING --> SUCCEEDED: provider returns typed answers
    EVALUATING --> FAILED: error/timeout
    FAILED --> EVALUATING: retry (≤3, exp backoff)
    SUCCEEDED --> GATED: confidence computed
    GATED --> ACT: high confidence (threshold)
    GATED --> REVIEW: medium confidence
    GATED --> ESCALATE: low confidence
    ACT --> IDLE
    REVIEW --> IDLE
    ESCALATE --> IDLE
```

## Primitives (Laya)

| Type | Answer | Confidence |
|------|--------|------------|
| **Choice** | `choice` (argmax index) + `probabilities[]` | `1 − H(p)/log(k)` |
| **Score** | `score` (Σ i·pᵢ expected value) + `probabilities[]` | `1 − H(p)/log(k)` |
| **Noul** | `noul` ∈ [0,1] (e.g., 1 = "novel/unusual/likely") | — |

Model footprints: english/typed 421M (ModernBERT-large, 512/1024 tok), multilingual 322M (mmBERT-base, 1024 tok). Decode: temperature bucket `{qtype}:{2|3-5|6-10|11+}` → clamped `[0.5, 5.0]` → softmax.

---

## How it helps decisions — 5 surfaces

### 1. Daily recommendation engine
- **Today**: `dailyRecommendationService.ts` → OpenRouter `recommendation-agent.ts` (batch, expensive) for every stock the scan surfaces.
- **With engine**: Laya **Choice/Score gates** rank candidate stocks before the AI agent runs and post-validate AI output (valid pick / hold).
  - Questions: "Is this a valid long candidate?" (choice), "Rank conviction 0–10" (score), "Timing: momentum / breakout / pullback?" (choice).
  - High-confidence picks → straight to recommendations with AI summary; low-confidence → escalate to OpenRouter for narrative; failed/offline → today's rule-based path (no regression).

### 2. Swing trading signals (auto-generate-once, Plan 15)
- **Today**: `swingAutoSeedService.ts` needs an AI gate before generating signals; first empty-state trigger runs ONE bounded AI gen (audited NO-OP afterwards).
- **With engine**: Laya **Noul validity gate** (`valid_swing_candidate`) + Confidence gate replace/augment the AI check — free, local, every time.
  - Gatecheck before auto-generate: `noul` high + confidence gate → ACT (seed) / REVIEW / ESCALATE to OpenRouter. "Swing AI auto-generate-once" stays audited (`SWING_AUTO_SEED_TRIGGERED/…` tags intact).

### 3. IPO analysis
- **Today**: `ipoAnalysisService.ts` (`getIpoAnalysis`) → OpenRouter JSON report (GMP, peers, risk matrix, strategy).
- **With engine**: Laya **Score/Choice checks** pre-certify IPOs and sanity-check the AI report:
  - "Subscribed vs undersubscribed (score)", "GMP trend positive/neutral/negative (choice)", "Should a retail investor apply? (noul)".
  - Low GMP / near-miss report confidence → REVIEW queue; crisp cases → auto-serve without an agent call, saving tokens per IPO.

### 4. Stock AI analysis (company page)
- **Today**: `app/company/[ticker]/page.tsx` → AI analysis on demand (`ai/query`, `AiActionButton`).
- **With engine**: cheap Laya **sentiment/regime primitives** on hover & page load — no agent cost:
  - "Market regime: bullish / bearish / sideways (choice)", "Sentiment score 0–10 (score)", "Watchlist-worthy? (noul)".
  - High-confidence regime label renders instantly; the deeper OpenRouter narrative only triggers on demand or when Laya escalates.

### 5. Watchlist & alerts
- **Today**: `app/watchlist/page.tsx` (auto-complete, `useLivePrices` overlay, manual alerts) — no judgment layer.
- **With engine**: Laya **Noul anomaly gates** on price moves before alert spam:
  - "Is this move unusual (noul)", "Place alert now? (choice)".
  - One engine eval per batch refresh is cheap; high-confidence unusual → alert/telegram; low → silent. Alerts stay debounced & rate-limited (existing `telegramBotService` unchanged).

---

## Rollout & safety

- **Inert by default**: `DECISION_PROVIDER=none` → all callers fall back to existing rule-based paths; rollback = remove env.
- **Progressive**: engine core (v3.41.0) ✓ → POC A/B on screener + Swing `gateAutoGenerate` under `DECISION_POC_ENABLED` (off = byte-identical) ✓ → real Laya inference behind `DECISION_LAYA_REAL=1` (v3.41.3) ✓ → full per-surface wiring flags (pending).
- **No DB schema changes**: audit-tag only (`DECISION_EVALUATED`, `DECISION_PROVIDER_FALLBACK`); optional `DecisionLog` add-only, TTL-pruned (plan-limit P6003 discipline).
- **Isolated + mocked**: every provider mocked in tests; dependency risk (onnxruntime-node, tokenizer WASM) contained behind `lib/services/decision/`.

---

## Related

- [Laya → JS Porting Guide](Laya-Porting-Guide) — how the Laya runtime is ported to TypeScript
- [Jev & the Decision Model](Jev-Decision-Model) — the hosted cloud counterpart (**docs-only reference**)
- Repo: `docs/designDoc/ph22-laya-decision-engine-design.md` (full design + §8 tests + §9 rollout) · `.agents/specs/16-decision-engine.md` · `.agents/plans/16-decision-engine.md`