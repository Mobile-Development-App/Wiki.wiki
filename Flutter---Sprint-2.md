# Sprint 2 — Architecture, Analytics & Features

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
| **BQ2** | Which app screens generate the most frequent crashes or unhandled errors during inventory updates? | Every `catch` block in `InventoryNotifier`, `AnalyticsNotifier`, and `ContextNotifier` emits a structured `[FALLBACK — <reason>]` log naming the failed operation and exception. This constitutes the client-side telemetry stream that maps error events to screen-level operations. |

---

### 1.2 Type 2 — Direct User Experience Improvement

| ID | Question | Rationale |
|----|----------|-----------|
| **BQ3** | For a user receiving a low-stock alert, how many days pass before they actually restock that specific product? | Surfaced in `RestockScreen` as *"Reabastecer en X días"*. `RestockLatencyProvider` pairs each `InventoryAlert.createdAt` (type `LOW_STOCK` or `OUT_OF_STOCK`) against the next `InventoryMovement` of type `RESTOCK` for the same `productId`, computing `lastCycleDays`, `averageDays`, and a velocity-adjusted `recommendedDays`. |
| **BQ4** | Which products approaching expiration does the user prioritize for action after receiving a notification? | `ContextNotifier._buildInsights()` generates an `expiringSoon` insight naming the product with the soonest `expirationDate` and its exact day count. `RestockScreen` renders a dedicated expiring-products section; the countdown badge transitions from amber (`0xFFFF9F0A`) to red (`0xFFFF453A`) when `daysLeft <= 7`. |
| **BQ5** | Which screens or actions does a specific user interact with most during peak business hours? | `ContextNotifier._greeting()` reads `DateTime.now().hour` and produces a time-contextual greeting: `hour < 12 → 'Buenos días'`, `hour < 18 → 'Buenas tardes'`, `else → 'Buenas noches'`. `ContextualInsight` objects are sorted by `InsightPriority` and surface the highest-urgency action first. |
| **BQ6** | When a user manually corrects inventory, which products are adjusted and by how much? | `InventoryNotifier._logAudit()` appends an `AuditEvent` with fields `userId`, `action`, `entityType`, `entityId`, `entityName`, and `details` to `PersistenceService` on every write operation (`addProduct`, `updateProduct`, `restockProduct`, `recordSale`, `deleteProduct`). This produces a per-product correction history available even offline. |

---

### 1.3 Type 3 — Feature Analysis

| ID | Question | Rationale |
|----|----------|-----------|
| **BQ7** | How does barcode scanning compare to manual entry in terms of inventory accuracy over 30 days? | Products registered via the ML Kit scanner carry a non-empty `barcode` field in Firestore (`product.barcode.isNotEmpty`). Downstream error signals — later `stockMovements` of type `ADJUST`, duplicate-merge events, repeated manual edits — are segmentable by registration method to quantify accuracy differences. |
| **BQ8** | Which analytical features are accessed regularly and which are rarely used? | The five-tab `MainTabView` routes to `HomeScreen`, `ProductsScreen`, `ScanScreen`, `RestockScreen`, and `AnalyticsScreen`. Tab-navigation events captured in `AuditEvent` entries provide weekly engagement counts per feature. |
| **BQ9** | For stores acting on predictive restock suggestions, how does stockout frequency change? | `InventoryState.restockNeeded` filters `products.where(p => p.quantity <= p.minStock && p.isActive).sortedBy(p => p.quantity)`. After `restockProduct()` executes, `DashboardStats.outOfStockCount` and `activeAlerts` can be compared before/after to measure stockout reduction. |
| **BQ10** | Which pain points are most commonly encountered across accounts? | `PersistenceService.logAuditEvent()` records every significant user action locally. Aggregated `AuditEvent.action` frequency identifies where users spend the most time or trigger the most manual corrections — inputs to Sprint 3 prioritisation. |

---

### 1.4 Type 4 — Benefits from Data

| ID | Question | Rationale |
|----|----------|-----------|
| **BQ11** | What aggregated inventory demand trends can be shared with suppliers without exposing individual store data? | `AnalyticsNotifier._buildCategoryDistribution(products)` groups by `product.category.label`, computing `count` and `percentage = (count / total) × 100` with no store-identifying fields. The resulting `List<CategoryDistribution>` forms the foundation for anonymised supplier-facing trend reports. |
| **BQ12** | Which product categories are consistently restocked fastest across multiple stores? | `AnalyticsNotifier._buildStockLevelData(products)` groups products by `category.label` and counts `StockStatus.inStock / lowStock / outOfStock` per group. Cross-store aggregation at the Cloud Functions tier reveals high-turnover categories by region. |

---

### 1.5 Type Mixed — UX + Features + Business Value

| ID | Question | Rationale |
|----|----------|-----------|
| **BQ13** | At which points in the restocking workflow does the user spend the most time or abandon the flow? | The funnel is: low-stock alert generated → `NotificationsScreen` opened → `RestockScreen` opened → quantity adjusted → `restockProduct()` called. `AuditEvent` timestamps at each stage enable dropout analysis. |
| **BQ14** | For users with frequent manual corrections, which automated recommendations could reduce correction frequency? | `ContextNotifier._buildInsights()` already flags `profitMargin < 10 && profitMargin > 0` as an "Oportunidad de Margen" insight. Extending the same pattern to products with recurring `ADJUST` movements would produce targeted correction-reduction recommendations without requiring additional backend endpoints. |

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

### 2.1 End-to-End Pipeline Diagram

