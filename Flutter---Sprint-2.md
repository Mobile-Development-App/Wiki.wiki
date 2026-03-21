# Sprint 2 — Architecture, Analytics & Features

## Members
- Borbon Holguin, Luis Alfredo
- Torres Lopez, Daniel Felipe
- Salcedo Suarez, Brayan Estiven

**Team 27 · Flutter**

---

## Index

1. [Business Questions (BQs)](#1-business-questions-bqs)
2. [Analytics Pipeline (AP)](#2-analytics-pipeline-ap)
3. [Architectural Design (AD)](#3-architectural-design-ad)
4. [Implemented Features (IF)](#4-implemented-features-if)

---

## 1. Business Questions (BQs)


### Implemented Business Questions

| № | Business Question | Type | Rationale | View implemented |
|---|-------------------|------|-----------|-----------------|
| **BQ3** | For a user receiving a low-stock alert, how many days pass before they actually restock that specific product? | Type 2 | Surfacing restock latency directly to the user enables proactive inventory management, reducing stockouts before they occur. The RestockLatencyProvider pairs each low-stock alert against the next restock movement for the same product, computing a velocity-adjusted recommendation. | RestockScreen — "Reabastecer en X días" · AlertCardRestockDaysV2 |
| **BQ4** | Which products approaching expiration does the user prioritize after receiving a notification? | Type 2 | Showing expiring products with a day-by-day countdown lets users act before financial loss occurs, without manual tracking. The badge transitions from amber to red when 7 or fewer days remain. | RestockScreen (expiring section) · NotificationsScreen |
| **BQ6** | When a user manually corrects inventory, which products are adjusted and by how much? | Type 2 | Every write operation appends an AuditEvent to local storage, producing a per-product correction history available even offline. This gives store owners a traceable record of all inventory changes. | HomeScreen (insight engine) · PersistenceService audit log |
| **BQ9** | For stores acting on predictive restock suggestions, how does stockout frequency change? | Type 3 | The restock screen ranks products by urgency (quantity ascending) and suggests fill quantities. After restocking, dashboard KPIs reflect the reduction in out-of-stock count and active alerts in real time. | RestockScreen · HomeScreen (DashboardStats) |
| **BQ11** | What aggregated inventory demand trends can be shared with suppliers without exposing individual store data? | Type 4 | Category distribution is computed with no store-identifying fields — only category label, item count, and percentage. This forms an anonymised view suitable for supplier-facing trend reports. | AnalyticsScreen — PieChart (category distribution) |
| **BQ12** | Which product categories are consistently restocked fastest across multiple stores? | Type 4 | Grouping products by category and counting in-stock, low-stock, and out-of-stock items per group reveals which lines need the most attention. Cross-store aggregation is planned for Sprint 3. | AnalyticsScreen — BarChart (stock by category) |
| **BQ14** | For users with frequent manual corrections, which automated recommendations could reduce correction frequency? | Mixed | The insight engine flags products with a profit margin below 10% as an actionable "Oportunidad de Margen" card on the home screen, reducing the need for manual price corrections downstream. | HomeScreen — ContextualInsight card |



---

## 2. Analytics Pipeline (AP)

### Overview

InventarIA implements a hybrid analytics pipeline combining server-side aggregation (Firebase Cloud Functions) with client-side reactive computation (Riverpod AsyncNotifier). The pipeline flows through seven stages: Firestore collections → REST endpoints → network layer → domain models → notifiers → derived state → Flutter screens. Two paths — stock-by-category and category-distribution — bypass the network and are computed locally from the cached product list, guaranteeing those charts always render.

This analytics pipeline follows the standard data lifecycle—data collection, ingestion, integration, storage, computation, and visualization—adapted to a hybrid architecture. Firestore serves as the multi-tenant data source, Cloud Functions and REST endpoints handle backend aggregation, DTO mapping structures the data, Riverpod Notifiers provide reactive state management, computed properties generate derived analytics metrics, and Flutter screens deliver the final visualization to users.
<img width="1191" height="401" alt="business questions drawio (1)" src="https://github.com/user-attachments/assets/8da75199-7195-455f-99b0-7ce9f17cf40f" />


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
        INV["InventoryNotifier\nproducts · alerts · CRUD\ndashboardStats · MockData fallback"] ~~~ ANA["AnalyticsNotifier\nsalesData · salesTrend%\nstockLevels local · MockData fallback"] ~~~ CTX["ContextNotifier\nHealthScore 0–100\ninsights · greeting\nwatches inventoryProvider"]
        CACHE[("SharedPrefs\ntoken · audit log")]
    end

    subgraph STATE["6 · Derived State"]
        direction LR
        TS["totalSales\navg · orders"] ~~~ TR["salesTrend %\nhalf-period diff"] ~~~ SV["stockValue · profitMargin"]
        HS["HealthScore 0–100\nweighted penalty"] ~~~ IN["insights\nurgent / warning / info"] ~~~ DK["dashboardStats\ntotalProducts · lowStock · outOfStock"]
    end

    subgraph UI["7 · Flutter Screens — ConsumerWidget"]
        direction LR
        HOME["HomeScreen\nHealthScore · insights · KPIs"] ~~~ ANALYTICS["AnalyticsScreen\nLineChart · BarChart · PieChart"] ~~~ PRODUCTS["ProductsScreen\nlist · filter · CRUD"]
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

> **Local-only note:** The stock-by-category and category-distribution endpoints exist in the API constants file but currently return 404 from the backend. Both datasets are computed client-side by iterating the locally-cached product list, so those charts always render regardless of connectivity.

---

### 2.2 Stage Descriptions

#### Stage 1 — Data Sources (Firestore)

All collections are scoped to `/stores/{storeId}/`, enforcing multi-tenant isolation. Every backend query is filtered by the store identifier extracted from the request header.

| Collection | Key Analytics Fields |
|------------|---------------------|
| products | currentStock, minStock, costPrice, sellingPrice, categoryId, isDeleted, expirationDate |
| saleRecords | productId, quantity, unitPrice, totalAmount, createdAt |
| stockMovements | productId, type (SALE/RESTOCK/ADJUST), quantity, createdAt |
| alerts | type, priority, isRead, productId, createdAt |
| batches | expirationDate, remainingQty, purchaseCost |

#### Stage 2 — Backend Aggregation (Cloud Functions)

| Endpoint | Computation | Output |
|----------|-------------|--------|
| GET /analytics/dashboard | COUNT products, COUNT low-stock, SUM stock value, COUNT expiring | DashboardStats |
| GET /analytics/sales-trend | Group saleRecords by day, SUM totalAmount, COUNT orders | [SalesDataPoint] |
| GET /analytics/stock-by-category | Group by categoryId, count by StockStatus — 404 currently, computed locally | [StockLevelData] |
| GET /analytics/product-trend/:id | Linear regression on last 30 days of stock movements | ProductTrendData |
| GET /inventory/movements | Filter movements by productId, sort by date | [InventoryMovement] — BQ3 |
| POST /exports | Build PDF/CSV, upload to Firebase Storage | Download URL |

#### Stage 3 — Network Layer (ApiService)

ApiService is a singleton wrapping the HTTP package. It injects three headers on every authenticated call: a Firebase ID Token as a Bearer JWT, the store identifier, and the content type. All verbs carry a 15-second timeout; the external barcode lookup uses 8 seconds with no auth headers. Every call emits a structured debug log on entry and on response, forming the telemetry stream for BQ1 and BQ2.

#### Stage 4 — DTO Mapping

| Backend Field | Domain Field | Transformation |
|---------------|-------------|----------------|
| sellingPrice | salePrice | Renamed |
| currentStock | quantity | Renamed |
| isDeleted | isActive | Inverted |
| categoryId | category | Keyword matching via ProductCategory.fromCategoryId() |
| createdAt / timestamp / date | lastUpdated | Unified via ApiService.parseDate() |

#### Stage 5 — Notifiers + Fallback

InventoryNotifier fires three parallel requests on startup using Future.wait. Every fetcher follows an API-first, MockData fallback pattern — on any exception it logs a [FALLBACK] message and returns mock data, so the UI never shows an empty state. PersistenceService appends an AuditEvent locally on every write.

#### Stage 6 — Computed Properties

**AnalyticsState** — totalSales, averageDailySales, salesTrend (half-period percentage diff), totalOrders.

**HealthScore** — weighted penalty: out-of-stock × 40, low-stock × 25, expiring × 20, unread alerts clamped to 15. Score = (100 − penalty) clamped 0–100.

**Product** — profitMargin, stockValue, costValue, stockStatus, and isExpiringSoon are pure computed properties derived at read time and never stored.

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
    OK["200 OK — parse SalesDataPoint list"]
    FAIL["failure / empty\n[Analytics] FALLBACK logged"]
    MOCK["MockData.generateSalesData(days: range.days)"]
    STATE["AnalyticsState built\nsalesData · stockLevelData · categoryDistribution"]

    subgraph CHARTS["fl_chart renders"]
        direction TB
        CH1["LineChart — sales trend · Y-axis in M"]
        CH2["BarChart — stock by category · 3 bars green/amber/red"]
        CH3["PieChart — category distribution · 10-colour palette"]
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

Stock-level and category charts always render from local data. Only the sales-trend chart requires a network call and degrades gracefully to mock data on failure.

---

### 2.4 BQ-to-Data-Source Mapping

| Business Question | Primary Source | Secondary |
|-------------------|----------------|-----------|
| BQ3 — Restock delay | alerts, stockMovements | products |
| BQ4 — Expiry actions | alerts, saleRecords | batches |
| BQ6 — Manual corrections | stockMovements (ADJUST) | AuditEvent local |
| BQ9 — Stockout reduction | alerts (OUT_OF_STOCK) | stockMovements (RESTOCK) |
| BQ11 — Supplier trends | products aggregated by category | — |
| BQ12 — Restock velocity | stockMovements (RESTOCK) | products |
| BQ14 — Auto-corrections | stockMovements (ADJUST frequency) | AuditEvent |

## 3. Architectural Design (AD)

### Overview

InventarIA adopts a layered MVVM architecture with strict unidirectional dependency flow. The Flutter client uses MVVM + Repository + DTO patterns through Riverpod `AsyncNotifier`. The backend is built on Firebase Cloud Functions exposing a RESTful Express.js API over Cloud Firestore.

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

    OWNER["Store Owner / Employee"]

    subgraph APP["Flutter Application"]
        direction TB
        VIEWS["Views — Screens + Widgets\nConsumerWidget · ref.watch(provider)"]
        NOTIFIERS_B["Notifiers — AsyncNotifier / Notifier\nstate = AsyncData(fn(current))\nimmutable state + copyWith()"]
        INFRA["Infrastructure\nApiService · PersistenceService"]
        VIEWS -->|"ref.watch(provider)"| NOTIFIERS_B
        NOTIFIERS_B -->|"AsyncData / AsyncLoading / AsyncError"| VIEWS
        NOTIFIERS_B --> INFRA
    end

    subgraph FIREBASE["Firebase Platform"]
        direction LR
        AUTH_F["Firebase Auth\nJWT issuance · silent refresh"] ~~~ CF["Cloud Functions\nExpress.js · us-central1"] ~~~ FS["Cloud Firestore\n/stores/{storeId}/"] ~~~ STORAGE["Firebase Storage\nPDF / CSV exports"]
    end

    subgraph EXTERNAL["External Services"]
        direction LR
        OFF["Open Food Facts API\nbarcode → name, brand, image"] ~~~ MLKIT["google_mlkit_barcode_scanning\non-device · 7 symbologies"] ~~~ LLM["LLM API\nAI Assistant — Luis"]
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

**Rationale:** The diagram distinguishes three concentric zones of trust and dependency: the Flutter application (green), the Firebase platform (amber), and the external services (purple). This separation is intentional and drives key architectural decisions.

Firebase was chosen as the primary backend platform for three compounding reasons. First, Firebase Auth handles the full JWT lifecycle — issuance, signing, and silent refresh — without any custom server implementation, as shown by the `JWT issuance · silent refresh` annotation on the `AUTH_F` node; this means the team never has to manage token rotation logic, a common source of security vulnerabilities. Second, Firestore's document model maps directly to the store-scoped multi-tenant structure visible in the `/stores/{storeId}/` path on the `FS` node: each store is a self-contained document subtree, making data isolation a structural guarantee rather than a query-time filter that could be misconfigured. Third, Cloud Functions auto-scale with demand, eliminating the DevOps overhead of managing servers for what is fundamentally an intermittent workload — store owners open the app in bursts, not continuously.

The diagram also reveals why external services are connected with **dashed** lines rather than solid ones: their availability is not guaranteed, and the application must function without them. ML Kit (`on-device ML · no network`) processes barcodes entirely on the device, so it works regardless of internet connectivity. Open Food Facts is an enrichment layer — if it fails, the user can still register a product manually. This reflects the offline-first principle that governs the entire architecture.

The `X-Store-Id` header on every HTTPS call — visible in the `INFRA → FIREBASE` arrow — enforces multi-tenancy at the transport layer, ensuring no request can accidentally query another store's data even in the presence of a misconfigured backend query. The trade-off accepted here is Firebase vendor lock-in, which is acceptable given the project scope and the significant reduction in infrastructure complexity it provides.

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
        I1["ApiService\nBearer JWT · 15 s / 8 s · singleton"] ~~~ I2["PersistenceService\nSharedPrefs · AuditEvent log · singleton"] ~~~ I3["OpenFoodFactsService\nno auth · barcode lookup"] ~~~ I4["LLMService\nPOST /ai/chat"]
    end

    subgraph BACK["Firebase Platform"]
        direction LR
        B1["Firebase Auth"] ~~~ B2["Cloud Functions (Express.js)"] ~~~ B3["Cloud Firestore"] ~~~ B4["Firebase Storage"]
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

**Rationale:** The diagram makes a critical constraint explicit through the direction of its arrows: every dependency flows strictly downward, and no layer may skip a level. This is not a stylistic convention — it is the primary mechanism that controls complexity as the application grows.

The most immediate practical consequence is the gap between the Presentation layer and the Infrastructure layer: a `LoginScreen` or `ProductsScreen` holds no direct reference to `ApiService`. This means that when the HTTP client is swapped, upgraded, or replaced with a test double, zero screen code changes — the modification is contained entirely within the Infrastructure layer and is automatically transparent to all ten screens above it.

The Business Logic layer holds all Notifiers, where mutable application state lives. The layer beneath them — the Model layer — contains only `fromBackendJson()` / `toBackendJson()` methods and pure computed properties, with no state of its own. This separation provides a concrete benefit: if the backend renames a field (e.g., `sellingPrice` → `salePrice`, as shown in Section 3.3), only the DTO mapping method changes, and all Notifier logic operating on `salePrice` remains untouched. Without this boundary, a backend schema change would cascade through Notifiers and potentially into Views.

The Infrastructure layer hosts the four service singletons, each annotated with its specific responsibilities. The dual timeout values on `ApiService` (`15 s / 8 s`) — where the shorter timeout applies to the unauthenticated Open Food Facts calls — are configuration decisions that belong exclusively here. Notifiers invoke services; they do not hardcode endpoints or timeouts. Finally, the Firebase Platform is rendered as a separate, external tier rather than absorbed into Infrastructure because Firebase Auth, Cloud Functions, Firestore, and Storage are independently replaceable units — a future migration to a self-hosted backend would affect only the Infrastructure layer's outbound calls.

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
        VM5["_logAudit(action, entity)\nAuditEvent appended to PersistenceService"]
        VM6["_update(fn)\nstate = AsyncData(fn(state.value!))"]
    end

    subgraph MODEL["Model — Product"]
        direction TB
        M1["fromBackendJson(json)\nsellingPrice → salePrice · currentStock → quantity\nisDeleted → isActive (inverted)"]
        M2["profitMargin — (salePrice − costPrice) / costPrice × 100"]
        M3["stockStatus — qty ≤ 0 outOfStock · qty ≤ minStock lowStock · else inStock"]
        M4["isExpiringSoon — 0 < remaining.inDays ≤ 30"]
    end

    VIEW  -->|"observe — ref.watch"| VM
    VIEW  -->|"dispatch — ref.read.notifier"| VM
    VM    -->|"fromBackendJson / toBackendJson"| MODEL
    MODEL -->|"computed properties"| VM

    class V1,V2,V3 view
    class VM1,VM2,VM3,VM4,VM5,VM6 viewmodel
    class M1,M2,M3,M4 modelc
```

**Rationale:** The diagram exposes a design decision that is easy to underestimate: the View contains no logic, and the Model contains no mutable state. Every behavioural decision lives exclusively inside `InventoryNotifier`.

The View panel shows `ref.watch` calls to two independent providers (`contextProvider` and `inventoryProvider`). This means `HomeScreen` rebuilds only when one of those two slices of state changes — not on every state mutation anywhere in the app. This is a direct consequence of choosing Riverpod `AsyncNotifier` over `ChangeNotifier` or `Bloc`: `ref.watch()` creates an explicit, compiler-verifiable dependency graph, so the framework — not the developer — determines which widgets need to rebuild and when.

The ViewModel panel exposes the full responsibility of `InventoryNotifier`. The `build()` method uses `Future.wait` to fetch products, alerts, and dashboard data in parallel, rather than sequentially — a deliberate performance decision visible directly in the diagram. The `addProduct` method shows the optimistic update strategy: a `try/catch` wraps the API call, and regardless of its outcome, `_update(fn)` applies the state change locally. The `_generateAlerts` and `_logAudit` private methods demonstrate that alert generation and audit logging are Notifier responsibilities, not View or Service responsibilities.

The Model panel shows that `profitMargin`, `stockStatus`, and `isExpiringSoon` are computed properties derived at runtime from the product's raw fields. They are never stored in Firestore. This is a correctness guarantee: there is no risk of a stored `stockStatus` going stale after a restock operation, because the value is always computed fresh from the current `quantity`. The `fromBackendJson` mapping — which inverts `isDeleted` to `isActive` and renames `sellingPrice` to `salePrice` — confirms that the domain model is fully isolated from backend naming conventions.

Riverpod `AsyncNotifier` was selected over `ChangeNotifier` and `Bloc` because `ProviderScope` overrides allow any provider to be replaced with a test double in unit tests without modifying a single line of Notifier code, and `AsyncData` / `AsyncLoading` / `AsyncError` states are handled declaratively at the View layer with `.when()`, eliminating manual loading-flag management.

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
        FB-->>App: FirebaseUser
        App->>FB: fbUser.getIdToken()
        FB-->>App: idToken (JWT · Google-signed · short-lived)
        App->>CF: POST /auth/login { uid }
        Note over CF: validates uid · resolves storeId from Firestore
        CF-->>App: { uid, storeId, email, name, role }
        App->>SP: persist idToken · storeId · uid
        Note over App: All requests: Authorization Bearer + X-Store-Id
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

**Rationale:** The diagram separates the authentication lifecycle into two distinct flows — Login and Session Restore — because they solve fundamentally different problems and their failure modes differ entirely.

In the Login flow, the critical design decision is visible in steps 4 and 5: the app calls `fbUser.getIdToken()` rather than caching the UID alone. The ID Token is a short-lived, Google-signed JWT that the backend can verify cryptographically on every request without a round-trip to Firebase — a check that cannot be spoofed by a client-side manipulation. Step 6 (`POST /auth/login { uid }`) shows that Cloud Functions use the UID solely to resolve the `storeId` from Firestore; the actual security boundary is the JWT, not the UID. The `storeId` persisted in step 8 becomes the `X-Store-Id` header on every subsequent request, enforcing multi-tenancy at the infrastructure level rather than relying on application-layer filtering.

The Session Restore flow addresses a usability problem: store owners should never see a login screen simply because they reopened the app. Steps 11–16 show that the Firebase SDK silently refreshes an expired token with no user interaction. The app reads the cached `storeId` from `SharedPreferences` and reconstructs the full session without any network call beyond token refresh. This is only possible because the token is stored, not the password. If the token is absent or revocation has occurred, `currentUser` returns `null` and the app redirects to login — a clean, secure fallback that requires no additional session-invalidation logic.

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

    subgraph MOBILE["Mobile — ScanScreenMobile"]
        direction TB
        CAM["CameraController\nback · ResolutionPreset.high · NV21"]
        STREAM["startImageStream\nWidgetsBindingObserver lifecycle"]
        G1{"_isProcessing?"}
        G2{"< 500 ms since last frame?"}
        INPUT["InputImage.fromBytes\n(planes[0].bytes, NV21 metadata)"]
        SCAN["BarcodeScanner.processImage\nEAN-13 · EAN-8 · Code-128 · Code-39\nQR · UPC-A · UPC-E"]
        G3{"rawValue == _lastBarcode?"}
        STOP["stopImageStream()\nHapticManager.success()"]
        FIND{"findProductByBarcode\nO(n) local search"}
        OFF["OpenFoodFactsService.lookup\n8 s · no auth\nname · brand · image"]
        SKIP1(["skip — concurrent"])
        SKIP2(["skip — throttle"])
        SKIP3(["skip — duplicate"])

        CAM --> STREAM --> G1
        G1 -->|"yes"| SKIP1
        G1 -->|"no"| G2
        G2 -->|"yes"| SKIP2
        G2 -->|"no"| INPUT --> SCAN --> G3
        G3 -->|"yes"| SKIP3
        G3 -->|"no"| STOP --> FIND
        FIND -->|"not found"| OFF
    end

    subgraph WEB["Web — ScanScreenWeb"]
        direction TB
        TF["TextField — TextInputType.number\nFocusNode auto-requested"]
        HID["USB / BT scanner → HID keyboard\nkeystrokes to focused field"]
        SAME["OpenFoodFactsService.lookup\nidentical path to mobile"]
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

**Rationale:** The diagram encodes a two-tier identification strategy and a three-gate guard system that together solve the performance and correctness challenges of real-time barcode scanning on mobile hardware.

The three guard nodes (`_isProcessing?`, `< 500 ms since last frame?`, `rawValue == _lastBarcode?`) are not defensive boilerplate — each one addresses a specific failure mode. The concurrency guard (`_isProcessing?`) prevents a second ML Kit invocation from starting while the first is still running; without it, mid-range Android devices experience frame-processing queues that build up and cause visible lag. The 500 ms throttle ensures ML Kit processes at most two frames per second, reducing CPU load by roughly 80% compared to processing every camera frame at 30 fps. The duplicate guard (`rawValue == _lastBarcode?`) prevents the same barcode from triggering two navigations if the camera lingers on the same product.

The two-tier product identification strategy is visible in the `FIND` decision node: if the barcode matches a product already in local inventory, the user is taken directly to `ProductDetailScreen` with zero network calls. Only when the barcode is unknown does the flow proceed to `OpenFoodFactsService.lookup`, which pre-fills `AddProductScreen` with the product name, brand, and image — eliminating manual data entry for the majority of consumer goods. This tiered approach maximises identification speed for known products and minimises friction for new ones.

The Web subgraph demonstrates the Strategy pattern applied to platform differences: on the web, barcode scanners appear as HID keyboard devices and type digits into a focused `TextField`. The product-lookup logic after that point is identical to mobile — `OpenFoodFactsService.lookup` is called with the same parameters, and the same result screens are shown. This means the scanning feature requires no code duplication; only the input mechanism differs.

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
        TRIGGER["Product state changes\naddProduct · updateProduct · restockProduct · recordSale"]
        DEDUP{"same productId + type + isRead=false exists?"}
        subgraph TYPES["Alert types — addIfMissing()"]
            direction TB
            LOW["AlertType.lowStock · high priority"]
            OUT["AlertType.outOfStock · high priority"]
            EXP["AlertType.expiringSoon · medium priority"]
        end
        INSERT["alerts.insert(0, alert) — O(1) prepend"]
        SKIP_D(["skip — dedup guard"])
        TRIGGER --> DEDUP
        DEDUP -->|"no"| TYPES
        DEDUP -->|"yes"| SKIP_D
        TYPES --> INSERT
    end

    subgraph SERVER["Server-Side — Cloud Functions"]
        direction TB
        TRIG_STOCK["onStockChange trigger\nLOW_STOCK / OUT_OF_STOCK"]
        CRON_EXP["checkExpirations — daily cron\nEXPIRING_SOON ≤ now + 30 d"]
        CRON_DEAD["detectDeadStock — weekly cron\nDEAD_STOCK · 0 sales in 30 d"]
    end

    subgraph DISPLAY["Display Layer"]
        direction TB
        NOTIF_SCREEN["NotificationsScreen\nhigh → CRITICAL · medium → WARNING · low → INFO"]
        HOME_BADGE["HomeScreen urgency badge\nhasUrgentAction · pulsing scale 0.97→1.0"]
    end

    CLIENT --> DISPLAY
    SERVER --> DISPLAY

    class TRIGGER,DEDUP,LOW,OUT,EXP,INSERT client
    class TRIG_STOCK,CRON_EXP,CRON_DEAD server
    class NOTIF_SCREEN,HOME_BADGE display
    class SKIP_D skip
```

**Rationale:** The diagram makes explicit that alerts are generated from two independent sources — client and server — and converge only at the Display layer. This dual-source architecture is not redundancy; each source covers conditions the other cannot observe.

Client-side alert generation, shown in the green subgraph, is triggered synchronously whenever `InventoryNotifier` processes a product state change — whether `addProduct`, `updateProduct`, `restockProduct`, or `recordSale`. Because this runs inside the Notifier with no network call, alerts appear instantly regardless of connectivity. A store owner who registers a restock offline sees the `lowStock` alert disappear immediately — they do not wait for a sync to confirm the update. The `alerts.insert(0, alert)` O(1) prepend ensures that the most recent alert is always at the top of the list without requiring a full sort.

Server-side alert generation, shown in the red subgraph, covers three categories that the client cannot observe: `onStockChange` triggers fire when another device modifies stock for the same store, `checkExpirations` runs as a daily cron to catch products whose expiry date passes while the app is closed, and `detectDeadStock` runs weekly to surface products with zero sales in 30 days — a condition that requires historical sales data that the client does not hold locally. Without server-side alerts, a product expiring overnight would generate no notification until the app is opened and its `isExpiringSoon` computed property is evaluated.

The deduplication guard (`same productId + type + isRead=false exists?`) is critical in both paths. Stock levels frequently fluctuate around a threshold — for example, a product sold from 6 to 5 units when the minimum is 5 triggers a `lowStock` alert, but a subsequent manual adjustment from 5 to 6 and back to 5 should not generate a second alert while the first is still unread. Without the dedup guard, this oscillation would flood the `NotificationsScreen` with identical alerts, degrading trust in the notification system. The Display layer then maps alert priority to the user-facing severity labels `CRITICAL`, `WARNING`, and `INFO`, keeping the priority model independent of the display vocabulary.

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
        IN->>SP: _logAudit("Reabastecimiento", "+5")
        IN-->>RS: UI updates instantly
    end

    rect rgb(83, 74, 183)
        Note over IN,CF: BACKGROUND SYNC — fire and forget
        IN->>API: POST /inventory/movements { productId, RESTOCK, 5 }
        API->>CF: HTTPS · Bearer JWT · X-Store-Id
        alt success
            CF-->>API: 200 OK
            API-->>IN: synced to backend
        else failure
            CF-->>API: error / timeout
            API-->>IN: local change preserved
        end
    end
```

**Rationale:** The diagram separates the timeline into two coloured regions to make a key guarantee visible: the user's screen updates before any network call is initiated. This is not an implementation shortcut — it is a deliberate design choice driven by the real operational context of the target users.

Store owners and employees register restocks, record sales, and adjust stock levels under time pressure, often while serving customers. A UI that blocks on a network round-trip before reflecting a user action introduces 200–800 ms of latency on a good mobile connection, and indefinite delay or an error screen on a poor one. The green region (steps 3–6) shows that `product.copyWith()` is applied immediately to the local state, `state = AsyncData(...)` is emitted, and `RestockScreen` re-renders — all within a single synchronous Dart event loop tick.

The purple region (steps 7–13) shows the background sync as a fire-and-forget call. The `alt/else` branch is the most important part: on failure, the `else` branch notes that the local change is preserved. This means the Notifier does not roll back the optimistic state on sync failure. The reasoning is that in an inventory context, a locally registered restock almost certainly happened — the physical goods exist — so rolling back the UI would show incorrect stock data and potentially trigger false low-stock alerts. The audit log entry written in step 5 (`_logAudit("Reabastecimiento", "+5")`) provides a permanent, tamper-evident record of the intent regardless of whether the sync succeeds, enabling manual reconciliation if needed.

This pattern is applied consistently to all write operations — `addProduct`, `updateProduct`, `recordSale`, and `restockProduct` — making the entire application feel instant regardless of network conditions.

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

    CLIENT["Flutter Client — ApiService\nBearer JWT + X-Store-Id"]

    subgraph MW["Middleware Chain — Chain of Responsibility"]
        direction LR
        MW1["CORS"] --> MW2["JSON parser"] --> MW3["Auth — verifyIdToken"] --> MW4["Role guard\nOWNER / MANAGER / EMPLOYEE"]
    end

    subgraph ROUTES["Route Handlers"]
        direction TB
        RROW1["/auth — login · register · logout · /me ~~~ /products — GET · POST · PATCH · DELETE"]
        RROW2["/inventory — /movements · /adjust ~~~ /alerts — list · mark-read"]
        RROW3["/analytics — /dashboard · /sales-trend · /product-trend/:id ~~~ /ai/chat — AI assistant"]
        RROW4["/exports — PDF · CSV ~~~ /restock/suggestions ~~~ /batches"]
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

**Rationale:** The diagram reveals two structural decisions that determine how the backend scales in complexity and security: the middleware chain and the route grouping.

The middleware chain follows the Chain of Responsibility pattern with an enforced ordering that is not arbitrary. CORS must execute first because a rejected cross-origin request should never reach business logic. JSON parsing must precede authentication because the auth middleware needs to read the request body or headers as structured data. Auth (`verifyIdToken`) must precede the role guard because the role guard reads claims from the decoded token that the auth middleware attaches to the request context. If any middleware in the chain rejects a request, the chain stops — no handler code executes. This means authentication and authorisation failures are handled centrally, not scattered across individual route handlers. Adding a new endpoint automatically inherits the full security chain with no additional code.

The route grouping reflects a deliberate separation between read-heavy and write-heavy workloads. The `/analytics` group — `/dashboard`, `/sales-trend`, `/product-trend/:id` — is composed entirely of read operations against aggregated data, making it independently cacheable at the Cloud Functions level or via a CDN layer if needed. The `/inventory` and `/products` groups handle transactional writes that must reach Firestore immediately and cannot be cached. The `/exports` group encapsulates PDF and CSV generation, which are long-running operations that should be isolated from the latency-sensitive operational endpoints. This separation means future performance optimisations can target each group independently without affecting the others.

The Firestore schema at the bottom — five collections all nested under `/stores/{storeId}/` — confirms that every query in every route handler is automatically scoped to a single store. There is no application-level filter that could be forgotten; the path itself enforces the multi-tenancy boundary.

---

### 3.9 Design Patterns Summary

| Pattern | Implementation | Rationale |
|---------|---------------|-----------|
| **MVVM** | AsyncNotifier + ConsumerWidget + ref.watch() | Reactive graph eliminates manual invalidation |
| **Repository** | ApiService abstracts HTTP; PersistenceService abstracts SharedPreferences | Decouples notifiers from data sources; enables offline-first |
| **DTO** | fromBackendJson() / toBackendJson() on every model | Isolates domain model from backend schema changes |
| **Singleton** | ApiService.shared, PersistenceService.shared | Consistent auth token and audit log state across the app |
| **Observer** | ref.watch(inventoryProvider) in AnalyticsNotifier and ContextNotifier | Analytics and context rebuild automatically on product changes |
| **Strategy** | kIsWeb routes to ML Kit (mobile) or HID keyboard (web) | Same product-lookup logic on both platforms; no duplication |
| **Offline-First** | try API → catch → MockData + [FALLBACK] log | UI never shows empty data; failures are labelled |
| **Optimistic Update** | Local state updated before API outcome | Perceived instant performance during peak store hours |
| **Chain of Responsibility** | Express middleware: CORS → JSON → Auth → Role → Handler | Layered request validation with single responsibility per middleware |
| **Facade** | PersistenceService wraps SharedPreferences behind typed methods | Consumers never interact with raw storage; format isolated |

---

### 3.10 Quality Attribute Tactics

| Quality Attribute | Tactic | Implementation |
|-------------------|--------|----------------|
| **Performance** | Frame throttling + parallel fetch | ML Kit ≤ 1 frame / 500 ms; Future.wait for products, alerts, dashboard |
| **Reliability** | Offline-first + labelled fallback | Every fetcher: try API → catch → MockData + [FALLBACK] |
| **Security** | JWT + store scoping | Bearer token + store identifier on every request; backend token verification |
| **Accuracy** | Pure computed properties | profitMargin, stockStatus, isExpiringSoon derived at runtime — never stored |
| **Scalability** | Fine-grained reactivity | Only widgets watching a changed provider slice rebuild |
| **Fault Tolerance** | Graceful degradation with audit trail | [FALLBACK] / OK logs every fetch; AuditEvent local log; UI always renders |
| **Usability** | Alert prioritisation + deduplication | Grouped CRITICAL > WARNING > INFO; same-type guard prevents spam |
| **Modifiability** | Strict layering | View never instantiates a Service; new metric = Notifier property + ref.watch |
| **Portability** | Runtime platform detection | kIsWeb at runtime; same pubspec.yaml for Android / iOS / Web |
| **Testability** | Riverpod dependency injection | ProviderScope overrides replace any provider without modifying Notifier code |

## 4. Implemented Features (IF)

| # | Feature | Author | Course Requirement |
|---|---------|--------|-------------------|
| A | Camera barcode scanner — ML Kit (mobile) + HID keyboard (web) | Brayan | Phone sensor |
| B | Restock latency BQ3 — 3-phase algorithm surfaced in RestockScreen | Daniel | Type 2 BQ |
| C | Context-aware engine — HealthScore, insights, dynamic greeting | Brayan | Context-aware service |
| D | Automated analytics — reactive charts, salesTrend, category distribution | Brayan | Smart feature |
| E | Per-product trend badge — linear regression, up/down/stable | Luis | Smart feature |
| F | AI Assistant — conversational chat with inventory context | Luis | Smart feature |
| G | Authentication — Firebase Auth, JWT, session restore, error mapping | Daniel | Authentication |
| H | Registration — 7-field form, backend creation, auto-login | Brayan | Registration |


### A. Camera — Barcode Scanner

**Author:** Brayan Estiven Salcedo

On mobile, CameraController initialises with the rear lens at high resolution and NV21 format. The WidgetsBindingObserver mixin manages lifecycle. Frames pass through a concurrent-frame guard, a 500 ms throttle, and a duplicate-scan guard before being fed to ML Kit (7 symbologies: EAN-13/8, Code-128/39, QR, UPC-A/E). On a hit, the stream stops, haptic feedback fires, and the local product list is searched. If the barcode is unknown, Open Food Facts provides name, brand, and image to pre-fill the add-product form.

On web, a number-type text field with auto-focus receives keystrokes from USB/BT scanners enumerated as HID keyboards. Both platforms share the same product-lookup and Open Food Facts path.

**Files:** scan_screen.dart · scan_screen_mobile.dart · scan_screen_web.dart

---

### B. Restock Latency — BQ3

**Author:** Daniel Torres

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
        ALERTS["LOW_STOCK / OUT_OF_STOCK alerts\ncreatedAt per productId"]
        MOVEMENTS["InventoryMovements type RESTOCK\ncreatedAt per productId"]
    end

    subgraph P1["Phase 1 — Historical Cycles"]
        direction TB
        P1A["Find first RESTOCK after each alert"]
        P1B["delta = restock.createdAt − alert.createdAt (days)"]
        P1C["lastCycleDays · averageDays = mean(all deltas)"]
        P1A --> P1B --> P1C
    end

    subgraph P2["Phase 2 — Recommendation"]
        direction TB
        P2A["deficitRatio = (minStock − qty) / minStock · clamped 0..1"]
        P2B["ratioDays = round(7 − deficitRatio × 6) · clamped 1..7"]
        P2C{"SALE movements in last 14 days?"}
        P2D["velocityDays = floor(qty / daily) · min(ratioDays, velocityDays)"]
        P2E["recommendedDays = ratioDays"]
        P2A --> P2B --> P2C
        P2C -->|"yes"| P2D
        P2C -->|"no"| P2E
    end

    subgraph P3["Phase 3 — Time Decay"]
        direction TB
        P3A["elapsedHours = now − product.lastUpdated"]
        P3B{"≥ 12 h?"}
        P3C["reduction = elapsedHours ÷ 12\nadjustedDays = max(0, days − reduction)"]
        P3D["days unchanged"]
        P3A --> P3B
        P3B -->|"yes"| P3C
        P3B -->|"no"| P3D
    end

    DISPLAY["'Reabastecer en X días'\nAlertCardRestockDaysV2 · ProductCardRestockDaysV2"]

    INPUTS --> P1 --> P2 --> P3 --> DISPLAY

    class ALERTS,MOVEMENTS input
    class P1A,P1B,P1C,P2A,P2B,P2D,P2E phase
    class P2C,P3B decision
    class P3A,P3C,P3D decay
    class DISPLAY output
```

The alert card freezes the stock quantity at send-time by parsing it from the alert message string with a regex, decoupling the display from later product edits.

**Files:** restock_latency_provider.dart · inventory_movement.dart · product_card_restock_days_v2.dart · alert_card_restock_days_v2.dart

---

### C. Context-Aware Engine

**Author:** Brayan Estiven Salcedo

ContextNotifier watches both the inventory and auth providers synchronously. Every product change, alert update, or auth state change triggers a full ContextState recomputation with no manual invalidation.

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

    subgraph INPUTS["Penalty Inputs"]
        direction TB
        I1["outOfStock / total × 40"]
        I2["lowStock / total × 25"]
        I3["expiring / total × 20"]
        I4["unreadAlerts / 10 · clamp(0,15)"]
    end

    PENALTY["penalty = sum of four terms"]
    SCORE["score = (100 − penalty).clamp(0,100)"]

    subgraph BANDS["Score Bands"]
        direction TB
        B1["≥ 85 → Excelente · 0xFF30D158"]
        B2["≥ 65 → Bueno · 0xFF34C759"]
        B3["≥ 45 → Regular · 0xFFFF9F0A"]
        B4["≥ 20 → Crítico · 0xFFFF453A"]
        B5["< 20 → Alerta Máxima · 0xFFFF2D55"]
    end

    RING["HomeScreen\nCustomPainter arc\n−π/2 → 2π × score/100"]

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

The insight engine generates ranked cards: urgent (out-of-stock), warning (low stock, expiring), info (margin opportunity), and positive (all clear). The home screen banner shifts from a healthy blue gradient to a critical red border when urgent products exist.

**Files:** context_provider.dart · home_screen.dart · notifications_screen.dart

---

### D. Automated Analytics Engine

**Author:** Brayan Estiven Salcedo

AnalyticsNotifier watches the inventory provider, so stock-level and category charts recompute on every product change with zero user interaction. The sales trend is fetched from the backend and falls back to generated mock data on failure. Charts: LineChart (sales trend, Y-axis in millions), BarChart (3 bars per category: in-stock/low/out), PieChart (10-colour category distribution with centerSpaceRadius 40).

**Files:** analytics_provider.dart · analytics_screen.dart · analytics_data.dart

---

### E. Product Trend Badge

**Author:** Luis

Each product card shows a trend indicator computed from the last 30 days of stock movements via linear regression on the backend. A slope above 0.5 is UP, below −0.5 is DOWN, otherwise STABLE. Results are cached in-session for 15 minutes. The badge pulses when the change percentage exceeds 10%. Loading state shows a skeleton placeholder; the existing card structure is unchanged.

**Files:** trend_provider.dart · product_trend_data.dart · product_trend_badge.dart

---

### F. AI Assistant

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

    SCREEN["AIAssistantScreen\nconversation history · user/assistant bubbles\nthinking animation · action chips"]

    subgraph NOTIFIER["AIAssistantNotifier"]
        direction TB
        N1["ref.watch(inventoryProvider) — read-only"]
        N2["ref.watch(contextProvider) — read-only"]
        N3["_buildInventoryContext\nproducts · outOfStock · lowStock · expiring\nHealthScore · urgentAlerts → system prompt"]
    end

    LLM_SVC["LLMService — POST /ai/chat"]

    subgraph CF_AI["Cloud Function — /ai/chat"]
        direction TB
        CF1["conversation history + context"] --> CF2["LLM provider"] --> CF3["reply + suggestedActions?"]
    end

    MSG["AIConversationMessage\nrole · content · isLoading · suggestedActions"]

    SCREEN --> NOTIFIER --> LLM_SVC --> CF_AI --> MSG --> SCREEN

    class SCREEN screen
    class N1,N2,N3 notif
    class LLM_SVC service
    class CF1,CF2,CF3 cf
    class MSG model
```

The assistant receives a live inventory snapshot as a system prompt on each session. Tapping a suggested action chip dispatches directly to the relevant notifier or navigates to the relevant screen. Session history does not persist across restarts.

**Files:** ai_assistant_provider.dart · ai_conversation_message.dart · ai_assistant_screen.dart · llm_service.dart

---

### G. Authentication

**Author:** Daniel Torres

On startup, AuthNotifier checks for an existing Firebase session. If found, it obtains a fresh token silently and restores the cached store identifier — no re-login prompt. Firebase error codes are mapped to user-friendly Spanish messages. Logout clears the Firebase session, local storage, and resets the auth state.

**Files:** auth_provider.dart · login_screen.dart

---

### H. Registration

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

    User->>SU: 7-field form + accept terms
    SU->>AN: signUp()

    rect rgb(15, 110, 86)
        Note over AN,CF: STEP 1 — Backend account creation
        AN->>CF: POST /auth/register { name, email, password, storeName, ... }
        CF-->>AN: { uid, storeId, role }
    end

    rect rgb(83, 74, 183)
        Note over AN,FB: STEP 2 — Firebase session
        AN->>FB: signInWithEmailAndPassword
        FB-->>AN: FirebaseUser → getIdToken → JWT
    end

    rect rgb(133, 79, 11)
        Note over AN,SP: STEP 3 — Persist session
        AN->>SP: setAuth(idToken, storeId, uid)
    end

    AN-->>SU: isAuthenticated → HomeScreen
```

