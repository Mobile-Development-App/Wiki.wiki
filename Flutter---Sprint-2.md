# Sprint 2 — Architecture, Analytics & Features

## Members
- Borbon Holguin, Luis Alfredo  
- Torres Lopez, Daniel Felipe  
- Salcedo Suarez, Brayan Estiven  

## Team
**Team 27 - Flutter**
## Index

1. [Business Questions (BQs)](#1-business-questions-bqs)
2. [Analytics Pipeline (AP)](#2-analytics-pipeline-ap)
3. [Architectural Design (AD)](#3-architectural-design-ad)
4. [Implemented Features (IF)](#4-implemented-features-if)

---

## 1. Business Questions (BQs)

### Overview

This section lists all fourteen Business Questions defined in Sprint 1 and carried into Sprint 2. Each question is classified by type, includes a rationale tracing it to specific code artifacts, and is labelled with its current implementation status in the analytics system.

> **Sprint 1 Feedback Note:** No structural changes were required to the BQ definitions. BQ3 was extended with a 14-day velocity algorithm (`_recommendFromQuantity`) that estimates days until stockout from recent sales movements, increasing its actionability beyond a simple day counter.

> **Implementation status key — used in the tables below:**
> -  **Surfaced in UI** — the answer is actively displayed to the user in a screen or widget this sprint.
> - **Data collected** — the necessary data is being captured (logs, audit events, Firestore fields) and will feed a dashboard in a future sprint.

---

### 1.1 Type 1 — App Telemetry

| ID | Question | Rationale | Status |
|----|----------|-----------|--------|
| **BQ1** | What is the average response latency between the Flutter client sending an API request and receiving a parsed response from Firebase Cloud Functions? | `ApiService` logs every request entry (`[API] GET/POST <uri>`) and response (`[API] <statusCode> <uri>`) via `debugPrint`. A hard `Duration(seconds: 15)` timeout on all verbs establishes the SLA ceiling. Header-state diagnostics expose authentication failures before they propagate. | Data collected |
| **BQ2** | Which app screens generate the most frequent crashes or unhandled errors during inventory updates? | Every `catch` block in `InventoryNotifier`, `AnalyticsNotifier`, and `ContextNotifier` emits a structured `[FALLBACK — <reason>]` log naming the failed operation and exception. This constitutes the client-side telemetry stream that maps error events to screen-level operations. | Data collected |

---

### 1.2 Type 2 — Direct User Experience Improvement

| ID | Question | Rationale | Status |
|----|----------|-----------|--------|
| **BQ3** | For a user receiving a low-stock alert, how many days pass before they actually restock that specific product? | Surfaced in `RestockScreen` as *"Reabastecer en X días"*. `RestockLatencyProvider` pairs each `InventoryAlert.createdAt` (type `LOW_STOCK` or `OUT_OF_STOCK`) against the next `InventoryMovement` of type `RESTOCK` for the same `productId`, computing `lastCycleDays`, `averageDays`, and a velocity-adjusted `recommendedDays`. |  Surfaced in UI |
| **BQ4** | Which products approaching expiration does the user prioritize for action after receiving a notification? | `ContextNotifier._buildInsights()` generates an `expiringSoon` insight naming the product with the soonest `expirationDate` and its exact day count. `RestockScreen` renders a dedicated expiring-products section; the countdown badge transitions from amber (`0xFFFF9F0A`) to red (`0xFFFF453A`) when `daysLeft <= 7`. |  Surfaced in UI |
| **BQ5** | Which screens or actions does a specific user interact with most during peak business hours? | `ContextNotifier._greeting()` reads `DateTime.now().hour` and produces a time-contextual greeting, surfacing the highest-urgency contextual insight first. `AuditEvent` entries record tab-navigation timestamps for future aggregation. | Data collected |
| **BQ6** | When a user manually corrects inventory, which products are adjusted and by how much? | `InventoryNotifier._logAudit()` appends an `AuditEvent` with fields `userId`, `action`, `entityType`, `entityId`, `entityName`, and `details` to `PersistenceService` on every write operation (`addProduct`, `updateProduct`, `restockProduct`, `recordSale`, `deleteProduct`). |  Surfaced in UI |

---

### 1.3 Type 3 — Feature Analysis

| ID | Question | Rationale | Status |
|----|----------|-----------|--------|
| **BQ7** | How does barcode scanning compare to manual entry in terms of inventory accuracy over 30 days? | Products registered via the ML Kit scanner carry a non-empty `barcode` field in Firestore (`product.barcode.isNotEmpty`). Downstream error signals — `stockMovements` of type `ADJUST`, duplicate-merge events — are segmentable by registration method. | Data collected |
| **BQ8** | Which analytical features are accessed regularly and which are rarely used? | The five-tab `MainTabView` routes to `HomeScreen`, `ProductsScreen`, `ScanScreen`, `RestockScreen`, and `AnalyticsScreen`. Tab-navigation events captured in `AuditEvent` entries provide weekly engagement counts per feature. | Data collected |
| **BQ9** | For stores acting on predictive restock suggestions, how does stockout frequency change? | `InventoryState.restockNeeded` filters `products.where(p => p.quantity <= p.minStock && p.isActive)`. After `restockProduct()` executes, `DashboardStats.outOfStockCount` and `activeAlerts` are compared before/after to measure stockout reduction. The `RestockScreen` surfaces these suggestions directly. |  Surfaced in UI |
| **BQ10** | Which pain points are most commonly encountered across accounts? | `PersistenceService.logAuditEvent()` records every significant user action locally. Aggregated `AuditEvent.action` frequency identifies where users spend the most time or trigger the most manual corrections. | Data collected |

---

### 1.4 Type 4 — Benefits from Data

| ID | Question | Rationale | Status |
|----|----------|-----------|--------|
| **BQ11** | What aggregated inventory demand trends can be shared with suppliers without exposing individual store data? | `AnalyticsNotifier._buildCategoryDistribution(products)` groups by `product.category.label`, computing `count` and `percentage = (count / total) × 100` with no store-identifying fields. The resulting `List<CategoryDistribution>` is rendered as a `PieChart` in `AnalyticsScreen`. |  Surfaced in UI |
| **BQ12** | Which product categories are consistently restocked fastest across multiple stores? | `AnalyticsNotifier._buildStockLevelData(products)` groups products by `category.label` and counts `StockStatus.inStock / lowStock / outOfStock` per group. Rendered as a `BarChart` in `AnalyticsScreen`. Cross-store aggregation at the Cloud Functions tier is planned for Sprint 3. |  Surfaced in UI |

---

### 1.5 Type Mixed — UX + Features + Business Value

| ID | Question | Rationale | Status |
|----|----------|-----------|--------|
| **BQ13** | At which points in the restocking workflow does the user spend the most time or abandon the flow? | The funnel is: low-stock alert generated → `NotificationsScreen` opened → `RestockScreen` opened → quantity adjusted → `restockProduct()` called. `AuditEvent` timestamps at each stage are persisted locally for dropout analysis. | Data collected |
| **BQ14** | For users with frequent manual corrections, which automated recommendations could reduce correction frequency? | `ContextNotifier._buildInsights()` flags `profitMargin < 10 && profitMargin > 0` as an "Oportunidad de Margen" insight displayed on `HomeScreen`. The same pattern is extensible to products with recurring `ADJUST` movements. |  Surfaced in UI |



## 2. Analytics Pipeline (AP)

### Overview

InventarIA implements a **hybrid analytics pipeline** that combines server-side aggregation (Firebase Cloud Functions querying Firestore) with client-side reactive computation (Flutter Riverpod `AsyncNotifier`). This ensures users receive actionable insights even under degraded connectivity, while complex cross-document aggregations run efficiently on the backend when online.

The pipeline flows through seven stages: Firestore collections → Cloud Functions REST endpoints → `ApiService` (HTTPS + JWT) → typed domain models (`fromBackendJson()`) → Riverpod notifiers → derived state → reactive Flutter screens. Two data paths — `stock-by-category` and `category-distribution` — bypass the network entirely and are computed locally from the cached product list, guaranteeing those charts render regardless of connectivity.

### 2.1 End-to-End Pipeline Diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef data     fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef endpoint fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef network  fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px
    classDef model    fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px
    classDef notifier fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef state    fill:#FAECE7,stroke:#993C1D,color:#111,stroke-width:2px
    classDef ui       fill:#EAF3DE,stroke:#3B6D11,color:#111,stroke-width:2px
    classDef cache    fill:#F1EFE8,stroke:#5F5E5A,color:#111,stroke-width:2px
    classDef local    fill:#EEEDFE,stroke:#3C3489,color:#111,stroke-width:2px

    subgraph DATA["1 · Data Sources — Firestore /stores/{storeId}/"]
        direction LR
        P["products"] ~~~ A["alerts"] ~~~ M["movements"]
        D["dashboard"] ~~~ ST["sales-trend"]
        SC["stock-by-cat\ncomputed locally"] ~~~ CD["cat-dist\ncomputed locally"]
    end

    subgraph ENDPOINTS["2 · REST Endpoints — Cloud Functions us-central1"]
        direction LR
        E1["GET /products"] ~~~ E2["GET /alerts"] ~~~ E3["GET /analytics/dashboard"]
        E4["GET /analytics/sales-trend\n?period={7d|30d|90d|1a}"] ~~~ E5["GET /inventory/movements"]
        E6["GET /restock/suggestions"] ~~~ E7["POST /exports"]
    end

    subgraph NET["3 · Network Layer — ApiService singleton"]
        direction LR
        AS["HTTP GET / POST\nPATCH / DELETE\n15 s timeout · ApiException"] ~~~ JWT["Authorization: Bearer idToken\nX-Store-Id: storeId\nContent-Type: application/json"]
    end

    subgraph MODELS["4 · Domain Models — fromBackendJson()"]
        direction LR
        MP["Product\nstockStatus · profitMargin"] ~~~ MA["InventoryAlert\ntype · priority"]
        MS["SalesDataPoint\ndate · sales · orders"] ~~~ MK["DashboardStats\nKPI snapshot"]
        ML["StockLevelData\nin / low / out"] ~~~ MC["CategoryDistribution\ncount · %"]
    end

    subgraph NOTIFIERS["5 · Riverpod Notifiers — AsyncNotifier / Notifier"]
        direction LR
        INV["InventoryNotifier\nproducts · alerts · CRUD\ndashboardStats\nMockData fallback"] ~~~ ANA["AnalyticsNotifier\nsalesData · salesTrend%\nstockLevels local\nMockData fallback"] ~~~ CTX["ContextNotifier\nHealthScore 0–100\ninsights · greeting\nwatches inventoryProvider"]
        CACHE[("SharedPrefs\ntoken · audit log")]
    end

    subgraph STATE["6 · Derived State"]
        direction LR
        TS["totalSales\navg · orders"] ~~~ TR["salesTrend %\nhalf-period diff"] ~~~ SV["stockValue\ncostValue · profitMargin"]
        HS["HealthScore 0–100\nweighted penalty"] ~~~ IN["insights\nurgent / warning\ninfo / positive"] ~~~ DK["dashboardStats\ntotalProducts · lowStock\noutOfStock"]
    end

    subgraph UI["7 · Flutter Screens — ConsumerWidget"]
        direction LR
        HOME["HomeScreen\nHealthScore · insights · KPIs"] ~~~ ANALYTICS["AnalyticsScreen\nLineChart · BarChart\nPieChart"] ~~~ PRODUCTS["ProductsScreen\nlist · filter · CRUD"]
        RESTOCK["RestockScreen\nsuggestions · expiring"] ~~~ NOTIF["NotificationsScreen\nalerts · mark-read"] ~~~ SCAN["ScanScreen\nML Kit / HID keyboard"]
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
    class HOME,ANALYTICS,PRODUCTS,RESTOCK,NOTIF,SCAN ui
```

> **Local-only note:** `/analytics/stock-by-category` and `/analytics/category-distribution` exist in `api_constants.dart` but currently return `404` from the backend. Both datasets are computed entirely client-side inside `AnalyticsNotifier._buildStockLevelData(products)` and `_buildCategoryDistribution(products)` by iterating the locally-cached product list. Stock-level and category charts are therefore always available regardless of connectivity, at the cost of backend-level cross-store aggregation.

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

| Endpoint | Computation | Output |
|----------|-------------|--------|
| `GET /analytics/dashboard` | `COUNT(products)`, `COUNT(currentStock <= minStock)`, `SUM(currentStock × costPrice)`, `COUNT(expiringSoon)` | `DashboardStats` |
| `GET /analytics/sales-trend?period=<7d\|30d\|90d\|1a>` | Group `saleRecords` by calendar day, `SUM(totalAmount)`, `COUNT(*)` | `[SalesDataPoint]` |
| `GET /analytics/stock-by-category` | Group `products` by `categoryId`, count by `StockStatus` — **404 currently, computed locally** | `[StockLevelData]` |
| `GET /analytics/product-trend/:id` | Linear regression on `stockMovements` last 30 days | `ProductTrendData` |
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

Every authenticated call injects:

```
Authorization: Bearer <Firebase ID Token>
X-Store-Id:    <storeId>
Content-Type:  application/json
```

`ApiService.parseDate(dynamic val)` resolves three timestamp formats:

```dart
if (val is String) -> DateTime.tryParse(val)
if (val is int)    -> DateTime.fromMillisecondsSinceEpoch(val)
if (val is Map)    -> val['_seconds'] * 1000 -> fromMillisecondsSinceEpoch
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
| `createdAt / timestamp / date` | `lastUpdated: DateTime` | `ApiService.parseDate()` — handles ISO String, int epoch ms, and Firestore `{_seconds, _nanoseconds}` map |

`_extractList(dynamic data)` attempts the following keys in order: `data`, `products`, `alerts`, `items`, `results`, `records`.

---

#### Stage 6 — Notifiers + Fallback Strategy

`InventoryNotifier._loadAll()` fires three requests in parallel using `Future.wait`:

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

`PersistenceService` appends `AuditEvent` records locally on every write — providing an audit trail even when Firestore is unreachable.

---

#### Stage 7 — Notifier Computed Properties

**`AnalyticsState`** (computed from `salesData: List<SalesDataPoint>`):

| Property | Formula | Dart implementation |
|----------|---------|---------------------|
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
| >= 20 | Crítico | `0xFFFF453A` |
| < 20 | Alerta Máxima | `0xFFFF2D55` |

**`Product`** — pure computed properties (no storage, no API call):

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
| `HomeScreen` | `contextProvider`, `inventoryProvider` | `HealthScore` ring (`CustomPainter` arc), context banner, sorted insight cards, expiring timeline, stats grid |
| `AnalyticsScreen` | `inventoryProvider` | `fl_chart` `LineChart` (sales trend), `BarChart` (stock by category, local), `PieChart` (category distribution, local) |
| `RestockScreen` | `inventoryProvider` | Priority-ordered list sorted by `quantity` ascending, suggested quantities, expiring-products countdown |
| `NotificationsScreen` | `inventoryProvider` | Alerts grouped CRITICAL → WARNING → INFO, unread badge counts |
| `ProductsScreen` | `inventoryProvider`, `trendProvider` (family) | Product list with `StockStatus` chips, `profitMargin` badge, lazy-loaded `ProductTrendBadge` |
| `ScanScreen` | `inventoryProvider` | Adaptive: `ScanScreenMobile` (ML Kit) on Android/iOS; `ScanScreenWeb` (HID TextField) on Web |

---

### 2.3 Offline Analytics Fallback

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef start    fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef local    fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef remote   fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef fallback fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px
    classDef output   fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px

    OPEN["User opens AnalyticsScreen"]
    BUILD["analyticsProvider.build()\nref.watch(inventoryProvider)\nauto-rebuilds on every product change"]

    subgraph LOCAL["Always available — local product cache"]
        direction TB
        LOCAL_STOCK["_buildStockLevelData(products)\ngroup by category.label\ncount inStock / lowStock / outOfStock"]
        LOCAL_CAT["_buildCategoryDistribution(products)\ncount per category.label\npercentage = count / total × 100\nsorted desc by count"]
    end

    FETCH["_fetchSalesTrend(range)\nGET /analytics/sales-trend?period=range"]
    DEC{"API response?"}
    OK["200 OK\nparse SalesDataPoint list\ntries: data / items / results\nsales / trends / records"]
    FAIL["failure / empty list\ndebugPrint('[Analytics] FALLBACK')"]
    MOCK["MockData.generateSalesData\n(days: range.days)"]
    STATE["AnalyticsState built\nsalesData · stockLevelData\ncategoryDistribution"]

    subgraph CHARTS["fl_chart renders"]
        direction TB
        CH1["LineChart — sales trend\nY-axis in M · area fill"]
        CH2["BarChart — stock by category\n3 bars: green / amber / red"]
        CH3["PieChart — category distribution\n10-colour palette · centerSpaceRadius 40"]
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

Stock-level and category-distribution charts are computed from the locally-cached product list and are always renderable. Only the sales-trend chart requires a backend call, degrading gracefully to `MockData.generateSalesData()` with a labelled `[FALLBACK]` log.

---

### 2.4 BQ-to-Data-Source Mapping

| Business Question | Primary Source | Secondary |
|-------------------|----------------|-----------|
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
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TB
    classDef actor    fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef flutter  fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef firebase fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef external fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px

    OWNER["Store Owner\n/ Employee"]

    subgraph APP["Flutter Application"]
        direction TB
        VIEWS["Views — Screens + Widgets\nConsumerWidget\nref.watch(provider)"]
        NOTIFIERS_B["Notifiers — AsyncNotifier / Notifier\nstate = AsyncData(fn(current))\nimmutable state + copyWith()"]
        INFRA["Infrastructure\nApiService · PersistenceService"]
        VIEWS -->|"ref.watch(provider)"| NOTIFIERS_B
        NOTIFIERS_B -->|"AsyncData / AsyncLoading\n/ AsyncError"| VIEWS
        NOTIFIERS_B --> INFRA
    end

    subgraph FIREBASE["Firebase Platform"]
        direction LR
        AUTH_F["Firebase Auth\nJWT issuance · silent refresh"] ~~~ CF["Cloud Functions\nExpress.js · us-central1"] ~~~ FS["Cloud Firestore\n/stores/{storeId}/"] ~~~ STORAGE["Firebase Storage\nPDF / CSV exports"]
    end

    subgraph EXTERNAL["External Services"]
        direction LR
        OFF["Open Food Facts API\nbarcode → name, brand, image"] ~~~ MLKIT["google_mlkit\n_barcode_scanning\non-device · 7 symbologies"] ~~~ LLM["LLM API\nAI Assistant — Luis"]
    end

    OWNER -->|"tap / input"| VIEWS
    INFRA -->|"HTTPS · Bearer JWT · X-Store-Id"| FIREBASE
    INFRA -.->|"getExternal() · 8 s · no auth"| OFF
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
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TB
    classDef presentation fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef business     fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef model        fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px
    classDef infra        fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef backend      fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px

    subgraph PRES["Presentation Layer — ConsumerWidget · ref.watch(provider)"]
        direction TB
        ROW1["LoginScreen ~~~ SignUpScreen ~~~ HomeScreen ~~~ ProductsScreen ~~~ ScanScreen"]
        ROW2["RestockScreen ~~~ AnalyticsScreen ~~~ NotificationsScreen ~~~ SettingsScreen ~~~ AIAssistantScreen"]
    end

    subgraph BIZ["Business Logic Layer — AsyncNotifier · immutable state · copyWith()"]
        direction TB
        BROW1["AuthNotifier ~~~ InventoryNotifier ~~~ AnalyticsNotifier ~~~ ContextNotifier ~~~ StoreNotifier"]
        BROW2["RestockLatencyProvider ~~~ SettingsNotifier ~~~ AIAssistantNotifier ~~~ TrendNotifier"]
    end

    subgraph MOD["Model Layer — lib/models/ · fromBackendJson() · toBackendJson()"]
        direction TB
        M1["Product · User · InventoryAlert · InventoryMovement"]
        M2["AuditEvent · DashboardStats · ProductTrendData · AIConversationMessage"]
    end

    subgraph INFRA_L["Infrastructure Layer"]
        direction LR
        I1["ApiService\nBearer JWT · 15 s / 8 s\nsingleton"] ~~~ I2["PersistenceService\nSharedPrefs · AuditEvent log\nsingleton"] ~~~ I3["OpenFoodFactsService\ngetExternal() · no auth"] ~~~ I4["LLMService\nPOST /ai/chat"]
    end

    subgraph BACK["Firebase Platform"]
        direction LR
        B1["Firebase Auth"] ~~~ B2["Cloud Functions\n(Express.js)"] ~~~ B3["Cloud Firestore"] ~~~ B4["Firebase Storage"]
    end

    PRES    -->|"ref.watch / ref.read.notifier.action()"| BIZ
    BIZ     -->|"fromBackendJson · toBackendJson"| MOD
    BIZ     --> INFRA_L
    INFRA_L -->|"HTTPS + JWT"| BACK

    class ROW1,ROW2 presentation
    class BROW1,BROW2 business
    class M1,M2 model
    class I1,I2,I3,I4 infra
    class B1,B2,B3,B4 backend
```

**Rationale:** The four-layer architecture enforces **unidirectional dependency flow** — no layer may skip a level. A View never calls `ApiService` directly. This constraint prevents spaghetti dependencies and ensures that replacing `ApiService` with a test double requires changes only in the Infrastructure layer, with no modifications to any Notifier or Screen.

---

### 3.3 MVVM Pattern

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TB
    classDef view      fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef viewmodel fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef modelc    fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px

    subgraph VIEW["View — HomeScreen (ConsumerStatefulWidget)"]
        direction TB
        V1["ref.watch(contextProvider)\nrebuilds on ContextState change"]
        V2["ref.watch(inventoryProvider)\nrebuilds on InventoryState change"]
        V3["ref.read(inventoryProvider.notifier)\n.addProduct(p) — action dispatch"]
    end

    subgraph VM["ViewModel — InventoryNotifier (AsyncNotifier)"]
        direction TB
        VM1["build()\nFuture.wait([fetchProducts, fetchAlerts, fetchDashboard])"]
        VM2["addProduct(p)\ntry POST /products → catch → fallback → _update(fn)"]
        VM3["restockNeeded\nproducts.where(qty ≤ minStock).sortedBy(qty asc)"]
        VM4["_generateAlerts(product)\ndedup by productId + type + !isRead · insert at index 0"]
        VM5["_logAudit(action, entity)\nPersistenceService — AuditEvent appended locally"]
        VM6["_update(fn)\nstate = AsyncData(fn(state.value!))"]
    end

    subgraph MODEL["Model — Product (lib/models/product.dart)"]
        direction TB
        M1["fromBackendJson(json)\nsellingPrice → salePrice · currentStock → quantity\nisDeleted → isActive (inverted)"]
        M2["profitMargin\n(salePrice − costPrice) / costPrice × 100"]
        M3["stockStatus\nqty ≤ 0 → outOfStock · qty ≤ minStock → lowStock · else → inStock"]
        M4["isExpiringSoon\n0 < remaining.inDays ≤ 30"]
    end

    VIEW  -->|"observe — ref.watch"| VM
    VIEW  -->|"dispatch — ref.read.notifier"| VM
    VM    -->|"fromBackendJson / toBackendJson"| MODEL
    MODEL -->|"computed properties"| VM

    class V1,V2,V3 view
    class VM1,VM2,VM3,VM4,VM5,VM6 viewmodel
    class M1,M2,M3,M4 modelc
```

**Rationale:** Riverpod `AsyncNotifier` was selected over `ChangeNotifier` and `Bloc` because `ref.watch()` creates an explicit declarative dependency graph, `AsyncData / AsyncLoading / AsyncError` are handled declaratively with `.when()` at the View layer, and `ProviderScope(overrides: [...])` enables full dependency injection for testing without modifying any Notifier code.

---

### 3.4 Authentication Flow

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#111111', 'lineColor': '#6B7280',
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
        FB-->>App: idToken (JWT · Google-signed · short-lived)
        App->>CF: POST /auth/login { uid: fbUser.uid }
        Note over CF: validates uid<br/>resolves storeId from Firestore custom claims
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
        Note over App: Full session active — no re-login prompt
    end
```

**Rationale:** Storing the Firebase ID Token (not the UID) guarantees that every backend call carries a cryptographically verifiable JWT. The backend's Express middleware calls `admin.auth().verifyIdToken(token)` — a check that cannot be spoofed without Google's private signing key. The `X-Store-Id` header enforces multi-tenancy at the API layer: every Firestore query is filtered by `storeId`, ensuring complete data isolation between stores.

---

### 3.5 Barcode Scanning Architecture

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef guard    fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px
    classDef process  fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef decision fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef result   fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef web      fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px
    classDef skip     fill:#F1EFE8,stroke:#5F5E5A,color:#111,stroke-width:2px

    subgraph MOBILE["Mobile — ScanScreenMobile · scan_screen_mobile.dart"]
        direction TB
        CAM["CameraController\nback lens · ResolutionPreset.high\nenableAudio: false · ImageFormatGroup.nv21"]
        STREAM["startImageStream(_onCameraImage)\nWidgetsBindingObserver manages lifecycle"]
        G1{"_isProcessing?"}
        G2{"< 500 ms since last frame?"}
        INPUT["InputImage.fromBytes\n(planes[0].bytes, NV21 metadata)"]
        SCAN["BarcodeScanner.processImage\nEAN-13 · EAN-8 · Code-128 · Code-39\nQR · UPC-A · UPC-E"]
        G3{"rawValue ==\n_lastBarcode?"}
        STOP["stopImageStream()\nHapticManager.success()\nsetState(ScanState.analyzing)"]
        FIND{"findProductByBarcode(barcode)\nO(n) local search"}
        OFF["OpenFoodFactsService.lookup(barcode)\ngetExternal() · 8 s · no auth\nproduct_name · brands · image_url"]
        SKIP1(["skip — concurrent frame"])
        SKIP2(["skip — 500 ms throttle"])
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

    subgraph WEB["Web — ScanScreenWeb · scan_screen_web.dart"]
        direction TB
        TF["TextField (TextInputType.number)\nFocusNode auto-requested on mount"]
        HID["USB / BT scanner → HID keyboard\nkeystrokes sent to focused field"]
        SAME["OpenFoodFactsService.lookup()\nidentical path to mobile"]
        TF --> HID --> SAME
    end

    DETAIL["ProductDetailScreen"]
    ADD["AddProductScreen\npre-filled with Open Food Facts data"]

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
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TB
    classDef client  fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef server  fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px
    classDef display fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef skip    fill:#F1EFE8,stroke:#5F5E5A,color:#111,stroke-width:2px

    subgraph CLIENT["Client-Side — InventoryNotifier._generateAlerts()"]
        direction TB
        TRIGGER["Product state changes\naddProduct · updateProduct\nrestockProduct · recordSale"]
        DEDUP{"same productId + same type\n+ isRead = false already exists?"}
        subgraph TYPES["Alert types — addIfMissing()"]
            direction TB
            LOW["AlertType.lowStock · high priority\n'{name} tiene solo {qty} uds (min: {minStock})'"]
            OUT["AlertType.outOfStock · high priority\n'{name} se ha agotado completamente'"]
            EXP["AlertType.expiringSoon · medium priority\n'{name} vence en {daysLeft} días'"]
        end
        INSERT["alerts.insert(0, InventoryAlert(...))\nO(1) prepend — newest first"]
        SKIP_D(["skip — dedup guard"])

        TRIGGER --> DEDUP
        DEDUP -->|"no — new"| TYPES
        DEDUP -->|"yes"| SKIP_D
        TYPES --> INSERT
    end

    subgraph SERVER["Server-Side — Cloud Functions"]
        direction TB
        TRIG_STOCK["onStockChange (Firestore trigger)\nLOW_STOCK / OUT_OF_STOCK\nwhen currentStock field changes"]
        CRON_EXP["checkExpirations (daily cron)\nEXPIRING_SOON\nexpirationDate ≤ now + 30 d"]
        CRON_DEAD["detectDeadStock (weekly cron)\nDEAD_STOCK\n0 saleRecords in last 30 d"]
    end

    subgraph DISPLAY["Display Layer"]
        direction TB
        NOTIF_SCREEN["NotificationsScreen\nhigh → CRITICAL (red header)\nmedium → WARNING (amber header)\nlow → INFO (grey header)"]
        HOME_BADGE["HomeScreen urgency badge\nhasUrgentAction = criticalProducts.isNotEmpty\n|| urgentAlerts.isNotEmpty\nAnimationController(2 s).repeat(reverse: true)\nTween(0.97, 1.0) → Transform.scale"]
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
    'primaryTextColor': '#111111', 'lineColor': '#6B7280',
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
        Note over IN,CF: BACKGROUND API SYNC (async — fire and forget)
        IN->>API: POST /inventory/movements { productId, type: RESTOCK, quantity: 5 }
        API->>CF: HTTPS · Bearer JWT · X-Store-Id
        alt success
            CF-->>API: 200 OK
            API-->>IN: debugPrint("[Inventory]  restockProduct synced")
        else failure
            CF-->>API: error / timeout
            API-->>IN: debugPrint("[Inventory] API failed — local change preserved")
            Note over IN: eventual consistency accepted
        end
    end
```

**Rationale:** The optimistic update pattern is applied to all write operations: `addProduct`, `updateProduct`, `deleteProduct`, `restockProduct`, `recordSale`, `markAlertAsRead`. Store owners operate under time pressure during peak hours and cannot afford a network round-trip before seeing their action reflected. If the sync fails, the local change is preserved, a `[FALLBACK]` log is emitted, and the audit trail in `PersistenceService` records the intent regardless.

---

### 3.8 Backend API Architecture

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef client     fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef middleware  fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px
    classDef route      fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef db         fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px

    CLIENT["Flutter Client — ApiService\nBearer JWT + X-Store-Id\nus-central1-inventaria-app-ae5ce\n.cloudfunctions.net/api"]

    subgraph MW["Middleware Chain — Chain of Responsibility"]
        direction LR
        MW1["CORS\nmiddleware"] --> MW2["JSON\nbody parser"] --> MW3["Auth middleware\nverifyIdToken(token)"] --> MW4["Role guard\nOWNER / MANAGER\n/ EMPLOYEE"]
    end

    subgraph ROUTES["Route Handlers"]
        direction TB
        RROW1["/auth — login · register · logout · /me ~~~ /products — GET · POST · PATCH · DELETE"]
        RROW2["/inventory — /movements · /adjust ~~~ /alerts — list · mark-read · mark-all-read"]
        RROW3["/analytics — /dashboard · /sales-trend · /stock-by-category ~~~ /analytics/product-trend/:id — linear regression (Luis)"]
        RROW4["/ai/chat — conversational assistant (Luis) ~~~ /exports — PDF · CSV → Storage ~~~ /restock/suggestions ~~~ /batches"]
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
    class RROW1,RROW2,RROW3,RROW4 route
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
| **Fault Tolerance** | Graceful degradation with audit trail | `[FALLBACK]` vs `` every fetch; `AuditEvent` local log; UI always renders |
| **Usability** | Alert prioritisation + deduplication | Grouped CRITICAL > WARNING > INFO; same-type+product guard prevents spam |
| **Modifiability** | Strict layering | View never instantiates a Service; new metric = Notifier property + `ref.watch` |
| **Portability** | Runtime platform detection | `kIsWeb` at runtime; same `pubspec.yaml` for Android / iOS / Web |
| **Testability** | Riverpod dependency injection | `ProviderScope(overrides: [...])` replaces any provider without Notifier changes |

---

## 4. Implemented Features (IF)

### Overview

This section documents all features implemented in Sprint 2 with precise implementation details, source files, and course-requirement traceability.

---

### A. Phone Sensor — Camera (Barcode Scanner)

**Course requirement:** Use a phone sensor to provide core application functionality.
**Author:** Brayan Estiven Salcedo

InventarIA uses the device camera for real-time barcode scanning through a platform-adaptive architecture that routes to two independent implementations sharing identical product-lookup logic.

**Mobile (`ScanScreenMobile`):** `CameraController` initialises with `CameraLensDirection.back`, `ResolutionPreset.high`, `enableAudio: false`, and `ImageFormatGroup.nv21`. The `WidgetsBindingObserver` mixin manages lifecycle: `inactive → camera.dispose()`, `resumed → _initCamera()`.

Frame pipeline: (1) `_isProcessing` guard, (2) 500 ms throttle, (3) `InputImage.fromBytes`, (4) `BarcodeScanner.processImage` (EAN-13/8, Code-128/39, QR, UPC-A/E), (5) duplicate-scan guard, (6) `stopImageStream()` + `HapticManager.success()`, (7) `findProductByBarcode()` local search, (8) `OpenFoodFactsService.lookup()` if not found, (9) navigate to `ProductDetailScreen` or `AddProductScreen`.

**Scan overlay:** `_ScanOverlayPainter` draws a 260×260 cut-out with `PathFillType.evenOdd`. Corner brackets rendered in `AppColors.teaGreen` (`0xFFD6FFB7`). Torch toggle via `setFlashMode(FlashMode.torch)`.

**Web (`ScanScreenWeb`):** `TextField(TextInputType.number)` with auto-focused `FocusNode`. USB/BT scanners enumerate as HID keyboards sending keystrokes to the focused field. Same `OpenFoodFactsService.lookup()` path.

**Files:** `lib/screens/scan/scan_screen.dart` · `scan_screen_mobile.dart` · `scan_screen_web.dart`

---

### B. Type 2 Business Question — Restock Latency (BQ3)

**Course requirement:** Implement a feature that answers a Type 2 Business Question, displayed directly to users.
**Author:** Daniel Torres

*"For a user receiving a low-stock alert, how many days pass before they actually restock that specific product?"*

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef input    fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef phase    fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef decision fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef decay    fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px
    classDef output   fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px

    subgraph INPUTS["Inputs — RestockLatencyProvider"]
        direction TB
        ALERTS["LOW_STOCK / OUT_OF_STOCK alerts\nInventoryAlert.createdAt per productId"]
        MOVEMENTS["InventoryMovements type RESTOCK\nInventoryMovement.createdAt per productId"]
    end

    subgraph P1["Phase 1 — Historical Cycles"]
        direction TB
        P1A["For each alert: find first RESTOCK\nmovement.createdAt ≥ alert.createdAt"]
        P1B["delta = restock.createdAt − alert.createdAt\n(inDays)"]
        P1C["lastCycleDays = most recent delta\naverageDays = mean(all valid deltas)"]
        P1A --> P1B --> P1C
    end

    subgraph P2["Phase 2 — Recommendation"]
        direction TB
        P2A["deficitRatio = (minStock − quantity) / minStock\nclamped 0..1"]
        P2B["ratioDays = round(7 − deficitRatio × 6)\nclamped 1..7"]
        P2C{"SALE movements\nin last 14 days?"}
        P2D["daily = totalSold(14d) / 14.0\nvelocityDays = floor(qty / daily) clamped 0..30\nrecommendedDays = min(ratioDays, velocityDays)"]
        P2E["recommendedDays = ratioDays\n(no velocity data available)"]
        P2A --> P2B --> P2C
        P2C -->|"yes"| P2D
        P2C -->|"no"| P2E
    end

    subgraph P3["Phase 3 — Time Decay"]
        direction TB
        P3A["elapsedHours = now − product.lastUpdated"]
        P3B{"elapsedHours ≥ 12?"}
        P3C["reduction = elapsedHours ÷ 12\nadjustedDays = max(0, days − reduction)\neach 12 h removes 1 day from estimate"]
        P3D["days unchanged"]
        P3A --> P3B
        P3B -->|"yes"| P3C
        P3B -->|"no"| P3D
    end

    DISPLAY["'Reabastecer en X días'\nAlertCardRestockDaysV2 · ProductCardRestockDaysV2\nQty snapshot via RegExp from alert message string"]

    INPUTS --> P1 --> P2 --> P3 --> DISPLAY

    class ALERTS,MOVEMENTS input
    class P1A,P1B,P1C,P2A,P2B,P2D,P2E phase
    class P2C,P3B decision
    class P3A,P3C,P3D decay
    class DISPLAY output
```

`AlertCardRestockDaysV2` freezes the quantity snapshot at alert send-time via `RegExp(r'tiene solo\s+(\d+)\s+uds\s+\(min:\s*(\d+)\)')`, decoupling the display from later product edits.

**Files:** `lib/providers/restock_latency_provider.dart` · `lib/models/inventory_movement.dart` · `lib/widgets/product_card_restock_days_v2.dart` · `lib/widgets/alert_card_restock_days_v2.dart`

---

### C. Context-Aware Service — Dynamic State Engine

**Course requirement:** Implement a context-aware service that adapts behaviour based on real-time data conditions.
**Author:** Brayan Estiven Salcedo

`ContextNotifier` (`Notifier<ContextState>`) watches both `inventoryProvider` and `authProvider` synchronously in `build()`. Every product change, alert update, or auth state change triggers a full `ContextState` recomputation — no manual invalidation required.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart LR
    classDef input   fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef compute fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef b1      fill:#EAF3DE,stroke:#27500A,color:#111,stroke-width:2px
    classDef b2      fill:#EAF3DE,stroke:#3B6D11,color:#111,stroke-width:2px
    classDef b3      fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef b4      fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px
    classDef b5      fill:#F7C1C1,stroke:#791F1F,color:#111,stroke-width:2px
    classDef output  fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px

    subgraph INPUTS["Penalty Inputs — HealthScore.compute()"]
        direction TB
        I1["outOfStock / total × 40\ndominant factor"]
        I2["lowStock / total × 25"]
        I3["expiring / total × 20"]
        I4["unreadAlerts / 10\n.clamp(0, 15)"]
    end

    PENALTY["penalty =\nsum of all four terms"]
    SCORE["score = (100 − penalty)\n.clamp(0, 100).toInt()"]

    subgraph BANDS["Score Bands"]
        direction TB
        B1["≥ 85 → Excelente\n0xFF30D158"]
        B2["≥ 65 → Bueno\n0xFF34C759"]
        B3["≥ 45 → Regular\n0xFFFF9F0A"]
        B4["≥ 20 → Crítico\n0xFFFF453A"]
        B5["< 20 → Alerta Máxima\n0xFFFF2D55"]
    end

    RING["HomeScreen\nCustomPainter.drawArc\n(rect, −π/2, 2π × score/100,\nfalse, arcPaint)"]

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

**Insight engine (`_buildInsights`):**

| Priority | Trigger | Title | Route |
|----------|---------|-------|-------|
| `urgent` | `criticalProducts.isNotEmpty` | Productos Agotados | `restock` |
| `warning` | `warningProducts.isNotEmpty` | Stock Bajo | `products` |
| `warning` | `expiringProducts.isNotEmpty` | Productos por Vencer | `products` |
| `info` | `profitMargin < 10 && > 0` | Oportunidad de Margen | `products` |
| `positive` | all clear + `products.isNotEmpty` | Inventario Saludable | — |

**Files:** `lib/providers/context_provider.dart` · `lib/screens/home/home_screen.dart` · `lib/screens/notifications/notifications_screen.dart`

---

### D. Smart Feature — Automated Analytics Engine

**Course requirement:** Implement a smart feature providing automated insights without user intervention.
**Author:** Brayan Estiven Salcedo

`AnalyticsNotifier` declares `ref.watch(inventoryProvider)` in `build()` — both stock-level and category charts recompute automatically whenever products change, requiring zero user interaction.

- **`_buildStockLevelData`**: groups products by `category.label`, increments `inStock / lowStock / outOfStock` per bucket → `List<StockLevelData>`.
- **`_buildCategoryDistribution`**: counts products per `category.label`, computes `percentage = count/total×100`, sorted descending → `List<CategoryDistribution>`.
- **`_fetchSalesTrend`**: calls `GET /analytics/sales-trend?period=range.value`, falls back to `MockData.generateSalesData(days: range.days)` on failure.

| Chart | Config |
|-------|--------|
| `fl_chart LineChart` | Y-axis in millions (`${v}M`); area fill `DeepSpaceBlue → transparent` |
| `fl_chart BarChart` | 3 bars per category (green/amber/red); safe label truncation at 4 chars |
| `fl_chart PieChart` | 10-colour palette; percentage labels; `centerSpaceRadius: 40`; empty-state guard |

**Files:** `lib/providers/analytics_provider.dart` · `lib/screens/analytics/analytics_screen.dart` · `lib/models/analytics_data.dart`

---

### E. Product Trend Analysis

**Course requirement:** Smart feature — per-product trend indicator surfaced in the inventory list.
**Author:** Luis

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'fontSize': '14px', 'fontFamily': 'Arial',
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef screen  fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef notif   fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef cf      fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef model   fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px
    classDef widget  fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px

    PS["ProductsScreen · ProductDetailScreen\nProductCard with optional trendData param\nadditive — no structural change to existing card"]
    TN["TrendNotifier\nFutureProvider.family keyed by productId\nref.keepAlive() → 15 min in-session cache"]

    subgraph CF_TREND["Cloud Function — GET /analytics/product-trend/:id?days=30"]
        direction TB
        CF1["Query stockMovements\nlast 30 days for productId"]
        CF2["Group by calendar day\ncumulativeQuantity · dailySales"]
        CF3["Linear regression (least squares)\nslopePerDay"]
        CF4["slope > 0.5 → UP\nslope < −0.5 → DOWN\nelse → STABLE"]
        CF5["changePercent\n(sum last 15d − sum first 15d)\n/ sum first 15d × 100"]
        CF1 --> CF2 --> CF3 --> CF4 --> CF5
    end

    PTD["ProductTrendData\nproductId · slopePerDay · direction\nchangePercent · isSignificant (|%| > 10)"]

    subgraph BADGE["ProductTrendBadge — product_trend_badge.dart"]
        direction TB
        W1["UP → '↑ +X%' · 0xFF34C759"]
        W2["DOWN → '↓ −X%' · 0xFFFF443A"]
        W3["STABLE → '→ stable' · 0xFF8E8E93"]
        W4["isSignificant → border pulses\nAnimationController 1.5 s"]
        W5["loading → 40×20 skeleton"]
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
    'primaryTextColor': '#111111', 'lineColor': '#6B7280'
}}}%%
flowchart TD
    classDef screen  fill:#E6F1FB,stroke:#185FA5,color:#111,stroke-width:2px
    classDef notif   fill:#E1F5EE,stroke:#0F6E56,color:#111,stroke-width:2px
    classDef service fill:#FAEEDA,stroke:#854F0B,color:#111,stroke-width:2px
    classDef cf      fill:#EEEDFE,stroke:#534AB7,color:#111,stroke-width:2px
    classDef model   fill:#FCEBEB,stroke:#A32D2D,color:#111,stroke-width:2px

    SCREEN["AIAssistantScreen\nListView.builder — conversation history\nuser bubble right · assistant bubble left\nthinking animation (3 dots · isLoading)\nsuggested action chips · clear history dialog"]

    subgraph NOTIFIER["AIAssistantNotifier — ai_assistant_provider.dart"]
        direction TB
        N1["ref.watch(inventoryProvider)\nread-only observation"]
        N2["ref.watch(contextProvider)\nread-only observation"]
        N3["_buildInventoryContext(inv, ctx)\nproducts.length · criticalProducts\nwarningProducts · expiringProducts\nHealthScore · urgentAlerts\nsystem prompt in Spanish"]
    end

    LLM_SVC["LLMService — llm_service.dart\nPOST /ai/chat { messages, context }"]

    subgraph CF_AI["Cloud Function — POST /ai/chat"]
        direction TB
        CF1["conversation history\n+ inventory context string"]
        CF2["configured LLM provider"]
        CF3["Response\n{ reply: String, suggestedActions? }"]
        CF1 --> CF2 --> CF3
    end

    MSG["AIConversationMessage\nid · role (user / assistant / system)\ncontent · timestamp · isLoading\nsuggestedActions?\nSession does not persist across restarts"]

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

`AuthNotifier.build()` checks `_fbAuth.currentUser` on startup. If Firebase has an active session, it calls `fbUser.getIdToken()` to obtain a fresh JWT, restores `storeId` from `SharedPreferences`, and calls `ApiService.setAuth(idToken, storeId, uid)` — no re-login prompt required.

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
    'primaryTextColor': '#111111', 'lineColor': '#6B7280',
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
    Note over SU: name · email @ · password ≥ 8<br/>confirm match · storeName · isSignUpValid

    SU->>AN: signUp()

    rect rgb(15, 110, 86)
        Note over AN,CF: STEP 1 — Backend account creation
        AN->>CF: POST /auth/register { name, email, password,<br/>storeName, storeAddress?, storePhone? }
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

| Field | Required | Inline Validation |
|-------|----------|-------------------|
| Nombre completo | Yes | Non-empty |
| Correo electrónico | Yes | Contains `@` |
| Contraseña | Yes | `length >= 8` |
| Confirmar contraseña | Yes | `== password` |
| Nombre de la tienda | Yes | Non-empty |
| Dirección de la tienda | Optional | — |
| Teléfono de la tienda | Optional | `TextInputType.phone` |

**Files:** `lib/providers/auth_provider.dart` · `lib/screens/auth/signup_screen.dart`

---

### I. Settings Screen

**Course requirement:** User profile and store configuration accessible from the main navigation.
**Author:** Brayan Estiven Salcedo

Providers watched: `authProvider`, `storeProvider`, `settingsProvider`.

- **Profile:** user name, email, role — inline editing synced via `PATCH /auth/me`.
- **Store:** name, address, phone — optimistic update + background `PATCH /stores/{storeId}`.
- **Notifications:** three toggles persisted in `PersistenceService` (low-stock, expiry, daily summary).
- **Export:** `POST /exports` → Firebase Storage download URL.
- **Account:** `AlertDialog` confirmation before `AuthNotifier.logout()`.

**Files:** `lib/screens/settings/settings_screen.dart` · `lib/providers/settings_provider.dart`

---

### J. Full Backend Integration

**Course requirement:** Connect all features to a real production backend.
**Author:** Brayan Estiven Salcedo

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
| `/analytics/dashboard` | GET | `InventoryNotifier` | KPI stats |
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
| Phone sensor | Camera scanner: ML Kit, 7 symbologies, 500 ms throttle, lifecycle management, scan overlay | Brayan |  Done |
| Type 2 BQ (BQ3) | Restock latency: alert-to-restock days, 14-day velocity, time decay, regex snapshot | Daniel |  Done |
| Context-aware service | HealthScore (weighted penalty 0–100), ContextualInsight engine, dynamic greeting, pulsing badge | Brayan |  Done |
| Smart feature — analytics | Auto analytics: salesTrend%, profitMargin, stock×category, category distribution, reactive | Brayan |  Done |
| Smart feature — trend | Per-product trend badge: linear regression, up/down/stable, lazy loading, 15 min cache | Luis |  Done |
| Smart feature — AI | Conversational chat with inventory context, suggested action chips, thinking animation | Luis |  Done |
| Authentication | Firebase Auth + JWT + X-Store-Id + session restore + error mapping + password reset | Daniel |  Done |
| Registration | 7-field form + backend POST + inline validation + auto-login on success | Brayan |  Done |
| Settings screen | Profile, store data, notification toggles, export, logout with confirmation | Brayan |  Done |
| Backend integration | ApiService: parallel fetch, fallback chain, `_extractList`, `parseDate`, 15 s/8 s timeouts | Brayan |  Done |
| Data visualisation | fl_chart: LineChart + BarChart (safe truncation) + PieChart (10-colour) + empty-state guards | Brayan |  Done |
| Alert system | Dual-sourced (client + server), dedup, 3 client-side types, priority grouping, urgency badge | Brayan |  Done |
