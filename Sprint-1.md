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

Small retail stores operate in highly dynamic environments where inventory decisions must be made under uncertainty, time pressure, and limited analytical support. Inventory levels are frequently tracked through manual processes or fragmented digital tools that fail to capture real-time conditions or historical demand patterns. This structural lack of reliable data leads to recurrent stockouts, excessive overstock, product expiration, inefficient purchasing cycles, and poor alignment between supply and demand. Collectively, these issues erode profit margins, reduce customer satisfaction, and constrain the long-term sustainability and scalability of small retail operations.


### 1.2 Proposed Solution

InventarIA is a mobile inventory management solution designed specifically for the operational realities of small retail businesses. The application enables real-time inventory tracking, streamlined product registration through barcode scanning or manual input, systematic monitoring of expiration dates, and the generation of analytical insights to support restocking, pricing, and operational decisions. By consolidating dispersed inventory events into a unified data layer and transforming raw data into actionable intelligence, InventarIA reduces decision uncertainty, mitigates operational risk, and supports a transition toward data-informed inventory management.


### 1.3 Revenue Model

# Revenue Model – InventarIA

## 1. Core Strategy

InventarIA follows a hybrid revenue model combining:
- SaaS subscription
- Feature-based upselling
- Transaction commissions
- Aggregated data monetization

This diversification reduces risk and increases scalability.

---

## 2. Freemium Model

### Free Plan
- Manual product registration  
- Basic low-stock alerts  
- Limited history (30 days)  
- Limited number of products  

**Justification:**  
Lowers adoption barriers for small retailers and accelerates user acquisition.

### Pro Plan (Monthly Subscription – $5 USD)
- Barcode scanning  
- Smart expiration alerts  
- Advanced reports  
- Predictive restocking recommendations  
- Unlimited history  

**Justification:**  
Delivers measurable value by reducing stockouts, waste, and operational inefficiencies. The savings typically exceed the subscription cost.

---

## 3. Add-ons & Upselling

Optional paid features:
- Advanced analytics dashboards  
- Industry benchmarking reports  
- Supplier integrations  

**Justification:**  
Increases Average Revenue Per User (ARPU) by segmenting users based on needs and digital maturity.

## 4. Marketplace Commission

When restocking is recommended, users can purchase directly from partner suppliers.

Revenue model:
- 2–5% transaction fee  
or  
- Fixed fee per generated order  

**Justification:**  
Monetizes high-intent purchase moments without disrupting user workflow. Highly scalable.



### 1.4 Value Proposal

---

## 2. PAS (Problems, Alternatives, Solutions)

To provide clearer context for the proposed solution and the surrounding problem space, we consolidated the identified issues, existing alternatives, and our corresponding solutions into the following artifact (the PAS list).

