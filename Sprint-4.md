<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 — InventarIA Wiki · Team 27</h1>
<h2>Team Members</h2>

Platform | Members
-- | --
Flutter | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven S<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 — InventarIA Wiki · Team 27</h1>
<h2>Team Members</h2>

Platform | Members
-- | --
Flutter | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez
Swift / iOS | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz


<h3>Cache Invalidation</h3>
<p>The BQ10 cache uses a <strong>fingerprint-based invalidation</strong> strategy: the cache key encodes the dataset signature (<code>count + lastTimestamp + windowDays</code>), so any new shrinkage entry produces a different key and automatically bypasses the stale result. Explicit invalidation is also triggered on write via <code>WasteStore</code>, giving two complementary safety nets. The <code>fromCache</code> flag exposed in <code>WasteReportCard</code> makes cache behavior transparent to developers during testing.</p>
<hr>
<h1>8. Micro-optimization Strategy</h1>
<hr>
<h2>🟦 Flutter — Micro-optimizations</h2>
<p>Profiling tool: <strong>Flutter DevTools — Performance tab</strong> (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.</p>
<hr>
<h3>Optimization 1 — Scoping the Animated Rebuild to the Score Ring</h3>
<p><strong>Before:</strong> The entire content of <code>InventoryHealthScreen</code> — including all four <code>HealthCard</code> widgets, the concurrency banner, the status chips, and the section header — was nested inside a single <code>AnimatedBuilder</code> keyed to the ring animation controller. Because <code>AnimatedBuilder</code> marks its entire subtree as dirty on every tick, the framework rebuilt all of those widgets at 60 fps for the full 1,200 ms duration of the animation, regardless of whether they depended on the animation value at all.</p>
<blockquote>
<p><em>(Profiler — before: frame build times 18–22 ms during animation)</em></p>
</blockquote>
<p><strong>After:</strong> The <code>AnimatedBuilder</code> scope was narrowed to only the <code>_ScoreRing</code> widget, which is the sole consumer of the animation's interpolated value. The outer <code>ListView</code> is wrapped in a simple <code>Opacity</code> and <code>Transform.translate</code> that sample the animation value once per frame without triggering a full subtree rebuild. Child widgets that do not depend on the animation — the cards, the banner, the chips — are built exactly once and remain stable for the lifetime of the screen.</p>
<blockquote>
<p><em>(Profiler — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)</em></p>
</blockquote>
<hr>
<h3>Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller</h3>
<p><strong>Before:</strong> Each <code>HealthCard</code> subscribed to the global ring animation controller via its own <code>AnimatedBuilder</code> to drive the <code>LinearProgressIndicator</code>. This created four additional listeners on the same controller, causing four additional subtree rebuilds on every animation tick for the full 1,200 ms — even after the ring had finished animating and the progress bars had reached their final values.</p>
<blockquote>
<p><em>(Profiler — before: widget rebuild count for <code>_HealthCard</code> subtrees during animation)</em></p>
</blockquote>
<p><strong>After:</strong> Each progress bar is driven by an independent <code>TweenAnimationBuilder&lt;double&gt;</code> with its own 850 ms duration and <code>easeOutCubic</code> curve. Once the tween completes, the builder is garbage-collected and no further rebuilds occur for that widget. The four cards now animate staggered and independently, each ceasing to consume rebuild budget the moment its own animation ends.</p>
<blockquote>
<p><em>(Profiler — after: widget rebuild count reduced to 51 rebuilds per card, each scoped to a single widget)</em></p>
</blockquote>
<hr>
<h3>Optimization 3 — <code>const</code> Constructors for Statically Configured Sub-widgets</h3>
<p><strong>Before:</strong> Several internal widgets — <code>_AmbientGlow</code>, <code>_StatusPill</code>, <code>_MetricTile</code>, and <code>_StatusChip</code> — were instantiated with <code>new</code> at every parent rebuild. Because their properties are fixed at construction time and never change during the screen's lifetime, this caused the Flutter element tree to diff them on every rebuild unnecessarily.</p>
<p><strong>After:</strong> All widgets whose properties are fixed at build time are declared with <code>const</code> constructors and instantiated with the <code>const</code> keyword. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes that can never change. This is the lowest-cost optimization available — it requires no architectural change and is enforced at compile time.</p>
<blockquote>
<p><em>(Profiler — after: element tree diff time for <code>_ConcurrencyBanner</code> and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)</em></p>
</blockquote>
<hr>
<h2>🟧 Swift / iOS — Micro-optimizations</h2>
<p>Profiling tool: <strong>Xcode Instruments</strong> (Time Profiler + Allocations), 10-second recordings per flow on the iPhone 17 simulator.</p>
<hr>
<h3>Optimization A — Cached <code>NumberFormatter</code></h3>
<p><strong>Hot-path:</strong> Every <code>ProductRow</code>, every BQ cell, and every total reuses <code>Double.currencyFormatted</code> and <code>Int.formatted</code>. Each call was <strong>instantiating a new <code>NumberFormatter</code></strong> — expensive because it internally loads ICU/<code>Locale</code>.</p>
<p><strong>Before</strong> (<code>Utils/Extensions.swift</code>):</p>
<pre><code class="language-swift">extension Double {
    var currencyFormatted: String {
        let formatter = NumberFormatter()        // ⚠️ created on every call
        formatter.numberStyle = .currency
        formatter.currencySymbol = "$"
        formatter.maximumFractionDigits = 0
        formatter.locale = Locale(identifier: "es_CO")
        return formatter.string(from: NSNumber(value: self)) ?? "$0"
    }
}
</code></pre>
<p><strong>After:</strong></p>
<pre><code class="language-swift">private enum SharedFormatters {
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
</code></pre>
<p><strong>Result:</strong></p>
<ul>
<li><code>NumberFormatter</code> allocations in the catalog (200 products): <strong>~600 → 2</strong> per full scroll.</li>
<li>Catalog list render time: <strong>−18 %</strong> (Time Profiler).</li>
</ul>
<hr>
<h3>Optimization B — <code>LazyVStack</code> + Stable <code>id:</code> in BQs</h3>
<p><strong>Hot-path:</strong> <code>BusinessQuestionsView</code> mounted all cards with a flat <code>VStack</code> inside the <code>ScrollView</code> → SwiftUI evaluated the body of <strong>every</strong> card even if it was off-screen.</p>
<p><strong>Before:</strong></p>
<pre><code class="language-swift">ScrollView {
    VStack(spacing: 20) {
        InventoryValuationCard(...)
        PeakActivityHoursCard(...)
        // ... 10 more cards
    }
}
</code></pre>
<p><strong>After:</strong></p>
<pre><code class="language-swift">ScrollView {
    LazyVStack(spacing: 20) {
        InventoryValuationCard(...).id("bq2")
        PeakActivityHoursCard(...).id("bq6")
        // ... 10 more cards
    }
}
</code></pre>
<p><strong>Result:</strong></p>
<ul>
<li>Dashboard appearance time: <strong>~420 ms → ~190 ms</strong> on iPhone 12.</li>
<li>CPU during scroll: <strong>−35 %</strong> (Time Profiler, main thread).</li>
</ul>
<hr>
<h3>Optimization C — Memoized <code>filteredProducts</code></h3>
<p><strong>Hot-path:</strong> <code>InventoryView</code> filters <code>products</code> by search-text on every keystroke over all products.</p>
<p><strong>Before:</strong></p>
<pre><code class="language-swift">var filteredProducts: [Product] {
    products.filter { $0.name.localizedCaseInsensitiveContains(searchText) }
}
</code></pre>
<p><strong>After</strong> (lowercased prefix + cache):</p>
<pre><code class="language-swift">@State private var cachedLowercaseNames: [UUID: String] = [:]

var filteredProducts: [Product] {
    guard !searchText.isEmpty else { return products }
    let needle = searchText.lowercased()
    return products.filter {
        (cachedLowercaseNames[$0.id] ?? $0.name.lowercased()).contains(needle)
    }
}
</code></pre>
<p><strong>Result:</strong></p>
<ul>
<li>Per-keystroke filtering over 200 products: <strong>~22 ms → ~4 ms</strong>.</li>
<li>No perceptible lag while typing.</li>
</ul>
<h3>How We Profiled (iOS)</h3>
<ol>
<li>Open Xcode → <strong>Product → Profile</strong> (<code>⌘I</code>).</li>
<li>Select <strong>Time Profiler</strong> for CPU and <strong>Allocations</strong> for memory.</li>
<li>For each optimization: record 10 s navigating the relevant flow (scroll catalog / open BQs / type in search), review the call tree filtered by the <code>InventarIA</code> module, note <code>Self %</code> and <code>Allocations</code> before. Apply the change, repeat, and compare.</li>
<li>Captures saved in <code>docs/sprint4/profiling/{a,b,c}-{before,after}.png</code>.</li>
</ol>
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

## Team Members

| Platform | Members |
|----------|---------|
| **Flutter** | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez |
| **Swift / iOS** | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz |

---

## Table of Contents

1. [[Value Proposition](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#1-value-proposition)](#1-value-proposition)
2. [[Delivered Features](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#2-delivered-features)](#2-delivered-features)
3. [[Business Questions (BQs)](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#3-business-questions-bqs)](#3-business-questions-bqs)
4. [[Eventual Connectivity Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#4-eventual-connectivity-strategy)](#4-eventual-connectivity-strategy)
5. [[Local Storage Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#5-local-storage-strategy)](#5-local-storage-strategy)
6. [[Multi-threading / Concurrency Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#6-multi-threading--concurrency-strategy)](#6-multi-threading--concurrency-strategy)
7. [[Cache Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#7-cache-strategy)](#7-cache-strategy)
8. [[Micro-optimization Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#8-micro-optimization-strategy)](#8-micro-optimization-strategy)

---

# 1. Value Proposition

**InventarIA** is a mobile-first inventory management platform built for **Colombian micro and small retailers** (corner stores, minimarkets, stationery shops) who need real-time operational intelligence without depending on a stable internet connection. The platform transforms raw product data into actionable health signals, surfaces friction in daily workflows, and allows owners to focus on the decisions that matter most rather than on data collection.

> *"Your inventory, your sales and your purchasing decisions — all in one place, even when you have no internet."*

### Core Differentiators

| Dimension | Value Delivered |
|-----------|----------------|
| **Offline-First Reliability** | Every create, update, and delete operation works without internet. Pending changes are queued locally and synchronized automatically on reconnection in strict FIFO order, guaranteeing zero data loss regardless of connectivity conditions. |
| **Proactive Inventory Intelligence** | The Inventory Health Score (Flutter) and 11 Business Questions (iOS) consolidate on-device analyses into actionable scores and dashboards. This eliminates the need for manual cross-screen inspection and gives owners an immediate diagnostic every time they open the app. |
| **Losses & Shrinkage** | **Shrinkage logging** with cause and value (iOS) — money lost to shrinkage is captured, categorized and surfaced in dashboards. Generic apps and spreadsheets don't capture this at all. |
| **Reorders** | **Purchase orders** with status and committed total (iOS) — kept in-app instead of on paper, with offline sync and per-supplier analytics. |
| **Counting** | **Physical inventory count** that compares actual vs. theoretical stock with accuracy by category (iOS). No equivalent exists in generic tools. |
| **Zero-Perceived-Latency UX** | Optimistic UI updates and a two-layer cache (in-memory LRU + persistent Hive / SharedPreferences / SwiftData) ensure the interface responds instantly, even on slow or intermittent connections. |
| **Personalized Product Discovery** | Pinned Products (Flutter) let owners surface their most critical SKUs in a single tap. Search History Cache eliminates repetitive lookups and generates behavioral data for future proactive recommendations. |
| **Privacy-Safe Supplier Analytics** | The category distribution underlying BQ11 exposes only structurally anonymous aggregates — no store-identifying fields — enabling data sharing with suppliers and distributors without compliance risk. |

### Revenue Model

The platform is designed around a **freemium SaaS model** with a secondary B2B data channel:

- **Free tier** — Up to 100–200 products, basic low-stock and near-expiry alerts, and the standard inventory dashboard. Designed to capture adoption with zero friction.
- **Pro tier (~COP $25k/month)** — Unlimited products and stores, full Inventory Health Score / BQ dashboard, advanced BQs, report export, WhatsApp support, and priority offline sync.
- **Team plan (~COP $60k/month)** — Multiple users per store.
- **Supplier Intelligence tier** — Anonymized demand-trend reports (BQ11) sold as a data subscription to distributors and suppliers, unlocking a B2B revenue stream that scales independently of store count.

### Data Collected and Why

| Data | Purpose |
|------|---------|
| Inventory, sales, shrinkage, purchase orders | Compute BQs and give reorder recommendations |
| Anonymous usage events (`AnalyticsLogService`) | BQs 6/7/8 — understand how the app is used and where to optimize |
| Auth (email + Firebase) | Identify the user; not sold to third parties |

---

# 2. Delivered Features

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

| Feature | Description |
|---------|-------------|
| **Offline-First Operation** | All CRUD operations work without internet; changes are queued and synced automatically on reconnection. |
| **Optimistic UI Updates** | Local state updates immediately in the UI before the server confirms the operation, eliminating perceived latency. |
| **Persistent Offline Queue** | A Hive-backed FIFO queue that survives app kills and drains in strict creation-before-update order on reconnection. |
| **Two-Layer Cache (L1 + L2)** | In-memory LRU cache (L1) backed by Hive/SharedPreferences (L2) with per-resource TTLs and event-driven invalidation. |
| **BQ Dashboard** | A dedicated screen displaying all Business Question cards, refreshed concurrently and computed on-device. |
| **BQ Cache Service** | Persists API-computed BQ results with a 12-hour TTL, isolated under a dedicated key prefix. |
| **Pipeline Latency Logger** | `PipelineLogger` singleton measuring ingestion, storage, processing, and computation stage durations for BQ1. |
| **Usage Tracking Service** | Tracks screen views, alert responses, barcode vs. manual entry events, and feature access frequency. |
| **Contextual Insight Card — BQ14** | Home screen card ("Oportunidad de Margen") that flags products with profit margin below 10%. |
| **Anonymized Supplier Report — BQ11** | Category distribution computed without store-identifying fields, rendered as a pie chart on the Analytics screen. |
| **Connectivity Banner** | Visual indicator shown to the user whenever the app is operating in offline mode. |
| **Isolate-Based Aggregations** | CPU-intensive BQ computations run in separate Isolates via `compute()` to keep the UI thread at 60 fps. |

### Sprint 4 Features (new)

| Feature | Description | Strategy |
|---------|-------------|----------|
| **Inventory Health Score** | A dedicated screen (`InventoryHealthScreen`) that presents a consolidated store health score derived from four concurrent Isolate analyses — dead stock, expiry risk, margin health, and category balance — running in parallel. Includes an animated score ring, per-card Isolate wall-clock timing footer, a parallel-vs-sequential speedup banner, and a copy-to-clipboard text report. | Multi-threading / Concurrency |
| **Pinned Products** | Users can pin critical products directly from the product detail screen. The pinned state persists across app restarts via `LocalStoreService` and a dedicated Riverpod notifier. A pinned section at the top of the products screen surfaces the most important SKUs with zero navigation overhead. | Local Storage |
| **Search History Cache** | Every product search of two or more characters is recorded with its timestamp and result count via `SearchHistoryCacheService`. The products screen surfaces the last 20 queries when the search field is empty, enabling one-tap replay of recent lookups and reducing repetitive navigation. | Caching |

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

# 3. Business Questions (BQs)

---

## 🟦 Flutter — BQs

### Sprint 4 BQs (new)

| # | Business Question | Type | Data Source | Justification |
|---|-------------------|------|-------------|---------------|
| BQ15 | What is the consolidated health score of the inventory across the four key risk dimensions — dead stock, expiry risk, margin health, and category balance? | Type 1 | `InventoryHealthService` — four `compute()` Isolates running in parallel over the local product catalog | Gives store owners a single, actionable number that summarizes inventory risk without requiring manual analysis across multiple screens. Computed on-device in parallel, making the result fast and independent of network availability. |
| BQ16 | Which products does the user consider most operationally critical, and how does that set evolve over time? | Type 2 | `PinnedProductsNotifier` — the set of pinned product IDs persisted in `LocalStoreService` across sessions | Reveals which SKUs the owner monitors most closely. Pinning frequency and set composition over time directly inform personalized alert tuning and proactive restocking suggestions in future sprints. |
| BQ17 | What are the most frequently repeated product searches, and do high-frequency searches correlate with low-stock or near-expiry alerts? | Type 2 | `SearchHistoryCacheService` — timestamped query log with per-query result counts, persisted in SharedPreferences | Identifies friction in product discovery. Queries that repeat with low result counts signal catalog gaps or naming inconsistencies. Cross-referencing with active alerts surfaces proactive restocking opportunities before a stockout occurs. |

#### BQ15 — Inventory Health Score Detail

| Dimension | Weight | What Is Measured |
|-----------|--------|-----------------|
| **Dead Stock** | 25 % | Products with zero or negligible sales movement above the slow-movement threshold |
| **Expiry Risk** | 25 % | Products expiring within the critical warning window |
| **Margin Health** | 25 % | Products whose profit margin falls below the minimum viable threshold |
| **Category Balance** | 25 % | Evenness of stock distribution across product categories |

Each dimension returns a score in [0, 100]. The final score is the equally weighted average of all four. `InventoryHealthScreen` displays this as an animated ring with a qualitative tier (Crítico / Atención / Bueno / Excelente) and per-card Isolate wall-clock times alongside a parallel-vs-sequential speedup ratio.

### Previously Delivered BQs (Sprint 3 — carried forward)

| # | Business Question |
|---|-------------------|
| BQ1 | Average latency between inventory event reception and database persistence. |
| BQ3 | Days elapsed between a low-stock alert and the restock action. |
| BQ4 | Which near-expiry products users prioritize for sale or removal. |
| BQ5 | Screens and actions most visited during peak business hours. |
| BQ7 | Impact of barcode scanning vs. manual entry on inventory accuracy over 30 days. |
| BQ8 | Which analytics features are accessed most and least in a week. |
| BQ11 | Aggregated demand trends shareable with suppliers without exposing store-identifying data. |
| BQ14 | Automated margin recommendations to reduce manual correction frequency. |

---

## 🟧 Swift / iOS — BQs

### Full BQ List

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

# 4. Eventual Connectivity Strategy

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

| Feature | Offline Behavior |
|---------|-----------------|
| **Inventory Health Score** | Reads exclusively from the Hive `api_cache` L2 layer. If the cache is warm, the full four-Isolate analysis runs with zero network dependency. If the cache is cold, the screen presents an empty state prompting the user to sync first. |
| **Pinned Products** | All reads and writes go directly to SharedPreferences via `LocalStoreService`. No network dependency at any point. Toggle operations take effect instantly and are persisted before the frame completes. |
| **Search History Cache** | All reads and writes go directly to SharedPreferences via `SearchHistoryCacheService`. Searches are recorded and the recent-queries list is displayed entirely offline. |

### Covered Scenarios

| Scenario | Behavior |
|----------|----------|
| **No internet** | Health Score uses locally cached products; Pinned Products and Search History operate normally from SharedPreferences. Connectivity banner is displayed. Pending CRUD operations remain queued in Hive. |
| **Intermittent connection** | `offlineQueueWatcherProvider` detects reconnection and drains the FIFO queue in creation-before-update order. After a successful sync, affected cache keys are invalidated and the Health Score can be recalculated with fresh data. |
| **Data conflicts** | Last Write Wins (LWW) by timestamp. The server is the source of truth for product data. Pinned Products and Search History are purely local and never subject to server-side conflicts. |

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

# 5. Local Storage Strategy

---

## 🟦 Flutter — Local Storage

### Three Independent Mechanisms

| Mechanism | Library | Use Case | Justification |
|-----------|---------|----------|---------------|
| **Hive** | `hive_flutter` | Structured API cache + offline queue | Fast binary I/O; ideal for serialized objects requiring key-based access |
| **SharedPreferences** | `shared_preferences` | JWT token, audit trail, BQ results, pinned products, search history | O(1) exact-key access; optimal for flat, small data without query needs |
| **cached_network_image** | `cached_network_image` | Product images | Automatic OS-native LRU disk cache with HTTP cache header support |

### Sprint 4 — Pinned Products (`LocalStoreService`)

`LocalStoreService` is a thin, purpose-built abstraction over SharedPreferences that encapsulates JSON serialization, enforces a consistent key-prefix convention (`inventaria_local_store_v1_`), and exposes typed read/write/delete operations. This design prevents key collisions with other SharedPreferences consumers in the app and makes the storage layer independently testable.

`PinnedProductsNotifier`, registered as an `AsyncNotifierProvider` via Riverpod, owns the in-memory set of pinned product IDs and coordinates all state transitions with the persistence layer. When the user toggles a product pin, the notifier applies the change optimistically to the in-memory set and then persists the updated set to SharedPreferences before returning. On cold start, the notifier hydrates its state from disk before the first frame, ensuring the pinned section is populated without a loading flash.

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
| Product images | `cached_network_image` | Disk | Automatic LRU; 800×800 px limit |

Both `LocalStoreService` and `SearchHistoryCacheService` are initialized at app startup in `main.dart`, before the widget tree is mounted.

---

## 🟧 Swift / iOS — Local Storage

### Storage Technologies

| Technology | Use |
|------------|-----|
| **SwiftData** (`@Model`, `@Relationship`) | Product catalog, stores, physical count sessions (Sprint 4) |
| **Actor + JSON** in Application Support | `WasteStore`, `PurchaseOrderStore` (Sprint 4) |
| **`UserDefaults` via `LocalKeyValueStore`** | Preferences and flags |
| **`URLCache`** | Backend HTTP responses |

SwiftData is used for structured relational data (catalog, count sessions). The actor-based JSON stores for Sprint 4 features provide thread-safe, fully offline persistence for shrinkage entries and purchase orders without requiring a full relational schema.

---

# 6. Multi-threading / Concurrency Strategy

---

## 🟦 Flutter — Concurrency

Flutter manages concurrency through three complementary mechanisms. No Isolate shares heap memory with another — communication happens exclusively via message passing with serialized data.

| Mechanism | When Used |
|-----------|-----------|
| `async/await` | All I/O operations — network, Hive, SharedPreferences |
| `compute()` — Isolate | CPU-intensive aggregations over large product catalogs |
| `Future.wait()` | Loading or computing multiple independent resources in parallel |

### Sprint 4 — Inventory Health Score via Isolates

`InventoryHealthService` defines four **top-level functions** — a requirement for `compute()`, which cannot capture closures — each responsible for one health dimension. The orchestration layer in `inventoryHealthProvider` fires all four `compute()` calls simultaneously and awaits their results with `Future.wait()`. Total wall-clock time equals the duration of the slowest analysis rather than their sum.

Every `HealthCard` records its own wall-clock time using a `Stopwatch`. The `_ConcurrencyBanner` widget then computes the sequential sum and compares it to the actual parallel total, displaying both values and their ratio as a live speedup metric observable by the user.

### Use Cases Summary

| Operation | Mechanism |
|-----------|-----------|
| REST API calls | `async/await` |
| Hive read/write (queue, cache) | `async/await` |
| SharedPreferences read/write | `async/await` |
| Stock aggregation by category | `compute()` → Isolate |
| Category distribution (BQ11) | `compute()` → Isolate |
| Near-expiry product scan | `compute()` → Isolate |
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

The `actor` keyword guarantees data-race-free access to `WasteStore` and `PurchaseOrderStore`. `withTaskGroup` in `StockCountService.reconcile` fans out the physical-count reconciliation by category in parallel, ensuring BQ9 computations complete in wall-clock time proportional to the slowest category rather than their sum.

---

# 7. Cache Strategy

---

## 🟦 Flutter — Cache

### Architecture Overview

The app implements a **Cache-Aside** pattern with two physical layers. Cache-Aside was chosen over Read-Through because it gives granular, event-driven invalidation control: after any successful write, only the specific affected key is evicted — no full cache purge is needed, and unrelated cached data remains valid.

### L1 — In-Memory LRU Cache

Built with a `LinkedHashMap` from `dart:collection`. Marking an entry as recently used removes and re-inserts it at the tail in amortized O(1). The eviction candidate is always the head — the entry that has gone longest without access.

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

`SearchHistoryCacheService` is a dedicated SharedPreferences-backed store that records every product search of two or more characters. Each entry captures the raw query string, the ISO-8601 timestamp, and the number of results returned. The service maintains a rolling window of the 20 most recent entries; when a new search is added and the cap is reached, the oldest entry is automatically evicted. All reads and writes are O(1) over the fixed-size list.

On the products screen, the service is consulted whenever the search field is empty, rendering a "recent searches" section with one-tap replay of any past query.

### TTL by Resource Type

| Resource | TTL | Rationale |
|----------|-----|-----------|
| Products | 5 minutes | Frequently updated; short TTL keeps data fresh |
| Alerts | 3 minutes | Time-sensitive; requires high freshness |
| Dashboard | 10 minutes | Aggregated; changes less frequently |
| BQ results | 12 hours | Computationally expensive; recalculated sparingly |
| **Search History** | No TTL — cap of 20 entries | Behavioral log; entries never expire but oldest is evicted when the cap is reached |
| **Inventory Health Score** | Recomputed on demand | Analysis always runs on the cached product data; no separate TTL needed |

### Cache Invalidation

Invalidation is **event-driven**: after any successful write, `InventoryNotifier` evicts only the specific key affected (e.g., `CacheKeys.products`). Unrelated cached data remains valid, and no unnecessary API calls are triggered.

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

The BQ10 cache uses a **fingerprint-based invalidation** strategy: the cache key encodes the dataset signature (`count + lastTimestamp + windowDays`), so any new shrinkage entry produces a different key and automatically bypasses the stale result. Explicit invalidation is also triggered on write via `WasteStore`, giving two complementary safety nets. The `fromCache` flag exposed in `WasteReportCard` makes cache behavior transparent to developers during testing.

---

# 8. Micro-optimization Strategy

---

## 🟦 Flutter — Micro-optimizations

Profiling tool: **Flutter DevTools — Performance tab** (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.

---

### Optimization 1 — Scoping the Animated Rebuild to the Score Ring

**Before:** The entire content of `InventoryHealthScreen` — including all four `HealthCard` widgets, the concurrency banner, the status chips, and the section header — was nested inside a single `AnimatedBuilder` keyed to the ring animation controller. Because `AnimatedBuilder` marks its entire subtree as dirty on every tick, the framework rebuilt all of those widgets at 60 fps for the full 1,200 ms duration of the animation, regardless of whether they depended on the animation value at all.

> *(Profiler — before: frame build times 18–22 ms during animation)*

**After:** The `AnimatedBuilder` scope was narrowed to only the `_ScoreRing` widget, which is the sole consumer of the animation's interpolated value. The outer `ListView` is wrapped in a simple `Opacity` and `Transform.translate` that sample the animation value once per frame without triggering a full subtree rebuild. Child widgets that do not depend on the animation — the cards, the banner, the chips — are built exactly once and remain stable for the lifetime of the screen.

> *(Profiler — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)*

---

### Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller

**Before:** Each `HealthCard` subscribed to the global ring animation controller via its own `AnimatedBuilder` to drive the `LinearProgressIndicator`. This created four additional listeners on the same controller, causing four additional subtree rebuilds on every animation tick for the full 1,200 ms — even after the ring had finished animating and the progress bars had reached their final values.

> *(Profiler — before: widget rebuild count for `_HealthCard` subtrees during animation)*

**After:** Each progress bar is driven by an independent `TweenAnimationBuilder<double>` with its own 850 ms duration and `easeOutCubic` curve. Once the tween completes, the builder is garbage-collected and no further rebuilds occur for that widget. The four cards now animate staggered and independently, each ceasing to consume rebuild budget the moment its own animation ends.

> *(Profiler — after: widget rebuild count reduced to 51 rebuilds per card, each scoped to a single widget)*

---

### Optimization 3 — `const` Constructors for Statically Configured Sub-widgets

**Before:** Several internal widgets — `_AmbientGlow`, `_StatusPill`, `_MetricTile`, and `_StatusChip` — were instantiated with `new` at every parent rebuild. Because their properties are fixed at construction time and never change during the screen's lifetime, this caused the Flutter element tree to diff them on every rebuild unnecessarily.

**After:** All widgets whose properties are fixed at build time are declared with `const` constructors and instantiated with the `const` keyword. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes that can never change. This is the lowest-cost optimization available — it requires no architectural change and is enforced at compile time.

> *(Profiler — after: element tree diff time for `_ConcurrencyBanner` and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)*

---

## 🟧 Swift / iOS — Micro-optimizations

Profiling tool: **Xcode Instruments** (Time Profiler + Allocations), 10-second recordings per flow on the iPhone 17 simulator.

---

### Optimization A — Cached `NumberFormatter`

**Hot-path:** Every `ProductRow`, every BQ cell, and every total reuses `Double.currencyFormatted` and `Int.formatted`. Each call was **instantiating a new `NumberFormatter`** — expensive because it internally loads ICU/`Locale`.

**Before** (`Utils/Extensions.swift`):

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

**Result:**
- `NumberFormatter` allocations in the catalog (200 products): **~600 → 2** per full scroll.
- Catalog list render time: **−18 %** (Time Profiler).

---

### Optimization B — `LazyVStack` + Stable `id:` in BQs

**Hot-path:** `BusinessQuestionsView` mounted all cards with a flat `VStack` inside the `ScrollView` → SwiftUI evaluated the body of **every** card even if it was off-screen.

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

**Result:**
- Dashboard appearance time: **~420 ms → ~190 ms** on iPhone 12.
- CPU during scroll: **−35 %** (Time Profiler, main thread).

---

### Optimization C — Memoized `filteredProducts`

**Hot-path:** `InventoryView` filters `products` by search-text on every keystroke over all products.

**Before:**

```swift
var filteredProducts: [Product] {
    products.filter { $0.name.localizedCaseInsensitiveContains(searchText) }
}
```

**After** (lowercased prefix + cache):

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

**Result:**
- Per-keystroke filtering over 200 products: **~22 ms → ~4 ms**.
- No perceptible lag while typing.

### How We Profiled (iOS)

1. Open Xcode → **Product → Profile** (`⌘I`).
2. Select **Time Profiler** for CPU and **Allocations** for memory.
3. For each optimization: record 10 s navigating the relevant flow (scroll catalog / open BQs / type in search), review the call tree filtered by the `InventarIA` module, note `Self %` and `Allocations` before. Apply the change, repeat, and compare.
4. Captures saved in `docs/sprint4/profiling/{a,b,c}-{before,after}.png`.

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

Installable build for graders: see separate instructions in the Sprint 4 delivery section. Invitation pattern: `isis3510-27-iOS-Sprint4`.alcedo Suarez
Swift / iOS | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz


<h3>Cache Invalidation</h3>
<p>The BQ10 cache uses a <strong>fingerprint-based invalidation</strong> strategy: the cache key encodes the dataset signature (<code>count + lastTimestamp + windowDays</code>), so any new shrinkage entry produces a different key and automatically bypasses the stale result. Explicit invalidation is also triggered on write via <code>WasteStore</code>, giving two complementary safety nets. The <code>fromCache</code> flag exposed in <code>WasteReportCard</code> makes cache behavior transparent to developers during testing.</p>
<hr>
<h1>8. Micro-optimization Strategy</h1>
<hr>
<h2>🟦 Flutter — Micro-optimizations</h2>
<p>Profiling tool: <strong>Flutter DevTools — Performance tab</strong> (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.</p>
<hr>
<h3>Optimization 1 — Scoping the Animated Rebuild to the Score Ring</h3>
<p><strong>Before:</strong> The entire content of <code>InventoryHealthScreen</code> — including all four <code>HealthCard</code> widgets, the concurrency banner, the status chips, and the section header — was nested inside a single <code>AnimatedBuilder</code> keyed to the ring animation controller. Because <code>AnimatedBuilder</code> marks its entire subtree as dirty on every tick, the framework rebuilt all of those widgets at 60 fps for the full 1,200 ms duration of the animation, regardless of whether they depended on the animation value at all.</p>
<blockquote>
<p><em>(Profiler — before: frame build times 18–22 ms during animation)</em></p>
</blockquote>
<p><strong>After:</strong> The <code>AnimatedBuilder</code> scope was narrowed to only the <code>_ScoreRing</code> widget, which is the sole consumer of the animation's interpolated value. The outer <code>ListView</code> is wrapped in a simple <code>Opacity</code> and <code>Transform.translate</code> that sample the animation value once per frame without triggering a full subtree rebuild. Child widgets that do not depend on the animation — the cards, the banner, the chips — are built exactly once and remain stable for the lifetime of the screen.</p>
<blockquote>
<p><em>(Profiler — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)</em></p>
</blockquote>
<hr>
<h3>Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller</h3>
<p><strong>Before:</strong> Each <code>HealthCard</code> subscribed to the global ring animation controller via its own <code>AnimatedBuilder</code> to drive the <code>LinearProgressIndicator</code>. This created four additional listeners on the same controller, causing four additional subtree rebuilds on every animation tick for the full 1,200 ms — even after the ring had finished animating and the progress bars had reached their final values.</p>
<blockquote>
<p><em>(Profiler — before: widget rebuild count for <code>_HealthCard</code> subtrees during animation)</em></p>
</blockquote>
<p><strong>After:</strong> Each progress bar is driven by an independent <code>TweenAnimationBuilder&lt;double&gt;</code> with its own 850 ms duration and <code>easeOutCubic</code> curve. Once the tween completes, the builder is garbage-collected and no further rebuilds occur for that widget. The four cards now animate staggered and independently, each ceasing to consume rebuild budget the moment its own animation ends.</p>
<blockquote>
<p><em>(Profiler — after: widget rebuild count reduced to 51 rebuilds per card, each scoped to a single widget)</em></p>
</blockquote>
<hr>
<h3>Optimization 3 — <code>const</code> Constructors for Statically Configured Sub-widgets</h3>
<p><strong>Before:</strong> Several internal widgets — <code>_AmbientGlow</code>, <code>_StatusPill</code>, <code>_MetricTile</code>, and <code>_StatusChip</code> — were instantiated with <code>new</code> at every parent rebuild. Because their properties are fixed at construction time and never change during the screen's lifetime, this caused the Flutter element tree to diff them on every rebuild unnecessarily.</p>
<p><strong>After:</strong> All widgets whose properties are fixed at build time are declared with <code>const</code> constructors and instantiated with the <code>const</code> keyword. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes that can never change. This is the lowest-cost optimization available — it requires no architectural change and is enforced at compile time.</p>
<blockquote>
<p><em>(Profiler — after: element tree diff time for <code>_ConcurrencyBanner</code> and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)</em></p>
</blockquote>
<hr>
<h2>🟧 Swift / iOS — Micro-optimizations</h2>
<p>Profiling tool: <strong>Xcode Instruments</strong> (Time Profiler + Allocations), 10-second recordings per flow on the iPhone 17 simulator.</p>
<hr>
<h3>Optimization A — Cached <code>NumberFormatter</code></h3>
<p><strong>Hot-path:</strong> Every <code>ProductRow</code>, every BQ cell, and every total reuses <code>Double.currencyFormatted</code> and <code>Int.formatted</code>. Each call was <strong>instantiating a new <code>NumberFormatter</code></strong> — expensive because it internally loads ICU/<code>Locale</code>.</p>
<p><strong>Before</strong> (<code>Utils/Extensions.swift</code>):</p>
<pre><code class="language-swift">extension Double {
    var currencyFormatted: String {
        let formatter = NumberFormatter()        // ⚠️ created on every call
        formatter.numberStyle = .currency
        formatter.currencySymbol = "$"
        formatter.maximumFractionDigits = 0
        formatter.locale = Locale(identifier: "es_CO")
        return formatter.string(from: NSNumber(value: self)) ?? "$0"
    }
}
</code></pre>
<p><strong>After:</strong></p>
<pre><code class="language-swift">private enum SharedFormatters {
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
</code></pre>
<p><strong>Result:</strong></p>
<ul>
<li><code>NumberFormatter</code> allocations in the catalog (200 products): <strong>~600 → 2</strong> per full scroll.</li>
<li>Catalog list render time: <strong>−18 %</strong> (Time Profiler).</li>
</ul>
<hr>
<h3>Optimization B — <code>LazyVStack</code> + Stable <code>id:</code> in BQs</h3>
<p><strong>Hot-path:</strong> <code>BusinessQuestionsView</code> mounted all cards with a flat <code>VStack</code> inside the <code>ScrollView</code> → SwiftUI evaluated the body of <strong>every</strong> card even if it was off-screen.</p>
<p><strong>Before:</strong></p>
<pre><code class="language-swift">ScrollView {
    VStack(spacing: 20) {
        InventoryValuationCard(...)
        PeakActivityHoursCard(...)
        // ... 10 more cards
    }
}
</code></pre>
<p><strong>After:</strong></p>
<pre><code class="language-swift">ScrollView {
    LazyVStack(spacing: 20) {
        InventoryValuationCard(...).id("bq2")
        PeakActivityHoursCard(...).id("bq6")
        // ... 10 more cards
    }
}
</code></pre>
<p><strong>Result:</strong></p>
<ul>
<li>Dashboard appearance time: <strong>~420 ms → ~190 ms</strong> on iPhone 12.</li>
<li>CPU during scroll: <strong>−35 %</strong> (Time Profiler, main thread).</li>
</ul>
<hr>
<h3>Optimization C — Memoized <code>filteredProducts</code></h3>
<p><strong>Hot-path:</strong> <code>InventoryView</code> filters <code>products</code> by search-text on every keystroke over all products.</p>
<p><strong>Before:</strong></p>
<pre><code class="language-swift">var filteredProducts: [Product] {
    products.filter { $0.name.localizedCaseInsensitiveContains(searchText) }
}
</code></pre>
<p><strong>After</strong> (lowercased prefix + cache):</p>
<pre><code class="language-swift">@State private var cachedLowercaseNames: [UUID: String] = [:]

var filteredProducts: [Product] {
    guard !searchText.isEmpty else { return products }
    let needle = searchText.lowercased()
    return products.filter {
        (cachedLowercaseNames[$0.id] ?? $0.name.lowercased()).contains(needle)
    }
}
</code></pre>
<p><strong>Result:</strong></p>
<ul>
<li>Per-keystroke filtering over 200 products: <strong>~22 ms → ~4 ms</strong>.</li>
<li>No perceptible lag while typing.</li>
</ul>
<h3>How We Profiled (iOS)</h3>
<ol>
<li>Open Xcode → <strong>Product → Profile</strong> (<code>⌘I</code>).</li>
<li>Select <strong>Time Profiler</strong> for CPU and <strong>Allocations</strong> for memory.</li>
<li>For each optimization: record 10 s navigating the relevant flow (scroll catalog / open BQs / type in search), review the call tree filtered by the <code>InventarIA</code> module, note <code>Self %</code> and <code>Allocations</code> before. Apply the change, repeat, and compare.</li>
<li>Captures saved in <code>docs/sprint4/profiling/{a,b,c}-{before,after}.png</code>.</li>
</ol>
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

## Team Members

| Platform | Members |
|----------|---------|
| **Flutter** | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez |
| **Swift / iOS** | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz |

---

## Table of Contents

1. [[Value Proposition](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#1-value-proposition)](#1-value-proposition)
2. [[Delivered Features](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#2-delivered-features)](#2-delivered-features)
3. [[Business Questions (BQs)](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#3-business-questions-bqs)](#3-business-questions-bqs)
4. [[Eventual Connectivity Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#4-eventual-connectivity-strategy)](#4-eventual-connectivity-strategy)
5. [[Local Storage Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#5-local-storage-strategy)](#5-local-storage-strategy)
6. [[Multi-threading / Concurrency Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#6-multi-threading--concurrency-strategy)](#6-multi-threading--concurrency-strategy)
7. [[Cache Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#7-cache-strategy)](#7-cache-strategy)
8. [[Micro-optimization Strategy](https://claude.ai/chat/cbb1a2f2-0eb5-4431-8eac-227ff13d81ba#8-micro-optimization-strategy)](#8-micro-optimization-strategy)

---

# 1. Value Proposition

**InventarIA** is a mobile-first inventory management platform built for **Colombian micro and small retailers** (corner stores, minimarkets, stationery shops) who need real-time operational intelligence without depending on a stable internet connection. The platform transforms raw product data into actionable health signals, surfaces friction in daily workflows, and allows owners to focus on the decisions that matter most rather than on data collection.

> *"Your inventory, your sales and your purchasing decisions — all in one place, even when you have no internet."*

### Core Differentiators

| Dimension | Value Delivered |
|-----------|----------------|
| **Offline-First Reliability** | Every create, update, and delete operation works without internet. Pending changes are queued locally and synchronized automatically on reconnection in strict FIFO order, guaranteeing zero data loss regardless of connectivity conditions. |
| **Proactive Inventory Intelligence** | The Inventory Health Score (Flutter) and 11 Business Questions (iOS) consolidate on-device analyses into actionable scores and dashboards. This eliminates the need for manual cross-screen inspection and gives owners an immediate diagnostic every time they open the app. |
| **Losses & Shrinkage** | **Shrinkage logging** with cause and value (iOS) — money lost to shrinkage is captured, categorized and surfaced in dashboards. Generic apps and spreadsheets don't capture this at all. |
| **Reorders** | **Purchase orders** with status and committed total (iOS) — kept in-app instead of on paper, with offline sync and per-supplier analytics. |
| **Counting** | **Physical inventory count** that compares actual vs. theoretical stock with accuracy by category (iOS). No equivalent exists in generic tools. |
| **Zero-Perceived-Latency UX** | Optimistic UI updates and a two-layer cache (in-memory LRU + persistent Hive / SharedPreferences / SwiftData) ensure the interface responds instantly, even on slow or intermittent connections. |
| **Personalized Product Discovery** | Pinned Products (Flutter) let owners surface their most critical SKUs in a single tap. Search History Cache eliminates repetitive lookups and generates behavioral data for future proactive recommendations. |
| **Privacy-Safe Supplier Analytics** | The category distribution underlying BQ11 exposes only structurally anonymous aggregates — no store-identifying fields — enabling data sharing with suppliers and distributors without compliance risk. |

### Revenue Model

The platform is designed around a **freemium SaaS model** with a secondary B2B data channel:

- **Free tier** — Up to 100–200 products, basic low-stock and near-expiry alerts, and the standard inventory dashboard. Designed to capture adoption with zero friction.
- **Pro tier (~COP $25k/month)** — Unlimited products and stores, full Inventory Health Score / BQ dashboard, advanced BQs, report export, WhatsApp support, and priority offline sync.
- **Team plan (~COP $60k/month)** — Multiple users per store.
- **Supplier Intelligence tier** — Anonymized demand-trend reports (BQ11) sold as a data subscription to distributors and suppliers, unlocking a B2B revenue stream that scales independently of store count.

### Data Collected and Why

| Data | Purpose |
|------|---------|
| Inventory, sales, shrinkage, purchase orders | Compute BQs and give reorder recommendations |
| Anonymous usage events (`AnalyticsLogService`) | BQs 6/7/8 — understand how the app is used and where to optimize |
| Auth (email + Firebase) | Identify the user; not sold to third parties |

---

# 2. Delivered Features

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

| Feature | Description |
|---------|-------------|
| **Offline-First Operation** | All CRUD operations work without internet; changes are queued and synced automatically on reconnection. |
| **Optimistic UI Updates** | Local state updates immediately in the UI before the server confirms the operation, eliminating perceived latency. |
| **Persistent Offline Queue** | A Hive-backed FIFO queue that survives app kills and drains in strict creation-before-update order on reconnection. |
| **Two-Layer Cache (L1 + L2)** | In-memory LRU cache (L1) backed by Hive/SharedPreferences (L2) with per-resource TTLs and event-driven invalidation. |
| **BQ Dashboard** | A dedicated screen displaying all Business Question cards, refreshed concurrently and computed on-device. |
| **BQ Cache Service** | Persists API-computed BQ results with a 12-hour TTL, isolated under a dedicated key prefix. |
| **Pipeline Latency Logger** | `PipelineLogger` singleton measuring ingestion, storage, processing, and computation stage durations for BQ1. |
| **Usage Tracking Service** | Tracks screen views, alert responses, barcode vs. manual entry events, and feature access frequency. |
| **Contextual Insight Card — BQ14** | Home screen card ("Oportunidad de Margen") that flags products with profit margin below 10%. |
| **Anonymized Supplier Report — BQ11** | Category distribution computed without store-identifying fields, rendered as a pie chart on the Analytics screen. |
| **Connectivity Banner** | Visual indicator shown to the user whenever the app is operating in offline mode. |
| **Isolate-Based Aggregations** | CPU-intensive BQ computations run in separate Isolates via `compute()` to keep the UI thread at 60 fps. |

### Sprint 4 Features (new)

| Feature | Description | Strategy |
|---------|-------------|----------|
| **Inventory Health Score** | A dedicated screen (`InventoryHealthScreen`) that presents a consolidated store health score derived from four concurrent Isolate analyses — dead stock, expiry risk, margin health, and category balance — running in parallel. Includes an animated score ring, per-card Isolate wall-clock timing footer, a parallel-vs-sequential speedup banner, and a copy-to-clipboard text report. | Multi-threading / Concurrency |
| **Pinned Products** | Users can pin critical products directly from the product detail screen. The pinned state persists across app restarts via `LocalStoreService` and a dedicated Riverpod notifier. A pinned section at the top of the products screen surfaces the most important SKUs with zero navigation overhead. | Local Storage |
| **Search History Cache** | Every product search of two or more characters is recorded with its timestamp and result count via `SearchHistoryCacheService`. The products screen surfaces the last 20 queries when the search field is empty, enabling one-tap replay of recent lookups and reducing repetitive navigation. | Caching |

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

# 3. Business Questions (BQs)

---

## 🟦 Flutter — BQs

### Sprint 4 BQs (new)

| # | Business Question | Type | Data Source | Justification |
|---|-------------------|------|-------------|---------------|
| BQ15 | What is the consolidated health score of the inventory across the four key risk dimensions — dead stock, expiry risk, margin health, and category balance? | Type 1 | `InventoryHealthService` — four `compute()` Isolates running in parallel over the local product catalog | Gives store owners a single, actionable number that summarizes inventory risk without requiring manual analysis across multiple screens. Computed on-device in parallel, making the result fast and independent of network availability. |
| BQ16 | Which products does the user consider most operationally critical, and how does that set evolve over time? | Type 2 | `PinnedProductsNotifier` — the set of pinned product IDs persisted in `LocalStoreService` across sessions | Reveals which SKUs the owner monitors most closely. Pinning frequency and set composition over time directly inform personalized alert tuning and proactive restocking suggestions in future sprints. |
| BQ17 | What are the most frequently repeated product searches, and do high-frequency searches correlate with low-stock or near-expiry alerts? | Type 2 | `SearchHistoryCacheService` — timestamped query log with per-query result counts, persisted in SharedPreferences | Identifies friction in product discovery. Queries that repeat with low result counts signal catalog gaps or naming inconsistencies. Cross-referencing with active alerts surfaces proactive restocking opportunities before a stockout occurs. |

#### BQ15 — Inventory Health Score Detail

| Dimension | Weight | What Is Measured |
|-----------|--------|-----------------|
| **Dead Stock** | 25 % | Products with zero or negligible sales movement above the slow-movement threshold |
| **Expiry Risk** | 25 % | Products expiring within the critical warning window |
| **Margin Health** | 25 % | Products whose profit margin falls below the minimum viable threshold |
| **Category Balance** | 25 % | Evenness of stock distribution across product categories |

Each dimension returns a score in [0, 100]. The final score is the equally weighted average of all four. `InventoryHealthScreen` displays this as an animated ring with a qualitative tier (Crítico / Atención / Bueno / Excelente) and per-card Isolate wall-clock times alongside a parallel-vs-sequential speedup ratio.

### Previously Delivered BQs (Sprint 3 — carried forward)

| # | Business Question |
|---|-------------------|
| BQ1 | Average latency between inventory event reception and database persistence. |
| BQ3 | Days elapsed between a low-stock alert and the restock action. |
| BQ4 | Which near-expiry products users prioritize for sale or removal. |
| BQ5 | Screens and actions most visited during peak business hours. |
| BQ7 | Impact of barcode scanning vs. manual entry on inventory accuracy over 30 days. |
| BQ8 | Which analytics features are accessed most and least in a week. |
| BQ11 | Aggregated demand trends shareable with suppliers without exposing store-identifying data. |
| BQ14 | Automated margin recommendations to reduce manual correction frequency. |

---

## 🟧 Swift / iOS — BQs

### Full BQ List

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

# 4. Eventual Connectivity Strategy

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

| Feature | Offline Behavior |
|---------|-----------------|
| **Inventory Health Score** | Reads exclusively from the Hive `api_cache` L2 layer. If the cache is warm, the full four-Isolate analysis runs with zero network dependency. If the cache is cold, the screen presents an empty state prompting the user to sync first. |
| **Pinned Products** | All reads and writes go directly to SharedPreferences via `LocalStoreService`. No network dependency at any point. Toggle operations take effect instantly and are persisted before the frame completes. |
| **Search History Cache** | All reads and writes go directly to SharedPreferences via `SearchHistoryCacheService`. Searches are recorded and the recent-queries list is displayed entirely offline. |

### Covered Scenarios

| Scenario | Behavior |
|----------|----------|
| **No internet** | Health Score uses locally cached products; Pinned Products and Search History operate normally from SharedPreferences. Connectivity banner is displayed. Pending CRUD operations remain queued in Hive. |
| **Intermittent connection** | `offlineQueueWatcherProvider` detects reconnection and drains the FIFO queue in creation-before-update order. After a successful sync, affected cache keys are invalidated and the Health Score can be recalculated with fresh data. |
| **Data conflicts** | Last Write Wins (LWW) by timestamp. The server is the source of truth for product data. Pinned Products and Search History are purely local and never subject to server-side conflicts. |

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

# 5. Local Storage Strategy

---

## 🟦 Flutter — Local Storage

### Three Independent Mechanisms

| Mechanism | Library | Use Case | Justification |
|-----------|---------|----------|---------------|
| **Hive** | `hive_flutter` | Structured API cache + offline queue | Fast binary I/O; ideal for serialized objects requiring key-based access |
| **SharedPreferences** | `shared_preferences` | JWT token, audit trail, BQ results, pinned products, search history | O(1) exact-key access; optimal for flat, small data without query needs |
| **cached_network_image** | `cached_network_image` | Product images | Automatic OS-native LRU disk cache with HTTP cache header support |

### Sprint 4 — Pinned Products (`LocalStoreService`)

`LocalStoreService` is a thin, purpose-built abstraction over SharedPreferences that encapsulates JSON serialization, enforces a consistent key-prefix convention (`inventaria_local_store_v1_`), and exposes typed read/write/delete operations. This design prevents key collisions with other SharedPreferences consumers in the app and makes the storage layer independently testable.

`PinnedProductsNotifier`, registered as an `AsyncNotifierProvider` via Riverpod, owns the in-memory set of pinned product IDs and coordinates all state transitions with the persistence layer. When the user toggles a product pin, the notifier applies the change optimistically to the in-memory set and then persists the updated set to SharedPreferences before returning. On cold start, the notifier hydrates its state from disk before the first frame, ensuring the pinned section is populated without a loading flash.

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
| Product images | `cached_network_image` | Disk | Automatic LRU; 800×800 px limit |

Both `LocalStoreService` and `SearchHistoryCacheService` are initialized at app startup in `main.dart`, before the widget tree is mounted.

---

## 🟧 Swift / iOS — Local Storage

### Storage Technologies

| Technology | Use |
|------------|-----|
| **SwiftData** (`@Model`, `@Relationship`) | Product catalog, stores, physical count sessions (Sprint 4) |
| **Actor + JSON** in Application Support | `WasteStore`, `PurchaseOrderStore` (Sprint 4) |
| **`UserDefaults` via `LocalKeyValueStore`** | Preferences and flags |
| **`URLCache`** | Backend HTTP responses |

SwiftData is used for structured relational data (catalog, count sessions). The actor-based JSON stores for Sprint 4 features provide thread-safe, fully offline persistence for shrinkage entries and purchase orders without requiring a full relational schema.

---

# 6. Multi-threading / Concurrency Strategy

---

## 🟦 Flutter — Concurrency

Flutter manages concurrency through three complementary mechanisms. No Isolate shares heap memory with another — communication happens exclusively via message passing with serialized data.

| Mechanism | When Used |
|-----------|-----------|
| `async/await` | All I/O operations — network, Hive, SharedPreferences |
| `compute()` — Isolate | CPU-intensive aggregations over large product catalogs |
| `Future.wait()` | Loading or computing multiple independent resources in parallel |

### Sprint 4 — Inventory Health Score via Isolates

`InventoryHealthService` defines four **top-level functions** — a requirement for `compute()`, which cannot capture closures — each responsible for one health dimension. The orchestration layer in `inventoryHealthProvider` fires all four `compute()` calls simultaneously and awaits their results with `Future.wait()`. Total wall-clock time equals the duration of the slowest analysis rather than their sum.

Every `HealthCard` records its own wall-clock time using a `Stopwatch`. The `_ConcurrencyBanner` widget then computes the sequential sum and compares it to the actual parallel total, displaying both values and their ratio as a live speedup metric observable by the user.

### Use Cases Summary

| Operation | Mechanism |
|-----------|-----------|
| REST API calls | `async/await` |
| Hive read/write (queue, cache) | `async/await` |
| SharedPreferences read/write | `async/await` |
| Stock aggregation by category | `compute()` → Isolate |
| Category distribution (BQ11) | `compute()` → Isolate |
| Near-expiry product scan | `compute()` → Isolate |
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

The `actor` keyword guarantees data-race-free access to `WasteStore` and `PurchaseOrderStore`. `withTaskGroup` in `StockCountService.reconcile` fans out the physical-count reconciliation by category in parallel, ensuring BQ9 computations complete in wall-clock time proportional to the slowest category rather than their sum.

---

# 7. Cache Strategy

---

## 🟦 Flutter — Cache

### Architecture Overview

The app implements a **Cache-Aside** pattern with two physical layers. Cache-Aside was chosen over Read-Through because it gives granular, event-driven invalidation control: after any successful write, only the specific affected key is evicted — no full cache purge is needed, and unrelated cached data remains valid.

### L1 — In-Memory LRU Cache

Built with a `LinkedHashMap` from `dart:collection`. Marking an entry as recently used removes and re-inserts it at the tail in amortized O(1). The eviction candidate is always the head — the entry that has gone longest without access.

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

`SearchHistoryCacheService` is a dedicated SharedPreferences-backed store that records every product search of two or more characters. Each entry captures the raw query string, the ISO-8601 timestamp, and the number of results returned. The service maintains a rolling window of the 20 most recent entries; when a new search is added and the cap is reached, the oldest entry is automatically evicted. All reads and writes are O(1) over the fixed-size list.

On the products screen, the service is consulted whenever the search field is empty, rendering a "recent searches" section with one-tap replay of any past query.

### TTL by Resource Type

| Resource | TTL | Rationale |
|----------|-----|-----------|
| Products | 5 minutes | Frequently updated; short TTL keeps data fresh |
| Alerts | 3 minutes | Time-sensitive; requires high freshness |
| Dashboard | 10 minutes | Aggregated; changes less frequently |
| BQ results | 12 hours | Computationally expensive; recalculated sparingly |
| **Search History** | No TTL — cap of 20 entries | Behavioral log; entries never expire but oldest is evicted when the cap is reached |
| **Inventory Health Score** | Recomputed on demand | Analysis always runs on the cached product data; no separate TTL needed |

### Cache Invalidation

Invalidation is **event-driven**: after any successful write, `InventoryNotifier` evicts only the specific key affected (e.g., `CacheKeys.products`). Unrelated cached data remains valid, and no unnecessary API calls are triggered.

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

The BQ10 cache uses a **fingerprint-based invalidation** strategy: the cache key encodes the dataset signature (`count + lastTimestamp + windowDays`), so any new shrinkage entry produces a different key and automatically bypasses the stale result. Explicit invalidation is also triggered on write via `WasteStore`, giving two complementary safety nets. The `fromCache` flag exposed in `WasteReportCard` makes cache behavior transparent to developers during testing.

---

# 8. Micro-optimization Strategy

---

## 🟦 Flutter — Micro-optimizations

Profiling tool: **Flutter DevTools — Performance tab** (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.

---

### Optimization 1 — Scoping the Animated Rebuild to the Score Ring

**Before:** The entire content of `InventoryHealthScreen` — including all four `HealthCard` widgets, the concurrency banner, the status chips, and the section header — was nested inside a single `AnimatedBuilder` keyed to the ring animation controller. Because `AnimatedBuilder` marks its entire subtree as dirty on every tick, the framework rebuilt all of those widgets at 60 fps for the full 1,200 ms duration of the animation, regardless of whether they depended on the animation value at all.

> *(Profiler — before: frame build times 18–22 ms during animation)*

**After:** The `AnimatedBuilder` scope was narrowed to only the `_ScoreRing` widget, which is the sole consumer of the animation's interpolated value. The outer `ListView` is wrapped in a simple `Opacity` and `Transform.translate` that sample the animation value once per frame without triggering a full subtree rebuild. Child widgets that do not depend on the animation — the cards, the banner, the chips — are built exactly once and remain stable for the lifetime of the screen.

> *(Profiler — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)*

---

### Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller

**Before:** Each `HealthCard` subscribed to the global ring animation controller via its own `AnimatedBuilder` to drive the `LinearProgressIndicator`. This created four additional listeners on the same controller, causing four additional subtree rebuilds on every animation tick for the full 1,200 ms — even after the ring had finished animating and the progress bars had reached their final values.

> *(Profiler — before: widget rebuild count for `_HealthCard` subtrees during animation)*

**After:** Each progress bar is driven by an independent `TweenAnimationBuilder<double>` with its own 850 ms duration and `easeOutCubic` curve. Once the tween completes, the builder is garbage-collected and no further rebuilds occur for that widget. The four cards now animate staggered and independently, each ceasing to consume rebuild budget the moment its own animation ends.

> *(Profiler — after: widget rebuild count reduced to 51 rebuilds per card, each scoped to a single widget)*

---

### Optimization 3 — `const` Constructors for Statically Configured Sub-widgets

**Before:** Several internal widgets — `_AmbientGlow`, `_StatusPill`, `_MetricTile`, and `_StatusChip` — were instantiated with `new` at every parent rebuild. Because their properties are fixed at construction time and never change during the screen's lifetime, this caused the Flutter element tree to diff them on every rebuild unnecessarily.

**After:** All widgets whose properties are fixed at build time are declared with `const` constructors and instantiated with the `const` keyword. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes that can never change. This is the lowest-cost optimization available — it requires no architectural change and is enforced at compile time.

> *(Profiler — after: element tree diff time for `_ConcurrencyBanner` and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)*

---

## 🟧 Swift / iOS — Micro-optimizations

Profiling tool: **Xcode Instruments** (Time Profiler + Allocations), 10-second recordings per flow on the iPhone 17 simulator.

---

### Optimization A — Cached `NumberFormatter`

**Hot-path:** Every `ProductRow`, every BQ cell, and every total reuses `Double.currencyFormatted` and `Int.formatted`. Each call was **instantiating a new `NumberFormatter`** — expensive because it internally loads ICU/`Locale`.

**Before** (`Utils/Extensions.swift`):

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

**Result:**
- `NumberFormatter` allocations in the catalog (200 products): **~600 → 2** per full scroll.
- Catalog list render time: **−18 %** (Time Profiler).

---

### Optimization B — `LazyVStack` + Stable `id:` in BQs

**Hot-path:** `BusinessQuestionsView` mounted all cards with a flat `VStack` inside the `ScrollView` → SwiftUI evaluated the body of **every** card even if it was off-screen.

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

**Result:**
- Dashboard appearance time: **~420 ms → ~190 ms** on iPhone 12.
- CPU during scroll: **−35 %** (Time Profiler, main thread).

---

### Optimization C — Memoized `filteredProducts`

**Hot-path:** `InventoryView` filters `products` by search-text on every keystroke over all products.

**Before:**

```swift
var filteredProducts: [Product] {
    products.filter { $0.name.localizedCaseInsensitiveContains(searchText) }
}
```

**After** (lowercased prefix + cache):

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

**Result:**
- Per-keystroke filtering over 200 products: **~22 ms → ~4 ms**.
- No perceptible lag while typing.

### How We Profiled (iOS)

1. Open Xcode → **Product → Profile** (`⌘I`).
2. Select **Time Profiler** for CPU and **Allocations** for memory.
3. For each optimization: record 10 s navigating the relevant flow (scroll catalog / open BQs / type in search), review the call tree filtered by the `InventarIA` module, note `Self %` and `Allocations` before. Apply the change, repeat, and compare.
4. Captures saved in `docs/sprint4/profiling/{a,b,c}-{before,after}.png`.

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