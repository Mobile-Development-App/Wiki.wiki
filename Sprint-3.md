# Sprint 3 — InventarIA Wiki

## Miembros
- Borbon Holguin, Luis Alfredo
- Torres Lopez, Daniel Felipe
- Salcedo Suarez, Brayan Estiven

**Equipo 27 · Flutter**

---

## Índice
1. [Business Questions (BQs)](#1-business-questions-bqs)
2. [Estrategia de Conectividad Eventual](#2-estrategia-de-conectividad-eventual)
3. [Estrategia de Almacenamiento Local](#3-estrategia-de-almacenamiento-local)
4. [Estrategia de Multi-threading / Concurrencia](#4-estrategia-de-multi-threading--concurrencia)
5. [Estrategia de Caché](#5-estrategia-de-caché)

---

## 1. Business Questions (BQs)

Las BQs de este sprint se centran en rendimiento del sistema, retención de usuario y eficiencia operacional, construidas sobre las bases de los sprints anteriores.

### BQs Implementadas

| Nº  | Pregunta de Negocio | Tipo | Fuente de Datos | Justificación |
|-----|---------------------|------|-----------------|---------------|
| BQ1 | ¿Cuál es la latencia promedio entre la recepción de un evento de inventario y su persistencia en la base de datos? | Tipo 1 | `PipelineLogger.shared.all` (registros in-memory por etapa) | Evalúa el rendimiento del sistema y la latencia de datos, asegurando que la app entregue información de inventario confiable y oportuna. |
| BQ3 | Para un usuario que recibe una alerta de bajo stock, ¿cuántos días pasan antes de que reponga el producto específico? | Tipo 2 | `UsageTrackingService` — timestamps de alertas vs. actualizaciones de producto | Provee insight accionable para mejorar el timing de alertas y prevenir quiebres de stock. |
| BQ4 | Para un usuario notificado de un producto próximo a vencer, ¿cuáles productos marca como priorizados para venta o retiro? | Tipo 2 | `InventoryAlert` (tipo `nearExpiry`) + acciones del usuario en `product_detail_screen` | El usuario puede tomar acción inmediata para reducir desperdicio; la app apoya directamente esta decisión diaria. |
| BQ5 | ¿Cuáles pantallas o acciones frecuenta el usuario más durante sus horas pico de negocio? | Tipo 2 | `ScreenTrackerMixin` → `UsageTrackingService.trackScreenView()` | Muestra al usuario qué features son más eficientes para él en operaciones diarias y puede guiar atajos o sugerencias. |
| BQ7 | ¿Cómo afecta el uso de escaneo de código de barras vs. ingreso manual la precisión del inventario en los últimos 30 días? | Tipo 2 | `UsageTrackingService.trackManualInventoryCorrection()` + `ScanScreen` events | Informa mejoras de features y recomendaciones para mejorar precisión para los usuarios. |
| BQ8 | ¿Cuáles features analíticos (alertas, reportes, recomendaciones) accede el usuario más en una semana, y cuáles casi nunca? | Tipo 2 | `ScreenTrackerMixin` — eventos de `business_questions_screen`, `analytics_screen`, `usage_insights_screen` | Guía mejoras dirigidas y simplifica el flujo del usuario basado en uso real. |

### Pipeline de Datos para BQ1

BQ1 es la única BQ de Tipo 1 del sprint. Mide latencia real de las etapas del pipeline usando `PipelineLogger`, un singleton in-memory que registra cada operación con su duración medida por `Stopwatch`:

```dart
// sprint3_bq_provider.dart — BQ1Notifier._computeLatencies()
Duration avg(PipelineStage stage) {
  final matching = records.where((r) => r.stage == stage && r.latency != Duration.zero);
  if (matching.isEmpty) return Duration.zero;
  final total = matching.fold<int>(0, (sum, r) => sum + r.latency.inMicroseconds);
  return Duration(microseconds: total ~/ matching.length);
}

final ingestion  = avg(PipelineStage.ingestion);   // HTTP recibe respuesta
final storage    = avg(PipelineStage.storage);      // Hive/SharedPreferences escribe
final processing = avg(PipelineStage.processing);   // DataProcessingService agrega
final computation= avg(PipelineStage.computation);  // cálculos BQ
```

Los resultados de BQ1 se cachean en `BQCacheService` (TTL 12 h) para evitar recalcular en cada rebuild del provider.

---

## 2. Estrategia de Conectividad Eventual

### 2.1 Descripción de la Estrategia

Adoptamos un enfoque **Offline-First** complementado con una **Retry Queue** persistente en Hive y **Optimistic Updates** inmediatos en el estado local.

La app prioriza la disponibilidad de datos locales: el usuario puede crear, editar y eliminar productos sin conexión. Las operaciones se sincronizan con el servidor tan pronto se recupera la conectividad, en orden **FIFO estricto** para preservar la consistencia (un `POST` debe ejecutarse antes que el `PATCH` del mismo recurso).

### 2.2 Componentes del Sistema

```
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

### 2.3 Optimistic Updates

`InventoryNotifier` implementa optimistic updates: el estado local se actualiza **inmediatamente** antes de esperar respuesta del servidor. Si la API falla, la operación se encola para reintento:

```dart
// inventory_provider.dart — updateProduct()

// 1. Optimistic update: refleja el cambio de inmediato en la UI
final s   = state.value!;
final idx = s.products.indexWhere((p) => p.id == product.id);
if (idx != -1) {
  final updated = [...s.products]..[idx] = product;
  _update((_) => s.copyWith(products: updated, ...));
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

### 2.4 Cola Offline (OfflineQueueService)

La cola persiste en el Hive box `pending_ops`. Cada `OfflineOperation` tiene:

| Campo | Descripción |
|-------|-------------|
| `id` | UUID v4 — clave primaria en el box |
| `type` | `addProduct \| updateProduct \| deleteProduct \| recordSale` |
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

### 2.5 Escenarios Cubiertos

| Escenario | Comportamiento |
|-----------|----------------|
| **Sin internet** | Operaciones se encolan en Hive. UI muestra badge con `pendingOpsCount`. Lectura desde caché local. |
| **Conexión intermitente** | `offlineQueueWatcherProvider` detecta reconexión y drena la cola con el executor registrado. |
| **Conflictos de datos** | Estrategia **Last Write Wins (LWW)** por timestamp. El servidor es fuente de verdad; el caché se invalida tras cada sync exitoso. |

---

## 3. Estrategia de Almacenamiento Local

### 3.1 Resumen — Tres Mecanismos Independientes

| Mecanismo | Librería | Box / Key prefix | Tipo de Datos | Justificación |
|-----------|----------|-----------------|---------------|---------------|
| **Hive** | `hive_flutter` | `api_cache`, `pending_ops` | Caché API estructurada + Cola offline | I/O binario rápido, sin JOINs; ideal para objetos serializados con acceso por clave |
| **SharedPreferences** | `shared_preferences` | `inventaria_*`, `inventaria_bq_cache_*` | Tokens, audit trail, resultados BQ | Acceso por clave exacta O(1), sin queries; datos pequeños y planos |
| **cached_network_image** | `cached_network_image` | Directorio de caché nativo del SO | Imágenes de productos | Gestión automática de caché en disco con LRU nativo del paquete |

La separación de mecanismos no es arbitraria: Hive soporta valores estructurados (Map serializado) con acceso eficiente para grandes volúmenes; SharedPreferences es óptimo para strings/primitivos con clave exacta; `cached_network_image` delega la gestión de imágenes al sistema operativo con soporte HTTP cache headers.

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

### 3.4 Tabla de Datos Persistidos

| Dato | Mecanismo | Scope | Justificación |
|------|-----------|-------|---------------|
| Productos, alertas, dashboard | Hive `api_cache` | Sesión + disco | Caché API con TTL por tipo de recurso |
| Operaciones CRUD pendientes | Hive `pending_ops` | Disco (sobrevive kill) | Persistencia crítica; debe sobrevivir cierre de app |
| JWT token | SharedPreferences | Disco | String plano, acceso por clave única |
| Resultados de BQs | SharedPreferences | Disco | Acceso por clave exacta; datos < 50 KB |
| Audit trail | SharedPreferences | Disco | Array JSON hasta 1 000 eventos |
| Imágenes de productos | cached_network_image disk | Disco | Gestión automática con límite 800×800 px |

---

## 4. Estrategia de Multi-threading / Concurrencia

### 4.1 Tres Mecanismos en Uso

Flutter no tiene hilos en el sentido clásico, pero gestiona concurrencia con tres mecanismos complementarios usados explícitamente en este sprint:

| Mecanismo | Cuándo se usa | Archivos |
|-----------|---------------|----------|
| `async/await` | Operaciones I/O (red, Hive, SharedPreferences) que no bloquean el hilo UI | Todos los providers y services |
| `compute()` (Isolate) | Agregaciones CPU-intensivas sobre catálogos grandes | `data_processing_service.dart` |
| `Future.wait()` | Cargar múltiples recursos en paralelo | `inventory_provider.dart` |

### 4.2 async/await — I/O sin Bloqueo

Toda interacción con red (`ApiService`), Hive y SharedPreferences es `async`. La regla del proyecto es que ninguna operación I/O corre en el hilo de UI (rater thread), garantizando 60 fps constantes.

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
Future<AggregationResult<...>> aggregateStockByCategoryAsync(
    List<Product> products) async {
  final rows = products.map(_productToMap).toList(); // serializar
  final rawResult = await compute(_isolateStockByCategory, rows); // Isolate
  return AggregationResult(data: rawResult.map(_toStockLevelData).toList(), ...);
}
```

### 4.4 `Future.wait()` — Carga Paralela

`InventoryNotifier` usa `Future.wait()` en la inicialización para cargar productos, alertas y dashboard **en paralelo** en lugar de secuencialmente, reduciendo el tiempo de carga inicial:

```dart
// inventory_provider.dart — _loadData()
final results = await Future.wait([
  _fetchProducts(),   // ~150ms
  _fetchAlerts(),     // ~80ms
  _fetchDashboard(),  // ~60ms
  // Total con wait: ~150ms (el más lento)
  // Total secuencial hubiera sido: ~290ms
]);

final products  = results[0] as List<Product>;
final alerts    = results[1] as List<InventoryAlert>;
final dashboard = results[2] as DashboardStats?;
```

### 4.5 Tabla de Casos de Uso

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

---

## 5. Estrategia de Caché

### 5.1 Arquitectura en Dos Capas (L1 + L2)

La app implementa un patrón **Cache-Aside** con dos capas físicas distintas para datos de API e imágenes:

```
Solicitud de datos
      │
      ▼
  ┌──────────────────────────────────┐
  │  L1 — LRUCache<String,_Entry>   │  in-memory, O(1), se pierde al reiniciar
  │       capacity=50 (API)         │
  │       capacity=20 (BQ)          │
  └──────────────────────────────────┘
           │ MISS o EXPIRED
           ▼
  ┌──────────────────────────────────┐
  │  L2 — Hive / SharedPreferences  │  persistente entre sesiones, I/O disco
  └──────────────────────────────────┘
           │ HIT → promueve a L1
           │ MISS → null → llamada a API → put(L1+L2)
           ▼
         API / Claude
```

Se eligió **Cache-Aside** sobre Read-Through porque ofrece control granular de invalidación: cuando `InventoryNotifier` ejecuta un write exitoso, invalida exactamente la clave afectada (`CacheKeys.products`) sin necesidad de purgar todo el caché.

### 5.2 LRUCache — Implementación Interna

`LRUCache<K,V>` usa `LinkedHashMap` de `dart:collection`. El algoritmo LRU se logra con una sola propiedad de `LinkedHashMap`: **mantiene orden de inserción**. Para marcar una entrada como "reciente", se remueve y se re-inserta al final; el candidato a evicción es siempre `_map.keys.first`:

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

### 5.3 CacheService — API Data (L1 Hive + L2 LRU)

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
  await prefs.setString('$_prefix$key', jsonEncode({...}));    // L2 persistente
}
```

### 5.5 CachedNetworkImage — Caché de Imágenes

Las imágenes de productos usan `CachedNetworkImage` en lugar de `Image.network()`. Esto persiste las imágenes en disco entre sesiones y elimina el estado boilerplate (`StatefulWidget` + `_loading`):

```dart
// cached_product_image.dart — CachedProductImage
Widget build(BuildContext context) {
  return CachedNetworkImage(
    imageUrl: product.imageURL!,
    placeholder: (ctx, url) => CircularProgressIndicator(...),
    errorWidget: (ctx, url, err) => _fallbackIcon(), // nunca pantalla rota
    maxWidthDiskCache: 800,   // limita tamaño en disco
    maxHeightDiskCache: 800,
  );
}
```

El widget es `StatelessWidget` porque `cached_network_image` gestiona su propio estado interno de descarga.

### 5.6 Políticas de TTL por Tipo de Recurso

| Recurso | Capa | TTL | Justificación |
|---------|------|-----|---------------|
| Productos | L1 (LRU) + L2 (Hive) | 5 min | Cambian frecuentemente con ventas y ajustes |
| Alertas | L1 (LRU) + L2 (Hive) | 10 min | Menos volátiles que el inventario |
| Dashboard | L1 (LRU) + L2 (Hive) | 10 min | Agrega datos; aceptable algo de stale |
| Resultados BQ | L1 (LRU) + L2 (SharedPrefs) | 12 h | Cómputos costosos vía Claude API; cambian lentamente |
| Imágenes | Disco nativo | Cache-Control del servidor | Delegado a `cached_network_image` |

### 5.7 Invalidación

| Evento | Acción de Invalidación |
|--------|------------------------|
| Write exitoso (create/update/delete) | `CacheService.invalidate(CacheKeys.products)` |
| Cierre de sesión | `CacheService.clearAll()` + `BQCacheService.clearAll()` |
| TTL expirado | Automático en `get()` — evicta de L1 y L2 simultáneamente |
| Cambio de tienda activa | `BQCacheService.clearAll()` |
