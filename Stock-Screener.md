# Stock Screener

TradeNext ships **two screener experiences** plus a **template gallery** that is Chartink-primary:

| Entry point | What it is | Data source |
|-------------|-----------|-------------|
| `/markets/screener` | Basic/quick screener over the full NSE universe | Live TradingView `advancedScan` over 2,000+ stocks |
| `/markets/screener/advanced` | Advanced filter builder: 40+ filter fields, technical-analysis library, backtest engine, CSV export | TradingView universe + local backtest data chain |
| Template gallery (on the advanced page) | **Chartink·117** registry (PRIMARY) + **TradingView·98** `FilterGroup` templates (FALLBACK) | See the source chain below |

The daily-recommendations engine also consumes the Chartink-primary pipeline
(`runChartinkUnifiedScreeners({ forceRefresh: true })`) as its screener stage.

---

## How the Chartink integration works

### 1. The registry — 117 templates as pure JSON data

Chartink scanner definitions live in `lib/services/chartink-scans/<category>.json`
(9 category files × 13 templates = **117 templates**). They mirror exactly what
Chartink's own web UI sends to `/screener/process` and `/backtest/process`:

| Field | Meaning |
|-------|---------|
| `id` | Stable unique id, e.g. `fundamental.profit-jump-by-200` (`<category>.<slug>`) |
| `name` | Human-readable name shown in the UI |
| `url` | The Chartink scanner page this template was captured from |
| `scanClause` | The **DSL filter expression** Chartink's scanner executes (e.g. `yearly net profit > 1 year ago net profit * 2`) |
| `debugClause` | `groupcount(...)` breakdowns for multi-condition screens |
| `columnClause` | The output columns (close, % change, volume, …) as wire aliases |
| `backtestMaxRows` | Max rows requested from `/backtest/process` (the UI sends `160`) |

`lib/services/chartinkTemplates.ts` loads the JSON files at module start into an
in-memory `Map<id, template>` and exposes `getChartinkTemplates()`,
`getChartinkTemplate(id)`, `getChartinkCategories()` (with `count` +
`fetchableCount`), and `registerChartinkTemplate()` (runtime/admin additions).

> **Catalog-only entries**: a template with no `scanClause` yet is "catalog-only".
> It appears in dropdowns and can still run via the TradingView fallback, but it
> cannot be live-fetched from Chartink until a clause is captured.
> **Current state: 1/117 clause-ready** (`fundamental.profit-jump-by-200`); the
> other 116 resolve through the TradingView fallback.

### 2. Live fetch — the exact endpoint Chartink's UI uses

`fetchChartinkScan()` in `lib/services/chartinkScanService.ts` POSTs to:

```
https://chartink.com/screener/process
```

with a JSON body `{ scan_clause, debug_clause?, column_clause? }`, browser-like
headers (`User-Agent` Chrome, `Referer: https://chartink.com/screener`,
`Accept: application/json`), a 15s `AbortSignal.timeout`, and a 5-minute
in-memory cache (`chartink-scan:<templateId>`).

The response is DataTables-style:

```json
{ "draw": 1, "recordsTotal": 57, "recordsFiltered": 57,
  "data": [ { "nsecode": "ITC", "scan-column-default-close": 279.4, ... } ],
  "link": "scanlink:2b8d4c5b0b06fa288b9bf08a3487f52b" }
```

### 3. Calculations — how rows become clean data

Each raw row is normalised (shared by `chartinkScanService`,
`chartinkScreenerService.normalizeCapturedRows` and the capture tool):

| Output field | Source alias (first match wins) | Notes |
|--------------|--------------------------------|-------|
| `symbol` | `nsecode` → `nse_script_code` → `symbol` | uppercased; rows with no nsecode are **skipped** (OTC/inactive) |
| `close` | `scan-column-default-close` → `close` | `toNumber()` |
| `changePercent` | `scan-column-default-percent-change` → `pChange` → `change_percent` | `toNumber()` |
| `volume` | `scan-column-default-volume` → `volume` → `total_volume` | `toNumber()` |
| `conditionFlag` | `default-percent-change-conditional-filters-color` | 1 = up, 2 = down |
| `bsecode` | `bsecode` | kept when present |

`toNumber()` strips currency/percent separators (`₹`, `%`, `,`, spaces) and
falls back to `0` for non-finite input. `extractSymbol()` handles
null/undefined `nsecode` values.

