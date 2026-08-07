# Database ER Diagram

TradeNext runs on **PostgreSQL/TimescaleDB** via the **Prisma 7 ORM** with **75 models** (see `prisma/schema.prisma`). This page is a full entity-relationship diagram of the entire database.

**Diagram conventions:**
- `PK` = primary key, `UK` = unique key, `FK` = foreign key (declared `@relation` in Prisma).
- Cardinality `||--o{` = one-to-many (one parent to many children); `}o--o{` = many-to-many (not currently used — all relations in this schema are one-to-many).
- Relation labels name the Prisma relation field on the "many" side.
- Note: several models carry denormalized reference fields (e.g. `userId`, `cronJobId`, `parentTaskId`, `eventId`, `channelId`) that are **not** declared as Prisma relations, so they have no DB-level FK constraint and do **not** appear as relationship lines below. Only declared `@relation(...)` relationships are drawn.

```mermaid
erDiagram
    %% ===== Auth & Sessions =====
    User ||--o{ Post : "posts"
    User ||--o{ Portfolio : "portfolios"
    User ||----o{ UserSession : "sessions"
    User ||--o{ RebalancerConfig : "rebalancerConfigs"
    User ||--o{ FOPosition : "foPositions"
    User ||--o{ AIAnalysis : "aiAnalyses"
    User ||--o{ AIConversation : "aiConversations"

    User {
        int id PK
        string email UK
        string name
        string mobile
        string password
        string role
        boolean isVerified
        boolean isBlocked
        string telegramChatId
        int tokenVersion
        datetime createdAt
        datetime updatedAt
    }
    JoinRequest {
        string id PK
        string email UK
        string name
        string mobile
        string status
        datetime createdAt
    }
    Post {
        int id PK
        int authorId FK
        string title
        string content
        boolean published
        datetime createdAt
    }
    UserSession {
        string id PK
        int userId FK
        string sessionToken UK
        string ipAddress
        string userAgent
        boolean isActive
        datetime expiresAt
        datetime lastActiveAt
    }
    AuditLog {
        string id PK
        int userId
        string action
        string resource
        string path
        int responseStatus
        int responseTime
        string ipAddress
        datetime createdAt
    }
    RateLimit {
        string id PK
        int userId
        string endpoint
        int requestCount
        datetime windowStart
        boolean isFlagged
    }
    RateLimitConfig {
        string id PK
        string identifier UK
        string identifierType
        string endpoint
        int limit
        int windowSeconds
        boolean isBlocked
    }
    APIRequestLog {
        string id PK
        string requestId UK
        int userId
        string ipAddress
        string method
        string path
        int statusCode
        int responseTime
        boolean isNSE
        boolean isAnomaly
        datetime createdAt
    }
    ServerLog {
        string id PK
        string level
        string message
        string source
        string taskId
        string requestId
        json metadata
        datetime createdAt
    }
    AnomalyAlert {
        string id PK
        string alertType
        string severity
        string title
        string description
        string identifier
        boolean isResolved
        int resolvedBy
        datetime createdAt
    }
    AdminAnnouncement {
        int id PK
        string title
        string message
        string type
        string target
        boolean isActive
        int createdBy
        datetime startsAt
        datetime endsAt
    }
    Notification {
        string id PK
        int userId
        string type
        string title
        string message
        string channelId
        string deliveryStatus
        boolean isRead
        datetime createdAt
    }
    UnifiedEvent {
        string id PK
        string eventType
        string eventSubtype
        string source
        int userId
        string symbol
        string severity
        string message
        json metadata
        datetime createdAt
    }

    %% ===== Portfolio & Trading =====
    Portfolio ||--o{ Transaction : "transactions"
    Portfolio ||--o{ FundTransaction : "fundTransactions"

    Portfolio {
        string id PK
        int userId FK
        string name
        string currency
        datetime createdAt
    }
    Transaction {
        string id PK
        string portfolioId FK
        datetime tradeDate
        string ticker
        string side
        decimal quantity
        decimal price
        decimal fees
    }
    FundTransaction {
        string id PK
        string portfolioId FK
        string type
        decimal amount
        datetime date
    }
    RebalancerConfig {
        string id PK
        int userId FK
        string name
        json categories
        decimal driftThreshold
        datetime createdAt
    }
    FOPosition {
        string id PK
        int userId FK
        string symbol
        string type
        string direction
        int quantity
        decimal entryPrice
        decimal currentPrice
        decimal strike
        datetime expiry
        string status
    }

    %% ===== Market Data & NSE =====
    Symbol {
        int id PK
        string symbol UK
        string companyName
        string series
        string industry
        decimal lastPrice
        datetime lastUpdated
        boolean isActive
    }
    DailyPrice {
        string ticker PK
        datetime tradeDate PK
        decimal open
        decimal high
        decimal low
        decimal close
        bigint volume
        decimal vwap
    }
    StockSnapshot {
        string id PK
        string symbol
        decimal lastPrice
        decimal change
        decimal pChange
        bigint volume
        decimal marketCap
        datetime capturedAt
    }
    CorporateAction {
        int id PK
        string symbol
        string actionType
        datetime exDate
        datetime recordDate
        decimal dividendPerShare
        decimal dividendYield
        string ratio
        string source
        datetime createdAt
    }
    CorporateAnnouncement {
        string id PK
        string symbol
        string subject
        string details
        datetime broadcastDateTime
        string attachment
    }
    InsiderTrading {
        int id PK
        string symbol
        string acqName
        string transactionType
        decimal securities
        decimal price
        datetime broadcastDate
    }
    BlockDeal {
        int id PK
        datetime date
        string symbol
        string securityName
        string clientName
        string buySell
        int quantityTraded
        float tradePrice
    }
    BulkDeal {
        int id PK
        datetime date
        string symbol
        string securityName
        string clientName
        string buySell
        int quantityTraded
        float tradePrice
    }
    ShortSelling {
        int id PK
        datetime date
        string symbol
        string securityName
        int quantity
    }
    Fundamental {
        string ticker PK
        datetime asOf PK
        string periodType PK
        decimal revenue
        decimal netIncome
        decimal eps
        decimal peRatio
        decimal roe
        json rawJson
    }
    FinancialScore {
        string id PK
        string symbol
        int fScore
        decimal roa
        decimal cfoVsNi
        decimal currentRatio
        string periodType
        datetime asOf
    }
    Index {
        string id PK
        string name UK
        string display
        datetime createdAt
    }
    IndexQuote {
        string id PK
        string indexName UK
        string lastPrice
        string pChange
        string marketStatus
        datetime updatedAt
    }
    IndexPoint {
        string id PK
        string indexName
        datetime time
        decimal open
        decimal high
        decimal low
        decimal close
    }
    IndexClose {
        string id PK
        string indexName
        datetime asOf
        decimal open
        decimal high
        decimal low
        decimal close
        bigint volume
    }
    IndexWeight {
        string id PK
        string indexName
        string ticker
        decimal weight
        datetime asOf
    }
    IndexHeatmapItem {
        string id PK
        string indexName
        string symbol
        decimal lastPrice
        decimal change
        decimal pChange
        bigint volume
    }
    MarketSnapshot {
        string id PK
        string type
        json payload
        datetime capturedAt
    }
    MarketCache {
        string id PK
        string cacheKey UK
        string dataType
        string indexName
        json data
        int recordCount
        datetime lastSyncedAt
        string marketStatus
        string syncStatus
    }

    %% ===== Watchlist, Alerts & User Alerts =====
    Watchlist ||--o{ WatchlistItem : "items"

    Watchlist {
        string id PK
        int userId
        string name
        datetime createdAt
    }
    WatchlistItem {
        string id PK
        string watchlistId FK
        string symbol
        datetime addedAt
    }
    Alert {
        string id PK
        int userId
        string type
        string symbol
        json condition
        boolean triggered
        datetime createdAt
    }
    UserAlert {
        string id PK
        int userId
        string symbol
        string alertType
        string title
        decimal targetPrice
        decimal currentPrice
        string status
        datetime createdAt
    }

    %% ===== Enterprise Alert Engine =====
    AlertRule ||--o{ AlertEvent : "events"

    AlertChannel {
        string id PK
        int userId
        string type
        string name
        json config
        boolean isActive
        boolean verified
        datetime createdAt
    }
    AlertRule {
        string id PK
        int userId
        string name
        json condition
        string channels
        json schedule
        boolean isActive
        int triggerCount
        datetime lastTriggeredAt
    }
    AlertEvent {
        string id PK
        string ruleId FK
        string channelId
        string channelType
        string status
        json metadata
        datetime attemptedAt
        datetime deliveredAt
    }
    DeliveryLog {
        string id PK
        string eventId
        string channelId
        string channelType
        int attempt
        string status
        int statusCode
        string response
        int durationMs
    }
    Secret {
        string id PK
        string name UK
        string type
        string value
        string hint
        json metadata
        boolean isActive
    }

    %% ===== Screener, Scan & Backtest =====
    ScanConfig ||--o{ ScanResult : "results"
    ScanResult ||--o{ ScanResultItem : "items"
    BacktestRun ||--o{ BacktestTrade : "trades"

    ScanConfig {
        string id PK
        int userId
        string name
        json filters
        json columns
        string schedule
        boolean isPublic
        datetime lastRunAt
        int runCount
    }
    ScanResult {
        string id PK
        string configId FK
        datetime runAt
        int matchCount
        int totalCount
        int executionMs
        string status
    }
    ScanResultItem {
        string id PK
        string resultId FK
        string symbol
        string name
        decimal price
        decimal change
        decimal pChange
        bigint volume
        json data
    }
    BacktestRun {
        string id PK
        int userId
        string name
        json entryFilter
        json exitFilter
        datetime startDate
        datetime endDate
        decimal initialCapital
        int totalTrades
        decimal winRate
        decimal totalPnl
        decimal sharpeRatio
    }
    BacktestTrade {
        string id PK
        string runId FK
        string symbol
        datetime entryDate
        datetime exitDate
        decimal entryPrice
        decimal exitPrice
        decimal pnl
        decimal pnlPercent
    }
    BacktestHistory {
        string id PK
        string symbol
        string fromDate
        string toDate
        string series
        json ohlcv
        int barCount
        datetime fetchedAt
    }
    DailyScreenerSync {
        string id PK
        datetime syncDate UK
        json data
        int recordCount
        string status
        string error
    }
    ScreenerRunLog {
        string id PK
        string screenerId
        string screenerName
        string source
        string status
        int stockCount
        int executionTimeMs
        boolean fallbackUsed
    }
    SavedScreen {
        int id PK
        int userId
        string name
        json filters
        datetime createdAt
    }
    ScreenerConfig {
        string id PK
        string name
        json filters
        boolean isDefault
        boolean isPublic
        int userId
        datetime lastRun
    }
    ScreenerResult {
        string id PK
        string configId
        string symbol
        decimal lastPrice
        decimal change
        decimal pChange
        bigint volume
        decimal marketCap
        datetime createdAt
    }

    %% ===== Workers, Cron & Task Events =====
    WorkerTask ||--o{ TaskEvent : "events"

    CronJob {
        string id PK
        string name
        string taskType
        string cronExpression
        boolean isActive
        datetime lastRun
        datetime nextRun
        int runCount
        json config
    }
    WorkerTask {
        string id PK
        string name
        string taskType
        string taskCategory
        string status
        int priority
        json payload
        json result
        int retryCount
        int maxRetries
        string cronJobId
        string parentTaskId
        datetime createdAt
    }
    WorkerStatus {
        string id PK
        string workerId UK
        string status
        string currentTaskId
        int tasksCompleted
        int tasksFailed
        datetime lastHeartbeat
        float cpuUsage
        float memoryUsage
    }
    TaskEvent {
        string id PK
        string taskId FK
        string eventType
        string message
        json metadata
        datetime createdAt
    }
    SystemHealthLog {
        string id PK
        string metricType
        string metricName
        float value
        string unit
        string source
        datetime createdAt
    }

    %% ===== AI Agent Layer =====
    AIConversation ||--o{ AIAnalysis : "analyses"

    AIAnalysis {
        string id PK
        int userId FK
        string conversationId FK
        string analysisType
        string query
        string result
        string model
        int tokensUsed
        boolean success
        datetime createdAt
    }
    AIConversation {
        string id PK
        int userId FK
        string analysisType
        string title
        json messages
        int tokenCount
        int messageCount
        boolean isActive
        datetime createdAt
    }
    AIRateLimit {
        string id PK
        string key UK
        int userId
        string ipAddress
        int violations
        int tokenUsage
        datetime cooldownUntil
    }
    AIInsight {
        string id PK
        string snapshotId
        string summary
        string symbol
        string source
        decimal confidence
        json metadata
        datetime createdAt
    }

    %% ===== Daily Recommendations Engine =====
    DailyRecommendationRun ||--o{ DailyRecommendationStock : "stocks"
    RecommendationTracker ||--o{ DailyRecommendationStock : "dailyStocks"
    RecommendationTracker ||--o{ RecommendationStatusHistory : "statusHistory"

    RecommendationTracker {
        string id PK
        string symbol
        string status
        float entryPrice
        float currentPrice
        float targetPrice
        float stopLoss
        string timeHorizon
        float confidence
        string aiRecommendation
        datetime createdAt
    }
    DailyRecommendationRun {
        string id PK
        datetime runDate
        string status
        int totalScreeners
        int successfulScreeners
        int totalStocks
        int uniqueStocks
        int aiProcessed
        datetime completedAt
    }
    DailyRecommendationStock {
        string id PK
        string runId FK
        string trackerId FK
        string symbol
        float price
        float change
        float changePercent
        bigint volume
        string aiRecommendation
        float confidence
        float targetPrice
        float stopLoss
    }
    RecommendationStatusHistory {
        string id PK
        string trackerId FK
        string previousStatus
        string newStatus
        string triggerSource
        json metadata
        datetime createdAt
    }
    RecommendationArchive {
        string id PK
        string symbol
        string trackerId
        string lastRunId
        datetime runDate
        float entryPrice
        float currentPrice
        string finalStatus
        float returnPercent
        int daysTracked
        string archivedReason
    }
    RecommendationAlertSubscription {
        string id PK
        int userId UK
        string chatId UK
        boolean isActive
        string notifyOn
        datetime createdAt
    }
    AgentPerformanceLog {
        string id PK
        string agentType
        string symbol
        string prediction
        float confidence
        float entryPrice
        float currentPrice
        string outcome
        string promptVersion
        string runId
        datetime createdAt
    }

    %% ===== Legacy Recommendation (v1.x) =====
    StockRecommendation ||--o{ RecommendationSubscription : "subscriptions"

    StockRecommendation {
        string id PK
        string symbol
        string recommendation
        decimal targetPrice
        decimal profitRangeMin
        decimal profitRangeMax
        boolean isActive
        int createdBy
        datetime createdAt
    }
    RecommendationSubscription {
        string id PK
        int userId
        string recommendationId FK
        datetime createdAt
    }
```

