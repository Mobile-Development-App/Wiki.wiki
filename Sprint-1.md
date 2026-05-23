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

InventarIA delivers measurable value to small retail businesses by transforming fragmented and manual inventory processes into a unified, data-driven system. The value proposition focuses on four key dimensions:

1. **Operational Efficiency**
   * Streamlines inventory tracking and product registration.
   * Reduces time spent on manual counts and stock adjustments.
   * Optimizes restocking workflows to prevent stockouts and overstock.

2. **Financial Optimization**
   * Provides predictive analytics for restocking decisions.
   * Tracks SKU-level profitability including supplier costs and discounts.
   * Minimizes waste due to expired or dead stock.

3. **Decision Support**
   * Offers actionable insights through dashboards and reports.
   * Enables faster and more informed decisions regarding pricing, assortment, and procurement.
   * Improves alignment between supply and demand.

4. **User Empowerment and Reliability**
   * Ensures audit-friendly tracking of all inventory movements.
   * Enhances trust in inventory data through real-time updates and role-based access.
   * Reduces operational risk and supports sustainable business growth.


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


A Persona Profile is a brief, research-based representation of a typical user of the system. It summarizes key characteristics such as goals, motivations, behaviors, and pain points in order to guide design decisions.  

Personas help the team stay user-centered, justify feature choices, and ensure that the solution addresses real needs identified during the analysis process.

## 4. Personas (YX)


Following the class guidelines, we developed a set of personas representing the main users of our solution. These personas were created using the course-provided template and were directly derived from the empathy maps developed in earlier stages of the process. Each persona reflects distinct goals, motivations, behaviors, and pain points related to inventory management in small retail stores.



### Persona — Brayan Estiven Salcedo

Valentina Rodríguez is a 28-year-old shopkeeper who owns and manages a small neighborhood store in Nobsa, Boyacá. Focused and productive, she handles multiple responsibilities throughout the day, including sales, customer service, and inventory control. Valentina wants to know exactly how much stock she has at any given moment and reduce the time spent counting products manually. She feels frustrated with traditional inventory methods, such as notebooks or spreadsheets, which are slow, error-prone, and difficult to maintain while the store is open. Her main motivation is to simplify inventory management so she can focus more on selling, helping customers, and growing her business.
<img width="1545" height="2000" alt="Persona Template pdf pptx (2)" src="https://github.com/user-attachments/assets/c52564a8-500c-41ac-bd0d-d19b1690f65e" />


## Persona -Luis borbon

Carlos Romero is a tire and rim store owner who operates in a highly dynamic and variation-heavy retail environment. Managing inventory in his business is particularly complex due to the wide range of tire sizes, rim dimensions, brands, and vehicle compatibility requirements. His main goal is to maintain accurate and real-time stock visibility while protecting profit margins and avoiding overstocking slow-moving products. Because tires and rims represent a significant capital investment, incorrect stock decisions directly impact cash flow and customer satisfaction. Carlos needs a reliable, easy-to-use inventory system that supports fast product lookup, margin calculation, and demand tracking, especially during busy installation hours. His motivation is to streamline operations, reduce manual errors, and use technology to make smarter purchasing and pricing decisions while ensuring efficient warehouse organization.
<img width="1521" height="1636" alt="ok (1)" src="https://github.com/user-attachments/assets/2f0a04a7-11f6-4a5a-8776-d64569a960ff" />

## Persona -Juan Felipe Ledesma

Camila Rojas is a small clothing store owner operating in a busy commercial district with high daily customer traffic and seasonal demand fluctuations. Managing inventory in her business is particularly challenging due to the wide variety of sizes, colors, styles, and fast-changing fashion trends. Her main goal is to maintain accurate and real-time stock visibility while avoiding overstocking slow-moving items and running out of popular pieces. Because apparel requires upfront investment and trends shift quickly, incorrect purchasing decisions directly affect her cash flow and profitability.


<img width="1545" height="2000" alt="Persona Template pdf" src="https://github.com/user-attachments/assets/b8e1f4d0-4d86-401a-9587-1aaeff0fab7c" />
### 4.1 Analytics Persona 


To better understand the needs of a user interested in the data collected through InventarIA, including inventory events, system performance metrics, feature usage, and aggregated demand patterns, we designed the profile of an analytics-oriented persona. Diego Rincón is a small retail owner who relies on analytical insights to monitor inventory behavior, evaluate the effectiveness of application features, and support operational and business decisions related to restocking, waste reduction, and efficiency improvement.


<img width="1545" height="2000" alt="analytics Persona Template pdf pptx" src="https://github.com/user-attachments/assets/b2903aac-be5b-47e2-be0e-306f8d45c93f" />



## 5. Empathy Maps


Each empathy map corresponds to a different prospective user and follows the course template.


### Empathy Map — Brayan Estiven Salcedo



Based on Valentina Rodríguez – a 28-year-old shopkeeper who manages a small local store with a wide variety of products and suppliers. Valentina is responsible for daily sales, customer service, and inventory control, all while the store is open. She wants to keep her business organized and profitable, but struggles with manual inventory management, lack of real-time stock visibility, and product expiration losses. With this in mind, the following empathy map reflects Valentina’s thoughts, feelings, actions, and observations within the context of an inventory management application for small stores.

