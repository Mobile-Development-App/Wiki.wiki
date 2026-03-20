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

The pipeline has seven stages that flow strictly left-to-right: Firestore collections are queried by Cloud Functions endpoints, consumed by `ApiService` over HTTPS with JWT + store-scoped headers, deserialized into typed domain models via `fromBackendJson()`, held and derived by three Riverpod notifiers, and finally rendered by reactive Flutter screens. Two data paths — `stock-by-category` and `category-distribution` — bypass the network entirely and are computed locally from the cached product list, guaranteeing those charts are always available regardless of connectivity.

### 2.1 End-to-End Pipeline Diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef data     fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef endpoint fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef network  fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px
    classDef model    fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px
    classDef notifier fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef state    fill:#993C1D,stroke:#712B13,color:#fff,stroke-width:2px
    classDef ui       fill:#3B6D11,stroke:#27500A,color:#fff,stroke-width:2px
    classDef cache    fill:#5F5E5A,stroke:#444441,color:#fff,stroke-width:2px
    classDef local    fill:#3C3489,stroke:#26215C,color:#fff,stroke-width:2px

    subgraph DATA["1 · Data Sources (Firestore — /stores/{storeId}/)"]
        direction LR
        P[products] ~~~ A[alerts] ~~~ M[movements] ~~~ D[dashboard] ~~~ ST[sales-trend] ~~~ SC["stock-by-cat ⚠️ local"] ~~~ CD["cat-dist ⚠️ local"]
    end

    subgraph ENDPOINTS["2 · REST Endpoints (Cloud Functions us-central1)"]
        direction LR
        E1["GET /products"] ~~~ E2["GET /alerts"] ~~~ E3["GET /analytics/dashboard"] ~~~ E4["GET /analytics/sales-trend\n?period={7d|30d|90d|1a}"] ~~~ E5["GET /inventory/movements"] ~~~ E6["GET /restock/suggestions"] ~~~ E7["POST /exports"]
    end

    subgraph NET["3 · Network Layer (ApiService singleton)"]
        direction LR
        AS["HTTP GET/POST/PATCH/DELETE\n15s timeout · ApiException"] ~~~ JWT["Authorization: Bearer idToken\nX-Store-Id: storeId\nContent-Type: application/json"]
    end

    subgraph MODELS["4 · Domain Models — fromBackendJson()"]
        direction LR
        MP["Product\nstockStatus · profitMargin"] ~~~ MA["InventoryAlert\ntype · priority"] ~~~ MS["SalesDataPoint\ndate · sales · orders"] ~~~ MK["DashboardStats\nKPI snapshot"] ~~~ ML["StockLevelData\nin/low/out"] ~~~ MC["CategoryDistribution\ncount · %"]
    end

    subgraph NOTIFIERS["5 · Riverpod Notifiers (AsyncNotifier / Notifier)"]
        direction LR
        INV["InventoryNotifier\nproducts · alerts · CRUD\ndashboardStats · MockData fallback"] ~~~ ANA["AnalyticsNotifier\nsalesData · salesTrend%\nstockLevels local · MockData fallback"] ~~~ CTX["ContextNotifier\nHealthScore 0–100\ninsights · greeting\nwatches inventoryProvider"]
        CACHE[("SharedPrefs\ntoken · audit log")]
    end

    subgraph STATE["6 · Derived State"]
        direction LR
        TS["totalSales · avg · orders"] ~~~ TR["salesTrend %\nhalf-period diff"] ~~~ SV["stockValue · costValue\nprofitMargin"] ~~~ HS["HealthScore 0–100\nweighted penalty"] ~~~ IN["insights\nurgent/warning/info/positive"] ~~~ DK["dashboardStats\ntotalProducts · lowStock · outOfStock"]
    end

    subgraph UI["7 · Flutter Screens (ConsumerWidget)"]
        direction LR
        HOME["HomeScreen\nHealthScore · insights · KPIs"] ~~~ ANALYTICS["AnalyticsScreen\nLineChart · BarChart · PieChart"] ~~~ PRODUCTS["ProductsScreen\nlist · filter · CRUD"] ~~~ RESTOCK["RestockScreen\nsuggestions · expiring"] ~~~ NOTIF["NotificationsScreen\nalerts · mark-read"] ~~~ SETTINGS["SettingsScreen\nprofile · export · logout"] ~~~ SCAN["ScanScreen\nML Kit / HID keyboard"]
    end

    DATA      --> ENDPOINTS
    ENDPOINTS --> NET
    NET       --> MODELS
    MODELS    --> NOTIFIERS
    CACHE     --> NOTIFIERS
    NOTIFIERS --> STATE
    STATE     --> UI

    class P,A,M,D,ST data
    class SC,CD local
    class E1,E2,E3,E4,E5,E6,E7 endpoint
    class AS,JWT network
    class MP,MA,MS,MK,ML,MC model
    class INV,ANA,CTX notifier
    class CACHE cache
    class TS,TR,SV,HS,IN,DK state
    class HOME,ANALYTICS,PRODUCTS,RESTOCK,NOTIF,SETTINGS,SCAN ui
```

> **⚠️ Local-only note:** `/analytics/stock-by-category` and `/analytics/category-distribution` exist in `api_constants.dart` but currently return `404` from the backend. Both datasets are therefore computed entirely client-side inside `AnalyticsNotifier._buildStockLevelData(products)` and `_buildCategoryDistribution(products)` by iterating the locally-cached product list. This means stock-level and category charts are always available regardless of connectivity, at the cost of backend-level cross-store aggregation.

---

### 2.2 Stage Descriptions

#### Stage 1 — Data Sources (Firestore)

All data is stored in collections scoped to `/stores/{storeId}/`, enforcing multi-tenant isolation at the database level. Every Firestore query on the backend is filtered by the `storeId` extracted from the `X-Store-Id` request header, which is injected by `ApiService` on every authenticated call.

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

All endpoints are hosted at `https://us-central1-inventaria-app-ae5ce.cloudfunctions.net/api`. The `/analytics/dashboard` and `/analytics/sales-trend` endpoints are the two that are reliably consumed by the Flutter client. The stock-by-category and category-distribution endpoints are declared but currently non-functional, hence the client-side fallback described above.

| Endpoint | Computation | Output |
|----------|-------------|--------|
| `GET /analytics/dashboard` | `COUNT(products)`, `COUNT(currentStock <= minStock)`, `SUM(currentStock × costPrice)`, `COUNT(expiringSoon)` | `DashboardStats` |
| `GET /analytics/sales-trend?period=<7d\|30d\|90d\|1a>` | Group `saleRecords` by calendar day, `SUM(totalAmount)`, `COUNT(*)` | `[SalesDataPoint]` |
| `GET /analytics/stock-by-category` | Group `products` by `categoryId`, count by `StockStatus` — **404 currently** | `[StockLevelData]` |
| `GET /analytics/product-trend/:id` | Linear regression on `stockMovements` last 30 days; compute slope and direction | `ProductTrendData` |
| `GET /inventory/movements?productId=<id>` | Filter `stockMovements` for product, sort by `createdAt` | `[InventoryMovement]` ← BQ3 |
| `POST /exports` | Build structured PDF/CSV, upload to Firebase Storage | Download URL |

---

#### Stage 3 — REST API Layer

```
Base URL: https://us-central1-inventaria-app-ae5ce.cloudfunctions.net/api

GET  /products
GET  /alerts
GET  /analytics/dashboard
GET  /analytics/sales-trend?period={7d|30d|90d|1a}
GET  /analytics/product-trend/:productId        ← per-product trend (Luis)
GET  /inventory/movements?productId={id}        ← BQ3 restock latency
GET  /restock/suggestions
POST /inventory/movements                       ← record SALE / RESTOCK
POST /ai/chat { messages, context }             ← AI assistant (Luis)
POST /exports { format, dateRange }
PATCH /products/{id}
DELETE /products/{id}
```

