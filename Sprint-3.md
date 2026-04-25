<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 3 — InventarIA Wiki</h1>
<h2>Members</h2>
<p><strong>Team 27 · Flutter</strong></p>
<ul>
<li>Borbon Holguin, Luis Alfredo</li>
<li>Torres Lopez, Daniel Felipe</li>
<li>Salcedo Suarez, Brayan Estiven</li>
</ul>
<p><strong>Team 27 · Swift / iOS</strong></p>
<ul>
<li>Angel Peñaranda</li>
<li>Juan Felipe Ledesma</li>
<li>Santiago Orduz</li>
</ul>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#1-business-questions-bqs">Business Questions (BQs)</a></li>
<li><a href="https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#2-estrategia-de-conectividad-eventual">Estrategia de Conectividad Eventual</a></li>
<li><a href="https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#3-estrategia-de-almacenamiento-local">Estrategia de Almacenamiento Local</a></li>
<li><a href="https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#4-estrategia-de-multi-threading--concurrencia">Estrategia de Multi-threading / Concurrencia</a></li>
<li><a href="https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#5-estrategia-de-cach%C3%A9">Estrategia de Caché</a></li>
</ol>
<hr>
<h2>1. Business Questions (BQs)</h2>
<p>The BQs for this sprint focus on system performance, user retention, and operational efficiency, building on the foundations from previous sprints.</p>
<hr>
<h3>1.1 Sprint 2 — Business Questions (Context)</h3>
<p>The Sprint 2 BQs established the analytical baseline for the app. They focused on inventory health and user behavior patterns:</p>

No. | Business Question | Type | Data Source
-- | -- | -- | --
BQ1 | What is the average latency between receiving an inventory event and its persistence in the database? | Type 1 | In-memory pipeline logs per stage
BQ2 | What is the current total valuation of the inventory? | Type 2 | Product catalog × unit cost
BQ3 | For a user who receives a low-stock alert, how many days pass before they restock the specific product? | Type 2 | Alert timestamps vs. product update timestamps
BQ4 | For a user notified of a product nearing expiration, which products do they prioritize for sale or removal? | Type 2 | nearExpiry alert type + user actions on product detail screen
BQ5 | Which screens or actions does the user frequent most during their peak business hours? | Type 2 | Screen tracker mixin → usage tracking service
BQ6 | When is the user most active in the app? | Type 2 | Product creation and interaction event timestamps
BQ7 | How does barcode scanning vs. manual entry affect inventory accuracy over the last 30 days? | Type 2 | Manual correction tracking + scan screen events
BQ8 | Which analytical features (alerts, reports, recommendations) does the user access most in a week, and which almost never? | Type 2 | Screen tracker events across analytics screens


<p><strong>Contribuciones del equipo Swift.</strong></p>
<ul>
<li><strong>Juan Felipe Ledesma</strong> implementó el <code>LRUCache</code> actor genérico in-memory y ató la invalidación de la caché de BQ a la señal <code>.inventoryDidChange</code> para que las tarjetas de BQ nunca muestren números que contradicen la lista de inventario.</li>
<li><strong>Santiago Orduz</strong> implementó el <code>BQCacheService</code> de dos capas y el enhancement de caché en <code>ProductRepository</code> junto con su pipeline logging.</li>
<li><strong>Angel Peñaranda</strong> consume estas cachés desde <code>InventoryInsightsViewModel</code>, que sirve BQ3 y BQ4 desde la capa in-memory primero y cae al store y los analizadores subyacentes solo cuando es necesario.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Sprint 3 — InventarIA Wiki

## Members

**Team 27 · Flutter**

- Borbon Holguin, Luis Alfredo
- Torres Lopez, Daniel Felipe
- Salcedo Suarez, Brayan Estiven

**Team 27 · Swift / iOS**

- Angel Peñaranda
- Juan Felipe Ledesma
- Santiago Orduz

---

## Table of Contents

