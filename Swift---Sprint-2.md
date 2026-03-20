# Business Questions (BQs)

## Overview

This document defines the business questions that InventarIA's analytics system is designed to answer. Each question is classified by type following the course taxonomy, and includes a rationale explaining why the question is relevant and how the system answers it using collected data.

---

## Type 1 — App Telemetry

These questions evaluate the technical performance and reliability of the application itself.

| ID | Question | Rationale |
|----|----------|-----------|
| BQ1 | What is the average response latency between the iOS client sending an API request and receiving the parsed response from Firebase Cloud Functions? | Measures end-to-end system performance. The `APIClient` logs request duration, and Cloud Functions measure processing time. High latency degrades user experience during peak store hours (QS1). |
| BQ2 | Which app screens generate the most frequent crashes or unhandled errors for users? | Crash reports captured via `AppEvent` telemetry identify unstable screens. Prioritizing fixes for high-crash views (e.g., `ScanView` during barcode processing) directly improves reliability (QS9). |

---

## Type 2 — Direct User Experience Improvement

These questions produce insights that are **displayed directly to the user** inside the app to improve their daily inventory decisions.

| ID | Question | Rationale |
|----|----------|-----------|
| BQ3 | For a user receiving a low-stock alert, how many days pass before they actually restock that specific product? | Displayed in `RestockView` as "average restock delay." Helps the user understand their own response time and motivates faster action. Computed by comparing the `Alert.createdAt` timestamp (type `LOW_STOCK`) against the next `StockMovement` of type `RESTOCK` for the same product. |
| BQ4 | Which products approaching their expiration date does the user prioritize for sale or removal after receiving an InventarIA notification? | Shown in the expiration section of `RestockView`. The system tracks which products flagged as `EXPIRING_SOON` are later sold (via `SaleRecord`) vs. wasted. This feedback loop helps users see if they are acting on alerts effectively. |
| BQ5 | Which screens or quick actions does a specific user interact with most during their peak business hours? | Used to personalize the `HomeView` dashboard. If a user primarily uses barcode scanning between 9–12 AM, the system can surface the Scan shortcut more prominently. Derived from `AppEvent` timestamps grouped by hour. |
| BQ6 | When a user manually corrects inventory after a sale or restock, which specific products are adjusted and by how much? | Displayed in product detail as "recent corrections." Helps users identify products with recurring discrepancy patterns — potentially indicating theft, miscounting, or supplier shortages. Based on `StockMovement` entries of type `ADJUSTMENT`. |

---

## Type 3 — Feature Analysis

These questions evaluate how specific application features perform and inform development prioritization.

| ID | Question | Rationale |
|----|----------|-----------|
| BQ7 | How does barcode scanning (`CameraService` + `VNDetectBarcodesRequest`) compare to manual product entry in terms of inventory accuracy over a 30-day period? | Products created via `BARCODE_SCAN` vs. `MANUAL` registration are tracked separately. Downstream "error signals" (later edits, duplicate merges, stock adjustments) are compared to determine which method produces cleaner data. Informs whether to invest further in AI recognition. |
| BQ8 | Which analytical features (alerts, restock suggestions, sales charts, export reports) are accessed regularly by active users, and which are rarely used? | `AppEvent` entries for screens like `AnalyticsView`, `RestockView`, and `NotificationsView` are counted weekly. Features with low engagement may need UX improvements or removal. Guides Sprint 3 feature prioritization. |
| BQ9 | For stores that enable predictive restock suggestions, how does the frequency of stockout events change compared to their baseline before activation? | Compares `OUT_OF_STOCK` alert counts in the 30 days before vs. after the user starts following restock suggestions. Validates whether the smart restock feature (FS1) delivers measurable value. |
| BQ10 | Which feature requests or pain points are most commonly reported across user accounts? | Aggregated from support interactions and telemetry drop-off patterns. Identifies the highest-impact improvements for future sprints. |

---

## Type 4 — Benefits from Data

These questions extract value from aggregated data that can be shared externally or monetized.

| ID | Question | Rationale |
|----|----------|-----------|
| BQ11 | What aggregated inventory demand trends can be identified across similar small retail stores that could be safely shared with suppliers without exposing individual store data? | Category-level demand velocity (e.g., "beverages restock 2.3× per week across stores in Bogotá") can be shared with suppliers as market intelligence. Individual store identity is stripped before aggregation. Supports the marketplace commission revenue model. |
| BQ12 | Which product categories are consistently restocked fastest across multiple stores, and how can suppliers use this information to optimize distribution? | Identifies high-turnover categories regionally. Suppliers can pre-position inventory closer to demand hotspots. Privacy-preserving: data is aggregated at category + region level. |

---

## Type Mixed — UX + Features + Business Value

These questions span multiple dimensions and connect user experience to business outcomes.

| ID | Question | Rationale |
|----|----------|-----------|
| BQ13 | At which points in the restocking workflow (alert → restock list → review → confirm → record) does the user spend the most time or abandon the flow? | Funnel analysis using `AppEvent` timestamps across `NotificationsView` → `RestockView` → product detail → confirmation. Identifies UX friction points that delay purchasing decisions. High-dropout steps may benefit from UI simplification or could represent high-value interaction points for supplier integrations. |
| BQ14 | For users with frequent manual stock corrections, which automated recommendations could reduce their correction frequency and increase workflow efficiency? | Combines `StockMovement` (ADJUSTMENT type frequency) with `AppEvent` (time spent on corrections) to identify candidates for automation — such as suggesting quantity corrections after sales patterns or flagging recurring discrepancy products for cycle counting. |

---

## Summary

| Type | Count | Focus |
|------|-------|-------|
| Type 1 — Telemetry | 2 | System performance and reliability |
| Type 2 — UX Improvement | 4 | Insights shown directly to users |
| Type 3 — Feature Analysis | 4 | Evaluating feature effectiveness |
| Type 4 — Data Benefits | 2 | Aggregated insights for external value |
| Mixed | 2 | Cross-cutting UX + business optimization |
| **Total** | **14** | |


# Analytics Pipeline (AP)

## Overview

InventarIA implements a **hybrid analytics pipeline** that combines server-side aggregation (Firebase Cloud Functions querying Firestore) with client-side computed properties (Swift ViewModels). This architecture ensures that users receive actionable insights even when operating offline, while maintaining the ability to perform complex cross-document aggregations on the backend.

---

## End-to-End Pipeline Diagram