---

#### Stage 4 — Flutter Network Layer (`ApiService`)

`ApiService` is a singleton (`ApiService.shared`) implemented in `lib/services/api_service.dart`. It wraps the `http` package with a uniform interface, injects authentication headers on every call, and handles JSON decoding and error mapping centrally via `ApiException`.

| Verb | Timeout | Log emitted |
|------|---------|-------------|
| GET | 15 s | `[API] GET <uri>` → `[API] <status> <uri>` |
| POST | 15 s | `[API] POST <uri>` |
| PATCH | 15 s | `[API] PATCH <uri>` |
| DELETE | 15 s | `[API] DELETE <uri>` |
| `getExternal()` | 8 s | `[API] GET (external) <url>` — no auth headers |

Every authenticated call injects three headers:

```
Authorization: Bearer <Firebase ID Token>
X-Store-Id:    <storeId>
Content-Type:  application/json
```

`ApiService.parseDate(dynamic val)` resolves three timestamp formats emitted by Firestore and the backend:

```dart
if (val is String) -> DateTime.tryParse(val)
if (val is int)    -> DateTime.fromMillisecondsSinceEpoch(val)
if (val is Map)    -> val['_seconds'] * 1000 -> fromMillisecondsSinceEpoch
```

---

#### Stage 5 — DTO Mapping (`Product.fromBackendJson`)

The backend schema uses different field names and types from the domain model. `fromBackendJson()` performs all transformations at the boundary, keeping the rest of the codebase free of backend-specific knowledge.

| Backend Field | Domain Field | Transformation |
|---------------|-------------|----------------|
| `sellingPrice: Double` | `salePrice: double` | Renamed |
| `currentStock: Int` | `quantity: int` | Renamed |
| `isDeleted: Bool?` | `isActive: bool` | Inverted: `!(isDeleted ?? false)` |
| `imageUrl: String?` | `imageURL: String?` | Case normalised |
| `categoryId: String?` | `category: ProductCategory` | `ProductCategory.fromCategoryId()` — keyword matching with fallback to `other` |
| `createdAt / timestamp / date` | `lastUpdated: DateTime` | `ApiService.parseDate()` — handles ISO String, int epoch ms, and Firestore `{_seconds, _nanoseconds}` map |

`_extractList(dynamic data)` in each notifier attempts the following keys in order before returning an empty list: `data`, `products`, `alerts`, `items`, `results`, `records` — accommodating variability in the backend envelope format.

---

#### Stage 6 — Notifiers + Fallback Strategy

`InventoryNotifier._loadAll()` fires three requests in parallel using `Future.wait`, minimising initial load time:

```dart
Future.wait([
  _fetchProducts(),    // GET /products
  _fetchAlerts(),      // GET /alerts
  _fetchDashboard(),   // GET /analytics/dashboard
])
```

Every fetcher follows the same **API-first, MockData fallback** pattern:

```dart
_fetchProducts() {
  try {
    final data = await _api.get(kProducts);
    return _extractList(data)
        .map((j) => Product.fromBackendJson(j as Map<String, dynamic>))
        .toList();
  } catch (e) {
    debugPrint('[Inventory] FALLBACK — fetchProducts failed: $e');
    return MockData.products;
  }
}
```

`PersistenceService` appends `AuditEvent` records locally on every write (`addProduct`, `updateProduct`, `restockProduct`, `recordSale`, `deleteProduct`) — providing an audit trail and optimistic-update history even when Firestore is unreachable.

---

#### Stage 7 — Notifier Computed Properties

**`AnalyticsState`** (computed from `salesData: List<SalesDataPoint>`):

| Property | Formula | Dart implementation |
|----------|---------|---------------------|
| `totalSales` | `Σ p.sales` | `salesData.fold(0.0, (s, p) => s + p.sales)` |
| `averageDailySales` | `totalSales / n` | `salesData.isEmpty ? 0.0 : totalSales / salesData.length` |
| `salesTrend` | `(Σ secondHalf − Σ firstHalf) / Σ firstHalf × 100` | `mid = salesData.length ~/ 2` |
| `totalOrders` | `Σ p.orders` | `salesData.fold(0, (s, p) => s + p.orders)` |

**`HealthScore.compute()`** — weighted penalty model in `lib/providers/context_provider.dart`:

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
| >= 20 | Crítico | `0xFFFF453A` |
| < 20 | Alerta Máxima | `0xFFFF2D55` |

**`Product`** — pure computed properties (no storage, no API call), defined in `lib/models/product.dart`:

| Property | Formula |
|----------|---------|
| `profitMargin` | `costPrice > 0 ? (salePrice − costPrice) / costPrice × 100 : 0` |
| `stockValue` | `salePrice × quantity` |
| `costValue` | `costPrice × quantity` |
| `stockStatus` | `quantity <= 0 → outOfStock · quantity <= minStock → lowStock · else → inStock` |
| `isExpiringSoon` | `expirationDate != null && remaining.inDays > 0 && remaining.inDays <= 30` |

---

#### Stage 8 — Flutter Screens

| Screen | Provider(s) Watched | Visualisation |
|--------|---------------------|---------------|
| `HomeScreen` | `contextProvider`, `inventoryProvider` | `HealthScore` ring (`CustomPainter` arc), context banner, sorted insight cards, expiring timeline, stats grid (4 `StatCard` widgets) |
| `AnalyticsScreen` | `inventoryProvider` | `fl_chart` `LineChart` (sales trend computed locally), `BarChart` (stock by category, local), `PieChart` (category distribution, local — 10-colour palette) |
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

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef start    fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef local    fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef remote   fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef fallback fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px
    classDef output   fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px

    OPEN["User opens AnalyticsScreen"]
    BUILD["analyticsProvider.build()\nref.watch(inventoryProvider)\n← reactive: auto-rebuilds on every product change"]

    subgraph LOCAL["Always available — computed from local product cache"]
        direction LR
        LOCAL_STOCK["_buildStockLevelData(products)\ngroup by category.label\ncount inStock / lowStock / outOfStock"] ~~~ LOCAL_CAT["_buildCategoryDistribution(products)\ncount per category.label\npercentage = count / total × 100\nsorted desc by count"]
    end

    FETCH["_fetchSalesTrend(range)\nGET /analytics/sales-trend?period=range"]
    DEC{"API response?"}
    OK["200 OK\nparse SalesDataPoint list\ntries keys: data/items/results/sales/trends/records"]
    FAIL["failure / empty list\ndebugPrint('[Analytics] FALLBACK')"]
    MOCK["MockData.generateSalesData(days: range.days)"]
    STATE["AnalyticsState built\nsalesData · stockLevelData · categoryDistribution"]

    subgraph CHARTS["fl_chart renders"]
        direction LR
        CH1["LineChart\nsales trend · Y-axis in M"] ~~~ CH2["BarChart\nstock by category\n3 bars: green/amber/red"] ~~~ CH3["PieChart\ncategory distribution\n10-colour palette · centerSpaceRadius 40"]
    end

    OPEN --> BUILD
    BUILD --> LOCAL
    BUILD --> FETCH
    FETCH --> DEC
    DEC -->|"success"| OK --> STATE
    DEC -->|"failure"| FAIL --> MOCK --> STATE
    LOCAL --> STATE
    STATE --> CHARTS

    class OPEN,BUILD start
    class LOCAL_STOCK,LOCAL_CAT local
    class FETCH,OK remote
    class FAIL,MOCK fallback
    class STATE,CH1,CH2,CH3 output
