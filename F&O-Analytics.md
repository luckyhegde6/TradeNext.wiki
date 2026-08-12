# F&O Analytics

Futures & options analytics is TradeNext's **F&O dashboard** (public page `/fo`) plus the NSE option-chain data service behind it. This page covers what the UI does and the **NSE option-chain-v3 migration** (the big rewrite in v3.7.0).

> Status: **v3.7.0** — UI complete, NSE API migrated to `option-chain-v3`, MCP exposed. The pre-v3.7.0 state had services + API + schema but *no UI*; v3.7.0 finished the dashboard and migrated the data source in one pass.

## System Overview

```mermaid
graph LR
    A["F&O Dashboard<br/>(/fo)"] --> B["FoClient.tsx"]
    B --> C["app/api/fo/positions"]
    B --> D["app/api/fo/chain"]
    B --> E["app/api/fo/expiries"]
    D --> F["lib/services/nse-fo-api.ts<br/>(option-chain-v3)"]
    E --> F
    F -->|"server-side proxy"| G["nseindia.com<br/>option-chain-v3"]
    C --> H["FOPosition (Prisma)"]
```

All NSE calls are **server-side only** (`nseFetch` cookie/cache handling); the client never talks to NSE directly.

## What's in the F&O Dashboard

The page (`app/fo/page.tsx` + `app/fo/FoClient.tsx`) is a positions-first dashboard:

| Section | Component | What it does |
|---------|-----------|--------------|
| **Stat cards** | `FoClient.tsx` | Realized P&L, Unrealized P&L, Total P&L, Open Positions, Closed, Futures/Options split, Long/Short split |
| **Positions table** | `app/components/fo/FOPositionTable.tsx` | Sortable positions, P&L color-coded (green/red) |
| **P&L summary** | `app/components/fo/FOPnlSummary.tsx` | Realized/unrealized breakdown + win rate cards |
| **Add position** | `app/components/fo/AddPositionForm.tsx` | Futures / CE / PE, direction, qty, entry price, expiry — Greeks-aware |
| **Greek cards** | `app/components/fo/GreekCards.tsx` | Δ / Γ / Θ / V for the selected position |
| **Expiry calendar** | `app/components/fo/ExpiryCalendar.tsx` | Weekly/monthly expiry pills + countdown to next expiry |
| **Option chain** | `app/components/fo/OptionChainViewer.tsx` | Strike, bid/ask, OI, volume, IV, Greeks — rewritten for option-chain-v3 |

Tab bar switches between **Positions / Option Chain / Expiry Calendar**. Nav link lives in `app/Header.tsx`.

### Screenshots

Positions dashboard (empty state — add your first position to start tracking):

![F&O dashboard](images/02-fo-dashboard.png)

Option Chain tab — pick a symbol (50 F&O symbols incl. NIFTY/BANKNIFTY/FINNIFTY + top stock F&O), expiry, and strike; totals for CE/PE OI & volume on top:

![F&O option chain](images/03-fo-option-chain.png)

> When NSE is unreachable (dev/offline), the chain falls back to `FALLBACK_UNDERLYING_VALUE` for the spot line and shows an empty chain rather than erroring — the "as of" timestamp makes the fallback visible.

## NSE option-chain-v3 migration (v3.7.0)

`lib/services/nse-fo-api.ts` was **rewritten** to consume NSE's newer `option-chain-v3` endpoint. Key facts:

- **Base URL**: `https://www.nseindia.com/api/option-chain-v3` with `type=Indices|Stocks`
  - `NIFTY`, `BANKNIFTY`, `FINNIFTY`, `SENSEX`, `BANKEX` → `type=Indices`
  - everything else (RELIANCE, TCS, …) → `type=Stocks`
  - plus `expiry=DD-MMM-YYYY` (uppercase month) for a specific expiry
