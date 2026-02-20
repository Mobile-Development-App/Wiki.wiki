# Sprint 1 – Solution context and design (InventarIA)

## Index
- [1. Problem details](#1-problem-details)
  - [1.1 Problem](#11-problem)
  - [1.2 Proposed Solution](#12-proposed-solution)
  - [1.3 Revenue Model](#13-revenue-model)
  - [1.4 Value Proposal](#14-value-proposal)
- [2. PAS (Problems, Alternatives, Solutions)](#2-pas-problems-alternatives-solutions)
- [3. Context Canvas](#3-context-canvas)
- [4. Persona Profiles](#4-persona-profiles)
- [5. Empathy Maps](#5-empathy-maps)
- [6. Business Questions](#6-business-questions)
- [7. VD Map](#7-vd-map)
- [8. FS (Functional Scenarios)](#8-fs-functional-scenarios)
- [9. QS (Quality Scenarios)](#9-qs-quality-scenarios)
- [10. Ethics Video](#10-ethics-video)

---

## 1. Problem details

### 1.1 Problem

### 1.2 Proposed Solution

### 1.3 Revenue Model

### 1.4 Value Proposal

---

## 2. PAS (Problems, Alternatives, Solutions)

---

## 3. Context Canvas

---

## 4. Persona Profiles

---

## 5. Empathy Maps

---

## 6. Business Questions

---

## 7. VD Map

---

## 8. FS (Functional Scenarios)

| id | Title | Precondition | Scenario | Interaction |
|---|---|---|---|---|
| 1 | AI restock suggestions + create purchase list | User is logged in as owner/manager. Products have min-stock configured and inventory movements (sales/restocks) are being recorded. | As a store owner/manager, I want **InventarIA to suggest what to restock and how much**, so that I can **avoid stockouts without overbuying** and prepare my supplier order faster. | User opens “Restock” → system shows prioritized items (low stock + predicted demand) → user taps “Add to purchase list” and adjusts quantities → system saves the purchase list and marks items as “pending restock”. |
| 2 | Register sales by barcode + auto stock update | User is logged in and the camera permission is granted (or a compatible scanner is available). Product exists in the catalog. | As a cashier/employee, I want to **scan a product barcode to register a sale**, so that I can **update inventory instantly and reduce manual errors**. | User scans barcode → system identifies the product and asks quantity → user confirms → system subtracts stock, records the sale, and confirms the updated stock level. If the product is not found, system offers “Create product” or “Search manually”. |
| 3 | Expiration tracking + proactive alerts | The user is logged in. The product supports batch/lot entries and expiration dates are recorded when receiving stock (manual or scan). | As a store owner/manager, I want **InventarIA to warn me about products that are close to expiring**, so that I can **reduce losses by taking action early (discount, return, or prioritize selling)**. | User registers incoming stock and enters expiration date → system stores the batch → system shows “Expiring soon” list and sends alerts based on configurable thresholds (e.g., 30/14/7 days). User can mark an action: discount, return, or move to priority shelf. |
| 4 | Role-based inventory adjustments with reason + audit trail | Users have accounts with roles (employee vs manager). Inventory adjustments are enabled in settings. | As a manager, I want **every inventory adjustment to require a reason and be tracked by user and timestamp**, so that I can **control shrinkage and keep inventory trustworthy**. | Employee selects “Adjust stock” → system requires reason (damage, theft, counting correction, supplier issue) and confirms the quantity change → system logs who did it, when, and why. If the adjustment exceeds a threshold, system requests manager approval. |
| 5 | Real-time stock synchronization across devices | Multiple users are logged into the same store account on different devices. | As a store owner, I want **inventory changes to be reflected instantly across all devices**, so that I can **avoid inconsistencies between cashier and manager views**. | A sale or adjustment is recorded on Device A → system updates central database → Device B automatically refreshes and shows the updated stock level in real time. |
| 6 | Guided smart cycle counting mode | Product catalog and inventory data are synchronized. | As a manager, I want **the system to guide inventory counting in optimized routes**, so that I can **reduce counting time and minimize human error**. | User activates “Smart Count” → system generates prioritized counting sequence based on discrepancies and movement frequency → user scans/counts products → system records differences and suggests adjustments. |



## 9. QS (Quality Scenarios)

| id | Scenario name | Quality attributes | App status and context | Changes in the context | System reaction |
|---|---|---|---|---|---|
| 1 | Fast scan-to-update during peak hours | Performance, Usability | User is registering sales using barcode scanning while customers are waiting. | Many scans happen back-to-back (busy hour) on a mid-range device. | The app confirms each scan and updates stock **within 2 seconds**, keeping the UI responsive. If connectivity is weak, it confirms locally and queues sync without blocking the cashier flow. |
| 2 | Data integrity under offline mode + later sync | Reliability, Data integrity | User is recording sales/restocks/adjustments in a store with unstable internet. | Connection drops while multiple operations are being recorded. | The app saves operations locally with a clear “Pending sync” indicator, prevents duplicates, and auto-syncs when connection returns. Conflicts are resolved safely (e.g., adjustment conflicts require manager review). |
| 3 | Secure access for multi-role store staff | Security, Accountability | The user is on the login screen or already authenticated in the app. | A non-manager user tries to access restricted actions (e.g., deleting products, exporting data, large stock adjustments). | The system blocks the action, displays a clear permission message, and records the attempt in an audit log. Repeated attempts trigger a notification to the store manager/admin. |
| 4 | Accurate analytics with incomplete or noisy data | Accuracy, Robustness | The user opens analytics (sales trends, top products, margin overview). | Some entries are missing fields (e.g., cost not set), duplicated, or have outlier values due to manual input errors. | The system computes metrics using safe defaults and validation rules (e.g., flags missing cost, excludes impossible negatives, highlights suspicious outliers). It shows a “Data quality” banner with actionable fixes instead of presenting misleading totals. |
| 5 | Consistent real-time synchronization under high concurrency | Scalability, Consistency | Multiple employees are registering sales simultaneously in different devices. | Concurrent updates occur on the same product stock. | The backend ensures atomic operations and prevents race conditions, maintaining consistent stock levels across devices without data corruption. |
| 6 | Secure data transmission and storage | Security, Privacy | Users are logging in and transmitting sales, pricing, and supplier data to the cloud backend. | Sensitive data travels through public networks. | All data is encrypted in transit (HTTPS/TLS) and stored securely. Unauthorized interception attempts do not expose readable information. |




## 10. Ethics Video