```

Stock-level and category-distribution charts are computed entirely from the locally-cached product list, ensuring they are always renderable regardless of connectivity. Only the sales-trend chart requires a backend call, and it degrades gracefully to `MockData.generateSalesData()` with a labelled `[FALLBACK]` terminal log.

---

### 2.4 BQ-to-Data-Source Mapping

| Business Question | Primary Collections | Secondary |
|-------------------|---------------------|-----------|
| BQ1 — API latency | `debugPrint` telemetry (`[API]` logs) | — |
| BQ2 — Crash screens | `[FALLBACK]` logs from notifier catch blocks | — |
| BQ3 — Restock delay | `alerts`, `stockMovements` | `products` |
| BQ4 — Expiry actions | `alerts`, `saleRecords` | `batches` |
| BQ5 — Peak screens | `AuditEvent` tab-navigation entries | `alerts` |
| BQ6 — Manual corrections | `stockMovements` (ADJUST) | `AuditEvent` local |
| BQ7 — Scan vs manual | `products` (`barcode` field non-empty) | `stockMovements` |
| BQ8 — Feature usage | `AuditEvent` tab-navigation entries | — |
| BQ9 — Stockout reduction | `alerts` (OUT_OF_STOCK) | `stockMovements` (RESTOCK) |
| BQ10 — Pain points | `AuditEvent` local | `[FALLBACK]` logs |
| BQ11 — Supplier trends | `products` (aggregated by `category.label`) | — |
| BQ12 — Restock velocity | `stockMovements` (RESTOCK) | `products` |
| BQ13 — Workflow dropout | `AuditEvent` funnel timestamps | `stockMovements` |
| BQ14 — Auto-corrections | `stockMovements` (ADJUST frequency) | `AuditEvent` |

---

## 3. Architectural Design (AD)

### Overview

InventarIA adopts a **layered MVVM architecture** with strict unidirectional dependency flow. The Flutter client uses **MVVM + Repository + DTO** patterns implemented through Riverpod `AsyncNotifier`, while the backend is built on **Firebase Cloud Functions** exposing a RESTful Express.js API over Cloud Firestore.

---

### 3.1 System Context Diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TB
    classDef actor    fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef flutter  fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef firebase fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef external fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px

    OWNER["Store Owner / Employee"]

    subgraph APP["Flutter Application"]
        direction LR
        VIEWS["Views\n(Screens + Widgets)\nConsumerWidget"]
        NOTIFIERS_B["Notifiers\n(AsyncNotifier / Notifier)\nstate = AsyncData(fn(current))"]
        INFRA["Infrastructure\nApiService · PersistenceService"]
        VIEWS -->|"ref.watch(provider)"| NOTIFIERS_B
        NOTIFIERS_B -->|"AsyncData / AsyncLoading / AsyncError"| VIEWS
        NOTIFIERS_B --> INFRA
    end

    subgraph FIREBASE["Firebase Platform"]
        direction LR
        AUTH_F["Firebase Auth\nJWT issuance · refresh"] ~~~ CF["Cloud Functions\nExpress.js · us-central1"] ~~~ FS["Cloud Firestore\n/stores/{storeId}/"] ~~~ STORAGE["Firebase Storage\nPDF / CSV exports"]
    end

    subgraph EXTERNAL["External Services"]
        direction LR
        OFF["Open Food Facts API\nbarcode → product_name, brands, image"] ~~~ MLKIT["google_mlkit_barcode_scanning\non-device · 7 symbologies"] ~~~ LLM["LLM API\nAI Assistant — Luis"]
    end

    OWNER -->|"tap / input"| VIEWS
    INFRA -->|"HTTPS · Bearer JWT · X-Store-Id"| FIREBASE
    INFRA -.->|"getExternal() · 8s · no auth"| OFF
    INFRA -.->|"on-device ML · no network"| MLKIT
    INFRA -.->|"POST /ai/chat"| LLM

    class OWNER actor
    class VIEWS,NOTIFIERS_B,INFRA flutter
    class AUTH_F,CF,FS,STORAGE firebase
    class OFF,MLKIT,LLM external
```

**Rationale:** Firebase was selected as the unified backend platform for three reasons: (1) Firebase Auth provides production-grade JWT issuance and silent token refresh with zero custom implementation; (2) Cloud Firestore's document model maps naturally to the store-scoped multi-tenant data structure (`/stores/{storeId}/`); (3) Cloud Functions auto-scale with demand, eliminating DevOps overhead for the team. The trade-off of vendor lock-in is acceptable for the project scope and timeline.

---

### 3.2 Layered Architecture Diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TB
    classDef presentation fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef business     fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef model        fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px
    classDef infra        fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef backend      fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px

    subgraph PRES["Presentation Layer — ConsumerWidget · ref.watch(provider)"]
        direction LR
        S1["LoginScreen"] ~~~ S2["SignUpScreen"] ~~~ S3["HomeScreen"] ~~~ S4["ProductsScreen"] ~~~ S5["ScanScreen"] ~~~ S6["RestockScreen"] ~~~ S7["AnalyticsScreen"] ~~~ S8["NotificationsScreen"] ~~~ S9["SettingsScreen"] ~~~ S10["AIAssistantScreen"]
    end

    subgraph BIZ["Business Logic Layer — AsyncNotifier · state = AsyncData(fn(current))"]
        direction LR
        N1["AuthNotifier"] ~~~ N2["InventoryNotifier"] ~~~ N3["AnalyticsNotifier"] ~~~ N4["ContextNotifier"] ~~~ N5["StoreNotifier"] ~~~ N6["RestockLatencyProvider"] ~~~ N7["SettingsNotifier"] ~~~ N8["AIAssistantNotifier"] ~~~ N9["TrendNotifier"]
    end

    subgraph MOD["Model Layer — lib/models/ · fromBackendJson() · toBackendJson()"]
        direction LR
        M1["Product · User · InventoryAlert"] ~~~ M2["InventoryMovement · AnalyticsData"] ~~~ M3["AuditEvent · DashboardStats"] ~~~ M4["ProductTrendData · AIConversationMessage"]
    end

    subgraph INFRA_L["Infrastructure Layer"]
        direction LR
        I1["ApiService\nBearer JWT · 15s/8s timeout\nsingleton"] ~~~ I2["PersistenceService\nSharedPrefs · AuditEvent log\nsingleton"] ~~~ I3["OpenFoodFactsService\ngetExternal() · no auth"] ~~~ I4["LLMService\nPOST /ai/chat"]
    end

    subgraph BACK["Firebase Platform"]
        direction LR
        B1["Firebase Auth"] ~~~ B2["Cloud Functions (Express)"] ~~~ B3["Cloud Firestore"] ~~~ B4["Firebase Storage"]
    end

    PRES    -->|"ref.watch / ref.read.notifier.action()"| BIZ
    BIZ     -->|"fromBackendJson · toBackendJson"| MOD
    BIZ     --> INFRA_L
    INFRA_L -->|"HTTPS + JWT"| BACK

    class S1,S2,S3,S4,S5,S6,S7,S8,S9,S10 presentation
    class N1,N2,N3,N4,N5,N6,N7,N8,N9 business
    class M1,M2,M3,M4 model
    class I1,I2,I3,I4 infra
    class B1,B2,B3,B4 backend
