# Sprint 3 — InventarIA Wiki

**Team 27 · Flutter**

---

## Team Members & Contributions

Each team member contributed across **all five technical areas** of the sprint. The table below reflects primary ownership of specific sub-tasks within each area, not exclusive responsibility over any section.

| Member | Business Questions | Connectivity | Local Storage | Concurrency | Cache |
|--------|-------------------|--------------|---------------|-------------|-------|
| Borbon Holguin, Luis Alfredo | BQ1 · BQ8 | `ConnectivityService` + broadcast stream design | Hive box schema (`api_cache`, `pending_ops`) | `compute()` Isolate implementation | `LRUCache<K,V>` core implementation |
| Torres Lopez, Daniel Felipe | BQ3 · BQ4 | Optimistic Updates + `InventoryNotifier` integration | `SharedPreferences` (`PersistenceService`, audit trail) | `async/await` patterns + `AsyncValue.guard` | `CacheService` L1 + L2 two-layer architecture |
| Salcedo Suarez, Brayan Estiven | BQ5 · BQ7 | `OfflineQueueService` + FIFO drain logic | `CachedNetworkImage` integration | `Future.wait()` parallel loading | `BQCacheService` + TTL policies + invalidation strategy |

---

## Index
1. [Business Questions (BQs)](#1-business-questions-bqs)
2. [Eventual Connectivity Strategy](#2-eventual-connectivity-strategy)
3. [Local Storage Strategy](#3-local-storage-strategy)
4. [Multi-threading / Concurrency Strategy](#4-multi-threading--concurrency-strategy)
5. [Cache Strategy](#5-cache-strategy)

---

## 1. Business Questions (BQs)

This sprint introduces six Business Questions that measure system performance, user retention, and operational efficiency. BQ1 is the only Type 1 BQ — it queries an in-memory pipeline log computed at runtime. BQ3, BQ4, BQ5, BQ7, and BQ8 are Type 2 — they derive insights from persisted usage events recorded by `UsageTrackingService` and `ScreenTrackerMixin`.

**Luis Alfredo** led BQ1 and BQ8. BQ1 required designing the `PipelineLogger` singleton and integrating `Stopwatch` measurements at each pipeline stage; BQ8 required mapping screen-view events from `ScreenTrackerMixin` to identify analytical feature adoption patterns. **Daniel Felipe** led BQ3 and BQ4. Both questions required extending `UsageTrackingService` to persist alert timestamps and correlate them with subsequent product actions, demanding careful event schema design to avoid double-counting. **Brayan Estiven** led BQ5 and BQ7. BQ5 required implementing `ScreenTrackerMixin` as a reusable mixin to track peak-hour screen transitions without polluting individual widgets; BQ7 required adding a dedicated `trackManualInventoryCorrection()` call in the scan pipeline and comparing its event count against barcode events over a 30-day window.

Despite primary ownership, all three members reviewed and tested each other's BQ implementations, validated the `BQCacheService` TTL behavior together, and jointly integrated BQ results into the `business_questions_screen` UI.

### Implemented BQs

| # | Business Question | Type | Data Source | Business Justification |
|---|-------------------|------|-------------|------------------------|
| BQ1 | What is the average latency between receiving an inventory event and persisting it to the database? | Type 1 | `PipelineLogger.shared.all` — in-memory per-stage records | Directly measures system reliability. If storage latency spikes, inventory data becomes stale before the user can act on it, leading to stock decisions based on incorrect figures. |
| BQ3 | For a user who receives a low-stock alert, how many days pass before they restock that specific product? | Type 2 | `UsageTrackingService` — alert timestamps vs. product update timestamps | Measures alert effectiveness. A long gap indicates the alert is being dismissed or ignored, which means the feature is not delivering value and the notification timing or copy needs redesign. |
| BQ4 | For a user notified of a near-expiry product, which products do they mark as prioritized for sale or removal? | Type 2 | `InventoryAlert` (type `nearExpiry`) + user actions in `product_detail_screen` | Tells the business which product categories generate the most waste risk. If the same categories repeatedly appear, it signals a purchasing or storage process problem the app can surface proactively. |
| BQ5 | Which screens or actions does the user visit most during their business peak hours? | Type 2 | `ScreenTrackerMixin` → `UsageTrackingService.trackScreenView()` | Reveals which features actually drive daily operations. This data directly informs UI prioritization — high-traffic screens during peak hours should have the fastest navigation path in future sprint iterations. |
| BQ7 | How does barcode scanning vs. manual entry affect inventory accuracy over the last 30 days? | Type 2 | `UsageTrackingService.trackManualInventoryCorrection()` + `ScanScreen` events | Manual entry correlates with higher correction rates. Quantifying this gap gives the team a business case for investing in scanner UX improvements and lets the app recommend barcode adoption to users with high correction rates. |
| BQ8 | Which analytical features (alerts, reports, recommendations) does the user access most in a week, and which ones almost never? | Type 2 | `ScreenTrackerMixin` — events from `business_questions_screen`, `analytics_screen`, `usage_insights_screen` | Prevents building features nobody uses. If a section consistently has near-zero traffic, it should be collapsed or removed from primary navigation to reduce cognitive load. |

### BQ1 Data Pipeline

BQ1 is the only Type 1 BQ in this sprint. It measures real per-stage latency using `PipelineLogger`, a singleton that records every pipeline operation with its duration via `Stopwatch`. **Luis Alfredo** implemented the logger and the averaging logic; **Daniel Felipe** integrated the guard calls at the API and storage layers; **Brayan Estiven** wired the results into `BQCacheService` with a 12-hour TTL to prevent recomputation on every provider rebuild.

```dart
// sprint3_bq_provider.dart — BQ1Notifier._computeLatencies()
Duration avg(PipelineStage stage) {
  final matching = records.where((r) => r.stage == stage && r.latency != Duration.zero);
  if (matching.isEmpty) return Duration.zero;
  final total = matching.fold<int>(0, (sum, r) => sum + r.latency.inMicroseconds);
  return Duration(microseconds: total ~/ matching.length);
}

final ingestion   = avg(PipelineStage.ingestion);   // HTTP receives response
final storage     = avg(PipelineStage.storage);      // Hive/SharedPreferences writes
final processing  = avg(PipelineStage.processing);   // DataProcessingService aggregates
final computation = avg(PipelineStage.computation);  // BQ calculations
```

---

## 2. Eventual Connectivity Strategy

The strategy is **Offline-First** complemented by a persistent **Retry Queue** in Hive and immediate **Optimistic Updates** on local state. The app treats local data as the primary source of truth: users can create, edit, and delete products without a connection. Operations are synchronized with the server as soon as connectivity is restored, in strict **FIFO order** to preserve consistency (a `POST` must execute before the `PATCH` of the same resource).

**Luis Alfredo** designed and implemented `ConnectivityService`, the broadcast stream architecture, and `connectivityProvider`. Choosing `StreamController.broadcast()` was a deliberate decision to allow both the UI provider and the queue watcher to subscribe independently without the stream being consumed by the first listener. **Daniel Felipe** implemented the Optimistic Update pattern inside `InventoryNotifier`, including the rollback-to-queue fallback path and the `CacheKeys.products` invalidation call after a successful sync. **Brayan Estiven** built `OfflineQueueService` end-to-end — the Hive schema for `OfflineOperation`, the FIFO drain algorithm, and the `offlineQueueWatcherProvider` that listens for reconnection events and triggers the drain automatically.

### System Components

```
ConnectivityService          ──broadcast Stream<bool>──►  connectivityProvider
      │                                                         │
      │                                                  offlineQueueWatcherProvider
      │                                                         │
      └──────────────────────────────────────────────►  InventoryNotifier
                                                               │
                                                    OfflineQueueService (Hive)
```

**`ConnectivityService`** — Singleton wrapping `connectivity_plus`. Uses `StreamController.broadcast()` so multiple listeners (UI provider and queue watcher) can subscribe without interference. Emits only on real state changes to avoid spurious rebuilds:

```dart
// connectivity_service.dart
_subscription = _connectivity.onConnectivityChanged.listen((results) {
  final online = _isConnected(results);
  if (online == _isOnline) return; // no real change — do not emit
  _isOnline = online;
  _controller.add(_isOnline);     // broadcast to all listeners
});
```

**`connectivityProvider`** — `StreamProvider.autoDispose<bool>` that yields the current state synchronously before delegating to the stream. `.autoDispose` ensures Riverpod cancels the subscription when no widgets are active, preventing memory leaks:

```dart
// connectivity_provider.dart
final connectivityProvider = StreamProvider.autoDispose<bool>((ref) async* {
  await ConnectivityService.shared.init();
  yield ConnectivityService.shared.isOnline;   // synchronous initial emit
  yield* ConnectivityService.shared.onConnectivityChanged;
});
```

**`offlineQueueWatcherProvider`** — Listens for reconnections and drains the queue automatically. Uses `ref.onDispose` to explicitly cancel the `StreamSubscription`:

```dart
// connectivity_provider.dart
final offlineQueueWatcherProvider = Provider.autoDispose<void>((ref) {
  StreamSubscription<bool>? sub;
  sub = ConnectivityService.shared.onConnectivityChanged.listen((isOnline) async {
    if (!isOnline) return;
    final executor = OfflineQueueExecutorRegistry.executor;
    if (executor == null) return;
    final count = await OfflineQueueService.shared.drainQueue(executor);
    debugPrint('[QueueWatcher] Queue drained — $count ops executed');
  });
  ref.onDispose(() => sub?.cancel()); // correct cancellation
});
```

### Optimistic Updates

`InventoryNotifier` applies optimistic updates: the local state reflects the change **immediately** before waiting for the server response. If the API call fails, the operation is enqueued for retry rather than rolling back the UI, which would feel disruptive to the user:

```dart
// inventory_provider.dart — updateProduct()

// 1. Optimistic update: immediately reflect the change in the UI
final s   = state.value!;
final idx = s.products.indexWhere((p) => p.id == product.id);
if (idx != -1) {
  final updated = [...s.products]..[idx] = product;
  _update((_) => s.copyWith(products: updated, ...));
}

// 2. Attempt to sync
if (!_connectivity.isOnline) {
  await _enqueueOp(OfflineOpType.updateProduct, productToSend.toBackendJson());
} else {
  try {
    await _api.patch('$kProducts/${product.id}', productToSend.toBackendJson());
    await _cache.invalidate(CacheKeys.products); // invalidate cache after success
  } catch (e) {
    await _enqueueOp(OfflineOpType.updateProduct, productToSend.toBackendJson());
  }
}
```

### Offline Queue (OfflineQueueService)

The queue persists in the Hive box `pending_ops`. Each `OfflineOperation` contains:

| Field | Description |
|-------|-------------|
| `id` | UUID v4 — primary key in the box |
| `type` | `addProduct \| updateProduct \| deleteProduct \| recordSale` |
| `payload` | JSON-encoded Map with operation data |
| `enqueuedAt` | ISO-8601 timestamp — used for FIFO ordering |
| `retryCount` | Integer; max 3 attempts; discarded if exceeded |

The drain is **FIFO** by `enqueuedAt` — guarantees a `POST` creation executes before a `PATCH` update of the same resource:

```dart
// offline_queue_service.dart — drainQueue()
final ops = _box.values
    .map((m) => OfflineOperation.fromJson(m))
    .toList()
  ..sort((a, b) => a.enqueuedAt.compareTo(b.enqueuedAt)); // strict FIFO

for (final op in ops) {
  try {
    await executor(op);
    await _box.delete(op.id);          // success → remove
  } catch (e) {
    final updated = op.withIncrementedRetry();
    if (updated.retryCount >= _maxRetries) {
      await _box.delete(op.id);        // max retries → discard
    } else {
      await _box.put(op.id, updated.toJson()); // retry later
    }
  }
}
```

### Covered Scenarios

| Scenario | Behavior |
|----------|----------|
| **No internet** | Operations are enqueued in Hive. UI shows a badge with `pendingOpsCount`. Reads are served from local cache. |
| **Intermittent connection** | `offlineQueueWatcherProvider` detects reconnection and drains the queue with the registered executor. |
| **Data conflicts** | **Last Write Wins (LWW)** strategy by timestamp. The server is the source of truth; cache is invalidated after each successful sync. |

---

## 3. Local Storage Strategy

The app uses three independent storage mechanisms, each chosen for a specific data shape and access pattern. This separation is intentional: combining everything into a single mechanism would either force unnecessarily heavy I/O for primitive values, or use an overly simple key-value store for structured objects requiring efficient iteration.

**Luis Alfredo** designed the Hive box schemas for `api_cache` and `pending_ops`, defining the `_CacheEntry` and `OfflineOperation` serialization contracts. **Daniel Felipe** implemented all three `SharedPreferences` use cases — `PersistenceService` (audit trail, stores, employees), `BQCacheService` (BQ result persistence), and the JWT token persistence in `ApiService`. He also wrote the audit trail trimming logic that caps the event array at 1,000 entries. **Brayan Estiven** integrated `CachedNetworkImage` across all product screens, set the 800×800 px disk cache limits, and replaced all previous `Image.network()` and `StatefulWidget`-based loading patterns with the stateless widget approach.

### Three Independent Mechanisms

| Mechanism | Library | Box / Key Prefix | Data Type | Justification |
|-----------|---------|-----------------|-----------|---------------|
| **Hive** | `hive_flutter` | `api_cache`, `pending_ops` | Structured API cache + offline queue | Fast binary I/O with no JOINs; ideal for serialized objects accessed by key with high write frequency |
| **SharedPreferences** | `shared_preferences` | `inventaria_*`, `inventaria_bq_cache_*` | Tokens, audit trail, BQ results | O(1) exact-key access with no queries; optimal for small flat primitives and JSON strings under 50 KB |
| **cached_network_image** | `cached_network_image` | OS-native cache directory | Product images | Automatic LRU disk cache managed by the OS with HTTP Cache-Control header support; zero boilerplate state management |

### Hive — Offline Queue and API Cache

**Box `pending_ops`** — Stores serialized `OfflineOperation`. Supports frequent writes (every offline CRUD) and FIFO ordering by timestamp without SQL queries. Must survive app kill — Hive's disk persistence is essential here, as `SharedPreferences` does not guarantee write ordering under concurrent access.

**Box `api_cache`** — Stores serialized `_CacheEntry` (payload + `cachedAt` + `ttlMs`). This is the L2 layer of `CacheService`. See Section 5 for the full read/write flow.

### SharedPreferences — Three Distinct Uses

**`PersistenceService`** — Local audit trail (`inventaria_audit_log`), stores, employees, and seed flag. The audit trail is maintained as a JSON array capped at 1,000 most-recent events. Trimming on every write keeps memory usage bounded without requiring a separate cleanup job:

```dart
// persistence_service.dart — logAuditEvent()
final events = await _loadList(_kAuditLog, AuditEvent.fromJson);
events.add(event);
final trimmed = events.length > 1000 ? events.sublist(events.length - 1000) : events;
await _saveList(_kAuditLog, trimmed, (e) => e.toJson());
```

**`BQCacheService`** — BQ results computed via the Claude API (TTL 12 h). Uses the `inventaria_bq_cache_` prefix for isolation. SharedPreferences is the correct choice here because results are always accessed by exact key (e.g., `bq1_store123`) — there is no need for iteration or joins, and the payloads are well under 50 KB.

**`ApiService`** — JWT authentication token. Persisted across sessions to avoid requiring re-login on every app launch.

### Persisted Data Summary

| Data | Mechanism | Scope | Justification |
|------|-----------|-------|---------------|
| Products, alerts, dashboard | Hive `api_cache` | Session + disk | API cache with per-resource TTL |
| Pending CRUD operations | Hive `pending_ops` | Disk (survives kill) | Critical persistence; must survive app termination |
| JWT token | SharedPreferences | Disk | Flat string, single unique key |
| BQ results | SharedPreferences | Disk | Exact-key access; payloads < 50 KB |
| Audit trail | SharedPreferences | Disk | JSON array capped at 1,000 events |
| Product images | cached_network_image disk | Disk | Automatic management with 800×800 px limit |

---

## 4. Multi-threading / Concurrency Strategy

Flutter does not have threads in the classical sense, but concurrency is managed through three complementary mechanisms used explicitly in this sprint. The guiding principle is that **the UI thread must never be blocked** — all I/O and CPU-intensive operations are delegated to the appropriate asynchronous or isolated context.

**Luis Alfredo** implemented all `compute()` Isolate calls in `DataProcessingService`, including the wire-format serialization layer (`_productToMap`) required to pass domain objects across Isolate boundaries without serialization errors. **Daniel Felipe** established the `async/await` conventions used across all providers and services, introduced `AsyncValue.guard` as the project-wide error handling pattern for Riverpod notifiers, and ensured that no I/O call runs synchronously anywhere in the codebase. **Brayan Estiven** implemented the `Future.wait()` parallel loading pattern in `InventoryNotifier._loadData()`, reducing initial load time from ~290ms (sequential) to ~150ms (parallel), and implemented the `StreamProvider.autoDispose` + `ref.onDispose` lifecycle pattern for the connectivity stream.

### Three Mechanisms in Use

| Mechanism | When Used | Files |
|-----------|-----------|-------|
| `async/await` | All I/O operations (network, Hive, SharedPreferences) that must not block the UI thread | All providers and services |
| `compute()` (Isolate) | CPU-intensive aggregations over large product catalogs | `data_processing_service.dart` |
| `Future.wait()` | Loading multiple independent resources in parallel during initialization | `inventory_provider.dart` |

### async/await — Non-Blocking I/O

Every interaction with the network (`ApiService`), Hive, and SharedPreferences is `async`. The project rule is that no I/O operation runs on the UI (raster) thread, guaranteeing consistent 60 fps. `AsyncValue.guard` is used in notifiers instead of manual `try/catch` blocks to automatically map exceptions to `AsyncError` state:

```dart
// connectivity_provider.dart
final connectivityProvider = StreamProvider.autoDispose<bool>((ref) async* {
  await ConnectivityService.shared.init(); // async: does not block UI
  yield ConnectivityService.shared.isOnline;
  yield* ConnectivityService.shared.onConnectivityChanged;
});
```

### Isolates via `compute()` — CPU-Intensive Processing

`DataProcessingService` exposes `*Async` versions of each aggregation that delegate computation to a clean Isolate using `compute()`. Functions passed to `compute()` **must be top-level or static** — they cannot capture closures because an Isolate has its own heap and does not share memory with the main thread:

```dart
// data_processing_service.dart

// ✅ Correct: top-level function — serializable across Isolates
List<Map<String, dynamic>> _isolateStockByCategory(
    List<Map<String, dynamic>> rows) {
  // ... processing with no access to external state
}

// ❌ Wrong: closure captures 'this' — fails in compute()
// final result = await compute((rows) => _processRows(rows, this.config), rows);
```

Domain models (`Product`, `InventoryAlert`) are serialized to flat `Map<String, dynamic>` (wire format) before being sent to the Isolate to avoid serialization errors with rich objects:

```dart
// data_processing_service.dart — wire format for Isolates
Map<String, dynamic> _productToMap(Product p) => {
  'id': p.id,
  'category': p.category.label,
  'stockStatus': p.stockStatus.name,
  'quantity': p.quantity,
  'profitMargin': p.profitMargin,
  // only fields used in aggregations
};

Future<AggregationResult<...>> aggregateStockByCategoryAsync(
    List<Product> products) async {
  final rows = products.map(_productToMap).toList(); // serialize
  final rawResult = await compute(_isolateStockByCategory, rows); // Isolate
  return AggregationResult(data: rawResult.map(_toStockLevelData).toList(), ...);
}
```

### `Future.wait()` — Parallel Loading

`InventoryNotifier` uses `Future.wait()` during initialization to load products, alerts, and dashboard **in parallel** rather than sequentially, cutting the initial load time nearly in half:

```dart
// inventory_provider.dart — _loadData()
final results = await Future.wait([
  _fetchProducts(),   // ~150ms
  _fetchAlerts(),     // ~80ms
  _fetchDashboard(),  // ~60ms
  // With wait: ~150ms total (slowest wins)
  // Sequential would have been: ~290ms total
]);

final products  = results[0] as List<Product>;
final alerts    = results[1] as List<InventoryAlert>;
final dashboard = results[2] as DashboardStats?;
```

### Use Case Table

| Operation | Mechanism | Location |
|-----------|-----------|----------|
| REST API calls | `async/await` | `api_service.dart`, `inventory_provider.dart` |
| Hive operations (queue, cache) | `async/await` | `offline_queue_service.dart`, `cache_service.dart` |
| SharedPreferences read/write | `async/await` | `persistence_service.dart`, `bq_cache_service.dart` |
| Stock aggregation by category (large catalogs) | `compute()` → Isolate | `data_processing_service.dart` |
| Category distribution (large catalogs) | `compute()` → Isolate | `data_processing_service.dart` |
| Near-expiry product scan (large catalogs) | `compute()` → Isolate | `data_processing_service.dart` |
| Initial inventory load (3 endpoints) | `Future.wait()` | `inventory_provider.dart` |
| Connectivity stream | `StreamProvider.autoDispose` + `ref.onDispose` | `connectivity_provider.dart` |

---

## 5. Cache Strategy

### Two-Layer Architecture (L1 + L2)

The app implements a **Cache-Aside** pattern with two distinct physical layers for API data and images. Cache-Aside was chosen over Read-Through because it gives granular invalidation control: when `InventoryNotifier` completes a successful write, it invalidates exactly the affected key (`CacheKeys.products`) without needing to purge the entire cache.

**Luis Alfredo** implemented the core `LRUCache<K,V>` data structure using `LinkedHashMap` from `dart:collection`, designed the O(1) amortized get/put operations, and integrated it as the L1 layer for both `CacheService` and `BQCacheService`. **Daniel Felipe** built `CacheService` on top of `LRUCache`, implemented the L2 Hive read path with automatic L1 promotion, and added the `allowStale` fallback flag that returns expired data when there is no network connection rather than showing an empty screen. **Brayan Estiven** built `BQCacheService` using `SharedPreferences` as L2 (instead of Hive) for BQ results, defined all TTL policies per resource type, and implemented the full invalidation strategy including `clearAll()` on logout and active-store change.

```
Data request
      │
      ▼
  ┌──────────────────────────────────┐
  │  L1 — LRUCache<String,_Entry>   │  in-memory, O(1), lost on restart
  │       capacity=50 (API)         │
  │       capacity=20 (BQ)          │
  └──────────────────────────────────┘
           │ MISS or EXPIRED
           ▼
  ┌──────────────────────────────────┐
  │  L2 — Hive / SharedPreferences  │  persistent across sessions, disk I/O
  └──────────────────────────────────┘
           │ HIT → promote to L1
           │ MISS → null → API call → put(L1 + L2)
           ▼
         API / Claude
```

### LRUCache — Internal Implementation

`LRUCache<K,V>` uses `LinkedHashMap` from `dart:collection`. The LRU algorithm relies on a single `LinkedHashMap` property: **it preserves insertion order**. To mark an entry as recently used, it is removed and re-inserted at the tail; the eviction candidate is always `_map.keys.first`:

```dart
// lru_cache.dart
class LRUCache<K, V> {
  final int capacity;
  final LinkedHashMap<K, V> _map = LinkedHashMap<K, V>();

  // O(1) amortized — remove + re-insert marks as "most recent"
  V? get(K key) {
    if (!_map.containsKey(key)) return null;
    final value = _map.remove(key) as V;
    _map[key] = value; // re-insert at tail = "most recent"
    return value;
  }

  void put(K key, V value) {
    if (_map.containsKey(key)) {
      _map.remove(key);
    } else if (_map.length >= capacity) {
      _map.remove(_map.keys.first); // evict LRU: oldest = keys.first
    }
    _map[key] = value;
  }
}
```

### CacheService — API Data (L1 LRU + L2 Hive)

`CacheService` implements the two-layer cache for main API endpoints. An L2 hit automatically promotes the entry to L1 to avoid disk I/O on the next access:

```dart
// cache_service.dart — get()
dynamic get(String key, {bool allowStale = false}) {
  // L1: LRU in-memory (O(1), no I/O)
  final l1Entry = _l1.get(key); // .get() already updates LRU order
  if (l1Entry != null && !l1Entry.isExpired) return l1Entry.data;

  // L2: Hive (persistent, disk I/O)
  final raw = _box.get(key);
  if (raw == null) return null;

  final entry = _CacheEntry.fromJson(raw);
  if (entry.isExpired) return allowStale ? entry.data : null;

  _l1.put(key, entry); // promote to L1 for future reads
  return entry.data;
}
```

The `allowStale: true` flag returns expired data as a fallback when there is no network connection, preventing empty screens caused by timeout errors.

### BQCacheService — BQ Results

Uses `LRUCache<String, _BQEntry>` (capacity=20) as L1 and `SharedPreferences` as L2 instead of Hive, because BQ results are small JSON strings always accessed by exact key — `SharedPreferences` is simpler and sufficient without needing to open an additional Hive box:

```dart
// bq_cache_service.dart
final LRUCache<String, _BQEntry> _l1 = LRUCache(20);
static const _prefix = 'inventaria_bq_cache_';

Future<void> save(String key, Map<String, dynamic> payload,
    {Duration ttl = const Duration(hours: 12)}) async {
  _l1.put(key, _BQEntry(payload: payload, expiresAtMs: ...)); // L1 immediate
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('$_prefix$key', jsonEncode({...}));    // L2 persistent
}
```

### CachedNetworkImage — Image Cache

Product images use `CachedNetworkImage` instead of `Image.network()`. This persists images to disk across sessions and eliminates the loading-state boilerplate that would otherwise require a `StatefulWidget`:

```dart
// cached_product_image.dart — CachedProductImage
Widget build(BuildContext context) {
  return CachedNetworkImage(
    imageUrl: product.imageURL!,
    placeholder: (ctx, url) => CircularProgressIndicator(...),
    errorWidget: (ctx, url, err) => _fallbackIcon(), // never a broken screen
    maxWidthDiskCache: 800,   // limits disk footprint
    maxHeightDiskCache: 800,
  );
}
```

The widget is a `StatelessWidget` because `cached_network_image` manages its own internal download state.

### TTL Policies by Resource Type

| Resource | Layer | TTL | Justification |
|----------|-------|-----|---------------|
| Products | L1 (LRU) + L2 (Hive) | 5 min | Change frequently with sales and stock adjustments |
| Alerts | L1 (LRU) + L2 (Hive) | 10 min | Less volatile than inventory stock levels |
| Dashboard | L1 (LRU) + L2 (Hive) | 10 min | Aggregated data; slightly stale values are acceptable |
| BQ results | L1 (LRU) + L2 (SharedPrefs) | 12 h | Expensive Claude API computations; change slowly |
| Images | Native disk | Server Cache-Control | Delegated entirely to `cached_network_image` |

### Invalidation Strategy

| Event | Invalidation Action |
|-------|---------------------|
| Successful write (create/update/delete) | `CacheService.invalidate(CacheKeys.products)` |
| User logout | `CacheService.clearAll()` + `BQCacheService.clearAll()` |
| TTL expired | Automatic in `get()` — evicts from L1 and L2 simultaneously |
| Active store change | `BQCacheService.clearAll()` |
