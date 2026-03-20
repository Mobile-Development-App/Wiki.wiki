# Sprint 2 – Architecture, Analytics & Features

**InventarIA · Mobile Development · 2026**

---

## Index

1. [Business Questions (BQs)](#1-business-questions-bqs)
2. [Analytics Pipeline (AP)](#2-analytics-pipeline-ap)
3. [Architectural Design (AD)](#3-architectural-design-ad)
4. [Implemented Features (IF)](#4-implemented-features-if)

---

## 1. Business Questions (BQs)

### Overview

This section lists all fourteen Business Questions selected for Sprint 2. Each is classified following the course taxonomy and is traceable to precise code artifacts in the Flutter front-end (`lib/`) and the Firebase Cloud Functions back-end (`us-central1`).

> **Sprint 1 Feedback Note:** No structural changes were required to the BQ definitions. BQ3 was extended with a 14-day velocity algorithm (`_recommendFromQuantity`) that estimates days until stockout from recent sales movements, increasing its actionability beyond a simple day counter.

---

### 1.1 Type 1 — App Telemetry

| ID | Question | Rationale |
|----|----------|-----------|
| **BQ1** | What is the average response latency between the Flutter client sending an API request and receiving a parsed response from Firebase Cloud Functions? | `ApiService` logs every request entry (`[API] GET/POST <uri>`) and response (`[API] <statusCode> <uri>`) via `debugPrint`. A hard `Duration(seconds: 15)` timeout on all verbs — GET, POST, PATCH, DELETE — establishes the SLA ceiling. Header-state diagnostics (`Auth: present\|MISSING · X-Store-Id: <value>\|MISSING`) expose authentication failures before they propagate. |
| **BQ2** | Which app screens generate the most frequent crashes or unhandled errors during inventory updates? | Every `catch` block in `InventoryNotifier`, `AnalyticsNotifier`, and `ContextNotifier` emits a structured `[⚠️ FALLBACK — <reason>]` log naming the failed operation and exception. This constitutes the client-side telemetry stream that maps error events to screen-level operations, directly addressing QS1 and QS9. |

---

### 1.2 Type 2 — Direct User Experience Improvement

| ID | Question | Rationale |
|----|----------|-----------|
| **BQ3** | For a user receiving a low-stock alert, how many days pass before they actually restock that specific product? | Surfaced in `RestockScreen` as *"Reabastecer en X días"*. `RestockLatencyProvider` pairs each `InventoryAlert.createdAt` (type `LOW_STOCK` or `OUT_OF_STOCK`) against the next `InventoryMovement` of type `RESTOCK` for the same `productId`, computing `lastCycleDays`, `averageDays`, and a velocity-adjusted `recommendedDays`. |
| **BQ4** | Which products approaching expiration does the user prioritize for action after receiving a notification? | `ContextNotifier._buildInsights()` generates an `expiringSoon` insight naming the product with the soonest `expirationDate` and its exact day count. `RestockScreen` renders a dedicated expiring-products section; the countdown badge transitions from `0xFFFF9F0A` (amber) to `0xFFFF453A` (red) when `daysLeft ≤ 7`. |
| **BQ5** | Which screens or actions does a specific user interact with most during peak business hours? | `ContextNotifier._greeting()` reads `DateTime.now().hour` and produces a time-contextual greeting: `hour < 12 → 'Buenos días'`, `hour < 18 → 'Buenas tardes'`, `else → 'Buenas noches'`. The greeting is appended with `health.emoji` so it reflects both the time of day and the live inventory state simultaneously. `ContextualInsight` objects are sorted by `InsightPriority` and surface the highest-urgency action first. |
| **BQ6** | When a user manually corrects inventory, which products are adjusted and by how much? | `InventoryNotifier._logAudit()` appends an `AuditEvent` with fields `userId`, `action`, `entityType`, `entityId`, `entityName`, and `details` to `PersistenceService` on every write operation (`addProduct`, `updateProduct`, `restockProduct`, `recordSale`, `deleteProduct`). This produces a per-product correction history available even offline. |

---

### 1.3 Type 3 — Feature Analysis

| ID | Question | Rationale |
|----|----------|-----------|
| **BQ7** | How does barcode scanning compare to manual entry in terms of inventory accuracy over 30 days? | Products registered via the ML Kit scanner carry a non-empty `barcode` field in Firestore (`product.barcode.isNotEmpty`). Downstream error signals — later `stockMovements` of type `ADJUST`, duplicate-merge events, repeated manual edits — are segmentable by registration method to quantify accuracy differences. |
| **BQ8** | Which analytical features are accessed regularly and which are rarely used? | The five-tab `MainTabView` routes to `HomeScreen`, `ProductsScreen`, `ScanScreen`, `RestockScreen`, and `AnalyticsScreen`. `ContextNotifier` watches `inventoryProvider` and `authProvider` synchronously in `build()`, so its state reflects real-time user context. Tab-navigation events captured in `AuditEvent` entries provide weekly engagement counts per feature. |
| **BQ9** | For stores acting on predictive restock suggestions, how does stockout frequency change? | `InventoryState.restockNeeded` filters `products.where(p => p.quantity <= p.minStock && p.isActive).sortedBy(p => p.quantity)`. After `restockProduct()` executes, `DashboardStats.outOfStockCount` and `activeAlerts` can be compared before/after to measure stockout reduction. |
| **BQ10** | Which pain points are most commonly encountered across accounts? | `PersistenceService.logAuditEvent()` records every significant user action locally. Aggregated `AuditEvent.action` frequency identifies where users spend the most time or trigger the most manual corrections — inputs to Sprint 3 prioritisation. |

---

### 1.4 Type 4 — Benefits from Data

| ID | Question | Rationale |
|----|----------|-----------|
| **BQ11** | What aggregated inventory demand trends can be shared with suppliers without exposing individual store data? | `AnalyticsNotifier._buildCategoryDistribution(products)` groups by `product.category.label`, computing `count` and `percentage = (count / total) × 100` with no store-identifying fields. The resulting `List<CategoryDistribution>` forms the foundation for anonymised supplier-facing trend reports aligned with the marketplace commission revenue model. |
| **BQ12** | Which product categories are consistently restocked fastest across multiple stores? | `AnalyticsNotifier._buildStockLevelData(products)` groups products by `category.label` and counts `StockStatus.inStock / lowStock / outOfStock` per group. Cross-store aggregation of these counts at the Cloud Functions tier — stripped of store identity — reveals high-turnover categories by region and enables supplier distribution optimisation. |

---

### 1.5 Type Mixed — UX + Features + Business Value

| ID | Question | Rationale |
|----|----------|-----------|
| **BQ13** | At which points in the restocking workflow does the user spend the most time or abandon the flow? | The funnel is: low-stock alert generated → `NotificationsScreen` opened → `RestockScreen` opened → quantity adjusted → `restockProduct()` called. `AuditEvent` timestamps at each stage enable dropout analysis. High-dropout before the API call indicates UX friction; high time-on-`RestockScreen` identifies a high-value interaction point for future supplier integrations. |
| **BQ14** | For users with frequent manual corrections, which automated recommendations could reduce correction frequency? | `ContextNotifier._buildInsights()` already flags `profitMargin < 10 && profitMargin > 0` as an "Oportunidad de Margen" insight. Extending the same pattern to products with recurring `ADJUST` movements (sourced from `AuditEvent` history) would produce targeted correction-reduction recommendations without requiring additional backend endpoints. |

---

### 1.6 Summary

| Type | Count | Focus |
|------|-------|-------|
| Type 1 — Telemetry | 2 | System latency and crash identification |
| Type 2 — UX Improvement | 4 | Insights displayed directly to users |
| Type 3 — Feature Analysis | 4 | Evaluating feature effectiveness |
| Type 4 — Data Benefits | 2 | Aggregated insights for external value |
| Mixed | 2 | Cross-cutting UX + business optimisation |
| **Total** | **14** | |

---

## 2. Analytics Pipeline (AP)

### Overview

InventarIA implements a **hybrid analytics pipeline** that combines server-side aggregation (Firebase Cloud Functions querying Firestore) with client-side reactive computation (Flutter Riverpod `AsyncNotifier`). This ensures users receive actionable insights even under degraded connectivity, while complex cross-document aggregations run efficiently on the backend when online.

---

### 2.1 End-to-End Pipeline Diagram

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                       INVENTARIA ANALYTICS PIPELINE — SPRINT 2                   │
└──────────────────────────────────────────────────────────────────────────────────┘

   STAGE 1                   STAGE 2                STAGE 3             STAGE 4
 ─ Data Sources ──────────  ─ Backend Agg. ──────  ─ REST API ──────  ─ Network ──
 Firestore                   Cloud Functions         Express.js          ApiService
   /products         ──▶     Dashboard KPIs  ──▶   /analytics/   ──▶  Bearer JWT
   /saleRecords              Sales Trend             dashboard           X-Store-Id
   /stockMovements           Stock × Category        /sales-trend        15 s timeout
   /alerts                   Category Dist.          /stock-by-cat       debugPrint
   /appEvents                Export Builder          /exports            telemetry
   /batches

   STAGE 5                   STAGE 6                STAGE 7             STAGE 8
 ─ DTO Mapping ───────────  ─ Repository ─────────  ─ ViewModel ─────  ─ Views ───
 Product.fromBackendJson()   InventoryNotifier        Computed             HomeScreen
   sellingPrice  ──▶         AnalyticsNotifier  ──▶  properties    ──▶  HealthScore
   → salePrice               ContextNotifier          totalSales           ring
   currentStock  ──▶         RestockLatency           salesTrend %         Analytics
   → quantity                Provider                 profitMargin         Line/Bar/Pie
   isDeleted     ──▶         PersistenceService       HealthScore          RestockScreen
   → isActive     (fallback) AuditEvent log           ContextInsights      Priority list
```

**Rationale:** Eight discrete stages enforce strict separation of concerns. Each stage has one responsibility: Firestore persists raw events, Cloud Functions aggregate, the API serialises, DTOs map field names and types, Repositories handle connectivity, Notifiers compute derived metrics, and Views render. This structure allows any stage to be replaced independently — swapping the backend from Cloud Functions to a custom server would affect only Stages 2–3, with zero impact on Stages 5–8.

---

### 2.2 Stage Descriptions

#### Stage 1 — Data Sources (Firestore)

All data is stored in collections scoped to `/stores/{storeId}/`, enforcing multi-tenant isolation at the database level.

| Collection | Key Analytics Fields |
|------------|---------------------|
| `products` | `currentStock`, `minStock`, `costPrice`, `sellingPrice`, `categoryId`, `isDeleted`, `expirationDate` |
| `saleRecords` | `productId`, `quantity`, `unitPrice`, `totalAmount`, `createdAt` |
| `stockMovements` | `productId`, `type` (SALE/RESTOCK/ADJUST), `quantity`, `createdAt` |
| `alerts` | `type`, `priority`, `isRead`, `productId`, `createdAt` |
| `batches` | `expirationDate`, `remainingQty`, `purchaseCost` |
| `appEvents` | `screen`, `action`, `timestamp` — telemetry for BQ1, BQ2 |

**Rationale:** Firestore's document model enables fast reads scoped to a single store without cross-tenant data leakage. The `X-Store-Id` header injected by `ApiService` on every request enforces this scoping at the API layer before any Firestore query is executed.

---

#### Stage 2 — Backend Aggregation (Cloud Functions)

Cloud Functions query Firestore and compute metrics that would require transferring thousands of raw documents if computed on the client.

| Endpoint | Computation | Output |
|----------|-------------|--------|
| `/analytics/dashboard` | `COUNT(products)`, `COUNT(currentStock ≤ minStock)`, `COUNT(currentStock = 0)`, `SUM(currentStock × costPrice)`, `COUNT(expiringSoon)` | `DashboardStats` |
| `/analytics/sales-trend?period=<7d\|30d\|90d\|1a>` | Group `saleRecords` by calendar day, `SUM(totalAmount)`, `COUNT(*)` | `[SalesDataPoint]` |
| `/analytics/stock-by-category` | Group `products` by `categoryId`, count by `StockStatus` | `[StockLevelData]` |
| `/inventory/movements?productId=<id>` | Filter `stockMovements` for product, sort by `createdAt` | `[InventoryMovement]` ← BQ3 |
| `/exports` | Build structured PDF/CSV, upload to Firebase Storage | Download URL |

---

#### Stage 3 — REST API Layer

All analytics endpoints require authentication and store scoping:

```
Base URL: https://us-central1-inventaria-app-ae5ce.cloudfunctions.net/api

GET  /analytics/dashboard
GET  /analytics/sales-trend?period={7d|30d|90d|1a}
GET  /analytics/stock-by-category
GET  /inventory/movements?productId={id}      ← BQ3 restock latency
POST /exports { format, dateRange }
```

A dedicated `/analytics/` namespace isolates read-heavy analytical queries from write-heavy operational endpoints (`/products`, `/inventory`), enabling independent caching and rate-limiting strategies.

---

#### Stage 4 — Flutter Network Layer (`ApiService`)

`ApiService.shared` is a singleton that provides a consistent, authenticated HTTP surface:

| Verb | Timeout | Logging |
|------|---------|---------|
| GET | 15 s | `[API] GET <uri>` → `[API] <status> <uri>` |
| POST | 15 s | `[API] POST <uri>` |
| PATCH | 15 s | `[API] PATCH <uri>` |
| DELETE | 15 s | `[API] DELETE <uri>` |
| `getExternal()` | 8 s | `[API] GET (external) <url>` — no auth headers |

Every authenticated call injects:
```
Authorization: Bearer <Firebase ID Token>
X-Store-Id:    <storeId>
Content-Type:  application/json
```

Debug-mode header audit: `[API] Headers — Auth: present | MISSING · X-Store-Id: <value> | MISSING`.

---

#### Stage 5 — DTO Mapping (`Product.fromBackendJson`)

The factory resolves four concrete impedance mismatches between the Firestore schema and the Dart domain model:

| Backend Field | Domain Field | Transformation |
|---------------|-------------|----------------|
| `sellingPrice: Double` | `salePrice: double` | Renamed |
| `currentStock: Int` | `quantity: int` | Renamed |
| `isDeleted: Bool?` | `isActive: bool` | Inverted: `!(isDeleted ?? false)` |
| `imageUrl: String?` | `imageURL: String?` | Case normalised |
| `categoryId: String?` | `category: ProductCategory` | `ProductCategory.fromCategoryId()` — keyword matching with fallback to `other` |
| `createdAt / timestamp / date` | `lastUpdated: DateTime` | `ApiService.parseDate()` — handles ISO String, int epoch ms, and `{_seconds, _nanoseconds}` Firestore map |

**Rationale:** DTOs isolate the domain model from backend schema evolution. If the backend renames `sellingPrice` to `price`, only `Product.fromBackendJson()` changes — zero impact on Notifiers or Views.

---

#### Stage 6 — Repository + Fallback (`InventoryNotifier`)

`InventoryNotifier._loadAll()` implements a parallel **API-first with local fallback** strategy:

```
_loadAll() {
  Future.wait([
    _fetchProducts(),    → GET /products
    _fetchAlerts(),      → GET /alerts
    _fetchDashboard(),   → GET /analytics/dashboard
  ])
}

_fetchProducts() {
  try {
    data = await _api.get(kProducts)
    list = _extractList(data)   // tries keys: products, data, items, results, records
    → Product.fromBackendJson() per item
    → debugPrint('[Inventory] ✅ Products: N items from backend')
  } catch (e) {
    → debugPrint('[Inventory] ⚠️ FALLBACK — fetchProducts failed: $e')
    → return MockData.products
  }
}
```

`PersistenceService` appends `AuditEvent` records locally on every write — providing an audit trail even when Firestore is unreachable.

---

#### Stage 7 — Notifier Computed Properties

**`AnalyticsState` (computed from `salesData: List<SalesDataPoint>`):**

| Property | Formula | Dart |
|----------|---------|------|
| `totalSales` | `Σ p.sales` | `salesData.fold(0.0, (s, p) => s + p.sales)` |
| `averageDailySales` | `totalSales / n` | `salesData.isEmpty ? 0.0 : totalSales / salesData.length` |
| `salesTrend` | `(Σ secondHalf − Σ firstHalf) / Σ firstHalf × 100` | `mid = salesData.length ~/ 2` |
| `totalOrders` | `Σ p.orders` | `salesData.fold(0, (s, p) => s + p.orders)` |

**`HealthScore.compute()` (weighted penalty model):**

```
penalty = (outOfStock / total) × 40     ← out-of-stock dominates
        + (lowStock   / total) × 25
        + (expiring   / total) × 20
        + (unreadAlerts / 10).clamp(0, 15)

score   = (100 − penalty).clamp(0, 100).toInt()
```

| Score | Label | Colour |
|-------|-------|--------|
| ≥ 85 | Excelente 🚀 | `0xFF30D158` |
| ≥ 65 | Bueno ✅ | `0xFF34C759` |
| ≥ 45 | Regular ⚠️ | `0xFFFF9F0A` |
| ≥ 20 | Crítico 🔴 | `0xFFFF453A` |
| < 20 | Alerta Máxima 🚨 | `0xFFFF2D55` |

**`Product` — pure computed properties (no storage, no API call):**

| Property | Formula |
|----------|---------|
| `profitMargin` | `costPrice > 0 ? (salePrice − costPrice) / costPrice × 100 : 0` |
| `stockValue` | `salePrice × quantity` |
| `costValue` | `costPrice × quantity` |
| `stockStatus` | `quantity ≤ 0 → outOfStock · quantity ≤ minStock → lowStock · else → inStock` |
| `isExpiringSoon` | `expirationDate != null && remaining.inDays > 0 && remaining.inDays ≤ 30` |

---

#### Stage 8 — Flutter Views

| Screen | Provider(s) Watched | Visualisation |
|--------|---------------------|---------------|
| `HomeScreen` | `contextProvider`, `inventoryProvider` | `HealthScore` ring (`CustomPainter` arc), context banner, sorted insight cards, expiring timeline, stats grid (4 `StatCard` widgets) |
| `AnalyticsScreen` | `analyticsProvider` | `fl_chart` `LineChart` (sales trend), `BarChart` (stock by category), `PieChart` (category distribution with 10-colour palette) |
| `RestockScreen` | `inventoryProvider` | Priority-ordered list sorted by `quantity` ascending, suggested quantities, expiring-products countdown section |
| `NotificationsScreen` | `inventoryProvider` | Alerts grouped CRITICAL → WARNING → INFO, unread badge counts |

---

### 2.3 Offline Analytics Fallback

```
User opens AnalyticsScreen
         │
         ▼
analyticsProvider.build()
  ref.watch(inventoryProvider)   ← reactive: auto-rebuilds on product change
         │
         ▼
_buildStockLevelData(products)      ← local computation, always available
_buildCategoryDistribution(products) ← local computation, always available
_fetchSalesTrend(range)             ← API call
         │
   200 OK│  failure / empty
         │       └──▶ MockData.generateSalesData(days: range.days)
         │              debugPrint('[Analytics] ⚠️ FALLBACK')
         ▼
AnalyticsState → fl_chart renders with available data
```

Stock-level and category-distribution charts are computed entirely from the locally-cached product list, ensuring they are always renderable regardless of connectivity. Only the sales-trend chart requires a backend call, and it degrades gracefully to mock data with a labelled terminal log.

---

### 2.4 BQ-to-Data-Source Mapping

| Business Question | Primary Collections | Secondary |
|-------------------|---------------------|-----------|
| BQ1 — API latency | `appEvents` (debugPrint telemetry) | — |
| BQ2 — Crash screens | `appEvents` (`[⚠️ FALLBACK]` logs) | — |
| BQ3 — Restock delay | `alerts`, `stockMovements` | `products` |
| BQ4 — Expiry actions | `alerts`, `saleRecords` | `batches` |
| BQ5 — Peak screens | `appEvents` | `alerts` |
| BQ6 — Manual corrections | `stockMovements` (ADJUST) | `AuditEvent` local |
| BQ7 — Scan vs manual | `products` (barcode field) | `stockMovements` |
| BQ8 — Feature usage | `appEvents` | — |
| BQ9 — Stockout reduction | `alerts` (OUT_OF_STOCK) | `stockMovements` (RESTOCK) |
| BQ10 — Pain points | `AuditEvent` local | `appEvents` |
| BQ11 — Supplier trends | `products` (aggregated by category) | — |
| BQ12 — Restock velocity | `stockMovements` (RESTOCK) | `products` |
| BQ13 — Workflow dropout | `appEvents` (funnel timestamps) | `stockMovements` |
| BQ14 — Auto-corrections | `stockMovements` (ADJUST frequency) | `AuditEvent` |

---

## 3. Architectural Design (AD)

### Overview

InventarIA adopts a **layered MVVM architecture** with strict unidirectional dependency flow. The Flutter client uses **MVVM + Repository + DTO** patterns implemented through Riverpod `AsyncNotifier`, while the backend is built on **Firebase Cloud Functions** exposing a RESTful Express.js API over Cloud Firestore.

Every architectural decision below is accompanied by a rationale explaining the trade-offs considered.

---

### 3.1 System Context Diagram

```
                    ┌───────────────────────────────────────────────────────────┐
                    │                  Flutter Application                       │
                    │                                                           │
  👤 Store Owner   │  ┌─────────────────┐   ref.watch()   ┌───────────────┐   │
  👤 Employee  ────┼─▶│  Views          │ ──────────────▶ │  Notifiers    │   │
                    │  │  (Screens +     │                  │  (Async-      │   │
                    │  │   Widgets)      │ ◀─────────────── │   Notifier)   │   │
                    │  └─────────────────┘  AsyncData/      └───────┬───────┘   │
                    │                       Loading/Error           │            │
                    │                                               │  await     │
                    │                                    ┌──────────▼─────────┐ │
                    │                                    │  Infrastructure     │ │
                    │                                    │  ApiService         │ │
                    │                                    │  PersistenceService │ │
                    │                                    └──────────┬──────────┘ │
                    └─────────────────────────────────────────────┼─────────────┘
                                                                   │ HTTPS
                                                                   │ Bearer JWT
                                                                   │ X-Store-Id
                                                    ┌──────────────▼──────────────┐
                                                    │       Firebase Platform      │
                                                    │  Firebase Auth               │
                                                    │  Cloud Functions (Express)   │
                                                    │  Cloud Firestore             │
                                                    │  Firebase Storage            │
                                                    └──────────────┬──────────────┘
                                                                   │
                                                    ┌──────────────▼──────────────┐
                                                    │       External Services      │
                                                    │  Open Food Facts API         │
                                                    │  google_mlkit_barcode_scan   │
                                                    │  (on-device ML — free)       │
                                                    └─────────────────────────────┘
```

**Rationale:** Firebase was selected as the unified backend platform for three reasons: (1) Firebase Auth provides production-grade JWT issuance and automatic refresh with zero custom implementation; (2) Cloud Firestore's document model maps naturally to the store-scoped multi-tenant data structure (`/stores/{storeId}/`); (3) Cloud Functions auto-scale with demand, eliminating DevOps overhead for a six-person academic team. The trade-off of vendor lock-in is acceptable for the project scope and timeline.

---

### 3.2 Layered Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                             PRESENTATION LAYER                                   │
│  LoginScreen  SignUpScreen  HomeScreen  ProductsScreen  ScanScreen               │
│  RestockScreen  AnalyticsScreen  NotificationsScreen  SettingsScreen             │
│  ConsumerWidget → ref.watch(provider) → rebuild only on changed state slice      │
└──────────────────────────────────┬──────────────────────────────────────────────┘
                                   │  ref.read(notifier).action()
                                   ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           BUSINESS LOGIC LAYER                                   │
│  AuthNotifier        InventoryNotifier      AnalyticsNotifier                   │
│  ContextNotifier     StoreNotifier          RestockLatencyProvider               │
│  SettingsNotifier                                                                │
│  AsyncNotifier<State> → state = AsyncData(fn(current))                          │
│  @immutable state objects with copyWith() — zero mutable shared state           │
└────────────────┬────────────────────────────────────────────────┬───────────────┘
                 │  fromBackendJson() / toBackendJson()            │  computed properties
                 ▼                                                 ▼
┌────────────────────────────────┐              ┌─────────────────────────────────┐
│         MODEL LAYER            │              │       INFRASTRUCTURE LAYER       │
│  lib/models/                   │              │  ApiService (HTTP singleton)     │
│  Product · User                │              │    Bearer + X-Store-Id          │
│  InventoryAlert                │              │    15 s / 8 s timeouts          │
│  InventoryMovement             │              │  PersistenceService             │
│  AnalyticsData                 │              │    SharedPreferences + JSON     │
│  AuditEvent                    │              │    AuditEvent local log         │
│  DashboardStats                │              │  OpenFoodFactsService            │
└────────────────────────────────┘              │  google_mlkit_barcode_scanning  │
                                                │  camera package                 │
                                                └──────────────┬──────────────────┘
                                                               │ HTTPS + JWT
                                                               ▼
                                                ┌──────────────────────────────────┐
                                                │        FIREBASE PLATFORM         │
                                                │  Auth · Cloud Functions          │
                                                │  Firestore · Storage             │
                                                └──────────────────────────────────┘
```

**Rationale:** The four-layer architecture enforces **unidirectional dependency flow** — no layer may skip a level. A View never calls `ApiService` directly. This constraint prevents spaghetti dependencies and ensures that replacing `ApiService` with a test double requires changes only in the Infrastructure layer. It also enables the offline-first fallback pattern: Notifiers catch API failures transparently and substitute `MockData` without any View-level awareness.

---

### 3.3 MVVM Pattern

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                    VIEW                                          │
│  HomeScreen (ConsumerStatefulWidget)                                             │
│                                                                                  │
│  final ctx = ref.watch(contextProvider)      ← rebuilds on ContextState change  │
│  final inv = ref.watch(inventoryProvider)    ← rebuilds on InventoryState change│
│  ref.read(inventoryProvider.notifier).addProduct(p)  ← action dispatch          │
└────────────────────────┬────────────────────────────────────────────────────────┘
                         │  observe (ref.watch) / dispatch (ref.read.notifier)
                         ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              VIEWMODEL (Notifier)                                │
│  class InventoryNotifier extends AsyncNotifier<InventoryState>                  │
│                                                                                  │
│    build() → Future.wait([_fetchProducts, _fetchAlerts, _fetchDashboard])       │
│    addProduct(p) → try POST /products → catch fallback → _update(fn)           │
│    restockNeeded → products.where(qty ≤ minStock).sortedBy(qty asc)            │
│    _generateAlerts(product, current) → dedup → insert at index 0               │
│    _logAudit(action, entity, id, name, details) → PersistenceService           │
│    _update(fn) → state = AsyncData(fn(state.value!))                           │
└────────────────────────┬────────────────────────────────────────────────────────┘
                         │  fromBackendJson() / toBackendJson()
                         ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                   MODEL                                          │
│  Product.fromBackendJson(json)   → field mapping + type conversion              │
│  Product.toBackendJson()         → serialisation for writes                     │
│  Product.profitMargin            → (salePrice − costPrice) / costPrice × 100   │
│  Product.stockStatus             → derived from quantity vs minStock            │
│  Product.isExpiringSoon          → 0 < remaining.inDays ≤ 30                   │
└─────────────────────────────────────────────────────────────────────────────────┘
```

**Rationale:** Riverpod `AsyncNotifier` was selected over `ChangeNotifier` and `Bloc` for three reasons: (1) `ref.watch()` creates an explicit, declarative dependency graph — `ContextNotifier.build()` calling `ref.watch(inventoryProvider)` means Flutter rebuilds context state automatically when any product changes, eliminating manual invalidation; (2) `AsyncData` / `AsyncLoading` / `AsyncError` are handled declaratively with `.when()` at the View layer, removing all manual loading-flag management; (3) `ProviderScope(overrides: [...])` enables dependency injection for testing without modifying any Notifier code.

---

### 3.4 Authentication Flow

```
                             LOGIN
─────────────────────────────────────────────────────────────────────────────

Step 1:  FirebaseAuth.signInWithEmailAndPassword(email, password)
                │  → fbUser (FirebaseUser)
                ▼
Step 2:  fbUser.getIdToken()
                │  → idToken  (Firebase JWT, ≈1057 chars, short-lived, Google-signed)
                ▼
Step 3:  POST /auth/login { uid: fbUser.uid }
                │  Backend: validates uid → resolves storeId from Firestore custom claims
                │  Response: { uid, storeId, email, name, role }
                ▼
Step 4:  ApiService.setAuth(idToken, storeId, uid)
                │  _idToken = idToken · _storeId = storeId
                │  SharedPreferences: persist idToken, storeId, uid
                ▼
Step 5:  All subsequent requests automatically include:
                Authorization: Bearer <idToken>
                X-Store-Id:    <storeId>

─────────────────────────────────────────────────────────────────────────────
                          SESSION RESTORE (app restart)
─────────────────────────────────────────────────────────────────────────────

_fbAuth.currentUser != null?
                │  Yes
                ▼
fbUser.getIdToken()          ← Firebase SDK refreshes silently if expired
                │  → fresh idToken
                ▼
ApiService.setAuth(freshIdToken, cachedStoreId, uid)
                │
                ▼
Full session active — no re-login prompt, no network call to `/auth/login`
```

**Rationale:** Storing the **Firebase ID Token** (not the UID) guarantees that every backend call carries a cryptographically verifiable JWT. The backend's Express middleware calls `admin.auth().verifyIdToken(token)` to validate it — a check that cannot be spoofed without Google's private signing key. The `X-Store-Id` header enforces multi-tenancy at the API layer: every Firestore query the backend issues is filtered by `storeId`, ensuring complete data isolation between stores. Token refresh is fully automatic via the Firebase SDK, so the app never presents an expired-token error to the user.

---

### 3.5 Barcode Scanning Architecture

```
                         MOBILE (Android / iOS)
─────────────────────────────────────────────────────────────────────────────

Camera hardware
        │
        ▼
CameraController(back, ResolutionPreset.high, ImageFormatGroup.nv21)
        │  ctrl.startImageStream(_onCameraImage)
        ▼
_onCameraImage(CameraImage image) async
        │
        ├─ Guard: _isProcessing → return
        ├─ Guard: DateTime.now().difference(_lastProcess).inMilliseconds < 500 → return
        │         (500 ms frame throttle — prevents CPU saturation on mid-range devices)
        ▼
InputImage.fromBytes(
  bytes:       image.planes[0].bytes,
  metadata:    InputImageMetadata(
    size:        Size(width, height),
    rotation:    sensorOrientation → InputImageRotation,
    format:      image.format.raw → InputImageFormat,
    bytesPerRow: image.planes[0].bytesPerRow,
  )
)
        │
        ▼
BarcodeScanner.processImage(inputImage)
  Formats: EAN-13, EAN-8, Code-128, Code-39, QR, UPC-A, UPC-E
        │
   hit  │  miss
        │     └──▶ continue streaming
        ▼
barcode.rawValue
  Guard: == _lastBarcode → return   (duplicate-scan prevention)
        │
        ▼
camera.stopImageStream()   ← halts processing immediately
HapticManager.success()    ← tactile confirmation
        │
        ▼
InventoryNotifier.findProductByBarcode(barcode)
  products.where(p => p.barcode == barcode).firstOrNull
        │
  found │  not found
        │       └──▶ OpenFoodFactsService.lookup(barcode)
        │              GET world.openfoodfacts.org/api/v0/product/{barcode}.json
        │              ApiService.getExternal() — 8 s timeout, no auth headers
        │              → { product_name, brands, image_url }
        ▼
ScanState.found  → ProductDetailScreen
ScanState.notFound → AddProductScreen (pre-filled with Open Food Facts data)


─────────────────────────────────────────────────────────────────────────────
                         WEB (Chrome)
─────────────────────────────────────────────────────────────────────────────

ScanScreenWeb: TextField(TextInputType.number) with FocusNode auto-requested on open
  USB / BT barcode readers enumerate as HID keyboards → keystrokes go to focused field
  Same OpenFoodFactsService.lookup() path → same ProductDetailScreen / AddProductScreen
```

**Rationale:** A two-tier recognition strategy maximises identification success while minimising cost. Tier 1 (on-device ML Kit) is free, processes frames in ~200 ms, and supports 7 symbologies covering >99% of retail products in Colombia. Tier 2 (Open Food Facts) is a free, open public API that provides product name, brand, and image for unknown barcodes, eliminating manual data entry for common consumer goods. The 500 ms throttle directly addresses QS1 (scan-to-update within 2 seconds during peak hours) by preventing CPU contention on mid-range Android devices. The duplicate-scan guard prevents registering the same barcode twice in one session without an explicit user reset.

---

### 3.6 Alert Generation Architecture

```
                    CLIENT-SIDE (InventoryNotifier._generateAlerts)
─────────────────────────────────────────────────────────────────────────────

Product state changes (add, update, restock, sale)
        │
        ▼
_generateAlerts(product, currentAlerts)

  void addIfMissing(AlertType type, String title, String message, AlertPriority priority) {
    final exists = alerts.any(
      a => a.productId == product.id && a.type == type && !a.isRead
    );
    if (!exists) alerts.insert(0, InventoryAlert(...));
  }

  product.stockStatus == lowStock  → AlertType.lowStock   (high)
    message: "${name} tiene solo ${qty} uds (mín: ${minStock})"

  product.stockStatus == outOfStock → AlertType.outOfStock (high)
    message: "${name} se ha agotado completamente"

  product.isExpiringSoon            → AlertType.expiringSoon (medium)
    message: "${name} vence en ${daysLeft} días"

Deduplication: same productId + same type + isRead=false → skip
Insert at index 0 (newest first, O(1) prepend)


─────────────────────────────────────────────────────────────────────────────
                    SERVER-SIDE (Cloud Functions)
─────────────────────────────────────────────────────────────────────────────

onStockChange (Firestore trigger)
  → LOW_STOCK / OUT_OF_STOCK when currentStock field changes

checkExpirations (daily cron)
  → EXPIRING_SOON for batches where expirationDate ≤ now + 30 days

detectDeadStock (weekly cron)
  → DEAD_STOCK for products with zero saleRecords in last 30 days


─────────────────────────────────────────────────────────────────────────────
                    DISPLAY (NotificationsScreen + HomeScreen)
─────────────────────────────────────────────────────────────────────────────

NotificationsScreen: groups by AlertPriority
  high   → CRITICAL section (red header)
  medium → WARNING section (amber header)
  low    → INFO section (grey header)

HomeScreen urgency badge:
  hasUrgentAction = criticalProducts.isNotEmpty || urgentAlerts.isNotEmpty
  → AnimationController(duration: 2s).repeat(reverse: true)
  → Tween<double>(begin: 0.97, end: 1.0) → pulsing scale transform
```

**Rationale:** Alert generation is dual-sourced (client + server) to provide the best experience under all connectivity conditions. Client-side alerts give instant feedback when the user modifies stock — even offline. Server-side alerts catch conditions the client cannot observe, such as expiration dates passing while the app is closed. The deduplication check (`!isRead` guard) prevents alert spam when stock levels fluctuate around the threshold, directly implementing QS10 (clear alert prioritisation under notification overload). The message template for `lowStock` — `"${name} tiene solo ${qty} uds (mín: ${minStock})"` — is also parsed by `AlertCardRestockDaysV2` via regex to recover the snapshot quantity at alert send-time, enabling BQ3 display without an additional API call.

---

### 3.7 Optimistic Update Pattern

```
User taps "Reabastecer" (quantity = 5) in RestockScreen
        │
        ▼
InventoryNotifier.restockProduct(productId, quantity: 5)
        │
        ├──▶ Local update (always, immediate):
        │     products[idx] = product.copyWith(
        │       quantity: current + 5,
        │       lastUpdated: DateTime.now(),
        │     )
        │     state = AsyncData(s.copyWith(products: updated))
        │     _logAudit('RESTOCK', 'product', id, name, '+5 uds')
        │     → UI updates instantly (0 ms network wait)
        │
        └──▶ Background API call (async Task):
              try: await _api.post(kInventoryMovements, {
                'productId': productId, 'type': 'RESTOCK', 'quantity': 5
              })
              debugPrint('[Inventory] ✅ restockProduct synced to backend')
              catch(e):
              debugPrint('[Inventory] ⚠️ restockProduct API failed, local change preserved: $e')
```

**Rationale:** The optimistic update pattern is applied to all write operations (`addProduct`, `updateProduct`, `deleteProduct`, `restockProduct`, `recordSale`, `markAlertAsRead`). Small store owners operate under time pressure during peak hours and cannot afford a 500–2000 ms network round-trip before seeing their action reflected. By updating local state immediately and syncing in the background, the app feels instant. If the sync fails, the local change is preserved and a labelled `[⚠️]` log is emitted — eventual consistency is sufficient for inventory operations.

---

### 3.8 Backend API Architecture

```
Flutter Client (ApiService)
  Bearer + X-Store-Id
        │  HTTPS
        ▼
Express.js (Cloud Functions — us-central1)
        │
        ├─ CORS middleware
        ├─ JSON parsing
        ├─ Auth middleware: admin.auth().verifyIdToken(token)
        └─ Role guard: OWNER / MANAGER / EMPLOYEE
                │
                ├──▶ /auth        login, register, logout, /me
                ├──▶ /products    CRUD (soft delete: isDeleted flag)
                ├──▶ /inventory   /movements, /adjust
                ├──▶ /alerts      list, mark-read, mark-all-read
                ├──▶ /analytics   /dashboard, /sales-trend, /stock-by-category
                ├──▶ /exports     PDF / CSV via Firebase Storage
                ├──▶ /restock     /suggestions
                ├──▶ /batches     expiration tracking
                ├──▶ /pricing
                ├──▶ /reservations
                ├──▶ /cycle-count
                └──▶ /audit
                        │
                        ▼
                   Firestore
              /stores/{storeId}/products
              /stores/{storeId}/saleRecords
              /stores/{storeId}/stockMovements
              /stores/{storeId}/alerts
              /stores/{storeId}/batches
```

**Rationale:** The middleware chain follows the **chain of responsibility** pattern. Every request traverses CORS → JSON → auth → role check before reaching its route handler. This architecture was chosen over direct Firestore client access for three reasons: (1) **Security** — Firestore security rules alone cannot express role-differentiated business logic such as "adjustment above threshold requires MANAGER approval" (FS4); (2) **Aggregation** — analytics queries spanning multiple collections are more efficient server-side and avoid large document transfers to the client; (3) **Schema stability** — the REST API provides a versioned contract that decouples the Flutter client from internal Firestore schema changes.

---

### 3.9 Design Patterns Summary

| Pattern | Implementation | Files | Rationale |
|---------|---------------|-------|-----------|
| **MVVM** | `AsyncNotifier<State>` + `ConsumerWidget` + `ref.watch()` | 7 Notifiers + all Screens | Native Riverpod fit; reactive graph eliminates manual invalidation |
| **Repository** | `ApiService` abstracts HTTP; `PersistenceService` abstracts `SharedPreferences` | `api_service.dart`, `persistence_service.dart` | Decouples Notifiers from data sources; enables offline-first |
| **DTO** | `fromBackendJson()` / `toBackendJson()` on every model | `product.dart`, `user.dart`, `alert.dart`, `inventory_movement.dart` | Isolates domain model from backend schema changes |
| **Singleton** | `ApiService.shared`, `PersistenceService.shared` | Both service files | Consistent auth token and audit log state across the app |
| **Observer** | `ref.watch(inventoryProvider)` in `AnalyticsNotifier.build()` and `ContextNotifier.build()` | `analytics_provider.dart`, `context_provider.dart` | Analytics and context rebuild automatically on product changes — no manual calls |
| **Strategy** | `kIsWeb` routes to `ScanScreenMobile` (ML Kit) or `ScanScreenWeb` (keyboard) | `scan_screen.dart` | Same `OpenFoodFactsService.lookup()` logic on both platforms; no code duplication |
| **Offline-First** | `try` API → `catch` → `MockData` + `[⚠️ FALLBACK]` log | All `_fetch*` methods in every Notifier | UI never shows empty data; failures are labelled and transparent |
| **Optimistic Update** | Local state updated before/regardless of API outcome | `inventory_provider.dart` all write methods | Perceived instant performance during peak store hours |
| **Chain of Responsibility** | Express middleware: CORS → Auth → Role → Handler | Firebase Cloud Functions backend | Layered request validation with single responsibility per middleware |
| **Facade** | `PersistenceService` wraps `SharedPreferences` behind typed methods | `persistence_service.dart` | Consumers never interact with raw `SharedPreferences`; format isolated |

---

### 3.10 Quality Attribute Tactics

| Quality Attribute | Tactic | Implementation | QS |
|-------------------|--------|----------------|-----|
| **Performance** | Frame throttling + parallel fetch | ML Kit ≤ 1 frame / 500 ms; `Future.wait([products, alerts, dashboard])` | QS1 |
| **Reliability** | Offline-first + labelled fallback | Every fetcher: try API → catch → MockData + `[⚠️ FALLBACK]` | QS2, QS9 |
| **Security** | JWT + store scoping | `Authorization: Bearer <idToken>` + `X-Store-Id` on every request; backend `verifyIdToken()` | QS3, QS6 |
| **Accuracy** | Pure computed properties | `profitMargin`, `stockStatus`, `isExpiringSoon` derived at runtime — never stored | QS4, QS8 |
| **Scalability** | Riverpod fine-grained reactivity | Only widgets watching a changed provider rebuild; others remain unchanged | QS5 |
| **Fault Tolerance** | Graceful degradation with audit trail | `[⚠️ FALLBACK]` vs `[✅]` every fetch; `AuditEvent` local log; UI always renders | QS9 |
| **Usability** | Alert prioritisation + deduplication | Grouped CRITICAL > WARNING > INFO; same-type guard prevents spam | QS10 |
| **Modifiability** | Strict layering | View never instantiates a Service; new metric = Notifier property + `ref.watch` | — |
| **Portability** | Runtime platform detection | `kIsWeb` at runtime; same `pubspec.yaml` for Android/iOS/Web | — |
| **Testability** | Riverpod dependency injection | `ProviderScope(overrides: [...])` replaces any provider without Notifier changes | — |

---

## 4. Implemented Features (IF)

### Overview

This section documents all Sprint 2 features with precise implementation details, source files, and course-requirement traceability.

---

### A. Phone Sensor — Camera (Barcode Scanner)

**Course requirement:** Use a phone sensor to provide core application functionality.  
**Author:** Brayan Estiven Salcedo

#### Implementation

InventarIA uses the device camera for real-time barcode scanning through a platform-adaptive architecture that routes to two independent implementations sharing identical product-lookup logic.

**Mobile — `ScanScreenMobile` (`scan_screen_mobile.dart`)**

`CameraController` initialises with the rear-facing lens (`CameraLensDirection.back`), `ResolutionPreset.high`, `enableAudio: false`, and `ImageFormatGroup.nv21`. The `WidgetsBindingObserver` mixin manages lifecycle: `inactive → camera.dispose()`, `resumed → _initCamera()`.

Frames are processed through `google_mlkit_barcode_scanning`:

| Symbology | `BarcodeFormat` Constant |
|-----------|--------------------------|
| EAN-13 | `BarcodeFormat.ean13` |
| EAN-8 | `BarcodeFormat.ean8` |
| Code-128 | `BarcodeFormat.code128` |
| Code-39 | `BarcodeFormat.code39` |
| QR Code | `BarcodeFormat.qrCode` |
| UPC-A | `BarcodeFormat.upca` |
| UPC-E | `BarcodeFormat.upce` |

**Frame pipeline:**
1. `_isProcessing` guard → skip concurrent frame
2. `DateTime.now().difference(_lastProcess).inMilliseconds < 500` → skip (throttle)
3. `InputImage.fromBytes(planes[0].bytes, InputImageMetadata(...))` — builds ML Kit input from raw NV21 buffer
4. `BarcodeScanner.processImage(inputImage)` → `List<Barcode>`
5. `barcode.rawValue == _lastBarcode` → skip (duplicate-scan guard)
6. `camera.stopImageStream()` · `HapticManager.success()` · `setState(ScanState.analyzing)`
7. `InventoryNotifier.findProductByBarcode(barcode)` — O(n) local search
8. If not found: `OpenFoodFactsService.lookup(barcode)` via `ApiService.getExternal()` (8 s timeout, no auth)
9. Navigate: `ScanState.found → ProductDetailScreen` | `ScanState.notFound → AddProductScreen`

**Scan overlay:** `_ScanOverlayPainter` (`CustomPainter`) draws a 260×260 transparent cut-out over a `Colors.black.withAlpha(0.55)` mask using `PathFillType.evenOdd`. Four `_CornerPainter` instances render the classic scanner-corner brackets in `AppColors.teaGreen` (`0xFFD6FFB7`), spaced 115 px from centre. Torch toggle: `CameraController.setFlashMode(FlashMode.torch)`.

**Web — `ScanScreenWeb` (`scan_screen_web.dart`)**

`TextField` with `TextInputType.number` and `FocusNode` auto-requested on mount. USB and Bluetooth barcode readers that enumerate as HID keyboards send keystrokes directly to the focused field — the user scans without touching the screen. Identical `OpenFoodFactsService.lookup()` and product-lookup path.

**Files:** `lib/screens/scan/scan_screen.dart` · `scan_screen_mobile.dart` · `scan_screen_web.dart`

---

### B. Type 2 Business Question — Restock Latency (BQ3)

**Course requirement:** Implement a feature that answers a Type 2 Business Question, displayed directly to users.  
**Author:** Daniel Torres

#### Business Question
*"For a user receiving a low-stock alert, how many days pass before they actually restock that specific product?"*

#### Implementation

**`InventoryMovement` model (`inventory_movement.dart`)**

Parses the `/inventory/movements` collection. Type mapping:

| Backend string | `InventoryMovementType` |
|----------------|------------------------|
| `SALE` | `.sale` |
| `RESTOCK` | `.restock` |
| `ADJUST` / `ADJUSTMENT` | `.adjust` |
| anything else | `.unknown` |

`fromBackendJson()` resolves timestamps via `ApiService.parseDate()` which handles `createdAt`, `timestamp`, and `date` field names across ISO String, int epoch, and `{_seconds, _nanoseconds}` Firestore map formats.

**`RestockLatencyProvider` (`restock_latency_provider.dart`)**

`inventoryMovementsProvider(productId)` — `FutureProvider.family`: `GET /inventory/movements?productId={id}`, parsed to `List<InventoryMovement>` sorted ascending by `createdAt`.

`restockLatencyProvider(productId)` — `Provider.family` producing `RestockLatencyInfo`:

```
Algorithm:
──────────
Phase 1 — Historical cycles (requires alert + movement history):
  For each LOW_STOCK / OUT_OF_STOCK alert:
    nextRestock = movements.firstWhere(m.type == RESTOCK && m.createdAt ≥ alert.createdAt)
    delta = nextRestock.createdAt − alert.createdAt  (inDays)
  lastCycleDays = delta of most recent alert-restock pair
  averageDays   = mean of all valid deltas

Phase 2 — Recommendation (always computed):
  deficitRatio = (minStock − quantity) / minStock   [clamped 0..1]
  ratioDays    = round(7 − deficitRatio × 6)        [clamped 1..7]
    → ratio=0 (barely below min) → 7 days
    → ratio=1 (completely out)   → 1 day

  If SALE movements exist in last 14 days:
    daily         = totalSold(recent 14d) / 14.0
    velocityDays  = floor(quantity / daily)   [clamped 0..30]
    recommendedDays = min(ratioDays, velocityDays)   ← more urgent wins
  else:
    recommendedDays = ratioDays

Phase 3 — Time decay:
  elapsedHours = DateTime.now() − product.lastUpdated
  if elapsedHours ≥ 12:
    reduction    = elapsedHours ~/ 12
    adjustedDays = max(0, days − reduction)
    (each 12-hour elapsed period removes 1 day from estimate)
```

`RestockLatencyInfo` exposes `lastCycleDays`, `averageDays`, `recommendedDays`, and `hasData`.

**`ProductCardRestockDaysV2` / `AlertCardRestockDaysV2`**

Additive companion widgets — do not modify the existing `ProductCard` or `AlertCard`. `AlertCardRestockDaysV2` parses the snapshot quantity from the alert message string via:

```dart
RegExp(r'tiene solo\s+(\d+)\s+uds\s+\(mín:\s*(\d+)\)')
```

This freezes the estimate at send-time, decoupling the display from later product edits.

**Files:** `lib/providers/restock_latency_provider.dart` · `lib/models/inventory_movement.dart` · `lib/widgets/product_card_restock_days_v2.dart` · `lib/widgets/alert_card_restock_days_v2.dart`

---

### C. Context-Aware Service — Dynamic State Engine

**Course requirement:** Implement a context-aware service that adapts behaviour based on real-time data conditions.  
**Author:** Brayan Estiven Salcedo

#### Implementation

`ContextNotifier` is a `Notifier<ContextState>` that watches both `inventoryProvider` and `authProvider` synchronously in `build()`. Every product change, alert update, or auth state change triggers a full `ContextState` recomputation — no manual invalidation required.

**`HealthScore.compute()`:**

```dart
penalty  = (outOfStock / total) * 40        // dominant: stock-out events erode trust
         + (lowStock   / total) * 25        // early warning
         + (expiring   / total) * 20        // financial risk
         + (unreadAlerts / 10).clamp(0, 15) // attention debt
score    = (100 − penalty).clamp(0, 100).toInt()
```

**`_buildInsights()` — insight engine:**

Insights are appended in priority order and sorted by `InsightPriority.index`:

| Priority | Trigger condition | Title | Action route |
|----------|------------------|-------|--------------|
| `urgent` | `criticalProducts.isNotEmpty` | Productos Agotados | `restock` |
| `warning` | `warningProducts.isNotEmpty` | Stock Bajo — names the product with lowest `quantity` | `products` |
| `warning` | `expiringProducts.isNotEmpty` | Productos por Vencer — names `soonest.expirationDate` | `products` |
| `info` | `profitMargin < 10 && profitMargin > 0` | Oportunidad de Margen | `products` |
| `positive` | all clear + `all.isNotEmpty` | Inventario Saludable | — |

`_greeting()` produces: `'$timeGreet, $firstName ${health.emoji}'`

`_subtitle()` prioritises: `critical.isNotEmpty` → stockout message · `warning + expiring` → combined · `warning only` · `expiring only` · `health.description`.

**`ContextState` fields:**

```dart
HealthScore healthScore
List<ContextualInsight> insights     // sorted by InsightPriority
String greetingMessage               // time-of-day + health.emoji
String greetingSubtitle              // most urgent summary
List<Product> criticalProducts       // outOfStock && isActive
List<Product> warningProducts        // lowStock && isActive
List<Product> expiringProducts       // isExpiringSoon
List<InventoryAlert> urgentAlerts    // !isRead && priority == high
bool hasUrgentAction                 // criticalProducts || urgentAlerts
double stockHealthPercent            // (total − critical − warning) / total × 100
```

**`HomeScreen` rendering (`home_screen.dart`):**

- Context banner gradient: `[DeepSpaceBlue, #0A2547]` (healthy) → `[#1C1C2E, #2C1810]` with red `BoxDecoration.border` (critical)
- `HealthScore` ring: `CustomPainter.canvas.drawArc(rect, −π/2, 2π × score/100, false, arcPaint)`
- Pulsing "Urgente" badge: `AnimationController(duration: 2s).repeat(reverse: true)` · `Tween<double>(0.97, 1.0)` applied as `Transform.scale`
- Critical products: horizontal `ListView.builder` with "AGOTADO" `Container` chip
- Expiring timeline: `daysLeft ≤ 7 → Color(0xFFFF453A)` else `Color(0xFFFF9F0A)`

**Files:** `lib/providers/context_provider.dart` · `lib/screens/home/home_screen.dart` · `lib/screens/notifications/notifications_screen.dart`

---

### D. Smart Feature — Automated Analytics Engine

**Course requirement:** Implement a smart feature providing automated insights without user intervention.  
**Author:** Brayan Estiven Salcedo

#### Implementation

`AnalyticsNotifier` declares `ref.watch(inventoryProvider)` in `build()` — both stock-level and category charts recompute automatically whenever products change, requiring zero user interaction.

**Computed properties on `AnalyticsState`:**

| Property | Dart implementation | Unit |
|----------|---------------------|------|
| `totalSales` | `salesData.fold(0.0, (s, p) => s + p.sales)` | COP |
| `averageDailySales` | `salesData.isEmpty ? 0.0 : totalSales / salesData.length` | COP / day |
| `salesTrend` | `mid = length ~/ 2; ((Σ[mid..n] − Σ[0..mid]) / Σ[0..mid]) × 100` | % |
| `totalOrders` | `salesData.fold(0, (s, p) => s + p.orders)` | count |

**`Product` inline computed properties (no API call, no Firestore write):**

| Property | Formula |
|----------|---------|
| `profitMargin` | `costPrice > 0 ? (salePrice − costPrice) / costPrice × 100 : 0.0` |
| `stockValue` | `salePrice × quantity` |
| `costValue` | `costPrice × quantity` |

**`_buildStockLevelData(products)`:**

Iterates `products`, buckets each into a `_StockBucket(category.label)`, increments `inStock / lowStock / outOfStock` counter per bucket. Returns `List<StockLevelData>` — always available, never requires a network call.

**`_buildCategoryDistribution(products)`:**

`counts[p.category.label] = (counts[p.category.label] ?? 0) + 1` for each product. Maps to `CategoryDistribution(category, count, percentage = count/total×100)`, sorted descending by count.

**`_fetchSalesTrend(range)`:**

```
GET /analytics/sales-trend?period={7d|30d|90d|1a}
  debugPrint('[Analytics] GET /analytics/sales-trend?period=...')
  try:
    parse list (tries 'data', 'items', 'results', 'sales', 'trends', 'records')
    → SalesDataPoint(id, date, sales, orders)
    debugPrint('[Analytics] ✅ salesTrend: N points from backend')
  catch:
    debugPrint('[Analytics] ⚠️ FALLBACK — salesTrend empty, using MockData')
    → MockData.generateSalesData(days: range.days)
```

**`AnalyticsScreen` charts (`analytics_screen.dart`):**

| Chart | Config |
|-------|--------|
| `fl_chart LineChart` | Sales trend; Y-axis labels in millions (`${v}M`); bottom axis `date.dayMonth`; area gradient `DeepSpaceBlue → transparent` |
| `fl_chart BarChart` | 3 bars per category (green/amber/red); safe label: `cat.length > 4 ? cat.substring(0,4) : cat`; empty-state guard |
| `fl_chart PieChart` | 10-colour rotating palette; percentage labels on slices; `Wrap` legend below; `centerSpaceRadius: 40`; empty-state guard |

Time-range selector: tapping a range calls `analyticsProvider.notifier.loadData(range)` which re-fetches sales trend and recomputes all charts.

**Files:** `lib/providers/analytics_provider.dart` · `lib/screens/analytics/analytics_screen.dart` · `lib/models/analytics_data.dart`

---

### E. Authentication — Login & Session Persistence

**Course requirement:** Implement user authentication with session persistence.  
**Author:** Daniel Torres

#### Implementation

**`AuthNotifier.build()`** checks `_fbAuth.currentUser` on startup. If Firebase has an active session, calls `fbUser.getIdToken()` to obtain a fresh JWT, restores `storeId` from `SharedPreferences` (`inventaria_store_id` key), and calls `ApiService.setAuth(idToken, storeId, uid)` — no re-login prompt.

**Firebase error mapping (`_mapFirebaseError`):**

| Firebase code | Displayed message (ES) |
|---------------|------------------------|
| `user-not-found` | No existe una cuenta con este correo. |
| `wrong-password` · `invalid-credential` · `INVALID_LOGIN_CREDENTIALS` | Correo o contraseña incorrectos. |
| `too-many-requests` | Demasiados intentos. Espera unos minutos. |
| `operation-not-allowed` | Método de login no habilitado en Firebase Console. |
| `network-request-failed` | Error de conexión. Verifica tu internet. |

`sendPasswordReset()`: `_fbAuth.sendPasswordResetEmail(email)` — real Firebase email dispatch, not a simulated delay.

`logout()`: `POST /auth/logout` (best-effort, network-optional) → `_fbAuth.signOut()` → `SharedPreferences.clear()` → `state = AsyncData(AuthState.initial())`.

**`LoginScreen` (`login_screen.dart`):**
- Email field: `TextInputType.emailAddress`, `autocorrect: false`, `TextCapitalization.none`
- Password field: obscure with `Icons.visibility_rounded` toggle
- Error banner: red `BoxDecoration.border` container with `Icons.error_rounded` — replaces the generic snackbar pattern
- Loading indicator: `SizedBox(20×20)` `CircularProgressIndicator(strokeWidth: 2)` inside the `ElevatedButton` while `isLoggingIn`

**Files:** `lib/providers/auth_provider.dart` · `lib/screens/auth/login_screen.dart`

---

### F. Registration — Create Account

**Course requirement:** Full user and store registration connected to the backend.  
**Author:** Brayan Estiven Salcedo

#### Implementation

**`AuthNotifier.signUp()` flow:**

```
Step 1:  POST /auth/register {
           name:         signUpName.trim(),
           email:        signUpEmail.trim(),
           password:     signUpPassword,
           storeName:    signUpStoreName.trim(),
           storeAddress: signUpStoreAddress.trim()   (only if non-empty),
           storePhone:   signUpStorePhone.trim()     (only if non-empty),
         }
         Backend: creates Firebase Auth user + Firestore store document
         Response: { uid, storeId, email, name, role }

Step 2:  FirebaseAuth.signInWithEmailAndPassword(email, password) → fbUser

Step 3:  fbUser.getIdToken() → Firebase ID Token (JWT)

Step 4:  ApiService.setAuth(idToken, storeId, uid)
         → full session active
         → all subsequent requests authenticated and store-scoped
```

**`SignUpScreen` fields and validation (`signup_screen.dart`):**

| Field | Required | Backend Key | Inline Validation |
|-------|----------|-------------|-------------------|
| Nombre completo | ✅ | `name` | Non-empty |
| Correo electrónico | ✅ | `email` | Contains `@` |
| Contraseña | ✅ | `password` | `length ≥ 8` — red caption on fail |
| Confirmar contraseña | ✅ | local only | `== password` — red caption on fail |
| Nombre de la tienda | ✅ | `storeName` | Non-empty |
| Dirección de la tienda | Optional | `storeAddress` | None |
| Teléfono de la tienda | Optional | `storePhone` | `TextInputType.phone` |

`ref.listen(authProvider, (prev, next) { if next.isAuthenticated → Navigator.pop })` navigates automatically to `HomeScreen` on successful registration. Error banner: red `AppColors.error.withAlpha(0.1)` container + `ScaffoldMessenger` snackbar on `signUpError` state change.

`AuthState.isSignUpValid`:
```dart
signUpName.isNotEmpty &&
signUpEmail.contains('@') &&
signUpPassword.length >= 8 &&
signUpPassword == signUpConfirmPassword &&
signUpStoreName.isNotEmpty &&
signUpAcceptedTerms
```

**Files:** `lib/providers/auth_provider.dart` · `lib/screens/auth/signup_screen.dart`

---

### G. Full Backend Integration

**Course requirement:** Connect all features to a real production backend.  
**Author:** Brayan Estiven Salcedo

#### Implementation

**`ApiService` (`api_service.dart`) — the HTTP singleton:**

All verbs share a consistent implementation:

```dart
Future<dynamic> get(String path, {Map<String, String>? query}) async {
  final uri = _buildUri(path, query);
  debugPrint('[API] GET $uri');
  final res = await http.get(uri, headers: _headers)
      .timeout(const Duration(seconds: 15));
  return _handle(res);
}
```

**`_extractList(dynamic data)`** tries keys in order: `data`, `products`, `alerts`, `items`, `results`, `records` — handles any backend response envelope shape without failing on unexpected keys.

**`ApiService.parseDate(dynamic val)`** resolves three timestamp formats:

```dart
if (val is String) → DateTime.tryParse(val)
if (val is int)    → DateTime.fromMillisecondsSinceEpoch(val)
if (val is Map)    → val['_seconds'] * 1000 → fromMillisecondsSinceEpoch
```

**`InventoryNotifier._loadAll()`** — parallel initialisation:

```dart
final results = await Future.wait([
  _fetchProducts(),    // GET /products
  _fetchAlerts(),      // GET /alerts
  _fetchDashboard(),   // GET /analytics/dashboard
]);
```

**Fallback chain (every fetcher):**

```
✅ success → '[Inventory] ✅ Products: 47 items from backend'
⚠️ failure → '[Inventory] ⚠️ FALLBACK — fetchProducts failed: SocketException...'
             '[Inventory] ⚠️ Using MockData.products (12 items)'
```

**Endpoints consumed by the Flutter client:**

| Endpoint | Method | Notifier | Purpose |
|----------|--------|----------|---------|
| `/auth/login` | POST | `AuthNotifier` | JWT exchange |
| `/auth/register` | POST | `AuthNotifier` | Account creation |
| `/auth/logout` | POST | `AuthNotifier` | Session invalidation |
| `/products` | GET | `InventoryNotifier` | Product catalogue |
| `/products` | POST | `InventoryNotifier` | Add product |
| `/products/{id}` | PATCH | `InventoryNotifier` | Update product |
| `/products/{id}` | DELETE | `InventoryNotifier` | Soft delete |
| `/alerts` | GET | `InventoryNotifier` | Alert list |
| `/analytics/dashboard` | GET | `InventoryNotifier` | KPI stats |
| `/analytics/sales-trend` | GET | `AnalyticsNotifier` | Sales time series |
| `/inventory/movements` | GET | `RestockLatencyProvider` | BQ3 movement history |
| `/inventory/movements` | POST | `InventoryNotifier` | Record sale / restock |
| `/exports` | POST | `AnalyticsNotifier` | PDF / CSV export |

**Files:** `lib/services/api_service.dart` · `lib/providers/inventory_provider.dart` · `lib/providers/analytics_provider.dart` · `lib/core/constants/api_constants.dart`

---

### 4.1 Feature Coverage Matrix

| Course Requirement | Feature | Author | Status |
|--------------------|---------|--------|--------|
| Phone sensor | Camera scanner: ML Kit, 7 symbologies, 500 ms throttle, lifecycle management, scan overlay | Brayan | ✅ |
| Type 2 BQ | Restock latency: alert→restock days, 14-day velocity, time decay, regex snapshot | Daniel | ✅ |
| Context-aware | HealthScore (weighted penalty 0–100), ContextualInsight engine, dynamic greeting, pulsing badge | Brayan | ✅ |
| Smart feature | Auto analytics: salesTrend, profitMargin, stock×category, category distribution, all computed reactively | Brayan | ✅ |
| Authentication | Firebase Auth + JWT + X-Store-Id + session restore + error mapping (ES) + password reset | Daniel | ✅ |
| Registration | 7-field form: name / email / password / storeName / address? / phone? + backend POST + auto-login | Brayan | ✅ |
| Backend integration | ApiService: parallel fetch, fallback chain, `_extractList`, `parseDate`, 15 s / 8 s timeouts, telemetry | Brayan | ✅ |
| Data visualisation | fl_chart: LineChart + BarChart (safe truncation) + PieChart (10-colour) + empty-state guards | Brayan | ✅ |
| Alert system | Dual-sourced (client + server), dedup, 3 types client-side, priority grouping, urgency badge | Brayan | ✅ |

---

### 4.2 Implementation Notes

- **MockData is explicitly labelled.** Every fallback path emits `[⚠️ FALLBACK]`; every successful backend sync emits `[✅]`. The terminal log is the runtime audit trail distinguishing real data from fallback data.
- **BQ3 widgets are additive.** `ProductCardRestockDaysV2` and `AlertCardRestockDaysV2` do not modify existing `ProductCard` or `AlertCard` to prevent regressions. They can be swapped in per screen incrementally as the feature matures.
- **`profitMargin` is never stored.** It is a pure computed property on `Product` derived from `salePrice` and `costPrice` at read time, guaranteeing it reflects the latest price data without any synchronisation logic.
- **The Firebase ID Token — not the UID — is persisted.** `SharedPreferences` stores the JWT so that `ApiService` can inject it immediately on session restore without waiting for `getIdToken()` to resolve. The token is refreshed silently on the next `build()` call if it has expired.
- **`stockHealthPercent`** is surfaced by `ContextState` as `(total − critical − warning) / total × 100`, providing a complementary metric to `HealthScore` that measures the proportion of products with fully healthy stock rather than penalising proportionally.
