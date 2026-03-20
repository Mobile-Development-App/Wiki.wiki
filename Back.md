# Analytics Pipeline (Backend)

## Overview

InventarIA implements a 5-stage analytics pipeline that transforms raw operational data (sales, stock movements, batches) into actionable KPIs and predictive recommendations. The pipeline combines three processing mechanisms: **on-demand queries** (analytics endpoints), **event-driven triggers** (Firestore triggers), and **batch processing** (Cloud Scheduler cron jobs).

---

## Complete Pipeline

```mermaid
flowchart TD
    subgraph INGESTION["1 · Data ingestion"]
        direction LR
        SALE_EP["POST /sales\nRecord sale"]
        MOVE_EP["POST /inventory/movements\nStock movement"]
        BATCH_EP["POST /products/:id/batches\nRecord batch"]
        PROD_EP["POST /products\nCreate product"]
    end

    subgraph FIRESTORE["2 · Storage (Firestore)"]
        direction LR
        COL_PROD[("products\ncurrentStock, costPrice\nsellingPrice, minStock")]
        COL_SALE[("saleRecords\nproductId, quantity\nunitPrice, totalAmount")]
        COL_MOVE[("stockMovements\ntype, quantity\ncreatedAt")]
        COL_BATCH[("batches\nexpirationDate\npurchaseCost")]
        COL_ALERT[("alerts\ntype, priority\nisRead")]
    end

    subgraph TRIGGERS["3 · Event-driven processing"]
        direction LR
        T_STOCK["onStockChange\ncurrentStock changed\n→ LOW_STOCK / OUT_OF_STOCK"]
        T_SALE["onSaleCreated\nsale recorded\n→ audit log"]
        T_BATCH["onBatchCreated\nnew batch\n→ PRICE_CHANGE if cost differs"]
        T_MOVE["onMovementCreated\nmovement recorded\n→ audit log"]
    end

    subgraph SCHEDULED["4 · Batch processing (cron)"]
        direction LR
        C_EXP["checkExpirations\nDaily 6AM\n→ EXPIRING_SOON / EXPIRED"]
        C_DEAD["detectDeadStock\nMonday 7AM\n→ DEAD_STOCK"]
        C_RES["expireReservations\nEvery hour\n→ restore stock"]
    end

    subgraph ANALYTICS["5 · Analytics layer (on-demand)"]
        direction LR
        A_DASH["getDashboardKPIs\ntotalProducts, stockValue\nlowStock, outOfStock\ntodaySales, revenue"]
        A_TREND["getSalesTrend\nsales grouped by day\nrevenue per period"]
        A_CAT["getStockByCategory\nstock and value per category"]
        A_ROT["getRotationRanking\ntotalSold / currentStock\nsorted by rotation"]
        A_MARGIN["getMarginAnalysis\nmargin per product\nsorted ascending"]
        A_DEAD["getDeadStockReport\nstock > 0 + sales == 0"]
        A_RESTOCK["generateSuggestions\navgDailySales × 30 + minStock\npriority by urgency"]
    end

    subgraph API["6 · REST API endpoints"]
        EP_DASH["/analytics/dashboard"]
        EP_TREND["/analytics/sales-trend"]
        EP_CAT["/analytics/stock-by-category"]
        EP_ROT["/analytics/rotation"]
        EP_MARGIN["/analytics/margins"]
        EP_WASTE["/analytics/waste"]
        EP_RESTOCK["/restock/suggestions"]
    end

    INGESTION --> FIRESTORE
    FIRESTORE --> TRIGGERS
    FIRESTORE --> SCHEDULED
    FIRESTORE --> ANALYTICS
    TRIGGERS --> COL_ALERT
    SCHEDULED --> COL_ALERT
    ANALYTICS --> API
```

### Rationale

