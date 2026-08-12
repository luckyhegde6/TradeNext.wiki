# Market Analytics

The **Market Analytics** page (`/markets/analytics`) is a single-page
market-research console: **14 sections** covering breadth (advance/declines),
corporate data, deals, and movers, all backed by the NSE server-side proxy.

![navigation](https://img.shields.io/badge/route-%2Fmarkets%2Fanalytics-blue)

---

## How it works

- **Single page, tabbed sections** — `app/components/MarketAnalyticsTabs.tsx`
  renders all 14 sections; each is its own `useSWR` data fetch.
- **`?tab=` deep-link** — the active section is read from the URL
  (`/markets/analytics?tab=advance`). A legacy alias maps `financial-results` →
  `results-comparison`, so old links keep working.
- **Sticky sidebar navigation** — on desktop the section list is a
  `lg:sticky lg:top-24` sidebar on the left (same SECTIONS pattern as the
  Recommendations page); on mobile it becomes a horizontally scrollable bar.
  Clicking a section does `router.replace('/markets/analytics?tab=…', { scroll: false })`.
- **Live refresh** — every section polls via `refreshInterval: 20000` (20 s).
- **States** — `TableSkeleton` while loading, an inline error row with a retry
  button on failure, and an explicit "no data" empty state per section.
- **NSE is server-proxied only** — every section calls a Next.js API route,
  which uses `nseFetch` (`lib/nse-client.ts`, cookie + cache handling). The
  browser never talks to NSE directly.

## The 14 sections

| # | Section | API endpoint | What it shows |
|---|---------|--------------|---------------|
| 1 | Advance / Decline | `GET /api/nse/advance-decline` | Breadth data — advancing/declining/unchanged counts + change% for the whole market (supports `pagination`, `filter`, `sort` params) |
| 2 | Corporate Info | `GET /api/nse/corporate-info?symbol=…` | Company fundamentals + shareholding |
| 3 | Corporate Announcements | `GET /api/nse/corporate-announcements?symbol=…` | Recent announcements |
| 4 | Corporate Events | `GET /api/nse/corporate-events?symbol=…` | Upcoming event calendar (results, board meetings, etc.) |
| 5 | Corporate Actions | `GET /api/corporate-actions/combined` | Combined dividend/bonus/split/rights/buyback list, enriched with current price + yield |
| 6 | Insider Trading | `GET /api/nse/insider-trading` | Insider buy/sell filings |
| 7 | Results Comparison | `GET /api/admin/nse/results-comparison` | Quarterly results side-by-side (custom widget, see below) |
| 8 | Block Deals | `GET /api/nse/deals?dealType=block` | Large block trades |
| 9 | Bulk Deals | `GET /api/nse/deals?dealType=bulk` | Bulk trades |
| 10 | Short Selling | `GET /api/nse/deals?dealType=short_selling` | Short-sell volumes |
| 11 | Deals | `GET /api/nse/deals` | All deals combined |
| 12 | Most Active | `GET /api/nse/most-active` | By volume / value / trades |
| 13 | Gainers | `GET /api/nse/gainers` | Top % gainers |
| 14 | Losers | `GET /api/nse/losers` | Top % losers |

## Notable widgets

### Advance / Decline (`advance`)
Market breadth with **pagination, filtering and sorting** — the API accepts
`pagination` (current/total), `filter` (field/value/op) and `sort`
(field/direction) query params, matching the standard `DataTable` contract the
NSE UI uses. The table renders per-stock OHLC, % change, volume and the
advance/decline summary row.

### Financial Results Comparison (`results-comparison`)
A custom widget (not a raw NSE table): **search a symbol** (autocomplete via
`GET /api/symbols/search?q=…&limit=10`), then the server fetches quarterly
results from NSE (`getCorporateResults`) and renders a **transposed table with
quarters as columns** — one row per metric (total income, expenses, profit
before tax, tax, net profit, EPS, etc.) with each quarter in its own column.

- Values are formatted in `₹ lakhs` / `₹ crores` based on magnitude.
- Only the latest **N** results are shown (the widget is capped to keep the
  transposed table readable).

### Deals tabs (`block` / `bulk` / `short_selling` / `deals`)
Four tabs over one NSE deals API — the `dealType` query param selects the
subset. Deals data is cached per NSE cache config (TTL 5 min) and falls back to
captured DB rows when NSE is unreachable.

---

## Component map

| File | Role |
|------|------|
| `app/markets/analytics/page.tsx` | Server page shell + title/breadcrumbs |
| `app/components/MarketAnalyticsTabs.tsx` | Tab/section orchestration, sidebar nav, `?tab=` handling |
| `app/components/analytics/*` | Per-section widgets (`AdvanceDeclineTable`, `CorporateInfoCard`, `InsiderTradingTable`, `DealsTable`, `MostActiveTable`, `FinancialResultsComparison`, …) |
| `app/components/analytics/TableSkeleton.tsx` | Shared loading skeleton |
| `lib/nse-api.ts` / `lib/nse-client.ts` | NSE fetch layer (cookie + cache + retry) |

---

## Agent Hints

- **`?tab=` drives everything** — a section change is a URL replace, so the
  page survives refresh and links are shareable. Keep the alias mapping intact.
- **Refresh every 20 s** — do not remove `refreshInterval: 20000` on the shared
  fetch config; it keeps the console "live" during market hours without hammering NSE.
- **NSE deals/corp endpoints are cached 5 min** — reuse `nseCache.*` configs
  instead of adding fresh fetches.
- **Results-comparison uses the admin NSE route** because it calls the
  heavy `getCorporateResults`; it needs `runtime = 'nodejs'` and server-side auth.

## Sources

- `app/components/MarketAnalyticsTabs.tsx`
- `app/components/analytics/*` (widgets)
- `app/api/nse/*` (advance-decline, corporate-*, deals, most-active, gainers, losers)
- `app/api/corporate-actions/combined/route.ts`
- `app/api/admin/nse/results-comparison/route.ts`
- `app/api/symbols/search/route.ts`
- `lib/nse-client.ts`, `lib/nse-api.ts`