```mermaid
flowchart TD
    subgraph DATA_SOURCES["1 · Data sources"]
        direction LR
        FS_PRODUCTS[("Firestore\nproducts")]
        FS_SALES[("Firestore\nsaleRecords")]
        FS_MOVEMENTS[("Firestore\nstockMovements")]
        FS_ALERTS[("Firestore\nalerts")]
        FS_BATCHES[("Firestore\nbatches")]
        FS_EVENTS[("Firestore\nappEvents")]
    end

    subgraph BACKEND_AGG["2 · Backend aggregation · Cloud Functions"]
        direction LR
        AGG_DASHBOARD["Dashboard KPIs\nsum, count, filter"]
        AGG_TREND["Sales Trend\ngroup by day, sum"]
        AGG_STOCK["Stock by Category\ngroup by category"]
        AGG_MARGINS["Margin Analysis\navg margin per SKU"]
        AGG_EXPORT["Export Generator\nPDF / CSV builder"]
    end

    subgraph REST_API["3 · REST API layer"]
        direction LR
        EP1["/analytics/dashboard"]
        EP2["/analytics/sales-trend"]
        EP3["/analytics/stock-by-category"]
        EP4["/analytics/margins"]
        EP5["/exports"]
    end

    subgraph IOS_NETWORK["4 · iOS network layer"]
        direction LR
        API_CLIENT["APIClient\nBearer token + X-Store-Id"]
        API_RESPONSE["APIResponse‹T›\nJSON parsing"]
    end

    subgraph DTO_LAYER["5 · DTO mapping"]
        direction LR
        DTO_DASH["DashboardDTO\n→ DashboardStats"]
        DTO_TREND["SalesTrendItemDTO\n→ SalesDataPoint"]
        DTO_STOCK["StockByCategoryDTO\n→ StockLevelData"]
        DTO_EXPORT["ExportResponseDTO\n→ fileUrl"]
    end

    subgraph REPO_LAYER["6 · Repository + cache"]
        direction LR
        REPO["AnalyticsRepository"]
        CACHE[("PersistenceService\nJSON file cache")]
        NET_MON{"NetworkMonitor\nisConnected?"}
    end

    subgraph VM_LAYER["7 · ViewModel computed properties"]
        direction LR
        VM_TOTAL["totalSales\nΣ salesData.sales"]
        VM_AVG["averageDailySales\ntotal / days"]
        VM_TREND["salesTrend %\n2nd half vs 1st half"]
        VM_ORDERS["totalOrders\nΣ salesData.orders"]
    end

    subgraph VIEW_LAYER["8 · SwiftUI views"]
        direction LR
        HOME["HomeView\nKPI cards + badge counts"]
        ANALYTICS["AnalyticsView\nLine / Bar / Pie charts"]
        RESTOCK["RestockView\nPrioritized product list"]
    end

    DATA_SOURCES --> BACKEND_AGG
    BACKEND_AGG --> REST_API
    REST_API --> IOS_NETWORK
    IOS_NETWORK --> DTO_LAYER
    DTO_LAYER --> REPO_LAYER
    REPO_LAYER --> VM_LAYER
    VM_LAYER --> VIEW_LAYER

    NET_MON -->|offline| CACHE
    CACHE -->|cached data| VM_LAYER
```

### Rationale

The pipeline is split into 8 stages to enforce **separation of concerns** and **testability**. Each stage has a single responsibility: Firestore stores raw events, Cloud Functions aggregate, the API serializes, DTOs map field names, Repositories handle connectivity, ViewModels compute derived metrics, and Views render. This design allows any stage to be replaced independently (e.g., swapping Firestore for PostgreSQL would only affect stages 1–2).

---

## Stage-by-Stage Description

### Stage 1 — Data Sources (Firestore)

Raw operational data is stored in Firestore collections scoped under `/stores/{storeId}/`. Key collections:

| Collection | Documents | Key Fields |
|------------|-----------|------------|
| `products` | ~100–2,000 per store | `currentStock`, `minStock`, `costPrice`, `sellingPrice`, `categoryId` |
| `saleRecords` | Grows daily | `productId`, `quantity`, `unitPrice`, `totalAmount`, `createdAt` |
| `stockMovements` | Grows daily | `productId`, `type`, `quantity`, `reason`, `createdAt` |
| `alerts` | Generated by triggers | `type`, `priority`, `isRead`, `productId` |
| `batches` | Per product | `expirationDate`, `remainingQty`, `purchaseCost` |
| `appEvents` | Root-level telemetry | `screen`, `action`, `durationMs`, `timestamp` |

**Rationale:** Firestore's document model allows fast reads scoped to a single store. Subcollections under `/stores/{storeId}/` provide natural data isolation and simplify security rules.

### Stage 2 — Backend Aggregation (Cloud Functions)

Cloud Functions query Firestore and compute aggregated metrics that would be expensive to calculate on the client:

| Function | Input | Computation | Output |
|----------|-------|-------------|--------|
| Dashboard KPIs | `products` collection | `COUNT(*)`, `COUNT(currentStock <= minStock)`, `COUNT(currentStock == 0)`, `SUM(currentStock * costPrice)` | `DashboardDTO` |
| Sales Trend | `saleRecords` + query param `days` | Group by `createdAt` day, `SUM(totalAmount)`, `COUNT(*)` | `[SalesTrendItemDTO]` |
| Stock by Category | `products` + `categories` | Group by `categoryId`, `SUM(currentStock)` | `[StockByCategoryDTO]` |
| Margin Analysis | `products` | `AVG((sellingPrice - costPrice) / sellingPrice * 100)` grouped by category | `[MarginDTO]` |
| Export | All collections | Build structured PDF/CSV, upload to Firebase Storage | `ExportResponseDTO` with download URL |

**Rationale:** Aggregations run server-side to avoid transferring thousands of raw documents to the client. Cloud Functions scale automatically and keep the mobile app thin.

### Stage 3 — REST API Layer

All analytics endpoints require authentication (`Bearer` token) and store scoping (`X-Store-Id` header):

```
GET /analytics/dashboard         → DashboardDTO
GET /analytics/sales-trend?days=30  → [SalesTrendItemDTO]
GET /analytics/stock-by-category → [StockByCategoryDTO]
GET /analytics/margins           → [MarginDTO]
POST /exports { format, dateRange } → ExportResponseDTO
```

**Rationale:** A dedicated `/analytics/` namespace isolates read-heavy analytical queries from write-heavy operational endpoints (`/products`, `/sales`), enabling independent scaling and caching strategies.

### Stage 4 — iOS Network Layer

`APIClient.swift` handles:
- URL construction from `APIConfig.baseURL` + `APIEndpoint.path`
- Header injection: `Authorization: Bearer {idToken}`, `X-Store-Id: {storeId}`
- Response parsing: tries `APIResponse<T>` wrapper first, falls back to direct `T` decoding
- Error handling: posts `.authTokenExpired` notification on HTTP 401