```mermaid
flowchart LR
    %% ───────── STYLES ─────────
    classDef data fill:#3B82F6,stroke:#1E3A8A,color:#fff
    classDef backend fill:#10B981,stroke:#065F46,color:#fff
    classDef api fill:#F59E0B,stroke:#92400E,color:#fff
    classDef network fill:#EF4444,stroke:#7F1D1D,color:#fff
    classDef dto fill:#8B5CF6,stroke:#4C1D95,color:#fff
    classDef repo fill:#14B8A6,stroke:#0F766E,color:#fff
    classDef vm fill:#F97316,stroke:#9A3412,color:#fff
    classDef ui fill:#2563EB,stroke:#1E40AF,color:#fff
    classDef cache fill:#9CA3AF,stroke:#374151,color:#fff

    %% ───────── DATA ─────────
    subgraph DATA["1 · Data"]
        direction TB
        P[products] --> S[sales] --> M[movements] --> A[alerts] --> B[batches] --> E[events]
    end

    %% ───────── BACKEND ─────────
    subgraph BACK["2 · Backend"]
        direction TB
        KPIs[KPIs] --> TREND[Sales Trend] --> STOCK[Stock by Cat] --> DIST[Distribution] --> EXP[Export]
    end

    %% ───────── API ─────────
    subgraph API["3 · API"]
        direction TB
        D1[/dashboard/] --> D2[/sales-trend/] --> D3[/stock/] --> D4[/exports/]
    end

    %% ───────── NETWORK ─────────
    subgraph NET["4 · Network"]
        direction TB
        API_S[ApiService] --> AUTH[JWT + StoreId]
    end

    %% ───────── DTO ─────────
    subgraph DTO["5 · DTO"]
        direction TB
        MAP[Mapping] --> PARSE[JSON → Models]
    end

    %% ───────── REPO ─────────
    subgraph REPO["6 · Repository"]
        direction TB
        INV[InventoryNotifier] --> ANA[AnalyticsNotifier] --> CTX[ContextNotifier] --> CACHE[(Cache)]
    end

    %% ───────── VM ─────────
    subgraph VM["7 · State"]
        direction TB
        TS[totalSales] --> TR[trend %] --> PM[margin] --> HS[health]
    end

    %% ───────── UI ─────────
    subgraph UI["8 · UI"]
        direction TB
        HOME[Home] --> CHART[Charts] --> RESTOCK[Restock]
    end

    %% ───────── FLOW ─────────
    DATA --> BACK --> API --> NET --> DTO --> REPO --> VM --> UI

    %% ───────── OFFLINE ─────────
    CACHE --> VM

    %% ───────── COLORS ─────────
    class P,S,M,A,B,E data
    class KPIs,TREND,STOCK,DIST,EXP backend
    class D1,D2,D3,D4 api
    class API_S,AUTH network
    class MAP,PARSE dto
    class INV,ANA,CTX repo
    class CACHE cache
    class TS,TR,PM,HS vm
    class HOME,CHART,RESTOCK ui

**Rationale:** Eight discrete stages enforce strict separation of concerns. Each stage has one responsibility: Firestore persists raw events, Cloud Functions aggregate, the API serialises, DTOs map field names and types, Repositories handle connectivity, Notifiers compute derived metrics, and Views render. Swapping the backend from Cloud Functions to a custom server would affect only Stages 2–3, with zero impact on Stages 5–8.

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

---

#### Stage 2 — Backend Aggregation (Cloud Functions)

| Endpoint | Computation | Output |
|----------|-------------|--------|
| `/analytics/dashboard` | `COUNT(products)`, `COUNT(currentStock <= minStock)`, `SUM(currentStock × costPrice)`, `COUNT(expiringSoon)` | `DashboardStats` |
| `/analytics/sales-trend?period=<7d\|30d\|90d\|1a>` | Group `saleRecords` by calendar day, `SUM(totalAmount)`, `COUNT(*)` | `[SalesDataPoint]` |
| `/analytics/stock-by-category` | Group `products` by `categoryId`, count by `StockStatus` | `[StockLevelData]` |
| `/analytics/product-trend/:id` | Linear regression on `stockMovements` last 30 days; compute slope and direction | `ProductTrendData` |
| `/inventory/movements?productId=<id>` | Filter `stockMovements` for product, sort by `createdAt` | `[InventoryMovement]` ← BQ3 |
| `/exports` | Build structured PDF/CSV, upload to Firebase Storage | Download URL |

---

#### Stage 3 — REST API Layer

```
Base URL: https://us-central1-inventaria-app-ae5ce.cloudfunctions.net/api

GET  /analytics/dashboard
GET  /analytics/sales-trend?period={7d|30d|90d|1a}
GET  /analytics/stock-by-category
GET  /analytics/product-trend/:productId       ← product trend (Luis)
GET  /inventory/movements?productId={id}       ← BQ3 restock latency
POST /ai/chat { messages, context }            ← AI assistant (Luis)
POST /exports { format, dateRange }
```

---

#### Stage 4 — Flutter Network Layer (`ApiService`)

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

---

#### Stage 5 — DTO Mapping (`Product.fromBackendJson`)

| Backend Field | Domain Field | Transformation |
|---------------|-------------|----------------|
| `sellingPrice: Double` | `salePrice: double` | Renamed |
| `currentStock: Int` | `quantity: int` | Renamed |
| `isDeleted: Bool?` | `isActive: bool` | Inverted: `!(isDeleted ?? false)` |
| `imageUrl: String?` | `imageURL: String?` | Case normalised |
| `categoryId: String?` | `category: ProductCategory` | `ProductCategory.fromCategoryId()` — keyword matching with fallback to `other` |
| `createdAt / timestamp / date` | `lastUpdated: DateTime` | `ApiService.parseDate()` — handles ISO String, int epoch ms, and `{_seconds, _nanoseconds}` Firestore map |

---

#### Stage 6 — Repository + Fallback (`InventoryNotifier`)

`InventoryNotifier._loadAll()` implements a parallel **API-first with local fallback** strategy:

```dart
_loadAll() {
  Future.wait([
    _fetchProducts(),    // GET /products
    _fetchAlerts(),      // GET /alerts
    _fetchDashboard(),   // GET /analytics/dashboard
  ])
}

_fetchProducts() {
  try {
    data = await _api.get(kProducts)
    // tries keys: products, data, items, results, records
    return data.map((j) => Product.fromBackendJson(j)).toList();
  } catch (e) {
    debugPrint('[Inventory] FALLBACK — fetchProducts failed: $e')
    return MockData.products;
  }
}
```

`PersistenceService` appends `AuditEvent` records locally on every write — providing an audit trail even when Firestore is unreachable.

---

#### Stage 7 — Notifier Computed Properties

**`AnalyticsState`** (computed from `salesData: List<SalesDataPoint>`):

| Property | Formula | Dart |
|----------|---------|------|
| `totalSales` | `Σ p.sales` | `salesData.fold(0.0, (s, p) => s + p.sales)` |
| `averageDailySales` | `totalSales / n` | `salesData.isEmpty ? 0.0 : totalSales / salesData.length` |
| `salesTrend` | `(Σ secondHalf − Σ firstHalf) / Σ firstHalf × 100` | `mid = salesData.length ~/ 2` |
| `totalOrders` | `Σ p.orders` | `salesData.fold(0, (s, p) => s + p.orders)` |

**`HealthScore.compute()`** — weighted penalty model:

```dart
penalty = (outOfStock / total) * 40     // out-of-stock dominates
        + (lowStock   / total) * 25
        + (expiring   / total) * 20
        + (unreadAlerts / 10).clamp(0, 15)

score   = (100 - penalty).clamp(0, 100).toInt()
```

| Score | Label | Colour |
|-------|-------|--------|
| >= 85 | Excelente | `0xFF30D158` |
| >= 65 | Bueno | `0xFF34C759` |
| >= 45 | Regular | `0xFFFF9F0A` |
| >= 20 | Critico | `0xFFFF443A` |
| < 20 | Alerta Maxima | `0xFFFF2D55` |

**`Product`** — pure computed properties (no storage, no API call):

| Property | Formula |
|----------|---------|
| `profitMargin` | `costPrice > 0 ? (salePrice − costPrice) / costPrice × 100 : 0` |
| `stockValue` | `salePrice × quantity` |
| `costValue` | `costPrice × quantity` |
| `stockStatus` | `quantity <= 0 → outOfStock · quantity <= minStock → lowStock · else → inStock` |
| `isExpiringSoon` | `expirationDate != null && remaining.inDays > 0 && remaining.inDays <= 30` |

---

#### Stage 8 — Flutter Views

| Screen | Provider(s) Watched | Visualisation |
|--------|---------------------|---------------|
| `HomeScreen` | `contextProvider`, `inventoryProvider` | `HealthScore` ring (`CustomPainter` arc), context banner, sorted insight cards, expiring timeline, stats grid (4 `StatCard` widgets) |
| `AnalyticsScreen` | `analyticsProvider` | `fl_chart` `LineChart` (sales trend), `BarChart` (stock by category), `PieChart` (category distribution with 10-colour palette) |
| `RestockScreen` | `inventoryProvider` | Priority-ordered list sorted by `quantity` ascending, suggested quantities, expiring-products countdown section |
| `NotificationsScreen` | `inventoryProvider` | Alerts grouped CRITICAL → WARNING → INFO, unread badge counts |
| `ProductsScreen` | `inventoryProvider`, `trendProvider` (family) | Product list with `StockStatus` chips, `profitMargin` badge, lazy-loaded `ProductTrendBadge` |
| `ScanScreen` | `inventoryProvider` | Adaptive: `ScanScreenMobile` (ML Kit + overlay) on Android/iOS; `ScanScreenWeb` (HID TextField) on Web |
| `LoginScreen` | `authProvider` | Email/password form, error banner, inline loading indicator, password reset link |
| `SignUpScreen` | `authProvider` | 7-field form with inline validation, terms checkbox, auto-navigate on success |
| `SettingsScreen` | `authProvider`, `storeProvider`, `settingsProvider` | Profile section, store data (editable), notification toggles, export buttons, logout with confirmation dialog |
| `AIAssistantScreen` | `aiAssistantProvider`, `inventoryProvider`, `contextProvider` | Chat interface, thinking bubble animation, suggested action chips (Luis) |

---

### 2.3 Offline Analytics Fallback

```
User opens AnalyticsScreen
         |
         v