> **TradingView `change` quirk (v3.5.2 fix)**: on NSE, TradingView's `change`
> field IS the **percent** change (`change_percent` is unsupported → silently 0),
> which made ~60 templates match nothing. The TV fallback now maps
> `change` → `pChange`/`changePercent` directly.

---

## The 117 Chartink rules (full registry)

`✅` = clause-ready (live-fetchable from Chartink). All other entries are
catalog-only and run through the TradingView fallback resolver.

### Fundamental Scans (`fundamental`) — 13

| Rule | Chartink page |
|------|---------------|
| Profit jump by 200% ✅ | https://chartink.com/scanner/profit-jump-by-200 |
| Large cap stocks | https://chartink.com/scanner/large-cap-stocks |
| Stocks below Book value - Undervalued | https://chartink.com/scanner/stocks-below-book-value |
| Low debt companies | https://chartink.com/scanner/low-debt-companies |
| Mid cap stocks | https://chartink.com/scanner/mid-cap-stocks |
| Sales jump by 200% | https://chartink.com/scanner/sales-jump-by-200 |
| Top stocks with the lowest Price Earning Ratios(PE) | https://chartink.com/scanner/top-stocks-with-the-lowest-pe-pricing-earnings |
| Highest Earning per share - EPS Stocks | https://chartink.com/scanner/highest-earning-per-share-eps-stocks |
| Small cap stocks | https://chartink.com/scanner/small-cap-stocks |
| pious volume generator | https://chartink.com/scanner/pious-volume-generator |
| Top stocks with the highest EPS - Earning per share | https://chartink.com/scanner/top-stocks-with-the-highest-eps-earning-per-share |
| Penny Stocks - Multi Bagger | https://chartink.com/scanner/penny-stocks-multi-bagger-1 |
| position buy seema | https://chartink.com/scanner/position-buy-seema |

### Top Loved (`top-loved`) — 13

| Rule | Chartink page |
|------|---------------|
| Short term breakouts | https://chartink.com/scanner/short-term-breakouts |
| NKS BEST BUY STOCKS FOR INTRADAY | https://chartink.com/scanner/copy-nks-best-buy-stocks-for-intraday-2 |
| Potential breakouts | https://chartink.com/scanner/potential-breakouts |
| Buy 100% accuracy - Morning scanner scan at 9:30 | https://chartink.com/scanner/copy-morning-scanner-for-buy-nr7-based-breakout-8 |
| BOSS SCANNER FOR BTST | https://chartink.com/scanner/boss-scanner-for-btst |
| FNO stocks Bullish Trend scanner (Moving average + ADX + MACD ) - Prabhu | https://chartink.com/scanner/moving-average-bullish-strong-buy |
| Strong stocks | https://chartink.com/scanner/strong-stocks |
| PERFECT SELL (SHORT) | https://chartink.com/scanner/perfect-sell-short |
| Daily RSI Oversold/Overbought scan | https://chartink.com/scanner/rsi-overbought-or-oversold-scan |
| NR7- CURRENT DAY | https://chartink.com/scanner/nr7-current-day |
| Breaking Days High - 5 Mins | https://chartink.com/scanner/breaking-days-high-5-mins |
| Bullish - Momentum Stocks | https://chartink.com/scanner/bullish-momentum-stocks |
| pure bullish trend stocks | https://chartink.com/scanner/pure-bullish-trend-stocks |

### Candlestick Patterns Scan (`candlestick`) — 13

| Rule | Chartink page |
|------|---------------|
| Short term breakouts | https://chartink.com/scanner/short-term-breakouts |
| Doji - daily | https://chartink.com/scanner/doji-daily-64 |
| Tweezer Bottom 15min-Timeframe Scan | https://chartink.com/scanner/tweezer-bottom-15min-timeframe-scan |
| Bullish marubozu for 15 min | https://chartink.com/scanner/bullish-marubozu-for-15-min |
| Tweezer Top 15-Timeframe Scan | https://chartink.com/scanner/tweezer-top-15-timeframe-scan |
| Dark cloud cover 15min timeframe | https://chartink.com/scanner/dark-cloud-cover-15min-timeframe |
| Dragonfly Doji - 15min | https://chartink.com/scanner/dragonfly-doji-15min |
| Bearish harami for 15min-timeframe | https://chartink.com/scanner/bearish-harami-for-15min-timeframe-1 |
| Piercing pattern 15min timeframe | https://chartink.com/scanner/piercing-pattern-15min-timeframe |
| Bullish Engulfing For 15minute Timeframe | https://chartink.com/scanner/bullish-engulfing-for-15minute-timeframe |
| Hanging man - daily | https://chartink.com/scanner/hanging-man-daily-6 |
| Bullish harami for 15min-timeframe | https://chartink.com/scanner/bullish-harami-for-15min-timeframe |
| Bearish Spinning top for previous 15min timeframe | https://chartink.com/scanner/bearish-spinning-top-for-previous-15min-timeframe |