```

**Rationale:** The four-layer architecture enforces **unidirectional dependency flow** — no layer may skip a level. A View never calls `ApiService` directly. This constraint prevents spaghetti dependencies and ensures that replacing `ApiService` with a test double requires changes only in the Infrastructure layer, with no modifications to any Notifier or Screen.

---

### 3.3 MVVM Pattern

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TB
    classDef view      fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef viewmodel fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef modelc    fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px

    subgraph VIEW["View — HomeScreen (ConsumerStatefulWidget)"]
        direction LR
        V1["ref.watch(contextProvider)\n→ rebuilds on ContextState change"] ~~~ V2["ref.watch(inventoryProvider)\n→ rebuilds on InventoryState change"] ~~~ V3["ref.read(inventoryProvider.notifier)\n.addProduct(p) — action dispatch"]
    end

    subgraph VM["ViewModel — InventoryNotifier (AsyncNotifier<InventoryState>)"]
        direction LR
        VM1["build()\nFuture.wait([fetchProducts,\nfetchAlerts, fetchDashboard])"] ~~~ VM2["addProduct(p)\ntry POST /products\ncatch → fallback → _update(fn)"] ~~~ VM3["restockNeeded\nproducts.where(qty ≤ minStock)\n.sortedBy(qty asc)"] ~~~ VM4["_generateAlerts(product)\ndedup by productId+type+!isRead\ninsert at index 0"] ~~~ VM5["_logAudit(action, entity)\n→ PersistenceService\nAuditEvent appended locally"] ~~~ VM6["_update(fn)\nstate = AsyncData\n(fn(state.value!))"]
    end

    subgraph MODEL["Model — Product (lib/models/product.dart)"]
        direction LR
        M1["fromBackendJson(json)\nfield mapping + type conversion\nsellingPrice → salePrice\ncurrentStock → quantity"] ~~~ M2["toBackendJson()\nserialisation for POST/PATCH"] ~~~ M3["profitMargin\n(salePrice - costPrice)\n/ costPrice × 100"] ~~~ M4["stockStatus\nquantity ≤ 0 → outOfStock\nquantity ≤ minStock → lowStock\nelse → inStock"] ~~~ M5["isExpiringSoon\n0 < remaining.inDays ≤ 30"]
    end

    VIEW  -->|"observe (ref.watch)"| VM
    VIEW  -->|"dispatch (ref.read.notifier)"| VM
    VM    -->|"fromBackendJson / toBackendJson"| MODEL
    MODEL -->|"computed properties"| VM

    class V1,V2,V3 view
    class VM1,VM2,VM3,VM4,VM5,VM6 viewmodel
    class M1,M2,M3,M4,M5 modelc
```

**Rationale:** Riverpod `AsyncNotifier` was selected over `ChangeNotifier` and `Bloc` because `ref.watch()` creates an explicit declarative dependency graph, `AsyncData / AsyncLoading / AsyncError` are handled declaratively with `.when()` at the View layer, and `ProviderScope(overrides: [...])` enables full dependency injection for testing without modifying any Notifier code.

---

### 3.4 Authentication Flow

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280',
    'actorTextColor': '#ffffff', 'actorBkg': '#185FA5',
    'actorBorder': '#0C447C', 'labelTextColor': '#ffffff',
    'noteBkgColor': '#0F6E56', 'noteTextColor': '#ffffff',
    'activationBkgColor': '#534AB7', 'activationBorderColor': '#3C3489',
    'signalColor': '#6B7280', 'signalTextColor': '#ffffff',
    'sequenceNumberColor': '#ffffff'
}}}%%
sequenceDiagram
    autonumber
    actor User
    participant App as Flutter App
    participant FB as Firebase Auth
    participant CF as Cloud Functions
    participant SP as SharedPreferences

    rect rgb(15, 110, 86)
        Note over User,SP: LOGIN FLOW
        User->>App: email + password
        App->>FB: signInWithEmailAndPassword()
        FB-->>App: FirebaseUser (fbUser)
        App->>FB: fbUser.getIdToken()
        FB-->>App: idToken (JWT, Google-signed, short-lived)
        App->>CF: POST /auth/login { uid: fbUser.uid }
        Note over CF: validates uid → resolves storeId<br/>from Firestore custom claims
        CF-->>App: { uid, storeId, email, name, role }
        App->>SP: persist idToken · storeId · uid
        Note over App: ApiService.setAuth(idToken, storeId, uid)<br/>All requests: Authorization Bearer + X-Store-Id
    end

    rect rgb(83, 74, 183)
        Note over User,SP: SESSION RESTORE (app restart)
        App->>FB: currentUser != null?
        FB-->>App: yes — fbUser exists
        App->>FB: fbUser.getIdToken()
        Note over FB: SDK refreshes silently if expired
        FB-->>App: fresh idToken
        App->>SP: read cached storeId
        SP-->>App: storeId
        Note over App: ApiService.setAuth(freshIdToken, storeId, uid)<br/>Full session active — no re-login prompt
    end
```

**Rationale:** Storing the Firebase ID Token (not the UID) guarantees that every backend call carries a cryptographically verifiable JWT. The backend's Express middleware calls `admin.auth().verifyIdToken(token)` — a check that cannot be spoofed without Google's private signing key. The `X-Store-Id` header enforces multi-tenancy at the API layer: every Firestore query is filtered by `storeId`, ensuring complete data isolation between stores.

---

### 3.5 Barcode Scanning Architecture

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef guard    fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px
    classDef process  fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef decision fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef result   fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef web      fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px
    classDef skip     fill:#5F5E5A,stroke:#444441,color:#fff,stroke-width:2px

    subgraph MOBILE["Mobile (Android / iOS) — ScanScreenMobile · scan_screen_mobile.dart"]
        direction TB
        CAM["CameraController\nback · ResolutionPreset.high\nenableAudio: false · ImageFormatGroup.nv21"]
        STREAM["startImageStream(_onCameraImage)\nWidgetsBindingObserver lifecycle"]
        G1{"_isProcessing?"}
        G2{"< 500 ms since last frame?"}
        INPUT["InputImage.fromBytes\n(planes[0].bytes, NV21 metadata)"]
        SCAN["BarcodeScanner.processImage\nEAN-13 · EAN-8 · Code-128 · Code-39\nQR · UPC-A · UPC-E"]
        G3{"rawValue ==\n_lastBarcode?"}
        STOP["stopImageStream()\nHapticManager.success()\nsetState(ScanState.analyzing)"]
        FIND{"findProductByBarcode(barcode)\nO(n) local search"}
        OFF["OpenFoodFactsService.lookup(barcode)\ngetExternal() · 8s · no auth\n→ product_name, brands, image_url"]
        SKIP1(["skip — concurrent frame"])
        SKIP2(["skip — throttle"])
        SKIP3(["skip — duplicate scan"])

        CAM --> STREAM --> G1
        G1 -->|"yes"| SKIP1
        G1 -->|"no"| G2
        G2 -->|"yes"| SKIP2
        G2 -->|"no"| INPUT --> SCAN --> G3
        G3 -->|"yes"| SKIP3
        G3 -->|"no"| STOP --> FIND
        FIND -->|"not found"| OFF
    end

    subgraph WEB["Web (Chrome) — ScanScreenWeb · scan_screen_web.dart"]
        direction LR
        TF["TextField (TextInputType.number)\nFocusNode auto-requested on mount"] ~~~ HID["USB / BT scanner → HID keyboard\n→ keystrokes to focused field"] ~~~ SAME["OpenFoodFactsService.lookup()\nidentical path to mobile"]
    end

    DETAIL["ProductDetailScreen"]
    ADD["AddProductScreen\n(pre-filled with Open Food Facts data)"]

    FIND -->|"found"| DETAIL
    OFF --> ADD
    SAME --> DETAIL
    SAME --> ADD

    class G1,G2,G3 guard
    class CAM,STREAM,INPUT,SCAN,STOP process
    class FIND decision
    class DETAIL,ADD result
    class TF,HID,SAME web
    class SKIP1,SKIP2,SKIP3 skip
```

**Rationale:** A two-tier recognition strategy maximises identification success while minimising cost. Tier 1 (on-device ML Kit) is free, processes frames in ~200 ms, and supports 7 symbologies covering the vast majority of retail products. Tier 2 (Open Food Facts) provides product name, brand, and image for unknown barcodes, eliminating manual data entry. The 500 ms throttle prevents CPU contention on mid-range Android devices. The duplicate-scan guard prevents registering the same barcode twice in one session.

---