1. [[Business Questions (BQs)](https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#1-business-questions-bqs)](#1-business-questions-bqs)
2. [[Estrategia de Conectividad Eventual](https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#2-estrategia-de-conectividad-eventual)](#2-estrategia-de-conectividad-eventual)
3. [[Estrategia de Almacenamiento Local](https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#3-estrategia-de-almacenamiento-local)](#3-estrategia-de-almacenamiento-local)
4. [[Estrategia de Multi-threading / Concurrencia](https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#4-estrategia-de-multi-threading--concurrencia)](#4-estrategia-de-multi-threading--concurrencia)
5. [[Estrategia de Caché](https://claude.ai/chat/a4aa6a50-85e2-4f33-96e8-aa65bb53979a#5-estrategia-de-cach%C3%A9)](#5-estrategia-de-caché)

---

## 1. Business Questions (BQs)

The BQs for this sprint focus on system performance, user retention, and operational efficiency, building on the foundations from previous sprints.

---

### 1.1 Sprint 2 — Business Questions (Context)

The Sprint 2 BQs established the analytical baseline for the app. They focused on inventory health and user behavior patterns:

| No. | Business Question | Type | Data Source |
|-----|-------------------|------|-------------|
| BQ1 | What is the average latency between receiving an inventory event and its persistence in the database? | Type 1 | In-memory pipeline logs per stage |
| BQ2 | What is the current total valuation of the inventory? | Type 2 | Product catalog × unit cost |
| BQ3 | For a user who receives a low-stock alert, how many days pass before they restock the specific product? | Type 2 | Alert timestamps vs. product update timestamps |
| BQ4 | For a user notified of a product nearing expiration, which products do they prioritize for sale or removal? | Type 2 | `nearExpiry` alert type + user actions on product detail screen |
| BQ5 | Which screens or actions does the user frequent most during their peak business hours? | Type 2 | Screen tracker mixin → usage tracking service |
| BQ6 | When is the user most active in the app? | Type 2 | Product creation and interaction event timestamps |
| BQ7 | How does barcode scanning vs. manual entry affect inventory accuracy over the last 30 days? | Type 2 | Manual correction tracking + scan screen events |
| BQ8 | Which analytical features (alerts, reports, recommendations) does the user access most in a week, and which almost never? | Type 2 | Screen tracker events across analytics screens |

<!-- 📷 Image: Sprint 2 BQ Dashboard screenshot (added by Luis Alfredo Borbon) -->

---

### 1.2 Sprint 3 — BQs Implemented (Flutter)

Sprint 3 extends the BQ suite with deeper pipeline instrumentation and richer behavioral analytics.

| No. | Business Question | Type | Data Source | Justification |
|-----|-------------------|------|-------------|---------------|
| BQ1 | What is the average latency between receiving an inventory event and its persistence in the database? | Type 1 | `PipelineLogger.shared.all` (in-memory records per stage) | Evaluates system performance and data latency, ensuring the app delivers reliable and timely inventory information. |
| BQ3 | For a user who receives a low-stock alert, how many days pass before they restock the specific product? | Type 2 | `UsageTrackingService` — alert timestamps vs. product update timestamps | Provides actionable insight to improve alert timing and prevent stockouts. |
| BQ4 | For a user notified of a product nearing expiration, which products do they prioritize for sale or removal? | Type 2 | `InventoryAlert` (type `nearExpiry`) + user actions on `product_detail_screen` | The user can take immediate action to reduce waste; the app directly supports this daily decision. |
| BQ5 | Which screens or actions does the user frequent most during their peak business hours? | Type 2 | `ScreenTrackerMixin` → `UsageTrackingService.trackScreenView()` | Shows the user which features are most efficient for their daily operations and can guide shortcuts or suggestions. |
| BQ7 | How does barcode scanning vs. manual entry affect inventory accuracy over the last 30 days? | Type 2 | `UsageTrackingService.trackManualInventoryCorrection()` + `ScanScreen` events | Informs feature improvements and recommendations to enhance accuracy for users. |
| BQ8 | Which analytical features (alerts, reports, recommendations) does the user access most in a week, and which almost never? | Type 2 | `ScreenTrackerMixin` — events from `business_questions_screen`, `analytics_screen`, `usage_insights_screen` | Guides targeted improvements and simplifies the user flow based on real usage. |

<!-- 📷 Image: Sprint 3 Flutter BQ Dashboard — latency pipeline view (added by Luis Alfredo Borbon) -->

---

### 1.3 Data Pipeline for BQ1 (Flutter)

BQ1 is the only Type 1 BQ of the sprint. It measures real pipeline-stage latency using `PipelineLogger`, an in-memory singleton that records each operation with its duration measured by `Stopwatch`:

```dart
// sprint3_bq_provider.dart — BQ1Notifier._computeLatencies()
Duration avg(PipelineStage stage) {
  final matching = records.where((r) => r.stage == stage && r.latency != Duration.zero);
  if (matching.isEmpty) return Duration.zero;
  final total = matching.fold<int>(0, (sum, r) => sum + r.latency.inMicroseconds);
  return Duration(microseconds: total ~/ matching.length);
}

final ingestion  = avg(PipelineStage.ingestion);    // HTTP receives response
final storage    = avg(PipelineStage.storage);      // Hive/SharedPreferences writes
final processing = avg(PipelineStage.processing);   // DataProcessingService aggregates
final computation= avg(PipelineStage.computation);  // BQ calculations
```

BQ1 results are cached in `BQCacheService` (TTL 12 h) to avoid recomputing on every provider rebuild.

<!-- 📷 Image: BQ1 Pipeline Latency chart rendered in-app (added by Luis Alfredo Borbon) -->

---

### 1.4 Sprint 3 — BQs on Team 27 · Swift / iOS

The iOS app exposes **eight on-device BQ cards** inside `BusinessQuestionsView`, reachable from the Analytics tab. The screen is connected to three view-models so that cards refresh concurrently on appear and on pull-to-refresh. It also shows a connectivity banner when offline so the user knows the numbers are computed from the last local snapshot.

| No. | Business Question | Type | Swift Implementation |
|-----|-------------------|------|----------------------|
| BQ1 | What is the average latency between receiving an inventory event and its persistence in the database? | Type 1 | Latency is sampled inside `ProductRepository` as a product event flows from reception to persistence, and exposed to the BQ dashboard via the analytics pipeline. |
| BQ2 | What is the current total valuation of the inventory? | Type 2 | A valuation analyzer runs concurrently with BQ6 inside `BusinessQuestionsViewModel` and renders in `InventoryValuationCard`. The cache is invalidated when `InventoryViewModel` publishes `.inventoryDidChange`. |
| BQ3 | For a user who receives a low-stock alert, how many days pass before they restock the specific product? | Type 2 | `RestockCycleAnalyzer` + `RestockCycleStore` compute and persist the time between the low-stock signal and the next restock; exposed in `RestockCyclesCard` through `InventoryInsightsViewModel`. |
| BQ4 | For a user notified of a product nearing expiration, which products do they prioritize for sale or removal? | Type 2 | `ExpirationInsightsAnalyzer` together with the `ExpirationUrgency` and `ExpirationAction` models feeds `ExpirationActionCard`, where the user prioritizes products for sale or removal. |
| BQ5 | Which screens or actions does the user frequent most during their peak business hours? | Type 2 | Navigation events emitted by `AnalyticsLogService` are aggregated by `DataProcessingService` in a detached task to feed the peak hours card. |
| BQ6 | When is the user most active in the app? | Type 2 | `InventoryViewModel.addProduct` emits a `.productCreated` event via `UsageTrackingService` in a `Task.detached` with QoS `.utility`; the resulting histogram renders in `PeakActivityHoursCard`. |
| BQ7 | How does barcode scanning vs. manual entry affect inventory accuracy over the last 30 days? | Type 2 | Scan and manual-entry events emitted from their respective flows are aggregated by `DataProcessingService` to compute the comparison. |
| BQ8 | Which analytical features does the user access most in a week, and which almost never? | Type 2 | BQ-entry events are emitted each time the user opens the BQ screen or a specific card; the histogram is computed in `DataProcessingService` and rendered in the corresponding card. |

> Although the original Sprint 3 BQ list (Flutter) explicitly enumerates BQ1, BQ3, BQ4, BQ5, BQ7, and BQ8, the Swift implementation **also ships BQ2 and BQ6 as on-device cards**, for a total of eight cards mounted on the dashboard.

<!-- 📷 Image: iOS BQ Dashboard — eight cards view (added by Luis Alfredo Borbon) -->

**Swift team contributions.**
- **Juan Felipe Ledesma** owns BQ2 and BQ6 on iOS: implemented the concurrent valuation and peak-hours analyzers, `BusinessQuestionsViewModel`, the `BusinessQuestionsView` screen with the connectivity banner, and the `InventoryValuationCard` and `PeakActivityHoursCard` cards. Also connected `InventoryViewModel.addProduct` with `UsageTrackingService` and delivered the integration that mounts all eight cards on the dashboard.
- **Angel Peñaranda** owns BQ3 and BQ4: implemented `InventoryInsightsViewModel`, `RestockCyclesCard`, and `ExpirationActionCard`, along with `RestockCycleAnalyzer`, `ExpirationInsightsAnalyzer`, and the backing models `ExpirationUrgency` / `ExpirationAction` / `ExpirationInsightsDashboard`.
- **Santiago Orduz** owns the backbone of BQ1 / BQ5 / BQ7 / BQ8: implemented the view-model and card entry points, the `DataProcessingService` that runs the aggregations, analytics emission from scan, navigation, and BQ-entry call sites, and the `ProductRepository` enhancement that samples BQ1 ingestion latency.

---

## 2. Estrategia de Conectividad Eventual

### 2.1 Descripción de la Estrategia

Adoptamos un enfoque **Offline-First** complementado con una **Retry Queue** persistente en Hive y **Optimistic Updates** inmediatos en el estado local.

La app prioriza la disponibilidad de datos locales: el usuario puede crear, editar y eliminar productos sin conexión. Las operaciones se sincronizan con el servidor tan pronto se recupera la conectividad, en orden **FIFO estricto** para preservar la consistencia (un `POST` debe ejecutarse antes que el `PATCH` del mismo recurso).

<!-- 📷 Image: Diagrama de flujo offline-first con retry queue (añadida por Luis Alfredo Borbon) -->

### 2.2 Componentes del Sistema (Flutter)

```text
ConnectivityService          ──broadcast Stream<bool>──►  connectivityProvider
      │                                                         │
      │                                                  offlineQueueWatcherProvider
      │                                                         │
      └──────────────────────────────────────────────►  InventoryNotifier
                                                               │
                                                    OfflineQueueService (Hive)
```

**`ConnectivityService`** — Singleton que envuelve `connectivity_plus`. Usa `StreamController.broadcast()` para que múltiples listeners (el provider de UI y el watcher de cola) puedan suscribirse sin interferencia. Emite solo cuando hay un cambio real de estado:

```dart
// connectivity_service.dart
_subscription = _connectivity.onConnectivityChanged.listen((results) {
  final online = _isConnected(results);
  if (online == _isOnline) return; // sin cambio real — no emite
  _isOnline = online;
  _controller.add(_isOnline);     // broadcast a todos los listeners
});
```

**`connectivityProvider`** — `StreamProvider.autoDispose<bool>` que hace yield del estado actual antes de delegar al stream. `.autoDispose` garantiza que Riverpod cancele la suscripción cuando no haya widgets activos, evitando memory leaks:

```dart
// connectivity_provider.dart
final connectivityProvider = StreamProvider.autoDispose<bool>((ref) async* {
  await ConnectivityService.shared.init();
  yield ConnectivityService.shared.isOnline;   // emit sincrónico inicial
  yield* ConnectivityService.shared.onConnectivityChanged;
});
```

**`offlineQueueWatcherProvider`** — Provider que escucha reconexiones y drena la cola automáticamente. Usa `ref.onDispose` para cancelar la `StreamSubscription` explícita:

```dart
// connectivity_provider.dart
final offlineQueueWatcherProvider = Provider.autoDispose<void>((ref) {
  StreamSubscription<bool>? sub;
  sub = ConnectivityService.shared.onConnectivityChanged.listen((isOnline) async {
    if (!isOnline) return;
    final executor = OfflineQueueExecutorRegistry.executor;
    if (executor == null) return;
    final count = await OfflineQueueService.shared.drainQueue(executor);
    debugPrint('[QueueWatcher] Cola drenada — $count ops ejecutadas');
  });
  ref.onDispose(() => sub?.cancel()); // cancelación correcta
});
```

### 2.3 Optimistic Updates (Flutter)

`InventoryNotifier` implementa optimistic updates: el estado local se actualiza **inmediatamente** antes de esperar respuesta del servidor. Si la API falla, la operación se encola para reintento:

```dart
// inventory_provider.dart — updateProduct()

// 1. Optimistic update: refleja el cambio de inmediato en la UI
final s   = state.value!;
final idx = s.products.indexWhere((p) => p.id == product.id);
if (idx != -1) {
  final updated = [...s.products]..[idx] = product;
  _update((_) => s.copyWith(products: updated));
}

// 2. Intentar sincronizar
if (!_connectivity.isOnline) {
  await _enqueueOp(OfflineOpType.updateProduct, productToSend.toBackendJson());
} else {
  try {
    await _api.patch('$kProducts/${product.id}', productToSend.toBackendJson());
    await _cache.invalidate(CacheKeys.products); // invalida caché tras éxito
  } catch (e) {
    await _enqueueOp(OfflineOpType.updateProduct, productToSend.toBackendJson());
  }
}
```

<!-- 📷 Image: Captura de pantalla — badge de operaciones pendientes en la UI (añadida por Luis Alfredo Borbon) -->

### 2.4 Cola Offline — `OfflineQueueService` (Flutter)

La cola persiste en el Hive box `pending_ops`. Cada `OfflineOperation` tiene:

| Campo | Descripción |
|-------|-------------|
| `id` | UUID v4 — clave primaria en el box |
| `type` | `addProduct` / `updateProduct` / `deleteProduct` / `recordSale` |
| `payload` | JSON-encoded Map con los datos de la operación |
| `enqueuedAt` | ISO-8601 timestamp — usado para ordenamiento FIFO |
| `retryCount` | Entero; max 3 intentos; se descarta si se supera |

El drenado es **FIFO** por `enqueuedAt` — garantiza que un `POST` de creación se ejecute antes del `PATCH` de actualización del mismo recurso:

```dart
// offline_queue_service.dart — drainQueue()
final ops = _box.values
    .map((m) => OfflineOperation.fromJson(m))
    .toList()
  ..sort((a, b) => a.enqueuedAt.compareTo(b.enqueuedAt)); // FIFO estricto

for (final op in ops) {
  try {
    await executor(op);
    await _box.delete(op.id);          // éxito → eliminar
  } catch (e) {
    final updated = op.withIncrementedRetry();
    if (updated.retryCount >= _maxRetries) {
      await _box.delete(op.id);        // máx reintentos → descartar
    } else {
      await _box.put(op.id, updated.toJson()); // reintentar más tarde
    }
  }
}
```

### 2.5 Escenarios Cubiertos (Flutter)

| Escenario | Comportamiento |
|-----------|----------------|
| **Sin internet** | Operaciones se encolan en Hive. UI muestra badge con `pendingOpsCount`. Lectura desde caché local. |
| **Conexión intermitente** | `offlineQueueWatcherProvider` detecta reconexión y drena la cola con el executor registrado. |
| **Conflictos de datos** | Estrategia **Last Write Wins (LWW)** por timestamp. El servidor es fuente de verdad; el caché se invalida tras cada sync exitoso. |

### 2.6 Implementación en el Equipo 27 · Swift / iOS

La app iOS implementa el comportamiento offline-first descrito en 2.1–2.5 a través de tres servicios Swift que cubren detección de red, encolamiento persistente y replay al reconectarse.

**`ConnectivityService`** es un actor pequeño que publica un stream de transiciones de red (online ↔ offline). El resto de la app se suscribe a este stream en lugar de hacer polling, de manera que el banner de conectividad en `BusinessQuestionsView`, los triggers de la cola offline y las políticas de retry reaccionan a una única fuente de verdad. Es el equivalente Swift al `connectivityProvider` de Flutter, pero usando una propiedad `AsyncStream` expuesta sobre `NWPathMonitor`.

**`OfflineQueueService`** junto con **`QueuedOperation`** implementa una cola FIFO tipada y persistente que captura cada operación mutante mientras el dispositivo está offline. Cada `QueuedOperation` es un payload auto-descriptivo (tipo de operación + entidad + timestamp), por lo que la cola sobrevive reinicios de la app y puede reproducirse en orden determinístico. La cola cubre paridad completa de create / update / delete — el mismo contrato que la cola Hive del lado Flutter, con el mismo orden FIFO estricto por timestamp para evitar conflictos entre un `POST` y un `PATCH` del mismo recurso.

**Replay al reconectarse.** Los handlers de replay se inicializan al arrancar la app. En el momento en que se restaura la conectividad, las operaciones encoladas se desencolan y se re-ejecutan en orden, con los errores re-enrutados a la cola para un intento futuro. Tras un replay exitoso, la caché de valoración de BQ se invalida a través de la misma señal `.inventoryDidChange` que el resto de la app ya escucha, así el dashboard nunca muestra números obsoletos después de un sync.

**Mapeo a los escenarios cubiertos.**

| Escenario | Comportamiento en iOS |
|-----------|-----------------------|
| **Sin internet** | Las operaciones se encolan en `OfflineQueueService` (persistencia que sobrevive process kill). `BusinessQuestionsView` muestra banner offline. Las lecturas de inventario se sirven desde el caché del repositorio. |
| **Conexión intermitente** | El stream de `ConnectivityService` dispara los handlers de replay registrados al arranque, que drenan la cola FIFO con la API real. |
| **Conflictos de datos** | LWW por timestamp; el backend es fuente de verdad y el caché del repositorio se invalida vía `.inventoryDidChange` tras cada write exitoso. |

**Contribuciones del equipo Swift.**
- **Santiago Orduz** es dueño exclusivo de la plomería offline-first de iOS: `ConnectivityService`, `OfflineQueueService` + `QueuedOperation`, la integración que cablea las escrituras offline a través de la cola, la paridad completa update/delete, y el bootstrapping de los handlers de replay al arranque.
- **Juan Felipe Ledesma** integró el stream de conectividad en `BusinessQuestionsView` para que el dashboard exponga su estado offline al usuario, y alineó la invalidación de la caché de BQ con la señal `.inventoryDidChange` emitida tras el replay.
- **Angel Peñaranda** actuó como integrador del equipo para el trabajo offline-first, revisando y mergeando los PRs que aterrizaron los servicios de Santiago en `main`.

---

## 3. Estrategia de Almacenamiento Local

### 3.1 Resumen — Tres Mecanismos Independientes (Flutter)

| Mecanismo | Librería | Box / Key prefix | Tipo de Datos | Justificación |
|-----------|----------|------------------|---------------|---------------|
| **Hive** | `hive_flutter` | `api_cache`, `pending_ops` | Caché API estructurada + Cola offline | I/O binario rápido, sin JOINs; ideal para objetos serializados con acceso por clave |
| **SharedPreferences** | `shared_preferences` | `inventaria_*`, `inventaria_bq_cache_*` | Tokens, audit trail, resultados BQ | Acceso por clave exacta O(1), sin queries; datos pequeños y planos |
| **cached_network_image** | `cached_network_image` | Directorio de caché nativo del SO | Imágenes de productos | Gestión automática de caché en disco con LRU nativo del paquete |

La separación de mecanismos no es arbitraria: Hive soporta valores estructurados (Map serializado) con acceso eficiente para grandes volúmenes; SharedPreferences es óptimo para strings/primitivos con clave exacta; `cached_network_image` delega la gestión de imágenes al sistema operativo con soporte HTTP cache headers.

<!-- 📷 Image: Diagrama de capas de almacenamiento local (añadida por Luis Alfredo Borbon) -->

### 3.2 Hive — Cola Offline y Caché API

**Box `pending_ops`** — Almacena `OfflineOperation` serializado. Soporta escrituras frecuentes (cada CRUD offline) y ordenamiento FIFO por timestamp sin consultas SQL.

**Box `api_cache`** — Almacena `_CacheEntry` serializado (payload + `cachedAt` + `ttlMs`). Es la capa L2 del `CacheService`. Ver sección 5 para el flujo completo.

### 3.3 SharedPreferences — Tres Usos Distintos

**`PersistenceService`** — Audit trail local (`inventaria_audit_log`), stores, employees y flag de seed. El audit trail se mantiene en un JSON array de hasta 1 000 eventos (los más recientes):

```dart
// persistence_service.dart — logAuditEvent()
final events = await _loadList(_kAuditLog, AuditEvent.fromJson);
events.add(event);
final trimmed = events.length > 1000 ? events.sublist(events.length - 1000) : events;
await _saveList(_kAuditLog, trimmed, (e) => e.toJson());
```

**`BQCacheService`** — Resultados de BQs computados vía Claude API (TTL 12 h). Usa prefijo `inventaria_bq_cache_` para aislamiento. SharedPreferences es la elección correcta aquí porque los resultados son accedidos siempre por clave exacta (ej: `bq1_store123`), sin necesidad de queries ni joins.

**`ApiService`** — JWT token de autenticación. Persiste entre sesiones para evitar logins repetidos.

### 3.4 Tabla de Datos Persistidos (Flutter)

| Dato | Mecanismo | Scope | Justificación |
|------|-----------|-------|---------------|
| Productos, alertas, dashboard | Hive `api_cache` | Sesión + disco | Caché API con TTL por tipo de recurso |
| Operaciones CRUD pendientes | Hive `pending_ops` | Disco (sobrevive kill) | Persistencia crítica; debe sobrevivir cierre de app |
| JWT token | SharedPreferences | Disco | String plano, acceso por clave única |
| Resultados de BQs | SharedPreferences | Disco | Acceso por clave exacta; datos < 50 KB |
| Audit trail | SharedPreferences | Disco | Array JSON hasta 1 000 eventos |
| Imágenes de productos | cached_network_image disk | Disco | Gestión automática con límite 800×800 px |

<!-- 📷 Image: Captura de app — imagen de producto cargada desde caché (añadida por Luis Alfredo Borbon) -->

### 3.5 Implementación en el Equipo 27 · Swift / iOS

La app iOS persiste en el dispositivo los datos necesarios para (a) preservar las acciones del usuario realizadas offline y (b) alimentar las analíticas del Sprint 3 sin un round-trip de red. Cada store está elegido para el patrón de acceso de los datos que aloja.

| Tipo de Dato | Descripción | Justificación |
|--------------|-------------|---------------|
| Operaciones offline pendientes | Cola de instancias `QueuedOperation` capturadas por `OfflineQueueService` mientras el dispositivo está offline | Sobrevive a la terminación del proceso; garantía de durabilidad del contrato offline-first |
| Ciclos de restock | Log por producto de timestamps de alerta de bajo stock y de restock, persistido por `RestockCycleStore` | Input requerido para `RestockCycleAnalyzer` (BQ3); permite responder BQ3 completamente offline |
| Insights de expiración | Representaciones on-device de `ExpirationUrgency`, `ExpirationAction` y `ExpirationInsightsDashboard` | Input requerido para `ExpirationInsightsAnalyzer` (BQ4); permite responder BQ4 completamente offline |
| Log de eventos de analytics | Instancias de `AnalyticsEvent` loggeadas a través de `PipelineLogger` | Alimenta BQ5, BQ6, BQ7 y BQ8 a lo largo del tiempo, incluso tras una semana de uso offline |
| Snapshots del caché del repositorio | `ProductRepository` retiene lecturas recientes de productos y metadatos | Respalda los inputs de BQ y la pestaña de inventario sin llamadas de red recurrentes |

A diferencia del lado Flutter, donde el almacenamiento local se concentra en dos tecnologías (Hive + SharedPreferences), en iOS los stores son **dominio-específicos**: cada analizador de BQ tiene su propio store optimizado para su patrón de acceso. Esto evita acoplar `RestockCycleStore` (escrituras frecuentes, pequeñas) con la cola de operaciones offline (escrituras críticas, payloads grandes).

**Contribuciones del equipo Swift.**
- **Angel Peñaranda** implementó `RestockCycleStore` y los modelos de datos de expiración on-device (`ExpirationUrgency`, `ExpirationAction`, `ExpirationInsightsDashboard`).
- **Santiago Orduz** implementó la persistencia detrás de `OfflineQueueService` y el log de eventos `PipelineLogger` + `AnalyticsLogService`, además del enhancement de caché en `ProductRepository`.
- **Juan Felipe Ledesma** consume estos stores desde `BusinessQuestionsViewModel` e `InventoryViewModel`, y asegura que la caché de valoración de BQ se mantenga consistente con el store on-device vía la señal `.inventoryDidChange`.

---

## 4. Estrategia de Multi-threading / Concurrencia

### 4.1 Tres Mecanismos en Uso (Flutter)

Flutter no tiene hilos en el sentido clásico, pero gestiona concurrencia con tres mecanismos complementarios usados explícitamente en este sprint:

| Mecanismo | Cuándo se usa | Archivos |
|-----------|---------------|----------|
| `async/await` | Operaciones I/O (red, Hive, SharedPreferences) que no bloquean el hilo UI | Todos los providers y services |
| `compute()` (Isolate) | Agregaciones CPU-intensivas sobre catálogos grandes | `data_processing_service.dart` |
| `Future.wait()` | Cargar múltiples recursos en paralelo | `inventory_provider.dart` |

<!-- 📷 Image: Diagrama de threading — hilo UI vs Isolates (añadida por Luis Alfredo Borbon) -->

### 4.2 async/await — I/O sin Bloqueo

Toda interacción con red (`ApiService`), Hive y SharedPreferences es `async`. La regla del proyecto es que ninguna operación I/O corre en el hilo de UI (raster thread), garantizando 60 fps constantes.

```dart
// connectivity_provider.dart
final connectivityProvider = StreamProvider.autoDispose<bool>((ref) async* {
  await ConnectivityService.shared.init(); // async: no bloquea UI
  yield ConnectivityService.shared.isOnline;
  yield* ConnectivityService.shared.onConnectivityChanged;
});
```

`AsyncValue.guard` (Riverpod) se usa en notifiers en lugar de bloques `try/catch` manuales para mapear automáticamente excepciones al estado `AsyncError`:

```dart
@override
Future<BQ1State> build() async {
  await UsageTrackingService.shared.init();
  return _computeLatencies();
}
```

### 4.3 Isolates vía `compute()` — Procesamiento CPU-Intensivo

`DataProcessingService` expone versiones `*Async` de cada agregación que delegan el cómputo a un Isolate limpio usando `compute()`. Las funciones pasadas a `compute()` **deben ser top-level o static** — no pueden capturar closures porque un Isolate tiene su propio heap y no comparte memoria con el hilo principal:

```dart
// data_processing_service.dart

// ✅ Correcto: función top-level — serializable entre Isolates
List<Map<String, dynamic>> _isolateStockByCategory(
    List<Map<String, dynamic>> rows) {
  // ... procesamiento sin acceso a estado externo
}

// ❌ Incorrecto: closure captura 'this' — falla en compute()
// final result = await compute((rows) => _processRows(rows, this.config), rows);
```

Los modelos de dominio (`Product`, `InventoryAlert`) se serializan a `Map<String, dynamic>` plano (wire format) antes de enviarse al Isolate, evitando errores de serialización con objetos ricos:

```dart
// data_processing_service.dart — wire format para Isolates
Map<String, dynamic> _productToMap(Product p) => {
  'id': p.id,
  'category': p.category.label,
  'stockStatus': p.stockStatus.name,
  'quantity': p.quantity,
  'profitMargin': p.profitMargin,
  // sólo campos usados en agregaciones
};

// Uso en agregación async
Future<AggregationResult> aggregateStockByCategoryAsync(
    List<Product> products) async {
  final rows = products.map(_productToMap).toList();              // serializar
  final rawResult = await compute(_isolateStockByCategory, rows); // Isolate
  return AggregationResult(data: rawResult.map(_toStockLevelData).toList());
}
```

### 4.4 `Future.wait()` — Carga Paralela

`InventoryNotifier` usa `Future.wait()` en la inicialización para cargar productos, alertas y dashboard **en paralelo** en lugar de secuencialmente, reduciendo el tiempo de carga inicial:

```dart
// inventory_provider.dart — _loadData()
final results = await Future.wait([
  _fetchProducts(),   // ~150 ms
  _fetchAlerts(),     // ~80 ms
  _fetchDashboard(),  // ~60 ms
  // Total con wait: ~150 ms (el más lento)
  // Total secuencial hubiera sido: ~290 ms
]);

final products  = results[0] as List<Product>;
final alerts    = results[1] as List<InventoryAlert>;
final dashboard = results[2] as DashboardStats?;
```

### 4.5 Tabla de Casos de Uso (Flutter)

| Operación | Mecanismo | Ubicación |
|-----------|-----------|-----------|
| Llamadas a API REST | `async/await` | `api_service.dart`, `inventory_provider.dart` |
| Operaciones Hive (cola, caché) | `async/await` | `offline_queue_service.dart`, `cache_service.dart` |
| Lectura/escritura SharedPreferences | `async/await` | `persistence_service.dart`, `bq_cache_service.dart` |
| Agregación stock por categoría (catálogos grandes) | `compute()` → Isolate | `data_processing_service.dart` |
| Distribución por categoría (catálogos grandes) | `compute()` → Isolate | `data_processing_service.dart` |
| Scan de productos por vencer (catálogos grandes) | `compute()` → Isolate | `data_processing_service.dart` |
| Carga inicial de inventario (3 endpoints) | `Future.wait()` | `inventory_provider.dart` |
| Stream de conectividad | `StreamProvider.autoDispose` + `ref.onDispose` | `connectivity_provider.dart` |

### 4.6 Implementación en el Equipo 27 · Swift / iOS

La app Swift usa **Swift Structured Concurrency** (`async / await`, `Task`, `Task.detached`) para mantener la UI responsiva mientras el trabajo más pesado corre en background. La arquitectura se centra en tres patrones análogos a los de Flutter pero con primitivas distintas: lo que en Flutter es `Future.wait()`, en Swift es un grupo de `async let` paralelos; lo que en Flutter es `compute()` (Isolate aislado), en Swift es `Task.detached` (tarea fuera de la jerarquía estructurada).

**Analizadores concurrentes de BQ.** `BusinessQuestionsViewModel` corre los analizadores de BQ2 (valoración) y BQ6 (horas pico) concurrentemente con `async let`, espera ambos resultados con `await`, y publica el estado fusionado del view-model. `InventoryInsightsViewModel` hace lo mismo para BQ3 y BQ4. En `BusinessQuestionsView.onAppear` y al hacer pull-to-refresh, los tres view-models se refrescan en paralelo. Cada tarjeta expone un footer con tiempo de wall-clock para que el beneficio del multi-threading sea observable desde la UI.

**Pipeline de agregación desligado (detached).** `DataProcessingService` es el hogar de las agregaciones más pesadas y multi-fuente detrás de BQ5, BQ7 y BQ8. Lanza `Task.detached` para que la agregación nunca herede la prioridad ni el aislamiento de actor del contexto que la llama, evitando que el dashboard de BQs bloquee el main thread o compita con el trabajo de UI. Los inputs vienen del log de eventos de analytics; los outputs se cachean en el BQ cache (sección 5.8).

**Logging desligado (fire-and-forget).** `InventoryViewModel.addProduct` emite un evento `.productCreated` vía `UsageTrackingService` en una `Task.detached` con QoS `.utility`, así el logging nunca retrasa el flujo de creación del usuario. El mismo patrón fire-and-forget aplica a los eventos de escaneo, navegación y entrada a BQ emitidos desde `AnalyticsLogService`.

| Caso de Uso | Implementación |
|-------------|----------------|
| Refresh de BQ2 + BQ6 | Analizadores `async` concurrentes dentro de `BusinessQuestionsViewModel` (vía `async let`) |
| Refresh de BQ3 + BQ4 | Analizadores `async` concurrentes dentro de `InventoryInsightsViewModel` (vía `async let`) |
| Agregación de BQ5 / BQ7 / BQ8 | `Task.detached` dentro de `DataProcessingService` |
| Emisión de eventos de analytics | `Task.detached` desde `AnalyticsLogService` y `UsageTrackingService` |
| Refresh inicial de los tres view-models | Tareas paralelas en `BusinessQuestionsView.onAppear` |

Esta arquitectura satisface el requisito del Sprint 3 de implementar **al menos una estrategia de concurrencia por app móvil**: en la app Swift, cada agregación de BQ y cada emisión de evento de analytics corre fuera del main thread por construcción.

**Contribuciones del equipo Swift.**
- **Juan Felipe Ledesma** implementó los analizadores concurrentes de BQ2 / BQ6 dentro de `BusinessQuestionsViewModel`, el refresh paralelo en el `onAppear` de la pantalla, y la integración desligada de `UsageTrackingService` en `InventoryViewModel.addProduct`.
- **Santiago Orduz** implementó `DataProcessingService` con sus agregaciones desligadas, y la emisión desligada de eventos de analytics desde los call sites de escaneo, navegación y entrada a BQ.
- **Angel Peñaranda** implementó `InventoryInsightsViewModel`, que corre los refreshes de BQ3 y BQ4 concurrentemente y se despacha en paralelo con el resto de los view-models de BQ al aparecer la pantalla y al hacer pull-to-refresh.

---

## 5. Estrategia de Caché

### 5.1 Arquitectura en Dos Capas (L1 + L2) — Flutter

La app implementa un patrón **Cache-Aside** con dos capas físicas distintas para datos de API e imágenes:

```text
Solicitud de datos
      │
      ▼
  ┌──────────────────────────────────┐
  │  L1 — LRUCache<String,_Entry>    │  in-memory, O(1), se pierde al reiniciar
  │       capacity=50 (API)          │
  │       capacity=20 (BQ)           │
  └──────────────────────────────────┘
           │ MISS o EXPIRED
           ▼
  ┌──────────────────────────────────┐
  │  L2 — Hive / SharedPreferences   │  persistente entre sesiones, I/O disco
  └──────────────────────────────────┘
           │ HIT → promueve a L1
           │ MISS → null → llamada a API → put(L1+L2)
           ▼
         API / Claude
```

Se eligió **Cache-Aside** sobre Read-Through porque ofrece control granular de invalidación: cuando `InventoryNotifier` ejecuta un write exitoso, invalida exactamente la clave afectada (`CacheKeys.products`) sin necesidad de purgar todo el caché.

<!-- 📷 Image: Diagrama de arquitectura de caché L1/L2 (añadida por Luis Alfredo Borbon) -->

### 5.2 LRUCache — Implementación Interna

`LRUCache<K,V>` usa `LinkedHashMap` de `dart:collection`. El algoritmo LRU se logra con una sola propiedad de `LinkedHashMap`: **mantiene orden de inserción**. Para marcar una entrada como "reciente", se remueve y re-inserta al final; el candidato a evicción es siempre `_map.keys.first`:

```dart
// lru_cache.dart
class LRUCache<K, V> {
  final int capacity;
  final LinkedHashMap<K, V> _map = LinkedHashMap<K, V>();

  // O(1) amortizado — remove + re-insert marca como "más reciente"
  V? get(K key) {
    if (!_map.containsKey(key)) return null;
    final value = _map.remove(key) as V;
    _map[key] = value; // re-insertar al final = "más reciente"
    return value;
  }

  void put(K key, V value) {
    if (_map.containsKey(key)) {
      _map.remove(key);
    } else if (_map.length >= capacity) {
      _map.remove(_map.keys.first); // evictar LRU: el más antiguo = keys.first
    }
    _map[key] = value;
  }
}
```

### 5.3 CacheService — API Data (L1 LRU + L2 Hive)

`CacheService` implementa la caché de dos capas para los endpoints principales. Una lectura en L2 promueve automáticamente la entrada a L1 para evitar I/O en el próximo acceso:

```dart
// cache_service.dart — get()
dynamic get(String key, {bool allowStale = false}) {
  // L1: LRU in-memory (O(1), sin I/O)
  final l1Entry = _l1.get(key); // .get() ya actualiza orden LRU
  if (l1Entry != null && !l1Entry.isExpired) return l1Entry.data;

  // L2: Hive (persistente, con I/O)
  final raw = _box.get(key);
  if (raw == null) return null;

  final entry = _CacheEntry.fromJson(raw);
  if (entry.isExpired) return allowStale ? entry.data : null;

  _l1.put(key, entry); // promover a L1 para próximas lecturas
  return entry.data;
}
```

El flag `allowStale: true` permite retornar datos expirados como fallback cuando no hay red, evitando pantallas vacías por timeout.

### 5.4 BQCacheService — Resultados de BQs

Usa `LRUCache<String, _BQEntry>` (capacity=20) como L1 y `SharedPreferences` como L2 (en lugar de Hive), porque los resultados de BQ son strings JSON pequeños accedidos por clave exacta — SharedPreferences es más simple y suficiente sin necesidad de abrir un Hive box adicional:

```dart
// bq_cache_service.dart
final LRUCache<String, _BQEntry> _l1 = LRUCache(20);
static const _prefix = 'inventaria_bq_cache_';

Future<void> save(String key, Map<String, dynamic> payload,
    {Duration ttl = const Duration(hours: 12)}) async {
  _l1.put(key, _BQEntry(payload: payload, expiresAtMs: ...)); // L1 inmediato
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('$_prefix$key', jsonEncode({...}));   // L2 persistente
}
```

### 5.5 CachedNetworkImage — Caché de Imágenes

Las imágenes de productos usan `CachedNetworkImage` en lugar de `Image.network()`. Esto persiste las imágenes en disco entre sesiones y elimina el estado boilerplate (`StatefulWidget` + `_loading`):

```dart
// cached_product_image.dart — CachedProductImage
Widget build(BuildContext context) {
  return CachedNetworkImage(
    imageUrl: product.imageURL!,
    placeholder: (ctx, url) => const CircularProgressIndicator(),
    errorWidget: (ctx, url, err) => _fallbackIcon(), // nunca pantalla rota
    maxWidthDiskCache: 800,   // limita tamaño en disco
    maxHeightDiskCache: 800,
  );
}
```

El widget es `StatelessWidget` porque `cached_network_image` gestiona su propio estado interno de descarga.

<!-- 📷 Image: Comparación Image.network() vs CachedNetworkImage en la app (añadida por Luis Alfredo Borbon) -->

### 5.6 Políticas de TTL por Tipo de Recurso (Flutter)

| Recurso | Capa | TTL | Justificación |
|---------|------|-----|---------------|
| Productos | L1 (LRU) + L2 (Hive) | 5 min | Cambian frecuentemente con ventas y ajustes |
| Alertas | L1 (LRU) + L2 (Hive) | 10 min | Menos volátiles que el inventario |
| Dashboard | L1 (LRU) + L2 (Hive) | 10 min | Agrega datos; aceptable algo de stale |
| Resultados BQ | L1 (LRU) + L2 (SharedPrefs) | 12 h | Cómputos costosos vía Claude API; cambian lentamente |
| Imágenes | Disco nativo | Cache-Control del servidor | Delegado a `cached_network_image` |

### 5.7 Invalidación (Flutter)

| Evento | Acción de Invalidación |
|--------|------------------------|
| Write exitoso (create/update/delete) | `CacheService.invalidate(CacheKeys.products)` |
| Cierre de sesión | `CacheService.clearAll()` + `BQCacheService.clearAll()` |
| TTL expirado | Automático en `get()` — evicta de L1 y L2 simultáneamente |
| Cambio de tienda activa | `BQCacheService.clearAll()` |

### 5.8 Implementación en el Equipo 27 · Swift / iOS

La app Swift implementa caché en múltiples niveles para evitar recomputar analíticas en cada entrada a la pantalla y mantener el dashboard offline-first ágil. Tres capas cooperan, cada una sirviendo a un patrón de acceso distinto. El espíritu es el mismo del lado Flutter (Cache-Aside con L1 in-memory + L2 persistente), pero las primitivas son nativas de Swift Concurrency: en lugar de `LinkedHashMap` con re-inserción manual, se usa un `actor` que ofrece thread-safety por aislamiento del compilador.

**LRUCache in-memory (actor genérico).** Un `LRUCache<K,V>` genérico, respaldado por un `actor`, es reutilizado por los módulos de feature que necesitan caché in-memory rápido, thread-safe y de capacidad acotada. Implementarlo como `actor` (en lugar de una clase con `NSLock`) entrega lecturas y escrituras libres de data races por construcción bajo Swift Concurrency. Esta caché es la capa donde viven los inputs por tarjeta de BQ durante una sesión — el equivalente Swift del `LRUCache<K,V>` Dart de la sección 5.2.

**`BQCacheService` de dos capas.** Está dedicado a los resultados de Business Questions. Expone una capa in-memory para lecturas instantáneas y una capa persistente para que un usuario que reabre la app un lunes en la mañana siga viendo los BQs del viernes mientras los frescos se recomputan en background. Las entradas se invalidan en `.inventoryDidChange`, publicado por `InventoryViewModel` después de cada create / update / delete exitoso. La intención es idéntica a la del `BQCacheService` Flutter de la sección 5.4: TTL de horas para resultados costosos + invalidación granular tras un write.

**Caché a nivel de repositorio.** `ProductRepository` cachea lecturas recientes con logging a nivel de pipeline. Las lecturas repetidas de la lista de productos — que alimentan tanto la pestaña de inventario como los inputs de BQ — se sirven desde la caché del repositorio, y cada hit/miss se registra en `PipelineLogger` para que el equipo pueda verificar en campo que las vistas de analytics se sirven realmente desde caché.

| Capa de Caché | Política |
|---------------|----------|
| `LRUCache` actor in-memory | Capacidad acotada, thread-safe vía aislamiento de actor, vive durante la sesión |
| `BQCacheService` (in-memory + persistente) | Invalidada en `.inventoryDidChange`; la capa persistente sobrevive reinicios para que el dashboard de BQ se renderice instantáneamente en cold launch |
| Caché de `ProductRepository` | Refrescada en writes; cada hit/miss loggeado a través de `PipelineLogger` |

**Contribuciones del equipo Swift.**
- **Juan Felipe Ledesma** implementó el `LRUCache` actor genérico in-memory y ató la invalidación de la caché de BQ a la señal `.inventoryDidChange` para que las tarjetas de BQ nunca muestren números que contradicen la lista de inventario.
- **Santiago Orduz** implementó el `BQCacheService` de dos capas y el enhancement de caché en `ProductRepository` junto con su pipeline logging.
- **Angel Peñaranda** consume estas cachés desde `InventoryInsightsViewModel`, que sirve BQ3 y BQ4 desde la capa in-memory primero y cae al store y los analizadores subyacentes solo cuando es necesario.