**Rationale:** Centralized networking through a singleton prevents token management duplication and provides a single point for retry logic and error mapping.

### Stage 5 — DTO Mapping

DTOs handle the impedance mismatch between backend and frontend naming conventions:

| Backend Field | DTO Field | Domain Field | Transformation |
|---------------|-----------|--------------|----------------|
| `sellingPrice` | `sellingPrice` | `salePrice` | Renamed |
| `currentStock` | `currentStock` | `quantity` | Renamed |
| `isDeleted` | `isDeleted` | `isActive` | Inverted boolean |
| `createdAt` | `FirestoreTimestamp` | `Date` | `_seconds` → `Date(timeIntervalSince1970:)` |
| `id` (String) | `id` | `UUID` | `UUID(uuidString:)` with deterministic fallback |

**Rationale:** DTOs isolate the domain model from backend schema changes. If the backend renames `sellingPrice` to `price`, only `ProductDTO.swift` changes — zero impact on ViewModels or Views.

### Stage 6 — Repository + Cache

`AnalyticsRepository` implements the **offline-first** pattern:

```swift
func fetchDashboard() async throws -> DashboardStats {
    guard networkMonitor.isConnected else {
        // Compute locally from cached products
        let products = PersistenceService.shared.loadProducts()
        return DashboardStats(totalProducts: products.count, ...)
    }
    let dto: DashboardDTO = try await apiClient.request(.analyticsDashboard)
    return dto.toDomain()
}
```

**Rationale:** Small retailers in Colombia may operate with unreliable connectivity. Computing KPIs from cached products ensures the dashboard is never empty, even without internet.

### Stage 7 — ViewModel Computed Properties

`AnalyticsViewModel` derives metrics from raw data points:

| Property | Formula | Purpose |
|----------|---------|---------|
| `totalSales` | `salesData.reduce(0) { $0 + $1.sales }` | Total revenue in period |
| `averageDailySales` | `totalSales / salesData.count` | Daily average |
| `salesTrend` | `((secondHalf - firstHalf) / firstHalf) * 100` | Growth percentage |
| `totalOrders` | `salesData.reduce(0) { $0 + $1.orders }` | Transaction count |

**Rationale:** These are pure computed properties with no side effects, making them trivially testable and reactive — SwiftUI re-renders automatically when `salesData` changes via `@Published`.

### Stage 8 — SwiftUI Views

| View | Data Source | Visualization |
|------|-------------|---------------|
| `HomeView` | `InventoryViewModel.dashboardStats` | 4 KPI cards (total products, low stock, out of stock, inventory value) |
| `AnalyticsView` | `AnalyticsViewModel.salesData` | Line chart (sales trend), bar chart (stock by category), pie chart (category distribution) |
| `RestockView` | `InventoryViewModel.restockNeeded` | Prioritized list sorted by lowest stock, with suggested quantities |

**Rationale:** Each view consumes a single ViewModel via `@EnvironmentObject`, maintaining a clear one-to-one mapping that simplifies debugging and testing.

---

## Offline Analytics Fallback

```mermaid
flowchart LR
    A["User opens\nAnalyticsView"] --> B{"NetworkMonitor\nisConnected?"}
    B -->|Yes| C["Fetch from\nCloud Functions"]
    B -->|No| D["Load from\nPersistenceService cache"]
    C --> E["Parse DTOs\n→ Domain Models"]
    D --> F["Compute KPIs\nlocally from\ncached products"]
    E --> G["AnalyticsViewModel\ncomputed properties"]
    F --> G
    G --> H["SwiftUI renders\ncharts + KPIs"]
```

### Rationale

The offline fallback computes a degraded but still useful analytics view from cached product data. Dashboard KPIs (total products, low stock count, out of stock count, inventory value) can be derived entirely from the local product cache without needing sales history. This ensures the app remains functional during connectivity outages — a critical requirement for small Colombian retail stores that may have intermittent internet (QS2).

---

## Data Flow for Business Questions

```mermaid
flowchart LR
    subgraph TYPE1["Type 1: Telemetry"]
        BQ1["BQ1: API latency"]
        BQ2["BQ2: Crash screens"]
    end
    subgraph TYPE2["Type 2: UX"]
        BQ3["BQ3: Restock delay"]
        BQ5["BQ5: Peak screens"]
    end
    subgraph TYPE3["Type 3: Features"]
        BQ7["BQ7: Scan vs manual"]
        BQ8["BQ8: Feature usage"]
    end

    DB_EVENTS[("appEvents")] --> TYPE1
    DB_ALERTS[("alerts")] --> TYPE2
    DB_MOVEMENTS[("stockMovements")] --> TYPE2
    DB_EVENTS --> TYPE2
    DB_EVENTS --> TYPE3
    DB_PRODUCTS[("products")] --> TYPE3
```

### Rationale

Each business question maps to one or more Firestore collections. Type 1 questions rely exclusively on the `appEvents` telemetry collection. Type 2 questions combine `alerts` with `stockMovements` to measure user response times. Type 3 questions cross-reference `appEvents` (feature usage) with `products` (data quality outcomes). This mapping ensures that every business question is answerable from data the system already collects — no additional instrumentation is needed.

# Architectural Design (AD)

## Overview

InventarIA follows a **layered architecture** with clear separation between presentation, business logic, data access, and external services. The iOS client uses **MVVM + Repository + DTO** patterns, while the backend is built on **Firebase Cloud Functions** exposing a RESTful API over **Cloud Firestore**.

This document describes every architectural decision with its supporting rationale, organized by diagram.

---

## 1. System Context Diagram

```mermaid
graph TB
    USER["👤 Store Owner / Employee"]
    
    subgraph IOS_APP["iOS Application"]
        SWIFTUI["SwiftUI Views"]
        VIEWMODELS["ViewModels"]
        REPOS["Repositories"]
        CACHE["Local Cache\n(PersistenceService)"]
    end

    subgraph FIREBASE["Firebase Platform"]
        AUTH["Firebase Auth"]
        FUNCTIONS["Cloud Functions\n(Express/Node.js)"]
        FIRESTORE[("Cloud Firestore")]
        STORAGE["Firebase Storage"]
        FCM["Cloud Messaging"]
    end

    subgraph EXTERNAL["External Services"]
        OPENAI["OpenAI Vision API\n(gpt-4o-mini)"]
        VISION["Apple Vision\nFramework"]
    end

    USER --> SWIFTUI
    SWIFTUI --> VIEWMODELS
    VIEWMODELS --> REPOS
    REPOS --> FUNCTIONS
    REPOS --> CACHE
    REPOS --> AUTH
    FUNCTIONS --> FIRESTORE
    FUNCTIONS --> STORAGE
    FUNCTIONS --> FCM
    IOS_APP --> VISION
    IOS_APP -.->|optional| OPENAI
```