| No. | Problem | Alternative | Solution |
|---:|---|---|---|
| 1 | Inventory decisions are reactive because inventory data is fragmented, delayed, and not structured into a unified real-time visibility layer. | Store owners rely on manual counts, disconnected spreadsheets, or unsynchronized POS exports. | InventarIA centralizes and structures all inventory events into a real-time data layer, enabling accurate visibility and reliable historical tracking. |
| 2 | Replenishment cycles are misaligned with real demand velocity and expiration timelines, causing working capital immobilization and avoidable product waste. | Businesses overstock “to be safe,” reduce assortment, or accept expiration losses as normal operational cost. | InventarIA aligns restocking with demand trends and shelf-life constraints, generating optimized replenishment recommendations that protect liquidity and minimize waste. |
| 3 | Stock records drift from reality because sales, returns, damages, and internal consumption are not consistently logged, causing mismatches between the system and physical inventory. | Teams perform spot-checks, adjust quantities “by memory,” or conduct full counts only when discrepancies become critical. | InventarIA maintains a structured, audit-friendly movement log (sale, return, damage, transfer) with fast reconciliation tools and user traceability to sustain long-term accuracy. |
| 4 | Replenishment execution is inefficient because ordering is decentralized and deliveries are not systematically verified, leading to missing items, duplicates, and incorrect quantities. | Owners place orders via calls or messaging apps and verify deliveries informally using paper notes or experience. | InventarIA generates demand-based restock lists and includes a structured delivery verification workflow (scan & confirm on arrival) to ensure order accuracy. |
| 5 | Product catalogs become inconsistent over time due to duplicate entries, unit mismatches, and uncontrolled variant creation, degrading reporting quality and search reliability. | Staff repeatedly create “new” products or accept messy spreadsheets requiring constant manual cleanup. | InventarIA enforces barcode-based identification, duplicate detection, standardized units, and guided variant management, including controlled merge workflows. |
| 6 | Store owners lack structured inventory performance intelligence (sell-through rates, stock aging, rotation ranking), preventing strategic optimization of shelf space and product mix. | Decisions rely on intuition, random discounts, or habitual restocking without performance-based prioritization. | InventarIA transforms inventory data into actionable performance metrics, including rotation analytics, aging indicators, and prioritized action recommendations. |
| 7 | True SKU-level profitability is unclear due to fluctuating supplier costs, batch price differences, and discount impact, resulting in hidden margin erosion and unstable cash flow. | Prices are maintained “as usual,” negotiated informally, or discounted without clear visibility into real margins. | InventarIA tracks batch-level purchase costs, supplier price history, and discount impact to calculate real gross margin per SKU and trigger alerts when profitability thresholds are breached. |
| 8 | Shrinkage and unauthorized stock adjustments (theft, misuse, undocumented corrections) go undetected, generating unexplained inventory gaps and mistrust in records. | Businesses accept shrinkage as unavoidable, rely on occasional full counts, or depend solely on informal supervision. | InventarIA enforces role-based permissions, mandatory reason codes for adjustments, anomaly detection, and exception dashboards with cycle-count tasks for high-risk SKUs. |
| 9 | Inventory counting processes are excessively time-consuming, forcing stores to split counts across multiple days and increasing fatigue-related errors. | Owners conduct gradual counts during operating hours or postpone inventory reconciliation until discrepancies escalate. | Assisted Smart Inventory enables optimized counting routes, rapid barcode-based workflows, and structured cycle counts without interrupting operations. |
| 10 | Pricing decisions lack governance mechanisms, resulting in inconsistent markups, uncontrolled discounting, and delayed price updates when supplier costs change. | Owners manually calculate selling prices, apply fixed memory-based markups, or delay price adjustments to avoid operational friction. | InventarIA enforces structured pricing rules (default markups, category-based policies, approval workflows) and automatically recalculates prices when costs change while maintaining managerial control. |
| 11 | Tax reporting is time consuming and prone to errors because sales and inventory records are not organized in formats required for regulatory compliance. | Business owners manually gather information from spreadsheets, POS exports or handwritten records before submitting data to electronic invoicing platforms. | InventarIA organizes sales and inventory data in tax compliant formats automatically, reducing reporting time and minimizing errors. |
| 12 | Business owners struggle to make fast, data-driven decisions because sales information is not presented in a clear and visual format. | Owners review raw sales tables, spreadsheets, or basic POS summaries without structured visual insights. | InventarIA provides intuitive visual dashboards and graphs that highlight product performance trends, enabling faster and more informed decision-making. |
---

## 3. Context Canvas

