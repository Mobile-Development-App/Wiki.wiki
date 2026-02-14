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

### 3.1 Analytics Persona 


To better understand the needs of a user interested in the data collected through InventarIA, including inventory events, system performance metrics, feature usage, and aggregated demand patterns, we designed the profile of an analytics-oriented persona. Diego Rincón is a small retail owner who relies on analytical insights to monitor inventory behavior, evaluate the effectiveness of application features, and support operational and business decisions related to restocking, waste reduction, and efficiency improvement.


<img width="1545" height="2000" alt="analytics Persona Template pdf pptx" src="https://github.com/user-attachments/assets/b2903aac-be5b-47e2-be0e-306f8d45c93f" />


## 4. Problems–Alternatives–Solutions (PAS)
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

## 5. Context Canvas 

InventarIA operates within small retail environments characterized by limited staffing, high transaction frequency, constrained physical storage capacity, and volatile demand patterns. Inventory data is generated continuously through sales, restocking, and product aging events. The system consolidates this data to support operational efficiency, financial control, and medium- to long-term planning under significant resource constraints.
<img width="1426" height="1074" alt="image" src="https://github.com/user-attachments/assets/38010fae-ba3a-45d4-bf34-b9e2cfea64ae" />
[Ver diseño en Canva](https://www.canva.com/design/DAHA2Zthx2I/nl0r5Qe_B365sEKG6XtHUA/view?utm_content=DAHA2Zthx2I&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

---




## 6. Business Questions 

### 6.1 Type 1 – App’s Telemetry

1. What is the average processing latency between inventory event reception and database persistence in InventarIA?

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