### Rationale

The system uses **Firebase as a unified backend platform** rather than a custom server deployment. This decision was driven by three factors: (1) Firebase Auth provides production-grade email/password authentication with zero custom implementation; (2) Cloud Firestore offers real-time listeners that could enable multi-device sync in future sprints; (3) Cloud Functions auto-scale with demand, eliminating DevOps overhead for a student team of six. The trade-off is vendor lock-in, which is acceptable for the scope and timeline of an academic project.

---

## 2. Layered Architecture Diagram

```mermaid
graph TD
    subgraph PRESENTATION["Presentation Layer"]
        V1["LoginView"]
        V2["HomeView"]
        V3["ProductsView"]
        V4["ScanView"]
        V5["RestockView"]
        V6["AnalyticsView"]
        V7["SettingsView"]
        V8["NotificationsView"]
    end

    subgraph BUSINESS["Business Logic Layer"]
        VM1["AuthViewModel"]
        VM2["InventoryViewModel"]
        VM3["AnalyticsViewModel"]
        VM4["StoreViewModel"]
        VM5["SettingsViewModel"]
    end

    subgraph DATA["Data Access Layer"]
        R1["AuthRepository"]
        R2["ProductRepository"]
        R3["AnalyticsRepository"]
        R4["AlertRepository"]
        R5["SalesRepository"]
        R6["StoreRepository"]
    end

    subgraph INFRA["Infrastructure Layer"]
        API["APIClient"]
        PERSIST["PersistenceService"]
        CAM["CameraService"]
        AI["AIRecognitionService"]
        NET["NetworkMonitor"]
    end

    PRESENTATION --> BUSINESS
    BUSINESS --> DATA
    DATA --> INFRA
```

### Rationale

The four-layer architecture enforces **unidirectional dependency flow**: Views depend on ViewModels, ViewModels depend on Repositories, Repositories depend on Infrastructure. No layer may skip a level (e.g., a View never calls `APIClient` directly). This constraint prevents spaghetti dependencies and ensures that replacing `APIClient` with a mock for testing requires changes only in the Infrastructure layer. The separation also enables the **offline-first pattern** — Repositories check `NetworkMonitor.isConnected` and transparently fall back to `PersistenceService` without any ViewModel awareness.

---

## 3. MVVM Pattern Diagram

```mermaid
graph LR
    subgraph VIEW["View (SwiftUI)"]
        PV["ProductsView\n@EnvironmentObject"]
    end

    subgraph VIEWMODEL["ViewModel (ObservableObject)"]
        IVM["InventoryViewModel\n@Published products\n@Published alerts\n@Published isLoading\n@MainActor"]
    end

    subgraph MODEL["Model (Domain)"]
        PM["Product\nstruct, Codable\ncomputed: margin, stockStatus"]
    end

    subgraph REPO["Repository"]
        PR["ProductRepository\nfetchProducts()\ncreateProduct()"]
    end

    PV -->|"reads @Published"| IVM
    PV -->|"calls methods"| IVM
    IVM -->|"owns"| PM
    IVM -->|"delegates data access"| PR
    PR -->|"returns [Product]"| IVM
```

### Rationale

MVVM was selected over MVC and VIPER for three reasons specific to SwiftUI: (1) SwiftUI's `@Published` + `ObservableObject` protocol is a native fit for the ViewModel role — no third-party binding libraries needed; (2) `@EnvironmentObject` injection eliminates manual dependency wiring that VIPER would require; (3) `@MainActor` annotation on all ViewModels guarantees thread-safe `@Published` mutations, preventing runtime crashes from background thread UI updates. The addition of the Repository layer below the ViewModel (not part of vanilla MVVM) isolates data access concerns and enables the offline cache strategy.

---

## 4. Repository Pattern + Offline-First Diagram

```mermaid
flowchart TD
    VM["InventoryViewModel\nloadData()"] --> REPO["ProductRepository"]
    
    REPO --> CHECK{"NetworkMonitor\nisConnected?"}
    
    CHECK -->|"Yes (online)"| API_CALL["APIClient.request(.products)"]
    CHECK -->|"No (offline)"| CACHE_READ["PersistenceService\n.loadProducts()"]
    
    API_CALL --> DTO["ProductDTO[]"]
    DTO --> MAP[".toDomain()\nmapping"]
    MAP --> DOMAIN["[Product]"]
    DOMAIN --> CACHE_WRITE["PersistenceService\n.saveProducts()"]
    CACHE_WRITE --> RETURN["Return to ViewModel"]
    
    CACHE_READ --> RETURN
    
    RETURN --> VM_UPDATE["@Published products\nUI updates reactively"]
```

### Rationale

The Repository pattern serves as a **seam** between the ViewModel's business logic and the data source. This design was chosen specifically to support **offline-first operation** (QS2) — a critical requirement for small Colombian retail stores that may experience intermittent connectivity. The implementation follows a **cache-then-network** strategy: `InventoryViewModel.loadData()` first loads cached products from `PersistenceService` for instant UI rendering, then dispatches a background `Task` to fetch fresh data from the API. This ensures the user never sees an empty screen, even on first load after connectivity loss. `PersistenceService` uses `FileManager` + `Codable` JSON serialization, chosen over Core Data for simplicity and over UserDefaults for capacity (products can exceed the 512KB UserDefaults limit).

---

## 5. DTO Mapping Pattern Diagram

```mermaid
flowchart LR
    subgraph BACKEND["Backend (Firebase)"]
        JSON["JSON Response\nsellingPrice: 4500\ncurrentStock: 23\nisDeleted: false\ncreatedAt: {_seconds: ...}"]
    end

    subgraph DTO["DTO Layer"]
        PDTO["ProductDTO\nsellingPrice: Double\ncurrentStock: Int\nisDeleted: Bool?\ncreatedAt: FirestoreTimestamp?"]
    end

    subgraph DOMAIN["Domain Model"]
        PROD["Product\nsalePrice: Double\nquantity: Int\nisActive: Bool\nlastUpdated: Date"]
    end

    JSON -->|"JSONDecoder"| PDTO
    PDTO -->|".toDomain()"| PROD

    style JSON fill:#f9f,stroke:#333
    style PDTO fill:#bbf,stroke:#333
    style PROD fill:#bfb,stroke:#333
```

### Rationale

