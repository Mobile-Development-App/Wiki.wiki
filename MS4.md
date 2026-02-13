# MS4 – Defining the Solution and Data Perspective {#ms4--defining-the-solution-and-data-perspective}

## Index

- [MS4 – Defining the Solution and Data Perspective](#ms4--defining-the-solution-and-data-perspective)
- [1. Problem Description](#1-problem-description)
- [2. Solution Description](#2-solution-description)
- [3. Personas](#3-personas)
  - [3.1 Existing Personas](#31-existing-personas)
  - [3.2 Analytics Persona](#32-analytics-persona)
- [4. Problems–Alternatives–Solutions (PAS)](#4-problemsalternativessolutions-pas)
- [5. Context Canvas](#5-context-canvas)
- [6. Business Questions](#6-business-questions)
  - [6.1 Type 1 – App’s Telemetry](#61-type-1--apps-telemetry)
  - [6.2 Type 2 – Direct User Experience Improvement](#62-type-2--direct-user-experience-improvement)
  - [6.3 Type 3 – Features Analysis](#63-type-3--features-analysis)
  - [6.4 Type 4 – Benefits from Data](#64-type-4--benefits-from-data)
  - [6.5 Type* – Mixed (UX + Features + Business Value)](#65-type--mixed-ux--features--business-value)

- [7. Value–Data (VD) Map](#7-valuedata-vd-map)

---

## 1. Problem Description 

Small retail stores operate in highly dynamic environments where inventory decisions must be made under uncertainty, time pressure, and limited analytical support. Inventory levels are frequently tracked through manual processes or fragmented digital tools that fail to capture real-time conditions or historical demand patterns. This structural lack of reliable data leads to recurrent stockouts, excessive overstock, product expiration, inefficient purchasing cycles, and poor alignment between supply and demand. Collectively, these issues erode profit margins, reduce customer satisfaction, and constrain the long-term sustainability and scalability of small retail operations.

---

## 2. Solution Description 

InventarIA is a mobile inventory management solution designed specifically for the operational realities of small retail businesses. The application enables real-time inventory tracking, streamlined product registration through barcode scanning or manual input, systematic monitoring of expiration dates, and the generation of analytical insights to support restocking, pricing, and operational decisions. By consolidating dispersed inventory events into a unified data layer and transforming raw data into actionable intelligence, InventarIA reduces decision uncertainty, mitigates operational risk, and supports a transition toward data-informed inventory management.

---

## 3. Personas 

### 3.1 Existing Personas 

Valentina Rodríguez – Owner of a neighborhood grocery store  
Camila Rojas – Manager of a convenience store  
Edna Romero – Small supermarket owner and supplier liaison  

---

### 3.2 Analytics Persona 


To better understand the needs of a user interested in the data collected through InventarIA, including inventory events, system performance metrics, feature usage, and aggregated demand patterns, we designed the profile of an analytics-oriented persona. Diego Rincón is a small retail owner who relies on analytical insights to monitor inventory behavior, evaluate the effectiveness of application features, and support operational and business decisions related to restocking, waste reduction, and efficiency improvement.

<img width="1545" height="2000" alt="analytics Persona Template pdf pptx" src="https://github.com/user-attachments/assets/0e40c396-6db1-4ce3-ba13-1cbfe1715a46" />




## 4. Problems–Alternatives–Solutions (PAS) 

| No. | Problem | Alternative | Solution |
|---:|---|---|---|
| 1 | Inventory decisions are predominantly reactive due to the absence of real-time visibility and historical demand analysis. | Store owners rely on intuition, manual counts, or periodically updated spreadsheets. | InventarIA continuously captures inventory events and structures them into analyzable data, enabling real-time visibility and historically grounded decision-making. |
| 2 | Excessive product expiration and capital immobilization occur due to misaligned replenishment cycles. | Businesses accept waste as an unavoidable operational cost or reduce product variety. | InventarIA integrates expiration monitoring with demand-driven insights to optimize replenishment strategies and minimize waste. |
| 3 | Stock records drift from reality because sales, returns, damaged items, and internal consumption are not logged consistently, causing frequent mismatches between the system and the shelf. | Teams do spot-checks, adjust “by memory,” or run full counts only when the problem becomes urgent. | InventarIA keeps an audit-friendly stock movement log (sale, return, damage, transfer) and enables fast adjustments with reason codes and user tracking to reconcile discrepancies quickly and improve accuracy over time. |
| 4 | Replenishment is inefficient because ordering is not centralized and deliveries are not verified, leading to missing items, duplicates, and incorrect quantities. | Owners order through calls/WhatsApp and verify deliveries informally using paper notes and experience. | InventarIA generates restock lists based on minimum stock levels and demand signals, and adds a delivery checklist (scan/confirm quantities on arrival) to ensure orders match what is received. |
| 5 | Product catalogs become inconsistent over time because the same item is registered with different names, units (piece/box/pack), or variants (brand/size/flavor), which breaks reporting and makes scanning/search unreliable. | Staff keep adding “new” products whenever they can’t find an existing one, or they avoid standardization and accept messy spreadsheets that require manual cleanup. | **InventarIA** enforces a clean product catalog by using barcode-based identification, duplicate detection (similar name/barcode), and guided variant creation (brand/size/flavor/unit). It also includes a “merge duplicates” flow and standardized units to keep analytics accurate and inventory updates frictionless. |
| 6 | Store owners lack actionable insight into inventory performance because they cannot easily identify slow movers, dead stock, and seasonality patterns, resulting in inefficient shelf space usage and poor purchasing decisions. | Owners rely on memory and “gut feeling,” discount products randomly, or keep stocking the same items without understanding what actually rotates. | **InventarIA** provides rotation analytics and decision support: slow-mover detection, days-in-stock indicators, category-level trends, and “action suggestions” (discount, bundle, reorder less, reorder more). It turns inventory data into a prioritized task list so owners can optimize cash flow and shelf space with minimal effort. |
| 7 | Profitability erodes because owners don’t track true margins per product (supplier price changes, discounts, and hidden costs), so pricing decisions are made blindly and cash flow becomes unstable. |Owners keep prices “as usual”, negotiate informally, or apply discounts without knowing if they are losing money. They only notice problems when cash runs short. | **InventarIA** logs purchase costs by batch/invoice, tracks supplier price history, and calculates real margin per SKU (after discounts). It sends alerts when margin drops below a target and suggests price updates / promo boundaries (“max discount allowed”) to protect profitability. |
| 8 | Shrinkage and unauthorized stock changes (theft, employee misuse, “adjustments” without justification) go unnoticed, causing unexplained inventory gaps and mistrust in the system. | Businesses accept shrinkage as normal, do occasional full counts, or rely on cameras and informal supervision without clear accountability in inventory records. | **InventarIA** enforces role-based actions and mandatory reason codes for adjustments (damage, theft suspicion, supplier issue). It applies anomaly detection (unusual removals, repeated adjustments by user/time) and creates an exception dashboard + “cycle count” tasks to quickly reconcile high-risk SKUs and reduce losses over time. |
## Problems–Alternatives–Solutions (PAS)
| 9 | Inventory processes are excessively time-consuming because supermarkets cannot close operations to perform full counts, forcing owners to split inventory tasks across several days and increasing fatigue and errors. | Owners perform inventory gradually during open hours, rely on partial counts, or postpone inventory updates until discrepancies become critical. | Assisted Smart Inventory: optimized counting routes (by aisle/category), rapid barcode preloading, and optional on-site certified inventory teams. It enables structured, fast cycle counts without interrupting store operations, reducing inventory time from days to hours. |
| 10 | Pricing inconsistencies arise because profit margins are manually calculated, leading to errors, unfair pricing, and difficulty adapting to supplier cost changes. | Owners manually calculate selling prices, apply fixed markups from memory, or avoid adjusting prices frequently to prevent confusion. | Automates margin-based pricing by allowing owners to define default markup rules (e.g., 15%), category-specific margins, and supplier-based adjustments. It recalculates prices dynamically when purchase costs change and provides price-change approval workflows to ensure transparency and control. |


---

## 5. Context Canvas 

InventarIA operates within small retail environments characterized by limited staffing, high transaction frequency, constrained physical storage capacity, and volatile demand patterns. Inventory data is generated continuously through sales, restocking, and product aging events. The system consolidates this data to support operational efficiency, financial control, and medium- to long-term planning under significant resource constraints.

---




## 6. Business Questions 

### 6.1 Type 1 – App’s Telemetry

1. What is the average processing latency of the InventarIA application between receiving an inventory event and persisting the updated state in the local or backend database?

**Reason:** This evaluates system performance and data latency, ensuring the app provides reliable and timely inventory information.

---

### 6.2 Type 2 – Direct User Experience Improvement

2. How many days pass, on average, between a product reaching its minimum stock threshold and the user performing a restocking action?  
**Reason:** This helps improve alert timing and supports users in preventing stockouts during daily operations.

3. What percentage of products approaching their expiration date are sold before expiration after the user receives InventarIA notifications?  
**Reason:** This measures whether expiration alerts effectively support user decision-making and reduce waste.

4. Which InventarIA screens or actions are most frequently used during peak business hours?  
**Reason:** Identifying high-usage interactions enables interface optimization for faster and smoother daily use.

5. How often do users manually correct inventory levels after automatic updates from sales or restocking events?  
**Reason:** Frequent corrections may indicate usability issues or unclear workflows affecting the user experience.

---

### 6.3 Type 3 – Features Analysis

6. How does the use of barcode scanning compare to manual product entry in terms of inventory accuracy over time?  
**Reason:** This informs decisions on improving, promoting, or simplifying product registration features.

7. Which analytical features (alerts, reports, recommendations) are used regularly by active users, and which are rarely accessed?  
**Reason:** Usage patterns guide feature prioritization, updates, or removal.

8. How does enabling predictive restocking recommendations affect the frequency of stockouts?  
**Reason:** This evaluates the impact of a key feature and supports decisions about further investment or refinement.

---

### 6.4 Type 4 – Benefits from Data

9. What aggregated inventory and demand trends can be identified across similar small retail stores that could be shared with suppliers without exposing individual store data?  
**Reason:** These insights can generate value through partnerships while preserving user privacy.

---

### 6.5 Type* – Mixed (UX + Features + Business Value)

10. At which points in the inventory management workflow do users spend the most time before making restocking decisions, and how can these points be optimized or monetized?  
**Reason:** This question improves user experience, guides feature optimization, and identifies potential high-value interaction points.

---

## 7. Value–Data (VD) Map 

InventarIA creates value by converting raw inventory events—such as sales, restocking actions, and product aging—into structured data that supports descriptive, diagnostic, predictive, prescriptive, and strategic analytics. This alignment between business questions and data enables waste reduction, improved product availability, optimized cash flow, and increased long-term resilience and competitiveness for small retail businesses.

## Core Databases Used in the VD Map

- **Inventory Operations DB**  
  Stores the operational “source of truth”: product catalog (SKU/barcode), stock levels, stock movements (sales, restocks, adjustments), expiration dates (lot/batch when needed), minimum stock thresholds, delivery checklists/receiving events, supplier-related records, and alert events (e.g., low stock, out-of-stock, approaching expiration).

- **Store & Roles DB**  
  Stores store configuration and governance: store profile, locations (e.g., shelves vs storage room if applicable), team members, permissions/roles (e.g., who can edit prices, delete products, or confirm deliveries), and feature toggles (e.g., predictive restocking ON/OFF).

- **App Usage & Reliability DB**  
  Captures how the app is used in practice (screen visits, actions, time spent, feature usage, scan events, manual edits) and technical signals (processing latency, crashes, exceptions, failed sync attempts). This database supports both UX decisions and system monitoring.

> **Note:** In the VD Map, the same database may appear more than once (sometimes with dotted outlines). These are **visual duplicates** added only to keep the diagram readable and reduce line crossings—**they still represent the same original database**.

![WhatsApp Image 2026-02-11 at 9 23 27 AM](https://github.com/user-attachments/assets/a7e3d5ee-c14e-448e-ac0c-a3373dd54473)

## Clarifications for Key VD Map Decisions

- **Inventory update latency (event → saved state)**  
  This is mainly answered with the **App Usage & Reliability DB** by comparing timestamps for when an inventory event is received/processed vs when the updated state is confirmed as persisted (local and/or cloud). We summarize latency by day and by event type (sale, restock, adjustment) to identify slow moments.

- **Time-to-restock after hitting a minimum threshold**  
  Using the **Inventory Operations DB**, we detect when a product first crosses below its minimum stock level, then measure how long it takes until a restock movement is recorded. We can aggregate this metric overall and segment it by category or product.

- **Effect of expiration alerts on reducing waste**  
  With the **Inventory Operations DB**, we track products approaching expiration, log when an expiration alert is triggered, and then check outcomes: sold before expiration vs expired/wasted. The visualization compares “saved vs wasted” after notifications to evaluate alert effectiveness.

- **Most-used screens/actions during peak business hours**  
  This relies on the **App Usage & Reliability DB** to identify peak hours (highest activity volume) and count which screens/actions occur most during those periods. This helps prioritize faster flows for high-pressure moments (e.g., quick scan, restock list, delivery receiving).

- **Manual corrections after automatic updates**  
  We measure how often users manually correct stock after automatic changes (sales/restocks) using the **Inventory Operations DB** (the correction/adjustment record) and the **App Usage & Reliability DB** (the interaction context). We summarize correction frequency by product/category, and when possible by correction reason.

- **Barcode/AI scanning vs manual entry accuracy over time**  
  We split products by creation method (scan vs manual) using the **App Usage & Reliability DB**, then compare downstream “error signals” using both databases: later edits/merges/duplicate warnings (usage logs) and inventory adjustments or data corrections (operations). This supports the business question about accuracy over time.

- **Which analytical features are truly used**  
  To understand what users actually adopt (alerts, reports, recommendations), we use the **App Usage & Reliability DB** to count feature opens and interactions, then rank them to separate “frequent” vs “rarely accessed” analytics and guide prioritization.


- **Impact of predictive restocking on stockouts**  
  We compare stockout frequency before vs after enabling predictive restocking (or between stores with predictions ON vs OFF). This uses the **Inventory Operations DB** (stockout events) and the **Store & Roles DB** (feature toggle state by store).

- **Aggregated trends shareable with suppliers (privacy-preserving)**  
  We identify category-level demand and replenishment patterns by aggregating data from the **Inventory Operations DB** and removing store-identifying details. The **Store & Roles DB** helps define comparable groups (e.g., store type/size) so trends can be shared without exposing individual store performance.

- **Where users spend the most time or drop off in the workflow (restocking decision funnel)**  
  We model the restocking funnel (low stock detected → restock list opened → product details reviewed → quantities confirmed → restock recorded) using the **App Usage & Reliability DB** (time spent and drop-off points) and link it to outcomes in the **Inventory Operations DB** (whether restocking actually happened). This supports both UX optimization and identifying high-value decision points.