InventarIA operates within small retail environments characterized by limited staffing, high transaction frequency, constrained physical storage capacity, and volatile demand patterns. Inventory data is generated continuously through sales, restocking, and product aging events. The system consolidates this data to support operational efficiency, financial control, and medium- to long-term planning under significant resource constraints.
<img width="1426" height="1074" alt="image" src="https://github.com/user-attachments/assets/38010fae-ba3a-45d4-bf34-b9e2cfea64ae" />
[Ver diseño en Canva](https://www.canva.com/design/DAHA2Zthx2I/nl0r5Qe_B365sEKG6XtHUA/view?utm_content=DAHA2Zthx2I&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

## 4. Persona Profiles


### 3.1 Analytics Persona 


To better understand the needs of a user interested in the data collected through InventarIA, including inventory events, system performance metrics, feature usage, and aggregated demand patterns, we designed the profile of an analytics-oriented persona. Diego Rincón is a small retail owner who relies on analytical insights to monitor inventory behavior, evaluate the effectiveness of application features, and support operational and business decisions related to restocking, waste reduction, and efficiency improvement.


<img width="1545" height="2000" alt="analytics Persona Template pdf pptx" src="https://github.com/user-attachments/assets/b2903aac-be5b-47e2-be0e-306f8d45c93f" />

## 5. Empathy Maps

---

## 6. Business Questions

---

## 7. VD Map

---

## 8. FS (Functional Scenarios)

## Functional Scenarios (FS)

| id | Title | Precondition | Scenario | Interaction |
|----|-------|-------------|----------|-------------|
| 1 | AI restock suggestions + create purchase list | User is logged in as owner/manager. Products have min-stock configured and inventory movements (sales/restocks) are being recorded. | As a store owner/manager, I want InventarIA to suggest what to restock and how much, so that I can avoid stockouts without overbuying and prepare my supplier order faster. | User opens “Restock” → system shows prioritized items (low stock + predicted demand) → user taps “Add to purchase list” and adjusts quantities → system saves the purchase list and marks items as “pending restock”. |
| 2 | Register sales by barcode + auto stock update | User is logged in and the camera permission is granted (or a compatible scanner is available). Product exists in the catalog. | As a cashier/employee, I want to scan a product barcode to register a sale, so that I can update inventory instantly and reduce manual errors. | User scans barcode → system identifies the product and asks quantity → user confirms → system subtracts stock, records the sale, and confirms updated stock level. If product is not found, system offers “Create product” or “Search manually”. |
| 3 | Expiration tracking + proactive alerts | User is logged in. Product supports batch/lot entries and expiration dates are recorded when receiving stock. | As a store owner/manager, I want InventarIA to warn me about products close to expiring, so that I can reduce losses by taking early action. | User registers incoming stock and enters expiration date → system stores batch → system shows “Expiring soon” list and sends alerts based on thresholds (30/14/7 days). User can mark action: discount, return, or prioritize selling. |
| 4 | Role-based inventory adjustments with reason + audit trail | Users have accounts with roles (employee vs manager). Inventory adjustments enabled in settings. | As a manager, I want every inventory adjustment to require a reason and be tracked, so that I can control shrinkage and maintain trustworthy records. | Employee selects “Adjust stock” → system requires reason and confirms quantity change → system logs who did it, when, and why. If adjustment exceeds threshold, system requests manager approval. |
| 5 | Real-time stock synchronization across devices | Multiple users logged into the same store account on different devices. | As a store owner, I want inventory changes reflected instantly across devices, so that I can avoid inconsistencies. | Sale or adjustment recorded on Device A → system updates central database → Device B refreshes automatically and shows updated stock level. |
| 6 | Guided smart cycle counting mode | Product catalog and inventory data synchronized. | As a manager, I want the system to guide inventory counting in optimized routes, so that I can reduce counting time and errors. | User activates “Smart Count” → system generates prioritized counting sequence → user scans/counts products → system records differences and suggests adjustments. |
| 7 | Barcode not found → Smart catalog lookup + national database suggestion | User logged in. Camera/scanner permission granted. Barcode not registered locally. | As a store owner, when scanning an unknown barcode, I want the system to search a shared database and suggest product details. | User scans unknown barcode → system searches national database → if found, suggests product details → user confirms/edits → product added automatically. If not found, system allows quick manual creation. |
| 8 | Assisted inventory mode with external technician support scheduling | User logged in as owner. Store profile active. Support services enabled. | As a supermarket owner, I want to request professional inventory assistance, so that I can complete inventory faster without stopping operations. | User opens “Support & Assistance” → selects scheduling → system shows slots & cost → user confirms → system generates service order → technician receives job details → report uploaded after completion. |
| 9 | Price update after supplier cost change + margin protection alert | User logged in as owner/manager. Products have purchase cost recorded. Pricing rules configured. | As a store owner/manager, I want alerts when supplier costs change and suggested selling prices, so that I can protect margins. | User records restock with new cost → system detects variation → system calculates suggested price → system shows “Margin Impact Alert” → user accepts/edits/postpones → system logs decision. |
| 10 | Dead stock detection + action recommendation | User logged in. Inventory movements recorded over time. | As a store owner/manager, I want the system to detect slow-moving products, so that I can take corrective actions. | System analyzes sales velocity & stock aging → flags “Dead Stock” items → user opens insights → system suggests actions (discount, bundle, pause restock) → user selects → system records decision. |
| 11 | Customer product reservation | User is logged in. Product exists in the catalog and has available stock. Reservation feature is enabled. | As a store employee, I want to reserve products for a customer who will arrive later, so that I can ensure the product is not sold before pickup. | Employee opens product → selects “Reserve” → enters customer name and pickup deadline → system marks quantity as “Reserved” and reduces available stock → if reservation expires, system restores quantity automatically. |
| 12 | Sales report export for accounting purposes | User is logged in as owner/manager. Sales records exist for the selected period. | As a store owner/manager, I want to export a sales report, so that I can share it with my accountant and keep formal financial records. | User opens “Reports” → selects date range and export format → system generates file including totals, taxes and product breakdown → user downloads or shares file → system logs export activity. |


## 9. QS (Quality Scenarios)

| id | Scenario name | Quality attributes | App status and context | Changes in the context | System reaction |
|---|---|---|---|---|---|
| 1 | Fast scan-to-update during peak hours | Performance, Usability | User is registering sales using barcode scanning while customers are waiting. | Many scans happen back-to-back (busy hour) on a mid-range device. | The app confirms each scan and updates stock **within 2 seconds**, keeping the UI responsive. If connectivity is weak, it confirms locally and queues sync without blocking the cashier flow. |
| 2 | Data integrity under offline mode + later sync | Reliability, Data integrity | User is recording sales/restocks/adjustments in a store with unstable internet. | Connection drops while multiple operations are being recorded. | The app saves operations locally with a clear “Pending sync” indicator, prevents duplicates, and auto-syncs when connection returns. Conflicts are resolved safely (e.g., adjustment conflicts require manager review). |
| 3 | Secure access for multi-role store staff | Security, Accountability | The user is on the login screen or already authenticated in the app. | A non-manager user tries to access restricted actions (e.g., deleting products, exporting data, large stock adjustments). | The system blocks the action, displays a clear permission message, and records the attempt in an audit log. Repeated attempts trigger a notification to the store manager/admin. |
| 4 | Accurate analytics with incomplete or noisy data | Accuracy, Robustness | The user opens analytics (sales trends, top products, margin overview). | Some entries are missing fields (e.g., cost not set), duplicated, or have outlier values due to manual input errors. | The system computes metrics using safe defaults and validation rules (e.g., flags missing cost, excludes impossible negatives, highlights suspicious outliers). It shows a “Data quality” banner with actionable fixes instead of presenting misleading totals. |
| 5 | Consistent real-time synchronization under high concurrency | Scalability, Consistency | Multiple employees are registering sales simultaneously in different devices. | Concurrent updates occur on the same product stock. | The backend ensures atomic operations and prevents race conditions, maintaining consistent stock levels across devices without data corruption. |
| 6 | Secure data transmission and storage | Security, Privacy | Users are logging in and transmitting sales, pricing, and supplier data to the cloud backend. | Sensitive data travels through public networks. | All data is encrypted in transit (HTTPS/TLS) and stored securely. Unauthorized interception attempts do not expose readable information. |
| 7 | Assisted inventory completion within operational hours | Performance, Operational efficiency, Usability | The store is open and customers are being served while a full inventory session is scheduled. | Inventory must be completed without interrupting sales flow and within a limited time window (e.g., same-day completion). | The system generates optimized counting routes (by aisle/category), minimizes repeated scans through barcode preloading, and allows parallel counting by multiple users. It ensures the full inventory session can be completed within a predefined target time (e.g., < 4 hours for small stores) without blocking sales registration. |
| 8 | Automatic margin recalculation after supplier price change | Accuracy, Consistency, Business integrity | The owner registers a new purchase invoice where supplier costs have changed for several products. | Product cost differs from previous batch, affecting expected margin and selling price. | The system recalculates margins instantly, compares them with configured targets, and highlights products where margin falls below threshold. It suggests updated prices while preserving historical pricing records and requiring confirmation before applying changes. No silent price overrides occur. |
| 9 | Graceful recovery after unexpected app interruption | Reliability, Fault tolerance, Data integrity | The user is actively registering sales or counting inventory. | The app closes unexpectedly (crash, OS kill, battery drain). | Upon reopening, the system restores the previous session state, preserves unsaved operations from local storage, and clearly informs the user what was recovered. No inventory movements are lost or duplicated. |
| 10 | Clear alert prioritization under notification overload | Usability, Performance, Decision support | The user receives multiple alerts (low stock, expiration, margin warnings). | Many alerts are triggered within a short time window. | The system groups and prioritizes alerts by urgency and impact (e.g., out-of-stock > expiring soon > low margin), avoids notification spam, and presents a summarized “Action Center” view. The UI remains responsive and supports quick decision-making. |
| 11 | App update without losing configuration or data | Maintainability, Reliability | Store is actively using the app with stored inventory, sales data and user sessions. | A new version of the application is installed. | The system performs automatic data migration, preserves configuration and active accounts, and resumes normal operation without requiring reconfiguration or losing information. |
| 12 | Language and regional configuration adaptation | Internationalization, Usability | Store profile includes region and language settings. | User changes language, currency symbol or number/date format. | The system updates labels, currency display, tax calculation format and date/number formats immediately, without modifying stored inventory or sales data. |




## 10. Ethics Video