The DTO pattern was introduced to solve four concrete impedance mismatches between the Firebase backend and the iOS domain model: (1) **Field renaming** — the backend uses `sellingPrice` and `currentStock` while the UI-facing model uses `salePrice` and `quantity`; (2) **Boolean inversion** — backend stores `isDeleted` (positive deletion flag) while the domain model uses `isActive` (positive availability flag); (3) **Timestamp conversion** — Firestore returns `{_seconds, _nanoseconds}` objects that must become Swift `Date` instances; (4) **ID type conversion** — backend uses String UUIDs that must be parsed into Swift `UUID` with a deterministic fallback for non-standard formats. Without DTOs, these transformations would be scattered across ViewModels and Repositories, creating maintenance hazards when the backend schema evolves.

---

## 6. Authentication Flow Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant LV as LoginView
    participant AVM as AuthViewModel
    participant AR as AuthRepository
    participant FA as Firebase Auth
    participant API as Cloud Functions
    participant FS as Firestore

    U->>LV: Enter email + password
    LV->>AVM: login()
    AVM->>AR: login(email, password)
    AR->>FA: signIn(withEmail, password)
    FA-->>AR: FirebaseUser + uid
    AR->>FA: getIDToken()
    FA-->>AR: JWT idToken
    AR->>API: POST /auth/login {uid}
    API->>FS: Lookup user + store
    FS-->>API: User + Store data
    API-->>AR: AuthResponseDTO
    AR->>AR: APIClient.setAuthToken(idToken)
    AR->>AR: APIConfig.storeId = response.storeId
    AR->>AR: PersistenceService.saveUser()
    AR-->>AVM: User domain model
    AVM->>AVM: isAuthenticated = true
    AVM-->>LV: UI navigates to MainTabView
```

### Rationale

The authentication flow is **dual-layered**: Firebase Auth handles credential verification and JWT issuance, while the backend's `/auth/login` endpoint associates the Firebase UID with the application's store and role data. This separation ensures that (1) passwords are never handled by our custom backend — Firebase Auth manages hashing, brute-force protection, and token refresh; (2) the backend can enforce **role-based access control** (OWNER/MANAGER/EMPLOYEE) that Firebase Auth alone cannot express; (3) the JWT token is stored via `APIClient` and injected into all subsequent API calls as `Authorization: Bearer {token}`. Session persistence uses `PersistenceService` to cache the user profile, enabling instant session restoration on app relaunch without requiring a network call (the `restoreSession()` method validates the cached token in the background).

---

## 7. Barcode Scanning + AI Recognition Diagram

```mermaid
flowchart TD
    CAM["📷 AVCaptureSession\nCamera feed"] --> VN_BARCODE["VNDetectBarcodesRequest\nEAN-13, UPC-E, QR,\nCode-128, etc."]
    CAM --> VN_OCR["VNRecognizeTextRequest\nSpanish + English"]

    VN_BARCODE --> FOUND{"Barcode\ndetected?"}
    FOUND -->|Yes| LOOKUP["Product lookup\nin local inventory"]
    FOUND -->|No| VN_OCR
    
    VN_OCR --> TEXT_FOUND{"Text\nrecognized?"}
    TEXT_FOUND -->|Yes| SEARCH["Search products\nby name match"]
    TEXT_FOUND -->|No| AI_OPTION{"AI Recognition\nenabled?"}

    AI_OPTION -->|Yes| OPENAI["OpenAI Vision API\ngpt-4o-mini\n~$0.002/image"]
    AI_OPTION -->|No| MANUAL["Manual entry\nAddProductView"]

    OPENAI --> SUGGESTION["Product suggestion\nname + category\nconfidence score"]
    
    LOOKUP --> RESULT["Product found\n→ update stock"]
    SEARCH --> RESULT
    SUGGESTION --> CONFIRM["User confirms\nor edits suggestion"]
    CONFIRM --> RESULT
    MANUAL --> RESULT
```

### Rationale

The barcode scanning system uses a **two-tier recognition strategy** to maximize product identification success rate while minimizing cost. **Tier 1 (free, on-device):** Apple Vision Framework provides `VNDetectBarcodesRequest` supporting 10+ barcode symbologies and `VNRecognizeTextRequest` for OCR — both run entirely on-device with zero API cost and ~200ms latency. **Tier 2 (paid, optional):** OpenAI Vision API (gpt-4o-mini) is offered as a fallback for products that lack barcodes or legible text. At ~$0.002 per image, it provides ~85% accuracy for product identification from photos. The two-tier approach ensures the app remains fully functional without any external API dependency (addressing cost concerns for small retailers), while offering enhanced recognition for users willing to enable it. This directly supports the CAS (Context-Aware Service) requirement by using the device camera as a sensor.

---

## 8. Alert Generation System Diagram

```mermaid
flowchart TD
    subgraph TRIGGERS["Alert triggers"]
        T1["Stock change\nquantity ≤ minStock"]
        T2["Stock depleted\nquantity = 0"]
        T3["Expiration approaching\nwithin 30 days"]
        T4["Backend triggers\n(scheduled functions)"]
    end

    subgraph CLIENT["Client-side (InventoryViewModel)"]
        GEN["generateAlerts(for: product)"]
        DEDUP["Deduplication check\nsame product + type + unread?"]
        LOCAL["Insert alert locally\nalerts.insert(alert, at: 0)"]
    end

    subgraph SERVER["Server-side (Cloud Functions)"]
        CRON_EXP["checkExpirations\ndaily cron"]
        CRON_DEAD["detectDeadStock\nweekly cron"]
        TRIGGER_STOCK["onStockChange\nFirestore trigger"]
    end

    subgraph TYPES["Alert types"]
        LOW["LOW_STOCK\n⚠️ WARNING"]
        OUT["OUT_OF_STOCK\n🔴 CRITICAL"]
        EXP["EXPIRING_SOON\n⚠️ WARNING"]
        DEAD["DEAD_STOCK\nℹ️ INFO"]
    end

    T1 --> GEN
    T2 --> GEN
    T3 --> GEN
    GEN --> DEDUP
    DEDUP -->|"not duplicate"| LOCAL
    LOCAL --> TYPES

    T4 --> CRON_EXP
    T4 --> CRON_DEAD
    T4 --> TRIGGER_STOCK
    CRON_EXP --> EXP
    CRON_DEAD --> DEAD
    TRIGGER_STOCK --> LOW
    TRIGGER_STOCK --> OUT