analyticsProvider.build()
  ref.watch(inventoryProvider)   <- reactive: auto-rebuilds on product change
         |
         v
_buildStockLevelData(products)        <- local computation, always available
_buildCategoryDistribution(products)  <- local computation, always available
_fetchSalesTrend(range)               <- API call
         |
   200 OK|  failure / empty
         |       +---> MockData.generateSalesData(days: range.days)
         |              debugPrint('[Analytics] FALLBACK')
         v
AnalyticsState -> fl_chart renders with available data
```

Stock-level and category-distribution charts are computed entirely from the locally-cached product list, ensuring they are always renderable regardless of connectivity. Only the sales-trend chart requires a backend call, and it degrades gracefully to mock data with a labelled terminal log.

---

### 2.4 BQ-to-Data-Source Mapping

| Business Question | Primary Collections | Secondary |
|-------------------|---------------------|-----------|
| BQ1 — API latency | `appEvents` (debugPrint telemetry) | — |
| BQ2 — Crash screens | `appEvents` (`[FALLBACK]` logs) | — |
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

---

### 3.1 System Context Diagram

```
                    +-----------------------------------------------------------+
                    |                  Flutter Application                       |
                    |                                                             |
  Store Owner       |  +------------------+  ref.watch()  +---------------+     |
  Employee      --->|  |  Views           | ------------> |  Notifiers    |     |
                    |  |  (Screens +      |               |  (Async-      |     |
                    |  |   Widgets)       | <------------ |   Notifier)   |     |
                    |  +------------------+  AsyncData/   +-------+-------+     |
                    |                        Loading/Error        |              |
                    |                                    +--------+-----------+  |
                    |                                    |  Infrastructure    |  |
                    |                                    |  ApiService        |  |
                    |                                    |  PersistenceService|  |
                    |                                    +--------+-----------+  |
                    +--------------------------------------------------+---------+
                                                                       | HTTPS / Bearer JWT / X-Store-Id
                                                        +--------------+------------------+
                                                        |       Firebase Platform          |
                                                        |  Firebase Auth                   |
                                                        |  Cloud Functions (Express)       |
                                                        |  Cloud Firestore                 |
                                                        |  Firebase Storage                |
                                                        +--------------+------------------+
                                                                       |
                                                        +--------------+------------------+
                                                        |       External Services          |
                                                        |  Open Food Facts API             |
                                                        |  google_mlkit_barcode_scanning   |
                                                        |  LLM API (AI Assistant — Luis)   |
                                                        +----------------------------------+
```

**Rationale:** Firebase was selected as the unified backend platform for three reasons: (1) Firebase Auth provides production-grade JWT issuance and automatic refresh with zero custom implementation; (2) Cloud Firestore's document model maps naturally to the store-scoped multi-tenant data structure (`/stores/{storeId}/`); (3) Cloud Functions auto-scale with demand, eliminating DevOps overhead for the team. The trade-off of vendor lock-in is acceptable for the project scope and timeline.

---

### 3.2 Layered Architecture Diagram

```
+-----------------------------------------------------------------------------------+
|                             PRESENTATION LAYER                                     |
|  LoginScreen  SignUpScreen  HomeScreen  ProductsScreen  ScanScreen                 |
|  RestockScreen  AnalyticsScreen  NotificationsScreen  SettingsScreen               |
|  AIAssistantScreen                                                                 |
|  ConsumerWidget -> ref.watch(provider) -> rebuild only on changed state slice      |
+-----------------------------------------+-----------------------------------------+
                                          | ref.read(notifier).action()
                                          v
+-----------------------------------------------------------------------------------+
|                           BUSINESS LOGIC LAYER                                     |
|  AuthNotifier       InventoryNotifier     AnalyticsNotifier                        |
|  ContextNotifier    StoreNotifier         RestockLatencyProvider                   |
|  SettingsNotifier   AIAssistantNotifier   TrendNotifier                            |
|  AsyncNotifier<State> -> state = AsyncData(fn(current))                            |
|  @immutable state objects with copyWith() — zero mutable shared state              |
+-------------------+-------------------------------------+--------------------------+
                    | fromBackendJson() / toBackendJson() | computed properties
                    v                                     v
+-------------------------------+      +------------------------------------------+
|         MODEL LAYER           |      |          INFRASTRUCTURE LAYER             |
|  lib/models/                  |      |  ApiService (HTTP singleton)              |
|  Product · User               |      |    Bearer + X-Store-Id                   |
|  InventoryAlert               |      |    15 s / 8 s timeouts                   |
|  InventoryMovement            |      |  PersistenceService                       |
|  AnalyticsData                |      |    SharedPreferences + JSON              |
|  AuditEvent                   |      |    AuditEvent local log                  |
|  DashboardStats               |      |  OpenFoodFactsService                    |
|  ProductTrendData             |      |  google_mlkit_barcode_scanning            |
|  AIConversationMessage        |      |  LLMService (AI Assistant)               |
+-------------------------------+      +------------------+-----------------------+
                                                          | HTTPS + JWT
                                                          v
                                       +------------------+-----------------------+
                                       |        FIREBASE PLATFORM                 |
                                       |  Auth · Cloud Functions                  |
                                       |  Firestore · Storage                     |
                                       +------------------------------------------+
```

**Rationale:** The four-layer architecture enforces **unidirectional dependency flow** — no layer may skip a level. A View never calls `ApiService` directly. This constraint prevents spaghetti dependencies and ensures that replacing `ApiService` with a test double requires changes only in the Infrastructure layer.

---

### 3.3 MVVM Pattern

```
+-----------------------------------------------------------------------------------+
|                                    VIEW                                            |
|  HomeScreen (ConsumerStatefulWidget)                                               |
|                                                                                    |
|  final ctx = ref.watch(contextProvider)      <- rebuilds on ContextState change   |
|  final inv = ref.watch(inventoryProvider)    <- rebuilds on InventoryState change |
|  ref.read(inventoryProvider.notifier).addProduct(p)  <- action dispatch           |
+------------------------------+----------------------------------------------------+
                               | observe (ref.watch) / dispatch (ref.read.notifier)
                               v
