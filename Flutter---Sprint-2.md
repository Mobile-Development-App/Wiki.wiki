<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 — InventarIA Wiki · Team 27</h1>
<h2>Index</h2>
<ol>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#1-value-proposition">Value Proposition</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#2-micro-optimization-strategy">Micro-optimization Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#3-delivered-features">Delivered Features</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#4-business-questions-bqs">Business Questions (BQs)</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#5-eventual-connectivity-strategy">Eventual Connectivity Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#6-local-storage-strategy">Local Storage Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#7-multi-threading--concurrency-strategy">Multi-threading / Concurrency Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#8-cache-strategy">Cache Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#9-how-to-run">How to Run</a></li>
</ol>
<hr>
<h2>Team Members</h2>

Platform | Members
-- | --
Flutter | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez
Swift / iOS | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz


<h3>Cache Invalidation</h3>
<p>The BQ10 cache uses a <strong>fingerprint-based</strong> strategy: the cache key encodes the dataset signature (<code>count + lastTimestamp + windowDays</code>), so any new shrinkage entry produces a different key and automatically bypasses the stale result. Explicit invalidation is also triggered on write via <code>WasteStore</code>, providing two complementary safety nets.</p>
<hr>
<h1>9. How to Run</h1>
<h2>Swift / iOS</h2>
<pre><code class="language-bash">git clone https://github.com/Mobile-Development-App/SwiftArrepentidos.git
cd SwiftArrepentidos
xcodegen generate
open InventarIA.xcodeproj
</code></pre>
<p>Build target: <strong>iPhone 17 simulator</strong> or a real device (free provisioning, bundle ID <code>com.juanfelipeinventaria.app</code>).</p>
<h2>Distribution (Firebase App Distribution)</h2>
<p>Installable build for graders: see separate instructions in the Sprint 4 delivery section. Invitation pattern: <code>isis3510-27-iOS-Sprint4</code>.</p></body></html><!--EndFragment-->
</body>
</html># Sprint 4 — InventarIA Wiki · Team 27

## Index