```

### Rationale

Alert generation is **dual-sourced** (client + server) to provide the best user experience under all connectivity conditions. **Client-side alerts** are generated in `InventoryViewModel.generateAlerts(for:)` immediately when product data changes, ensuring instant feedback even offline. A deduplication check prevents alert spam by verifying no existing unread alert of the same type exists for the same product. **Server-side alerts** are generated by Firestore triggers (`onStockChange`) and scheduled Cloud Functions (`checkExpirations` daily, `detectDeadStock` weekly) to catch conditions that the client might miss — such as expiration dates passing while the app is closed. Alert prioritization follows the **QS10 quality scenario**: alerts are grouped by urgency (CRITICAL > WARNING > INFO) and presented in a summarized "Action Center" view to prevent notification overload.

---

## 9. Optimistic Update Pattern

```mermaid
sequenceDiagram
    participant U as User
    participant VM as InventoryViewModel
    participant CACHE as PersistenceService
    participant API as ProductRepository
    participant BE as Cloud Functions

    U->>VM: addProduct(product)
    VM->>VM: products.append(product)
    Note over VM: UI updates instantly
    VM->>CACHE: saveProducts(products)
    Note over CACHE: Persisted locally
    VM->>API: Task { createProduct(product) }
    Note over API: Background async
    API->>BE: POST /products
    alt Success
        BE-->>API: 201 Created
        Note over API: Local state already correct
    else Failure (offline/error)
        Note over API: Local change persists
        Note over API: Will retry on next sync
    end
```

### Rationale

The optimistic update pattern is used for all write operations (add, update, delete products; record sales; mark alerts as read). The motivation is **perceived performance**: small store owners operate under time pressure during peak hours and cannot wait 500–2000ms for a network round-trip before seeing their action reflected in the UI. By updating local state immediately and syncing in the background, the app feels instant. The trade-off is potential temporary inconsistency between client and server, which is acceptable for inventory operations where eventual consistency is sufficient. If the background sync fails (e.g., offline), the local change persists in `PersistenceService` and the user is notified via `isOfflineMode` banner.

---

## 10. Backend API Architecture

```mermaid
graph TD
    subgraph CLIENT["iOS Client"]
        AC["APIClient\nURLSession\nBearer + X-Store-Id"]
    end
    subgraph GATEWAY["Cloud Functions Entry"]
        EXPRESS["Express.js Router\nCORS, JSON parsing"]
        AUTH_MW["Auth Middleware\nverifyIdToken()"]
        ROLE_MW["Role Guard\ncheck OWNER/MANAGER/EMPLOYEE"]
    end
    subgraph ROUTES["Route Handlers"]
        R_AUTH["/auth"]
        R_PRODUCTS["/products"]
        R_SALES["/sales"]
        R_INVENTORY["/inventory"]
        R_ALERTS["/alerts"]
        R_ANALYTICS["/analytics"]
        R_EXPORTS["/exports"]
        R_RESTOCK["/restock"]
    end
    subgraph FIRESTORE_DB["Firestore"]
        C_PRODUCTS[("products")]
        C_SALES[("saleRecords")]
        C_MOVEMENTS[("stockMovements")]
        C_ALERTS[("alerts")]
        C_BATCHES[("batches")]
    end
    AC --> EXPRESS
    EXPRESS --> AUTH_MW
    AUTH_MW --> ROLE_MW
    ROLE_MW --> ROUTES
    ROUTES --> FIRESTORE_DB
```

### Rationale

The backend uses Express.js inside Firebase Cloud Functions to provide a familiar REST API surface. The middleware chain follows the **chain of responsibility** pattern: every request passes through CORS → JSON parsing → auth token verification → role-based access check before reaching the route handler. This architecture was chosen over direct Firestore client access for three reasons: (1) **Security** — Firestore security rules alone cannot express complex business logic like "adjustment > threshold requires MANAGER approval" (FS4); (2) **Aggregation** — analytics queries that span multiple collections are more efficient when run server-side; (3) **Abstraction** — the REST API provides a stable contract that decouples the iOS app from the database schema, allowing backend schema evolution without app updates.

---

## 11. Deployment Architecture

```mermaid
graph LR
    subgraph DEV["Development"]
        XCODE["Xcode 15+\nSwiftUI Previews"]
        EMULATORS["Firebase Emulators\nAuth + Firestore + Functions"]
    end

    subgraph CI["Build"]
        XCODEGEN["XcodeGen\nproject.yml → .xcodeproj"]
        SPM["Swift Package Manager\nFirebase SDK v11.0.0"]
    end

    subgraph PROD["Production"]
        APPSTORE["iOS App\n(not yet published)"]
        CF["Cloud Functions\nus-central1"]
        FS_PROD[("Firestore\nproduction")]
        STORAGE_PROD["Firebase Storage\nexport files"]
    end

    DEV --> CI
    CI --> PROD