+-----------------------------------------------------------------------------------+
|                              VIEWMODEL (Notifier)                                  |
|  class InventoryNotifier extends AsyncNotifier<InventoryState>                    |
|                                                                                    |
|    build() -> Future.wait([_fetchProducts, _fetchAlerts, _fetchDashboard])        |
|    addProduct(p) -> try POST /products -> catch fallback -> _update(fn)           |
|    restockNeeded -> products.where(qty <= minStock).sortedBy(qty asc)             |
|    _generateAlerts(product, current) -> dedup -> insert at index 0               |
|    _logAudit(action, entity, id, name, details) -> PersistenceService            |
|    _update(fn) -> state = AsyncData(fn(state.value!))                            |
+------------------------------+----------------------------------------------------+
                               | fromBackendJson() / toBackendJson()
                               v
+-----------------------------------------------------------------------------------+
|                                   MODEL                                            |
|  Product.fromBackendJson(json)   -> field mapping + type conversion               |
|  Product.toBackendJson()         -> serialisation for writes                      |
|  Product.profitMargin            -> (salePrice - costPrice) / costPrice * 100     |
|  Product.stockStatus             -> derived from quantity vs minStock             |
|  Product.isExpiringSoon          -> 0 < remaining.inDays <= 30                   |
+-----------------------------------------------------------------------------------+
```

**Rationale:** Riverpod `AsyncNotifier` was selected over `ChangeNotifier` and `Bloc` because `ref.watch()` creates an explicit declarative dependency graph, `AsyncData / AsyncLoading / AsyncError` are handled declaratively with `.when()` at the View layer, and `ProviderScope(overrides: [...])` enables dependency injection for testing without modifying any Notifier code.

---

### 3.4 Authentication Flow

```
                             LOGIN
─────────────────────────────────────────────────────────────────────────────

Step 1:  FirebaseAuth.signInWithEmailAndPassword(email, password)
                |  -> fbUser (FirebaseUser)
                v
Step 2:  fbUser.getIdToken()
                |  -> idToken (Firebase JWT, short-lived, Google-signed)
                v
Step 3:  POST /auth/login { uid: fbUser.uid }
                |  Backend: validates uid -> resolves storeId from Firestore custom claims
                |  Response: { uid, storeId, email, name, role }
                v
Step 4:  ApiService.setAuth(idToken, storeId, uid)
                |  SharedPreferences: persist idToken, storeId, uid
                v
Step 5:  All subsequent requests automatically include:
                Authorization: Bearer <idToken>
                X-Store-Id:    <storeId>

─────────────────────────────────────────────────────────────────────────────
                          SESSION RESTORE (app restart)
─────────────────────────────────────────────────────────────────────────────

_fbAuth.currentUser != null?
                |  Yes
                v
fbUser.getIdToken()          <- Firebase SDK refreshes silently if expired
                |  -> fresh idToken
                v
ApiService.setAuth(freshIdToken, cachedStoreId, uid)
                |
                v
Full session active — no re-login prompt, no network call to /auth/login
```

**Rationale:** Storing the Firebase ID Token (not the UID) guarantees that every backend call carries a cryptographically verifiable JWT. The backend's Express middleware calls `admin.auth().verifyIdToken(token)` — a check that cannot be spoofed without Google's private signing key. The `X-Store-Id` header enforces multi-tenancy at the API layer: every Firestore query is filtered by `storeId`, ensuring complete data isolation between stores.

---

### 3.5 Barcode Scanning Architecture

```
                         MOBILE (Android / iOS)
─────────────────────────────────────────────────────────────────────────────

Camera hardware
        |
        v
CameraController(back, ResolutionPreset.high, ImageFormatGroup.nv21)
        |  ctrl.startImageStream(_onCameraImage)
        v
_onCameraImage(CameraImage image) async
        |
        +- Guard: _isProcessing -> return
        +- Guard: DateTime.now().difference(_lastProcess).inMilliseconds < 500 -> return
        v
InputImage.fromBytes(planes[0].bytes, InputImageMetadata(...))
        |
        v
BarcodeScanner.processImage(inputImage)
  Formats: EAN-13, EAN-8, Code-128, Code-39, QR, UPC-A, UPC-E
        |
   hit  |  miss
        |     +-> continue streaming
        v
barcode.rawValue
  Guard: == _lastBarcode -> return   (duplicate-scan prevention)
        |
        v
camera.stopImageStream()   <- halts processing immediately
HapticManager.success()    <- tactile confirmation
        |
        v
InventoryNotifier.findProductByBarcode(barcode)
  products.where(p => p.barcode == barcode).firstOrNull
        |
  found |  not found
        |       +-> OpenFoodFactsService.lookup(barcode)
        |              GET world.openfoodfacts.org/api/v0/product/{barcode}.json
        |              ApiService.getExternal() — 8 s timeout, no auth headers
        |              -> { product_name, brands, image_url }
        v
ScanState.found  -> ProductDetailScreen
ScanState.notFound -> AddProductScreen (pre-filled with Open Food Facts data)

─────────────────────────────────────────────────────────────────────────────
                         WEB (Chrome)
─────────────────────────────────────────────────────────────────────────────

ScanScreenWeb: TextField(TextInputType.number) with FocusNode auto-requested on open
  USB / BT barcode readers enumerate as HID keyboards -> keystrokes go to focused field
  Same OpenFoodFactsService.lookup() path -> same ProductDetailScreen / AddProductScreen
```

**Rationale:** A two-tier recognition strategy maximises identification success while minimising cost. Tier 1 (on-device ML Kit) is free, processes frames in ~200 ms, and supports 7 symbologies covering the vast majority of retail products. Tier 2 (Open Food Facts) provides product name, brand, and image for unknown barcodes, eliminating manual data entry. The 500 ms throttle prevents CPU contention on mid-range Android devices. The duplicate-scan guard prevents registering the same barcode twice in one session.

---

### 3.6 Alert Generation Architecture

```
                    CLIENT-SIDE (InventoryNotifier._generateAlerts)
─────────────────────────────────────────────────────────────────────────────

Product state changes (add, update, restock, sale)
        |
        v
_generateAlerts(product, currentAlerts)

  void addIfMissing(AlertType type, String title, String message, AlertPriority priority) {
    final exists = alerts.any(
      a => a.productId == product.id && a.type == type && !a.isRead
    );
    if (!exists) alerts.insert(0, InventoryAlert(...));
  }

  product.stockStatus == lowStock   -> AlertType.lowStock   (high)
    message: "${name} tiene solo ${qty} uds (min: ${minStock})"

  product.stockStatus == outOfStock -> AlertType.outOfStock (high)
    message: "${name} se ha agotado completamente"

  product.isExpiringSoon            -> AlertType.expiringSoon (medium)
    message: "${name} vence en ${daysLeft} dias"

  Deduplication: same productId + same type + isRead=false -> skip
  Insert at index 0 (newest first, O(1) prepend)

─────────────────────────────────────────────────────────────────────────────
                    SERVER-SIDE (Cloud Functions)
─────────────────────────────────────────────────────────────────────────────

onStockChange (Firestore trigger)
  -> LOW_STOCK / OUT_OF_STOCK when currentStock field changes

checkExpirations (daily cron)
  -> EXPIRING_SOON for batches where expirationDate <= now + 30 days

detectDeadStock (weekly cron)
  -> DEAD_STOCK for products with zero saleRecords in last 30 days

─────────────────────────────────────────────────────────────────────────────
                    DISPLAY (NotificationsScreen + HomeScreen)
─────────────────────────────────────────────────────────────────────────────

NotificationsScreen: groups by AlertPriority
  high   -> CRITICAL section (red header)
  medium -> WARNING section  (amber header)
  low    -> INFO section     (grey header)