### 3.6 Alert Generation Architecture

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TB
    classDef client  fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef server  fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px
    classDef display fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef skip    fill:#5F5E5A,stroke:#444441,color:#fff,stroke-width:2px

    subgraph CLIENT["Client-Side — InventoryNotifier._generateAlerts() · inventory_provider.dart"]
        direction TB
        TRIGGER["Product state changes\n(addProduct · updateProduct · restockProduct · recordSale)"]
        DEDUP{"same productId + same type\n+ isRead = false already exists?"}
        subgraph TYPES["Alert types generated (addIfMissing)"]
            direction LR
            LOW["AlertType.lowStock · high priority\nmessage: '{name} tiene solo {qty} uds (min: {minStock})'"] ~~~ OUT["AlertType.outOfStock · high priority\nmessage: '{name} se ha agotado completamente'"] ~~~ EXP["AlertType.expiringSoon · medium priority\nmessage: '{name} vence en {daysLeft} días'"]
        end
        INSERT["alerts.insert(0, InventoryAlert(...))\nO(1) prepend — newest first"]
        SKIP_D(["skip — dedup guard"])

        TRIGGER --> DEDUP
        DEDUP -->|"no — new alert"| TYPES
        DEDUP -->|"yes"| SKIP_D
        TYPES --> INSERT
    end

    subgraph SERVER["Server-Side — Cloud Functions"]
        direction LR
        TRIG_STOCK["onStockChange (Firestore trigger)\n→ LOW_STOCK / OUT_OF_STOCK\nwhen currentStock field changes"] ~~~ CRON_EXP["checkExpirations (daily cron)\n→ EXPIRING_SOON\nexpirationDate ≤ now + 30d"] ~~~ CRON_DEAD["detectDeadStock (weekly cron)\n→ DEAD_STOCK\n0 saleRecords in last 30d"]
    end

    subgraph DISPLAY["Display Layer"]
        direction LR
        NOTIF_SCREEN["NotificationsScreen\npriority == high → CRITICAL (red header)\npriority == medium → WARNING (amber header)\npriority == low → INFO (grey header)"] ~~~ HOME_BADGE["HomeScreen urgency badge\nhasUrgentAction = criticalProducts.isNotEmpty\n|| urgentAlerts.isNotEmpty\nAnimationController(2s).repeat(reverse:true)\nTween(0.97, 1.0) → Transform.scale"]
    end

    CLIENT --> DISPLAY
    SERVER --> DISPLAY

    class TRIGGER,DEDUP,LOW,OUT,EXP,INSERT client
    class TRIG_STOCK,CRON_EXP,CRON_DEAD server
    class NOTIF_SCREEN,HOME_BADGE display
    class SKIP_D skip
```

**Rationale:** Alert generation is dual-sourced (client + server) to provide the best experience under all connectivity conditions. Client-side alerts give instant feedback even offline. Server-side alerts catch conditions the client cannot observe, such as expiration dates passing while the app is closed. The deduplication check (`!isRead` guard) prevents alert spam when stock levels fluctuate around the threshold.

---

### 3.7 Optimistic Update Pattern

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280',
    'actorTextColor': '#ffffff', 'actorBkg': '#185FA5',
    'actorBorder': '#0C447C', 'labelTextColor': '#ffffff',
    'noteBkgColor': '#0F6E56', 'noteTextColor': '#ffffff',
    'activationBkgColor': '#534AB7', 'activationBorderColor': '#3C3489',
    'signalColor': '#6B7280', 'signalTextColor': '#ffffff',
    'sequenceNumberColor': '#ffffff'
}}}%%
sequenceDiagram
    autonumber
    actor User
    participant RS as RestockScreen
    participant IN as InventoryNotifier
    participant SP as PersistenceService
    participant API as ApiService
    participant CF as Cloud Functions

    User->>RS: tap "Reabastecer" (qty = 5)
    RS->>IN: restockProduct(productId, quantity: 5)

    rect rgb(15, 110, 86)
        Note over IN,SP: LOCAL UPDATE — immediate (0 ms network wait)
        IN->>IN: product.copyWith(quantity: current + 5, lastUpdated: now)
        IN->>IN: state = AsyncData(s.copyWith(products: updated))
        IN->>SP: _logAudit("Reabastecimiento", "Product", id, name, "+5")
        IN-->>RS: UI updates instantly
    end

    rect rgb(83, 74, 183)
        Note over IN,CF: BACKGROUND API SYNC (async Task — fire and forget)
        IN->>API: POST /inventory/movements { productId, type:RESTOCK, quantity:5 }
        API->>CF: HTTPS · Bearer JWT · X-Store-Id
        alt success
            CF-->>API: 200 OK
            API-->>IN: debugPrint("[Inventory] ✅ restockProduct synced to backend")
        else failure
            CF-->>API: error / timeout
            API-->>IN: debugPrint("[Inventory] ⚠️ API failed — local change preserved")
            Note over IN: local change preserved — eventual consistency accepted
        end
    end
```

**Rationale:** The optimistic update pattern is applied to all write operations: `addProduct`, `updateProduct`, `deleteProduct`, `restockProduct`, `recordSale`, `markAlertAsRead`. Store owners operate under time pressure during peak hours and cannot afford a network round-trip before seeing their action reflected. If the sync fails, the local change is preserved, a `[FALLBACK]` log is emitted, and the audit trail in `PersistenceService` records the intent regardless.

---

### 3.8 Backend API Architecture

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef client     fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef middleware  fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px
    classDef route      fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef db         fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px

    CLIENT["Flutter Client — ApiService\nBearer JWT + X-Store-Id\nhttps://us-central1-inventaria-app-ae5ce.cloudfunctions.net/api"]

    subgraph MW["Middleware Chain (Chain of Responsibility)"]
        direction LR
        MW1["CORS middleware"] --> MW2["JSON body parser"] --> MW3["Auth middleware\nadmin.auth().verifyIdToken(token)"] --> MW4["Role guard\nOWNER / MANAGER / EMPLOYEE"]
    end

    subgraph ROUTES["Route Handlers"]
        direction LR
        R_AUTH["/auth\nlogin · register · logout · /me"] ~~~ R_PROD["/products\nGET · POST · PATCH · DELETE (soft: isDeleted)"] ~~~ R_INV["/inventory\n/movements · /adjust"] ~~~ R_ALERT["/alerts\nlist · mark-read · mark-all-read"] ~~~ R_ANA["/analytics\n/dashboard · /sales-trend · /stock-by-category"] ~~~ R_TREND["/analytics/product-trend/:id\nlinear regression — Luis"] ~~~ R_AI["/ai/chat\nconversational assistant — Luis"] ~~~ R_EXP["/exports\nPDF · CSV → Firebase Storage"] ~~~ R_RESTOCK["/restock/suggestions"] ~~~ R_BATCH["/batches\nexpiration tracking"]
    end

    subgraph FS["Cloud Firestore — /stores/{storeId}/"]
        direction LR
        C1["products"] ~~~ C2["saleRecords"] ~~~ C3["stockMovements"] ~~~ C4["alerts"] ~~~ C5["batches"]
    end

    CLIENT -->|"HTTPS"| MW
    MW --> ROUTES
    ROUTES --> FS

    class CLIENT client
    class MW1,MW2,MW3,MW4 middleware
    class R_AUTH,R_PROD,R_INV,R_ALERT,R_ANA,R_TREND,R_AI,R_EXP,R_RESTOCK,R_BATCH route
    class C1,C2,C3,C4,C5 db
