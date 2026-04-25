<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 3 — InventarIA Wiki · Team 27</h1>
<h2>Team Members</h2>

Platform | Members
-- | --
Flutter | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez
Swift / iOS | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz


<h3>Swift Team Contributions</h3>
<p><strong>Santiago Orduz</strong> implemented the <code>ProductRepository</code> cache enhancement that backs BQ inputs when offline.</p>
<p><strong>Juan Felipe Ledesma</strong> implemented the BQ result cache in <code>BusinessQuestionsViewModel</code> and the <code>.inventoryDidChange</code>-driven invalidation logic.</p>
<p><strong>Angel Peñaranda</strong> implemented per-card caching in <code>InventoryInsightsViewModel</code> for BQ3 and BQ4 results.</p></body></html><!--EndFragment-->
</body>
</html># Sprint 3 — InventarIA Wiki · Team 27

## Team Members

| Platform | Members |
|----------|---------|
| **Flutter** | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez |
| **Swift / iOS** | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz |

---

## Table of Contents

1. [Delivered Features](#1-delivered-features)
2. [Business Questions (BQs)](#2-business-questions-bqs)
3. [Eventual Connectivity Strategy](#3-eventual-connectivity-strategy)
4. [Local Storage Strategy](#4-local-storage-strategy)
5. [Multi-threading / Concurrency Strategy](#5-multi-threading--concurrency-strategy)
6. [Cache Strategy](#6-cache-strategy)
---

# 1. Delivered Features

This section lists all functionalities shipped across Sprint 2 and Sprint 3, per platform.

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

### Sprint 3 Features (new)

| Feature | Description |
|---------|-------------|
| **Offline-First Operation** | All CRUD operations work without internet; changes are queued and synced automatically on reconnection. |
| **Optimistic UI Updates** | Local state updates immediately in the UI before the server confirms the operation, eliminating perceived latency. |
| **Persistent Offline Queue** | A Hive-backed FIFO queue that survives app kills and drains in strict creation-before-update order on reconnection. |
| **Two-Layer Cache (L1 + L2)** | In-memory LRU cache (L1) backed by Hive/SharedPreferences (L2) with per-resource TTLs and event-driven invalidation. |
| **BQ Dashboard** | A dedicated screen displaying all Business Question cards, refreshed concurrently and computed on-device. |
| **BQ Cache Service** | Persists Claude-computed BQ results with a 12-hour TTL, isolated under a dedicated key prefix. |
| **Pipeline Latency Logger** | `PipelineLogger` singleton measuring ingestion, storage, processing, and computation stage durations for BQ1. |
| **Usage Tracking Service** | Tracks screen views, alert responses, barcode vs. manual entry events, and feature access frequency. |
| **Contextual Insight Card — BQ14** | Home screen card ("Oportunidad de Margen") that flags products with profit margin below 10%, reducing manual correction frequency. |
| **Anonymized Supplier Report — BQ11** | Category distribution computed without store-identifying fields, forming a privacy-safe supplier-facing trend view rendered as a pie chart. |
| **Connectivity Banner** | Visual indicator shown to the user whenever the app is operating in offline mode. |
| **Isolate-Based Aggregations** | CPU-intensive BQ computations run in separate Isolates via `compute()` to keep the UI thread at 60 fps. |

---

## 🟧 Swift / iOS — Feature List

### Sprint 2 Features (carried forward)

| Feature | Description |
|---------|-------------|
| **Authentication** | JWT-based login with session persistence. |
| **Product Management** | Full CRUD for inventory products including all metadata fields. |
| **Barcode Scanning** | Camera-based barcode scanning for fast product lookup and entry. |
| **Inventory Dashboard** | Home screen with stock summary, alert counts, and recent product activity. |
| **Inventory Alerts** | Low-stock and near-expiry alerts with actionable response tracking. |
| **Analytics Screen** | Category distribution and stock-level analytics views. |
| **Manual Inventory Correction** | Stock adjustment with correction event tracking. |
| **REST API Integration** | Full backend integration covering all CRUD endpoints. |

### Sprint 3 Features (new)

| Feature | Description |
|---------|-------------|
| **Offline-First Operation** | Full CRUD without internet; changes are queued and synced on reconnection. |
| **Persistent Offline Queue** | `OfflineQueueService` + `QueuedOperation` survives process termination and replays in FIFO order. |
| **Reconnect Replay** | Handlers registered at startup automatically drain the queue when connectivity is restored. |
| **BQ Dashboard — 8 Cards** | `BusinessQuestionsView` displays eight BQ cards, refreshed concurrently and backed by on-device analyzers. |
| **BQ2 — Inventory Valuation** | Real-time on-device valuation of the full inventory catalog, rendered in `InventoryValuationCard`. |
| **BQ6 — Peak Activity Hours** | Histogram of user activity by hour of day, computed from product creation and interaction events. |
| **Restock Cycle Analyzer** | `RestockCycleAnalyzer` + `RestockCycleStore` measure days between low-stock alert and restock for BQ3. |
| **Expiration Insights Analyzer** | `ExpirationInsightsAnalyzer` tracks prioritization decisions on near-expiry products for BQ4. |
| **DataProcessingService** | Runs multi-source aggregations for BQ5, BQ7, and BQ8 in detached tasks off the main thread. |
| **Analytics Log Service** | Emits and persists analytics events (scan, navigation, BQ entry, product creation) for BQ computation. |
| **Pipeline Latency Sampling** | `ProductRepository` enhancement that samples ingestion-to-persistence latency for BQ1. |
| **Connectivity Banner** | Offline banner in `BusinessQuestionsView` informing the user that numbers come from the last local snapshot. |
| **Concurrent View-Model Refresh** | BQ cards refresh across three view-models in parallel on screen appear and pull-to-refresh. |
| **Wall-Clock Footer per Card** | Each BQ card displays its computation wall-clock time, making multi-threading benefits observable. |

---

# 2. Business Questions (BQs)

Sprint 3 BQs focus on system performance, user retention, operational efficiency, privacy-safe data sharing, and proactive margin optimization.

---

## 🟦 Flutter — BQs

### Implemented BQs

| # | Business Question | Type | Data Source | Justification |
|---|-------------------|------|-------------|---------------|
| BQ1 | What is the average latency between receiving an inventory event and its persistence in the database? | Type 1 | `PipelineLogger` — in-memory stage records | Evaluates system performance and ensures the app delivers reliable, timely inventory data. |
| BQ3 | For a user who receives a low-stock alert, how many days pass before they restock the specific product? | Type 2 | `UsageTrackingService` — alert timestamps vs. product update timestamps | Provides actionable insight to improve alert timing and prevent stockouts. |
| BQ4 | For a user notified of a near-expiry product, which products do they mark as prioritized for sale or removal? | Type 2 | `InventoryAlert` (nearExpiry) + user actions on product detail screen | Supports immediate action to reduce waste; directly backs daily operational decisions. |
| BQ5 | Which screens or actions does the user visit most during peak business hours? | Type 2 | `ScreenTrackerMixin → UsageTrackingService.trackScreenView()` | Reveals the most operationally efficient features, guiding shortcuts and suggestions. |
| BQ7 | How does barcode scanning vs. manual entry affect inventory accuracy over the last 30 days? | Type 2 | Manual correction tracking events + scan screen events | Informs feature improvements and scanning recommendations to boost accuracy. |
| BQ8 | Which analytics features does the user access most in a week, and which are rarely used? | Type 2 | `ScreenTrackerMixin` — events from analytics, BQ, and usage insight screens | Guides targeted improvements and simplifies user flow based on real usage data. |
| BQ11 | What aggregated inventory demand trends can be shared with suppliers without exposing individual store data? | Type 4 | `DataProcessingService` — category distribution with no store-identifying fields | Only category label, item count, and percentage are included — structurally anonymous output suitable for supplier-facing trend reports, rendered as a pie chart on the Analytics screen. |
| BQ14 | For users with frequent manual corrections, which automated recommendations could reduce correction frequency? | Mixed | Insight engine + product profit margin data | Flags products with a profit margin below 10% as an actionable "Oportunidad de Margen" card on the home screen, proactively reducing the need for downstream manual price corrections. |

### BQ1 — Data Pipeline Detail (Type 1)

BQ1 measures real end-to-end latency using `PipelineLogger`, a singleton that records each stage with its duration via `Stopwatch`.
<img width="747" height="401" alt="business questions drawio" src="https://github.com/user-attachments/assets/828ebaf6-64c0-46d5-8138-1d9268cf2f37" />


| Stage | What is Measured |
|-------|-----------------|
| **Ingestion** | Time until HTTP receives the server response |
| **Storage** | Time for Hive or SharedPreferences to write data |
| **Processing** | Time for `DataProcessingService` to aggregate records |
| **Computation** | Time for BQ-specific calculations |

Results are cached in `BQCacheService` with a 12-hour TTL to avoid recomputation on every provider rebuild.

### BQ11 — Privacy Design

The category distribution powering BQ11 is computed with no store-identifying fields — only category label, item count, and percentage are exposed. This makes the output structurally anonymous and safe for supplier-facing reports regardless of catalog size.

### BQ14 — Insight Engine Design

The insight engine continuously evaluates products in the catalog. Any product whose profit margin falls below 10% is surfaced as a contextual card on the home screen. Because the recommendation is proactive and automated, users are nudged toward a price correction before they would otherwise detect and correct it manually — directly reducing the correction frequency that BQ7 measures.

---

## 🟧 Swift / iOS — BQs

### Implemented BQs

| # | Business Question | Type | Swift Implementation |
|---|-------------------|------|----------------------|
| BQ1 | What is the average latency between receiving an inventory event and its persistence in the database? | Type 1 | Latency is sampled inside `ProductRepository` as events flow from reception to persistence, exposed to the BQ dashboard via the analytics pipeline. |
| BQ2 | What is the current inventory valuation? | Type 2 | A valuation analyzer runs concurrently with BQ6 inside `BusinessQuestionsViewModel`, rendered in `InventoryValuationCard`. Cache invalidated when `InventoryViewModel` publishes `.inventoryDidChange`. |
| BQ3 | For a user who receives a low-stock alert, how many days pass before they restock? | Type 2 | `RestockCycleAnalyzer` + `RestockCycleStore` compute and persist the time between the low-stock signal and the next restock, exposed in `RestockCyclesCard` via `InventoryInsightsViewModel`. |
| BQ4 | For a user notified of a near-expiry product, which products do they prioritize for sale or removal? | Type 2 | `ExpirationInsightsAnalyzer` with `ExpirationUrgency` and `ExpirationAction` models feeds `ExpirationActionCard`, where users act on prioritization. |
| BQ5 | Which screens or actions does the user visit most during peak business hours? | Type 2 | Navigation events from `AnalyticsLogService` are aggregated by `DataProcessingService` in a detached task to feed the peak hours card. |
| BQ6 | When is the user most active in the app? | Type 2 | `InventoryViewModel.addProduct` emits a `.productCreated` event via `UsageTrackingService`; the resulting histogram renders in `PeakActivityHoursCard`. |
| BQ7 | How does barcode scanning vs. manual entry affect inventory accuracy over the last 30 days? | Type 2 | Scan and manual entry events from their respective flows are aggregated by `DataProcessingService` to compute the accuracy comparison. |
| BQ8 | Which analytics features does the user access most in a week, and which are rarely used? | Type 2 | BQ entry events are emitted each time the user opens the BQ screen; the histogram is computed in `DataProcessingService` and rendered in the corresponding card. |

`BusinessQuestionsView` is accessible from the **Analytics** tab, connects to three view-models for concurrent refreshes, and displays an offline banner so the user always knows when numbers originate from the last local snapshot.

### Swift Team Contributions

**Juan Felipe Ledesma** owns BQ2 and BQ6: implemented the concurrent valuation and peak hours analyzers, `BusinessQuestionsViewModel`, `BusinessQuestionsView` with the connectivity banner, and `InventoryValuationCard` / `PeakActivityHoursCard`. Also connected `InventoryViewModel.addProduct` to `UsageTrackingService` and delivered the integration mounting all eight cards on the dashboard.

**Angel Peñaranda** owns BQ3 and BQ4: implemented `InventoryInsightsViewModel`, `RestockCyclesCard`, `ExpirationActionCard`, and the backing models `ExpirationUrgency`, `ExpirationAction`, `ExpirationInsightsDashboard`.

**Santiago Orduz** owns the BQ1 / BQ5 / BQ7 / BQ8 backbone: implemented `DataProcessingService`, analytics event emission from scanning, navigation, and BQ entry, and the `ProductRepository` enhancement that samples BQ1 ingestion latency.

---

# 3. Eventual Connectivity Strategy

Both platforms adopt an **Offline-First** approach supplemented by a **persistent FIFO Retry Queue** and **immediate Optimistic Updates** on local state. Users can create, edit, and delete products without any internet connection. Operations are synced the moment connectivity is restored, in **strict FIFO order** — a creation `POST` always executes before an update `PATCH` for the same resource to preserve data consistency.

---

## 🟦 Flutter — Eventual Connectivity

### System Components

| Component | Role |
|-----------|------|
| **`ConnectivityService`** | Singleton wrapping `connectivity_plus`. Uses a broadcast `StreamController` so multiple listeners — the UI provider and the queue watcher — can subscribe without interference. Emits only on real state transitions to avoid duplicates. |
| **`connectivityProvider`** | A `StreamProvider.autoDispose<bool>` that delivers current state synchronously before delegating to the stream. Auto-disposes when no widgets are active, eliminating subscription memory leaks. |
| **`offlineQueueWatcherProvider`** | Listens for reconnection events and drains the queue automatically. Uses `ref.onDispose` to cancel its `StreamSubscription` safely when unmounted. |
<img width="1545" height="688" alt="diagrama" src="https://github.com/user-attachments/assets/5a10683a-be25-46d1-88d1-dad2f8e260df" />


### Optimistic Updates

`InventoryNotifier` updates local state before the server responds:

1. The change is reflected in the UI instantly.
2. If offline, the operation is enqueued in `OfflineQueueService`.
3. If online, the API call is attempted; on failure, the operation is also enqueued.
4. After a successful write, the affected cache key is invalidated.

### Offline Queue — `OfflineQueueService`

The queue is backed by a Hive box (`pending_ops`) and survives app restarts.

| Field | Description |
|-------|-------------|
| `id` | UUID v4 — primary key in the box |
| `type` | `addProduct` / `updateProduct` / `deleteProduct` / `recordSale` |
| `payload` | JSON-encoded operation data |
| `enqueuedAt` | ISO-8601 timestamp — FIFO ordering key |
| `retryCount` | Max 3 attempts; permanently discarded if exceeded |

Operations are sorted by `enqueuedAt` before execution, guaranteeing that a creation always precedes an update for the same resource.

### Covered Scenarios

| Scenario | Behavior |
|----------|----------|
| **No internet** | Operations enqueue in Hive. UI shows a badge with the pending operation count. Reads are served from local cache. |
| **Intermittent connection** | `offlineQueueWatcherProvider` detects reconnection and drains the queue in FIFO order. |
| **Data conflicts** | Last Write Wins (LWW) by timestamp. Server is the source of truth; cache is invalidated after each successful sync. |

---

## 🟧 Swift / iOS — Eventual Connectivity

### System Components

| Component | Role |
|-----------|------|
| **`ConnectivityService`** | A Swift actor that publishes an `AsyncStream` of network transitions (online ↔ offline) over `NWPathMonitor`. Single source of truth for the connectivity banner, queue triggers, and retry policies. |
| **`OfflineQueueService` + `QueuedOperation`** | Typed, persistent FIFO queue. Each `QueuedOperation` is self-describing (operation type + entity + timestamp), survives process termination, and replays in deterministic order. Covers full create / update / delete parity with the same strict FIFO ordering as the Flutter queue. |
| **Reconnect Replay** | Replay handlers registered at app startup. When connectivity is restored, queued operations re-execute in order; errors are re-routed to the queue. After a successful replay, the BQ valuation cache is invalidated via `.inventoryDidChange`. |

### Covered Scenarios

| Scenario | Behavior |
|----------|----------|
| **No internet** | Operations enqueue in `OfflineQueueService` (persists across process kill). `BusinessQuestionsView` shows an offline banner. Reads served from the repository cache. |
| **Intermittent connection** | The `ConnectivityService` stream triggers registered replay handlers, draining the FIFO queue against the live API. |
| **Data conflicts** | LWW by timestamp. Backend is source of truth; repository cache invalidated via `.inventoryDidChange` after each successful write. |

### Swift Team Contributions

**Santiago Orduz** owns the offline-first infrastructure: `ConnectivityService`, `OfflineQueueService` + `QueuedOperation`, wiring offline writes through the queue, update/delete parity, and bootstrapping replay handlers at startup.

**Juan Felipe Ledesma** integrated the connectivity stream into `BusinessQuestionsView` for the offline banner and aligned the BQ cache invalidation with the `.inventoryDidChange` signal emitted after replay.

**Angel Peñaranda** reviewed and merged the PRs that landed the offline services into main.

---

# 4. Local Storage Strategy

---

## 🟦 Flutter — Local Storage

### Three Independent Mechanisms

| Mechanism | Library | Use Case | Justification |
|-----------|---------|----------|---------------|
| **Hive** | `hive_flutter` | Structured API cache + offline queue | Fast binary I/O; ideal for serialized objects requiring key-based access |
| **SharedPreferences** | `shared_preferences` | JWT token, audit trail, BQ results | O(1) exact-key access; optimal for flat, small data without query needs |
| **cached_network_image** | `cached_network_image` | Product images | Automatic OS-native LRU disk cache with HTTP cache header support |

### Hive — Offline Queue and API Cache

**`pending_ops` box** stores serialized offline operations. Supports frequent writes per CRUD event and FIFO ordering by timestamp without SQL overhead.

**`api_cache` box** stores cache entries composed of payload + cache timestamp + TTL in milliseconds. This is the L2 layer of the two-layer cache system described in Section 6.

### SharedPreferences — Three Distinct Uses

| Service | Key Pattern | Contents |
|---------|-------------|----------|
| `PersistenceService` | `inventaria_*` | Stores, employees, audit trail (≤ 1,000 events), seed flag |
| `BQCacheService` | `inventaria_bq_cache_*` | Claude-computed BQ results with 12-hour TTL |
| `ApiService` | Single dedicated key | JWT authentication token |

### Persisted Data Summary

| Data | Mechanism | Scope | Justification |
|------|-----------|-------|---------------|
| Products, alerts, dashboard | Hive `api_cache` | Session + disk | API cache with per-resource TTL |
| Pending CRUD operations | Hive `pending_ops` | Disk — survives kill | Must survive app closure for reliable sync |
| JWT token | SharedPreferences | Disk | Plain string, single-key access |
| BQ results | SharedPreferences | Disk | Exact-key access; data under 50 KB |
| Audit trail | SharedPreferences | Disk | JSON array capped at 1,000 events |
| Product images | `cached_network_image` | Disk | Automatic LRU; 800×800 px limit |

---

## 🟧 Swift / iOS — Local Storage

### Domain-Specific Stores

iOS uses domain-specific stores where each BQ analyzer owns its optimized storage, rather than coupling unrelated write patterns into a single mechanism. This avoids contention between `RestockCycleStore` (frequent small writes) and the offline queue (critical writes with larger payloads).

| Data Type | Store / Component | Justification |
|-----------|-------------------|---------------|
| Pending offline operations | `OfflineQueueService` + `QueuedOperation` | Survives process termination; products created offline reach the backend after the next launch. |
| Restock cycles | `RestockCycleStore` — per-product log of alert and restock timestamps | Required input for `RestockCycleAnalyzer` (BQ3); enables fully offline BQ3 computation. |
| Expiration insights | `ExpirationUrgency`, `ExpirationAction`, `ExpirationInsightsDashboard` on-device models | Required input for `ExpirationInsightsAnalyzer` (BQ4); enables fully offline BQ4 computation. |
| Analytics event log | `AnalyticsEvent` instances via `PipelineLogger` (scan, manual entry, navigation, BQ entry) | Feeds BQ5, BQ6, BQ7, BQ8 continuously — even across a full week of offline use. |
| Repository cache snapshots | `ProductRepository` — recent product reads and metadata | Backs BQ inputs and the inventory tab without repeated network calls. |

### Swift Team Contributions

**Angel Peñaranda** implemented `RestockCycleStore` and the on-device expiration data models.

**Santiago Orduz** implemented persistence behind `OfflineQueueService`, the `PipelineLogger` + `AnalyticsLogService` event log, and the cache enhancement in `ProductRepository`.

**Juan Felipe Ledesma** consumes these stores from `BusinessQuestionsViewModel` and `InventoryViewModel`, and keeps the BQ valuation cache consistent via the `.inventoryDidChange` signal.

---

# 5. Multi-threading / Concurrency Strategy

---

## 🟦 Flutter — Concurrency

Flutter manages concurrency through three complementary mechanisms. No Isolate shares heap memory with another — communication happens via message passing with serialized data.

| Mechanism | When Used |
|-----------|-----------|
| `async/await` | All I/O operations — network, Hive, SharedPreferences |
| `compute()` — Isolate | CPU-intensive aggregations over large catalogs |
| `Future.wait()` | Loading multiple independent resources in parallel |

### async/await — Non-Blocking I/O

Every interaction with the network, Hive, and SharedPreferences is asynchronous. No I/O operation runs on the UI (raster) thread, guaranteeing consistent 60 fps. Riverpod's `AsyncValue.guard` is used in notifiers to automatically map exceptions to `AsyncError` state, replacing verbose manual try/catch blocks.

### Isolates via compute() — CPU-Intensive Processing

`DataProcessingService` exposes async aggregation methods that delegate computation to a clean Isolate. Domain models are serialized to flat maps before being sent, avoiding shared-heap serialization errors. Aggregations that run in Isolates:

- Stock aggregation by category
- Category distribution computation (feeds BQ11 pie chart)
- Near-expiry product scan

### Future.wait() — Parallel Loading

`InventoryNotifier` loads products, alerts, and the dashboard concurrently at initialization. Total time equals the slowest endpoint (~150 ms) instead of the sequential sum of all three (~290 ms), reducing initial load time by approximately 48%.

### Use Cases Summary

| Operation | Mechanism |
|-----------|-----------|
| REST API calls | `async/await` |
| Hive read/write (queue, cache) | `async/await` |
| SharedPreferences read/write | `async/await` |
| Stock aggregation by category | `compute()` → Isolate |
| Category distribution (BQ11) | `compute()` → Isolate |
| Near-expiry product scan | `compute()` → Isolate |
| Initial inventory load (3 endpoints) | `Future.wait()` |
| Connectivity stream | `StreamProvider.autoDispose` + `ref.onDispose` |

---

## 🟧 Swift / iOS — Concurrency

The Swift app uses **Swift Structured Concurrency** (`async/await`, `Task`, `Task.detached`) to keep the UI responsive while heavy work runs off the main thread. The three patterns map conceptually to Flutter's:

| Flutter Pattern | Swift Equivalent |
|-----------------|-----------------|
| `Future.wait()` | Parallel `async let` groups |
| `compute()` — Isolate | `Task.detached` — outside the structured hierarchy |
| `async/await` | `async/await` |

### Concurrent BQ Analyzers

`BusinessQuestionsViewModel` runs the BQ2 (valuation) and BQ6 (peak hours) analyzers concurrently using `async let`, awaiting both results before publishing the merged view-model state. `InventoryInsightsViewModel` applies the same pattern to BQ3 and BQ4. On `BusinessQuestionsView.onAppear` and on pull-to-refresh, all three view-models refresh in parallel. Each card exposes a wall-clock footer so the multi-threading benefit is directly observable from the UI.

### Detached Aggregation Pipeline

`DataProcessingService` runs BQ5, BQ7, and BQ8 aggregations in `Task.detached` tasks so they never inherit the priority or actor isolation of the calling context, preventing the BQ dashboard from blocking the main thread or competing with UI rendering.

### Fire-and-Forget Analytics Logging

`InventoryViewModel.addProduct` emits events via `UsageTrackingService` in a `Task.detached` with `.utility` QoS, so logging never delays the user's creation flow. The same pattern applies to scan, navigation, and BQ entry events from `AnalyticsLogService`.

### Use Cases Summary

| Use Case | Swift Implementation |
|----------|----------------------|
| BQ2 + BQ6 refresh | `async let` inside `BusinessQuestionsViewModel` |
| BQ3 + BQ4 refresh | `async let` inside `InventoryInsightsViewModel` |
| BQ5 / BQ7 / BQ8 aggregation | `Task.detached` inside `DataProcessingService` |
| Analytics event emission | `Task.detached` from `AnalyticsLogService` + `UsageTrackingService` |
| Initial refresh of three view-models | Parallel tasks in `BusinessQuestionsView.onAppear` |

### Swift Team Contributions

**Juan Felipe Ledesma** implemented the concurrent BQ2 / BQ6 analyzers in `BusinessQuestionsViewModel`, the parallel screen-appear refresh, and the detached `UsageTrackingService` integration in `InventoryViewModel.addProduct`.

**Santiago Orduz** implemented `DataProcessingService` with its detached aggregations and the detached analytics event emission from scan, navigation, and BQ entry call sites.

**Angel Peñaranda** implemented `InventoryInsightsViewModel`, running BQ3 and BQ4 refreshes concurrently and dispatching them in parallel with the other view-models on appear and pull-to-refresh.

---

# 6. Cache Strategy

---

## 🟦 Flutter — Cache
### Image Loading Flow (UI-Level Cache Behavior)

The following diagram represents the flow of how product images are loaded and displayed in the mobile application, incorporating caching and fallback mechanisms.

The process starts with a `Product` entity as input. The system first validates whether the product contains a valid image URL. If no URL is available, the UI immediately displays a category icon as a fallback, avoiding unnecessary network requests.

If a valid URL exists, the application attempts to load the image using a cached network image mechanism. During the initial load, a loading indicator (spinner) is displayed to improve user experience.

Once the loading process completes, two outcomes are possible: if the image is successfully retrieved, it is rendered on screen and stored locally for future reuse; if an error occurs (e.g., network failure or invalid URL), the system falls back to displaying the category icon instead.

This flow ensures robustness, minimizes perceived latency through caching, and guarantees that the UI never displays broken or empty image states.
<img width="1408" height="768" alt="product_cache" src="https://github.com/user-attachments/assets/66311ee6-c56c-4ae4-975e-d33b57ddbd0d" />


### Architecture Overview

The app implements a **Cache-Aside** pattern with two physical layers. Cache-Aside was chosen over Read-Through because it gives granular, event-driven invalidation control: after any successful write, only the specific affected key is evicted — no full cache purge needed.

```mermaid
flowchart TD
    A([🔍 Data Request]) --> B

    subgraph L1["  L1 — In-Memory LRU Cache  "]
        B{"Key exists\n& not expired?"}
    end

    B -- HIT --> Z([✅ Return Data])

    B -- "MISS / EXPIRED" --> C

    subgraph L2["  L2 — Persistent Cache · Hive & SharedPreferences  "]
        C{"Key exists\n& not expired?"}
    end

    C -- HIT --> D([⬆️ Promote to L1])
    D --> Z

    C -- MISS --> E([🌐 Call API / Claude])
    E --> F([💾 Write to L1 + L2])
    F --> Z

    subgraph INV["  Cache Invalidation  "]
        G([✏️ Successful Write]) --> H([🗑️ Evict affected key\nfrom L1 + L2])
    end

    style L1 fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f,font-weight:bold
    style L2 fill:#dcfce7,stroke:#22c55e,color:#14532d,font-weight:bold
    style INV fill:#fef9c3,stroke:#eab308,color:#713f12,font-weight:bold
    style A fill:#e0e7ff,stroke:#6366f1,color:#1e1b4b
    style Z fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style E fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    style F fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style G fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style H fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
```

### L1 — In-Memory LRU Cache

Built with a `LinkedHashMap` from `dart:collection`. Marking an entry as "recently used" removes and re-inserts it at the tail in amortized O(1). The eviction candidate is always the head — the entry that has gone longest without access.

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
| SharedPreferences `inventaria_bq_cache_*` | Claude-computed BQ results — survives restarts |

An L2 hit promotes the entry to L1 so subsequent accesses are served entirely from memory. A miss in both layers triggers an API call and writes the result to L1 and L2 simultaneously.

### TTL by Resource Type

| Resource | TTL | Rationale |
|----------|-----|-----------|
| Products | 5 minutes | Frequently updated; short TTL keeps data fresh |
| Alerts | 3 minutes | Time-sensitive; requires high freshness |
| Dashboard | 10 minutes | Aggregated; changes less frequently |
| BQ results | 12 hours | Computationally expensive via Claude API; recalculated sparingly |

### Cache Invalidation

Invalidation is **event-driven**: after any successful write, `InventoryNotifier` evicts only the specific key affected (e.g., `CacheKeys.products`). Unrelated cached data remains valid, and no unnecessary API calls are triggered.

---

## 🟧 Swift / iOS — Cache

### Strategy

The iOS app uses **repository-level caching** where `ProductRepository` holds recent product reads and metadata in memory. This snapshot backs both BQ computations and the inventory tab, preventing redundant network calls for data that has not changed since the last fetch.

### BQ Result Cache

BQ results are cached per-card after each computation. The cache is invalidated when `InventoryViewModel` publishes the `.inventoryDidChange` notification — after a product is created, updated, deleted, or after the offline queue is drained and replayed. This ensures the dashboard never displays stale numbers following a sync.

### Cache Invalidation Signal

`.inventoryDidChange` is the central invalidation mechanism across all view-models:

| Trigger | Effect |
|---------|--------|
| Product created / updated / deleted | Repository cache + BQ valuation cache invalidated |
| Offline queue successfully replayed | Full cache invalidation via `.inventoryDidChange` |
| Pull-to-refresh | All three view-models re-fetch and re-compute concurrently |

### Swift Team Contributions

**Santiago Orduz** implemented the `ProductRepository` cache enhancement that backs BQ inputs when offline.

**Juan Felipe Ledesma** implemented the BQ result cache in `BusinessQuestionsViewModel` and the `.inventoryDidChange`-driven invalidation logic.

**Angel Peñaranda** implemented per-card caching in `InventoryInsightsViewModel` for BQ3 and BQ4 results.

## Ethics Video


Below you will find the **Ethics Video – Sprint 2**, where the team presents the ethical analysis developed during the sprint, structured around responsibility, social impact, environmental sustainability, and product-level ethical implications.



[![Ethics Video – Sprint 2](https://img.youtube.com/vi/jhsk2PdflPQ/0.jpg)](https://youtu.be/eMkNZmO4UOU)* 