HomeScreen urgency badge:
  hasUrgentAction = criticalProducts.isNotEmpty || urgentAlerts.isNotEmpty
  -> AnimationController(duration: 2s).repeat(reverse: true)
  -> Tween<double>(begin: 0.97, end: 1.0) -> pulsing scale transform
```

**Rationale:** Alert generation is dual-sourced (client + server) to provide the best experience under all connectivity conditions. Client-side alerts give instant feedback even offline. Server-side alerts catch conditions the client cannot observe, such as expiration dates passing while the app is closed. The deduplication check (`!isRead` guard) prevents alert spam when stock levels fluctuate around the threshold.

---

### 3.7 Optimistic Update Pattern

```
User taps "Reabastecer" (quantity = 5) in RestockScreen
        |
        v
InventoryNotifier.restockProduct(productId, quantity: 5)
        |
        +-> Local update (always, immediate):
        |     products[idx] = product.copyWith(
        |       quantity: current + 5,
        |       lastUpdated: DateTime.now(),
        |     )
        |     state = AsyncData(s.copyWith(products: updated))
        |     _logAudit('RESTOCK', 'product', id, name, '+5 uds')
        |     -> UI updates instantly (0 ms network wait)
        |
        +-> Background API call (async Task):
              try: await _api.post(kInventoryMovements, {
                'productId': productId, 'type': 'RESTOCK', 'quantity': 5
              })
              debugPrint('[Inventory] restockProduct synced to backend')
              catch(e):
              debugPrint('[Inventory] restockProduct API failed, local change preserved: $e')
```

**Rationale:** The optimistic update pattern is applied to all write operations (`addProduct`, `updateProduct`, `deleteProduct`, `restockProduct`, `recordSale`, `markAlertAsRead`). Store owners operate under time pressure during peak hours and cannot afford a network round-trip before seeing their action reflected. If the sync fails, the local change is preserved and a labelled log is emitted — eventual consistency is sufficient for inventory operations.

---

### 3.8 Backend API Architecture

```
Flutter Client (ApiService)
  Bearer + X-Store-Id
        |  HTTPS
        v
Express.js (Cloud Functions — us-central1)
        |
        +- CORS middleware
        +- JSON parsing
        +- Auth middleware: admin.auth().verifyIdToken(token)
        +- Role guard: OWNER / MANAGER / EMPLOYEE
                |
                +-> /auth        login, register, logout, /me
                +-> /products    CRUD (soft delete: isDeleted flag)
                +-> /inventory   /movements, /adjust
                +-> /alerts      list, mark-read, mark-all-read
                +-> /analytics   /dashboard, /sales-trend, /stock-by-category
                +-> /analytics   /product-trend/:id     <- product trend (Luis)
                +-> /ai          /chat                  <- AI assistant (Luis)
                +-> /exports     PDF / CSV via Firebase Storage
                +-> /restock     /suggestions
                +-> /batches     expiration tracking
                +-> /pricing
                +-> /reservations
                +-> /cycle-count
                +-> /audit
                        |
                        v
                   Firestore
              /stores/{storeId}/products
              /stores/{storeId}/saleRecords
              /stores/{storeId}/stockMovements
              /stores/{storeId}/alerts
              /stores/{storeId}/batches
```

**Rationale:** The middleware chain follows the chain of responsibility pattern. Every request traverses CORS → JSON → auth → role check before reaching its route handler. The REST API provides a versioned contract that decouples the Flutter client from internal Firestore schema changes, and analytics endpoints are independently cacheable and rate-limited from operational write endpoints.

---

### 3.9 Design Patterns Summary

| Pattern | Implementation | Files | Rationale |
|---------|---------------|-------|-----------|
| **MVVM** | `AsyncNotifier<State>` + `ConsumerWidget` + `ref.watch()` | 7+ Notifiers + all Screens | Native Riverpod fit; reactive graph eliminates manual invalidation |
| **Repository** | `ApiService` abstracts HTTP; `PersistenceService` abstracts `SharedPreferences` | `api_service.dart`, `persistence_service.dart` | Decouples Notifiers from data sources; enables offline-first |
| **DTO** | `fromBackendJson()` / `toBackendJson()` on every model | `product.dart`, `user.dart`, `alert.dart`, `inventory_movement.dart` | Isolates domain model from backend schema changes |
| **Singleton** | `ApiService.shared`, `PersistenceService.shared` | Both service files | Consistent auth token and audit log state across the app |
| **Observer** | `ref.watch(inventoryProvider)` in `AnalyticsNotifier.build()` and `ContextNotifier.build()` | `analytics_provider.dart`, `context_provider.dart` | Analytics and context rebuild automatically on product changes |
| **Strategy** | `kIsWeb` routes to `ScanScreenMobile` (ML Kit) or `ScanScreenWeb` (keyboard) | `scan_screen.dart` | Same `OpenFoodFactsService.lookup()` logic on both platforms; no code duplication |
| **Offline-First** | `try` API → `catch` → `MockData` + `[FALLBACK]` log | All `_fetch*` methods in every Notifier | UI never shows empty data; failures are labelled and transparent |
| **Optimistic Update** | Local state updated before/regardless of API outcome | `inventory_provider.dart` all write methods | Perceived instant performance during peak store hours |
| **Chain of Responsibility** | Express middleware: CORS → Auth → Role → Handler | Firebase Cloud Functions backend | Layered request validation with single responsibility per middleware |
| **Facade** | `PersistenceService` wraps `SharedPreferences` behind typed methods | `persistence_service.dart` | Consumers never interact with raw `SharedPreferences`; format isolated |

---

### 3.10 Quality Attribute Tactics

| Quality Attribute | Tactic | Implementation |
|-------------------|--------|----------------|
| **Performance** | Frame throttling + parallel fetch | ML Kit <= 1 frame / 500 ms; `Future.wait([products, alerts, dashboard])` |
| **Reliability** | Offline-first + labelled fallback | Every fetcher: try API → catch → MockData + `[FALLBACK]` |
| **Security** | JWT + store scoping | `Authorization: Bearer <idToken>` + `X-Store-Id` on every request; backend `verifyIdToken()` |
| **Accuracy** | Pure computed properties | `profitMargin`, `stockStatus`, `isExpiringSoon` derived at runtime — never stored |
| **Scalability** | Riverpod fine-grained reactivity | Only widgets watching a changed provider rebuild |
| **Fault Tolerance** | Graceful degradation with audit trail | `[FALLBACK]` vs `[OK]` every fetch; `AuditEvent` local log; UI always renders |
| **Usability** | Alert prioritisation + deduplication | Grouped CRITICAL > WARNING > INFO; same-type guard prevents spam |
| **Modifiability** | Strict layering | View never instantiates a Service; new metric = Notifier property + `ref.watch` |
| **Portability** | Runtime platform detection | `kIsWeb` at runtime; same `pubspec.yaml` for Android/iOS/Web |
| **Testability** | Riverpod dependency injection | `ProviderScope(overrides: [...])` replaces any provider without Notifier changes |

---

## 4. Implemented Features (IF)

### Overview

This section documents all Sprint 2 features with precise implementation details, source files, and course-requirement traceability.

---

### A. Phone Sensor — Camera (Barcode Scanner)

**Course requirement:** Use a phone sensor to provide core application functionality.
**Author:** Brayan Estiven Salcedo

InventarIA uses the device camera for real-time barcode scanning through a platform-adaptive architecture that routes to two independent implementations sharing identical product-lookup logic.

#### Mobile — `ScanScreenMobile` (`scan_screen_mobile.dart`)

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

**Scan overlay:** `_ScanOverlayPainter` (`CustomPainter`) draws a 260×260 transparent cut-out over a semi-opaque black mask using `PathFillType.evenOdd`. Four `_CornerPainter` instances render the scanner-corner brackets in `AppColors.teaGreen` (`0xFFD6FFB7`). Torch toggle: `CameraController.setFlashMode(FlashMode.torch)`.

#### Web — `ScanScreenWeb` (`scan_screen_web.dart`)

`TextField` with `TextInputType.number` and `FocusNode` auto-requested on mount. USB and Bluetooth barcode readers that enumerate as HID keyboards send keystrokes directly to the focused field. Identical `OpenFoodFactsService.lookup()` and product-lookup path.

**Files:** `lib/screens/scan/scan_screen.dart` · `scan_screen_mobile.dart` · `scan_screen_web.dart`

---

### B. Type 2 Business Question — Restock Latency (BQ3)

**Course requirement:** Implement a feature that answers a Type 2 Business Question, displayed directly to users.
**Author:** Daniel Torres

*"For a user receiving a low-stock alert, how many days pass before they actually restock that specific product?"*

#### `InventoryMovement` model (`inventory_movement.dart`)

| Backend string | `InventoryMovementType` |
|----------------|------------------------|
| `SALE` | `.sale` |
| `RESTOCK` | `.restock` |
| `ADJUST` / `ADJUSTMENT` | `.adjust` |
| anything else | `.unknown` |

`fromBackendJson()` resolves timestamps via `ApiService.parseDate()` which handles `createdAt`, `timestamp`, and `date` field names across ISO String, int epoch, and `{_seconds, _nanoseconds}` Firestore map formats.

#### `RestockLatencyProvider` (`restock_latency_provider.dart`)

```dart
// Phase 1 — Historical cycles
for each LOW_STOCK / OUT_OF_STOCK alert:
  nextRestock = movements.firstWhere(
    m.type == RESTOCK && m.createdAt >= alert.createdAt
  )
  delta = nextRestock.createdAt - alert.createdAt  // inDays