## Model Reference

| Model | Purpose |
|-------|---------|
| `User` | Application user account (auth, role, verification, Telegram linkage, session invalidation token). |
| `JoinRequest` | Public signup/join request pending admin approval. |
| `Post` | Community blog/announcement post authored by a user. |
| `Portfolio` | User-owned investment portfolio (per-user holding container). |
| `Transaction` | Buy/sell trade record within a portfolio (FIFO cost basis input). |
| `FundTransaction` | Portfolio cash inflow/outflow (DEPOSIT / WITHDRAWAL). |
| `RebalancerConfig` | User target-allocation profile for portfolio rebalancing (categories, drift threshold). |
| `FOPosition` | User futures/options position for F&O analytics (type, direction, strike, expiry, P&L). |
| `DailyPrice` | Per-symbol daily OHLCV price history (Timescale-friendly `daily_prices`). |
| `StockSnapshot` | Point-in-time per-symbol market snapshot (price, volume, market cap). |
| `Symbol` | Master stock symbol catalog (unique symbol, name, industry, last price). |
| `CorporateAction` | Corporate actions: dividends, splits, bonus, rights, buybacks. |
| `CorporateAnnouncement` | Broadcast corporate announcements/notices from NSE. |
| `InsiderTrading` | NSE insider-trading disclosure records. |
| `BlockDeal` | NSE block deal transactions. |
| `BulkDeal` | NSE bulk deal transactions. |
| `ShortSelling` | NSE short-selling records. |
| `Fundamental` | Per-symbol fundamental statements snapshot (revenue, net income, ratios). |
| `FinancialScore` | Piotroski F-score components per symbol/period. |
| `Index` | Market index catalog (unique name). |
| `IndexQuote` | Live index quote snapshot (last price, change, market status). |
| `IndexPoint` | Time-series index points (intraday OHLC). |
| `IndexClose` | Daily index close values. |
| `IndexWeight` | Index constituent weights per as-of date. |
| `IndexHeatmapItem` | Index heatmap constituent rows (price/change per symbol). |
| `MarketSnapshot` | Cached NSE market snapshots (gainers/losers/advance/deals). |
| `MarketCache` | DB-backed cache of NSE data with smart refresh/status tracking. |
| `Watchlist` | User watchlist group. |
| `WatchlistItem` | Symbol inside a watchlist (unique per watchlist). |
| `Alert` | Legacy simple price/volume alert (condition JSON, triggered flag). |
| `UserAlert` | User price/symbol alerts with status lifecycle (active/triggered/dismissed). |
| `AlertChannel` | Delivery channel config (email/webhook/telegram/push). |
| `AlertRule` | Multi-condition alert rule using screener condition tree + channel references. |
| `AlertEvent` | Alert trigger event history per rule (delivery status, metadata). |
| `DeliveryLog` | Per-attempt delivery log for observability (status, status code, duration). |
| `Secret` | Encrypted secrets (AES-256-GCM) for delivery channel credentials. |
| `Notification` | In-app notifications to users (with channel delivery status). |
| `ScanConfig` | Saved advanced-screener config (filter tree, columns, schedule). |
| `ScanResult` | One execution of a scan config (match counts, timing, status). |
| `ScanResultItem` | A matching symbol row captured within a scan result. |
| `BacktestRun` | A backtest execution over a config/strategy with P&L metrics. |
| `BacktestTrade` | Simulated trade within a backtest run (entry/exit, P&L). |
| `BacktestHistory` | Disposable NSE OHLCV cache for backtesting (age-pruned temp table). |
| `DailyScreenerSync` | Daily full TradingView scan sync record. |
| `ScreenerRunLog` | Per-screener execution log (source, status, stock count, fallback). |
| `SavedScreen` | **Deprecated** (v2.0.0) — replaced by `ScanConfig`. |
| `ScreenerConfig` | **Deprecated** (v2.0.0) — replaced by `ScanConfig`. |
| `ScreenerResult` | **Deprecated** (v2.0.0) — replaced by `ScanResult`/`ScanResultItem`. |
| `CronJob` | Scheduled task definition (cron expression, run counts). |
| `WorkerTask` | Enqueued worker task (status, priority, retries, cron/parent linkage). |
| `WorkerStatus` | Worker node heartbeat/health registry. |
| `TaskEvent` | Granular event log attached to a worker task. |
| `SystemHealthLog` | System health metric samples (AI latency, screener duration, delivery rate). |
| `AIAnalysis` | Persisted AI analysis result (query, markdown result, model, tokens). |
| `AIConversation` | Multi-turn AI conversation context (messages JSON). |
| `AIRateLimit` | Per-user/IP rate-limit tracking for AI endpoints. |
| `AIInsight` | Structured AI insight derived from market/pattern/document/sentiment agents. |
| `AgentPerformanceLog` | AI prediction + outcome tracking for self-improvement (win/loss). |
| `RecommendationTracker` | Long-lived per-symbol AI recommendation tracker (status, entry/target/SL). |
| `DailyRecommendationRun` | One daily recommendations engine execution (screener/AI stats). |
| `DailyRecommendationStock` | Per-stock entry within a daily run (price, AI recommendation, confidence). |
| `RecommendationStatusHistory` | Audit trail of tracker status transitions. |
| `RecommendationArchive` | Frozen snapshot of trackers archived at 360 days (hard-deleted originals). |
| `RecommendationAlertSubscription` | User Telegram subscription for recommendation alerts. |
| `StockRecommendation` | Legacy v1.x recommendation with subscription fan-out. |
| `RecommendationSubscription` | Legacy user subscription to a `StockRecommendation`. |
| `UserSession` | Encrypted session token registry for session management. |
| `AuditLog` | Audit trail of user/API/NSE actions. |
| `RateLimit` | Per-user/per-endpoint request counters. |
| `RateLimitConfig` | Configurable rate-limit/block rules per identifier. |
| `APIRequestLog` | Full API request log (method, path, status, anomaly flags). |
| `ServerLog` | DB-backed structured logs for serverless environments. |
| `AnomalyAlert` | Detected anomalies/security threats (severity, resolution state). |
| `AdminAnnouncement` | Admin-authored site announcements targeting all/users/admins. |
| `UnifiedEvent` | Unified event stream across telegram/AI/screener/system-health/audit. |