### Range Breakouts Scan (`range-breakouts`) — 13

| Rule | Chartink page |
|------|---------------|
| Potential breakouts | https://chartink.com/scanner/potential-breakouts |
| NR7- CURRENT DAY | https://chartink.com/scanner/nr7-current-day |
| Narrow Range 7 - NR7 | https://chartink.com/scanner/copy-nr7-fut-6 |
| NR7/NR4 with INSIDE | https://chartink.com/scanner/nr7-nr4 |
| 52 WEEK LOW | https://chartink.com/scanner/52-week-low-3 |
| OHOL+PRB | https://chartink.com/scanner/ohol-prb |
| Technical Indicators | https://chartink.com/scanner/abc-4 |
| NR7 IB - NR7 stocks with Inside Bar pattern by www.squareoff.in | https://chartink.com/scanner/nr7-ib-nr7-stocks-with-inside-bar-pattern-by-www-squareoff-in |
| 003-NR7-9:30 Buy Scan | https://chartink.com/scanner/tn-nr7-9-30-buy-scan |
| NR7-FUT | https://chartink.com/scanner/copy-nr7 |
| 15 min Candle outside bollinger band | https://chartink.com/scanner/15-min-candle-outside-bollinger-band |
| First 15 Min Candle Breakout on both sides | https://chartink.com/scanner/first-15-min-candle-breakout-on-both-sides |
| Open High Low Scanner Intraday | https://chartink.com/scanner/open-high-low-scanner-intraday |

### Crossover (`crossover`) — 13

| Rule | Chartink page |
|------|---------------|
| Ichimoku Uptrend Cloud Crossover | https://chartink.com/scanner/ichimoku-uptrend-cloud-crossover |
| EMA crossover(5,13,26) scan | https://chartink.com/scanner/ema-crossover-5-13-26-scan |
| Futures crossover | https://chartink.com/scanner/futures-crossover |
| Chart Link | https://chartink.com/scanner/chart-link |
| 4 moving average crossover-1 | https://chartink.com/scanner/4-moving-average-crossover |
| FNO stocks Bullish Trend scanner (Moving average + ADX + MACD ) - Prabhu | https://chartink.com/scanner/moving-average-bullish-strong-buy |
| Stocks closing below the supertrend line | https://chartink.com/scanner/stocks-closing-below-the-supertrend-line-4 |
| GOOD WeeKly _MACD AND EMA 12,26 crossover | https://chartink.com/scanner/macd-and-ema-12-26-crossover |
| Monthly RSI Above 50 | https://chartink.com/scanner/monthly-rsi-above-50 |
| Stocks above 200 EMA | https://chartink.com/scanner/stocks-above-200-ema |
| Moving Average Crossover (Bullish) | https://chartink.com/scanner/moving-average-crossover-2 |
| my ST breakout | https://chartink.com/scanner/copy-supertrend-positive-breakout-1652 |
| Mm 200 SMA crossover | https://chartink.com/scanner/copy-200-sma-crossover-135 |

### Bullish Scan (`bullish`) — 13

| Rule | Chartink page |
|------|---------------|
| pure bullish trend stocks | https://chartink.com/scanner/pure-bullish-trend-stocks |
| Bullish Engulfing Pattern | https://chartink.com/scanner/bullish-engulfing-pattern-1 |
| Morning Star - Bullish Pattern | https://chartink.com/scanner/morning-star-bullish-pattern |
| bullish-rsi-stochastic | https://chartink.com/scanner/bullish-rsi-stochastic |
| Bullish Engulf | https://chartink.com/scanner/bullish-engulf-3 |
| TSS Momentum Long | https://chartink.com/scanner/tss-momentum-long |
| Bullish - Momentum Stocks | https://chartink.com/scanner/bullish-momentum-stocks |
| Enhanced BTST bullish engulfing | https://chartink.com/scanner/testing-btst-bullish-engulfing |
| BULLISH HARAMI | https://chartink.com/scanner/bullish-harami-11 |
| Abhishek Bullish RSI Divergence | https://chartink.com/scanner/abhishek-bullish-rsi-divergence |
| Strong Uptrend F&O Stocks ( price > 180 RS) - Prabhu | https://chartink.com/scanner/fno-strong-uptrend-stocks-price-180-rs |
| MomentumHourlyBearish_AmitB | https://chartink.com/scanner/momentumhourlybearish-amitb |
| MomentumDailyBearish_AmitB | https://chartink.com/scanner/momentumdailybearish-amitb |