lastCycleDays = delta of most recent alert-restock pair
averageDays   = mean of all valid deltas

// Phase 2 — Recommendation (always computed)
deficitRatio = (minStock - quantity) / minStock   // clamped 0..1
ratioDays    = round(7 - deficitRatio * 6)        // clamped 1..7

if SALE movements exist in last 14 days:
  daily         = totalSold(recent 14d) / 14.0
  velocityDays  = floor(quantity / daily)   // clamped 0..30
  recommendedDays = min(ratioDays, velocityDays)
else:
  recommendedDays = ratioDays

// Phase 3 — Time decay
elapsedHours = DateTime.now() - product.lastUpdated
if elapsedHours >= 12:
  reduction    = elapsedHours ~/ 12
  adjustedDays = max(0, days - reduction)
  // each 12-hour elapsed period removes 1 day from estimate
```

`AlertCardRestockDaysV2` parses the snapshot quantity from the alert message string via:

```dart
RegExp(r'tiene solo\s+(\d+)\s+uds\s+\(min:\s*(\d+)\)')
```

This freezes the estimate at send-time, decoupling the display from later product edits.

**Files:** `lib/providers/restock_latency_provider.dart` · `lib/models/inventory_movement.dart` · `lib/widgets/product_card_restock_days_v2.dart` · `lib/widgets/alert_card_restock_days_v2.dart`

---

### C. Context-Aware Service — Dynamic State Engine

**Course requirement:** Implement a context-aware service that adapts behaviour based on real-time data conditions.
**Author:** Brayan Estiven Salcedo

`ContextNotifier` is a `Notifier<ContextState>` that watches both `inventoryProvider` and `authProvider` synchronously in `build()`. Every product change, alert update, or auth state change triggers a full `ContextState` recomputation — no manual invalidation required.

**`HealthScore.compute()`:**

```dart
penalty  = (outOfStock / total) * 40        // dominant: stock-out events
         + (lowStock   / total) * 25        // early warning
         + (expiring   / total) * 20        // financial risk
         + (unreadAlerts / 10).clamp(0, 15) // attention debt