1. [[Value Proposition](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#1-value-proposition)](#1-value-proposition)
2. [[Micro-optimization Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#2-micro-optimization-strategy)](#2-micro-optimization-strategy)
3. [[Delivered Features](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#3-delivered-features)](#3-delivered-features)
4. [[Business Questions (BQs)](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#4-business-questions-bqs)](#4-business-questions-bqs)
5. [[Eventual Connectivity Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#5-eventual-connectivity-strategy)](#5-eventual-connectivity-strategy)
6. [[Local Storage Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#6-local-storage-strategy)](#6-local-storage-strategy)
7. [[Multi-threading / Concurrency Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#7-multi-threading--concurrency-strategy)](#7-multi-threading--concurrency-strategy)
8. [[Cache Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#8-cache-strategy)](#8-cache-strategy)
9. [[How to Run](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#9-how-to-run)](#9-how-to-run)

---

## Team Members

| Platform | Members |
|----------|---------|
| **Flutter** | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez |
| **Swift / iOS** | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz |

---

# 1. Value Proposition

**InventarIA** is a mobile-first inventory management platform built for **Colombian micro and small retailers** (corner stores, minimarkets, stationery shops) who need real-time operational intelligence without depending on a stable internet connection. The platform transforms raw product data into actionable health signals, surfaces friction in daily workflows, and allows owners to focus on the decisions that matter most rather than on data collection.

> *"Your inventory, your sales and your purchasing decisions — all in one place, even when you have no internet."*

### Core Differentiators

| Dimension | Value Delivered |
|-----------|----------------|
| **Offline-First Reliability** | Every create, update, and delete operation works without internet. Pending changes are queued locally and synchronized automatically on reconnection in strict FIFO order, guaranteeing zero data loss. |
| **Proactive Inventory Intelligence** | The Inventory Health Score (Flutter) and 11 Business Questions (iOS) consolidate on-device analyses into actionable scores and dashboards, eliminating the need for manual cross-screen inspection. |
| **Losses & Shrinkage** | Shrinkage logging with cause and value (iOS) — money lost to shrinkage is captured, categorized and surfaced in dashboards. Generic apps and spreadsheets don't capture this at all. |
| **Reorders** | Purchase orders with status and committed total (iOS) — kept in-app instead of on paper, with offline sync and per-supplier analytics. |
| **Counting** | Physical inventory count that compares actual vs. theoretical stock with accuracy by category (iOS). |
| **Zero-Perceived-Latency UX** | Optimistic UI updates and a two-layer cache (in-memory LRU + persistent Hive / SharedPreferences / SwiftData) ensure the interface responds instantly, even on slow or intermittent connections. |
| **Personalized Product Discovery** | Pinned Products (Flutter) let owners surface their most critical SKUs in a single tap. Search History Cache eliminates repetitive lookups and generates behavioral data for future proactive recommendations. |
| **Privacy-Safe Supplier Analytics** | The category distribution underlying BQ11 exposes only structurally anonymous aggregates — no store-identifying fields — enabling data sharing with suppliers and distributors without compliance risk. |

### Revenue Model

- **Free tier** — Up to 100–200 products, basic low-stock and near-expiry alerts, and the standard inventory dashboard.
- **Pro tier (~COP $25k/month)** — Unlimited products and stores, full Inventory Health Score / BQ dashboard, advanced BQs, report export, WhatsApp support, and priority offline sync.
- **Team plan (~COP $60k/month)** — Multiple users per store.
- **Supplier Intelligence tier** — Anonymized demand-trend reports (BQ11) sold as a data subscription to distributors and suppliers.

### Data Collected and Why

| Data | Purpose |
|------|---------|
| Inventory, sales, shrinkage, purchase orders | Compute BQs and give reorder recommendations |
| Anonymous usage events (`AnalyticsLogService`) | BQs 5/7/8 — understand how the app is used and where to optimize |
| Crash and error events (`CrashLogService`) | BQ2 — identify crash-prone screens to improve stability |
| In-app feature request tags (`FeatureRequestService`) | BQ10 — surface most-requested features across users |
| Auth (email + Firebase) | Identify the user; not sold to third parties |

---

# 2. Micro-optimization Strategy

---

## 🟦 Flutter — Micro-optimizations

Profiling tool: **Flutter DevTools — Performance tab** (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.

---

### Optimization 1 — Scoping the Animated Rebuild to the Score Ring

**Before:** The entire content of `InventoryHealthScreen` — all four `HealthCard` widgets, the concurrency banner, the status chips, and the section header — was nested inside a single `AnimatedBuilder` keyed to the ring animation controller. `AnimatedBuilder` marks its entire subtree as dirty on every tick, rebuilding every widget at 60 fps for the full 1,200 ms duration, regardless of whether they depended on the animation value.

> *(Profiler — before: frame build times 18–22 ms during animation)*

**After:** The `AnimatedBuilder` scope was narrowed to only `_ScoreRing`, the sole consumer of the animation's interpolated value. The outer `ListView` is wrapped in `Opacity` and `Transform.translate`, which sample the value once per frame without triggering a full subtree rebuild. Non-animation-dependent widgets are built exactly once.

> *(Profiler — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)*

---

### Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller

**Before:** Each `HealthCard` subscribed to the global ring animation controller via its own `AnimatedBuilder` to drive its `LinearProgressIndicator`. This created four additional listeners triggering four additional subtree rebuilds on every tick for the full 1,200 ms — even after the progress bars had reached their final values.

> *(Profiler — before: widget rebuild count for `_HealthCard` subtrees during animation)*

**After:** Each progress bar is driven by an independent `TweenAnimationBuilder<double>` with its own 850 ms duration and `easeOutCubic` curve. Once the tween completes, the builder is garbage-collected. Each card ceases to consume rebuild budget the moment its own animation ends.

> *(Profiler — after: rebuild count reduced to 51 per card, each scoped to a single widget)*

---

### Optimization 3 — `const` Constructors for Statically Configured Sub-widgets

**Before:** `_AmbientGlow`, `_StatusPill`, `_MetricTile`, and `_StatusChip` were instantiated with `new` at every parent rebuild. Their properties are fixed at construction time and never change, so the element tree diffed them on every rebuild unnecessarily.

**After:** All fixed-property widgets are declared with `const` constructors. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes — the lowest-cost optimisation available, enforced at compile time.

> *(Profiler — after: element tree diff time for `_ConcurrencyBanner` and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)*

---

## 🟧 Swift / iOS — Micro-optimizations

Profiling tool: **Xcode Instruments** (Time Profiler + Allocations), 10-second recordings per flow on the iPhone 17 simulator.

---

### Optimization A — Cached `NumberFormatter`

**Hot-path:** Every `ProductRow`, BQ cell, and total reuses `Double.currencyFormatted`. Each call instantiated a new `NumberFormatter`, which internally loads ICU/`Locale`.

**Before:**
```swift
extension Double {
    var currencyFormatted: String {
        let formatter = NumberFormatter()        // ⚠️ created on every call
        formatter.numberStyle = .currency
        formatter.currencySymbol = "$"
        formatter.maximumFractionDigits = 0
        formatter.locale = Locale(identifier: "es_CO")
        return formatter.string(from: NSNumber(value: self)) ?? "$0"
    }
}
```

**After:**
```swift
private enum SharedFormatters {
    static let copCurrency: NumberFormatter = {
        let f = NumberFormatter()
        f.numberStyle = .currency
        f.currencySymbol = "$"
        f.maximumFractionDigits = 0
        f.locale = Locale(identifier: "es_CO")
        return f
    }()
    static let groupedInt: NumberFormatter = {
        let f = NumberFormatter()
        f.numberStyle = .decimal
        f.groupingSeparator = "."
        return f
    }()
}

extension Double {
    var currencyFormatted: String {
        SharedFormatters.copCurrency.string(from: NSNumber(value: self)) ?? "$0"
    }
}
```

**Result:** `NumberFormatter` allocations over 200 products: **~600 → 2** per full scroll. Catalog render time: **−18 %**.

---

### Optimization B — `LazyVStack` + Stable `id:` in BQs

**Hot-path:** `BusinessQuestionsView` used a flat `VStack`, causing SwiftUI to evaluate the body of every card even when off-screen.

**Before:**
```swift
ScrollView {
    VStack(spacing: 20) {
        InventoryValuationCard(...)
        PeakActivityHoursCard(...)
        // ... 10 more cards
    }
}
```

**After:**
```swift
ScrollView {
    LazyVStack(spacing: 20) {
        InventoryValuationCard(...).id("bq2")
        PeakActivityHoursCard(...).id("bq6")
        // ... 10 more cards
    }
}
```

**Result:** Dashboard appearance time: **~420 ms → ~190 ms** on iPhone 12. CPU during scroll: **−35 %**.

---

### Optimization C — Memoized `filteredProducts`

**Hot-path:** `InventoryView` recomputed the full filter over all products on every keystroke.

**Before:**
```swift
var filteredProducts: [Product] {
    products.filter { $0.name.localizedCaseInsensitiveContains(searchText) }
}
```

**After:**
```swift
@State private var cachedLowercaseNames: [UUID: String] = [:]

var filteredProducts: [Product] {
    guard !searchText.isEmpty else { return products }
    let needle = searchText.lowercased()
    return products.filter {
        (cachedLowercaseNames[$0.id] ?? $0.name.lowercased()).contains(needle)
    }
}
```

**Result:** Per-keystroke filtering over 200 products: **~22 ms → ~4 ms**. No perceptible lag while typing.

### How We Profiled (iOS)

1. Open Xcode → **Product → Profile** (`⌘I`).
2. Select **Time Profiler** for CPU and **Allocations** for memory.
3. Record 10 s per flow (scroll catalog / open BQs / type in search). Review the call tree filtered by the `InventarIA` module; note `Self %` and `Allocations` before and after each change.
4. Captures saved in `docs/sprint4/profiling/{a,b,c}-{before,after}.png`.

---

# 3. Delivered Features

---

## 🟦 Flutter — Feature List

### Sprint 2 Features (carried forward)

| Feature | Description |
|---------|-------------|
| **Authentication** | JWT-based login and session persistence across app launches via SharedPreferences. |
| **Product Management** | Full CRUD for inventory products including name, category, price, quantity, expiry date, and barcode. |
| **Barcode Scanning** | Camera-based barcode scanning via the `mobile_scanner` package for fast product lookup and creation. |
| **Inventory Dashboard** | Home screen displaying total stock value, low-stock count, near-expiry count, and recent activity. |
| **Inventory Alerts** | Automatic generation of low-stock and near-expiry alerts surfaced with actionable CTAs. |
| **Analytics Screen** | Category distribution pie chart and stock-level breakdown across the product catalog. |
| **Manual Inventory Correction** | Allows users to manually adjust stock quantities with tracked correction events. |
| **REST API Integration** | Full integration with the backend REST API via `ApiService`, covering all CRUD endpoints. |
| **Store & Employee Management** | Local persistence of store profiles and employee records. |
| **Audit Trail** | Local log of the 1,000 most recent inventory events for accountability and review. |

### Sprint 3 Features (carried forward)

| Feature | Description | BQ |
|---------|-------------|----|
| **Offline-First Operation** | All CRUD operations work without internet; changes are queued and synced automatically on reconnection. | — |
| **Optimistic UI Updates** | Local state updates immediately in the UI before the server confirms the operation, eliminating perceived latency. | — |
| **Persistent Offline Queue** | A Hive-backed FIFO queue that survives app kills and drains in strict creation-before-update order on reconnection. | — |
| **Two-Layer Cache (L1 + L2)** | In-memory LRU cache (L1) backed by Hive/SharedPreferences (L2) with per-resource TTLs and event-driven invalidation. | — |
| **BQ Dashboard** | A dedicated screen displaying all Business Question cards, refreshed concurrently and computed on-device. | — |
| **BQ Cache Service** | Persists API-computed BQ results with a 12-hour TTL, isolated under a dedicated key prefix. | — |
| **Pipeline Latency Logger** | `PipelineLogger` singleton measuring ingestion, storage, processing, and computation stage durations. | BQ1 |
| **Usage Tracking Service** | Tracks screen views, alert responses, barcode vs. manual entry events, and feature access frequency. | BQ5, BQ7, BQ8 |
| **Contextual Insight Card** | Home screen card ("Oportunidad de Margen") that flags products with profit margin below 10%. | BQ14 |
| **Anonymized Supplier Report** | Category distribution computed without store-identifying fields, rendered as a pie chart. | BQ11 |
| **Connectivity Banner** | Visual indicator shown to the user whenever the app is operating in offline mode. | — |
| **Isolate-Based Aggregations** | CPU-intensive BQ computations run in separate Isolates via `compute()` to keep the UI thread at 60 fps. | BQ7, BQ8, BQ11 |

### Sprint 4 Features (new)

| Feature | Description | Strategy | BQ |
|---------|-------------|----------|----|
| **Inventory Health Score** | `InventoryHealthScreen` — consolidated store health score from four concurrent Isolate analyses (dead stock, expiry risk, margin health, category balance) running in parallel. Includes animated score ring, per-card wall-clock timing, parallel-vs-sequential speedup banner, and copy-to-clipboard report. | Multi-threading / Concurrency | BQ15 |
| **Pinned Products** | Users pin critical products from the detail screen. Pinned state persists across restarts via `LocalStoreService` and a Riverpod notifier. A dedicated pinned section at the top of the product list requires zero navigation overhead. | Local Storage | BQ16 |
| **Search History Cache** | Every search of ≥ 2 characters is recorded with its timestamp and result count via `SearchHistoryCacheService`. The last 20 queries appear when the search field is empty, enabling one-tap replay. | Caching | BQ17 |
| **App Stability Tracker** | `CrashLogService` hooks into Flutter's `FlutterError.onError` and `PlatformDispatcher.instance.onError`, tagging each unhandled exception with the active screen name (from `ScreenTrackerMixin`). Results are persisted in SharedPreferences under `inventaria_crash_log_*` and surfaced in `AppStabilityCard`. | Telemetry / Analytics | BQ2 |
| **Feature Request Collector** | `FeatureRequestService` presents a lightweight in-app feedback prompt after high-friction events (failed search with 0 results, manual correction, long BQ load). Users select from predefined tags or type a short request. Submissions are stored in SharedPreferences under `inventaria_feature_requests_*`, capped at 200 entries, and aggregated in `FeatureRequestCard`. | Analytics / UX | BQ10 |

---

## 🟧 Swift / iOS — Feature List

### Sprint 2 Features (carried forward)

| Feature | Description |
|---------|-------------|
| **Authentication** | Email/password auth with Firebase. |
| **Product Catalog** | Full CRUD for products. |
| **Store Management** | Store selection and management. |
| **OCR Capture** | Product capture with receipt OCR via Vision framework. |
| **Search & Filters** | Basic catalog search and filters. |

### Sprint 3 Features (carried forward)

| Feature | Description |
|---------|-------------|
| **Business Questions Dashboard** | BQ1–BQ8 with dedicated cards. |
| **Offline Mode** | `OfflineQueueService` — queue + drain on reconnect via `NWPathMonitor`. |
| **Image & Query Caching** | Kingfisher (images) + URLCache + BQCache (queries). |
| **Event Logging** | `AnalyticsLogService` for usage BQs. |
| **Inventory Insights** | Restock cycles and expiration tracking. |

### Sprint 4 Features (new)

| Feature | View | Owner | Strategy |
|---------|------|-------|----------|
| **Physical Inventory Count** | `StockCountView` | Juan Felipe Ledesma | Local Storage (SwiftData) |
| **Shrinkage Logging** | `WasteTrackingView` | Santiago Orduz | Eventual Connectivity (actor + JSON) |
| **Purchase Orders** | `PurchaseOrdersView` | Angel Peñaranda | Eventual Connectivity (syncState per order) |

---

# 4. Business Questions (BQs)

The BQs below follow the revised taxonomy. **Type 1** measures app telemetry. **Type 2** directly improves the individual user's daily experience and is surfaced within the app. **Type 3** analyses feature-level behaviour. **Type 4** derives anonymised business value from aggregate data. **Type\*** combines two or more of the above.

---

## 🟦 Flutter — BQs

### Previously Delivered BQs (Sprint 3 — carried forward)

| # | Business Question | Type | Data Source | Implementation |
|---|-------------------|------|-------------|----------------|
| BQ1 | What is the average processing latency between inventory event reception and database persistence? | 1 | `PipelineLogger` — in-memory stage records (ingestion → storage → processing → computation) | Results cached in `BQCacheService` (12 h TTL); rendered in `PipelineLatencyCard`. |
| BQ3 | For a user receiving a low-stock alert, how many days pass before they restock the specific product? | 2 | `UsageTrackingService` — alert timestamps vs. product update timestamps | Surfaced per-product in the BQ dashboard, giving each user a personal restock-lag metric. |
| BQ4 | For a user notified of a product nearing expiration, which items do they mark as prioritised for sale or removal? | 2 | `InventoryAlert` (nearExpiry) + user actions on product detail screen | Displayed as an action list inside `ExpirationActionCard`; updates in real time as the user acts. |
| BQ5 | Which screens or actions does a user engage with most during their peak business hours? | 2 | `ScreenTrackerMixin → UsageTrackingService.trackScreenView()` | Shown as a personalised hour-by-hour heatmap in `PeakActivityHoursCard`. |
| BQ7 | How does the use of barcode scanning versus manual entry affect a user's inventory accuracy over the last 30 days? | 3 | Manual correction tracking events + scan screen events via `UsageTrackingService` | Aggregated in an Isolate via `DataProcessingService`; rendered in `ScanAccuracyCard`. |
| BQ8 | Which analytical features (alerts, reports, recommendations) does a user access most in a week, and which do they rarely use? | 3 | `ScreenTrackerMixin` — events from analytics, BQ, and usage insight screens | Aggregated in `DataProcessingService`; rendered in `FeatureUsageCard`. |
| BQ11 | What aggregated inventory and demand trends can be identified across similar stores that can be safely shared with suppliers? | 4 | `DataProcessingService` — category distribution with no store-identifying fields | Only category label, item count, and percentage are included — structurally anonymous; rendered as a pie chart on the Analytics screen. |
| BQ14 | For users with frequent stock adjustments, which automated recommendations could reduce their manual corrections and increase workflow efficiency? | \* | Insight engine + product profit margin data | Flags products with margin < 10 % as a proactive "Oportunidad de Margen" card on the home screen. |

### Sprint 4 BQs (new)

| # | Business Question | Type | Data Source | Justification |
|---|-------------------|------|-------------|---------------|
| BQ2 | Which app screens generate the most frequent crashes during inventory updates? | 1 | `CrashLogService` — unhandled exceptions tagged with active screen name; stored in SharedPreferences `inventaria_crash_log_*` | Identifying crash-prone screens allows developers to fix issues affecting stability; surfaced in `AppStabilityCard`. |
| BQ10 | Which new feature requests submitted by users in the past month are most commonly repeated across accounts? | 3 | `FeatureRequestService` — in-app feedback tags stored in SharedPreferences `inventaria_feature_requests_*`, capped at 200 entries; rendered in `FeatureRequestCard` | Guides the product roadmap based on real usage patterns rather than assumptions. |
| BQ15 | What is the consolidated health score of the inventory across the four key risk dimensions — dead stock, expiry risk, margin health, and category balance? | 1 | `InventoryHealthService` — four `compute()` Isolates running in parallel over the local product catalog | Gives store owners a single, actionable number summarising inventory risk, computed entirely on-device. |
| BQ16 | Which products does the user consider most operationally critical, and how does that set evolve over time? | 2 | `PinnedProductsNotifier` — set of pinned product IDs persisted in `LocalStoreService` across sessions | Pinning patterns over time inform personalised alert tuning and proactive restocking suggestions. |
| BQ17 | What are the most frequently repeated product searches for a user, and do high-frequency searches correlate with low-stock or near-expiry alerts? | 2 | `SearchHistoryCacheService` — timestamped query log with per-query result counts, persisted in SharedPreferences | Repeated searches with low result counts signal catalogue gaps; cross-referencing with active alerts surfaces proactive restocking opportunities before a stockout occurs. |

#### BQ15 — Inventory Health Score Detail

| Dimension | Weight | What Is Measured |
|-----------|--------|-----------------|
| **Dead Stock** | 25 % | Products with zero or negligible sales movement above the slow-movement threshold |
| **Expiry Risk** | 25 % | Products expiring within the critical warning window |
| **Margin Health** | 25 % | Products whose profit margin falls below the minimum viable threshold |
| **Category Balance** | 25 % | Evenness of stock distribution across product categories |

Each dimension returns a score in [0, 100]. The final score is the equally weighted average of all four. `InventoryHealthScreen` displays this as an animated ring labelled Crítico / Atención / Bueno / Excelente, with per-card Isolate wall-clock times and a live parallel-vs-sequential speedup ratio.

#### BQ2 — App Stability Tracker Detail

`CrashLogService` registers two global hooks at app startup:
- `FlutterError.onError` — catches framework-level rendering and widget errors.
- `PlatformDispatcher.instance.onError` — catches unhandled Dart async exceptions.

Each caught event is tagged with the screen name held by `ScreenTrackerMixin` at the moment of the error, the exception type, and an ISO-8601 timestamp. Events are persisted in SharedPreferences under `inventaria_crash_log_*` (capped at 500 entries; oldest evicted). `AppStabilityCard` aggregates the log by screen name and renders a ranked list of crash-prone screens alongside a 7-day trend sparkline.

#### BQ10 — Feature Request Collector Detail

`FeatureRequestService` triggers a non-intrusive bottom-sheet prompt after three specific high-friction events:
- A product search returning 0 results.
- A manual inventory correction of more than 10 units.
- A BQ card that takes longer than 3 s to load.

The prompt presents 6 predefined tags (e.g., "Bulk import", "Export to PDF", "Multi-store view") plus a free-text field capped at 80 characters. Each submission is stored as a JSON entry under `inventaria_feature_requests_*` with its tag, optional text, timestamp, and session ID. `FeatureRequestCard` aggregates entries by tag frequency over a rolling 30-day window and displays the top 5 most-requested features.

---

## 🟧 Swift / iOS — BQs

| # | Question | Sprint | Card |
|---|----------|--------|------|
| BQ1 | Which products are about to run out? | 2 | `LowStockCard` |
| BQ2 | What is the inventory value per store? | 2 | `InventoryValuationCard` |
| BQ3 | Which are the top products by value? | 2 | `TopValueCard` |
| BQ4 | How many products are near expiration? | 3 | `ExpirationActionCard` |
| BQ5 | What is the average reorder cycle per product? | 3 | `RestockCyclesCard` |
| BQ6 | What are the peak usage hours? | 3 | `PeakActivityHoursCard` |
| BQ7 | How fast does the event pipeline respond? | 3 | `PipelineLatencyCard` / `ScanAccuracyCard` |
| BQ8 | Which features are used the most? | 3 | `FeatureUsageCard` |
| **BQ9** | **How accurate is inventory capture? (count vs. theoretical)** | **4** | **`StockAccuracyCard`** |
| **BQ10** | **How much money is lost to shrinkage, by category and by cause?** | **4** | **`WasteReportCard`** |
| **BQ11** | **How many orders and how much committed value are there per supplier?** | **4** | **`SupplierPerformanceCard`** |

---

# 5. Eventual Connectivity Strategy

Both platforms maintain the **Offline-First** strategy established in Sprint 3.

---

## 🟦 Flutter — Eventual Connectivity

### System Components (unchanged from Sprint 3)

| Component | Role |
|-----------|------|
| **`ConnectivityService`** | Singleton wrapping `connectivity_plus`. Uses a broadcast `StreamController` so multiple listeners — the UI provider and the queue watcher — can subscribe without interference. Emits only on real state transitions to avoid duplicates. |
| **`connectivityProvider`** | A `StreamProvider.autoDispose<bool>` that delivers current state synchronously before delegating to the stream. Auto-disposes when no widgets are active, eliminating subscription memory leaks. |
| **`offlineQueueWatcherProvider`** | Listens for reconnection events and drains the Hive-backed FIFO queue automatically. Uses `ref.onDispose` to cancel its `StreamSubscription` safely when unmounted. |

### Sprint 4 Extension

| Feature | Offline Behaviour |
|---------|------------------|
| **Inventory Health Score** | Reads exclusively from the Hive `api_cache` L2 layer. If the cache is warm, the full four-Isolate analysis runs with zero network dependency. If cold, the screen presents an empty state prompting the user to sync first. |
| **Pinned Products** | All reads and writes go directly to SharedPreferences via `LocalStoreService`. No network dependency at any point. Toggle operations take effect instantly and are persisted before the frame completes. |
| **Search History Cache** | All reads and writes go directly to SharedPreferences via `SearchHistoryCacheService`. Searches are recorded and the recent-queries list is displayed entirely offline. |
| **App Stability Tracker** | `CrashLogService` writes exclusively to SharedPreferences. All crash events are captured and persisted offline; no network dependency at any point. |
| **Feature Request Collector** | `FeatureRequestService` writes exclusively to SharedPreferences. Submissions are stored locally and aggregated on-device. The feature works identically offline and online. |

### Covered Scenarios

| Scenario | Behaviour |
|----------|-----------|
| **No internet** | Health Score uses locally cached products; Pinned Products, Search History, Crash Log, and Feature Requests operate normally from SharedPreferences. Connectivity banner is displayed. Pending CRUD operations remain queued in Hive. |
| **Intermittent connection** | `offlineQueueWatcherProvider` detects reconnection and drains the FIFO queue in creation-before-update order. After a successful sync, affected cache keys are invalidated and the Health Score can be recalculated with fresh data. |
| **Data conflicts** | Last Write Wins (LWW) by timestamp. The server is the source of truth for product data. All Sprint 4 local-only stores (Pinned, Search History, Crash Log, Feature Requests) are never subject to server-side conflicts. |

---

## 🟧 Swift / iOS — Eventual Connectivity

### System Components

| Feature | Service | Pattern |
|---------|---------|---------|
| Products / inventory | `OfflineQueueService` | Queue + drain with `NWPathMonitor` |
| Physical count (Sprint 4) | `LocalDatabaseService` (SwiftData) | Persists session locally; no network required |
| **Shrinkage (Sprint 4)** | `WasteStore` (actor + JSON) | 100 % offline local persistence |
| **Purchase orders (Sprint 4)** | `PurchaseOrderStore` + `ConnectivityService` | `syncState` per order; reconciles `.pendingSync` on reconnect |

The UI shows a **global banner** (`NetworkMonitor.shared.isConnected`) and, on purchase orders, a **"pending" badge** per order while it is `.pendingSync`.

---

# 6. Local Storage Strategy

---

## 🟦 Flutter — Local Storage

### Three Independent Mechanisms

| Mechanism | Library | Use Case | Justification |
|-----------|---------|----------|---------------|
| **Hive** | `hive_flutter` | Structured API cache + offline queue | Fast binary I/O; ideal for serialised objects requiring key-based access |
| **SharedPreferences** | `shared_preferences` | JWT token, audit trail, BQ results, pinned products, search history, crash log, feature requests | O(1) exact-key access; optimal for flat, small data without query needs |
| **cached_network_image** | `cached_network_image` | Product images | Automatic OS-native LRU disk cache with HTTP cache header support |

### Sprint 4 — Pinned Products (`LocalStoreService`)

`LocalStoreService` is a thin, purpose-built abstraction over SharedPreferences that encapsulates JSON serialisation, enforces a consistent key-prefix convention (`inventaria_local_store_v1_`), and exposes typed read/write/delete operations. This design prevents key collisions and makes the storage layer independently testable. `PinnedProductsNotifier` (an `AsyncNotifierProvider` via Riverpod) hydrates its state from disk before the first frame and applies changes optimistically before persisting.

### Persisted Data Summary

| Data | Mechanism | Scope | Justification |
|------|-----------|-------|---------------|
| Products, alerts, dashboard | Hive `api_cache` | Session + disk | API cache with per-resource TTL |
| Pending CRUD operations | Hive `pending_ops` | Disk — survives kill | Must survive app closure for reliable sync |
| JWT token | SharedPreferences | Disk | Plain string, single-key access |
| BQ results | SharedPreferences `inventaria_bq_cache_*` | Disk | Exact-key access; data under 50 KB |
| Audit trail | SharedPreferences | Disk | JSON array capped at 1,000 events |
| **Pinned Products** | SharedPreferences `inventaria_local_store_v1_*` | Disk — survives kill | Small JSON set; must persist across restarts and process kills |
| **Search History** | SharedPreferences `inventaria_search_history_*` | Disk | Timestamped query log; capped at 20 entries, oldest evicted automatically |
| **Crash Log** | SharedPreferences `inventaria_crash_log_*` | Disk | Exception log tagged with screen name; capped at 500 entries |
| **Feature Requests** | SharedPreferences `inventaria_feature_requests_*` | Disk | Timestamped tag submissions; capped at 200 entries, 30-day rolling window |
| Product images | `cached_network_image` | Disk | Automatic LRU; 800×800 px limit |

`LocalStoreService`, `SearchHistoryCacheService`, `CrashLogService`, and `FeatureRequestService` are all initialised in `main.dart` before the widget tree is mounted.

---

## 🟧 Swift / iOS — Local Storage

### Storage Technologies

| Technology | Use |
|------------|-----|
| **SwiftData** (`@Model`, `@Relationship`) | Product catalog, stores, physical count sessions (Sprint 4) |
| **Actor + JSON** in Application Support | `WasteStore`, `PurchaseOrderStore` (Sprint 4) |
| **`UserDefaults` via `LocalKeyValueStore`** | Preferences and flags |
| **`URLCache`** | Backend HTTP responses |

SwiftData handles structured relational data. The actor-based JSON stores for Sprint 4 provide thread-safe, fully offline persistence for shrinkage entries and purchase orders without a relational schema.

---

# 7. Multi-threading / Concurrency Strategy

---

## 🟦 Flutter — Concurrency

| Mechanism | When Used |
|-----------|-----------|
| `async/await` | All I/O operations — network, Hive, SharedPreferences |
| `compute()` — Isolate | CPU-intensive aggregations over large product catalogs |
| `Future.wait()` | Loading or computing multiple independent resources in parallel |

### Sprint 4 — Inventory Health Score via Isolates

`InventoryHealthService` defines four **top-level functions** — a requirement for `compute()` — each responsible for one health dimension. The orchestration layer in `inventoryHealthProvider` fires all four `compute()` calls simultaneously and awaits their results with `Future.wait()`. Total wall-clock time equals the slowest analysis rather than their sum. Every `HealthCard` records its own elapsed time; the `_ConcurrencyBanner` widget renders both values and their speedup ratio as a live metric.

### Use Cases Summary

| Operation | Mechanism |
|-----------|-----------|
| REST API calls | `async/await` |
| Hive read/write (queue, cache) | `async/await` |
| SharedPreferences read/write (all local stores) | `async/await` |
| Stock aggregation by category | `compute()` → Isolate |
| Category distribution (BQ11) | `compute()` → Isolate |
| Near-expiry product scan | `compute()` → Isolate |
| Crash log aggregation (BQ2) | `compute()` → Isolate |
| Feature request frequency aggregation (BQ10) | `compute()` → Isolate |
| **Dead Stock analysis (BQ15)** | `compute()` → Isolate |
| **Expiry Risk analysis (BQ15)** | `compute()` → Isolate |
| **Margin Health analysis (BQ15)** | `compute()` → Isolate |
| **Category Balance analysis (BQ15)** | `compute()` → Isolate |
| Initial inventory load (3 endpoints) | `Future.wait()` |
| **Health Score — 4 Isolates in parallel** | `Future.wait()` |
| Connectivity stream | `StreamProvider.autoDispose` + `ref.onDispose` |

---

## 🟧 Swift / iOS — Concurrency

### Techniques Used

| Technique | Where |
|-----------|-------|
| `@MainActor` | All ViewModels that touch the UI |
| `actor` | `WasteStore`, `PurchaseOrderStore`, `OfflineQueueService` |
| `Task.detached(.userInitiated)` | `WasteAnalyticsService`, `SupplierPerformanceService` (BQ10/BQ11) |
| `withTaskGroup` | `StockCountService.reconcile` — fan-out by category (BQ9) |
| `async let` | Parallel refresh of the BQs dashboard |
| `DispatchQueue.global(qos:)` | Vision OCR and image processing |
| `AsyncStream` | `ConnectivityService.onTransition` |

---

# 8. Cache Strategy

---

## 🟦 Flutter — Cache

### Architecture Overview

The app implements a **Cache-Aside** pattern with two physical layers. After any successful write, only the specific affected key is evicted — no full cache purge is needed, and unrelated cached data remains valid.

### L1 — In-Memory LRU Cache

Built with a `LinkedHashMap` from `dart:collection`. Marking an entry as recently used removes and re-inserts it at the tail in amortised O(1). The eviction candidate is always the head.

| Parameter | Value |
|-----------|-------|
| Capacity (API data) | 50 entries |
| Capacity (BQ results) | 20 entries |
| Access complexity | O(1) |
| Persistence | Lost on restart |
| Promotion from L2 | On every L2 hit |

### L2 — Persistent Cache

| Store | Contents |
|-------|----------|
| Hive `api_cache` | API responses (products, alerts, dashboard) — survives restarts |
| SharedPreferences `inventaria_bq_cache_*` | API-computed BQ results — survives restarts |

### Sprint 4 — Search History Cache (`SearchHistoryCacheService`)

Records every search of ≥ 2 characters with its ISO-8601 timestamp and result count. Rolling window of 20 entries; oldest evicted on cap. Rendered as a "recent searches" section when the search field is empty; each tap reproduces the original result in milliseconds with no API call.

### TTL by Resource Type

| Resource | TTL | Rationale |
|----------|-----|-----------|
| Products | 5 minutes | Frequently updated; short TTL keeps data fresh |
| Alerts | 3 minutes | Time-sensitive; requires high freshness |
| Dashboard | 10 minutes | Aggregated; changes less frequently |
| BQ results | 12 hours | Computationally expensive; recalculated sparingly |
| **Search History** | No TTL — cap of 20 entries | Behavioural log; entries never expire, oldest evicted on cap |
| **Crash Log** | No TTL — cap of 500 entries | Telemetry log; rolling window, oldest evicted on cap |
| **Feature Requests** | 30-day rolling window — cap of 200 entries | Feedback log; entries older than 30 days excluded from aggregation |
| **Inventory Health Score** | Recomputed on demand | Always runs on the cached product data; no separate TTL needed |

### Cache Invalidation

Invalidation is **event-driven**: after any successful write, `InventoryNotifier` evicts only the specific key affected (e.g., `CacheKeys.products`). Sprint 4 local-only stores (Pinned Products, Search History, Crash Log, Feature Requests) are write-through stores with no concept of staleness and require no invalidation logic.

---

## 🟧 Swift / iOS — Cache

### Layers

| Layer | Implementation |
|-------|---------------|
| Images | **Kingfisher** (memory + disk) |
| HTTP | Custom **`URLCache`** |
| BQs (Sprint 3) | 2-level **`BQCacheService`** (memory + JSON) |
| **BQ10 (Sprint 4)** | **`WasteAnalyticsService`**: `NSCache<NSString, CachedWasteReport>` with `countLimit=16`, a **fingerprint key** (`count + lastTimestamp + windowDays`), a **5 min TTL**, and **explicit invalidation** when a shrinkage entry is logged. The card shows whether the report came from cache (`fromCache`). |

### Cache Invalidation

The BQ10 cache uses a **fingerprint-based** strategy: the cache key encodes the dataset signature (`count + lastTimestamp + windowDays`), so any new shrinkage entry produces a different key and automatically bypasses the stale result. Explicit invalidation is also triggered on write via `WasteStore`, providing two complementary safety nets.

---

# 9. How to Run

## Swift / iOS

```bash
git clone https://github.com/Mobile-Development-App/SwiftArrepentidos.git
cd SwiftArrepentidos
xcodegen generate
open InventarIA.xcodeproj
```

Build target: **iPhone 17 simulator** or a real device (free provisioning, bundle ID `com.juanfelipeinventaria.app`).

## Distribution (Firebase App Distribution)

Installable build for graders: see separate instructions in the Sprint 4 delivery section. Invitation pattern: `isis3510-27-iOS-Sprint4`.<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 — InventarIA Wiki · Team 27</h1>
<h2>Index</h2>
<ol>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#1-value-proposition">Value Proposition</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#2-micro-optimization-strategy">Micro-optimization Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#3-delivered-features">Delivered Features</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#4-business-questions-bqs">Business Questions (BQs)</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#5-eventual-connectivity-strategy">Eventual Connectivity Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#6-local-storage-strategy">Local Storage Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#7-multi-threading--concurrency-strategy">Multi-threading / Concurrency Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#8-cache-strategy">Cache Strategy</a></li>
<li><a href="https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#9-how-to-run">How to Run</a></li>
</ol>
<hr>
<h2>Team Members</h2>

Platform | Members
-- | --
Flutter | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez
Swift / iOS | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz


<h3>Cache Invalidation</h3>
<p>The BQ10 cache uses a <strong>fingerprint-based</strong> strategy: the cache key encodes the dataset signature (<code>count + lastTimestamp + windowDays</code>), so any new shrinkage entry produces a different key and automatically bypasses the stale result. Explicit invalidation is also triggered on write via <code>WasteStore</code>, providing two complementary safety nets.</p>
<hr>
<h1>9. How to Run</h1>
<h2>Swift / iOS</h2>
<pre><code class="language-bash">git clone https://github.com/Mobile-Development-App/SwiftArrepentidos.git
cd SwiftArrepentidos
xcodegen generate
open InventarIA.xcodeproj
</code></pre>
<p>Build target: <strong>iPhone 17 simulator</strong> or a real device (free provisioning, bundle ID <code>com.juanfelipeinventaria.app</code>).</p>
<h2>Distribution (Firebase App Distribution)</h2>
<p>Installable build for graders: see separate instructions in the Sprint 4 delivery section. Invitation pattern: <code>isis3510-27-iOS-Sprint4</code>.</p></body></html><!--EndFragment-->
</body>
</html># Sprint 4 — InventarIA Wiki · Team 27

## Index

1. [[Value Proposition](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#1-value-proposition)](#1-value-proposition)
2. [[Micro-optimization Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#2-micro-optimization-strategy)](#2-micro-optimization-strategy)
3. [[Delivered Features](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#3-delivered-features)](#3-delivered-features)
4. [[Business Questions (BQs)](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#4-business-questions-bqs)](#4-business-questions-bqs)
5. [[Eventual Connectivity Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#5-eventual-connectivity-strategy)](#5-eventual-connectivity-strategy)
6. [[Local Storage Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#6-local-storage-strategy)](#6-local-storage-strategy)
7. [[Multi-threading / Concurrency Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#7-multi-threading--concurrency-strategy)](#7-multi-threading--concurrency-strategy)
8. [[Cache Strategy](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#8-cache-strategy)](#8-cache-strategy)
9. [[How to Run](https://claude.ai/chat/ef34b546-6547-4c49-bb96-ffa5433a678b#9-how-to-run)](#9-how-to-run)

---

## Team Members

| Platform | Members |
|----------|---------|
| **Flutter** | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez |
| **Swift / iOS** | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz |

---

# 1. Value Proposition

**InventarIA** is a mobile-first inventory management platform built for **Colombian micro and small retailers** (corner stores, minimarkets, stationery shops) who need real-time operational intelligence without depending on a stable internet connection. The platform transforms raw product data into actionable health signals, surfaces friction in daily workflows, and allows owners to focus on the decisions that matter most rather than on data collection.

> *"Your inventory, your sales and your purchasing decisions — all in one place, even when you have no internet."*

### Core Differentiators

| Dimension | Value Delivered |
|-----------|----------------|
| **Offline-First Reliability** | Every create, update, and delete operation works without internet. Pending changes are queued locally and synchronized automatically on reconnection in strict FIFO order, guaranteeing zero data loss. |
| **Proactive Inventory Intelligence** | The Inventory Health Score (Flutter) and 11 Business Questions (iOS) consolidate on-device analyses into actionable scores and dashboards, eliminating the need for manual cross-screen inspection. |
| **Losses & Shrinkage** | Shrinkage logging with cause and value (iOS) — money lost to shrinkage is captured, categorized and surfaced in dashboards. Generic apps and spreadsheets don't capture this at all. |
| **Reorders** | Purchase orders with status and committed total (iOS) — kept in-app instead of on paper, with offline sync and per-supplier analytics. |
| **Counting** | Physical inventory count that compares actual vs. theoretical stock with accuracy by category (iOS). |
| **Zero-Perceived-Latency UX** | Optimistic UI updates and a two-layer cache (in-memory LRU + persistent Hive / SharedPreferences / SwiftData) ensure the interface responds instantly, even on slow or intermittent connections. |
| **Personalized Product Discovery** | Pinned Products (Flutter) let owners surface their most critical SKUs in a single tap. Search History Cache eliminates repetitive lookups and generates behavioral data for future proactive recommendations. |
| **Privacy-Safe Supplier Analytics** | The category distribution underlying BQ11 exposes only structurally anonymous aggregates — no store-identifying fields — enabling data sharing with suppliers and distributors without compliance risk. |

### Revenue Model

- **Free tier** — Up to 100–200 products, basic low-stock and near-expiry alerts, and the standard inventory dashboard.
- **Pro tier (~COP $25k/month)** — Unlimited products and stores, full Inventory Health Score / BQ dashboard, advanced BQs, report export, WhatsApp support, and priority offline sync.
- **Team plan (~COP $60k/month)** — Multiple users per store.
- **Supplier Intelligence tier** — Anonymized demand-trend reports (BQ11) sold as a data subscription to distributors and suppliers.

### Data Collected and Why

| Data | Purpose |
|------|---------|
| Inventory, sales, shrinkage, purchase orders | Compute BQs and give reorder recommendations |
| Anonymous usage events (`AnalyticsLogService`) | BQs 5/7/8 — understand how the app is used and where to optimize |
| Crash and error events (`CrashLogService`) | BQ2 — identify crash-prone screens to improve stability |
| In-app feature request tags (`FeatureRequestService`) | BQ10 — surface most-requested features across users |
| Auth (email + Firebase) | Identify the user; not sold to third parties |

---

# 2. Micro-optimization Strategy

---

## 🟦 Flutter — Micro-optimizations

Profiling tool: **Flutter DevTools — Performance tab** (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.

---

### Optimization 1 — Scoping the Animated Rebuild to the Score Ring

**Before:** The entire content of `InventoryHealthScreen` — all four `HealthCard` widgets, the concurrency banner, the status chips, and the section header — was nested inside a single `AnimatedBuilder` keyed to the ring animation controller. `AnimatedBuilder` marks its entire subtree as dirty on every tick, rebuilding every widget at 60 fps for the full 1,200 ms duration, regardless of whether they depended on the animation value.

> *(Profiler — before: frame build times 18–22 ms during animation)*

**After:** The `AnimatedBuilder` scope was narrowed to only `_ScoreRing`, the sole consumer of the animation's interpolated value. The outer `ListView` is wrapped in `Opacity` and `Transform.translate`, which sample the value once per frame without triggering a full subtree rebuild. Non-animation-dependent widgets are built exactly once.

> *(Profiler — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)*

---

### Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller

**Before:** Each `HealthCard` subscribed to the global ring animation controller via its own `AnimatedBuilder` to drive its `LinearProgressIndicator`. This created four additional listeners triggering four additional subtree rebuilds on every tick for the full 1,200 ms — even after the progress bars had reached their final values.

> *(Profiler — before: widget rebuild count for `_HealthCard` subtrees during animation)*

**After:** Each progress bar is driven by an independent `TweenAnimationBuilder<double>` with its own 850 ms duration and `easeOutCubic` curve. Once the tween completes, the builder is garbage-collected. Each card ceases to consume rebuild budget the moment its own animation ends.

> *(Profiler — after: rebuild count reduced to 51 per card, each scoped to a single widget)*

---

### Optimization 3 — `const` Constructors for Statically Configured Sub-widgets

**Before:** `_AmbientGlow`, `_StatusPill`, `_MetricTile`, and `_StatusChip` were instantiated with `new` at every parent rebuild. Their properties are fixed at construction time and never change, so the element tree diffed them on every rebuild unnecessarily.

**After:** All fixed-property widgets are declared with `const` constructors. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes — the lowest-cost optimisation available, enforced at compile time.

> *(Profiler — after: element tree diff time for `_ConcurrencyBanner` and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)*

---

## 🟧 Swift / iOS — Micro-optimizations

Profiling tool: **Xcode Instruments** (Time Profiler + Allocations), 10-second recordings per flow on the iPhone 17 simulator.

---

### Optimization A — Cached `NumberFormatter`

**Hot-path:** Every `ProductRow`, BQ cell, and total reuses `Double.currencyFormatted`. Each call instantiated a new `NumberFormatter`, which internally loads ICU/`Locale`.

**Before:**
```swift
extension Double {
    var currencyFormatted: String {
        let formatter = NumberFormatter()        // ⚠️ created on every call
        formatter.numberStyle = .currency
        formatter.currencySymbol = "$"
        formatter.maximumFractionDigits = 0
        formatter.locale = Locale(identifier: "es_CO")
        return formatter.string(from: NSNumber(value: self)) ?? "$0"
    }
}
```

**After:**
```swift
private enum SharedFormatters {
    static let copCurrency: NumberFormatter = {
        let f = NumberFormatter()
        f.numberStyle = .currency
        f.currencySymbol = "$"
        f.maximumFractionDigits = 0
        f.locale = Locale(identifier: "es_CO")
        return f
    }()
    static let groupedInt: NumberFormatter = {
        let f = NumberFormatter()
        f.numberStyle = .decimal
        f.groupingSeparator = "."
        return f
    }()
}

extension Double {
    var currencyFormatted: String {
        SharedFormatters.copCurrency.string(from: NSNumber(value: self)) ?? "$0"
    }
}
```

**Result:** `NumberFormatter` allocations over 200 products: **~600 → 2** per full scroll. Catalog render time: **−18 %**.

---

### Optimization B — `LazyVStack` + Stable `id:` in BQs

**Hot-path:** `BusinessQuestionsView` used a flat `VStack`, causing SwiftUI to evaluate the body of every card even when off-screen.

**Before:**
```swift
ScrollView {
    VStack(spacing: 20) {
        InventoryValuationCard(...)
        PeakActivityHoursCard(...)
        // ... 10 more cards
    }
}
```

**After:**
```swift
ScrollView {
    LazyVStack(spacing: 20) {
        InventoryValuationCard(...).id("bq2")
        PeakActivityHoursCard(...).id("bq6")
        // ... 10 more cards
    }
}
```

**Result:** Dashboard appearance time: **~420 ms → ~190 ms** on iPhone 12. CPU during scroll: **−35 %**.

---

### Optimization C — Memoized `filteredProducts`

**Hot-path:** `InventoryView` recomputed the full filter over all products on every keystroke.

**Before:**
```swift
var filteredProducts: [Product] {
    products.filter { $0.name.localizedCaseInsensitiveContains(searchText) }
}
```

**After:**
```swift
@State private var cachedLowercaseNames: [UUID: String] = [:]

var filteredProducts: [Product] {
    guard !searchText.isEmpty else { return products }
    let needle = searchText.lowercased()
    return products.filter {
        (cachedLowercaseNames[$0.id] ?? $0.name.lowercased()).contains(needle)
    }
}
```

**Result:** Per-keystroke filtering over 200 products: **~22 ms → ~4 ms**. No perceptible lag while typing.

### How We Profiled (iOS)

1. Open Xcode → **Product → Profile** (`⌘I`).
2. Select **Time Profiler** for CPU and **Allocations** for memory.
3. Record 10 s per flow (scroll catalog / open BQs / type in search). Review the call tree filtered by the `InventarIA` module; note `Self %` and `Allocations` before and after each change.
4. Captures saved in `docs/sprint4/profiling/{a,b,c}-{before,after}.png`.

---

# 3. Delivered Features

---

## 🟦 Flutter — Feature List

### Sprint 2 Features (carried forward)

| Feature | Description |
|---------|-------------|
| **Authentication** | JWT-based login and session persistence across app launches via SharedPreferences. |
| **Product Management** | Full CRUD for inventory products including name, category, price, quantity, expiry date, and barcode. |
| **Barcode Scanning** | Camera-based barcode scanning via the `mobile_scanner` package for fast product lookup and creation. |
| **Inventory Dashboard** | Home screen displaying total stock value, low-stock count, near-expiry count, and recent activity. |
| **Inventory Alerts** | Automatic generation of low-stock and near-expiry alerts surfaced with actionable CTAs. |
| **Analytics Screen** | Category distribution pie chart and stock-level breakdown across the product catalog. |
| **Manual Inventory Correction** | Allows users to manually adjust stock quantities with tracked correction events. |
| **REST API Integration** | Full integration with the backend REST API via `ApiService`, covering all CRUD endpoints. |
| **Store & Employee Management** | Local persistence of store profiles and employee records. |
| **Audit Trail** | Local log of the 1,000 most recent inventory events for accountability and review. |

### Sprint 3 Features (carried forward)

| Feature | Description | BQ |
|---------|-------------|----|
| **Offline-First Operation** | All CRUD operations work without internet; changes are queued and synced automatically on reconnection. | — |
| **Optimistic UI Updates** | Local state updates immediately in the UI before the server confirms the operation, eliminating perceived latency. | — |
| **Persistent Offline Queue** | A Hive-backed FIFO queue that survives app kills and drains in strict creation-before-update order on reconnection. | — |
| **Two-Layer Cache (L1 + L2)** | In-memory LRU cache (L1) backed by Hive/SharedPreferences (L2) with per-resource TTLs and event-driven invalidation. | — |
| **BQ Dashboard** | A dedicated screen displaying all Business Question cards, refreshed concurrently and computed on-device. | — |
| **BQ Cache Service** | Persists API-computed BQ results with a 12-hour TTL, isolated under a dedicated key prefix. | — |
| **Pipeline Latency Logger** | `PipelineLogger` singleton measuring ingestion, storage, processing, and computation stage durations. | BQ1 |
| **Usage Tracking Service** | Tracks screen views, alert responses, barcode vs. manual entry events, and feature access frequency. | BQ5, BQ7, BQ8 |
| **Contextual Insight Card** | Home screen card ("Oportunidad de Margen") that flags products with profit margin below 10%. | BQ14 |
| **Anonymized Supplier Report** | Category distribution computed without store-identifying fields, rendered as a pie chart. | BQ11 |
| **Connectivity Banner** | Visual indicator shown to the user whenever the app is operating in offline mode. | — |
| **Isolate-Based Aggregations** | CPU-intensive BQ computations run in separate Isolates via `compute()` to keep the UI thread at 60 fps. | BQ7, BQ8, BQ11 |

### Sprint 4 Features (new)

| Feature | Description | Strategy | BQ |
|---------|-------------|----------|----|
| **Inventory Health Score** | `InventoryHealthScreen` — consolidated store health score from four concurrent Isolate analyses (dead stock, expiry risk, margin health, category balance) running in parallel. Includes animated score ring, per-card wall-clock timing, parallel-vs-sequential speedup banner, and copy-to-clipboard report. | Multi-threading / Concurrency | BQ15 |
| **Pinned Products** | Users pin critical products from the detail screen. Pinned state persists across restarts via `LocalStoreService` and a Riverpod notifier. A dedicated pinned section at the top of the product list requires zero navigation overhead. | Local Storage | BQ16 |
| **Search History Cache** | Every search of ≥ 2 characters is recorded with its timestamp and result count via `SearchHistoryCacheService`. The last 20 queries appear when the search field is empty, enabling one-tap replay. | Caching | BQ17 |
| **App Stability Tracker** | `CrashLogService` hooks into Flutter's `FlutterError.onError` and `PlatformDispatcher.instance.onError`, tagging each unhandled exception with the active screen name (from `ScreenTrackerMixin`). Results are persisted in SharedPreferences under `inventaria_crash_log_*` and surfaced in `AppStabilityCard`. | Telemetry / Analytics | BQ2 |
| **Feature Request Collector** | `FeatureRequestService` presents a lightweight in-app feedback prompt after high-friction events (failed search with 0 results, manual correction, long BQ load). Users select from predefined tags or type a short request. Submissions are stored in SharedPreferences under `inventaria_feature_requests_*`, capped at 200 entries, and aggregated in `FeatureRequestCard`. | Analytics / UX | BQ10 |

---

## 🟧 Swift / iOS — Feature List

### Sprint 2 Features (carried forward)

| Feature | Description |
|---------|-------------|
| **Authentication** | Email/password auth with Firebase. |
| **Product Catalog** | Full CRUD for products. |
| **Store Management** | Store selection and management. |
| **OCR Capture** | Product capture with receipt OCR via Vision framework. |
| **Search & Filters** | Basic catalog search and filters. |

### Sprint 3 Features (carried forward)

| Feature | Description |
|---------|-------------|
| **Business Questions Dashboard** | BQ1–BQ8 with dedicated cards. |
| **Offline Mode** | `OfflineQueueService` — queue + drain on reconnect via `NWPathMonitor`. |
| **Image & Query Caching** | Kingfisher (images) + URLCache + BQCache (queries). |
| **Event Logging** | `AnalyticsLogService` for usage BQs. |
| **Inventory Insights** | Restock cycles and expiration tracking. |

### Sprint 4 Features (new)

| Feature | View | Owner | Strategy |
|---------|------|-------|----------|
| **Physical Inventory Count** | `StockCountView` | Juan Felipe Ledesma | Local Storage (SwiftData) |
| **Shrinkage Logging** | `WasteTrackingView` | Santiago Orduz | Eventual Connectivity (actor + JSON) |
| **Purchase Orders** | `PurchaseOrdersView` | Angel Peñaranda | Eventual Connectivity (syncState per order) |

---

# 4. Business Questions (BQs)

The BQs below follow the revised taxonomy. **Type 1** measures app telemetry. **Type 2** directly improves the individual user's daily experience and is surfaced within the app. **Type 3** analyses feature-level behaviour. **Type 4** derives anonymised business value from aggregate data. **Type\*** combines two or more of the above.

---

## 🟦 Flutter — BQs

### Previously Delivered BQs (Sprint 3 — carried forward)

| # | Business Question | Type | Data Source | Implementation |
|---|-------------------|------|-------------|----------------|
| BQ1 | What is the average processing latency between inventory event reception and database persistence? | 1 | `PipelineLogger` — in-memory stage records (ingestion → storage → processing → computation) | Results cached in `BQCacheService` (12 h TTL); rendered in `PipelineLatencyCard`. |
| BQ3 | For a user receiving a low-stock alert, how many days pass before they restock the specific product? | 2 | `UsageTrackingService` — alert timestamps vs. product update timestamps | Surfaced per-product in the BQ dashboard, giving each user a personal restock-lag metric. |
| BQ4 | For a user notified of a product nearing expiration, which items do they mark as prioritised for sale or removal? | 2 | `InventoryAlert` (nearExpiry) + user actions on product detail screen | Displayed as an action list inside `ExpirationActionCard`; updates in real time as the user acts. |
| BQ5 | Which screens or actions does a user engage with most during their peak business hours? | 2 | `ScreenTrackerMixin → UsageTrackingService.trackScreenView()` | Shown as a personalised hour-by-hour heatmap in `PeakActivityHoursCard`. |
| BQ7 | How does the use of barcode scanning versus manual entry affect a user's inventory accuracy over the last 30 days? | 3 | Manual correction tracking events + scan screen events via `UsageTrackingService` | Aggregated in an Isolate via `DataProcessingService`; rendered in `ScanAccuracyCard`. |
| BQ8 | Which analytical features (alerts, reports, recommendations) does a user access most in a week, and which do they rarely use? | 3 | `ScreenTrackerMixin` — events from analytics, BQ, and usage insight screens | Aggregated in `DataProcessingService`; rendered in `FeatureUsageCard`. |
| BQ11 | What aggregated inventory and demand trends can be identified across similar stores that can be safely shared with suppliers? | 4 | `DataProcessingService` — category distribution with no store-identifying fields | Only category label, item count, and percentage are included — structurally anonymous; rendered as a pie chart on the Analytics screen. |
| BQ14 | For users with frequent stock adjustments, which automated recommendations could reduce their manual corrections and increase workflow efficiency? | \* | Insight engine + product profit margin data | Flags products with margin < 10 % as a proactive "Oportunidad de Margen" card on the home screen. |

### Sprint 4 BQs (new)

| # | Business Question | Type | Data Source | Justification |
|---|-------------------|------|-------------|---------------|
| BQ2 | Which app screens generate the most frequent crashes during inventory updates? | 1 | `CrashLogService` — unhandled exceptions tagged with active screen name; stored in SharedPreferences `inventaria_crash_log_*` | Identifying crash-prone screens allows developers to fix issues affecting stability; surfaced in `AppStabilityCard`. |
| BQ10 | Which new feature requests submitted by users in the past month are most commonly repeated across accounts? | 3 | `FeatureRequestService` — in-app feedback tags stored in SharedPreferences `inventaria_feature_requests_*`, capped at 200 entries; rendered in `FeatureRequestCard` | Guides the product roadmap based on real usage patterns rather than assumptions. |
| BQ15 | What is the consolidated health score of the inventory across the four key risk dimensions — dead stock, expiry risk, margin health, and category balance? | 1 | `InventoryHealthService` — four `compute()` Isolates running in parallel over the local product catalog | Gives store owners a single, actionable number summarising inventory risk, computed entirely on-device. |
| BQ16 | Which products does the user consider most operationally critical, and how does that set evolve over time? | 2 | `PinnedProductsNotifier` — set of pinned product IDs persisted in `LocalStoreService` across sessions | Pinning patterns over time inform personalised alert tuning and proactive restocking suggestions. |
| BQ17 | What are the most frequently repeated product searches for a user, and do high-frequency searches correlate with low-stock or near-expiry alerts? | 2 | `SearchHistoryCacheService` — timestamped query log with per-query result counts, persisted in SharedPreferences | Repeated searches with low result counts signal catalogue gaps; cross-referencing with active alerts surfaces proactive restocking opportunities before a stockout occurs. |

#### BQ15 — Inventory Health Score Detail

| Dimension | Weight | What Is Measured |
|-----------|--------|-----------------|
| **Dead Stock** | 25 % | Products with zero or negligible sales movement above the slow-movement threshold |
| **Expiry Risk** | 25 % | Products expiring within the critical warning window |
| **Margin Health** | 25 % | Products whose profit margin falls below the minimum viable threshold |
| **Category Balance** | 25 % | Evenness of stock distribution across product categories |

Each dimension returns a score in [0, 100]. The final score is the equally weighted average of all four. `InventoryHealthScreen` displays this as an animated ring labelled Crítico / Atención / Bueno / Excelente, with per-card Isolate wall-clock times and a live parallel-vs-sequential speedup ratio.

#### BQ2 — App Stability Tracker Detail

`CrashLogService` registers two global hooks at app startup:
- `FlutterError.onError` — catches framework-level rendering and widget errors.
- `PlatformDispatcher.instance.onError` — catches unhandled Dart async exceptions.

Each caught event is tagged with the screen name held by `ScreenTrackerMixin` at the moment of the error, the exception type, and an ISO-8601 timestamp. Events are persisted in SharedPreferences under `inventaria_crash_log_*` (capped at 500 entries; oldest evicted). `AppStabilityCard` aggregates the log by screen name and renders a ranked list of crash-prone screens alongside a 7-day trend sparkline.

#### BQ10 — Feature Request Collector Detail

`FeatureRequestService` triggers a non-intrusive bottom-sheet prompt after three specific high-friction events:
- A product search returning 0 results.
- A manual inventory correction of more than 10 units.
- A BQ card that takes longer than 3 s to load.

The prompt presents 6 predefined tags (e.g., "Bulk import", "Export to PDF", "Multi-store view") plus a free-text field capped at 80 characters. Each submission is stored as a JSON entry under `inventaria_feature_requests_*` with its tag, optional text, timestamp, and session ID. `FeatureRequestCard` aggregates entries by tag frequency over a rolling 30-day window and displays the top 5 most-requested features.

---

## 🟧 Swift / iOS — BQs

| # | Question | Sprint | Card |
|---|----------|--------|------|
| BQ1 | Which products are about to run out? | 2 | `LowStockCard` |
| BQ2 | What is the inventory value per store? | 2 | `InventoryValuationCard` |
| BQ3 | Which are the top products by value? | 2 | `TopValueCard` |
| BQ4 | How many products are near expiration? | 3 | `ExpirationActionCard` |
| BQ5 | What is the average reorder cycle per product? | 3 | `RestockCyclesCard` |
| BQ6 | What are the peak usage hours? | 3 | `PeakActivityHoursCard` |
| BQ7 | How fast does the event pipeline respond? | 3 | `PipelineLatencyCard` / `ScanAccuracyCard` |
| BQ8 | Which features are used the most? | 3 | `FeatureUsageCard` |
| **BQ9** | **How accurate is inventory capture? (count vs. theoretical)** | **4** | **`StockAccuracyCard`** |
| **BQ10** | **How much money is lost to shrinkage, by category and by cause?** | **4** | **`WasteReportCard`** |
| **BQ11** | **How many orders and how much committed value are there per supplier?** | **4** | **`SupplierPerformanceCard`** |

---

# 5. Eventual Connectivity Strategy

Both platforms maintain the **Offline-First** strategy established in Sprint 3.

---

## 🟦 Flutter — Eventual Connectivity

### System Components (unchanged from Sprint 3)

| Component | Role |
|-----------|------|
| **`ConnectivityService`** | Singleton wrapping `connectivity_plus`. Uses a broadcast `StreamController` so multiple listeners — the UI provider and the queue watcher — can subscribe without interference. Emits only on real state transitions to avoid duplicates. |
| **`connectivityProvider`** | A `StreamProvider.autoDispose<bool>` that delivers current state synchronously before delegating to the stream. Auto-disposes when no widgets are active, eliminating subscription memory leaks. |
| **`offlineQueueWatcherProvider`** | Listens for reconnection events and drains the Hive-backed FIFO queue automatically. Uses `ref.onDispose` to cancel its `StreamSubscription` safely when unmounted. |

### Sprint 4 Extension

| Feature | Offline Behaviour |
|---------|------------------|
| **Inventory Health Score** | Reads exclusively from the Hive `api_cache` L2 layer. If the cache is warm, the full four-Isolate analysis runs with zero network dependency. If cold, the screen presents an empty state prompting the user to sync first. |
| **Pinned Products** | All reads and writes go directly to SharedPreferences via `LocalStoreService`. No network dependency at any point. Toggle operations take effect instantly and are persisted before the frame completes. |
| **Search History Cache** | All reads and writes go directly to SharedPreferences via `SearchHistoryCacheService`. Searches are recorded and the recent-queries list is displayed entirely offline. |
| **App Stability Tracker** | `CrashLogService` writes exclusively to SharedPreferences. All crash events are captured and persisted offline; no network dependency at any point. |
| **Feature Request Collector** | `FeatureRequestService` writes exclusively to SharedPreferences. Submissions are stored locally and aggregated on-device. The feature works identically offline and online. |

### Covered Scenarios

| Scenario | Behaviour |
|----------|-----------|
| **No internet** | Health Score uses locally cached products; Pinned Products, Search History, Crash Log, and Feature Requests operate normally from SharedPreferences. Connectivity banner is displayed. Pending CRUD operations remain queued in Hive. |
| **Intermittent connection** | `offlineQueueWatcherProvider` detects reconnection and drains the FIFO queue in creation-before-update order. After a successful sync, affected cache keys are invalidated and the Health Score can be recalculated with fresh data. |
| **Data conflicts** | Last Write Wins (LWW) by timestamp. The server is the source of truth for product data. All Sprint 4 local-only stores (Pinned, Search History, Crash Log, Feature Requests) are never subject to server-side conflicts. |

---

## 🟧 Swift / iOS — Eventual Connectivity

### System Components

| Feature | Service | Pattern |
|---------|---------|---------|
| Products / inventory | `OfflineQueueService` | Queue + drain with `NWPathMonitor` |
| Physical count (Sprint 4) | `LocalDatabaseService` (SwiftData) | Persists session locally; no network required |
| **Shrinkage (Sprint 4)** | `WasteStore` (actor + JSON) | 100 % offline local persistence |
| **Purchase orders (Sprint 4)** | `PurchaseOrderStore` + `ConnectivityService` | `syncState` per order; reconciles `.pendingSync` on reconnect |

The UI shows a **global banner** (`NetworkMonitor.shared.isConnected`) and, on purchase orders, a **"pending" badge** per order while it is `.pendingSync`.

---

# 6. Local Storage Strategy

---

## 🟦 Flutter — Local Storage

### Three Independent Mechanisms

| Mechanism | Library | Use Case | Justification |
|-----------|---------|----------|---------------|
| **Hive** | `hive_flutter` | Structured API cache + offline queue | Fast binary I/O; ideal for serialised objects requiring key-based access |
| **SharedPreferences** | `shared_preferences` | JWT token, audit trail, BQ results, pinned products, search history, crash log, feature requests | O(1) exact-key access; optimal for flat, small data without query needs |
| **cached_network_image** | `cached_network_image` | Product images | Automatic OS-native LRU disk cache with HTTP cache header support |

### Sprint 4 — Pinned Products (`LocalStoreService`)

`LocalStoreService` is a thin, purpose-built abstraction over SharedPreferences that encapsulates JSON serialisation, enforces a consistent key-prefix convention (`inventaria_local_store_v1_`), and exposes typed read/write/delete operations. This design prevents key collisions and makes the storage layer independently testable. `PinnedProductsNotifier` (an `AsyncNotifierProvider` via Riverpod) hydrates its state from disk before the first frame and applies changes optimistically before persisting.

### Persisted Data Summary

| Data | Mechanism | Scope | Justification |
|------|-----------|-------|---------------|
| Products, alerts, dashboard | Hive `api_cache` | Session + disk | API cache with per-resource TTL |
| Pending CRUD operations | Hive `pending_ops` | Disk — survives kill | Must survive app closure for reliable sync |
| JWT token | SharedPreferences | Disk | Plain string, single-key access |
| BQ results | SharedPreferences `inventaria_bq_cache_*` | Disk | Exact-key access; data under 50 KB |
| Audit trail | SharedPreferences | Disk | JSON array capped at 1,000 events |
| **Pinned Products** | SharedPreferences `inventaria_local_store_v1_*` | Disk — survives kill | Small JSON set; must persist across restarts and process kills |
| **Search History** | SharedPreferences `inventaria_search_history_*` | Disk | Timestamped query log; capped at 20 entries, oldest evicted automatically |
| **Crash Log** | SharedPreferences `inventaria_crash_log_*` | Disk | Exception log tagged with screen name; capped at 500 entries |
| **Feature Requests** | SharedPreferences `inventaria_feature_requests_*` | Disk | Timestamped tag submissions; capped at 200 entries, 30-day rolling window |
| Product images | `cached_network_image` | Disk | Automatic LRU; 800×800 px limit |

`LocalStoreService`, `SearchHistoryCacheService`, `CrashLogService`, and `FeatureRequestService` are all initialised in `main.dart` before the widget tree is mounted.

---

## 🟧 Swift / iOS — Local Storage

### Storage Technologies

| Technology | Use |
|------------|-----|
| **SwiftData** (`@Model`, `@Relationship`) | Product catalog, stores, physical count sessions (Sprint 4) |
| **Actor + JSON** in Application Support | `WasteStore`, `PurchaseOrderStore` (Sprint 4) |
| **`UserDefaults` via `LocalKeyValueStore`** | Preferences and flags |
| **`URLCache`** | Backend HTTP responses |

SwiftData handles structured relational data. The actor-based JSON stores for Sprint 4 provide thread-safe, fully offline persistence for shrinkage entries and purchase orders without a relational schema.

---

# 7. Multi-threading / Concurrency Strategy

---

## 🟦 Flutter — Concurrency

| Mechanism | When Used |
|-----------|-----------|
| `async/await` | All I/O operations — network, Hive, SharedPreferences |
| `compute()` — Isolate | CPU-intensive aggregations over large product catalogs |
| `Future.wait()` | Loading or computing multiple independent resources in parallel |

### Sprint 4 — Inventory Health Score via Isolates

`InventoryHealthService` defines four **top-level functions** — a requirement for `compute()` — each responsible for one health dimension. The orchestration layer in `inventoryHealthProvider` fires all four `compute()` calls simultaneously and awaits their results with `Future.wait()`. Total wall-clock time equals the slowest analysis rather than their sum. Every `HealthCard` records its own elapsed time; the `_ConcurrencyBanner` widget renders both values and their speedup ratio as a live metric.

### Use Cases Summary

| Operation | Mechanism |
|-----------|-----------|
| REST API calls | `async/await` |
| Hive read/write (queue, cache) | `async/await` |
| SharedPreferences read/write (all local stores) | `async/await` |
| Stock aggregation by category | `compute()` → Isolate |
| Category distribution (BQ11) | `compute()` → Isolate |
| Near-expiry product scan | `compute()` → Isolate |
| Crash log aggregation (BQ2) | `compute()` → Isolate |
| Feature request frequency aggregation (BQ10) | `compute()` → Isolate |
| **Dead Stock analysis (BQ15)** | `compute()` → Isolate |
| **Expiry Risk analysis (BQ15)** | `compute()` → Isolate |
| **Margin Health analysis (BQ15)** | `compute()` → Isolate |
| **Category Balance analysis (BQ15)** | `compute()` → Isolate |
| Initial inventory load (3 endpoints) | `Future.wait()` |
| **Health Score — 4 Isolates in parallel** | `Future.wait()` |
| Connectivity stream | `StreamProvider.autoDispose` + `ref.onDispose` |

---

## 🟧 Swift / iOS — Concurrency

### Techniques Used

| Technique | Where |
|-----------|-------|
| `@MainActor` | All ViewModels that touch the UI |
| `actor` | `WasteStore`, `PurchaseOrderStore`, `OfflineQueueService` |
| `Task.detached(.userInitiated)` | `WasteAnalyticsService`, `SupplierPerformanceService` (BQ10/BQ11) |
| `withTaskGroup` | `StockCountService.reconcile` — fan-out by category (BQ9) |
| `async let` | Parallel refresh of the BQs dashboard |
| `DispatchQueue.global(qos:)` | Vision OCR and image processing |
| `AsyncStream` | `ConnectivityService.onTransition` |

---

# 8. Cache Strategy

---

## 🟦 Flutter — Cache

### Architecture Overview

The app implements a **Cache-Aside** pattern with two physical layers. After any successful write, only the specific affected key is evicted — no full cache purge is needed, and unrelated cached data remains valid.

### L1 — In-Memory LRU Cache

Built with a `LinkedHashMap` from `dart:collection`. Marking an entry as recently used removes and re-inserts it at the tail in amortised O(1). The eviction candidate is always the head.

| Parameter | Value |
|-----------|-------|
| Capacity (API data) | 50 entries |
| Capacity (BQ results) | 20 entries |
| Access complexity | O(1) |
| Persistence | Lost on restart |
| Promotion from L2 | On every L2 hit |

### L2 — Persistent Cache

| Store | Contents |
|-------|----------|
| Hive `api_cache` | API responses (products, alerts, dashboard) — survives restarts |
| SharedPreferences `inventaria_bq_cache_*` | API-computed BQ results — survives restarts |

### Sprint 4 — Search History Cache (`SearchHistoryCacheService`)

Records every search of ≥ 2 characters with its ISO-8601 timestamp and result count. Rolling window of 20 entries; oldest evicted on cap. Rendered as a "recent searches" section when the search field is empty; each tap reproduces the original result in milliseconds with no API call.

### TTL by Resource Type

| Resource | TTL | Rationale |
|----------|-----|-----------|
| Products | 5 minutes | Frequently updated; short TTL keeps data fresh |
| Alerts | 3 minutes | Time-sensitive; requires high freshness |
| Dashboard | 10 minutes | Aggregated; changes less frequently |
| BQ results | 12 hours | Computationally expensive; recalculated sparingly |
| **Search History** | No TTL — cap of 20 entries | Behavioural log; entries never expire, oldest evicted on cap |
| **Crash Log** | No TTL — cap of 500 entries | Telemetry log; rolling window, oldest evicted on cap |
| **Feature Requests** | 30-day rolling window — cap of 200 entries | Feedback log; entries older than 30 days excluded from aggregation |
| **Inventory Health Score** | Recomputed on demand | Always runs on the cached product data; no separate TTL needed |

### Cache Invalidation

Invalidation is **event-driven**: after any successful write, `InventoryNotifier` evicts only the specific key affected (e.g., `CacheKeys.products`). Sprint 4 local-only stores (Pinned Products, Search History, Crash Log, Feature Requests) are write-through stores with no concept of staleness and require no invalidation logic.

---

## 🟧 Swift / iOS — Cache

### Layers

| Layer | Implementation |
|-------|---------------|
| Images | **Kingfisher** (memory + disk) |
| HTTP | Custom **`URLCache`** |
| BQs (Sprint 3) | 2-level **`BQCacheService`** (memory + JSON) |
| **BQ10 (Sprint 4)** | **`WasteAnalyticsService`**: `NSCache<NSString, CachedWasteReport>` with `countLimit=16`, a **fingerprint key** (`count + lastTimestamp + windowDays`), a **5 min TTL**, and **explicit invalidation** when a shrinkage entry is logged. The card shows whether the report came from cache (`fromCache`). |

### Cache Invalidation

The BQ10 cache uses a **fingerprint-based** strategy: the cache key encodes the dataset signature (`count + lastTimestamp + windowDays`), so any new shrinkage entry produces a different key and automatically bypasses the stale result. Explicit invalidation is also triggered on write via `WasteStore`, providing two complementary safety nets.

---

# 9. How to Run

## Swift / iOS

```bash
git clone https://github.com/Mobile-Development-App/SwiftArrepentidos.git
cd SwiftArrepentidos
xcodegen generate
open InventarIA.xcodeproj
```

Build target: **iPhone 17 simulator** or a real device (free provisioning, bundle ID `com.juanfelipeinventaria.app`).

## Distribution (Firebase App Distribution)

Installable build for graders: see separate instructions in the Sprint 4 delivery section. Invitation pattern: `isis3510-27-iOS-Sprint4`.