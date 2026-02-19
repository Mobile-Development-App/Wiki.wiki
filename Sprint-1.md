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

> Note: the value of the FS, related to the solution and the users, is in **Bold**.

| id | Title | Precondition | Scenario | Interaction |
|---|---|---|---|---|
| 1 | AI restock suggestions + create purchase list | User is logged in as owner/manager. Products have min-stock configured and inventory movements (sales/restocks) are being recorded. | As a store owner/manager, I want **InventarIA to suggest what to restock and how much**, so that I can **avoid stockouts without overbuying** and prepare my supplier order faster. | User opens “Restock” → system shows prioritized items (low stock + predicted demand) → user taps “Add to purchase list” and adjusts quantities → system saves the purchase list and marks items as “pending restock”. |
| 2 | Register sales by barcode + auto stock update | User is logged in and the camera permission is granted (or a compatible scanner is available). Product exists in the catalog. | As a cashier/employee, I want to **scan a product barcode to register a sale**, so that I can **update inventory instantly and reduce manual errors**. | User scans barcode → system identifies the product and asks quantity → user confirms → system subtracts stock, records the sale, and confirms the updated stock level. If the product is not found, system offers “Create product” or “Search manually”. |

---

## 9. QS (Quality Scenarios)

| id | Scenario name | Quality attributes | App status and context | Changes in the context | System reaction |
|---|---|---|---|---|---|
| 1 | Fast scan-to-update during peak hours | Performance, Usability | User is registering sales using barcode scanning while customers are waiting. | Many scans happen back-to-back (busy hour) on a mid-range device. | The app confirms each scan and updates stock **within 2 seconds**, keeping the UI responsive. If connectivity is weak, it confirms locally and queues sync without blocking the cashier flow. |
| 2 | Data integrity under offline mode + later sync | Reliability, Data integrity | User is recording sales/restocks/adjustments in a store with unstable internet. | Connection drops while multiple operations are being recorded. | The app saves operations locally with a clear “Pending sync” indicator, prevents duplicates, and auto-syncs when connection returns. Conflicts are resolved safely (e.g., adjustment conflicts require manager review). |

---

## 10. Ethics Video