score    = (100 - penalty).clamp(0, 100).toInt()
```

**`_buildInsights()` — insight engine:**

| Priority | Trigger condition | Title | Action route |
|----------|------------------|-------|--------------|
| `urgent` | `criticalProducts.isNotEmpty` | Productos Agotados | `restock` |
| `warning` | `warningProducts.isNotEmpty` | Stock Bajo — names product with lowest `quantity` | `products` |
| `warning` | `expiringProducts.isNotEmpty` | Productos por Vencer — names `soonest.expirationDate` | `products` |
| `info` | `profitMargin < 10 && profitMargin > 0` | Oportunidad de Margen | `products` |
| `positive` | all clear + `all.isNotEmpty` | Inventario Saludable | — |

`_greeting()` produces: `'$timeGreet, $firstName'`

**`ContextState` fields:**

```dart
HealthScore healthScore
List<ContextualInsight> insights     // sorted by InsightPriority
String greetingMessage               // time-of-day greeting
String greetingSubtitle              // most urgent summary
List<Product> criticalProducts       // outOfStock && isActive
List<Product> warningProducts        // lowStock && isActive
List<Product> expiringProducts       // isExpiringSoon
List<InventoryAlert> urgentAlerts    // !isRead && priority == high
bool hasUrgentAction                 // criticalProducts || urgentAlerts
double stockHealthPercent            // (total - critical - warning) / total * 100
```

**`HomeScreen` rendering (`home_screen.dart`):**

- Context banner gradient: `[DeepSpaceBlue, #0A2547]` (healthy) → `[#1C1C2E, #2C1810]` with red `BoxDecoration.border` (critical)
- `HealthScore` ring: `CustomPainter.canvas.drawArc(rect, -pi/2, 2*pi * score/100, false, arcPaint)`
- Pulsing urgency badge: `AnimationController(duration: 2s).repeat(reverse: true)` · `Tween<double>(0.97, 1.0)` as `Transform.scale`
- Critical products: horizontal `ListView.builder` with "AGOTADO" chip
- Expiring timeline: `daysLeft <= 7 → Color(0xFFFF443A)` else `Color(0xFFFF9F0A)`

**Files:** `lib/providers/context_provider.dart` · `lib/screens/home/home_screen.dart` · `lib/screens/notifications/notifications_screen.dart`

---

### D. Smart Feature — Automated Analytics Engine

**Course requirement:** Implement a smart feature providing automated insights without user intervention.
**Author:** Brayan Estiven Salcedo

`AnalyticsNotifier` declares `ref.watch(inventoryProvider)` in `build()` — both stock-level and category charts recompute automatically whenever products change, requiring zero user interaction.

**`_buildStockLevelData(products)`:** iterates `products`, buckets each into a `_StockBucket(category.label)`, increments `inStock / lowStock / outOfStock` counter per bucket. Returns `List<StockLevelData>` — always available, never requires a network call.

**`_buildCategoryDistribution(products)`:** maps `counts[p.category.label] = (counts[p.category.label] ?? 0) + 1` for each product, then converts to `CategoryDistribution(category, count, percentage = count/total*100)` sorted descending by count.

**`_fetchSalesTrend(range)`:**

```dart
try {
  GET /analytics/sales-trend?period=range
  parse list (tries 'data', 'items', 'results', 'sales', 'trends', 'records')
  return List<SalesDataPoint>
} catch {
  debugPrint('[Analytics] FALLBACK — salesTrend empty, using MockData')
  return MockData.generateSalesData(days: range.days)
}
```

**`AnalyticsScreen` charts (`analytics_screen.dart`):**

| Chart | Config |
|-------|--------|
| `fl_chart LineChart` | Sales trend; Y-axis labels in millions (`${v}M`); bottom axis `date.dayMonth`; area gradient `DeepSpaceBlue → transparent` |
| `fl_chart BarChart` | 3 bars per category (green/amber/red); safe label: `cat.length > 4 ? cat.substring(0,4) : cat`; empty-state guard |
| `fl_chart PieChart` | 10-colour rotating palette; percentage labels on slices; `Wrap` legend below; `centerSpaceRadius: 40`; empty-state guard |

**Files:** `lib/providers/analytics_provider.dart` · `lib/screens/analytics/analytics_screen.dart` · `lib/models/analytics_data.dart`

---

### E. Product Trend Analysis

**Course requirement:** Smart feature — per-product trend indicator surfaced in the inventory list.
**Author:** Luis

Each product card in `ProductsScreen` and `ProductDetailScreen` displays a trend indicator (up, down, stable) computed from the last 30 days of stock movements via linear regression.

#### `ProductTrendData` model (`product_trend_data.dart`)

```dart
class ProductTrendData {
  final String productId;
  final List<TrendPoint> history;      // [{date, quantity, sales}]
  final double slopePerDay;            // linear slope (units/day)
  final TrendDirection direction;      // up / down / stable
  final double changePercent;          // % change last 30d vs prior 30d
  final bool isSignificant;            // |changePercent| > 10%
}
```

#### Cloud Function — `/analytics/product-trend/:productId`

```
GET /analytics/product-trend/:productId?days=30

1. Query stockMovements where productId == :id and createdAt >= now - days
2. Group by calendar day -> series { date, cumulativeQuantity, dailySales }
3. Compute simple linear regression (least squares) -> slopePerDay
4. Classify direction:
     slopePerDay >  0.5  -> TrendDirection.up
     slopePerDay < -0.5  -> TrendDirection.down
     else                -> TrendDirection.stable
5. changePercent = (sum(sales last 15d) - sum(sales first 15d)) / sum(sales first 15d) * 100
Response: ProductTrendData serialised as JSON
```

#### `TrendNotifier` (`trend_provider.dart`)

`FutureProvider.family<ProductTrendData, String>` keyed by `productId`. Results are cached with `ref.keepAlive()` for 15 minutes to avoid redundant calls within an active session.

#### `ProductTrendBadge` widget

```
direction == up     -> "↑ +X%" (Color 0xFF34C759)
direction == down   -> "↓ -X%" (Color 0xFFFF443A)
direction == stable -> "→ stable" (Color 0xFF8E8E93)
isSignificant == true -> badge border pulses (AnimationController 1.5s)
```

The badge is rendered lazily on the existing `ProductCard` via an optional `trendData: ProductTrendData?` parameter. Loading state shows a 40×20 px skeleton. The card's structure is not modified.

**Files:** `lib/providers/trend_provider.dart` · `lib/models/product_trend_data.dart` · `lib/widgets/product_trend_badge.dart` · `lib/screens/products/products_screen.dart`

---

### F. AI Assistant

**Course requirement:** Smart feature — conversational assistant for inventory queries.
**Author:** Luis

A conversational AI assistant accessible from the main navigation bar. It receives a snapshot of the user's current inventory context and can answer questions about stock management, interpret trends, suggest actions, and resolve operational queries.

#### Architecture

```
AIAssistantScreen
        |
        v
AIAssistantNotifier
  ref.watch(inventoryProvider)
  ref.watch(contextProvider)
  -> builds inventory context string on each session
        |
        v
LLMService.sendMessage(messages: history, systemPrompt: inventoryContext)
  POST /ai/chat { messages, context }
        |
        v
Cloud Function /ai/chat
  Receives conversation history + inventory context
  Calls configured LLM provider
  Response: { reply: String, suggestedActions: List<SuggestedAction>? }
        |
        v
AIAssistantNotifier updates AIConversationState
        |
        v
AIAssistantScreen renders response bubble + optional action chips
```

#### `AIConversationMessage` model

```dart
class AIConversationMessage {
  final String id;
  final AIMessageRole role;            // user / assistant / system
  final String content;
  final DateTime timestamp;
  final List<SuggestedAction>? suggestedActions;
  final bool isLoading;                // shows animated thinking bubble
}
```

#### Inventory context construction

```dart
String _buildInventoryContext(InventoryState inv, ContextState ctx) {
  return '''
Eres un asistente de gestion de inventario para la tienda del usuario.
Estado actual:
- Productos activos: ${inv.products.length}
- Productos agotados: ${ctx.criticalProducts.length}
- Stock bajo: ${ctx.warningProducts.length}
- Por vencer (<= 30 dias): ${ctx.expiringProducts.length}
- Health Score: ${ctx.healthScore.score}/100
- Alertas sin leer: ${ctx.urgentAlerts.length}
Responde siempre en espanol. Se conciso y orientado a la accion.
''';
}
```

#### `AIAssistantScreen` (`ai_assistant_screen.dart`)

- `ListView.builder` conversation history with auto-scroll to latest message.
- Distinct bubbles: user (right-aligned, `AppColors.teaGreen` at 15% opacity) vs assistant (left-aligned, `surface2`).
- Thinking bubble: three animated dots via `AnimationController` while `isLoading == true`.
- Suggested action chips rendered below assistant responses; tapping a chip dispatches the action to `InventoryNotifier` or navigates to the relevant screen.
- Clear history button in app bar with confirmation dialog. Session does not persist across app restarts.

**Files:** `lib/providers/ai_assistant_provider.dart` · `lib/models/ai_conversation_message.dart` · `lib/screens/ai_assistant/ai_assistant_screen.dart` · `lib/services/llm_service.dart`

---

### G. Authentication — Login & Session Persistence

**Course requirement:** Implement user authentication with session persistence.
**Author:** Daniel Torres

`AuthNotifier.build()` checks `_fbAuth.currentUser` on startup. If Firebase has an active session, calls `fbUser.getIdToken()` to obtain a fresh JWT, restores `storeId` from `SharedPreferences` (`inventaria_store_id` key), and calls `ApiService.setAuth(idToken, storeId, uid)` — no re-login prompt.

**Firebase error mapping (`_mapFirebaseError`):**

| Firebase code | Displayed message |
|---------------|-------------------|
| `user-not-found` | No existe una cuenta con este correo. |
| `wrong-password` · `invalid-credential` · `INVALID_LOGIN_CREDENTIALS` | Correo o contrasena incorrectos. |
| `too-many-requests` | Demasiados intentos. Espera unos minutos. |
| `operation-not-allowed` | Metodo de login no habilitado en Firebase Console. |
| `network-request-failed` | Error de conexion. Verifica tu internet. |

**`LoginScreen` (`login_screen.dart`):**

- Email field: `TextInputType.emailAddress`, `autocorrect: false`, `TextCapitalization.none`
- Password field: obscured with `Icons.visibility_rounded` toggle
- Error banner: red `BoxDecoration.border` container with `Icons.error_rounded`
- Loading indicator: `SizedBox(20×20)` `CircularProgressIndicator(strokeWidth: 2)` inside the `ElevatedButton` while `isLoggingIn`
- Password reset: `sendPasswordReset()` → `_fbAuth.sendPasswordResetEmail(email)` — real Firebase email dispatch
- Link to `SignUpScreen`

`logout()`: `POST /auth/logout` (best-effort) → `_fbAuth.signOut()` → `SharedPreferences.clear()` → `state = AsyncData(AuthState.initial())`.

**Files:** `lib/providers/auth_provider.dart` · `lib/screens/auth/login_screen.dart`

---

### H. Registration — Create Account

**Course requirement:** Full user and store registration connected to the backend.
**Author:** Brayan Estiven Salcedo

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

Step 2:  FirebaseAuth.signInWithEmailAndPassword(email, password) -> fbUser

Step 3:  fbUser.getIdToken() -> Firebase ID Token (JWT)

Step 4:  ApiService.setAuth(idToken, storeId, uid)
         -> full session active
```

**`SignUpScreen` fields and validation (`signup_screen.dart`):**

| Field | Required | Backend Key | Inline Validation |
|-------|----------|-------------|-------------------|
| Nombre completo | Yes | `name` | Non-empty |
| Correo electronico | Yes | `email` | Contains `@` |
| Contrasena | Yes | `password` | `length >= 8` — red caption on fail |
| Confirmar contrasena | Yes | local only | `== password` — red caption on fail |
| Nombre de la tienda | Yes | `storeName` | Non-empty |
| Direccion de la tienda | Optional | `storeAddress` | None |
| Telefono de la tienda | Optional | `storePhone` | `TextInputType.phone` |

`ref.listen(authProvider, (prev, next) { if next.isAuthenticated → Navigator.pop })` navigates automatically to `HomeScreen` on successful registration.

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

### I. Settings Screen

**Course requirement:** User profile and store configuration accessible from the main navigation.
**Author:** Brayan Estiven Salcedo

**`SettingsScreen` (`settings_screen.dart`):**

Providers watched: `authProvider`, `storeProvider`, `settingsProvider`.

**Profile section:** displays user name, email, and role. Inline editing of display name synced via `PATCH /auth/me`.

**Store section:** name, address, phone — all editable. Changes are applied optimistically and synced in background with `PATCH /stores/{storeId}`. A `[FALLBACK]` log is emitted on failure; the local change is preserved.

**Notifications section:** three toggles persisted in `PersistenceService`:
- Low-stock alert notifications
- Expiry alert notifications
- Daily summary push notification

**Export section:** "Exportar PDF" and "Exportar CSV" buttons call `POST /exports` and open the download URL returned by Firebase Storage.

**Account section:** "Cerrar sesion" button presents an `AlertDialog` confirmation before calling `AuthNotifier.logout()`, which clears the Firebase session, removes `SharedPreferences` tokens, and resets `AuthState` to initial.

**Files:** `lib/screens/settings/settings_screen.dart` · `lib/providers/settings_provider.dart`

---

### J. Full Backend Integration

**Course requirement:** Connect all features to a real production backend.
**Author:** Brayan Estiven Salcedo

**`ApiService` (`api_service.dart`) — the HTTP singleton:**

```dart
Future<dynamic> get(String path, {Map<String, String>? query}) async {
  final uri = _buildUri(path, query);
  debugPrint('[API] GET $uri');
  final res = await http.get(uri, headers: _headers)
      .timeout(const Duration(seconds: 15));
  return _handle(res);
}
```

`_extractList(dynamic data)` tries keys in order: `data`, `products`, `alerts`, `items`, `results`, `records`.

`ApiService.parseDate(dynamic val)` resolves three timestamp formats:

```dart
if (val is String) -> DateTime.tryParse(val)
if (val is int)    -> DateTime.fromMillisecondsSinceEpoch(val)
if (val is Map)    -> val['_seconds'] * 1000 -> fromMillisecondsSinceEpoch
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
| `/analytics/product-trend/:id` | GET | `TrendNotifier` | Per-product trend (Luis) |
| `/inventory/movements` | GET | `RestockLatencyProvider` | BQ3 movement history |
| `/inventory/movements` | POST | `InventoryNotifier` | Record sale / restock |
| `/ai/chat` | POST | `AIAssistantNotifier` | AI assistant (Luis) |
| `/exports` | POST | `AnalyticsNotifier` | PDF / CSV export |

**Files:** `lib/services/api_service.dart` · `lib/providers/inventory_provider.dart` · `lib/providers/analytics_provider.dart` · `lib/core/constants/api_constants.dart`

---

### 4.1 Feature Coverage Matrix

| Course Requirement | Feature | Author | Status |
|--------------------|---------|--------|--------|
| Phone sensor | Camera scanner: ML Kit, 7 symbologies, 500 ms throttle, lifecycle management, scan overlay | Brayan | Done |
| Type 2 BQ | Restock latency: alert-to-restock days, 14-day velocity, time decay, regex snapshot | Daniel | Done |
| Context-aware service | HealthScore (weighted penalty 0–100), ContextualInsight engine, dynamic greeting, pulsing badge | Brayan | Done |
| Smart feature | Auto analytics: salesTrend, profitMargin, stock×category, category distribution, reactive | Brayan | Done |
| Product trend | Per-product trend badge: linear regression, up/down/stable, lazy loading, 15 min cache | Luis | Done |
| AI assistant | Conversational chat with inventory context, suggested action chips, thinking animation | Luis | Done |
| Authentication | Firebase Auth + JWT + X-Store-Id + session restore + error mapping + password reset | Daniel | Done |
| Registration | 7-field form + backend POST + inline validation + auto-login on success | Brayan | Done |
| Settings screen | Profile, store data, notification toggles, export, logout with confirmation | Brayan | Done |
| Backend integration | ApiService: parallel fetch, fallback chain, `_extractList`, `parseDate`, 15s/8s timeouts | Brayan | Done |
| Data visualisation | fl_chart: LineChart + BarChart (safe truncation) + PieChart (10-colour) + empty-state guards | Brayan | Done |
| Alert system | Dual-sourced (client + server), dedup, 3 client-side types, priority grouping, urgency badge | Brayan | Done |

---

### 4.2 Implementation Notes

**MockData is explicitly labelled.** Every fallback path emits `[FALLBACK]`; every successful backend sync emits `[OK]`. The terminal log is the runtime audit trail distinguishing real data from fallback data.

**BQ3 widgets are additive.** `ProductCardRestockDaysV2` and `AlertCardRestockDaysV2` do not modify existing `ProductCard` or `AlertCard` to prevent regressions. They can be swapped in per screen incrementally.

**`profitMargin` is never stored.** It is a pure computed property on `Product` derived from `salePrice` and `costPrice` at read time, guaranteeing it reflects the latest price data without any synchronisation logic.

**The Firebase ID Token — not the UID — is persisted.** `SharedPreferences` stores the JWT so that `ApiService` can inject it immediately on session restore without waiting for `getIdToken()` to resolve. The token is refreshed silently if expired.

**Luis's features are additive by design.** `ProductTrendBadge` is injected as an optional parameter on the existing `ProductCard` — no structural changes to the card. `AIAssistantScreen` is a standalone tab in `MainTabView` with its own isolated provider tree, carrying no coupling to any existing Notifier beyond read-only observation of `inventoryProvider` and `contextProvider`.

**`stockHealthPercent`** is surfaced by `ContextState` as `(total - critical - warning) / total * 100`, providing a complementary metric to `HealthScore` that measures the proportion of products with fully healthy stock.