```

**Rationale:** The middleware chain follows the chain of responsibility pattern. Every request traverses CORS → JSON → auth verification → role check before reaching its route handler. The REST API provides a versioned contract that decouples the Flutter client from internal Firestore schema changes, and analytics endpoints are independently cacheable and rate-limited from operational write endpoints.

---

### 3.9 Design Patterns Summary

| Pattern | Implementation | Files | Rationale |
|---------|---------------|-------|-----------|
| **MVVM** | `AsyncNotifier<State>` + `ConsumerWidget` + `ref.watch()` | 9 Notifiers + all Screens | Native Riverpod fit; reactive graph eliminates manual invalidation |
| **Repository** | `ApiService` abstracts HTTP; `PersistenceService` abstracts `SharedPreferences` | `api_service.dart`, `persistence_service.dart` | Decouples Notifiers from data sources; enables offline-first |
| **DTO** | `fromBackendJson()` / `toBackendJson()` on every model | `product.dart`, `user.dart`, `alert.dart`, `inventory_movement.dart` | Isolates domain model from backend schema changes |
| **Singleton** | `ApiService.shared`, `PersistenceService.shared` | Both service files | Consistent auth token and audit log state across the app |
| **Observer** | `ref.watch(inventoryProvider)` in `AnalyticsNotifier.build()` and `ContextNotifier.build()` | `analytics_provider.dart`, `context_provider.dart` | Analytics and context rebuild automatically on every product change |
| **Strategy** | `kIsWeb` routes to `ScanScreenMobile` (ML Kit) or `ScanScreenWeb` (HID keyboard) | `scan_screen.dart` | Same `OpenFoodFactsService.lookup()` logic on both platforms; no code duplication |
| **Offline-First** | `try` API → `catch` → `MockData` + `[FALLBACK]` log | All `_fetch*` methods in every Notifier | UI never shows empty data; failures are labelled and transparent |
| **Optimistic Update** | Local state updated before/regardless of API outcome | `inventory_provider.dart` — all write methods | Perceived instant performance during peak store hours |
| **Chain of Responsibility** | Express middleware: CORS → JSON → Auth → Role → Handler | Firebase Cloud Functions backend | Layered request validation with single responsibility per middleware |
| **Facade** | `PersistenceService` wraps `SharedPreferences` behind typed methods | `persistence_service.dart` | Consumers never interact with raw `SharedPreferences`; serialisation format isolated |

---

### 3.10 Quality Attribute Tactics

| Quality Attribute | Tactic | Implementation |
|-------------------|--------|----------------|
| **Performance** | Frame throttling + parallel fetch | ML Kit ≤ 1 frame / 500 ms; `Future.wait([products, alerts, dashboard])` |
| **Reliability** | Offline-first + labelled fallback | Every fetcher: try API → catch → MockData + `[FALLBACK]` |
| **Security** | JWT + store scoping | `Authorization: Bearer <idToken>` + `X-Store-Id` on every request; backend `verifyIdToken()` |
| **Accuracy** | Pure computed properties | `profitMargin`, `stockStatus`, `isExpiringSoon` derived at runtime — never stored |
| **Scalability** | Riverpod fine-grained reactivity | Only widgets watching a changed provider slice rebuild |
| **Fault Tolerance** | Graceful degradation with audit trail | `[FALLBACK]` vs `✅` every fetch; `AuditEvent` local log; UI always renders |
| **Usability** | Alert prioritisation + deduplication | Grouped CRITICAL > WARNING > INFO; same-type+product guard prevents spam |
| **Modifiability** | Strict layering | View never instantiates a Service; new metric = Notifier property + `ref.watch` |
| **Portability** | Runtime platform detection | `kIsWeb` at runtime; same `pubspec.yaml` for Android / iOS / Web |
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
7. `InventoryNotifier.findProductByBarcode(barcode)` — O(n) local search over `inventoryProvider.products`
8. If not found: `OpenFoodFactsService.lookup(barcode)` via `ApiService.getExternal()` (8 s timeout, no auth headers)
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

#### Algorithm Diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef input    fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef phase    fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef decision fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef decay    fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px
    classDef output   fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px

    subgraph INPUTS["Inputs — RestockLatencyProvider"]
        direction LR
        ALERTS["LOW_STOCK / OUT_OF_STOCK alerts\nInventoryAlert.createdAt per productId"] ~~~ MOVEMENTS["InventoryMovements type RESTOCK\nInventoryMovement.createdAt per productId"]
    end

    subgraph P1["Phase 1 — Historical Cycles"]
        direction LR
        P1A["For each alert: find first RESTOCK\n(movement.createdAt ≥ alert.createdAt)"] --> P1B["delta = restock.createdAt − alert.createdAt\n(inDays)"] --> P1C["lastCycleDays = most recent delta\naveragedays = mean(all valid deltas)"]
    end

    subgraph P2["Phase 2 — Recommendation"]
        direction TB
        P2A["deficitRatio = (minStock − quantity) / minStock\n(clamped 0..1)"]
        P2B["ratioDays = round(7 − deficitRatio × 6)\n(clamped 1..7)"]
        P2C{"SALE movements\nin last 14 days?"}
        P2D["daily = totalSold(14d) / 14.0\nvelocityDays = floor(quantity / daily)\nclamped 0..30\nrecommendedDays = min(ratioDays, velocityDays)"]
        P2E["recommendedDays = ratioDays\n(no velocity data)"]
        P2A --> P2B --> P2C
        P2C -->|"yes"| P2D
        P2C -->|"no"| P2E
    end

    subgraph P3["Phase 3 — Time Decay"]
        direction LR
        P3A["elapsedHours = now − product.lastUpdated"] --> P3B{"elapsedHours ≥ 12?"}
        P3B -->|"yes"| P3C["reduction = elapsedHours ÷ 12\nadjustedDays = max(0, days − reduction)\neach 12h removes 1 day from estimate"]
        P3B -->|"no"| P3D["days unchanged"]
    end

    DISPLAY["'Reabastecer en X días'\nAlertCardRestockDaysV2 · ProductCardRestockDaysV2\nQty snapshot parsed from alert message string\nvia RegExp(r'tiene solo\\s+(\\d+)\\s+uds\\s+\\(min:\\s*(\\d+)\\)')"]

    INPUTS --> P1 --> P2 --> P3 --> DISPLAY

    class ALERTS,MOVEMENTS input
    class P1A,P1B,P1C,P2A,P2B,P2D,P2E phase
    class P2C,P3B decision
    class P3A,P3C,P3D decay
    class DISPLAY output
```

#### `InventoryMovement` model (`inventory_movement.dart`)

| Backend string | `InventoryMovementType` |
|----------------|------------------------|
| `SALE` | `.sale` |
| `RESTOCK` | `.restock` |
| `ADJUST` / `ADJUSTMENT` | `.adjust` |
| anything else | `.unknown` |

`fromBackendJson()` resolves timestamps via `ApiService.parseDate()` which handles `createdAt`, `timestamp`, and `date` field names across ISO String, int epoch, and `{_seconds, _nanoseconds}` Firestore map formats.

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

#### HealthScore Computation Diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart LR
    classDef input   fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef compute fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef b1      fill:#27500A,stroke:#173404,color:#fff,stroke-width:2px
    classDef b2      fill:#3B6D11,stroke:#27500A,color:#fff,stroke-width:2px
    classDef b3      fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef b4      fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px
    classDef b5      fill:#791F1F,stroke:#501313,color:#fff,stroke-width:2px
    classDef output  fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px

    subgraph INPUTS["Penalty Inputs (HealthScore.compute)"]
        direction TB
        I1["outOfStock / total × 40\ndominant factor"]
        I2["lowStock / total × 25"]
        I3["expiring / total × 20"]
        I4["unreadAlerts / 10\n.clamp(0, 15)"]
    end

    PENALTY["penalty = sum of all four terms"]
    SCORE["score = (100 − penalty)\n.clamp(0, 100).toInt()"]

    subgraph BANDS["Score Bands"]
        direction TB
        B1["≥ 85 → Excelente · 0xFF30D158"]
        B2["≥ 65 → Bueno · 0xFF34C759"]
        B3["≥ 45 → Regular · 0xFFFF9F0A"]
        B4["≥ 20 → Crítico · 0xFFFF453A"]
        B5["< 20 → Alerta Máxima · 0xFFFF2D55"]
    end

    RING["HomeScreen\nCustomPainter.drawArc\n(rect, −π/2, 2π × score/100, false, arcPaint)"]

    INPUTS --> PENALTY --> SCORE --> BANDS --> RING

    class I1,I2,I3,I4 input
    class PENALTY,SCORE compute
    class B1 b1
    class B2 b2
    class B3 b3
    class B4 b4
    class B5 b5
    class RING output