The pipeline separates processing into three mechanisms for a specific reason: **triggers** guarantee that alerts are created in real time (without waiting for the user to open the app), **cron jobs** detect conditions that do not generate events (a product that *doesn't* sell produces no document in Firestore), and **on-demand queries** compute expensive metrics only when the user requests them (there is no point calculating rotation every minute if nobody is viewing analytics). This separation optimizes Cloud Functions consumption — you only pay per execution.

---

## Stage 1 — Data Ingestion

Every user operation that generates analytical data goes through a REST endpoint that validates with Zod and persists to Firestore:

| Endpoint | Generated data | Target collection |
|----------|----------------|-------------------|
| `POST /sales` | Creates `saleRecord`, subtracts `currentStock` via transaction, creates `stockMovement(SALE)` | `saleRecords`, `products`, `stockMovements` |
| `POST /inventory/movements` | Creates `stockMovement`, updates `currentStock` via `inventoryService.updateStock()` | `stockMovements`, `products` |
| `POST /products/:id/batches` | Creates `batch` with `purchaseCost` and `expirationDate` | `batches` |
| `POST /products` | Creates `product` with `costPrice`, `sellingPrice`, computes `margin` | `products` |

### Rationale

Centralized ingestion through REST endpoints (instead of direct client writes to Firestore) enables: (1) **Zod validation** — all fields are verified before persistence; (2) **transactions** — `inventoryService.updateStock()` uses `db.runTransaction()` to prevent race conditions when multiple employees register sales simultaneously; (3) **atomic side effects** — a sale in a single request creates the sale record, updates stock, and creates the movement.

---

## Stage 2 — Storage (Firestore)

Data is stored in collections under the `/stores/{storeId}/` scope for multi-tenant isolation:

```
stores/{storeId}/
├── products/{productId}           # Catalog + current stock
├── saleRecords/{saleId}           # Sales log
├── stockMovements/{movementId}    # Movement log
├── batches/{batchId}              # Batches with expiration
├── alerts/{alertId}               # Generated alerts
├── purchaseLists/{listId}/items/  # Purchase lists
├── reservations/{resId}           # Reservations
├── cycleCountSessions/{sessId}/items/  # Cycle counting
└── auditLogs/{logId}              # Audit trail
```

### Rationale

The subcollection model under `/stores/{storeId}` provides **per-store data isolation without additional logic** — Firestore Security Rules simply verify that the user belongs to the store. This is more secure than a `storeId` field in global collections, where a bug could expose data across stores. The path helper `collections.products(storeId)` centralizes path generation to prevent typos.

---

## Stage 3 — Event-Driven Processing (Triggers)

```mermaid
flowchart LR
    subgraph EVENTS["Firestore Events"]
        E1["product.currentStock\nchanged"]
        E2["saleRecord\ncreated"]
        E3["batch\ncreated"]
        E4["stockMovement\ncreated"]
    end

    subgraph TRIGGERS["Firestore Triggers"]
        T1["onStockChange"]
        T2["onSaleCreated"]
        T3["onBatchCreated"]
        T4["onMovementCreated"]
    end

    subgraph ACTIONS["Actions"]
        A1["alertEngine.checkAndCreateAlerts()\n→ LOW_STOCK if stock ≤ minStock\n→ OUT_OF_STOCK if stock = 0"]
        A2["auditService.logAction()\n→ SALE_CREATED"]
        A3["If purchaseCost ≠ product.costPrice\n→ PRICE_CHANGE alert"]
        A4["auditService.logAction()\n→ MOVEMENT_{type}"]
    end

    E1 --> T1 --> A1
    E2 --> T2 --> A2
    E3 --> T3 --> A3
    E4 --> T4 --> A4
```

### Rationale

Firestore triggers execute logic **without the original endpoint needing to know about it**. For example, `POST /sales` only concerns itself with creating the sale record and updating stock — alert generation is the responsibility of `onStockChange`. This decoupling follows the **Observer pattern**: triggers "observe" changes in collections and react independently. This allows adding new reactive logic (e.g., push notifications) without modifying existing endpoints.

---

## Stage 4 — Batch Processing (Cron Jobs)

| Function | Schedule | Timezone | Logic | Generated alert |
|---------|----------|----------|--------|-----------------|
| `checkExpirations` | `0 6 * * *` (daily 6AM) | America/Bogota | Scans batches where `expirationDate` is within `alertConfig.expirationLeadDays`. If already expired → `EXPIRED`. If about to expire → `EXPIRING_SOON`. | `EXPIRING_SOON` (WARNING), `EXPIRED` (CRITICAL) |
| `detectDeadStock` | `0 7 * * 1` (Monday 7AM) | America/Bogota | Cross-references products with `currentStock > 0` against `stockMovements` of type `SALE` from the last 30 days. Products without sales are dead stock. | `DEAD_STOCK` (INFO) |
| `expireReservations` | `0 * * * *` (every hour) | America/Bogota | Finds `ACTIVE` reservations with `pickupDeadline < now()`. Changes status to `EXPIRED` and restores stock via a `RETURN` movement. | — (only restores stock) |

### Rationale

These functions detect conditions that **do not generate events**: a product rotting on the shelf produces no write to Firestore. Only a cron job that checks periodically can detect it. The schedule uses timezone `America/Bogota` because alerts must appear at the start of the store owner's work day (6–7 AM), not at 3 AM UTC. `expireReservations` runs every hour because pickup deadline granularity is in hours, not minutes.

---

## Stage 5 — Analytics Layer (On-Demand)

### Specific calculations implemented in `analyticsService.ts`

#### Dashboard KPIs (`getDashboardKPIs`)

```typescript
// Three parallel queries with Promise.all:
const [productsSnap, salesSnap, alertsSnap] = await Promise.all([
  db.collection(collections.products(storeId)).where("isDeleted", "==", false).get(),
  db.collection(collections.saleRecords(storeId))
    .where("createdAt", ">=", startOfDay(today))
    .where("createdAt", "<=", endOfDay(today)).get(),
  db.collection(collections.alerts(storeId)).where("isRead", "==", false).get(),
]);
// Iterates productsSnap:
totalStockValue += currentStock * costPrice;
if (currentStock === 0) outOfStockCount++;
else if (currentStock <= minStock) lowStockCount++;
```

**Result:** `{ totalProducts, totalStockValue, lowStockCount, outOfStockCount, todaySales, todayRevenue, activeAlerts }`

#### Sales Trend (`getSalesTrend`)

```typescript
// Groups saleRecords by day using date-fns format():
const salesByDay = new Map<string, {sales: number, revenue: number}>();
salesSnap.docs.forEach(doc => {
  const day = format(doc.data().createdAt.toDate(), "yyyy-MM-dd");
  salesByDay.set(day, { sales: prev.sales + 1, revenue: prev.revenue + doc.data().totalAmount });
});
```

**Result:** `[{ date: "2026-03-15", sales: 47, revenue: 1250000 }, ...]`

#### Rotation Ranking (`getRotationRanking`)

```typescript
// Cross-references products with stockMovements(SALE) from the last 30 days:
rotationRate = totalSold / (currentStock > 0 ? currentStock : 1);
// Sorts from highest to lowest rotation
```

**Result:** `[{ productId, productName, totalSold, currentStock, rotationRate }, ...]`

#### Restock AI Suggestions (`generateSuggestions`)

```typescript
// For each product with stock ≤ minStock:
avgDailySales = totalSold / 30;
daysUntilStockout = currentStock / avgDailySales;
suggestedQty = (avgDailySales * 30) + minStock - currentStock;
// Priority: HIGH (stock=0 || days≤3), MEDIUM (stock≤minStock || days≤7), LOW
```

**Result:** `[{ productId, productName, currentStock, avgDailySales, daysUntilStockout, suggestedQty, priority, estimatedCost }, ...]`

### Rationale

Calculations run server-side in Cloud Functions because: (1) aggregating all products from a store (500–2000 docs) on the iOS client would consume battery and mobile data unnecessarily; (2) queries with `where` + `orderBy` benefit from Firestore composite indexes; (3) `Promise.all` for the dashboard executes three queries in parallel (~200ms total vs ~600ms sequential). The trade-off is that each analytics request consumes a Cloud Functions invocation (~$0.40 per million), which is negligible for the expected volume.

---

## Stage 6 — REST API Endpoints

| Endpoint | Method | Service | BQ |
|----------|--------|---------|----|
| `/analytics/dashboard` | GET | `getDashboardKPIs()` | BQ1 |
| `/analytics/sales-trend?days=30` | GET | `getSalesTrend()` | BQ2 |
| `/analytics/stock-by-category` | GET | `getStockByCategory()` | BQ3 |
| `/analytics/margins` | GET | `getMarginAnalysis()` | BQ4 |
| `/restock/suggestions` | GET | `generateSuggestions()` | BQ5 |
| `/products/expiring-soon?days=30` | GET | Query + cron | BQ6 |
| `/analytics/waste` | GET | `getDeadStockReport()` | BQ7 |
| `/analytics/rotation?limit=20` | GET | `getRotationRanking()` | BQ8 |

All endpoints require `Authorization: Bearer <token>` and `X-Store-Id: <storeId>`. The middleware chain processes: `authMiddleware` → `roleGuard(Role.EMPLOYEE)` → handler.

### Rationale

Analytics endpoints are in a separate namespace (`/analytics/`) from operational endpoints (`/products/`, `/sales/`). This allows applying different rate limiting in the future (analytics is read-heavy and cache-tolerant, operations are write-heavy and must be real-time) and adding a cache layer on analytics endpoints without affecting the freshness of operations.

# Architectural Design (Backend)

## Overview

InventarIA's backend is built with **Firebase Cloud Functions v2** (TypeScript/Express) on **Cloud Firestore**, following a layered architecture with Service Layer, Observer (triggers), Factory (role guards), and Repository (collection helpers) patterns. This document describes every architectural decision with its diagram and rationale.

---

## 1. General Architecture Diagram

```mermaid
graph TD
    subgraph CLIENT["iOS Client (SwiftUI)"]
        APP["InventarIA App\nAPIClient + Bearer Token\n+ X-Store-Id header"]
    end

    subgraph CLOUD_FUNCTIONS["Firebase Cloud Functions (us-central1)"]
        EXPRESS["Express.js App\ncors + json parser"]
        
        subgraph MIDDLEWARE["Middleware Chain"]
            AUTH_MW["authMiddleware\nverifyIdToken()"]
            ROLE_MW["roleGuard(minRole)\nRBAC: OWNER > MANAGER > EMPLOYEE"]
        end
        
        subgraph ROUTERS["14 Route Modules"]
            R1["/auth"]
            R2["/products"]
            R3["/sales"]
            R4["/inventory"]
            R5["/alerts"]
            R6["/analytics"]
            R7["/restock"]
            R8["/exports"]
            R9["/reservations"]
            R10["/cycle-count"]
            R11["/pricing"]
            R12["/audit"]
            R13["/telemetry"]
            R14["/batches"]
        end

        subgraph SERVICES["Service Layer"]
            S1["inventoryService\nupdateStock()"]
            S2["alertEngine\ncheckAndCreateAlerts()"]
            S3["analyticsService\ngetDashboardKPIs()"]
            S4["restockAIService\ngenerateSuggestions()"]
            S5["pricingService\nrecalculate()"]
            S6["auditService\nlogAction()"]
            S7["exportService\ngeneratePDF/CSV()"]
        end
    end

    subgraph TRIGGERS["Firestore Triggers"]
        T1["onStockChange"]
        T2["onSaleCreated"]
        T3["onBatchCreated"]
        T4["onMovementCreated"]
    end

    subgraph SCHEDULED["Scheduled Functions"]
        SC1["checkExpirations\nDaily 6AM"]
        SC2["detectDeadStock\nMonday 7AM"]
        SC3["expireReservations\nEvery hour"]
    end

    subgraph FIREBASE["Firebase Platform"]
        FIRESTORE[("Cloud Firestore\n/stores/{storeId}/*")]
        FIRE_AUTH["Firebase Auth\nemail/password"]
        STORAGE["Firebase Storage\nexport files"]
    end

    APP -->|"HTTPS + JWT"| EXPRESS
    EXPRESS --> MIDDLEWARE
    MIDDLEWARE --> ROUTERS
    ROUTERS --> SERVICES
    SERVICES --> FIRESTORE
    S7 --> STORAGE
    FIRE_AUTH -.->|"verifyIdToken()"| AUTH_MW
    FIRESTORE -->|"onDocumentWritten"| TRIGGERS
    TRIGGERS --> SERVICES
    SCHEDULED --> SERVICES
```

### Rationale

The architecture uses **Firebase as a unified platform** (Auth + Firestore + Functions + Storage) instead of a custom server with PostgreSQL/Express. This decision is justified by: (1) **DevOps elimination** — Cloud Functions scales automatically from 0 to N instances, no servers to maintain; (2) **Built-in Auth** — Firebase Auth handles password hashing, login rate limiting, and refresh tokens without custom code; (3) **Native triggers** — Firestore triggers enable reactive logic (automatic alerts) without implementing a message queue; (4) **Optimized cost** — the Blaze plan charges per invocation (~$0.40/million), ideal for stores with ~100-500 requests/day. The trade-off is vendor lock-in with Google Cloud, acceptable for a one-semester academic project.

---

## 2. Backend Layered Architecture

```mermaid
graph TD
    subgraph LAYER1["Layer 1: HTTP Entry"]
        L1A["Express Router\n14 route modules"]
        L1B["Zod Validators\nrequest body validation"]
    end

    subgraph LAYER2["Layer 2: Middleware"]
        L2A["authMiddleware\nverifies JWT → req.uid"]
        L2B["roleGuard(minRole)\nlooks up user in Firestore → req.user, req.storeId"]
    end

    subgraph LAYER3["Layer 3: Service Layer"]
        L3A["inventoryService"]
        L3B["alertEngine"]
        L3C["analyticsService"]
        L3D["restockAIService"]
        L3E["pricingService"]
        L3F["auditService"]
        L3G["exportService"]
    end

    subgraph LAYER4["Layer 4: Data Access"]
        L4A["Firestore Admin SDK\ndb.collection().doc().get/set/update"]
        L4B["Collection path helpers\ncollections.products(storeId)"]
        L4C["Firestore Transactions\ndb.runTransaction()"]
    end

    LAYER1 --> LAYER2
    LAYER2 --> LAYER3
    LAYER3 --> LAYER4
```

### Rationale

The 4-layer separation follows the **Single Responsibility** principle. Routers only parse requests and call services. Services contain all business logic. Data access is isolated in `config/firebase.ts` with its collection helpers. This enables: (1) **Testing services without HTTP** — `inventoryService.updateStock()` can be called directly in tests; (2) **Changing the data layer** without touching logic — if we migrate from Firestore to PostgreSQL, only Layer 4 changes; (3) **Reusing services** — triggers and cron jobs call the same services as HTTP endpoints.

---

## 3. Service Layer Pattern

```mermaid
flowchart TD
    subgraph CALLERS["Service callers"]
        EP["POST /sales\n(api/sales.ts)"]
        TR["onStockChange\n(triggers/)"]
        CR["checkExpirations\n(scheduled/)"]
    end

    subgraph SERVICE["inventoryService.ts"]
        US["updateStock(storeId, productId,\nquantityChange, userId, type, reason)"]
        PM["processMovement()\nconverts quantity by type:\nSALE/DAMAGE → negative\nRESTOCK/RETURN → positive"]
        RC["reconcileAfterCycleCount()\napplies adjustments for each item"]
    end

    subgraph TRANSACTION["Firestore Transaction"]
        T1["1. Read currentStock"]
        T2["2. Validate newStock >= 0"]
        T3["3. Update product.currentStock"]
        T4["4. Create stockMovement"]
    end

    EP --> PM --> US
    TR --> US
    CR --> US
    US --> TRANSACTION
    T1 --> T2 --> T3 --> T4
```

### Rationale

`inventoryService.updateStock()` encapsulates the system's most critical operation: modifying a product's stock. It uses `db.runTransaction()` to execute read + validation + write atomically. Without transactions, two employees registering sales simultaneously could both read `currentStock = 10`, both subtract 1, and write 9 — losing one sale. The transaction guarantees the second would read 9 and write 8. The service is called by HTTP endpoints, triggers, and cron jobs interchangeably, avoiding duplication of transactional logic.

---

## 4. Observer Pattern (Firestore Triggers)

```mermaid
sequenceDiagram
    participant EP as POST /sales
    participant FS as Firestore
    participant T1 as onStockChange
    participant T2 as onSaleCreated
    participant AE as alertEngine
    participant AS as auditService

    EP->>FS: 1. Create saleRecord
    EP->>FS: 2. Update product.currentStock -= qty
    EP->>FS: 3. Create stockMovement(SALE)

    FS-->>T1: trigger: product.currentStock changed
    T1->>AE: checkAndCreateAlerts(storeId, productId)
    AE->>AE: stock=0? → OUT_OF_STOCK (CRITICAL)
    AE->>AE: stock≤minStock? → LOW_STOCK (WARNING)
    AE->>FS: Create alert (with dedup)

    FS-->>T2: trigger: saleRecord created
    T2->>AS: logAction("SALE_CREATED", ...)
    AS->>FS: Create auditLog
```

### Rationale

The Observer pattern allows **decoupling side effects from the main operation**. The `POST /sales` endpoint only knows three responsibilities: creating the sale record, updating stock, and creating the movement. Alert generation and audit logging are the responsibility of triggers, which react to Firestore changes without the endpoint invoking them directly. Key advantage: if tomorrow we add push notifications or analytics tracking, we create a new trigger without modifying a single line of the sales endpoint. This fulfills the **Open/Closed Principle**.

---

## 5. Factory Pattern (roleGuard)

```mermaid
flowchart LR
    subgraph FACTORY["roleGuard(minRole) — Factory Function"]
        INPUT["minRole: Role"]
        CREATES["Returns middleware\nasync (req, res, next)"]
    end

    subgraph INSTANCES["Created instances"]
        I1["roleGuard(EMPLOYEE)\nProducts, sales, alerts"]
        I2["roleGuard(MANAGER)\nExports, pricing, purchase lists"]
        I3["roleGuard(OWNER)\nAudit logs, store config"]
    end

    subgraph CHECK["Runtime verification"]
        C1["1. Extract X-Store-Id from header"]
        C2["2. Look up user in /stores/{storeId}/users/{uid}"]
        C3["3. Verify isActive"]
        C4["4. Compare ROLE_HIERARCHY[user.role] >= ROLE_HIERARCHY[minRole]"]
    end

    INPUT --> CREATES
    CREATES --> INSTANCES
    I1 --> CHECK
    I2 --> CHECK
    I3 --> CHECK
```

### Rationale

`roleGuard()` is a **factory function** that produces parameterized Express middleware. Instead of writing three separate middlewares (`requireEmployee`, `requireManager`, `requireOwner`), a single function creates the appropriate middleware based on the `minRole` argument. The `ROLE_HIERARCHY` (`EMPLOYEE=1, MANAGER=2, OWNER=3`) allows simple numeric comparison: `user.role >= minRole`. Real code example:

```typescript
router.get("/", authMiddleware, roleGuard(Role.EMPLOYEE), handler);     // Everyone sees products
router.delete("/:id", authMiddleware, roleGuard(Role.MANAGER), handler); // Only manager+ deletes
router.get("/audit/logs", authMiddleware, roleGuard(Role.OWNER), handler); // Only owner sees audit
```

---

## 6. Firestore Data Model

```mermaid
erDiagram
    STORE ||--o{ USER : "has team"
    STORE ||--o{ PRODUCT : "manages"
    STORE ||--o{ CATEGORY : "defines"
    STORE ||--o{ SUPPLIER : "registers"
    STORE ||--o{ SALE_RECORD : "records"
    STORE ||--o{ STOCK_MOVEMENT : "tracks"
    STORE ||--o{ ALERT : "generates"
    STORE ||--o{ BATCH : "stores"
    STORE ||--o{ PURCHASE_LIST : "creates"
    STORE ||--o{ RESERVATION : "holds"
    STORE ||--o{ CYCLE_COUNT_SESSION : "runs"
    STORE ||--o{ AUDIT_LOG : "logs"
    
    PRODUCT ||--o{ BATCH : "has lots"
    PRODUCT ||--o{ PRODUCT_VARIANT : "has variants"
    PRODUCT ||--o{ SALE_RECORD : "sold in"
    PRODUCT ||--o{ STOCK_MOVEMENT : "tracked in"
    PRODUCT ||--o{ ALERT : "triggers"
    
    PURCHASE_LIST ||--o{ PURCHASE_LIST_ITEM : "contains"
    CYCLE_COUNT_SESSION ||--o{ CYCLE_COUNT_ITEM : "includes"
    
    USER ||--o{ SALE_RECORD : "registers"
    USER ||--o{ STOCK_MOVEMENT : "performs"
    USER ||--o{ AUDIT_LOG : "generates"

    STORE {
        string id PK
        string name
        string currency
        string language
        string timezone
        map alertConfig
    }
    USER {
        string id PK
        string email
        enum role
        boolean isActive
    }
    PRODUCT {
        string id PK
        string categoryId FK
        string barcode
        number costPrice
        number sellingPrice
        number margin
        number currentStock
        number minStock
    }
    BATCH {
        string id PK
        string productId FK
        number purchaseCost
        number remainingQty
        timestamp expirationDate
    }
    SALE_RECORD {
        string id PK
        string productId FK
        number quantity
        number totalAmount
    }
    STOCK_MOVEMENT {
        string id PK
        string productId FK
        enum type
        number quantity
        string reason
    }
    ALERT {
        string id PK
        string productId FK
        enum type
        enum priority
        boolean isRead
    }
```

### Rationale

The model uses **subcollections under `/stores/{storeId}/`** instead of global collections with a `storeId` field. Reasons: (1) **Native security** — Firestore Security Rules can protect an entire subtree with a single rule at `/stores/{storeId}`, guaranteeing that a user from store A can never access store B's data; (2) **Scoped queries** — `db.collection(collections.products(storeId))` already filters by store without needing `.where("storeId", "==", storeId)`, reducing query complexity and eliminating the possibility of forgetting the filter; (3) **Scalability** — each store has its own namespace, enabling future optimizations like per-store sharding.

Batches are a subcollection of the store (not of the product) because expiration queries (`checkExpirations`) need to scan all batches across the entire store, and Firestore does not allow queries across subcollections of different parents (collection group queries have limitations in security rules).

---

## 7. Authentication and Authorization Flow

```mermaid
sequenceDiagram
    participant C as iOS Client
    participant FA as Firebase Auth
    participant MW as authMiddleware
    participant RG as roleGuard
    participant FS as Firestore
    participant H as Route Handler

    C->>FA: signIn(email, password)
    FA-->>C: FirebaseUser + uid
    C->>FA: getIDToken()
    FA-->>C: JWT idToken
    
    C->>MW: GET /products<br/>Authorization: Bearer {idToken}<br/>X-Store-Id: {storeId}
    
    MW->>FA: auth.verifyIdToken(idToken)
    FA-->>MW: decodedToken {uid}
    MW->>MW: req.uid = decodedToken.uid
    
    MW->>RG: next() → roleGuard(EMPLOYEE)
    RG->>FS: db.doc(/stores/{storeId}/users/{uid})
    FS-->>RG: User {role: MANAGER, isActive: true}
    RG->>RG: ROLE_HIERARCHY[MANAGER]=2 >= ROLE_HIERARCHY[EMPLOYEE]=1 ✓
    RG->>RG: req.storeId = storeId, req.user = user
    
    RG->>H: next() → handler executes
    H-->>C: 200 {data: [...products]}
```

### Rationale

Authentication is **dual-layered**: Firebase Auth handles credential verification and JWT issuance (eliminating the need to implement hashing, rate limiting, or token refresh), while the backend implements custom RBAC. Firebase Auth only knows that a user exists — it does not know about roles, stores, or permissions. The `roleGuard` reads the user's document in Firestore to obtain their role and verify they belong to the requested store. This separation allows: (1) revoking store access without touching Firebase Auth; (2) a user belonging to multiple stores with different roles; (3) the OWNER deactivating employees without deleting their Firebase Auth account.

---

## 8. Architectural Tactics

### 8.1 Security

```mermaid
flowchart TD
    subgraph SEC["Security Tactics"]
        S1["Firebase Auth\nJWT verification"]
        S2["RBAC\nroleGuard() middleware"]
        S3["Zod Validation\nRequest body sanitization"]
        S4["Multi-tenant isolation\n/stores/{storeId}/ scope"]
        S5["Immutable records\nstockMovements, saleRecords,\nauditLogs: no update/delete"]
        S6["Audit trail\nauditService.logAction()\non every mutation"]
    end
```

| Tactic | Implementation | Files | Mitigated threat |
|--------|---------------|-------|------------------|
| JWT Verification | `auth.verifyIdToken()` on every request | `middleware/auth.ts` | Forged or expired token |
| RBAC | `roleGuard(minRole)` with `ROLE_HIERARCHY` | `middleware/roleGuard.ts` | Privilege escalation |
| Input Validation | Zod schemas for all request bodies | `utils/validators.ts` | Injection, malformed data |
| Multi-tenant Isolation | Collections under `/stores/{storeId}/` | `config/firebase.ts` | Cross-store data access |
| Immutable Records | `stockMovements`, `saleRecords`, `auditLogs` without update/delete | Security rules + API design | History manipulation |
| Audit Trail | `auditService.logAction()` on every mutation | `services/auditService.ts` | Untraceable actions |

### Rationale

Each tactic addresses a specific threat from the real-world context: stores with multiple employees who are not all trusted. Sales records and movements are **immutable** (there is no PATCH/DELETE endpoint) because an employee must not be able to delete evidence of a sale. The audit log records who did what and when, visible only to the OWNER.

---

### 8.2 Performance

| Tactic | Implementation | Impact |
|--------|---------------|--------|
| Cursor-based Pagination | `utils/pagination.ts`: `limit(N+1)`, if N+1 docs exist → `hasMore=true`, `nextCursor = lastDoc.path` | Avoids `offset` which in Firestore reads and discards documents (O(offset+limit) reads) |
| Parallel Queries | `Promise.all()` in dashboard: products + sales + alerts simultaneously | ~200ms vs ~600ms sequential |
| Firestore Transactions | `db.runTransaction()` in `updateStock()` | Prevents race conditions without heavy locks |
| Composite Indexes | `storeId + createdAt`, `storeId + type + createdAt`, `storeId + isDeleted` | Analytics queries without full table scan |
| Soft Delete | `isDeleted: true` instead of actual deletion | Preserves referential integrity + enables "undo" |

### Rationale

Cursor-based pagination is critical because Firestore charges per document read. With offset, reading page 50 (20 items per page) requires reading 1000 documents and discarding 980. With cursor, it only reads 21 (the 20 for the page + 1 to determine `hasMore`). For a store with 2000 products, this can reduce costs 50x on the products endpoint.

---

### 8.3 Availability and Self-Healing

```mermaid
flowchart LR
    subgraph AVAILABILITY["Availability Tactics"]
        A1["Serverless auto-scaling\n0 → N instances on demand"]
        A2["Health check endpoint\nGET /health → {status: ok}"]
        A3["Graceful error handling\nAppError class + handleError()"]
        A4["Self-healing: expireReservations\nautomatically restores stock"]
        A5["Self-healing: checkExpirations\nalerts before expiry"]
        A6["Idempotent alert creation\ndedup by productId+type"]
    end
```

| Tactic | Implementation | QS Reference |
|--------|---------------|--------------|
| Auto-scaling | Cloud Functions v2 scales from 0 to 1000 instances automatically | QS5 (concurrency) |
| Health check | `GET /health` returns `{status: ok, timestamp}` for monitoring | QS9 (fault tolerance) |
| Error handling | `AppError` class with `ErrorCode` enum + HTTP status mapping | QS9 |
| Self-healing reservations | `expireReservations` restores stock from expired reservations every hour | QS2 (reliability) |
| Self-healing expirations | `checkExpirations` alerts before products expire | QS2 |
| Idempotent alerts | `alertEngine.createAlert()` checks for duplicates before creating | QS10 (usability) |

### Rationale

"Self-healing" means the system corrects inconsistencies without human intervention. Example: if a customer reserves a product and never picks it up, `expireReservations` automatically returns the stock after the deadline. Without this cron, the stock would remain "trapped" in the reservation indefinitely — a scenario that destroys the store owner's trust in the system's data.

---

## 9. End-to-End Sale Flow

```mermaid
sequenceDiagram
    participant C as iOS Client
    participant V as Zod Validator
    participant S as salesRouter
    participant IS as inventoryService
    participant FS as Firestore
    participant T as Triggers

    C->>S: POST /sales {productId, quantity: 3, unitPrice: 4500}
    S->>V: createSaleSchema.parse(body)
    V-->>S: ✓ valid
    
    S->>IS: updateStock(storeId, productId, -3, userId, SALE, "Sale")
    IS->>FS: db.runTransaction()
    Note over IS,FS: 1. Read product.currentStock = 15
    Note over IS,FS: 2. Validate 15 - 3 = 12 >= 0 ✓
    Note over IS,FS: 3. Update currentStock = 12
    Note over IS,FS: 4. Create stockMovement(SALE, -3)
    FS-->>IS: Transaction committed

    S->>FS: Create saleRecord {quantity: 3, unitPrice: 4500, totalAmount: 13500}
    
    S-->>C: 201 {saleRecord + updatedProduct}
    
    FS-->>T: trigger: product.currentStock changed (15→12)
    T->>T: checkAndCreateAlerts()
    Note over T: 12 > minStock(10) → no alert needed
    
    FS-->>T: trigger: saleRecord created
    T->>T: auditService.logAction("SALE_CREATED")
```

### Rationale

This flow shows the interaction between all 4 layers + triggers. The transaction is key: without it, if two cashiers register sales of the same product simultaneously, one would lose the other's update. The `onStockChange` trigger executes asynchronously after the client has already received its response — the user does not wait for alert generation. This keeps endpoint latency at ~200-400ms.

---

## 10. Pattern Summary

| Pattern | Implementation | Files | Rationale |
|--------|---------------|----------|-----------|
| **Service Layer** | Business logic isolated in `services/` | 7 service files | Reusable by endpoints, triggers, and cron jobs |
| **Observer** | Firestore triggers react to changes | 4 trigger files | Decouples side effects from main flow |
| **Factory** | `roleGuard(minRole)` produces middleware | `middleware/roleGuard.ts` | One factory creates N auth guard variants |
| **Repository** | `collections.*` helper functions | `config/firebase.ts` | Centralizes Firestore paths, prevents typos |
| **Chain of Responsibility** | `authMiddleware` → `roleGuard` → handler | `middleware/` | Each middleware validates one aspect and passes to the next |
| **Transaction Script** | `db.runTransaction()` in `updateStock()` | `services/inventoryService.ts` | Atomicity in concurrent stock operations |
| **Scheduler** | Cloud Functions with cron expressions | 3 scheduled files | Detects conditions that do not generate events (dead stock, expirations) |

# Business Questions (Backend)

## Overview

This document describes the business questions that InventarIA's backend answers through its analytics pipeline. Each question is classified by type, includes the endpoint that answers it, and the rationale for its relevance to retail stores in Colombia.

---

## Type 1 — Descriptive (What is happening?)

These questions describe the current state of the business using aggregated inventory data.

| ID | Question | Endpoint | How it is answered |
|----|----------|----------|-------------------|
| BQ1 | What is the total inventory value and how many products are at risk (low stock, out of stock)? | `GET /analytics/dashboard` | `getDashboardKPIs()` queries all products with `isDeleted == false`, sums `currentStock * costPrice` for total value, and counts those with `currentStock == 0` (out of stock) and `currentStock <= minStock` (low stock). It also counts today's sales and unread alerts. |
| BQ2 | What are the sales trends over the last N days? | `GET /analytics/sales-trend?days=30` | `getSalesTrend()` groups `saleRecords` by day using `date-fns`, summing `totalAmount` as revenue and counting documents as number of sales per day. Returns an array `[{date, sales, revenue}]` that the frontend charts. |
| BQ3 | How is stock distributed across product categories? | `GET /analytics/stock-by-category` | `getStockByCategory()` groups all products by `categoryId`, sums `currentStock` and `currentStock * costPrice` per category. Identifies imbalances (e.g., 80% of value in a single category). |
| BQ4 | Which products have the lowest profit margins and could be eroding profitability? | `GET /analytics/margins` | `getMarginAnalysis()` computes `margin = ((sellingPrice - costPrice) / sellingPrice) * 100` for each product and sorts them from lowest to highest margin. Products with margin < `alertConfig.marginThreshold` trigger `MARGIN_WARNING` alerts. |

### Rationale — Type 1

Small retail stores in Colombia operate with limited capital and high product turnover. The dashboard (BQ1) enables purchasing decisions in seconds, not hours. Trends (BQ2) detect seasonality — for example, if sales drop on Tuesdays, the store owner can reduce staffing that day. Category distribution (BQ3) prevents over-investment in a single category. Margin analysis (BQ4) uncovers products that sell well but generate a net loss after costs.

---

## Type 2 — Predictive / Prescriptive (What should I do?)

These questions generate actionable recommendations displayed directly to the user in the app.

| ID | Question | Endpoint | How it is answered |
|----|----------|----------|-------------------|
| BQ5 | Which products do I need to restock, in what quantity, and with what urgency? | `GET /restock/suggestions` | `restockAIService.generateSuggestions()` analyzes 30 days of sales (movements of type `SALE`), computes `avgDailySales = totalSold / 30` and `daysUntilStockout = currentStock / avgDailySales`. Suggests quantity: `targetStock = (avgDailySales × 30) + minStock - currentStock`. Assigns priority HIGH if stock=0 or ≤3 days remaining, MEDIUM if stock ≤ minStock or ≤7 days, LOW otherwise. |
| BQ6 | Which products are close to expiring and what action should I take? | `GET /products/expiring-soon?days=30` + `POST /batches/:id/action` | `checkExpirations` (daily cron at 6AM Bogotá) scans all batches with `expirationDate` within `alertConfig.expirationLeadDays`. Creates `EXPIRING_SOON` or `EXPIRED` alerts. The `/batches/:id/action` endpoint allows executing actions: `discount`, `return`, `prioritize`. |
| BQ7 | Which products are "dead stock" that immobilizes capital without generating revenue? | `GET /analytics/waste` + `GET /products/dead-stock` | `getDeadStockReport()` cross-references products with stock > 0 against sales from the last 30 days. Products with `totalSold == 0` and `currentStock > 0` are dead stock. The weekly cron `detectDeadStock` (Monday 7AM) generates `DEAD_STOCK` alerts automatically. |
| BQ8 | How fast do my products rotate and which ones should I prioritize in purchases? | `GET /analytics/rotation?limit=20` | `getRotationRanking()` computes `rotationRate = totalSold / currentStock` for each product using 30-day sales data. Sorts from highest to lowest rotation. Fast movers need frequent restocking; slow movers need promotions or discounts. |

### Rationale — Type 2

Question BQ5 is the **main smart feature** of the project: instead of the store owner guessing how much to buy, the system predicts based on actual sales velocity. This reduces both stockouts (lost sales) and overstock (immobilized capital). BQ6 addresses a critical problem in Colombia where perishable products represent ~30% of neighborhood store inventory. BQ7 identifies trapped capital — a product sitting for 30 days unsold with 50 units in stock is money the store owner cannot use to buy profitable products. BQ8 enables purchase prioritization: if rice rotates 5x per month and oil 0.5x, rice needs constant attention.

---

## BQs → Firestore Collections Mapping

```mermaid
flowchart LR
    subgraph COLLECTIONS["Firestore Collections"]
        P[("products")]
        S[("saleRecords")]
        M[("stockMovements")]
        A[("alerts")]
        B[("batches")]
    end

    subgraph TYPE1["Type 1 — Descriptive"]
        BQ1["BQ1: Dashboard KPIs"]
        BQ2["BQ2: Sales Trend"]
        BQ3["BQ3: Stock by Category"]
        BQ4["BQ4: Margin Analysis"]
    end

    subgraph TYPE2["Type 2 — Predictive"]
        BQ5["BQ5: Restock AI"]
        BQ6["BQ6: Expiration"]
        BQ7["BQ7: Dead Stock"]
        BQ8["BQ8: Rotation"]
    end

    P --> BQ1
    P --> BQ3
    P --> BQ4
    S --> BQ1
    S --> BQ2
    A --> BQ1
    M --> BQ5
    P --> BQ5
    B --> BQ6
    M --> BQ7
    P --> BQ7
    M --> BQ8
    P --> BQ8
```

### Diagram Rationale

The collections-to-BQs mapping demonstrates that **all questions are answerable using data the system already collects** — no additional instrumentation is required. The `products` and `stockMovements` collections are the most queried (they participate in 6 out of 8 BQs), which justifies the Firestore composite indexes on `storeId + createdAt` and `storeId + type + createdAt`.

# Implemented Features (Backend)

## Overview

This document lists all features implemented in the InventarIA backend (Firebase Cloud Functions), organized by domain. Each feature indicates the files involved and the Sprint 2 requirement it satisfies.

---

## Base Infrastructure

- [x] **Express.js on Cloud Functions v2** — Complete Express app mounted on `onRequest()` with CORS and JSON parser. Region: `us-central1`.
- [x] **Firebase Admin SDK** — `firebase-admin` initialized in `config/firebase.ts` with Firestore, Auth, and Storage.
- [x] **Collection Path Helpers** — `collections.products(storeId)`, `collections.saleRecords(storeId)`, etc. Centralize Firestore paths to prevent typos and facilitate refactoring.
- [x] **Health Check** — `GET /health` returns `{status: "ok", timestamp}` for monitoring.
- [x] **TypeScript Strict Mode** — `tsconfig.json` with strict enabled. Type augmentation in `types/express.d.ts` for `req.uid`, `req.storeId`, `req.user`.

**Files:** `index.ts`, `config/firebase.ts`, `types/express.d.ts`

---

## Authentication and Authorization (Sprint 2 Requirement: Authentication)

- [x] **User + store registration** — `POST /auth/register` creates a user in Firebase Auth, a store document in Firestore, and a user in the store's subcollection with role `OWNER`. Zod validation (`registerSchema`).
- [x] **Login** — `POST /auth/login` receives `{uid}`, looks up the user in their store, updates `lastLogin`, returns profile with `{uid, storeId, email, name, role}`.
- [x] **Auth Middleware** — `authMiddleware` extracts the Bearer token, calls `auth.verifyIdToken()`, attaches `req.uid`.
- [x] **Role-Based Access Control (RBAC)** — `roleGuard(minRole)` factory producing middleware. `ROLE_HIERARCHY`: `EMPLOYEE(1) < MANAGER(2) < OWNER(3)`. Verifies the user belongs to the store and has sufficient role.
- [x] **Multi-tenant Isolation** — All queries use the `X-Store-Id` header to scope data. Each store has its own subtree in Firestore.

**Files:** `api/auth.ts`, `middleware/auth.ts`, `middleware/roleGuard.ts`, `models/enums.ts`

---

## Product Management (Core CRUD)

- [x] **List products** — `GET /products` with filters: `?category=&stockStatus=low|out|in&search=&limit=&startAfter=`. Cursor-based pagination.
- [x] **Create product** — `POST /products` with Zod validation. Computes `margin = ((sellingPrice - costPrice) / sellingPrice) * 100` automatically.
- [x] **Update product** — `PATCH /products/:id` partial update. Recalculates margin if `costPrice` or `sellingPrice` change.
- [x] **Delete product** — `DELETE /products/:id` soft delete (`isDeleted: true`). MANAGER+ only.
- [x] **Product detail** — `GET /products/:id` returns product with active batches.
- [x] **Low stock products** — `GET /products/low-stock` filters `0 < currentStock <= minStock`.
- [x] **Out of stock products** — `GET /products/out-of-stock` filters `currentStock == 0`.
- [x] **Expiring products** — `GET /products/expiring-soon?days=30` cross-references with batches.
- [x] **Dead stock** — `GET /products/dead-stock` products with stock > 0 and no sales in 30 days.
- [x] **Product variants** — `POST /products/:id/variants` with `{attribute, value}`.
- [x] **Duplicate merge** — `POST /products/:id/merge` — MANAGER only. Consolidates variants and movements.

**Files:** `api/products.ts`, `models/product.ts`, `utils/validators.ts`

---

## Sales (Sprint 2 Requirement: External Service — Backend API)

- [x] **Record sale** — `POST /sales` with `{productId, quantity, unitPrice}`. Uses `inventoryService.updateStock()` with transaction to subtract stock atomically. Creates `saleRecord` and `stockMovement(SALE)`. Checks alerts post-sale.
- [x] **Sales history** — `GET /sales` paginated with cursor-based pagination.
- [x] **Sales summary** — `GET /sales/summary?period=day|week|month&dateFrom=&dateTo=` aggregates by period.

**Files:** `api/sales.ts`, `services/inventoryService.ts`, `models/saleRecord.ts`

---

## Inventory Movements

- [x] **Record movement** — `POST /inventory/movements` supports 8 types: `SALE`, `RESTOCK`, `ADJUSTMENT`, `RETURN`, `DAMAGE`, `TRANSFER`, `RESERVATION`, `CYCLE_COUNT`. Converts quantity to positive/negative based on type.
- [x] **Movement history** — `GET /inventory/movements` with filters `?type=&productId=&limit=&startAfter=`.
- [x] **Manual stock adjustment** — `POST /inventory/adjust` with `{productId, newQuantity, reason}`. If the change exceeds 50%, requires MANAGER.
- [x] **Product history** — `GET /inventory/history/:productId`.

**Files:** `api/inventory.ts`, `services/inventoryService.ts`, `models/stockMovement.ts`

---

## Batch and Expiration Management (Sprint 2 Requirement: Context Aware — timezone)

- [x] **List product batches** — `GET /products/:id/batches`.
- [x] **Create batch** — `POST /products/:id/batches` with `{purchaseCost, quantity, expirationDate}`. If `purchaseCost != product.costPrice`, trigger generates `PRICE_CHANGE` alert.
- [x] **Update batch** — `PATCH /batches/:id` for `remainingQty` and `expirationDate`.
- [x] **Batch actions** — `POST /batches/:id/action` with `{action: discount|return|prioritize}`.
- [x] **Expiring batches** — `GET /batches/expiring?days=30`.
- [x] **Expiration cron** — `checkExpirations` daily at 6AM `America/Bogota`. Scans batches and generates `EXPIRING_SOON` or `EXPIRED` alerts.

**Files:** `api/batches.ts`, `scheduled/checkExpirations.ts`, `models/batch.ts`

---

## Alert System (Sprint 2 Requirement: Context Aware)

- [x] **List alerts** — `GET /alerts?type=&priority=&isRead=&limit=&startAfter=`.
- [x] **Alert summary** — `GET /alerts/summary` returns `{CRITICAL: N, WARNING: N, INFO: N, total: N}`.
- [x] **Mark as read** — `PATCH /alerts/:id/read`.
- [x] **Mark all as read** — `POST /alerts/mark-all-read`.
- [x] **Alert Engine with deduplication** — `alertEngine.createAlert()` checks if an unread alert of the same `productId + type` already exists before creating a new one.
- [x] **7 alert types**: `LOW_STOCK`, `OUT_OF_STOCK`, `EXPIRING_SOON`, `EXPIRED`, `MARGIN_WARNING`, `DEAD_STOCK`, `PRICE_CHANGE`.
- [x] **3 priority levels**: `CRITICAL`, `WARNING`, `INFO`.

**Files:** `api/alerts.ts`, `services/alertEngine.ts`, `models/alert.ts`

---

## Intelligent Restocking (Sprint 2 Requirement: Smart Feature + Type 2 BQ)

- [x] **AI restock suggestions** — `GET /restock/suggestions`. Analyzes 30 days of sales, computes `avgDailySales`, `daysUntilStockout`, and `suggestedQty`. Prioritizes: HIGH (stock=0 or ≤3 days), MEDIUM (stock≤minStock or ≤7 days), LOW.
- [x] **Create purchase list** — `POST /restock/purchase-lists` with items `{productId, suggestedQty, confirmedQty, unitCost}`.
- [x] **List purchase lists** — `GET /restock/purchase-lists` paginated.
- [x] **Purchase list detail** — `GET /restock/purchase-lists/:id` with items.
- [x] **Change status** — `PATCH /restock/purchase-lists/:id` (`DRAFT → SENT → PARTIALLY_RECEIVED → RECEIVED`).
- [x] **Delivery verification** — `POST /restock/purchase-lists/:id/verify`. Scans received items, creates `RESTOCK` movements and new batches.

**Files:** `api/restock.ts`, `services/restockAIService.ts`, `models/purchaseList.ts`

---

## Analytics (Sprint 2 Requirement: Smart Feature)

- [x] **Dashboard KPIs** — `GET /analytics/dashboard` returns: `totalProducts`, `totalStockValue`, `lowStockCount`, `outOfStockCount`, `todaySales`, `todayRevenue`, `activeAlerts`. Uses `Promise.all()` for 3 parallel queries.
- [x] **Sales trend** — `GET /analytics/sales-trend?days=30` groups by day with `date-fns`.
- [x] **Stock by category** — `GET /analytics/stock-by-category`.
- [x] **Rotation ranking** — `GET /analytics/rotation?limit=20` computes `rotationRate = totalSold / currentStock`.
- [x] **Margin analysis** — `GET /analytics/margins` sorted by margin ascending.
- [x] **Waste report** — `GET /analytics/waste` (dead stock with detail).

**Files:** `api/analytics.ts`, `services/analyticsService.ts`, `models/index.ts`

---

## Reservations

- [x] **Full CRUD** — `GET/POST/PATCH/DELETE /reservations`. Creating a reservation deducts stock, canceling restores it.
- [x] **Auto-expire** — `expireReservations` cron every hour. `ACTIVE` reservations with `pickupDeadline < now()` → status `EXPIRED` + `RETURN` movement to restore stock.

**Files:** `api/reservations.ts`, `scheduled/expireReservations.ts`, `models/reservation.ts`

---

## Cycle Counting

- [x] **Create session** — `POST /cycle-count/sessions` with `{name, productIds[]}`. Generates items with `expectedQty` from current stock.
- [x] **Record count** — `PATCH /cycle-count/sessions/:sessionId/items/:itemId` with `{countedQty}`. Computes `discrepancy = countedQty - expectedQty`.
- [x] **Complete session** — `POST /cycle-count/sessions/:id/complete`. Applies adjustments via `reconcileAfterCycleCount()` using `CYCLE_COUNT` movements.

**Files:** `api/cycleCount.ts`, `services/inventoryService.ts`, `models/cycleCount.ts`

---

## Pricing

- [x] **Recalculate prices by category** — `POST /pricing/recalculate` with `{categoryId, marginTarget}`. MANAGER+ only. Updates `sellingPrice` of all products in the category to reach the target margin.

**Files:** `api/pricing.ts`, `services/pricingService.ts`

---

## Report Export

- [x] **Generate report** — `POST /exports` with `{format: PDF|EXCEL_CSV, type: products|sales|movements|inventory, dateFrom?, dateTo?}`. Generates file, uploads to Firebase Storage, returns `{url, filename}`. MANAGER+ only.

**Files:** `api/exports.ts`, `services/exportService.ts`

---

## Audit

- [x] **Audit log** — `GET /audit/logs?entityType=&userId=&action=&limit=&startAfter=`. OWNER only. Every mutation automatically generates an audit log via triggers and `auditService.logAction()`.

**Files:** `api/audit.ts`, `services/auditService.ts`, `models/auditLog.ts`

---

## Telemetry

- [x] **App events** — `POST /telemetry/events` with `{events: [{name, params?, timestamp}]}`. Batch insert to minimize requests.

**Files:** `api/telemetry.ts`

---

## Firestore Triggers (Event-Driven)

- [x] **onStockChange** — When `product.currentStock` changes → `alertEngine.checkAndCreateAlerts()` → `OUT_OF_STOCK` (CRITICAL) or `LOW_STOCK` (WARNING).
- [x] **onSaleCreated** — When `saleRecord` is created → `auditService.logAction("SALE_CREATED")`.
- [x] **onBatchCreated** — When `batch` is created → if `purchaseCost != product.costPrice` → `PRICE_CHANGE` alert (WARNING).
- [x] **onMovementCreated** — When `stockMovement` is created → `auditService.logAction("MOVEMENT_{type}")`.

**Files:** `triggers/onStockChange.ts`, `triggers/onSaleCreated.ts`, `triggers/onBatchCreated.ts`, `triggers/onMovementCreated.ts`

---

## Scheduled Functions (Cron Jobs)

- [x] **checkExpirations** — `0 6 * * *` (daily 6AM Bogotá). Scans batches with `expirationDate` within `alertConfig.expirationLeadDays` → `EXPIRING_SOON`/`EXPIRED` alerts.
- [x] **detectDeadStock** — `0 7 * * 1` (Monday 7AM Bogotá). Products with `stock > 0` and no sales in 30 days → `DEAD_STOCK` alert.
- [x] **expireReservations** — `0 * * * *` (every hour). `ACTIVE` reservations with `pickupDeadline < now()` → status `EXPIRED` + restore stock.

**Files:** `scheduled/checkExpirations.ts`, `scheduled/detectDeadStock.ts`, `scheduled/expireReservations.ts`

---

## Cross-Cutting Utilities

- [x] **Zod Validation** — 13 schemas in `utils/validators.ts`: `registerSchema`, `createProductSchema`, `createSaleSchema`, `createMovementSchema`, `adjustStockSchema`, `createBatchSchema`, `alertQuerySchema`, `createPurchaseListSchema`, `createReservationSchema`, `createCycleCountSessionSchema`, `exportSchema`, `paginationQuerySchema`, `salesSummaryQuerySchema`.
- [x] **Cursor-Based Pagination** — `utils/pagination.ts`: `limit(N+1)`, detects `hasMore`, generates `nextCursor` as document path.
- [x] **Error Handling** — `utils/errors.ts`: `AppError` class with `ErrorCode` enum and HTTP status mapping. 7 codes: `UNAUTHORIZED(401)`, `INSUFFICIENT_PERMISSIONS(403)`, `NOT_FOUND(404)`, `CONFLICT(409)`, `VALIDATION_ERROR(400)`, `APPROVAL_REQUIRED(403)`, `INTERNAL_ERROR(500)`.

---

## Sprint 2 Requirements Matrix

| Sprint Requirement | Backend Feature | Status |
|-------------------|-----------------|--------|
| Authentication | Firebase Auth + RBAC middleware + multi-tenant | ✅ |
| External Service (≠ auth) | Firebase Cloud Functions REST API (40+ endpoints) + Cloud Firestore + Firebase Storage | ✅ |
| Phone Sensor (camera/barcode) | Backend supports `registrationMethod: BARCODE_SCAN\|AI_RECOGNITION\|MANUAL` + lookup endpoints | ✅ |
| Type 2 Business Question | `restockAIService.generateSuggestions()` — restock prediction based on sales velocity | ✅ |
| Context Aware | Cron jobs with `America/Bogota` timezone, contextual alerts based on stock+expiration+margin | ✅ |
| Smart Feature | Complete analytics pipeline: KPIs, rotation ranking, margin analysis, dead stock detection, predictive restock | ✅ |
| Data Visualization (backend support) | 6 analytics endpoints feeding frontend charts | ✅ |
| Export | `POST /exports` generates PDF/CSV, uploads to Firebase Storage, returns URL | ✅ |

---

## Backend Statistics

| Metric | Value |
|--------|-------|
| REST Endpoints | 40+ |
| Route modules | 14 |
| Service files | 7 |
| Firestore triggers | 4 |
| Scheduled functions | 3 |
| Zod validation schemas | 13 |
| Firestore collections | 12 |
| Defined enums | 9 |
| Model interfaces | 14 |
| RBAC roles | 3 (OWNER, MANAGER, EMPLOYEE) |
| Alert types | 7 |
| Movement types | 8 |
