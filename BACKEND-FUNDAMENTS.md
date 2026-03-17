# InventarIA — Backend REST API Specification
 
> Derived from UML Class Diagram + 12 Functional Scenarios + 12 Quality Scenarios  
> Architecture: RESTful API · JWT Bearer Auth · Role-Based Access Control  

---
 
## Authentication headers
 
All endpoints (except auth) require:
```
Authorization: Bearer <jwt_token>
X-Store-Id: <store_uuid>
```
 
Roles: `OWNER` > `MANAGER` > `EMPLOYEE`
 
---
 
## 1. Auth & Users (`/auth`, `/users`)
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| POST | `/auth/register` | Create store + owner account | Onboarding | Public |
| POST | `/auth/login` | Login → JWT + refresh token | Onboarding | Public |
| POST | `/auth/refresh` | Refresh expired JWT | QS3 | Public |
| POST | `/auth/logout` | Invalidate session | QS3 | Any |
| GET | `/users` | List store team members | FS4 | MANAGER |
| POST | `/users` | Invite new team member | FS4 | OWNER |
| PATCH | `/users/:id` | Update user role/status | FS4 | OWNER |
| DELETE | `/users/:id` | Deactivate user | FS4 | OWNER |
| GET | `/users/me` | Get current user profile | - | Any |
 
### Register — `POST /auth/register`
```json
{
  "storeName": "La Despensa de Oriente",
  "email": "edna@ladespensa.co",
  "password": "securePass123",
  "name": "Edna Romero",
  "currency": "COP",
  "language": "es",
  "timezone": "America/Bogota"
}
```
Response: `201` → `{ store, user, accessToken, refreshToken }`
 
---
 
## 2. Store Configuration (`/store`)
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/store` | Get store profile + settings | View 14 | EMPLOYEE |
| PATCH | `/store` | Update store info | View 14 | OWNER |
| PATCH | `/store/settings` | Toggle features (darkMode, predictiveRestock, language) | QS12 | OWNER |
| GET | `/store/alert-config` | Get alert thresholds | FS3 | MANAGER |
| PATCH | `/store/alert-config` | Update alert thresholds | FS3 | OWNER |
 
### Update settings — `PATCH /store/settings`
```json
{
  "darkMode": true,
  "predictiveRestockEnabled": true,
  "language": "es",
  "currency": "COP"
}
```
 
---
 
## 3. Categories (`/categories`)
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/categories` | List all categories | View 4 | EMPLOYEE |
| POST | `/categories` | Create category | FS6 | MANAGER |
| PATCH | `/categories/:id` | Update category | - | MANAGER |
| DELETE | `/categories/:id` | Delete category (if empty) | - | OWNER |
 
---
 
## 4. Suppliers (`/suppliers`)
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/suppliers` | List all suppliers | View 10 | EMPLOYEE |
| POST | `/suppliers` | Register supplier | FS1 | MANAGER |
| PATCH | `/suppliers/:id` | Update supplier info | - | MANAGER |
| DELETE | `/suppliers/:id` | Remove supplier | - | OWNER |
| GET | `/suppliers/:id/price-history` | Supplier cost history per product | FS9, PAS7 | MANAGER |
 
---
 
## 5. Products (`/products`) — Core CRUD + Smart Features
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/products` | List products (filters: category, stockStatus, search) | View 4 | EMPLOYEE |
| GET | `/products/:id` | Product detail + margin + batches | View 5 | EMPLOYEE |
| POST | `/products` | Create product (manual entry) | View 6 | EMPLOYEE |
| PATCH | `/products/:id` | Update product info | View 5 | EMPLOYEE |
| DELETE | `/products/:id` | Soft-delete product | - | MANAGER |
| GET | `/products/low-stock` | Products below minStock | View 8, FS3 | EMPLOYEE |
| GET | `/products/out-of-stock` | Products with stock = 0 | View 8 | EMPLOYEE |
| GET | `/products/expiring-soon` | Products near expiration | FS3 | EMPLOYEE |
| GET | `/products/dead-stock` | Products flagged as slow-moving | FS10 | MANAGER |
| POST | `/products/:id/variants` | Add product variant (size, flavor, etc.) | PAS5 | MANAGER |
| GET | `/products/:id/variants` | List product variants | PAS5 | EMPLOYEE |
| DELETE | `/products/:id/variants/:vid` | Remove variant | PAS5 | MANAGER |
| POST | `/products/:id/merge` | Merge duplicate product into this one | PAS5 | MANAGER |
 