```

**`_buildInsights()` — insight engine:**

| Priority | Trigger condition | Title | Action route |
|----------|------------------|-------|--------------|
| `urgent` | `criticalProducts.isNotEmpty` | Productos Agotados | `restock` |
| `warning` | `warningProducts.isNotEmpty` | Stock Bajo — names product with lowest `quantity` | `products` |
| `warning` | `expiringProducts.isNotEmpty` | Productos por Vencer — names soonest `expirationDate` | `products` |
| `info` | `profitMargin < 10 && profitMargin > 0` | Oportunidad de Margen | `products` |
| `positive` | all clear + `all.isNotEmpty` | Inventario Saludable | — |

**`HomeScreen` rendering (`home_screen.dart`):**

- Context banner: `[DeepSpaceBlue, #0A2547]` (healthy) → `[#1C1C2E, #2C1810]` + red border (critical)
- Pulsing badge: `AnimationController(duration: 2s).repeat(reverse: true)` · `Tween<double>(0.97, 1.0)` as `Transform.scale`
- Expiring timeline: `daysLeft <= 7 → Color(0xFFFF443A)` else `Color(0xFFFF9F0A)`

**Files:** `lib/providers/context_provider.dart` · `lib/screens/home/home_screen.dart` · `lib/screens/notifications/notifications_screen.dart`

---

### D. Smart Feature — Automated Analytics Engine

**Course requirement:** Implement a smart feature providing automated insights without user intervention.
**Author:** Brayan Estiven Salcedo

`AnalyticsNotifier` declares `ref.watch(inventoryProvider)` in `build()` — both stock-level and category charts recompute automatically whenever products change, requiring zero user interaction.

**`_buildStockLevelData(products)`:** iterates `products`, buckets each into a `_StockBucket(category.label)`, increments `inStock / lowStock / outOfStock` counter per bucket. Returns `List<StockLevelData>` — always available, never requires a network call.

**`_buildCategoryDistribution(products)`:** maps `counts[p.category.label] = (counts[p.category.label] ?? 0) + 1` for each product, then converts to `CategoryDistribution(category, count, percentage = count/total*100)` sorted descending by count.

**`_fetchSalesTrend(range)`:** calls `GET /analytics/sales-trend?period=range.value`, parses the response list (tries keys `data`, `items`, `results`, `sales`, `trends`, `records`), and falls back to `MockData.generateSalesData(days: range.days)` on any failure.

**`AnalyticsScreen` charts (`analytics_screen.dart`):**

| Chart | Config |
|-------|--------|
| `fl_chart LineChart` | Sales trend; Y-axis in millions (`${v}M`); bottom axis `date.dayMonth`; area fill `DeepSpaceBlue → transparent` |
| `fl_chart BarChart` | 3 bars per category (green/amber/red); safe label: `cat.length > 4 ? cat.substring(0,4) : cat`; empty-state guard |
| `fl_chart PieChart` | 10-colour rotating palette; percentage labels on slices; `Wrap` legend below; `centerSpaceRadius: 40`; empty-state guard |

**Files:** `lib/providers/analytics_provider.dart` · `lib/screens/analytics/analytics_screen.dart` · `lib/models/analytics_data.dart`

---

### E. Product Trend Analysis

**Course requirement:** Smart feature — per-product trend indicator surfaced in the inventory list.
**Author:** Luis

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef screen  fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef notif   fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef cf      fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef model   fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px
    classDef widget  fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px

    PS["ProductsScreen · ProductDetailScreen\n(ProductCard with optional trendData param — additive, no structural change)"]
    TN["TrendNotifier\nFutureProvider.family keyed by productId\nref.keepAlive() → 15 min in-session cache"]

    subgraph CF_TREND["Cloud Function — GET /analytics/product-trend/:id?days=30"]
        direction LR
        CF1["Query stockMovements\nlast 30 days for productId"] --> CF2["Group by calendar day\n→ cumulativeQuantity · dailySales"] --> CF3["Linear regression\nleast squares → slopePerDay"] --> CF4["slope > 0.5 → UP\nslope < −0.5 → DOWN\nelse → STABLE"] --> CF5["changePercent\n(sum last 15d − sum first 15d)\n/ sum first 15d × 100"]
    end

    PTD["ProductTrendData\nproductId · history\nslopePerDay · direction\nchangePercent · isSignificant (|%| > 10)"]

    subgraph BADGE["ProductTrendBadge widget · product_trend_badge.dart"]
        direction LR
        W1["UP → '↑ +X%'\n0xFF34C759"] ~~~ W2["DOWN → '↓ −X%'\n0xFFFF443A"] ~~~ W3["STABLE → '→ stable'\n0xFF8E8E93"] ~~~ W4["isSignificant → border pulses\nAnimationController 1.5s"] ~~~ W5["loading → 40×20 skeleton"]
    end

    PS -->|"productId"| TN
    TN -->|"GET"| CF_TREND
    CF_TREND --> PTD
    PTD --> BADGE

    class PS screen
    class TN notif
    class CF1,CF2,CF3,CF4,CF5 cf
    class PTD model
    class W1,W2,W3,W4,W5 widget
```

**Files:** `lib/providers/trend_provider.dart` · `lib/models/product_trend_data.dart` · `lib/widgets/product_trend_badge.dart` · `lib/screens/products/products_screen.dart`

---

### F. AI Assistant

**Course requirement:** Smart feature — conversational assistant for inventory queries.
**Author:** Luis

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef screen  fill:#185FA5,stroke:#0C447C,color:#fff,stroke-width:2px
    classDef notif   fill:#0F6E56,stroke:#085041,color:#fff,stroke-width:2px
    classDef service fill:#854F0B,stroke:#633806,color:#fff,stroke-width:2px
    classDef cf      fill:#534AB7,stroke:#3C3489,color:#fff,stroke-width:2px
    classDef model   fill:#A32D2D,stroke:#791F1F,color:#fff,stroke-width:2px

    SCREEN["AIAssistantScreen · ai_assistant_screen.dart\nListView.builder conversation history\nuser bubble (right · teaGreen 15% opacity)\nassistant bubble (left · surface2)\nthinking animation (3 dots · isLoading)\nsuggested action chips below responses\nclear history with AlertDialog confirmation"]

    subgraph NOTIFIER["AIAssistantNotifier · ai_assistant_provider.dart"]
        direction LR
        N1["ref.watch(inventoryProvider)\nread-only observation"] ~~~ N2["ref.watch(contextProvider)\nread-only observation"] ~~~ N3["_buildInventoryContext(inv, ctx)\nproducts.length · criticalProducts\nwarningProducts · expiringProducts\nHealthScore · urgentAlerts\n→ system prompt in Spanish"]
    end

    LLM_SVC["LLMService · llm_service.dart\nPOST /ai/chat { messages, context }"]

    subgraph CF_AI["Cloud Function — POST /ai/chat"]
        direction LR
        CF1["conversation history\n+ inventory context string"] --> CF2["configured LLM provider"] --> CF3["Response\n{ reply: String, suggestedActions? }"]
    end

    MSG["AIConversationMessage · ai_conversation_message.dart\nid · role (user/assistant/system)\ncontent · timestamp\nsuggestedActions? · isLoading\nSession does not persist across restarts"]

    SCREEN -->|"user message"| NOTIFIER
    NOTIFIER --> LLM_SVC
    LLM_SVC --> CF_AI
    CF_AI --> MSG
    MSG --> SCREEN

    class SCREEN screen
    class N1,N2,N3 notif
    class LLM_SVC service
    class CF1,CF2,CF3 cf
    class MSG model
```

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
| `wrong-password` · `invalid-credential` · `INVALID_LOGIN_CREDENTIALS` | Correo o contraseña incorrectos. |
| `too-many-requests` | Demasiados intentos. Espera unos minutos. |
| `operation-not-allowed` | Método de login no habilitado en Firebase Console. |
| `network-request-failed` | Error de conexión. Verifica tu internet. |

`logout()`: `POST /auth/logout` (best-effort) → `_fbAuth.signOut()` → `SharedPreferences.clear()` → `state = AsyncData(AuthState.initial())`.

**Files:** `lib/providers/auth_provider.dart` · `lib/screens/auth/login_screen.dart`

---

### H. Registration — Create Account

**Course requirement:** Full user and store registration connected to the backend.
**Author:** Brayan Estiven Salcedo

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#ffffff', 'lineColor': '#6B7280',
    'actorTextColor': '#ffffff', 'actorBkg': '#185FA5',
    'actorBorder': '#0C447C', 'labelTextColor': '#ffffff',
    'noteBkgColor': '#0F6E56', 'noteTextColor': '#ffffff',
    'activationBkgColor': '#534AB7', 'activationBorderColor': '#3C3489',
    'signalColor': '#6B7280', 'signalTextColor': '#ffffff',
    'sequenceNumberColor': '#ffffff'
}}}%%
sequenceDiagram
    autonumber
    actor User
    participant SU as SignUpScreen
    participant AN as AuthNotifier
    participant CF as Cloud Functions
    participant FB as Firebase Auth
    participant SP as SharedPreferences

    User->>SU: fill 7-field form + accept terms
    Note over SU: name · email @ · password ≥8<br/>confirm match · storeName · isSignUpValid

    SU->>AN: signUp()

    rect rgb(15, 110, 86)
        Note over AN,CF: STEP 1 — Backend account creation
        AN->>CF: POST /auth/register { name, email, password, storeName, storeAddress?, storePhone? }
        Note over CF: creates Firebase Auth user<br/>+ Firestore store document
        CF-->>AN: { uid, storeId, email, name, role }
    end

    rect rgb(83, 74, 183)
        Note over AN,FB: STEP 2 — Firebase session
        AN->>FB: signInWithEmailAndPassword(email, password)
        FB-->>AN: FirebaseUser
        AN->>FB: fbUser.getIdToken()
        FB-->>AN: idToken (JWT)
    end

    rect rgb(133, 79, 11)
        Note over AN,SP: STEP 3 — Session persistence
        AN->>SP: ApiService.setAuth(idToken, storeId, uid)
        SP-->>AN: idToken · storeId · uid persisted
    end

    AN-->>SU: state.isAuthenticated = true
    SU->>SU: ref.listen → Navigator.pop → HomeScreen