## Key Relationship Clusters

- **Auth & Sessions** — `User` → `UserSession` (declared FK, session tokens), `AuditLog`/`RateLimit`/`APIRequestLog`/`ServerLog`/`Notification`/`UnifiedEvent` carry a `userId` reference (field-level, not declared relations), `AnomalyAlert.resolvedBy` points to the resolving admin.
- **Portfolio & Trading** — `User` → `Portfolio` → `Transaction` / `FundTransaction` (declared FKs); `RebalancerConfig` and `FOPosition` hang off `User` with declared FKs. Cash-book and trade history drive cost basis, tax and rebalancing.
- **Market Data & NSE** — `Symbol`, `DailyPrice` (composite PK `[ticker, tradeDate]`), `StockSnapshot`, `CorporateAction`, `CorporateAnnouncement`, `InsiderTrading`, `BlockDeal`, `BulkDeal`, `ShortSelling`, `Fundamental`, `FinancialScore` and the `Index*` family are all keyed by `symbol`/`indexName` + date — no Prisma FK relations; linked semantically via the ticker/date columns.
- **Alerts & Notifications** — `AlertRule` → `AlertEvent` (declared FK) → `DeliveryLog` (by `eventId`); `AlertChannel` and `Secret` are standalone config; `UserAlert`, `Alert`, `Notification` reference users by `userId`. `AlertRule.channels` is a string array of channel IDs.
- **Recommendations Engine** — `RecommendationTracker` → `DailyRecommendationStock` (FK, SetNull on archive) and → `RecommendationStatusHistory` (FK, Cascade); `DailyRecommendationRun` → `DailyRecommendationStock` (FK, Cascade); `RecommendationArchive` snapshots expired trackers; `RecommendationAlertSubscription` links users to Telegram alert delivery. Legacy: `StockRecommendation` → `RecommendationSubscription`.
- **AI Layer** — `User` → `AIConversation` → `AIAnalysis` (declared FKs, both directions on `AIAnalysis`); `AIRateLimit`, `AIInsight`, and `AgentPerformanceLog` (linked to runs via `runId`) are standalone tracking/logging models.
- **Screener & Backtest** — `ScanConfig` → `ScanResult` → `ScanResultItem` (declared Cascade FKs); `BacktestRun` → `BacktestTrade` (declared Cascade FK); `BacktestHistory`, `DailyScreenerSync`, `ScreenerRunLog` are standalone; `SavedScreen`, `ScreenerConfig`, `ScreenerResult` are deprecated predecessors.
- **Workers, Cron & Health** — `CronJob`, `WorkerTask` (with self-referential `parentTaskId` and `cronJobId` references, field-level only) → `TaskEvent` (declared Cascade FK); `WorkerStatus` (heartbeats), `SystemHealthLog`, `ServerLog`, `MarketCache` and `UnifiedEvent` are standalone observability/ops models.

## Sources

This page mirrors the TradeNext Prisma schema at `prisma/schema.prisma` (single source of truth). Generated from the schema — update if the schema changes.
