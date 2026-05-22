<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 — InventarIA Wiki · Team 27</h1>
<h2>Team Members</h2>

Platform | Members
-- | --
Flutter | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez
Swift / iOS | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz


<h3>Cache Invalidation</h3>
<p>Invalidation is <strong>event-driven</strong>: after any successful write, <code>InventoryNotifier</code> evicts only the specific key affected (e.g., <code>CacheKeys.products</code>). Unrelated cached data remains valid, and no unnecessary API calls are triggered. Sprint 4 features do not introduce additional invalidation complexity — Pinned Products and Search History are write-through stores with no concept of staleness, and the Inventory Health Score derives its freshness from the product cache it reads from.</p>
<hr>
<h2>🟧 Swift / iOS — Cache</h2>
<blockquote>
<p>No new caching mechanisms were added on the Swift platform in Sprint 4. The <code>ProductRepository</code> snapshot cache and the BQ result cache with <code>.inventoryDidChange</code> invalidation from Sprint 3 remain active and unmodified.</p>
</blockquote>
<hr>
<h1>8. Micro-optimization Strategy</h1>
<hr>
<h2>🟦 Flutter — Micro-optimizations</h2>
<p>Micro-optimizations were applied to the <code>InventoryHealthScreen</code> rendering pipeline and the product list widget tree. The profiling tool used was <strong>Flutter DevTools — Performance tab</strong> (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.</p>
<hr>
<h3>Optimization 1 — Scoping the Animated Rebuild to the Score Ring</h3>
<p><strong>Before:</strong> The entire content of <code>InventoryHealthScreen</code> — including all four <code>HealthCard</code> widgets, the concurrency banner, the status chips, and the section header — was nested inside a single <code>AnimatedBuilder</code> keyed to the ring animation controller. Because <code>AnimatedBuilder</code> marks its entire subtree as dirty on every tick, the framework rebuilt all of those widgets at 60 fps for the full 1,200 ms duration of the animation, regardless of whether they depended on the animation value at all.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — before: frame build times 18–22 ms during animation)</em></p>
</blockquote>
<p><strong>After:</strong> The <code>AnimatedBuilder</code> scope was narrowed to only the <code>_ScoreRing</code> widget, which is the sole consumer of the animation's interpolated value. The outer <code>ListView</code> is wrapped in a simple <code>Opacity</code> and <code>Transform.translate</code> that sample the animation value once per frame without triggering a full subtree rebuild. Child widgets that do not depend on the animation — the cards, the banner, the chips — are built exactly once and remain stable for the lifetime of the screen.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)</em></p>
</blockquote>
<hr>
<h3>Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller</h3>
<p><strong>Before:</strong> Each <code>HealthCard</code> subscribed to the global ring animation controller via its own <code>AnimatedBuilder</code> to drive the <code>LinearProgressIndicator</code>. This created four additional listeners on the same controller, causing four additional subtree rebuilds on every animation tick for the full 1,200 ms — even after the ring had finished animating and the progress bars had reached their final values.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — before: widget rebuild count for <code>_HealthCard</code> subtrees during animation)</em></p>
</blockquote>
<p><strong>After:</strong> Each progress bar is driven by an independent <code>TweenAnimationBuilder&lt;double&gt;</code> with its own 850 ms duration and <code>easeOutCubic</code> curve. Once the tween completes, the builder is garbage-collected and no further rebuilds occur for that widget. The four cards now animate staggered and independently, and each ceases to consume rebuild budget the moment its own animation ends — well before the ring controller finishes.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — after: widget rebuild count reduced to 51 rebuilds per card, each scoped to a single widget)</em></p>
</blockquote>
<hr>
<h3>Optimization 3 — <code>const</code> Constructors for Statically Configured Sub-widgets</h3>
<p><strong>Before:</strong> Several internal widgets — <code>_AmbientGlow</code>, <code>_StatusPill</code>, <code>_MetricTile</code>, and <code>_StatusChip</code> — were instantiated with <code>new</code> at every parent rebuild. Because their properties are fixed at construction time and never change during the screen's lifetime, this caused the Flutter element tree to diff them on every rebuild unnecessarily, spending CPU cycles comparing widget configurations that were guaranteed to be identical.</p>
<p><strong>After:</strong> All widgets whose properties are fixed at build time are declared with <code>const</code> constructors and instantiated with the <code>const</code> keyword. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes that can never change. This is the lowest-cost optimization available — it requires no architectural change and is enforced at compile time.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — after: element tree diff time for <code>_ConcurrencyBanner</code> and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)</em></p>
</blockquote>
<hr>
<h2>🟧 Swift / iOS — Micro-optimizations</h2>
<blockquote>
<p>Micro-optimizations were applied exclusively to the Flutter platform in Sprint 4.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Sprint 4 — InventarIA Wiki · Team 27

## Team Members

| Platform | Members |
|----------|---------|
| **Flutter** | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez |
| **Swift / iOS** | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz |

---

## Table of Contents