![Empathy_page-0001](https://github.com/user-attachments/assets/683e0fd5-7538-427a-a93e-a6414b0a9860)




[Empathy.pdf](https://github.com/user-attachments/files/25110039/Empathy.pdf)


### Empathy Map — Angel Peñaranda
Based on **Andrés Villa** a **52-year-old** mini-supermarket owner who manages a small store with many product types and constant daily demand. Andrés is in charge of purchasing, stock control, and solving customer requests while the store is open. He wants the business to run smoothly and avoid losing money, but he frequently struggles with **incorrect counts**, **missing products on shelves**, and **unclear stock levels** that lead to rushed restocking and avoidable losses. With this in mind, the following empathy map reflects Andrés’s thoughts, feelings, actions, and observations within the context of an inventory management application for small stores.

<img alt="empathy_map_angel_penaranda" src="https://github.com/user-attachments/assets/98e2bbc2-5aef-460f-b5df-e7e38df26298" />

[[Empathy Angel Peñaranda.pdf](https://github.com/user-attachments/files/25102806/Empathy.pdf)
](https://github.com/user-attachments/files/25102806/Empathy.pdf
)

### Empathy Map — Camila Rojas (Juan Felipe Ledesma)
This empathy map is based on Camila Rojas, a 35-year-old owner and day-to-day manager of a small hype clothing store in Bogotá. Camila is responsible for purchasing, sales, and inventory control, often while serving customers and handling multiple tasks at once. She wants a clear, reliable view of what is in stock, what is running out, and what is not moving, but she frequently deals with inconsistent manual records, rushed counting, and uncertainty about real stock levels. These gaps lead to overordering, stockouts, not selled items, and constant “catch-up” work. With this context, the empathy map captures what Camila thinks, sees, feels, and does when trying to manage inventory, and it highlights the opportunities for an app that scans items, auto-classifies products, and provides rotation insights and smart alerts.
<img width="720" height="1080" alt="Copia de El texto del párrafo" src="https://github.com/user-attachments/assets/1d6fba5b-6218-4bfa-87ca-8d246e920580" />


https://www.canva.com/design/DAHAXqognLI/mepXN-Ky3ihMZ7QR_tllKA/edit

### Empathy Map — Edna Romero (Daniel Torres)

Based on Edna Romero – This empathy map is based on a small grocery store supplier who works with multiple local stores. Luis is responsible for delivering products and managing orders, often relying on manual information provided by store owners. Due to poor inventory control, unclear stock data, and last-minute changes, he faces frequent mistakes, wasted products, and time losses.

<img width="762" height="1005" alt="image" src="https://github.com/user-attachments/assets/fee2ebfb-1cec-4b69-addb-75f2187bd3ad" />

[[Empathy map Daniel Torres canva](https://www.canva.com/design/DAHAWkvzAA4/a2-otL4NgECAT2ZbNrGSuw/edit)
](https://www.canva.com/design/DAHAWkvzAA4/a2-otL4NgECAT2ZbNrGSuw/edit
)

### Empathy Map — Martha Gómez (Santiago Orduz)

Martha is a 42-year-old owner of a neighborhood minimarket in Bogotá. She is responsible for purchasing, pricing, and daily operations, with help from two employees who rotate between cashier and restocking. The store carries around 900 units of total inventory, including many product variants (different sizes, flavors, and brands), which makes tracking stock more complex.

Her inventory process is mostly manual, she writes down missing items during the day and later updates an Excel sheet at night or on weekends. Because the store stays open, counting is frequently interrupted by customers, deliveries, and staff questions, which increases mistakes. Martha’s biggest risks are stockouts (lost sales and unhappy customers) and overstock (cash tied up and products expiring). She wants a simple, fast way to keep inventory accurate without adding extra work.

<img width="720" height="1080" alt="Martha Gómez_2026-02-07_00-38-27" src="https://github.com/user-attachments/assets/d39cde52-a989-4ef1-94ce-c6c667f365f0" />

### Empathy Map — Diego Rincón (Santiago Orduz)

Diego is a 29 year old operations supervisor managing inventory across two small retail stores. He coordinates purchase decisions, monitors product availability, and supports store staff with basic operational processes. The stores use spreadsheets and WhatsApp messages to report what’s running low, but each location records information differently, which creates inconsistencies.

<img width="720" height="1080" alt="Diego Rincón_2026-02-21_01-30-28" src="https://github.com/user-attachments/assets/493b0427-dc76-48ca-a7ff-f5d57f765476" />





## 6. Business Questions
In this version of the Business Questions, some of the Type 2 questions have been revised based on feedback from the previous submission. The revisions ensure that all Type 2 questions now directly reflect user-specific contexts and provide information that can be presented within the app to improve the daily experience of the user. All other question types have been reviewed and remain consistent with the definitions provided in the textbook.

### 6.1 Type 1 – App’s Telemetry

1. What is the average processing latency between inventory event reception and database persistence in InventarIA?  
**Reason:** This evaluates system performance and data latency, ensuring the app provides reliable and timely inventory information.

2. Which app screens generate the most frequent crashes for a user during inventory updates?  
**Reason:** Identifying crash-prone screens allows developers to fix issues that affect stability and user satisfaction.

---

### 6.2 Type 2 – Direct User Experience Improvement

3. For a user receiving a low-stock alert, how many days pass before they restock the specific product?  
**Reason:** Provides actionable insight for each user to improve alert timing and prevent stockouts.

4. For a user notified of a product nearing expiration, which items do they mark as prioritized for sale or removal in the app?  
**Reason:** The user can take immediate action to reduce waste; the app directly supports this daily decision.

5. Which screens or actions does a user engage with most during their peak business hours?  
**Reason:** Shows the user which features are most efficient for them in daily operations and can guide shortcuts or tips.

6. When a user manually corrects inventory after an automatic update, which specific products are adjusted and by how much?  
**Reason:** Directly helps the user verify and fix discrepancies, improving daily workflow and confidence in the system.

---

### 6.3 Type 3 – Features Analysis

7. How does the use of barcode scanning versus manual entry affect a user’s inventory accuracy over the last 30 days?  
**Reason:** Informs feature improvements and recommendations to enhance accuracy for users.

8. Which analytical features (alerts, reports, recommendations) does a user access most in a week, and which do they rarely use?  
**Reason:** Guides targeted improvements and simplifies user workflow based on actual usage.

9. If a user enables predictive restocking recommendations, how does it change the number of stockouts for their store?  
**Reason:** Evaluates feature impact on the user’s operations, supporting further refinement.

10. Which new feature requests submitted by users in the past month are most commonly repeated across accounts?  
**Reason:** Identifies features that would benefit multiple users if implemented.

---

### 6.4 Type 4 – Benefits from Data

11. What aggregated inventory and demand trends can be identified across similar stores that can be safely shared with suppliers?  
**Reason:** Enables partnerships and monetization without exposing individual store data.

12. Which product categories are consistently restocked fastest across multiple stores, and how can suppliers use this information?  
**Reason:** Provides business insights that create value externally while protecting user data.

---

### 6.5 Type* – Mixed (UX + Features + Business Value)

13. At which points in the inventory workflow does a user spend the most time making restocking decisions, and how can these points be optimized or monetized?  
**Reason:** Improves user experience, guides feature optimization, and identifies potential high-value interactions.

14. For users with frequent stock adjustments, which automated recommendations could reduce their manual corrections and increase workflow efficiency?  
**Reason:** Mixes UX improvement with feature analysis to increase both user satisfaction and app value.
## 7. VD Map

InventarIA creates value by converting raw inventory events—such as sales, restocking actions, and product aging—into structured data that supports descriptive, diagnostic, predictive, prescriptive, and strategic analytics. This alignment between business questions and data enables waste reduction, improved product availability, optimized cash flow, and increased long-term resilience and competitiveness for small retail businesses.

## Core Databases Used in the VD Map

- **Inventory Operations DB**  
  Stores the operational “source of truth”: product catalog (SKU/barcode), stock levels, stock movements (sales, restocks, adjustments), expiration dates (lot/batch when needed), minimum stock thresholds, delivery checklists/receiving events, supplier-related records, and alert events (e.g., low stock, out-of-stock, approaching expiration).

- **Store & Roles DB**  
  Stores store configuration and governance: store profile, locations (e.g., shelves vs storage room if applicable), team members, permissions/roles (e.g., who can edit prices, delete products, or confirm deliveries), and feature toggles (e.g., predictive restocking ON/OFF).

- **App Usage & Reliability DB**  
  Captures how the app is used in practice (screen visits, actions, time spent, feature usage, scan events, manual edits) and technical signals (processing latency, crashes, exceptions, failed sync attempts). This database supports both UX decisions and system monitoring.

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


> **Note:** In the VD Map, the same database may appear more than once (sometimes with dotted outlines). These are **visual duplicates** added only to keep the diagram readable and reduce line crossings—**they still represent the same original database**.

<img width="1540" height="3028" alt="vdmap_sprint1 drawio" src="https://github.com/user-attachments/assets/85bedfd4-691c-4211-b1e9-6bdc21534491" />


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



Below you will find the **Ethics Video – Sprint 1**, where the team presents the ethical analysis developed during the sprint, structured around responsibility, social impact, environmental sustainability, and product-level ethical implications.

In this video:

- The ethical framework of the project is introduced.
- Teamwork ethics and academic integrity are discussed.
- Social risks such as digital exclusion, bias, and accessibility are analyzed.
- Environmental impact and sustainable design decisions are evaluated.
- Product-level ethics including privacy, security, and responsible architecture are examined.
- The team closes with a reflective conclusion connecting ethics with quality and future modules.

Each team member presents and supports the section they were responsible for, following the structured order defined for Sprint 1.



[![Ethics Video – Sprint 1](https://img.youtube.com/vi/jhsk2PdflPQ/0.jpg)](https://youtu.be/jhsk2PdflPQ)