```

### Rationale

**XcodeGen** generates the `.xcodeproj` from a declarative `project.yml` file. This eliminates `.xcodeproj` merge conflicts in Git — a major pain point for a 6-person team committing to the same repository. **Swift Package Manager** is used over CocoaPods because Firebase SDK v11+ has full SPM support, removing the need for a `Podfile` and reducing build complexity. **Firebase Emulators** enable local development without consuming production quotas, supporting the team's rapid iteration cycle during sprint development.

---

## 12. Design Patterns Summary

| Pattern | Implementation | Files | Rationale |
|---------|---------------|-------|-----------|
| **MVVM** | `ObservableObject` + `@Published` + `@EnvironmentObject` | All ViewModels (5) + All Views | Native SwiftUI fit; `@MainActor` guarantees thread safety |
| **Repository** | Abstraction over API + Cache | `*Repository.swift` (6 files) | Decouples ViewModels from data sources; enables offline-first |
| **DTO** | Backend↔Domain field mapping | `*DTO.swift` (5 files) | Isolates schema changes; handles field renaming and type conversion |
| **Singleton** | `static let shared` | `APIClient`, `PersistenceService`, `NetworkMonitor`, `AIRecognitionService` | Consistent state for auth tokens, cache, connectivity |
| **Observer** | `@Published` + `NotificationCenter` | All ViewModels; `APIClient` ↔ `AuthViewModel` | Reactive UI updates; cross-cutting event propagation (token expiry) |
| **Offline-First** | Cache → Network → Cache update | Repositories + PersistenceService | Critical for unreliable connectivity in target market |
| **Optimistic Update** | Local update → background sync | `InventoryViewModel` write methods | Perceived instant performance during peak store hours |
| **Chain of Responsibility** | Middleware stack | Express → Auth → RoleGuard → Handler | Layered request processing with single responsibility per middleware |

---

## 13. Quality Attribute Tactics

| Quality Attribute | Tactic | Implementation | QS Reference |
|-------------------|--------|----------------|--------------|
| **Performance** | Cache-first loading | `PersistenceService` serves cached data while API fetches in background | QS1 |
| **Reliability** | Offline-first + local persistence | `NetworkMonitor` detection → `PersistenceService` fallback | QS2 |
| **Security** | Firebase Auth + role guards | JWT tokens + `X-Store-Id` scoping + role-based middleware | QS3, QS6 |
| **Accuracy** | Computed properties with validation | `Product.margin`, `Product.stockStatus` are derived, not stored | QS4 |
| **Consistency** | Firestore transactions | Backend uses `runTransaction()` for stock updates to prevent race conditions | QS5 |
| **Fault tolerance** | Graceful degradation | Offline mode banner, cached data, session restore on crash | QS9 |
| **Usability** | Alert prioritization | Alerts grouped by CRITICAL > WARNING > INFO, smart deduplication | QS10 |
| **Maintainability** | XcodeGen + SPM | Declarative project config eliminates merge conflicts | QS11 |
| **Internationalization** | Language settings | `SettingsViewModel.language` + Spanish-first UI with English support | QS12 |

# List of Implemented Features (IF)

## Overview

This document catalogs all features implemented in InventarIA as of Sprint 2 (MS7). Each feature is described with its implementation details, the source files involved, and the course requirement it satisfies.

---

## A. Phone Sensor — Camera (Barcode Scanner + AI Recognition)

**Course requirement:** Use a phone sensor to provide functionality.

### Implementation

InventarIA uses the device camera for barcode scanning and product recognition through two services:

**CameraService.swift** manages `AVCaptureSession` with the rear camera and processes frames through Apple Vision Framework:

- `VNDetectBarcodesRequest` — Detects barcodes in real-time with support for 10+ symbologies: EAN-13, EAN-8, UPC-E, Code-128, Code-39, QR, DataMatrix, PDF-417, ITF-14, and Codabar.
- `VNRecognizeTextRequest` — Performs OCR in Spanish and English for products without barcodes.

**AIRecognitionService.swift** provides a two-tier recognition pipeline:

| Tier | Engine | Cost | Confidence | Latency |
|------|--------|------|------------|---------|
| 1 (default) | Apple Vision Framework | Free | ~65% | ~200ms |
| 2 (optional) | OpenAI Vision API (gpt-4o-mini) | ~$0.002/image | ~85% | ~1.5s |

**ScanView.swift** presents:
- Live camera preview with scanning animation overlay
- Automatic duplicate detection against existing inventory
- Flash toggle for low-light environments
- Confidence score display for AI recognition results

**Permissions:** `NSCameraUsageDescription` and `NSPhotoLibraryUsageDescription` declared in `project.yml`.

### Files
`Services/CameraService.swift`, `Services/AIRecognitionService.swift`, `Views/Scan/ScanView.swift`

---

## B. Type 2 Business Question — Restock Prioritization

**Course requirement:** Implement a feature that answers a Type 2 business question (directly improves user experience).

**Business question answered:** *"For a user receiving a low-stock alert, which products should they restock first and how much should they order?"*

### Implementation

`RestockView.swift` combined with `InventoryViewModel.restockNeeded` provides an intelligent restock recommendation system:

**Filtering logic:**
```swift
var restockNeeded: [Product] {
    products.filter { $0.quantity <= $0.minStock && $0.isActive }
        .sorted { $0.quantity < $1.quantity }
}
```

**Features:**
- Products needing restock are sorted by lowest stock first (highest urgency)
- Auto-calculated suggested restock quantity: `max(minStock - quantity, 0)`
- Priority badges (#1, #2, #3) with color coding (red for critical, orange for urgent, yellow for moderate)
- Estimated purchase cost calculation per product and total
- Dedicated section for products expiring within 30 days
- One-tap restock action syncs to backend via `POST /inventory/movements` with type `RESTOCK`

### Files
`Views/Restock/RestockView.swift`, `ViewModels/InventoryViewModel.swift` (restockNeeded computed property, restockProduct method)

---

## C. Context-Aware Service — Dynamic Alert System

**Course requirement:** Implement a context-aware service that adapts behavior based on data conditions.

### Implementation

The alert system generates contextual notifications that adapt based on real-time inventory state. Alerts are generated both client-side (instant, offline-capable) and server-side (comprehensive, scheduled).

**Client-side generation** in `InventoryViewModel.generateAlerts(for:)`:

| Condition | Alert Type | Priority | Trigger |
|-----------|-----------|----------|---------|
| `quantity <= minStock` | `lowStock` | HIGH | Product stock drops below minimum threshold |
| `quantity == 0` | `outOfStock` | HIGH | Product completely depleted |
| Expiration within 30 days | `expiringSoon` | MEDIUM | `product.isExpiringSoon` returns true |

**Smart deduplication:** Before creating an alert, the system checks if an unread alert of the same type already exists for the same product. This prevents alert spam when stock levels fluctuate around the threshold.

**Server-side generation** via Cloud Functions:
- `onStockChange` Firestore trigger — Creates `LOW_STOCK` and `OUT_OF_STOCK` alerts when `currentStock` field changes
- `checkExpirations` daily cron — Scans all batches for approaching expiration dates
- `detectDeadStock` weekly cron — Flags products with zero sales in the last 30 days

**Alert model** supports 7 types (`lowStock`, `outOfStock`, `expiringSoon`, `expired`, `priceChange`, `newProduct`, `restock`) across 3 priority levels (`high`, `medium`, `low`), each with a distinct icon and color.

**Dynamic badge counts** displayed in `HomeView` dashboard and `NotificationsView` tab badge.

### Files
`Models/Alert.swift`, `ViewModels/InventoryViewModel.swift` (generateAlerts method), `Views/Notifications/NotificationsView.swift`, `Views/Home/HomeView.swift`, `Views/Components/AlertCardView.swift`

---

## D. Smart Feature — Automated Analytics Engine

**Course requirement:** Implement a smart feature that provides automated insights.

### Implementation

`AnalyticsViewModel.swift` provides automated financial and operational analytics computed from inventory data:

**Computed metrics:**

| Metric | Formula | Purpose |
|--------|---------|---------|
| `totalSales` | `salesData.reduce(0) { $0 + $1.sales }` | Total revenue in selected period |
| `averageDailySales` | `totalSales / salesData.count` | Average daily revenue |
| `salesTrend` | `((secondHalf - firstHalf) / firstHalf) * 100` | Growth/decline percentage |
| `totalOrders` | `salesData.reduce(0) { $0 + $1.orders }` | Transaction count |
| `profitMargin` | `((salePrice - costPrice) / costPrice) * 100` | Per-product margin |
| `stockValue` | `salePrice * quantity` | Real-time inventory valuation |

**Visualizations** (iOS 16+ Charts framework):
- Line chart: Sales trend over time
- Bar chart: Stock levels by category
- Pie/donut chart: Category distribution by value

**Time range selector:** 7 days, 30 days, 90 days, 1 year — each triggers a new backend request with the corresponding `days` parameter.

**Export functionality:** Users can generate PDF or CSV reports via `POST /exports`, which are built server-side and uploaded to Firebase Storage. The app receives a download URL.

### Files
`ViewModels/AnalyticsViewModel.swift`, `Views/Analytics/AnalyticsView.swift`, `Models/AnalyticsData.swift`, `Models/DTOs/AnalyticsDTO.swift`, `Services/Repositories/AnalyticsRepository.swift`

---

## E. Authentication — Firebase Auth with Backend Role System

**Course requirement:** Implement user authentication.

### Implementation

Authentication uses Firebase Auth SDK for credential management combined with a custom backend for role-based access control:

**Login flow:**
1. Firebase Auth `signIn(withEmail:password:)` — Verifies credentials
2. `getIDToken()` — Obtains JWT for API authorization
3. `POST /auth/login { uid }` — Backend associates UID with store and role
4. `APIClient.setAuthToken(idToken)` — Stored for subsequent requests
5. `PersistenceService.saveUser()` — Cached for session restoration

**Sign-up flow:**
1. `POST /auth/register { email, password, name, storeName }` — Creates Firebase user + Firestore store document
2. Automatic sign-in after registration

**Session management:**
- User profile cached in `PersistenceService` for instant app launch without network
- Token refresh handled automatically by Firebase SDK
- `.authTokenExpired` notification (posted by `APIClient` on 401 response) triggers `AuthViewModel.handleTokenExpired()` which attempts refresh or forces logout

**Role-based access:**
- Three roles: `OWNER`, `MANAGER`, `EMPLOYEE`
- Backend middleware validates role on every request
- UI adapts based on `currentUser.role`

**Navigation routing** in `ContentView.swift`:
```
Onboarding (first launch) → Login → MainTabView
```
Controlled by `authViewModel.hasCompletedOnboarding` and `authViewModel.isAuthenticated`.

### Files
`ViewModels/AuthViewModel.swift`, `Services/Repositories/AuthRepository.swift`, `Views/Auth/LoginView.swift`, `Views/Auth/SignUpView.swift`, `Views/Auth/ForgotPasswordView.swift`, `Models/User.swift`, `Models/DTOs/UserDTO.swift`

---

## F. External Services (beyond authentication)

**Course requirement:** Use external services different from authentication.

### F.1 Backend REST API — Firebase Cloud Functions

The app communicates with a backend API deployed at:
```
https://us-central1-inventaria-app-ae5ce.cloudfunctions.net/api
```

**40+ endpoints** organized by domain: `/auth`, `/products`, `/sales`, `/inventory`, `/alerts`, `/analytics`, `/exports`, `/restock`.

All requests include:
- `Authorization: Bearer {firebaseIdToken}` — Authentication
- `X-Store-Id: {storeId}` — Multi-tenant store scoping
- `Content-Type: application/json`

Responses follow a standard wrapper:
```json
{
  "success": true,
  "data": { ... },
  "pagination": { "page": 1, "limit": 20, "total": 847 }
}
```

### F.2 Cloud Firestore — NoSQL Database

All application data is stored in Cloud Firestore with collections scoped under `/stores/{storeId}/`. Key collections: `products`, `saleRecords`, `stockMovements`, `alerts`, `batches`, `purchaseLists`, `reservations`, `auditLogs`.

### F.3 OpenAI Vision API — Product Recognition

Optional AI-powered product identification using `gpt-4o-mini`:
- Receives a product photo captured by the camera
- Returns a suggested product name, category, and confidence score
- Cost: approximately $0.002 per image
- Implemented in `AIRecognitionService.swift` as Tier 2 fallback

### F.4 Apple Vision Framework — On-Device ML

Used for barcode detection (`VNDetectBarcodesRequest`) and text recognition (`VNRecognizeTextRequest`) entirely on-device. No API calls, no cost, ~200ms processing time. Supports Spanish and English text recognition.

### Files
`Services/Networking/APIClient.swift`, `Services/Networking/APIConfig.swift`, `Services/Networking/APIError.swift`, `Services/AIRecognitionService.swift`, `Services/CameraService.swift`, all `Services/Repositories/*.swift`

---

## Additional Implemented Features

### G. Offline-First Architecture
- `NetworkMonitor.swift` monitors connectivity via `NWPathMonitor`
- All Repositories check `isConnected` before API calls
- `PersistenceService.swift` stores products, alerts, and user profile as JSON via `FileManager`
- App displays offline mode banner when disconnected

### H. Multi-Store Management
- `StoreViewModel.swift` + `StoreManagementView.swift`
- Users can manage store profile, team members, and settings
- `APIConfig.storeId` scopes all API requests to the active store

### I. Product Management (Full CRUD)
- `ProductsView.swift`: Search + filter by category and stock status
- `AddProductView.swift`: Create with auto-margin calculation
- `ProductDetailView.swift`: View details with stock status indicators
- Soft delete preserves data integrity

### J. Settings & Personalization
- Dark mode toggle (`SettingsViewModel.isDarkMode`)
- Language settings (Spanish primary, English support)
- Notification preferences
- Security settings

### K. Onboarding
- `OnboardingView.swift`: First-launch tutorial screens
- Controlled by `hasCompletedOnboarding` in `UserDefaults`

### L. Design System
- `Theme.swift`: Consistent color palette (Ink Black `#00171F`, Tea Green `#D6FFB7`, Deep Space Blue `#003459`, Fresh Sky `#00A8E8`)
- Typography hierarchy using Inter font
- Reusable components: `StatCardView`, `ProductCardView`, `AlertCardView`, `SearchBarView`, `BadgeView`, `EmptyStateView`

---

## Feature Coverage Matrix

| Course Requirement | Feature | Status |
|--------------------|---------|--------|
| Phone sensor | Camera barcode scanner + AI recognition | ✅ Implemented |
| Type 2 BQ | Restock prioritization with suggested quantities | ✅ Implemented |
| Context-aware service | Dynamic alert system (7 types, 3 priorities, deduplication) | ✅ Implemented |
| Smart feature | Automated analytics engine (trends, margins, valuations) | ✅ Implemented |
| Authentication | Firebase Auth + role-based backend | ✅ Implemented |
| External services | REST API + Firestore + OpenAI Vision + Apple Vision | ✅ Implemented |
| Offline support | Cache-first + NetworkMonitor + PersistenceService | ✅ Implemented |
| Data visualization | Line/Bar/Pie charts with time range selector | ✅ Implemented |
| Export | PDF/CSV report generation via backend | ✅ Implemented |
