# Laya → JS Porting Guide (ph22)

> **Status**: Implementation basis — the TradeNext decision engine is built on **Laya** (local). **P0–P3 port + minimal `system_one` decode are IMPLEMENTED and committed (v3.41.3)**; real forward behind `DECISION_LAYA_REAL=1`, mock default. Jev stays a **docs-only reference** (see [Jev & the Decision Model](Jev-Decision-Model)).
> **Source repo (canonical)**: [`NandhaKishorM/laya`](https://github.com/NandhaKishorM/laya) — v0.3.6, main `c7527708` · Apache-2.0
> **Source of truth**: `docs/designDoc/ph22-laya-js-extraction-plan.md` + `docs/laya.md` + `memory.md` §1 in the TradeNext repo (+ `scripts/spike-laya/` **VERDICT APPROVE — split graphs, v3.40.8**)

This guide documents **how the Python code of `NandhaKishorM/laya` is extracted to JavaScript** for in-process use by TradeNext: what references what, what was ported, what could not be ported (and why), and how parity is kept.

---

## 1. What the repo actually is

`NandhaKishorM/laya` is the **inference/runtime layer of the Laya decision model** — it is **not** the neural net. The `DecisionModel` class is tiny; the heavy encoder comes from HuggingFace checkpoints at load time. Everything else is pure-Python business logic (stdlib + numpy) → **deterministically portable to TS 1:1**.

| Layer | Files | Port |
|-------|-------|------|
| Inference runtime + decode | `laya/common.py`, `laya/agent.py` | Pure TS 1:1 |
| Routing / language / shortlist | `laya/router.py`, `laya/lang.py`, `laya/shortlist.py` | Pure TS 1:1 |
| Presets / email helpers | `laya/presets.py`, `laya/email.py` | Pure TS 1:1 (static data + text utils) |
| Weights + tokenizer + config | HF checkpoints: `model.safetensors`, `tokenizer/*`, `rl_agent_config.json` | ONNX export + WASM tokenizer |

---

## 2. What references what (Python → JS map)

The whole upstream `laya/` package mirrors into one `lib/services/laya/` directory so the port stays auditable against upstream. **Every upstream module has a JS twin**; the file mapping is:

| Upstream (Python) | Ported to (TypeScript) | Notes |
|-------------------|------------------------|-------|
| `laya/__init__.py` | `lib/services/laya/index.ts` + `version.ts` | Public API barrel + `LAYA_VERSION = "0.3.6"` + `SOURCE_SHA = "c7527708…"` |
| `laya/common.py` | `qtypes.ts`, `serialize.ts`, `buildSequence.ts`, `decisionModel.ts`, `calibration.ts`, `collate.ts` | QTYPES (choice 0 / score 1 / noul 2), render options, sequence builder, ONNX session wrapper, confidence/ECE/temperature, batching |
| `laya/agent.py` | `lib/services/laya/agent.ts` | `system_one()` decode → typed answers; load/verify weights; temperature clamp |
| `laya/router.py` | `lib/services/laya/router.ts` | 3-checkpoint registry, LRU cache, routing precedence |
| `laya/lang.py` | `lib/services/laya/lang.ts` | Script/language detection (25 unicode ranges + stopword tables) |
| `laya/shortlist.py` | `lib/services/laya/shortlist.ts` | Coarse-to-fine top-k reduction + cosine ranking |
| `laya/presets.py` | `lib/services/laya/presets.ts` | triage/email/guard/moderation/router question builders |
| `laya/email.py` | `lib/services/laya/email.ts` | `clean_email_body`, `email_state` |
| — (new) | `lib/services/laya/tokenizer.ts` | `@huggingface/tokenizers` WASM over the same `tokenizer.json` |

**Cross-file references (kept identical to upstream):**
- `agent.ts` imports `buildSequence` + `render_options` + `temp_bucket` + `clamp_temperature` — the same graph `agent.py` had over `common.py`.
- `router.ts` imports `lang.ts` (`analyse`, `detect_script`) for auto-routing and `agent.ts` for lazy model load — mirror of `router.py`.
- `shortlist.ts` imports `agent.ts` (`embed_fn_from_agent`) for the embedding seam and `common.py`→`collate.ts` for batching.
- `presets.ts` imports `qtypes.ts` + `serialize.ts` to build the exact question JSON shapes upstream emits.

---

## 3. The two Python-runtime dependencies (and their JS replacements)

After the port there are **exactly two** things still needing a runtime:

### 3a. Tokenizer → same `tokenizer.json`, WASM runtime
- Python: `AutoTokenizer.from_pretrained(<checkpoint>/tokenizer)`.
- JS: `@huggingface/tokenizers` (WASM) loads the **same serialized `tokenizer.json`** → identical token IDs → `build_sequence` produces byte-identical prompts. This is the *parity contract* — never reimplement tokenization by hand.

### 3b. Backbone (`DecisionModel`) → **two chained ONNX graphs** (spike VERDICT APPROVE)
- Python builds: `AutoModel.from_pretrained(cfg["encoder"], attn_implementation="sdpa")` inside `DecisionModel` (encoder + `type_emb` Embedding(3,d) + 2-layer TransformerEncoder head + `scorer` + `act_head`).
- JS: **SPLIT graphs, chained** — an `encoder_q8` ONNX `InferenceSession` followed by a `head_q8` `InferenceSession` per forward (`onnxruntime-node`; lazy singleton + crypto shape probe). This is what `scripts/spike-laya/` VERDICT APPROVE picked over a single whole-model export (chain median 2316 ms, RSS ≈ 611 MB; chained INT8 ≈ 503 MB).
- Parity reference: `mizorewww/laya-coreml` validated CoreML export at **189/189 answer parity**; the JS suites assert the same methodology, with the full ≥189-case fixture parity contract landing in P4–P6.
- Footprint: English/typed = 421M params, multilingual = 322M. FP32 ≈ 1.6–1.7 GB, FP16 ≈ 843 MB, **INT8 ≈ 503 MB (chained pair)**.

---

## 4. The four parity surfaces (what must match exactly)

| Surface | Where | Parity check |
|---------|-------|--------------|
| `build_sequence` (prompt → token ids) | `common.py` → `buildSequence.ts` | IDs identical on fixed strings |
| `DecisionModel.forward` (encoder + head) | `common.py` → ONNX graph | logits within `1e-4` (FP32) |
| Temperature application + softmax | `agent.py.system_one` | identical probabilities round(4) |
| Answer shaping (choice/score/noul + confidence) | `agent.py.system_one` | identical JSON answers |

**Test fixtures**: upstream `tests/test_local_e2e.py` (end-to-end), `test_criteria.py`, `test_router.py`, `test_shortlist.py` are converted to committed JSON fixtures; the JS suite asserts Python-vs-JS equality on the same inputs (≥189 cases, per `laya-coreml` methodology).

---

## 5. Decision-engine integration (where the port plugs in)

```mermaid
flowchart LR
    subgraph APP["TradeNext services"]
        REC["dailyRecommendationService"]; SWG["swingAutoSeedService"]; IPO["ipoAnalysisService"]
        AI["stock AI analysis"]; WLI["watchlist / alerts"]
    end
    REC -->|"evaluate(state, q)"| CL["lib/services/decision/client.ts"]
    SWG --> CL
    IPO --> CL
    AI --> CL
    WLI --> CL
    CL -->|"provider = laya"| LAYA["layaProvider.ts"]
    LAYA --> PORT["lib/services/laya/agent.ts<br/>(the JS port)"]
    PORT -->|"answers + probabilities + confidence"| GATE["gate.decide(conf, risk)"]
    GATE -->|"ACT"| A1["auto-apply"]
    GATE -->|"REVIEW"| R1["queue / UI confirm"]
    GATE -->|"ESCALATE"| E1["OpenRouter agent"]
    PORT --> AUD["lib/audit.ts<br/>DECISION_EVALUATED"]
```

- Engine core per spec 16: `lib/services/decision/{types,provider,client,gate,fusion,layaProvider}.ts` — **Laya is the primary (local, free) provider**; Jev is documented only (hosted fallback concept, NOT implemented).
- Default `DECISION_PROVIDER=none` → engine inert, existing rule-based paths unchanged (rollback = remove env).

---

## 6. Phased port (each phase gate-checked)

| Phase | Deliverable | Gate |
|-------|-------------|------|
| **P0 Spike** | `scripts/laya-spike/`: export one checkpoint → ONNX; onnxruntime-node smoke (load + forward + decode); RSS/latency vs Python; Netlify fit (FP16 vs INT8) | `VERDICT.md` picks runtime; **no provider code until verdict** |
| P1 | Pure-TS ports: `qtypes/serialize/calibration/collate/lang/router/presets/email/version/index` + `buildSequence` (fake tokenizer) | Python-vs-JS parity tests; `tsc`; `npm run test` |
| P2 | `tokenizer.ts` over WASM; real `tokenizer.json` | 100-string ID parity |
| P3 | `decisionModel.ts` ONNX session; weight/config pin | One-forward parity `1e-4`; latency/RSS |
| P4 | `agent.ts` full `system_one` + thin `layaProvider` | End-to-end fixture parity + decision-engine tests |
| P5 | Router + shortlist + presets wiring | Router/shortlist tests; provider env paths |
| P6 | Docs + verification sweep | `tsc`, `lint`, `test`, `quickbuild`, e2e |

**Status (v3.41.3):** **P0 ✓** (spike VERDICT APPROVE — split graphs) · **P1 ✓** (pure-TS ports) · **P2 ✓** (WASM tokenizer, v1 special-ids parity) · **P3 ✓** (chained ONNX forward, lazy singleton, crypto probe) · **P4 partial ✓** (minimal `system_one` decode in `agent.ts` + real provider behind `DECISION_LAYA_REAL=1`; full fixture parity pending) · **P5 pending** (shortlist + per-surface wiring) · **P6 pending** (final sweep on wiring)

---

## 7. Risks & tradeoffs

| Risk | Mitigation |
|------|------------|
| ONNX export of gather/masked-fill head fails | Fallback: encoder-only ONNX + TS reimplementation of the 2-layer head (small, auditable) |
| Model footprint on Netlify persistent server (843 MB FP16 / 420 MB INT8) | Spike measures RSS on target host; INT8 quant path; Jev hosted stays out; `DECISION_PROVIDER=none` default |
| Tokenizer ID drift | Same `tokenizer.json` via WASM + 100-string parity test |
| Over-confident temperature buckets upstream | `clamp_temperature` ported verbatim (TEMP_MIN 0.5 / TEMP_MAX 5.0) |
| License | Apache-2.0 — port is fine; attribution + version/SHA pin kept in `version.ts` |
| Plan-limit pressure (P6003) | No new Prisma models; audit-tag only; admin ping reuses existing decision routes |

---

## Sources

Single source of truth: `docs/designDoc/ph22-laya-js-extraction-plan.md` + `docs/laya.md` §5b + `memory.md` §1 / §6 in the TradeNext repository. Upstream: [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) (Apache-2.0, v0.3.6) + HuggingFace checkpoints `convaiinnovations/laya*`. Port-fidelity reference: [mizorewww/laya-coreml](https://github.com/mizorewww/laya-coreml).