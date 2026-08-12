# New User Guide

A guided tour of TradeNext's main screens — where everything lives and what to try first. Screenshots are from the local dev server (live demo: https://tradenext6.netlify.app).

> Signed in? Start at the **Dashboard**. Not yet? See [Getting Started](Getting-Started).

## Dashboard (home)

The landing page gives you a market pulse at a glance: an index chart (NIFTY 50 by default, with 1D→1Y ranges and MA overlays), a scrolling ticker, **Corporate Announcements**, the **NSE Events feed** (🎉 — listing ceremonies etc., with PAST/UPCOMING pills), and **Upcoming Corporate Actions** (dividends/distributions with ex-dates). Quick-launch cards link to Markets, Portfolio, Analytics, Screener, and News.

![Dashboard](images/01-dashboard.png)

## Recommendations (AI daily picks)

**Header → Recommendations** — AI-powered picks from Chartink + TradingView screeners, analyzed by an AI agent (OpenRouter) with confidence, target, and stop-loss. Public, no login needed.

![Recommendations](images/04-recommendations.png)

The page is organized as a **SECTIONS sidebar**:

| Section | What you get |
|---------|--------------|
| 🎯 **Today's Picks** | Latest run: BUY/SELL/HOLD cards with price, confidence %, target, stop-loss, term, screener badges, and an expandable **AI Analysis** per stock. Summary cards (Total / Buy / Sell) + filters (Buy/Sell, Short/Medium/Long term) + sort options (Newest, Screener Score, Market Cap, Volume, Price, Confidence). |
| 📜 **History** | Past runs with predicted-vs-current performance. |
| 📈 **Performance** | Tracking vs targets: Active / Target Achieved / Stop Loss Hit, sorted by date, with Current Price + Return %. |
| 💰 **Dividends** | Dividend calendar + summary cards. |
| 🚀 **IPOs** | Current IPOs (🟢 "Open Now" pill), Upcoming (🕐), and Recently Closed — with **Issue Size** (shares per lot · ₹ per lot) and AI IPO reports (GMP gauge, peers, risk matrix, strategy). |
| 💡 **Ideas** | Additional stock ideas. |
| 🔔 **Subscribe** | Telegram subscription wizard for daily picks. |

Tip: click a stock's **AI Analysis** to see the agent's reasoning; click the symbol to open its company page.

## Portfolio

**Header → Portfolio** — holdings with **live SSE prices** (note the green ● Live badge and in-table price updates), P&L, sector allocation, risk metrics (Sharpe, max drawdown, volatility, CAGR, beta, win rate), and P&L timeline.

![Portfolio](images/06-portfolio.png)

- **Add Asset / Add Transaction** to record buys and sells; **Manage Cash** for cash balances.
- **Download FY Report** and **Detailed P&L (CSV)** for capital-gains tax reporting (ST/LT).
- Related tabs live under Portfolio: **Tax Reports** and **Rebalancer** (target allocation vs current, trade suggestions).
- The demo account ships with sample holdings (RELIANCE, TCS) so you can explore immediately.

## Alerts

**Header → Alerts** — five tabs:

![Alerts](images/05-alerts.png)

| Tab | Purpose |
|-----|---------|
| **My Alerts** | Simple price & corporate-action alerts (create, mark seen, AI analyze). |
| **Alert Rules** | Multi-condition rules (FilterGroup grammar, 40+ fields). |
| **Channels** | Delivery channels: email, webhook, Telegram, in-app. |
| **Event History** | Triggered events + delivery logs. |
| **Telegram Bot** | Link your chat ID (see [Getting Started](Getting-Started) → Link Telegram). |

## F&O Analytics

**Header → F&O** — futures & options positions dashboard with P&L stats, sortable positions table, option chain, expiry calendar, and Greeks (Δ/Γ/Θ/V). See [F&O Analytics](F&O-Analytics) for the full tour.

![F&O dashboard](images/02-fo-dashboard.png)

## Also worth exploring

- **Markets** — all indices with charts and MAs; **Analytics** for deep-dive tools; **Calendar** for the corporate-actions month view.
- **Screener** — 2,000+ NSE stocks, 40+ filter fields, 98 TradingView templates + 117 Chartink templates, backtest engine, CSV export.
- **Watchlist** — track symbols (empty-state CTA for new users).
- **News** — market news; **Community** — posts; **Profile** — account info + Telegram notifications.
- **Admin** (admins only) — users, cron, workers, AI config, monitoring, dividends.

## First-time checklist

1. Request access → get approved → sign in ([Getting Started](Getting-Started)).
2. Visit **Recommendations → Today's Picks** and open an AI Analysis.
3. Create a **Portfolio** (or use the demo data) and add a transaction.
4. Set up an **Alert** on a symbol you watch.
5. Link **Telegram** to get picks and alerts in chat.

## Sources

- Screenshots: local dev server (`http://localhost:3000`), demo admin account
- Pages: `app/page.tsx`, `app/recommendations/page.tsx`, `app/portfolio/`, `app/alerts/`, `app/fo/page.tsx`