### Bearish Scan (`bearish`) — 13

| Rule | Chartink page |
|------|---------------|
| PERFECT BEARISH | https://chartink.com/scanner/perfect |
| Bearish Engulifing-see after 3:15 PM for Next day trade | https://chartink.com/scanner/yesterday-bearish-engulifing |
| Intraday Sell | https://chartink.com/scanner/sell-volume-change |
| Chanakya Bearish Scanner - Working | https://chartink.com/scanner/copy-chanakya-bearish-scanner-working-11 |
| My-intraday-sell-setup-ADX | https://chartink.com/scanner/my-intraday-sell-setup-adx |
| Sell 15 Min | https://chartink.com/scanner/sell-15-min |
| Highly Bearish I-day | https://chartink.com/scanner/highly-bearish-i-day |
| Bearish RSi-Stoc | https://chartink.com/scanner/bearish-rsi-stoc |
| Volume Spike in 5 minutes | https://chartink.com/scanner/volume-spike-in-5-minutes |
| Stocks in Downtrend | https://chartink.com/scanner/stocks-in-downtrend |
| ADX Future 15 Min | https://chartink.com/scanner/adx-future-5-min |
| Momentum sell (RDX) | https://chartink.com/scanner/momentum-sell-rdx-4 |
| Bearish Pinbar - EOD | https://chartink.com/scanner/bearish-pinbar-eod |

### Intraday Bullish Scan (`intraday-bullish`) — 13

| Rule | Chartink page |
|------|---------------|
| BUY open equals to Low | https://chartink.com/scanner/buy-open-equals-to-low |
| Day low = High | https://chartink.com/scanner/day-low-high |
| JAVEED HUSSAIN INTRADAY BUY | https://chartink.com/scanner/javeed-hussain-intraday-buy-1 |
| Santu baba trick on open equal low with 1% higher than previous close | https://chartink.com/scanner/santu-baba-trick-on-open-equal-low-with-1-higher-previous-close |
| my-intraday-buy-setup-pivot | https://chartink.com/scanner/my-intraday-buy-setup-1 |
| IntraDay Long: | https://chartink.com/scanner/intraday-go-long |
| Copy - RSI BREAKOUT | https://chartink.com/scanner/copy-rsi-breakout-3 |
| My-intraday-buy-setup-ADX | https://chartink.com/scanner/my-intraday-buy-setup-adx |
| Ichimoku Cloud Top Crossover | https://chartink.com/scanner/ichimoku-cloud-top-crossover |
| Intra Opt15 | https://chartink.com/scanner/intra-opt15 |
| Intra CE 5 | https://chartink.com/scanner/intra-ce-5 |
| BTST OR READY TO BULL RUN | https://chartink.com/scanner/about-to-break-1 |
| Intraday Jackpot Buy Stock Slection By Rk Meena | https://chartink.com/scanner/intraday-jackpot-buy-stock-slection-by-rk-meena |

### Intraday Bearish Scan (`intraday-bearish`) — 13