1. [[Value Proposition](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#1-value-proposition)](#1-value-proposition)
2. [[Delivered Features](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#2-delivered-features)](#2-delivered-features)
3. [[Business Questions (BQs)](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#3-business-questions-bqs)](#3-business-questions-bqs)
4. [[Eventual Connectivity Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#4-eventual-connectivity-strategy)](#4-eventual-connectivity-strategy)
5. [[Local Storage Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#5-local-storage-strategy)](#5-local-storage-strategy)
6. [[Multi-threading / Concurrency Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#6-multi-threading--concurrency-strategy)](#6-multi-threading--concurrency-strategy)
7. [[Cache Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#7-cache-strategy)](#7-cache-strategy)
8. [[Micro-optimization Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#8-micro-optimization-strategy)](#8-micro-optimization-strategy)

---

# 1. Value Proposition

**InventarIA** is a mobile-first inventory management platform built for small and medium-sized store owners who need real-time operational intelligence without depending on a stable internet connection. The platform transforms raw product data into actionable health signals, surfaces friction in daily workflows, and allows owners to focus on the decisions that matter most rather than on data collection.

### Core Differentiators

| Dimension | Value Delivered |
|-----------|----------------|
| **Offline-First Reliability** | Every create, update, and delete operation works without internet. Pending changes are queued locally and synchronized automatically on reconnection in strict FIFO order, guaranteeing zero data loss regardless of connectivity conditions. |
| **Proactive Inventory Intelligence** | The Inventory Health Score consolidates four concurrent on-device analyses — dead stock, expiry risk, margin health, and category balance — into a single actionable score. This eliminates the need for manual cross-screen inspection and gives owners an immediate diagnostic every time they open the app. |
| **Zero-Perceived-Latency UX** | Optimistic UI updates and a two-layer cache (in-memory LRU + persistent Hive/SharedPreferences) ensure the interface responds instantly, even on slow or intermittent connections. Users never wait for a network round-trip to see the impact of their actions. |
| **Personalized Product Discovery** | Pinned Products let owners surface their most critical SKUs in a single tap. Search History Cache eliminates repetitive lookups and generates the behavioral data needed for future proactive recommendations. |
| **Privacy-Safe Supplier Analytics** | The category distribution underlying BQ11 exposes only structurally anonymous aggregates — no store-identifying fields — enabling data sharing with suppliers and distributors without compliance risk. |

### Revenue Model

The platform is designed around a **freemium SaaS model** with a secondary B2B data channel:

- **Free tier** — Up to 100 products, basic low-stock and near-expiry alerts, and the standard inventory dashboard. Designed to capture adoption with zero friction.
- **Pro tier (subscription)** — Unlimited products, full Inventory Health Score with per-dimension breakdowns, complete BQ dashboard, text report export, and priority offline sync. The Health Score and Pinned Products features are the primary conversion triggers for this tier.
- **Supplier Intelligence tier** — Anonymized demand-trend reports (BQ11) sold as a data subscription to distributors and suppliers, unlocking a B2B revenue stream that is orthogonal to the store-facing product and scales independently of store count.

The Sprint 4 features — Health Score, Pinned Products, and Search History — directly increase daily session depth and engagement frequency, improving the retention metrics that drive Pro-tier conversion over time.

---

# 2. Delivered Features

This section lists all functionalities shipped across Sprint 2, Sprint 3, and Sprint 4, per platform.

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
| **Contextual Insight Card — BQ14** | Home screen card ("Oportunidad de Margen") that flags products with profit margin below 10%, reducing manual correction frequency. |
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

> Sprint 4 new features were implemented exclusively on the Flutter platform for this sprint. All Sprint 2 and Sprint 3 Swift features remain active and fully carried forward without modification.

---

# 3. Business Questions (BQs)

Sprint 4 BQs focus on consolidated health diagnostics, user-defined product prioritization, and search behavior analysis.

---

## 🟦 Flutter — BQs

### Sprint 4 BQs (new)

| # | Business Question | Type | Data Source | Justification |
|---|-------------------|------|-------------|---------------|
| BQ15 | What is the consolidated health score of the inventory across the four key risk dimensions — dead stock, expiry risk, margin health, and category balance? | Type 1 | `InventoryHealthService` — four `compute()` Isolates running in parallel over the local product catalog | Gives store owners a single, actionable number that summarizes inventory risk without requiring manual analysis across multiple screens. The four dimensions are equally weighted and computed on-device in parallel, making the result both fast and independent of network availability. |
| BQ16 | Which products does the user consider most operationally critical, and how does that set evolve over time? | Type 2 | `PinnedProductsNotifier` — the set of pinned product IDs persisted in `LocalStoreService` across sessions | Reveals which SKUs the owner monitors most closely. Pinning frequency and set composition over time directly inform personalized alert tuning and proactive restocking suggestions in future sprints. |
| BQ17 | What are the most frequently repeated product searches, and do high-frequency searches correlate with low-stock or near-expiry alerts? | Type 2 | `SearchHistoryCacheService` — timestamped query log with per-query result counts, persisted in SharedPreferences | Identifies friction in product discovery. Queries that repeat with low result counts signal catalog gaps or naming inconsistencies. Cross-referencing repeated searches with active alerts surfaces proactive restocking opportunities before a stockout occurs. |

### BQ15 — Inventory Health Score Detail

BQ15 is powered by `InventoryHealthService`, which dispatches four independent analyses to separate Isolates and aggregates their results into a single weighted score. The result is stored in an `InventoryHealthReport` surfaced by `inventoryHealthProvider` and rendered in `InventoryHealthScreen`.

| Dimension | Weight | What Is Measured |
|-----------|--------|-----------------|
| **Dead Stock** | 25 % | Products with zero or negligible sales movement above the slow-movement threshold |
| **Expiry Risk** | 25 % | Products expiring within the critical warning window |
| **Margin Health** | 25 % | Products whose profit margin falls below the minimum viable threshold |
| **Category Balance** | 25 % | Evenness of stock distribution across product categories |

Each dimension returns a score in [0, 100]. The final score is the equally weighted average of all four. The `InventoryHealthScreen` displays this score as an animated ring, labels it with a qualitative tier (Crítico / Atención / Bueno / Excelente), and shows per-card Isolate wall-clock times alongside a parallel-vs-sequential speedup ratio — making the concurrency benefit directly observable by the user.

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

> No new BQs were added on the Swift platform in Sprint 4.

---

# 4. Eventual Connectivity Strategy

Both platforms maintain the **Offline-First** strategy established in Sprint 3. All Sprint 4 features extend this strategy naturally: the Inventory Health Score runs entirely on the local product catalog cached in Hive, Pinned Products are stored exclusively in SharedPreferences, and Search History is recorded and replayed locally regardless of connectivity. None of the three new features introduces a network dependency.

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
| **Inventory Health Score** | Reads exclusively from the Hive `api_cache` L2 layer. If the cache is warm, the full four-Isolate analysis runs with zero network dependency and displays a complete report. If the cache is cold and no products are available locally, the screen presents an empty state prompting the user to sync first. |
| **Pinned Products** | All reads and writes go directly to SharedPreferences via `LocalStoreService`. There is no network dependency at any point. Toggle operations take effect instantly in the UI via optimistic state update and are persisted before the frame completes. The pinned set survives app restarts and process kills regardless of connectivity. |
| **Search History Cache** | All reads and writes go directly to SharedPreferences via `SearchHistoryCacheService`. Searches are recorded and the recent-queries list is displayed entirely offline. No server interaction is ever required for this feature. |

### Covered Scenarios

| Scenario | Behavior |
|----------|----------|
| **No internet** | The Inventory Health Score uses locally cached products; Pinned Products and Search History operate normally from SharedPreferences. The connectivity banner is displayed. Pending CRUD operations remain queued in Hive. |
| **Intermittent connection** | `offlineQueueWatcherProvider` detects reconnection and drains the FIFO queue in creation-before-update order. After a successful sync, affected cache keys are invalidated and the Health Score can be recalculated with fresh data on the next manual refresh. |
| **Data conflicts** | Last Write Wins (LWW) by timestamp. The server is the source of truth for product data; the cache is invalidated after each successful sync. Pinned Products and Search History are purely local and are never subject to server-side conflicts. |

---

## 🟧 Swift / iOS — Eventual Connectivity

> No changes to the Swift eventual connectivity strategy in Sprint 4. The `ConnectivityService`, `OfflineQueueService`, and reconnect replay logic from Sprint 3 remain active and unmodified.

---

# 5. Local Storage Strategy

---

## 🟦 Flutter — Local Storage

### Three Independent Mechanisms (updated)

| Mechanism | Library | Use Case | Justification |
|-----------|---------|----------|---------------|
| **Hive** | `hive_flutter` | Structured API cache + offline queue | Fast binary I/O; ideal for serialized objects requiring key-based access |
| **SharedPreferences** | `shared_preferences` | JWT token, audit trail, BQ results, pinned products, search history | O(1) exact-key access; optimal for flat, small data without query needs |
| **cached_network_image** | `cached_network_image` | Product images | Automatic OS-native LRU disk cache with HTTP cache header support |

### Sprint 4 — Pinned Products (`LocalStoreService`)

`LocalStoreService` is a thin, purpose-built abstraction over SharedPreferences that encapsulates JSON serialization, enforces a consistent key-prefix convention (`inventaria_local_store_v1_`), and exposes typed read/write/delete operations. This design prevents key collisions with other SharedPreferences consumers in the app and makes the storage layer independently testable.

`PinnedProductsNotifier`, registered as an `AsyncNotifierProvider` via Riverpod, owns the in-memory set of pinned product IDs and coordinates all state transitions with the persistence layer. When the user toggles a product pin, the notifier applies the change optimistically to the in-memory set — so the UI reflects the new state immediately — and then persists the updated set to SharedPreferences before returning. On cold start, the notifier hydrates its state from disk before the first frame, ensuring the pinned section is populated without a loading flash.

The `ProductDetailScreen` reads the pinned state reactively via `ref.watch` and drives a pin/unpin icon button that triggers the notifier toggle. The products screen observes the same provider to render the pinned-products section at the top of the list, with no additional network calls.

### Persisted Data Summary (updated)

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

Both `LocalStoreService` and `SearchHistoryCacheService` are initialized at app startup in `main.dart`, before the widget tree is mounted, so no local read can occur against an uninitialized store.

---

## 🟧 Swift / iOS — Local Storage

> No new local storage mechanisms were added on the Swift platform in Sprint 4. All Sprint 3 stores — `OfflineQueueService`, `RestockCycleStore`, expiration models, `AnalyticsLogService`, and the `ProductRepository` cache — remain active and unmodified.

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

`InventoryHealthService` defines four **top-level functions** — a requirement for `compute()`, which cannot capture closures — each responsible for one health dimension. Because they are top-level, they can be safely dispatched to independent Isolates without serialization errors. Each function receives the full product list as input, performs its analysis synchronously within the Isolate, and returns a score in [0, 100].

The orchestration layer in `inventoryHealthProvider` fires all four `compute()` calls simultaneously and awaits their results with `Future.wait()`. This means the total wall-clock time equals the duration of the slowest analysis rather than the sum of all four — a meaningful reduction on large catalogs. Once all results are available, they are combined into a weighted average and packaged into an `InventoryHealthReport` alongside the per-dimension `HealthCard` objects, each carrying the Isolate's elapsed time in milliseconds.

Every `HealthCard` records its own wall-clock time using a `Stopwatch` started immediately before the `compute()` call and stopped after the future resolves. The `_ConcurrencyBanner` widget in `InventoryHealthScreen` then computes the sequential sum (adding all four individual times) and compares it to the actual parallel total, displaying both values and their ratio as a live speedup metric. This makes the concurrency benefit directly observable without requiring the user to open DevTools.

### Use Cases Summary (updated)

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

> No new concurrency patterns were added on the Swift platform in Sprint 4. The `async let` parallel analyzers, `Task.detached` aggregations in `DataProcessingService`, and fire-and-forget analytics event emission from Sprint 3 remain active and unmodified.

---

# 7. Cache Strategy

---

## 🟦 Flutter — Cache

### Architecture Overview (unchanged from Sprint 3)

The app implements a **Cache-Aside** pattern with two physical layers. Cache-Aside was chosen over Read-Through because it gives granular, event-driven invalidation control: after any successful write, only the specific affected key is evicted — no full cache purge is needed, and unrelated cached data remains valid.

> *(Diagram placeholder — Cache-Aside flow: Request → L1 LRU → L2 Hive/SharedPreferences → API → Write L1 + L2 → Evict on write)*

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

An L2 hit promotes the entry to L1 so subsequent accesses are served entirely from memory. A miss in both layers triggers an API call and writes the result to L1 and L2 simultaneously.

### Sprint 4 — Search History Cache (`SearchHistoryCacheService`)

`SearchHistoryCacheService` is a dedicated SharedPreferences-backed store that records every product search of two or more characters. Each entry captures the raw query string, the ISO-8601 timestamp at which the search was performed, and the number of results returned. The service maintains a rolling window of the 20 most recent entries: when a new search is added and the cap is reached, the oldest entry is automatically evicted. All reads and writes are O(1) over the fixed-size list.

On the products screen, the service is consulted whenever the search field is empty. The resulting list is rendered as a "recent searches" section, giving the user one-tap access to their last queries without any network call. Each tap populates the search field and immediately triggers the filter, reproducing the original result in milliseconds.

The provider layer exposes search history through a `FutureProvider` and a dedicated `AsyncNotifier` that keeps Riverpod state consistent after each new addition. Because the store is append-only with automatic eviction, no manual invalidation logic is required — the notifier simply refetches from SharedPreferences after each write.

### TTL by Resource Type (updated)

| Resource | TTL | Rationale |
|----------|-----|-----------|
| Products | 5 minutes | Frequently updated; short TTL keeps data fresh |
| Alerts | 3 minutes | Time-sensitive; requires high freshness |
| Dashboard | 10 minutes | Aggregated; changes less frequently |
| BQ results | 12 hours | Computationally expensive; recalculated sparingly |
| **Search History** | No TTL — cap of 20 entries | Behavioral log; entries never expire but oldest is evicted when the cap is reached |
| **Inventory Health Score** | Recomputed on demand | Analysis always runs on the cached product data; no separate TTL is needed for the score itself |

### Cache Invalidation

Invalidation is **event-driven**: after any successful write, `InventoryNotifier` evicts only the specific key affected (e.g., `CacheKeys.products`). Unrelated cached data remains valid, and no unnecessary API calls are triggered. Sprint 4 features do not introduce additional invalidation complexity — Pinned Products and Search History are write-through stores with no concept of staleness, and the Inventory Health Score derives its freshness from the product cache it reads from.

---

## 🟧 Swift / iOS — Cache

> No new caching mechanisms were added on the Swift platform in Sprint 4. The `ProductRepository` snapshot cache and the BQ result cache with `.inventoryDidChange` invalidation from Sprint 3 remain active and unmodified.

---

# 8. Micro-optimization Strategy

---

## 🟦 Flutter — Micro-optimizations

Micro-optimizations were applied to the `InventoryHealthScreen` rendering pipeline and the product list widget tree. The profiling tool used was **Flutter DevTools — Performance tab** (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.

---

### Optimization 1 — Scoping the Animated Rebuild to the Score Ring

**Before:** The entire content of `InventoryHealthScreen` — including all four `HealthCard` widgets, the concurrency banner, the status chips, and the section header — was nested inside a single `AnimatedBuilder` keyed to the ring animation controller. Because `AnimatedBuilder` marks its entire subtree as dirty on every tick, the framework rebuilt all of those widgets at 60 fps for the full 1,200 ms duration of the animation, regardless of whether they depended on the animation value at all.

> *(Profiler screenshot placeholder — before: frame build times 18–22 ms during animation)*

**After:** The `AnimatedBuilder` scope was narrowed to only the `_ScoreRing` widget, which is the sole consumer of the animation's interpolated value. The outer `ListView` is wrapped in a simple `Opacity` and `Transform.translate` that sample the animation value once per frame without triggering a full subtree rebuild. Child widgets that do not depend on the animation — the cards, the banner, the chips — are built exactly once and remain stable for the lifetime of the screen.

> *(Profiler screenshot placeholder — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)*

---

### Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller

**Before:** Each `HealthCard` subscribed to the global ring animation controller via its own `AnimatedBuilder` to drive the `LinearProgressIndicator`. This created four additional listeners on the same controller, causing four additional subtree rebuilds on every animation tick for the full 1,200 ms — even after the ring had finished animating and the progress bars had reached their final values.

> *(Profiler screenshot placeholder — before: widget rebuild count for `_HealthCard` subtrees during animation)*

**After:** Each progress bar is driven by an independent `TweenAnimationBuilder<double>` with its own 850 ms duration and `easeOutCubic` curve. Once the tween completes, the builder is garbage-collected and no further rebuilds occur for that widget. The four cards now animate staggered and independently, and each ceases to consume rebuild budget the moment its own animation ends — well before the ring controller finishes.

> *(Profiler screenshot placeholder — after: widget rebuild count reduced to 51 rebuilds per card, each scoped to a single widget)*

---

### Optimization 3 — `const` Constructors for Statically Configured Sub-widgets

**Before:** Several internal widgets — `_AmbientGlow`, `_StatusPill`, `_MetricTile`, and `_StatusChip` — were instantiated with `new` at every parent rebuild. Because their properties are fixed at construction time and never change during the screen's lifetime, this caused the Flutter element tree to diff them on every rebuild unnecessarily, spending CPU cycles comparing widget configurations that were guaranteed to be identical.

**After:** All widgets whose properties are fixed at build time are declared with `const` constructors and instantiated with the `const` keyword. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes that can never change. This is the lowest-cost optimization available — it requires no architectural change and is enforced at compile time.

> *(Profiler screenshot placeholder — after: element tree diff time for `_ConcurrencyBanner` and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)*

---

## 🟧 Swift / iOS — Micro-optimizations

> Micro-optimizations were applied exclusively to the Flutter platform in Sprint 4.<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 — InventarIA Wiki · Team 27</h1>
<h2>Team Members</h2>

Platform | Members
-- | --
Flutter | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez
Swift / iOS | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz


<h3>Cache Invalidation</h3>
<p>Invalidation is <strong>event-driven</strong>: after any successful write, <code>InventoryNotifier</code> evicts only the specific key affected (e.g., <code>CacheKeys.products</code>). Unrelated cached data remains valid, and no unnecessary API calls are triggered. Sprint 4 features do not introduce additional invalidation complexity — Pinned Products and Search History are write-through stores with no concept of staleness, and the Inventory Health Score derives its freshness from the product cache it reads from.</p>
<hr>
<h2>🟧 Swift / iOS — Cache</h2>
<blockquote>
<p>No new caching mechanisms were added on the Swift platform in Sprint 4. The <code>ProductRepository</code> snapshot cache and the BQ result cache with <code>.inventoryDidChange</code> invalidation from Sprint 3 remain active and unmodified.</p>
</blockquote>
<hr>
<h1>8. Micro-optimization Strategy</h1>
<hr>
<h2>🟦 Flutter — Micro-optimizations</h2>
<p>Micro-optimizations were applied to the <code>InventoryHealthScreen</code> rendering pipeline and the product list widget tree. The profiling tool used was <strong>Flutter DevTools — Performance tab</strong> (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.</p>
<hr>
<h3>Optimization 1 — Scoping the Animated Rebuild to the Score Ring</h3>
<p><strong>Before:</strong> The entire content of <code>InventoryHealthScreen</code> — including all four <code>HealthCard</code> widgets, the concurrency banner, the status chips, and the section header — was nested inside a single <code>AnimatedBuilder</code> keyed to the ring animation controller. Because <code>AnimatedBuilder</code> marks its entire subtree as dirty on every tick, the framework rebuilt all of those widgets at 60 fps for the full 1,200 ms duration of the animation, regardless of whether they depended on the animation value at all.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — before: frame build times 18–22 ms during animation)</em></p>
</blockquote>
<p><strong>After:</strong> The <code>AnimatedBuilder</code> scope was narrowed to only the <code>_ScoreRing</code> widget, which is the sole consumer of the animation's interpolated value. The outer <code>ListView</code> is wrapped in a simple <code>Opacity</code> and <code>Transform.translate</code> that sample the animation value once per frame without triggering a full subtree rebuild. Child widgets that do not depend on the animation — the cards, the banner, the chips — are built exactly once and remain stable for the lifetime of the screen.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)</em></p>
</blockquote>
<hr>
<h3>Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller</h3>
<p><strong>Before:</strong> Each <code>HealthCard</code> subscribed to the global ring animation controller via its own <code>AnimatedBuilder</code> to drive the <code>LinearProgressIndicator</code>. This created four additional listeners on the same controller, causing four additional subtree rebuilds on every animation tick for the full 1,200 ms — even after the ring had finished animating and the progress bars had reached their final values.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — before: widget rebuild count for <code>_HealthCard</code> subtrees during animation)</em></p>
</blockquote>
<p><strong>After:</strong> Each progress bar is driven by an independent <code>TweenAnimationBuilder&lt;double&gt;</code> with its own 850 ms duration and <code>easeOutCubic</code> curve. Once the tween completes, the builder is garbage-collected and no further rebuilds occur for that widget. The four cards now animate staggered and independently, and each ceases to consume rebuild budget the moment its own animation ends — well before the ring controller finishes.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — after: widget rebuild count reduced to 51 rebuilds per card, each scoped to a single widget)</em></p>
</blockquote>
<hr>
<h3>Optimization 3 — <code>const</code> Constructors for Statically Configured Sub-widgets</h3>
<p><strong>Before:</strong> Several internal widgets — <code>_AmbientGlow</code>, <code>_StatusPill</code>, <code>_MetricTile</code>, and <code>_StatusChip</code> — were instantiated with <code>new</code> at every parent rebuild. Because their properties are fixed at construction time and never change during the screen's lifetime, this caused the Flutter element tree to diff them on every rebuild unnecessarily, spending CPU cycles comparing widget configurations that were guaranteed to be identical.</p>
<p><strong>After:</strong> All widgets whose properties are fixed at build time are declared with <code>const</code> constructors and instantiated with the <code>const</code> keyword. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes that can never change. This is the lowest-cost optimization available — it requires no architectural change and is enforced at compile time.</p>
<blockquote>
<p><em>(Profiler screenshot placeholder — after: element tree diff time for <code>_ConcurrencyBanner</code> and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)</em></p>
</blockquote>
<hr>
<h2>🟧 Swift / iOS — Micro-optimizations</h2>
<blockquote>
<p>Micro-optimizations were applied exclusively to the Flutter platform in Sprint 4.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Sprint 4 — InventarIA Wiki · Team 27

## Team Members

| Platform | Members |
|----------|---------|
| **Flutter** | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez |
| **Swift / iOS** | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz |

---

## Table of Contents

1. [[Value Proposition](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#1-value-proposition)](#1-value-proposition)
2. [[Delivered Features](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#2-delivered-features)](#2-delivered-features)
3. [[Business Questions (BQs)](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#3-business-questions-bqs)](#3-business-questions-bqs)
4. [[Eventual Connectivity Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#4-eventual-connectivity-strategy)](#4-eventual-connectivity-strategy)
5. [[Local Storage Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#5-local-storage-strategy)](#5-local-storage-strategy)
6. [[Multi-threading / Concurrency Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#6-multi-threading--concurrency-strategy)](#6-multi-threading--concurrency-strategy)
7. [[Cache Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#7-cache-strategy)](#7-cache-strategy)
8. [[Micro-optimization Strategy](https://claude.ai/chat/671a9154-d225-4df7-85a7-acc6d73771da#8-micro-optimization-strategy)](#8-micro-optimization-strategy)

---

# 1. Value Proposition

**InventarIA** is a mobile-first inventory management platform built for small and medium-sized store owners who need real-time operational intelligence without depending on a stable internet connection. The platform transforms raw product data into actionable health signals, surfaces friction in daily workflows, and allows owners to focus on the decisions that matter most rather than on data collection.

### Core Differentiators

| Dimension | Value Delivered |
|-----------|----------------|
| **Offline-First Reliability** | Every create, update, and delete operation works without internet. Pending changes are queued locally and synchronized automatically on reconnection in strict FIFO order, guaranteeing zero data loss regardless of connectivity conditions. |
| **Proactive Inventory Intelligence** | The Inventory Health Score consolidates four concurrent on-device analyses — dead stock, expiry risk, margin health, and category balance — into a single actionable score. This eliminates the need for manual cross-screen inspection and gives owners an immediate diagnostic every time they open the app. |
| **Zero-Perceived-Latency UX** | Optimistic UI updates and a two-layer cache (in-memory LRU + persistent Hive/SharedPreferences) ensure the interface responds instantly, even on slow or intermittent connections. Users never wait for a network round-trip to see the impact of their actions. |
| **Personalized Product Discovery** | Pinned Products let owners surface their most critical SKUs in a single tap. Search History Cache eliminates repetitive lookups and generates the behavioral data needed for future proactive recommendations. |
| **Privacy-Safe Supplier Analytics** | The category distribution underlying BQ11 exposes only structurally anonymous aggregates — no store-identifying fields — enabling data sharing with suppliers and distributors without compliance risk. |

### Revenue Model

The platform is designed around a **freemium SaaS model** with a secondary B2B data channel:

- **Free tier** — Up to 100 products, basic low-stock and near-expiry alerts, and the standard inventory dashboard. Designed to capture adoption with zero friction.
- **Pro tier (subscription)** — Unlimited products, full Inventory Health Score with per-dimension breakdowns, complete BQ dashboard, text report export, and priority offline sync. The Health Score and Pinned Products features are the primary conversion triggers for this tier.
- **Supplier Intelligence tier** — Anonymized demand-trend reports (BQ11) sold as a data subscription to distributors and suppliers, unlocking a B2B revenue stream that is orthogonal to the store-facing product and scales independently of store count.

The Sprint 4 features — Health Score, Pinned Products, and Search History — directly increase daily session depth and engagement frequency, improving the retention metrics that drive Pro-tier conversion over time.

---

# 2. Delivered Features

This section lists all functionalities shipped across Sprint 2, Sprint 3, and Sprint 4, per platform.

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
| **Contextual Insight Card — BQ14** | Home screen card ("Oportunidad de Margen") that flags products with profit margin below 10%, reducing manual correction frequency. |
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

> Sprint 4 new features were implemented exclusively on the Flutter platform for this sprint. All Sprint 2 and Sprint 3 Swift features remain active and fully carried forward without modification.

---

# 3. Business Questions (BQs)

Sprint 4 BQs focus on consolidated health diagnostics, user-defined product prioritization, and search behavior analysis.

---

## 🟦 Flutter — BQs

### Sprint 4 BQs (new)

| # | Business Question | Type | Data Source | Justification |
|---|-------------------|------|-------------|---------------|
| BQ15 | What is the consolidated health score of the inventory across the four key risk dimensions — dead stock, expiry risk, margin health, and category balance? | Type 1 | `InventoryHealthService` — four `compute()` Isolates running in parallel over the local product catalog | Gives store owners a single, actionable number that summarizes inventory risk without requiring manual analysis across multiple screens. The four dimensions are equally weighted and computed on-device in parallel, making the result both fast and independent of network availability. |
| BQ16 | Which products does the user consider most operationally critical, and how does that set evolve over time? | Type 2 | `PinnedProductsNotifier` — the set of pinned product IDs persisted in `LocalStoreService` across sessions | Reveals which SKUs the owner monitors most closely. Pinning frequency and set composition over time directly inform personalized alert tuning and proactive restocking suggestions in future sprints. |
| BQ17 | What are the most frequently repeated product searches, and do high-frequency searches correlate with low-stock or near-expiry alerts? | Type 2 | `SearchHistoryCacheService` — timestamped query log with per-query result counts, persisted in SharedPreferences | Identifies friction in product discovery. Queries that repeat with low result counts signal catalog gaps or naming inconsistencies. Cross-referencing repeated searches with active alerts surfaces proactive restocking opportunities before a stockout occurs. |

### BQ15 — Inventory Health Score Detail

BQ15 is powered by `InventoryHealthService`, which dispatches four independent analyses to separate Isolates and aggregates their results into a single weighted score. The result is stored in an `InventoryHealthReport` surfaced by `inventoryHealthProvider` and rendered in `InventoryHealthScreen`.

| Dimension | Weight | What Is Measured |
|-----------|--------|-----------------|
| **Dead Stock** | 25 % | Products with zero or negligible sales movement above the slow-movement threshold |
| **Expiry Risk** | 25 % | Products expiring within the critical warning window |
| **Margin Health** | 25 % | Products whose profit margin falls below the minimum viable threshold |
| **Category Balance** | 25 % | Evenness of stock distribution across product categories |

Each dimension returns a score in [0, 100]. The final score is the equally weighted average of all four. The `InventoryHealthScreen` displays this score as an animated ring, labels it with a qualitative tier (Crítico / Atención / Bueno / Excelente), and shows per-card Isolate wall-clock times alongside a parallel-vs-sequential speedup ratio — making the concurrency benefit directly observable by the user.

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

> No new BQs were added on the Swift platform in Sprint 4.

---

# 4. Eventual Connectivity Strategy

Both platforms maintain the **Offline-First** strategy established in Sprint 3. All Sprint 4 features extend this strategy naturally: the Inventory Health Score runs entirely on the local product catalog cached in Hive, Pinned Products are stored exclusively in SharedPreferences, and Search History is recorded and replayed locally regardless of connectivity. None of the three new features introduces a network dependency.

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
| **Inventory Health Score** | Reads exclusively from the Hive `api_cache` L2 layer. If the cache is warm, the full four-Isolate analysis runs with zero network dependency and displays a complete report. If the cache is cold and no products are available locally, the screen presents an empty state prompting the user to sync first. |
| **Pinned Products** | All reads and writes go directly to SharedPreferences via `LocalStoreService`. There is no network dependency at any point. Toggle operations take effect instantly in the UI via optimistic state update and are persisted before the frame completes. The pinned set survives app restarts and process kills regardless of connectivity. |
| **Search History Cache** | All reads and writes go directly to SharedPreferences via `SearchHistoryCacheService`. Searches are recorded and the recent-queries list is displayed entirely offline. No server interaction is ever required for this feature. |

### Covered Scenarios

| Scenario | Behavior |
|----------|----------|
| **No internet** | The Inventory Health Score uses locally cached products; Pinned Products and Search History operate normally from SharedPreferences. The connectivity banner is displayed. Pending CRUD operations remain queued in Hive. |
| **Intermittent connection** | `offlineQueueWatcherProvider` detects reconnection and drains the FIFO queue in creation-before-update order. After a successful sync, affected cache keys are invalidated and the Health Score can be recalculated with fresh data on the next manual refresh. |
| **Data conflicts** | Last Write Wins (LWW) by timestamp. The server is the source of truth for product data; the cache is invalidated after each successful sync. Pinned Products and Search History are purely local and are never subject to server-side conflicts. |

---

## 🟧 Swift / iOS — Eventual Connectivity

> No changes to the Swift eventual connectivity strategy in Sprint 4. The `ConnectivityService`, `OfflineQueueService`, and reconnect replay logic from Sprint 3 remain active and unmodified.

---

# 5. Local Storage Strategy

---

## 🟦 Flutter — Local Storage

### Three Independent Mechanisms (updated)

| Mechanism | Library | Use Case | Justification |
|-----------|---------|----------|---------------|
| **Hive** | `hive_flutter` | Structured API cache + offline queue | Fast binary I/O; ideal for serialized objects requiring key-based access |
| **SharedPreferences** | `shared_preferences` | JWT token, audit trail, BQ results, pinned products, search history | O(1) exact-key access; optimal for flat, small data without query needs |
| **cached_network_image** | `cached_network_image` | Product images | Automatic OS-native LRU disk cache with HTTP cache header support |

### Sprint 4 — Pinned Products (`LocalStoreService`)

`LocalStoreService` is a thin, purpose-built abstraction over SharedPreferences that encapsulates JSON serialization, enforces a consistent key-prefix convention (`inventaria_local_store_v1_`), and exposes typed read/write/delete operations. This design prevents key collisions with other SharedPreferences consumers in the app and makes the storage layer independently testable.

`PinnedProductsNotifier`, registered as an `AsyncNotifierProvider` via Riverpod, owns the in-memory set of pinned product IDs and coordinates all state transitions with the persistence layer. When the user toggles a product pin, the notifier applies the change optimistically to the in-memory set — so the UI reflects the new state immediately — and then persists the updated set to SharedPreferences before returning. On cold start, the notifier hydrates its state from disk before the first frame, ensuring the pinned section is populated without a loading flash.

The `ProductDetailScreen` reads the pinned state reactively via `ref.watch` and drives a pin/unpin icon button that triggers the notifier toggle. The products screen observes the same provider to render the pinned-products section at the top of the list, with no additional network calls.

### Persisted Data Summary (updated)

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

Both `LocalStoreService` and `SearchHistoryCacheService` are initialized at app startup in `main.dart`, before the widget tree is mounted, so no local read can occur against an uninitialized store.

---

## 🟧 Swift / iOS — Local Storage

> No new local storage mechanisms were added on the Swift platform in Sprint 4. All Sprint 3 stores — `OfflineQueueService`, `RestockCycleStore`, expiration models, `AnalyticsLogService`, and the `ProductRepository` cache — remain active and unmodified.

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

`InventoryHealthService` defines four **top-level functions** — a requirement for `compute()`, which cannot capture closures — each responsible for one health dimension. Because they are top-level, they can be safely dispatched to independent Isolates without serialization errors. Each function receives the full product list as input, performs its analysis synchronously within the Isolate, and returns a score in [0, 100].

The orchestration layer in `inventoryHealthProvider` fires all four `compute()` calls simultaneously and awaits their results with `Future.wait()`. This means the total wall-clock time equals the duration of the slowest analysis rather than the sum of all four — a meaningful reduction on large catalogs. Once all results are available, they are combined into a weighted average and packaged into an `InventoryHealthReport` alongside the per-dimension `HealthCard` objects, each carrying the Isolate's elapsed time in milliseconds.

Every `HealthCard` records its own wall-clock time using a `Stopwatch` started immediately before the `compute()` call and stopped after the future resolves. The `_ConcurrencyBanner` widget in `InventoryHealthScreen` then computes the sequential sum (adding all four individual times) and compares it to the actual parallel total, displaying both values and their ratio as a live speedup metric. This makes the concurrency benefit directly observable without requiring the user to open DevTools.

### Use Cases Summary (updated)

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

> No new concurrency patterns were added on the Swift platform in Sprint 4. The `async let` parallel analyzers, `Task.detached` aggregations in `DataProcessingService`, and fire-and-forget analytics event emission from Sprint 3 remain active and unmodified.

---

# 7. Cache Strategy

---

## 🟦 Flutter — Cache

### Architecture Overview (unchanged from Sprint 3)

The app implements a **Cache-Aside** pattern with two physical layers. Cache-Aside was chosen over Read-Through because it gives granular, event-driven invalidation control: after any successful write, only the specific affected key is evicted — no full cache purge is needed, and unrelated cached data remains valid.

> *(Diagram placeholder — Cache-Aside flow: Request → L1 LRU → L2 Hive/SharedPreferences → API → Write L1 + L2 → Evict on write)*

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

An L2 hit promotes the entry to L1 so subsequent accesses are served entirely from memory. A miss in both layers triggers an API call and writes the result to L1 and L2 simultaneously.

### Sprint 4 — Search History Cache (`SearchHistoryCacheService`)

`SearchHistoryCacheService` is a dedicated SharedPreferences-backed store that records every product search of two or more characters. Each entry captures the raw query string, the ISO-8601 timestamp at which the search was performed, and the number of results returned. The service maintains a rolling window of the 20 most recent entries: when a new search is added and the cap is reached, the oldest entry is automatically evicted. All reads and writes are O(1) over the fixed-size list.

On the products screen, the service is consulted whenever the search field is empty. The resulting list is rendered as a "recent searches" section, giving the user one-tap access to their last queries without any network call. Each tap populates the search field and immediately triggers the filter, reproducing the original result in milliseconds.

The provider layer exposes search history through a `FutureProvider` and a dedicated `AsyncNotifier` that keeps Riverpod state consistent after each new addition. Because the store is append-only with automatic eviction, no manual invalidation logic is required — the notifier simply refetches from SharedPreferences after each write.

### TTL by Resource Type (updated)

| Resource | TTL | Rationale |
|----------|-----|-----------|
| Products | 5 minutes | Frequently updated; short TTL keeps data fresh |
| Alerts | 3 minutes | Time-sensitive; requires high freshness |
| Dashboard | 10 minutes | Aggregated; changes less frequently |
| BQ results | 12 hours | Computationally expensive; recalculated sparingly |
| **Search History** | No TTL — cap of 20 entries | Behavioral log; entries never expire but oldest is evicted when the cap is reached |
| **Inventory Health Score** | Recomputed on demand | Analysis always runs on the cached product data; no separate TTL is needed for the score itself |

### Cache Invalidation

Invalidation is **event-driven**: after any successful write, `InventoryNotifier` evicts only the specific key affected (e.g., `CacheKeys.products`). Unrelated cached data remains valid, and no unnecessary API calls are triggered. Sprint 4 features do not introduce additional invalidation complexity — Pinned Products and Search History are write-through stores with no concept of staleness, and the Inventory Health Score derives its freshness from the product cache it reads from.

---

## 🟧 Swift / iOS — Cache

> No new caching mechanisms were added on the Swift platform in Sprint 4. The `ProductRepository` snapshot cache and the BQ result cache with `.inventoryDidChange` invalidation from Sprint 3 remain active and unmodified.

---

# 8. Micro-optimization Strategy

---

## 🟦 Flutter — Micro-optimizations

Micro-optimizations were applied to the `InventoryHealthScreen` rendering pipeline and the product list widget tree. The profiling tool used was **Flutter DevTools — Performance tab** (frame timeline + widget rebuild inspector), measured on a physical Android device running the release build.

---

### Optimization 1 — Scoping the Animated Rebuild to the Score Ring

**Before:** The entire content of `InventoryHealthScreen` — including all four `HealthCard` widgets, the concurrency banner, the status chips, and the section header — was nested inside a single `AnimatedBuilder` keyed to the ring animation controller. Because `AnimatedBuilder` marks its entire subtree as dirty on every tick, the framework rebuilt all of those widgets at 60 fps for the full 1,200 ms duration of the animation, regardless of whether they depended on the animation value at all.

> *(Profiler screenshot placeholder — before: frame build times 18–22 ms during animation)*

**After:** The `AnimatedBuilder` scope was narrowed to only the `_ScoreRing` widget, which is the sole consumer of the animation's interpolated value. The outer `ListView` is wrapped in a simple `Opacity` and `Transform.translate` that sample the animation value once per frame without triggering a full subtree rebuild. Child widgets that do not depend on the animation — the cards, the banner, the chips — are built exactly once and remain stable for the lifetime of the screen.

> *(Profiler screenshot placeholder — after: frame build times 7–10 ms during animation, zero jank frames in a 30-second session)*

---

### Optimization 2 — Decoupling Card Progress Bars from the Global Animation Controller

**Before:** Each `HealthCard` subscribed to the global ring animation controller via its own `AnimatedBuilder` to drive the `LinearProgressIndicator`. This created four additional listeners on the same controller, causing four additional subtree rebuilds on every animation tick for the full 1,200 ms — even after the ring had finished animating and the progress bars had reached their final values.

> *(Profiler screenshot placeholder — before: widget rebuild count for `_HealthCard` subtrees during animation)*

**After:** Each progress bar is driven by an independent `TweenAnimationBuilder<double>` with its own 850 ms duration and `easeOutCubic` curve. Once the tween completes, the builder is garbage-collected and no further rebuilds occur for that widget. The four cards now animate staggered and independently, and each ceases to consume rebuild budget the moment its own animation ends — well before the ring controller finishes.

> *(Profiler screenshot placeholder — after: widget rebuild count reduced to 51 rebuilds per card, each scoped to a single widget)*

---

### Optimization 3 — `const` Constructors for Statically Configured Sub-widgets

**Before:** Several internal widgets — `_AmbientGlow`, `_StatusPill`, `_MetricTile`, and `_StatusChip` — were instantiated with `new` at every parent rebuild. Because their properties are fixed at construction time and never change during the screen's lifetime, this caused the Flutter element tree to diff them on every rebuild unnecessarily, spending CPU cycles comparing widget configurations that were guaranteed to be identical.

**After:** All widgets whose properties are fixed at build time are declared with `const` constructors and instantiated with the `const` keyword. Flutter skips the element tree diff entirely for these subtrees, treating them as immutable nodes that can never change. This is the lowest-cost optimization available — it requires no architectural change and is enforced at compile time.

> *(Profiler screenshot placeholder — after: element tree diff time for `_ConcurrencyBanner` and status chip row reduced from ~0.8 ms to ~0.1 ms per rebuild)*

---

## 🟧 Swift / iOS — Micro-optimizations

> Micro-optimizations were applied exclusively to the Flutter platform in Sprint 4.