### Create product — `POST /products`
```json
{
  "name": "Arroz Diana 500g",
  "barcode": "7702085000123",
  "categoryId": "uuid-cat-granos",
  "supplierId": "uuid-supplier-diana",
  "costPrice": 3200,
  "sellingPrice": 4500,
  "minStock": 10,
  "location": "Pasillo 3, Estante B",
  "unit": "unidad",
  "registrationMethod": "BARCODE_SCAN"
}
```
Response: `201` → `{ product }` (margin auto-calculated: 40.6%)
 
### Filters — `GET /products?status=low_stock&category=uuid&search=arroz&page=1&limit=20`
 
---
 
## 6. Barcode & AI Scan (`/scan`) — FS2, FS7
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| POST | `/scan/barcode` | Lookup barcode in local catalog | FS2 | EMPLOYEE |
| POST | `/scan/barcode/lookup` | Lookup in national barcode DB (external API) | FS7 | EMPLOYEE |
| POST | `/scan/ai-recognize` | AI image recognition → product suggestion | View 7 | EMPLOYEE |
 
### Barcode scan — `POST /scan/barcode`
```json
{ "barcode": "7702085000123" }
```
Response if found: `200` → `{ product, found: true }`  
Response if not found: `200` → `{ found: false, suggestions: [...] }` (triggers FS7 national lookup)
 
### AI recognition — `POST /scan/ai-recognize`
```
Content-Type: multipart/form-data
image: <product_photo>
```
Response: `200` → `{ suggestedName, suggestedCategory, confidence: 0.87 }`
 
---
 
## 7. Stock Movements (`/inventory`) — FS2, FS4
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| POST | `/inventory/movements` | Record any stock movement | FS2, FS4 | EMPLOYEE |
| GET | `/inventory/movements` | List movements (filters: product, type, dateRange) | PAS3 | EMPLOYEE |
| GET | `/inventory/movements/:id` | Movement detail | PAS3 | EMPLOYEE |
| POST | `/inventory/adjust` | Manual stock adjustment (requires reason) | FS4, PAS8 | EMPLOYEE* |
| GET | `/inventory/history/:productId` | Full movement history for product | PAS3 | EMPLOYEE |
 
*If adjustment exceeds threshold, requires MANAGER approval (QS3, PAS8)
 
### Record sale — `POST /inventory/movements`
```json
{
  "productId": "uuid-product",
  "type": "SALE",
  "quantity": 2,
  "batchId": "uuid-batch-oldest"
}
```
Response: `201` → `{ movement, updatedStock: 43 }`  
Side effects: triggers alert check (low stock, out of stock), logs to AuditLog
 
### Manual adjustment — `POST /inventory/adjust`
```json
{
  "productId": "uuid-product",
  "quantity": -3,
  "reason": "DAMAGE",
  "notes": "Producto dañado por humedad"
}
```
If `|quantity| > threshold` and user is EMPLOYEE → `403 { requiresApproval: true, pendingId: "uuid" }`
 
---
 
## 8. Batches & Expiration (`/batches`) — FS3
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/products/:id/batches` | List batches for product | FS3 | EMPLOYEE |
| POST | `/products/:id/batches` | Register new batch (restock arrival) | FS3, FS9 | EMPLOYEE |
| PATCH | `/batches/:id` | Update batch info (e.g., correct expiration) | FS3 | MANAGER |
| POST | `/batches/:id/action` | Mark action: discount, return, prioritize | FS3 | MANAGER |
| GET | `/batches/expiring` | All batches expiring within N days (store-wide) | FS3 | EMPLOYEE |
 
### Register batch — `POST /products/:id/batches`
```json
{
  "supplierId": "uuid-supplier",
  "purchaseCost": 3400,
  "quantity": 50,
  "expirationDate": "2026-09-15"
}
```
Side effects: if `purchaseCost != product.costPrice` → triggers margin recalculation alert (FS9)
 
---
 
## 9. Alerts & Notifications (`/alerts`) — FS3, QS10
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/alerts` | List alerts (filters: type, priority, isRead) | View 8, QS10 | EMPLOYEE |
| GET | `/alerts/summary` | Grouped alert count by priority | QS10 | EMPLOYEE |
| PATCH | `/alerts/:id/read` | Mark alert as read | View 8 | EMPLOYEE |
| POST | `/alerts/mark-all-read` | Bulk mark as read | View 8 | EMPLOYEE |
| DELETE | `/alerts/:id` | Dismiss alert | - | MANAGER |
 