```

**`SignUpScreen` fields and validation:**

| Field | Required | Backend Key | Inline Validation |
|-------|----------|-------------|-------------------|
| Nombre completo | Yes | `name` | Non-empty |
| Correo electrónico | Yes | `email` | Contains `@` |
| Contraseña | Yes | `password` | `length >= 8` — red caption on fail |
| Confirmar contraseña | Yes | local only | `== password` — red caption on fail |
| Nombre de la tienda | Yes | `storeName` | Non-empty |
| Dirección de la tienda | Optional | `storeAddress` | None |
| Teléfono de la tienda | Optional | `storePhone` | `TextInputType.phone` |

**Files:** `lib/providers/auth_provider.dart` · `lib/screens/auth/signup_screen.dart`

---

### I. Settings Screen

**Course requirement:** User profile and store configuration accessible from the main navigation.
**Author:** Brayan Estiven Salcedo

Providers watched: `authProvider`, `storeProvider`, `settingsProvider`.

- **Profile section:** displays user name, email, and role. Inline editing synced via `PATCH /auth/me`.
- **Store section:** name, address, phone — all editable. Optimistic update + background `PATCH /stores/{storeId}`.
- **Notifications section:** three toggles persisted in `PersistenceService`: low-stock alerts, expiry alerts, daily summary push.
- **Export section:** "Exportar PDF" and "Exportar CSV" call `POST /exports` and open the Firebase Storage download URL.
- **Account section:** "Cerrar sesión" presents an `AlertDialog` before calling `AuthNotifier.logout()`.

**Files:** `lib/screens/settings/settings_screen.dart` · `lib/providers/settings_provider.dart`

---

### J. Full Backend Integration

**Course requirement:** Connect all features to a real production backend.
**Author:** Brayan Estiven Salcedo

**Endpoints consumed by the Flutter client:**

| Endpoint | Method | Notifier | Purpose |
|----------|--------|----------|---------|
| `/auth/login` | POST | `AuthNotifier` | JWT exchange |
| `/auth/register` | POST | `AuthNotifier` | Account creation |
| `/auth/logout` | POST | `AuthNotifier` | Session invalidation |
| `/products` | GET | `InventoryNotifier` | Product catalogue |
| `/products` | POST | `InventoryNotifier` | Add product |
| `/products/{id}` | PATCH | `InventoryNotifier` | Update product |
| `/products/{id}` | DELETE | `InventoryNotifier` | Soft delete (`isDeleted: true`) |
| `/alerts` | GET | `InventoryNotifier` | Alert list |
| `/analytics/dashboard` | GET | `InventoryNotifier` | KPI stats (`DashboardStats`) |
| `/analytics/sales-trend` | GET | `AnalyticsNotifier` | Sales time series |
| `/analytics/product-trend/:id` | GET | `TrendNotifier` | Per-product trend (Luis) |
| `/inventory/movements` | GET | `RestockLatencyProvider` | BQ3 movement history |
| `/inventory/movements` | POST | `InventoryNotifier` | Record SALE / RESTOCK |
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

**MockData is explicitly labelled.** Every fallback path emits `[FALLBACK]`; every successful backend sync emits `✅`. The terminal log is the runtime audit trail distinguishing real data from fallback data.

**BQ3 widgets are additive.** `ProductCardRestockDaysV2` and `AlertCardRestockDaysV2` do not modify existing `ProductCard` or `AlertCard` to prevent regressions. They can be swapped in per screen incrementally.

**`profitMargin` is never stored.** It is a pure computed property on `Product` derived from `salePrice` and `costPrice` at read time, guaranteeing it reflects the latest price data without any synchronisation logic.

**The Firebase ID Token — not the UID — is persisted.** `SharedPreferences` stores the JWT so that `ApiService` can inject it immediately on session restore without waiting for `getIdToken()` to resolve. The token is refreshed silently by the Firebase SDK if expired.

**Luis's features are additive by design.** `ProductTrendBadge` is injected as an optional parameter on the existing `ProductCard` — no structural changes to the card. `AIAssistantScreen` is a standalone tab in `MainTabView` with its own isolated provider tree, carrying no coupling to any existing Notifier beyond read-only observation of `inventoryProvider` and `contextProvider`.

**`stockHealthPercent`** is surfaced by `ContextState` as `(total - critical - warning) / total * 100`, providing a complementary linear metric to `HealthScore` that measures the raw proportion of products with fully healthy stock, without the penalty weighting.

**`stock-by-category` and `category-distribution` charts are local-only.** The corresponding Cloud Functions endpoints exist in `api_constants.dart` but return `404`. Both datasets are computed client-side from the product list inside `AnalyticsNotifier`, and the charts render without any network call. This is documented at Stage 1 of the pipeline and is the intended behaviour until the backend endpoints are implemented.