| Rule | Chartink page |
|------|---------------|
| SELL OPEN=HIGH | https://chartink.com/scanner/sell-open-high-7 |
| My Intraday sell setup | https://chartink.com/scanner/my-intraday-buy-setup |
| FULLY BEARISH WITH SELLING SEEN IN LAST 15MIN | https://chartink.com/scanner/fully-bearish-with-selling-seen-in-last-15min |
| Intraday Future Sell with SuperTrend -80 % Accuracy | https://chartink.com/scanner/intraday-future-sell-with-supertrend-80-accuracy |
| Mohan'S sure sell candidate -- MACD CROSS | https://chartink.com/scanner/mohan-sure-sell-candidate |
| Day Short Trade | https://chartink.com/scanner/day-short-trade |
| Stocks near support level - bearish (Parimal Wadiwala) 15 minutes | https://chartink.com/scanner/stocks-near-support-level-bearish-parimal-wadiwala |
| Shot Down | https://chartink.com/scanner/shoot-up |
| Ichimoku Cloud Bottom Crossover | https://chartink.com/scanner/ichimoku-cloud-bottom-crossover |
| Secondary Gap Up Opening, Open-High - SHORT Intraday | https://chartink.com/scanner/secondary-gap-up-opening-open-high-short-intraday |
| Intra Opt pe 5 | https://chartink.com/scanner/intra-opt-1 |
| Intraday bearish but longer time frame bullish | https://chartink.com/scanner/intraday-bearish-but-longer-time-frame-bullish |
| Intra PE 15 | https://chartink.com/scanner/intra-pe-15 |

---

## The source chain — Chartink first, TradingView fallback

`lib/services/chartinkUnifiedScreenerService.ts` (`runChartinkUnifiedScreeners`)
runs every template through a 3-stage chain. First hit wins:

```mermaid
graph TD
    T["117 Chartink templates"] --> S1["Stage 1: fresh captured DB rows<br/>(72h TTL, zero network)"]
    S1 -->|"hit"| R1["chartink_db result"]
    S1 -->|"miss"| S2["Stage 2: live Chartink POST<br/>/screener/process (has scanClause)"]
    S2 -->|"hit"| R2["chartink_live result"]
    S2 -->|"fail/0 rows"| S3["Stage 3: TradingView fallback<br/>ONE shared universe advancedScan"]
    S3 -->|"resolve + applyFilterGroup"| R3["tradingview result"]
    R1 --> M["deduplicateResults + source/templateIds attribution"]
    R2 --> M
    R3 --> M
```

- **Stage 1 — `chartink_db`**: captured rows in `ChartinkScreenerResult` that are
  still inside their 72h TTL are used directly (no network).
- **Stage 2 — `chartink_live`**: templates with a `scanClause` are fetched via
  `fetchChartinkScan`. Catalog-only templates skip straight to stage 3.
- **Stage 3 — `tradingview`**: `resolveTvFallback()` picks a TradingView
  `FilterGroup` template in this order:
  1. **Curated exact map** — 7 high-value top-loved screeners pinned to their
     v3.5.2-validated TV proxies (e.g. `top-loved.short-term-breakouts` →
     "Short Term Breakouts").
  2. **Token name match ≥ 0.6** — lower-cased, non-alphanumerics stripped,
     stopwords dropped, then fraction of Chartink tokens present in the TV name.
  3. **Category default** — most popular template in the mapped TV category
     (`CATEGORY_TV_MAP`), deterministic tie-break.

  All TV-resolved templates share **ONE** `advancedScan(0–2000)` of the full NSE
  universe (union of their required columns + `name, close, volume,
  market_cap_basic`), then each template's `filterGroup` is applied via
  `applyFilterGroup()`. N catalog-only templates therefore cost **1** TV call,
  not N.

Results are merged with `deduplicateResults()` and each unique stock keeps the
`source` + `templateIds` of the first (highest-priority) template that flagged
it. The whole run is cached 5 minutes (`chartink-unified:screener-results`)
unless `forceRefresh`. `runChartinkScreenerById(id)` runs one template through
the same chain (used by the API + UI per-template runs).

---

## How to extract the data (capture tool)

`scripts/chartink-capture/capture.ts` is a Playwright-driven capture of the real
Chartink pages. It runs where a normal browser works — **chartink.com blocks
datacenter/scripted traffic**, so run it on a local machine.

Two capture paths produce the same `CapturedTemplate` shape:

1. **Network interception (primary, preferred)** — Chartink's page fires a
   `POST /screener/process` on load carrying the **exact** `scan_clause` /
   `debug_clause` / `column_clause` in the request body and the full table +
   `link` in the response. The tool traps that traffic (`page.on("request"/"response")`)
   with **zero clicks**. It optionally follows the `/backtest/process` link to
   store `backtestUrl` + `backtestMaxRows`.
2. **Clipboard fallback** — clicks "Copy group to clipboard" (the clause/logic)
   and "Copy" → "Copy table" (the result table as TSV), then
   `parseClipboardTable()` (in `capture-core.ts`) parses the TSV into rows keyed
   by the aliases the services expect (`nsecode`, close ← "Daily Close"/"LTP",
   change ← "% change", volume ← "Volume").