### Alert summary — `GET /alerts/summary`
```json
{
  "critical": 3,
  "warning": 7,
  "info": 12,
  "unread": 15,
  "topAlerts": [
    { "id": "...", "type": "OUT_OF_STOCK", "priority": "CRITICAL", "message": "Leche Alquería 1L agotado", "productId": "..." },
    { "id": "...", "type": "EXPIRING_SOON", "priority": "WARNING", "message": "Yogurt Alpina vence en 5 días", "productId": "..." }
  ]
}
```
 
---
 
## 10. Restock & Purchase Lists (`/restock`) — FS1
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/restock/suggestions` | AI-generated restock recommendations | FS1, View 9 | MANAGER |
| POST | `/restock/purchase-lists` | Create purchase list (from suggestions or manual) | FS1, View 10 | MANAGER |
| GET | `/restock/purchase-lists` | List all purchase lists | View 10 | MANAGER |
| GET | `/restock/purchase-lists/:id` | Purchase list detail with items | View 10 | MANAGER |
| PATCH | `/restock/purchase-lists/:id` | Update status (send, receive) | FS1 | MANAGER |
| POST | `/restock/purchase-lists/:id/items` | Add item to list | FS1 | MANAGER |
| PATCH | `/restock/purchase-lists/:id/items/:itemId` | Update item qty/cost | FS1 | MANAGER |
| DELETE | `/restock/purchase-lists/:id/items/:itemId` | Remove item from list | FS1 | MANAGER |
| POST | `/restock/purchase-lists/:id/verify` | Delivery verification (scan & confirm) | FS1, PAS4 | EMPLOYEE |
 
### AI suggestions — `GET /restock/suggestions`
```json
{
  "suggestions": [
    {
      "productId": "uuid",
      "productName": "Arroz Diana 500g",
      "currentStock": 3,
      "minStock": 10,
      "suggestedQty": 20,
      "urgency": "HIGH",
      "reason": "BELOW_MIN_STOCK",
      "estimatedDemand7d": 15,
      "supplierId": "uuid",
      "supplierName": "Distribuidora Diana",
      "unitCost": 3200
    }
  ]
}
```
 
### Delivery verification — `POST /restock/purchase-lists/:id/verify`
```json
{
  "items": [
    { "itemId": "uuid", "receivedQty": 48, "verified": true },
    { "itemId": "uuid", "receivedQty": 0, "verified": false, "notes": "No entregado" }
  ]
}
```
Side effects: creates StockMovement(RESTOCK) per verified item, creates Batch entries, updates product stock
 
---
 
## 11. Reservations (`/reservations`) — FS11
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/reservations` | List active reservations | FS11 | EMPLOYEE |
| POST | `/reservations` | Reserve product for customer | FS11 | EMPLOYEE |
| PATCH | `/reservations/:id` | Update reservation (pickup, cancel) | FS11 | EMPLOYEE |
 
### Create reservation — `POST /reservations`
```json
{
  "productId": "uuid",
  "customerName": "Carlos Martínez",
  "quantity": 2,
  "pickupDeadline": "2026-03-18T18:00:00Z"
}
```
Side effects: reduces available stock, creates StockMovement(RESERVATION). If deadline expires → auto-restore stock.
 
---
 
## 12. Cycle Count (`/cycle-count`) — FS6
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| POST | `/cycle-count/sessions` | Start new smart count session | FS6, QS7 | MANAGER |
| GET | `/cycle-count/sessions/:id` | Get session with items + progress | FS6 | EMPLOYEE |
| PATCH | `/cycle-count/sessions/:id/items/:itemId` | Submit counted qty for item | FS6 | EMPLOYEE |
| POST | `/cycle-count/sessions/:id/complete` | Finalize session + apply adjustments | FS6 | MANAGER |
| GET | `/cycle-count/sessions` | List past sessions | FS6 | MANAGER |
 
