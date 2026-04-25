# Sprint 3 — InventarIA Wiki · Equipo 27

## Miembros

### Flutter
- Borbon Holguin, Luis Alfredo
- Torres Lopez, Daniel Felipe
- Salcedo Suarez, Brayan Estiven

### Swift / iOS
- Angel Peñaranda
- Juan Felipe Ledesma
- Santiago Orduz

---

## Índice

1. [Business Questions (BQs)](#1-business-questions-bqs)
   - [1.1 Flutter — BQs Implementadas](#11-flutter--bqs-implementadas)
   - [1.2 Flutter — Pipeline de Datos para BQ1](#12-flutter--pipeline-de-datos-para-bq1)
   - [1.3 Swift / iOS — BQs Implementadas](#13-swift--ios--bqs-implementadas)
2. [Estrategia de Conectividad Eventual](#2-estrategia-de-conectividad-eventual)
   - [2.1 Descripción General](#21-descripción-general)
   - [2.2 Flutter — Componentes del Sistema](#22-flutter--componentes-del-sistema)
   - [2.3 Flutter — Optimistic Updates](#23-flutter--optimistic-updates)
   - [2.4 Flutter — Cola Offline (OfflineQueueService)](#24-flutter--cola-offline-offlinequeueservice)
   - [2.5 Flutter — Escenarios Cubiertos](#25-flutter--escenarios-cubiertos)
   - [2.6 Swift / iOS — Implementación](#26-swift--ios--implementación)
3. [Estrategia de Almacenamiento Local](#3-estrategia-de-almacenamiento-local)
   - [3.1 Flutter — Tres Mecanismos Independientes](#31-flutter--tres-mecanismos-independientes)
   - [3.2 Flutter — Hive: Cola Offline y Caché API](#32-flutter--hive-cola-offline-y-caché-api)
   - [3.3 Flutter — SharedPreferences: Tres Usos Distintos](#33-flutter--sharedpreferences-tres-usos-distintos)
   - [3.4 Flutter — Tabla de Datos Persistidos](#34-flutter--tabla-de-datos-persistidos)
   - [3.5 Swift / iOS — Implementación](#35-swift--ios--implementación)
4. [Estrategia de Multi-threading / Concurrencia](#4-estrategia-de-multi-threading--concurrencia)
   - [4.1 Flutter — Tres Mecanismos en Uso](#41-flutter--tres-mecanismos-en-uso)
   - [4.2 Flutter — async/await](#42-flutter--asyncawait)
   - [4.3 Flutter — Isolates vía compute()](#43-flutter--isolates-vía-compute)
   - [4.4 Flutter — Future.wait()](#44-flutter--futurewait)
   - [4.5 Flutter — Tabla de Casos de Uso](#45-flutter--tabla-de-casos-de-uso)
   - [4.6 Swift / iOS — Implementación](#46-swift--ios--implementación)
5. [Estrategia de Caché](#5-estrategia-de-caché)
   - [5.1 Flutter — Arquitectura en Dos Capas (L1 + L2)](#51-flutter--arquitectura-en-dos-capas-l1--l2)
   - [5.2 Flutter — LRUCache: Implementación Interna](#52-flutter--lrucache-implementación-interna)

---

## 1. Business Questions (BQs)

Las BQs de este sprint se centran en rendimiento del sistema, retención de usuario y eficiencia operacional, construidas sobre las bases de los sprints anteriores.

---

### 1.1 Flutter — BQs Implementadas

| Nº | Pregunta de Negocio | Tipo | Fuente de Datos | Justificación |
|----|---------------------|------|-----------------|---------------|
| BQ1 | ¿Cuál es la latencia promedio entre la recepción de un evento de inventario y su persistencia en la base de datos? | Tipo 1 | `PipelineLogger.shared.all` (registros in-memory por etapa) | Evalúa el rendimiento del sistema y la latencia de datos, asegurando que la app entregue información de inventario confiable y oportuna. |
| BQ3 | Para un usuario que recibe una alerta de bajo stock, ¿cuántos días pasan antes de que reponga el producto específico? | Tipo 2 | `UsageTrackingService` — timestamps de alertas vs. actualizaciones de producto | Provee insight accionable para mejorar el timing de alertas y prevenir quiebres de stock. |
| BQ4 | Para un usuario notificado de un producto próximo a vencer, ¿cuáles productos marca como priorizados para venta o retiro? | Tipo 2 | `InventoryAlert` (tipo `nearExpiry`) + acciones del usuario en `product_detail_screen` | El usuario puede tomar acción inmediata para reducir desperdicio; la app apoya directamente esta decisión diaria. |
| BQ5 | ¿Cuáles pantallas o acciones frecuenta el usuario más durante sus horas pico de negocio? | Tipo 2 | `ScreenTrackerMixin → UsageTrackingService.trackScreenView()` | Muestra al usuario qué features son más eficientes para él en operaciones diarias y puede guiar atajos o sugerencias. |
| BQ7 | ¿Cómo afecta el uso de escaneo de código de barras vs. ingreso manual la precisión del inventario en los últimos 30 días? | Tipo 2 | `UsageTrackingService.trackManualInventoryCorrection()` + `ScanScreen` events | Informa mejoras de features y recomendaciones para mejorar precisión para los usuarios. |
| BQ8 | ¿Cuáles features analíticos (alertas, reportes, recomendaciones) accede el usuario más en una semana, y cuáles casi nunca? | Tipo 2 | `ScreenTrackerMixin` — eventos de `business_questions_screen`, `analytics_screen`, `usage_insights_screen` | Guía mejoras dirigidas y simplifica el flujo del usuario basado en uso real. |

---

### 1.2 Flutter — Pipeline de Datos para BQ1

BQ1 es la única BQ de Tipo 1 del sprint. Mide latencia real de las etapas del pipeline usando `PipelineLogger`, un singleton in-memory que registra cada operación con su duración medida por `Stopwatch`:

```dart
// sprint3_bq_provider.dart — BQ1Notifier._computeLatencies()
Duration avg(PipelineStage stage) {
  final matching = records.where((r) => r.stage == stage && r.latency != Duration.zero);
  if (matching.isEmpty) return Duration.zero;
  final total = matching.fold<int>(0, (sum, r) => sum + r.latency.inMicroseconds);
  return Duration(microseconds: total ~/ matching.length);
}

final ingestion   = avg(PipelineStage.ingestion);    // HTTP recibe respuesta
final storage     = avg(PipelineStage.storage);      // Hive/SharedPreferences escribe
final processing  = avg(PipelineStage.processing);   // DataProcessingService agrega
final computation = avg(PipelineStage.computation);  // cálculos BQ
```

Los resultados de BQ1 se cachean en `BQCacheService` (TTL 12 h) para evitar recalcular en cada rebuild del provider.

---

### 1.3 Swift / iOS — BQs Implementadas

La app iOS expone ocho tarjetas de BQ on-device dentro de `BusinessQuestionsView`, alcanzable desde la pestaña **Analytics**. La pantalla está conectada a tres view-models para que las tarjetas se refresquen concurrentemente al aparecer y al hacer pull-to-refresh, y muestra un banner de conectividad cuando está offline.

| Nº | Pregunta de Negocio | Tipo | Implementación en Swift |
|----|---------------------|------|-------------------------|
| BQ1 | ¿Cuál es la latencia promedio entre la recepción de un evento de inventario y su persistencia en la base de datos? | Tipo 1 | La latencia se muestrea dentro de `ProductRepository` cuando un evento de producto fluye desde recepción hasta persistencia, y se expone al dashboard de BQs vía el pipeline de analytics. |
| BQ2 | ¿Cuál es la valoración actual del inventario? | Tipo 2 | Un analizador de valoración corre concurrentemente con BQ6 dentro de `BusinessQuestionsViewModel` y se renderiza en `InventoryValuationCard`. La caché se invalida cuando `InventoryViewModel` publica `.inventoryDidChange`. |
| BQ3 | Para un usuario que recibe una alerta de bajo stock, ¿cuántos días pasan antes de que reponga el producto específico? | Tipo 2 | `RestockCycleAnalyzer` + `RestockCycleStore` computan y persisten el tiempo entre la señal de bajo stock y el siguiente restock; se expone en `RestockCyclesCard` a través de `InventoryInsightsViewModel`. |
| BQ4 | Para un usuario notificado de un producto próximo a vencer, ¿cuáles productos marca como priorizados para venta o retiro? | Tipo 2 | `ExpirationInsightsAnalyzer` junto con los modelos `ExpirationUrgency` y `ExpirationAction` alimenta `ExpirationActionCard`, donde el usuario prioriza productos para venta o retiro. |
| BQ5 | ¿Cuáles pantallas o acciones frecuenta el usuario más durante sus horas pico de negocio? | Tipo 2 | Los eventos de navegación emitidos por `AnalyticsLogService` son agregados por `DataProcessingService` en una tarea desligada (detached) para alimentar la tarjeta de horas pico. |
| BQ6 | ¿Cuándo es el usuario más activo en la app? | Tipo 2 | `InventoryViewModel.addProduct` emite un evento `.productCreated` vía `UsageTrackingService` en una `Task.detached` con QoS `.utility`; el histograma resultante se renderiza en `PeakActivityHoursCard`. |
| BQ7 | ¿Cómo afecta el uso de escaneo de código de barras vs. ingreso manual la precisión del inventario en los últimos 30 días? | Tipo 2 | Los eventos de escaneo e ingreso manual emitidos desde sus flujos son agregados por `DataProcessingService` para computar la comparación. |
| BQ8 | ¿Cuáles features analíticos accede el usuario más en una semana, y cuáles casi nunca? | Tipo 2 | Los eventos de entrada a BQ se emiten cada vez que el usuario abre la pantalla de BQs o una tarjeta específica; el histograma se computa en `DataProcessingService` y se renderiza en la tarjeta correspondiente. |

> Aunque la lista original de BQs del Sprint 3 (Flutter) enumera BQ1, BQ3, BQ4, BQ5, BQ7 y BQ8, la implementación en Swift también ship-ea BQ2 y BQ6 como tarjetas on-device, para un total de **ocho tarjetas** montadas en el dashboard.

**Contribuciones del equipo Swift:**

- **Juan Felipe Ledesma** es dueño de BQ2 y BQ6 en iOS: implementó los analizadores concurrentes de valoración y horas pico, `BusinessQuestionsViewModel`, la pantalla `BusinessQuestionsView` con el banner de conectividad, y las tarjetas `InventoryValuationCard` y `PeakActivityHoursCard`. También conectó `InventoryViewModel.addProduct` con `UsageTrackingService` y entregó la integración que finalmente monta las ocho tarjetas en el dashboard.
- **Angel Peñaranda** es dueño de BQ3 y BQ4: implementó `InventoryInsightsViewModel`, `RestockCyclesCard` y `ExpirationActionCard`, junto con `RestockCycleAnalyzer`, `ExpirationInsightsAnalyzer` y los modelos `ExpirationUrgency` / `ExpirationAction` / `ExpirationInsightsDashboard` que los respaldan.
- **Santiago Orduz** es dueño del backbone de BQ1 / BQ5 / BQ7 / BQ8: implementó el view-model y el punto de entrada de las tarjetas, el `DataProcessingService` que corre las agregaciones, la emisión de analytics desde escaneo, navegación y entrada a BQ, y el enhancement de `ProductRepository` que muestrea la latencia de ingestión de BQ1.

---

## 2. Estrategia de Conectividad Eventual

### 2.1 Descripción General

Ambas plataformas adoptan un enfoque **Offline-First** complementado con una **Retry Queue persistente** y **Optimistic Updates** inmediatos en el estado local.

La app prioriza la disponibilidad de datos locales: el usuario puede crear, editar y eliminar productos sin conexión. Las operaciones se sincronizan con el servidor tan pronto se recupera la conectividad, en orden **FIFO estricto** para preservar la consistencia (un `POST` debe ejecutarse antes que el `PATCH` del mismo recurso).

---

### 2.2 Flutter — Componentes del Sistema

```
ConnectivityService          ──broadcast Stream<bool>──►  connectivityProvider
      │                                                         │
      │                                                  offlineQueueWatcherProvider
      │                                                         │
      └──────────────────────────────────────────────►  InventoryNotifier
                                                               │
                                                    OfflineQueueService (Hive)
```

**`ConnectivityService`** — Singleton que envuelve `connectivity_plus`. Usa `StreamController.broadcast()` para que múltiples listeners puedan suscribirse sin interferencia. Emite solo cuando hay un cambio real de estado:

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

---

### 2.3 Flutter — Optimistic Updates

`InventoryNotifier` implementa optimistic updates: el estado local se actualiza inmediatamente antes de esperar respuesta del servidor. Si la API falla, la operación se encola para reintento:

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

---

### 2.4 Flutter — Cola Offline (OfflineQueueService)

La cola persiste en el Hive box `pending_ops`. Cada `OfflineOperation` tiene:

| Campo | Descripción |
|-------|-------------|
| `id` | UUID v4 — clave primaria en el box |
| `type` | `addProduct` / `updateProduct` / `deleteProduct` / `recordSale` |
| `payload` | JSON-encoded `Map` con los datos de la operación |
| `enqueuedAt` | ISO-8601 timestamp — usado para ordenamiento FIFO |
| `retryCount` | Entero; max 3 intentos; se descarta si se supera |

El drenado es FIFO por `enqueuedAt`:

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

---

### 2.5 Flutter — Escenarios Cubiertos

| Escenario | Comportamiento |
|-----------|----------------|
| Sin internet | Operaciones se encolan en Hive. UI muestra badge con `pendingOpsCount`. Lectura desde caché local. |
| Conexión intermitente | `offlineQueueWatcherProvider` detecta reconexión y drena la cola con el executor registrado. |
| Conflictos de datos | Estrategia **Last Write Wins (LWW)** por timestamp. El servidor es fuente de verdad; el caché se invalida tras cada sync exitoso. |

---

### 2.6 Swift / iOS — Implementación

La app iOS implementa el comportamiento offline-first a través de tres servicios Swift que cubren detección de red, encolamiento persistente y replay al reconectarse.

**`ConnectivityService`** es un actor pequeño que publica un stream de transiciones de red (online ↔ offline). El resto de la app se suscribe a este stream en lugar de hacer polling, de manera que el banner de conectividad en `BusinessQuestionsView`, los triggers de la cola offline y las políticas de retry reaccionan a una única fuente de verdad. Es el equivalente Swift al `connectivityProvider` de Flutter, pero usando una propiedad `AsyncStream` expuesta sobre `NWPathMonitor`.

**`OfflineQueueService`** junto con `QueuedOperation` implementa una cola FIFO tipada y persistente que captura cada operación mutante mientras el dispositivo está offline. Cada `QueuedOperation` es un payload auto-descriptivo (tipo de operación + entidad + timestamp), por lo que la cola sobrevive reinicios de la app y puede reproducirse en orden determinístico. La cola cubre paridad completa de create / update / delete, con el mismo orden FIFO estricto por timestamp para evitar conflictos entre un `POST` y un `PATCH` del mismo recurso.

**Replay al reconectarse.** Los handlers de replay se inicializan al arrancar la app. En el momento en que se restaura la conectividad, las operaciones encoladas se desencolan y se re-ejecutan en orden, con los errores re-enrutados a la cola para un intento futuro. Tras un replay exitoso, la caché de valoración de BQ se invalida a través de la misma señal `.inventoryDidChange` que el resto de la app ya escucha.

**Mapeo a los escenarios cubiertos:**

| Escenario | Comportamiento en iOS |
|-----------|----------------------|
| Sin internet | Las operaciones se encolan en `OfflineQueueService` (persistencia que sobrevive process kill). `BusinessQuestionsView` muestra banner offline. Las lecturas de inventario se sirven desde el caché del repositorio. |
| Conexión intermitente | El stream de `ConnectivityService` dispara los handlers de replay registrados al arranque, que drenan la cola FIFO con la API real. |
| Conflictos de datos | LWW por timestamp; el backend es fuente de verdad y el caché del repositorio se invalida vía `.inventoryDidChange` tras cada write exitoso. |

**Contribuciones del equipo Swift:**

- **Santiago Orduz** es dueño exclusivo de la plomería offline-first de iOS: `ConnectivityService`, `OfflineQueueService` + `QueuedOperation`, la integración que cablea las escrituras offline a través de la cola, la paridad completa update/delete, y el bootstrapping de los handlers de replay al arranque.
- **Juan Felipe Ledesma** integró el stream de conectividad en `BusinessQuestionsView` para que el dashboard exponga su estado offline al usuario, y alineó la invalidación de la caché de BQ con la señal `.inventoryDidChange` emitida tras el replay.
- **Angel Peñaranda** actuó como integrador del equipo para el trabajo offline-first, revisando y mergeando los PRs que aterrizaron los servicios de Santiago en main.

---

## 3. Estrategia de Almacenamiento Local

### 3.1 Flutter — Tres Mecanismos Independientes

| Mecanismo | Librería | Box / Key prefix | Tipo de Datos | Justificación |
|-----------|----------|-----------------|---------------|---------------|
| Hive | `hive_flutter` | `api_cache`, `pending_ops` | Caché API estructurada + Cola offline | I/O binario rápido, sin JOINs; ideal para objetos serializados con acceso por clave |
| SharedPreferences | `shared_preferences` | `inventaria_*`, `inventaria_bq_cache_*` | Tokens, audit trail, resultados BQ | Acceso por clave exacta O(1), sin queries; datos pequeños y planos |
| cached_network_image | `cached_network_image` | Directorio de caché nativo del SO | Imágenes de productos | Gestión automática de caché en disco con LRU nativo del paquete |

La separación de mecanismos no es arbitraria: Hive soporta valores estructurados con acceso eficiente para grandes volúmenes; SharedPreferences es óptimo para strings/primitivos con clave exacta; `cached_network_image` delega la gestión de imágenes al sistema operativo con soporte de HTTP cache headers.

---

### 3.2 Flutter — Hive: Cola Offline y Caché API

**Box `pending_ops`** — Almacena `OfflineOperation` serializado. Soporta escrituras frecuentes (cada CRUD offline) y ordenamiento FIFO por timestamp sin consultas SQL.

**Box `api_cache`** — Almacena `_CacheEntry` serializado (`payload` + `cachedAt` + `ttlMs`). Es la capa L2 del `CacheService`. Ver sección 5 para el flujo completo.

---

### 3.3 Flutter — SharedPreferences: Tres Usos Distintos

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

---

### 3.4 Flutter — Tabla de Datos Persistidos

| Dato | Mecanismo | Scope | Justificación |
|------|-----------|-------|---------------|
| Productos, alertas, dashboard | Hive `api_cache` | Sesión + disco | Caché API con TTL por tipo de recurso |
| Operaciones CRUD pendientes | Hive `pending_ops` | Disco (sobrevive kill) | Persistencia crítica; debe sobrevivir cierre de app |
| JWT token | SharedPreferences | Disco | String plano, acceso por clave única |
| Resultados de BQs | SharedPreferences | Disco | Acceso por clave exacta; datos < 50 KB |
| Audit trail | SharedPreferences | Disco | Array JSON hasta 1 000 eventos |
| Imágenes de productos | `cached_network_image` disk | Disco | Gestión automática con límite 800×800 px |

---

### 3.5 Swift / iOS — Implementación

La app iOS persiste en el dispositivo los datos necesarios para (a) preservar las acciones del usuario realizadas offline y (b) alimentar las analíticas del Sprint 3 sin un round-trip de red. Cada store está elegido para el patrón de acceso de los datos que aloja.

| Tipo de Dato | Descripción | Justificación |
|--------------|-------------|---------------|
| Operaciones offline pendientes | Cola de instancias `QueuedOperation` capturadas por `OfflineQueueService` mientras el dispositivo está offline | Sobrevive a la terminación del proceso, así un producto creado sin internet llega al backend después del próximo arranque |
| Ciclos de restock | Log por producto de timestamps de alerta de bajo stock y de restock, persistido por `RestockCycleStore` | Input requerido para `RestockCycleAnalyzer` (BQ3); permite responder BQ3 completamente offline |
| Insights de expiración | Representaciones on-device de `ExpirationUrgency`, `ExpirationAction` y `ExpirationInsightsDashboard` | Input requerido para `ExpirationInsightsAnalyzer` (BQ4); permite responder BQ4 completamente offline |
| Log de eventos de analytics | Instancias de `AnalyticsEvent` (escaneo, ingreso manual, navegación, entrada a BQ) loggeadas a través de `PipelineLogger` | El log local alimenta BQ5, BQ6, BQ7 y BQ8 a lo largo del tiempo, incluso después de una semana de uso offline |
| Snapshots del caché del repositorio | `ProductRepository` retiene lecturas recientes de productos y metadatos | Respalda los inputs de BQ y la pestaña de inventario sin llamadas de red recurrentes |

> A diferencia del lado Flutter, donde el almacenamiento local se concentra en dos tecnologías (Hive + SharedPreferences), en iOS los stores son **dominio-específicos**: cada analizador de BQ tiene su propio store optimizado para su patrón de acceso. Esto evita acoplar `RestockCycleStore` (escrituras frecuentes, pequeñas) con la cola de operaciones offline (escrituras críticas, payloads grandes).

**Contribuciones del equipo Swift:**

- **Angel Peñaranda** implementó `RestockCycleStore` y los modelos de datos de expiración on-device (`ExpirationUrgency`, `ExpirationAction`, `ExpirationInsightsDashboard`).
- **Santiago Orduz** implementó la persistencia detrás de `OfflineQueueService` y el log de eventos `PipelineLogger` + `AnalyticsLogService`, además del enhancement de caché en `ProductRepository`.
- **Juan Felipe Ledesma** consume estos stores desde `BusinessQuestionsViewModel` e `InventoryViewModel`, y asegura que la caché de valoración de BQ se mantenga consistente con el store on-device vía la señal `.inventoryDidChange`.

---

## 4. Estrategia de Multi-threading / Concurrencia

### 4.1 Flutter — Tres Mecanismos en Uso

Flutter no tiene hilos en el sentido clásico, pero gestiona concurrencia con tres mecanismos complementarios usados explícitamente en este sprint:

| Mecanismo | Cuándo se usa | Archivos |
|-----------|--------------|----------|
| `async/await` | Operaciones I/O (red, Hive, SharedPreferences) que no bloquean el hilo UI | Todos los providers y services |
| `compute()` (Isolate) | Agregaciones CPU-intensivas sobre catálogos grandes | `data_processing_service.dart` |
| `Future.wait()` | Cargar múltiples recursos en paralelo | `inventory_provider.dart` |

---

### 4.2 Flutter — async/await

Toda interacción con red (`ApiService`), Hive y SharedPreferences es async. La regla del proyecto es que ninguna operación I/O corre en el hilo de UI (raster thread), garantizando 60 fps constantes.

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

---

### 4.3 Flutter — Isolates vía compute()

`DataProcessingService` expone versiones `*Async` de cada agregación que delegan el cómputo a un Isolate limpio usando `compute()`. Las funciones pasadas a `compute()` deben ser top-level o static — no pueden capturar closures porque un Isolate tiene su propio heap y no comparte memoria con el hilo principal:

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

Los modelos de dominio se serializan a `Map<String, dynamic>` plano (wire format) antes de enviarse al Isolate:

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

---

### 4.4 Flutter — Future.wait()

`InventoryNotifier` usa `Future.wait()` en la inicialización para cargar productos, alertas y dashboard en paralelo, reduciendo el tiempo de carga inicial:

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

---

### 4.5 Flutter — Tabla de Casos de Uso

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

### 4.6 Swift / iOS — Implementación

La app Swift usa **Swift Structured Concurrency** (`async / await`, `Task`, `Task.detached`) para mantener la UI responsiva mientras el trabajo más pesado corre en background. La arquitectura se centra en tres patrones, conceptualmente análogos a los de Flutter pero con primitivas distintas: lo que en Flutter es `Future.wait()` en Swift es un grupo de `async let` paralelos; lo que en Flutter es `compute()` (Isolate aislado) en Swift es `Task.detached` (tarea fuera de la jerarquía estructurada).

**Analizadores concurrentes de BQ.** `BusinessQuestionsViewModel` corre los analizadores de BQ2 (valoración) y BQ6 (horas pico) concurrentemente con `async let`, espera ambos resultados con `await`, y luego publica el estado fusionado del view-model. `InventoryInsightsViewModel` hace lo mismo para BQ3 y BQ4. En `BusinessQuestionsView.onAppear` y al hacer pull-to-refresh, los tres view-models se refrescan en paralelo. Cada tarjeta expone un footer con tiempo de wall-clock para que el beneficio del multi-threading sea observable desde la UI.

**Pipeline de agregación desligado (detached).** `DataProcessingService` es el hogar de las agregaciones más pesadas y multi-fuente detrás de BQ5, BQ7 y BQ8. Lanza `Task.detached` para que la agregación nunca herede la prioridad ni el aislamiento de actor del contexto que la llama, lo que evita que el dashboard de BQs bloquee el main thread o compita con el trabajo de UI.

**Logging desligado (fire-and-forget).** `InventoryViewModel.addProduct` emite un evento `.productCreated` vía `UsageTrackingService` en una `Task.detached` con QoS `.utility`, así el logging nunca retrasa el flujo de creación del usuario. El mismo patrón fire-and-forget se usa para los eventos de escaneo, navegación y entrada a BQ emitidos desde `AnalyticsLogService`.

| Caso de Uso | Implementación |
|-------------|----------------|
| Refresh de BQ2 + BQ6 | Analizadores async concurrentes dentro de `BusinessQuestionsViewModel` (vía `async let`) |
| Refresh de BQ3 + BQ4 | Analizadores async concurrentes dentro de `InventoryInsightsViewModel` (vía `async let`) |
| Agregación de BQ5 / BQ7 / BQ8 | `Task.detached` dentro de `DataProcessingService` |
| Emisión de eventos de analytics | `Task.detached` desde `AnalyticsLogService` y `UsageTrackingService` |
| Refresh inicial de los tres view-models | Tareas paralelas en `BusinessQuestionsView.onAppear` |

**Contribuciones del equipo Swift:**

- **Juan Felipe Ledesma** implementó los analizadores concurrentes de BQ2 / BQ6 dentro de `BusinessQuestionsViewModel`, el refresh paralelo en el `onAppear` de la pantalla, y la integración desligada de `UsageTrackingService` en `InventoryViewModel.addProduct`.
- **Santiago Orduz** implementó `DataProcessingService` con sus agregaciones desligadas, y la emisión desligada de eventos de analytics desde los call sites de escaneo, navegación y entrada a BQ.
- **Angel Peñaranda** implementó `InventoryInsightsViewModel`, que corre los refreshes de BQ3 y BQ4 concurrentemente y se despacha en paralelo con el resto de los view-models de BQ al aparecer la pantalla y al hacer pull-to-refresh.

---

## 5. Estrategia de Caché

### 5.1 Flutter — Arquitectura en Dos Capas (L1 + L2)

La app implementa un patrón **Cache-Aside** con dos capas físicas distintas para datos de API e imágenes:

```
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

Se eligió Cache-Aside sobre Read-Through porque ofrece **control granular de invalidación**: cuando `InventoryNotifier` ejecuta un write exitoso, invalida exactamente la clave afectada (`CacheKeys.products`) sin necesidad de purgar todo el caché.

---

### 5.2 Flutter — LRUCache: Implementación Interna

`LRUCache<K,V>` usa `LinkedHashMap` de `dart:collection`. El algoritmo LRU se logra con una sola propiedad de `LinkedHashMap`: mantiene orden de inserción. Para marcar una entrada como "reciente", se remueve y se re-inserta al final; el candidato a evicción es siempre `_map.keys.first`:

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
}
```




## Ethics Video


Below you will find the **Ethics Video – Sprint 2**, where the team presents the ethical analysis developed during the sprint, structured around responsibility, social impact, environmental sustainability, and product-level ethical implications.



[![Ethics Video – Sprint 2](https://img.youtube.com/vi/jhsk2PdflPQ/0.jpg)](https://youtu.be/eMkNZmO4UOU)* 