- **New pure parsers** (exported, unit-tested, no side effects):
  - `parseNseExpiryDate` — `DD-MMM-YYYY` / `DD-MM-YYYY` / ISO
  - `parseNseTimestamp`
  - `toNseExpiryParam` — canonical `DD-MMM-YYYY` uppercase
  - `isIndexSymbol` — index vs stock classification
  - `parseOptionChainV3(raw, symbol)` — maps the v3 payload into `FOChainData`
- **`FOContract` extended** with `pchangeinOpenInterest`, `totalBuyQuantity`, `totalSellQuantity` (v3 exposes more per-contract fields).
- **`FOChainData` extended**: `filtered` is now a **top-level sibling of `records`** (v3 shape change — `filtered: { CE: { totOI, totVol }, PE: { totOI, totVol } }`), plus `strikePrices: number[]`.
- **Empty-strike guard**: v3 returns unquoted strikes with `{}` for CE/PE — those rows are **skipped** instead of producing NaN/garbage rows.
- **Expiries**: `fetchExpiries` returns `FOExpiry[] = [{ symbol, expiryDate (ISO), daysToExpiry, weekly }]`; `weekly` = `daysToExpiry <= 35` for indices.
- **Fallback preserved**: NSE failures still return `FALLBACK_UNDERLYING_VALUE` rather than throwing.

### API routes

| Route | Params | Shape |
|-------|--------|-------|
| `GET /api/fo/chain?symbol=NIFTY&expiry=2026-08-27` | `symbol` (default NIFTY), `expiry` (ISO date, optional) | `{ underlyingValue, timestamp, expiryDates, strikePrices, filtered: { CE: { totOI, totVol }, PE: { totOI, totVol } }, records: [...] }` |
| `GET /api/fo/expiries?symbol=NIFTY` | `symbol` | bare array `FOExpiry[] = [{ symbol, expiryDate, daysToExpiry, weekly }]` |

### MCP functions (2 new — 28 total)

| Function | Params | Cache |
|----------|--------|-------|
| `getOptionChain` | `symbol`, `expiry?` (ISO) | 300 s memory |
| `getFoExpiries` | `symbol` | 3600 s memory |

Both are in the MCP union/list/descriptions/schemas and the POST + GET switches in `app/api/mcp/route.ts`.

## Design Reasoning

- **Why rewrite to v3?** The older `option-chain` endpoint returned `filtered` nested inside the payload differently and lacked the `{}`-strike quirk handling; v3 is NSE's current contract and exposes buy/sell quantities per contract.
- **Why pure exported parsers?** The old inline parsing was untestable. `parseOptionChainV3` + the date helpers are pure functions with 27 dedicated tests (`lib/__tests__/nseFoApi.test.ts`) — the fixture includes a top-level `filtered` and an empty `{}` strike row so the tricky cases are locked down.
- **Why server-side only?** NSE blocks browser clients (cookie + referer checks) and rate-limits — the server proxy with caching is the only reliable path. See the [nse-integration](https://github.com/luckyhegde6/TradeNext/wiki) skill notes for the full doctrine.

## Agent Hints

- `FOPosition` (Prisma) is the long-lived positions table; option-chain data is **never persisted** — it is fetched on demand with a short TTL.
- When you edit `nse-fo-api.ts`, re-run `lib/__tests__/nseFoApi.test.ts` — the parser contract (empty `{}` strikes, top-level `filtered`) is enforced there.
- The client imports **only types/constants** from `nse-fo-api` (or the pure parser module) — never the fetch functions, which pull in node-only deps.

## Sources

- `app/fo/page.tsx`, `app/fo/FoClient.tsx`
- `app/components/fo/*` (OptionChainViewer, FOPositionTable, FOPnlSummary, AddPositionForm, GreekCards, ExpiryCalendar)
- `lib/services/nse-fo-api.ts`, `lib/services/foSymbols.ts`
- `app/api/fo/chain/route.ts`, `app/api/fo/expiries/route.ts`, `app/api/mcp/route.ts`
- Tests: `lib/__tests__/nseFoApi.test.ts`