### Start session — `POST /cycle-count/sessions`
```json
{ "mode": "SMART" }
```
Response: `201` → `{ session, items: [...] }` (system generates optimized counting route based on priority: high-value, high-discrepancy, expiring)
 
---
 
## 13. Pricing Rules (`/pricing`) — FS9, PAS10
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/pricing/rules` | List pricing rules | PAS10 | MANAGER |
| POST | `/pricing/rules` | Create pricing rule for category | PAS10 | OWNER |
| PATCH | `/pricing/rules/:id` | Update rule (markup, auto-recalculate) | PAS10 | OWNER |
| DELETE | `/pricing/rules/:id` | Delete rule | PAS10 | OWNER |
| POST | `/pricing/recalculate` | Trigger manual price recalculation | FS9 | MANAGER |
| GET | `/pricing/margin-alerts` | Products below margin threshold | FS9, PAS7 | MANAGER |
 
---
 
## 14. Sales (`/sales`) — FS2
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| POST | `/sales` | Register sale (via barcode scan or manual) | FS2 | EMPLOYEE |
| GET | `/sales` | List sales (filters: dateRange, product) | View 11 | EMPLOYEE |
| GET | `/sales/summary` | Aggregated sales summary (daily/weekly/monthly) | View 11 | MANAGER |
 
### Register sale — `POST /sales`
```json
{
  "items": [
    { "productId": "uuid", "quantity": 2, "unitPrice": 4500 },
    { "productId": "uuid", "quantity": 1, "unitPrice": 8900 }
  ]
}
```
Response: `201` → `{ saleRecords: [...], total: 17900 }`  
Side effects: stock subtracted, movements created, alerts checked
 
---
 
## 15. Analytics (`/analytics`) — View 11, View 12
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/analytics/dashboard` | KPI cards (total products, low stock, out of stock, inventory value) | View 2/3 | EMPLOYEE |
| GET | `/analytics/sales-trend` | Sales over time (7d, 30d, 90d, 1y) | View 11 | MANAGER |
| GET | `/analytics/stock-by-category` | Stock levels per category | View 12 | MANAGER |
| GET | `/analytics/category-distribution` | Product count per category (donut chart) | View 12 | MANAGER |
| GET | `/analytics/rotation` | Product rotation ranking (fast vs slow movers) | PAS6 | MANAGER |
| GET | `/analytics/margins` | Margin overview per product/category | PAS7 | OWNER |
| GET | `/analytics/waste` | Expiration waste metrics | FS3 | MANAGER |
| GET | `/analytics/dead-stock` | Dead stock report with action suggestions | FS10 | MANAGER |
 
### Dashboard KPIs — `GET /analytics/dashboard`
```json
{
  "totalProducts": 847,
  "lowStockCount": 23,
  "outOfStockCount": 5,
  "inventoryValue": 45320000,
  "weeklySalesTrend": [
    { "date": "2026-03-10", "total": 1250000 },
    { "date": "2026-03-11", "total": 980000 }
  ]
}
```
 
---
 
## 16. Export & Reports (`/exports`) — FS12
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| POST | `/exports` | Generate export (PDF or CSV) | FS12, View 13 | MANAGER |
| GET | `/exports` | List generated exports | FS12 | MANAGER |
| GET | `/exports/:id/download` | Download export file | FS12 | MANAGER |
 
### Generate export — `POST /exports`
```json
{
  "format": "PDF",
  "dateRange": { "from": "2026-03-01", "to": "2026-03-15" },
  "includeCharts": true
}
```
 
---
 
## 17. Support Requests (`/support`) — FS8
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| POST | `/support/requests` | Schedule professional inventory assistance | FS8 | OWNER |
| GET | `/support/requests` | List support requests | FS8 | OWNER |
| PATCH | `/support/requests/:id` | Update/cancel request | FS8 | OWNER |
| GET | `/support/slots` | Get available scheduling slots | FS8 | OWNER |
 
---
 
## 18. Audit Log (`/audit`) — FS4, PAS8, QS3
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| GET | `/audit/logs` | List audit entries (filters: user, action, entity, dateRange) | FS4, PAS8 | OWNER |
| GET | `/audit/logs/:id` | Audit entry detail (oldValue/newValue diff) | FS4 | OWNER |
 
---
 