After capture it **writes back**:
- **JSON configs** — `lib/services/chartink-scans/<category>.json` updated via
  `mergeCapturedClause()` (**first value wins** — a re-run never stomps a better
  hand-curated clause).
- **DB** — `runFullChartinkSync()` opens ONE full run that **cleans the entire
  results table** and re-inserts the whole captured dataset with a 72h TTL.

```bash
npx tsx scripts/chartink-capture/capture.ts                          # all 117
npx tsx scripts/chartink-capture/capture.ts --category fundamental   # one category
npx tsx scripts/chartink-capture/capture.ts --id fundamental.profit-jump-by-200
npx tsx scripts/chartink-capture/capture.ts --no-db     # JSON configs only, skip DB
npx tsx scripts/chartink-capture/capture.ts --dry-run   # report only, no writes
npx tsx scripts/chartink-capture/capture.ts --headful --backtest --rows 50
```

CLI flags: `--category <id>`, `--id <id>` (repeatable/comma-separated),
`--no-db`, `--dry-run`, `--headful`, `--backtest`, `--rows <n>`, `--ttl <hours>`.

---

## Persistence — DB models (v3.5.5)

| Model | Role |
|-------|------|
| `ChartinkScreener` | One row per template (mirrors the JSON configs): url, categoryId, scanClause, debugClause, columnClause, backtestMaxRows, scanlinkId, backtestUrl, lastRunAt, nextRunAt, resultCount, enabled |
| `ChartinkScreenerRun` | One row per full run (audit): status (running/completed/failed), ttlHours, screenersRun, rowsInserted, timestamps |
| `ChartinkScreenerResult` | Captured table rows: symbol, name, bsecode, close, changePercent, volume, conditionFlag, raw JSON, `capturedAt`, `expiresAt` (**72h TTL**) |

Reads only surface **fresh** rows (`expiresAt > now`) unless
`includeStale` is set; expired rows are pruned on the next run / maintenance.

---

## API routes

| Route | Purpose |
|-------|---------|
| `GET/POST /api/screener/chartink` | List the 117-template registry (with category/fetchable/staleness badges) + run a single template by id through the source chain |
| `GET /api/screener/chartink?templateId=...` | Run one template (per-template run button on the advanced page) |
| `GET /api/screener/quick`, `/api/screener/basic`, `/api/screener/advanced` | Filter-engine endpoints for the three screener modes (40+ filter fields, pagination) |
| `GET /api/screener/backtest` | Backtest engine (indicator overrides, date ranges) |
| `POST /api/screener/run-tradingview` | Live TradingView `advancedScan` runner |

---

## Agent Hints (gotchas)

- **Catalog-only templates cannot be live-fetched** — they skip stage 2 entirely
  and rely on the TV fallback. The v3.5.6 fix made sure they *reach* the
  fallback (the original bug: they never did, so they returned 0).
- **One shared TV universe scan** — never call `advancedScan` per template in the
  unified runner; union the columns once, then `applyFilterGroup` per template.
- **First value wins** on JSON capture merges; the JSON configs are the source
  of truth, and `upsertChartinkScreener` only mirrors them into the DB.
- **72h TTL everywhere** — a template whose rows expired is `stale`; the unified
  runner treats it as a miss and continues down the chain.
- **`change` from TradingView is % on NSE** (v3.5.2) — map it to `pChange`, do
  not look for `change_percent`.
- **Chartink blocks scripted/datacenter traffic** — capture tool must run
  locally; live-fetch failures per template are collected and reported, never
  fatal.
- **Serverless inserts**: large captures use `runInChunks` (250-row `createMany`
  chunks), never an interactive `$transaction`.

## Sources

- `lib/services/chartinkTemplates.ts`, `lib/services/chartinkScansTypes.ts`
- `lib/services/chartink-scans/*.json` (9 category files, 117 templates)
- `lib/services/chartinkScanService.ts`, `lib/services/chartinkScreenerService.ts`
- `lib/services/chartinkUnifiedScreenerService.ts`
- `scripts/chartink-capture/capture.ts`, `scripts/chartink-capture/capture-core.ts`
- `lib/services/tradingview-service.ts`, `lib/screener/filter-engine.ts`,
  `lib/screener/screener-templates.ts`
- `prisma/schema.prisma` (ChartinkScreener / ChartinkScreenerRun / ChartinkScreenerResult)