## 19. App Telemetry (`/telemetry`) — BQ Type 1
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| POST | `/telemetry/events` | Batch submit app usage events | BQ1, BQ4-5 | Any |
| POST | `/telemetry/crashes` | Report crash | BQ1 | Any |
 
### Batch events — `POST /telemetry/events`
```json
{
  "events": [
    { "screen": "inventory_list", "action": "filter_low_stock", "durationMs": 450, "timestamp": "..." },
    { "screen": "scan", "action": "barcode_scanned", "durationMs": 1200, "timestamp": "..." }
  ]
}
```
 
---
 
## 20. Sync (`/sync`) — FS5, QS2, QS9
 
| Method | Endpoint | Description | FS/QS | Min Role |
|--------|----------|-------------|-------|----------|
| POST | `/sync/push` | Push local offline operations to server | QS2 | EMPLOYEE |
| GET | `/sync/pull` | Pull changes since last sync timestamp | FS5 | EMPLOYEE |
| GET | `/sync/status` | Check pending sync queue | QS9 | EMPLOYEE |
 
### Push offline ops — `POST /sync/push`
```json
{
  "lastSyncTimestamp": "2026-03-16T10:30:00Z",
  "operations": [
    { "type": "SALE", "data": { "productId": "...", "quantity": 1 }, "localTimestamp": "..." },
    { "type": "ADJUSTMENT", "data": { "productId": "...", "quantity": -2, "reason": "DAMAGE" }, "localTimestamp": "..." }
  ]
}
```
Response: `200` → `{ accepted: 2, conflicts: [], serverTimestamp: "..." }`
 
---
 
## Error responses (standard)
 
```json
{
  "error": {
    "code": "INSUFFICIENT_PERMISSIONS",
    "message": "This action requires MANAGER role or higher",
    "status": 403
  }
}
```
 
| Code | Status | Description |
|------|--------|-------------|
| `UNAUTHORIZED` | 401 | Missing or invalid JWT |
| `INSUFFICIENT_PERMISSIONS` | 403 | Role too low for action |
| `NOT_FOUND` | 404 | Resource not found |
| `CONFLICT` | 409 | Duplicate barcode, sync conflict |
| `VALIDATION_ERROR` | 422 | Invalid request body |
| `APPROVAL_REQUIRED` | 403 | Adjustment exceeds threshold |
| `RATE_LIMITED` | 429 | Too many requests |
 
---
 
## Pagination (standard)
 
All list endpoints support:
```
?page=1&limit=20&sortBy=createdAt&order=desc
```
Response includes:
```json
{
  "data": [...],
  "pagination": { "page": 1, "limit": 20, "total": 847, "totalPages": 43 }
}
```
 
---
 
## WebSocket events (real-time sync — FS5, QS5)
 
Connection: `wss://api.inventaria.app/v1/ws?token=<jwt>`
 
| Event | Direction | Description |
|-------|-----------|-------------|
| `stock.updated` | Server → Client | Product stock changed on another device |
| `alert.created` | Server → Client | New alert generated |
| `purchase.status_changed` | Server → Client | Purchase list status updated |
| `reservation.expired` | Server → Client | Reservation auto-expired |
 
---
 
## Tech stack recommendation
 
| Layer | Technology | Justification |
|-------|-----------|---------------|
| Runtime | Node.js + Express/Fastify | Ecosystem, async I/O, team familiarity (FS5 real-time) |
| ORM | Prisma | Type-safe, migrations, PostgreSQL native |
| Database | PostgreSQL 16 | JSONB for flexible fields, robust transactions (QS5) |
| Auth | JWT + bcrypt + refresh tokens | Stateless, role-based (QS3, QS6) |
| Real-time | Socket.io or native WS | Multi-device sync (FS5) |
| AI/ML | Python microservice (FastAPI) | Predictive restock, dead stock detection |
| Object storage | AWS S3 / Cloudflare R2 | Export PDFs, product images |
| Push notifications | APNS + FCM | Alert delivery |
| Barcode lookup | Open Food Facts API / national DB | FS7 external catalog |
| Cache | Redis | Session management, rate limiting |
| Deployment | Docker + AWS ECS (or Railway) | Scalable containers (QS5) |

## 21. Layered architecture diagram
<img width="2125" height="2563" alt="inventaria_backend_architecture" src="https://github.com/user-attachments/assets/002daacc-b5fe-49b7-bc67-d06f62f2c3a5" />


