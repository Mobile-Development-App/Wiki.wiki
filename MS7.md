MS7 
## 1. Enhanced Value Proposition

### Base Value Proposition (recap)

InventarIA transforms fragmented, manual inventory processes of small retail stores into a unified, data-driven system. Its core value dimensions are: **operational efficiency**, **financial optimization**, **decision support**, and **user empowerment**. This is achieved by centralizing inventory events, tracking expiration dates, enabling barcode-based registration, and generating actionable analytics.

---

### How do Smart Features generate value?

Smart features in InventarIA refer to capabilities powered by AI, machine learning, and predictive analytics that go beyond simple data storage to actively anticipate needs and recommend actions.

**1. Predictive Restocking (FS1 – AI Restock Suggestions)**
The system analyzes historical sales velocity and current stock levels to generate demand-based reorder recommendations. This directly reduces stockouts and prevents overbuying, protecting the store's cash flow and ensuring product availability without requiring the owner to interpret raw data manually.

**2. Dead Stock Detection (FS10)**
By analyzing product rotation patterns over time, InventarIA automatically flags slow-moving items and suggests corrective actions (discounting, bundling, pausing restock). This converts passive data into proactive revenue-recovery decisions, reducing capital immobilization and shelf-space waste.

**3. Anomaly Detection for Shrinkage (PAS8 – Inventory Adjustment Intelligence)**
The system identifies unusual inventory adjustment patterns that may indicate theft, undocumented consumption, or data entry errors. By surfacing exceptions in real time, it enables managers to investigate and act before losses accumulate, adding a layer of intelligent governance to inventory control.

**4. Smart Cycle Counting (FS6 – Guided Inventory Mode)**
AI-powered counting generates optimized product sequences based on location, priority, and risk level. This dramatically reduces counting time, minimizes human fatigue errors, and enables inventory to be completed during operational hours without disrupting sales, a direct efficiency gain for under-staffed small stores.

**5. Margin Protection Alerts (QS8 – Automatic Margin Recalculation)**
When a new supplier cost is registered, the system instantly recalculates gross margin per SKU and surfaces alerts when margins fall below configured thresholds. This transforms a reactive pricing process into a proactive profitability management system, directly protecting revenue without requiring financial expertise from the store owner.

---

### How do CAS (Context-Aware Services) Features generate value?

CAS features leverage the mobile device's hardware capabilities—camera, connectivity, geolocation, and sensor data—to adapt the app's behavior to the immediate physical and operational context of the user.

**1. Barcode Scanning via Camera (FS2 – Sale Registration / FS7 – Catalog Lookup)**
Using the device camera as a barcode reader, employees can register sales and incoming stock in seconds without manual input. When an unknown barcode is scanned, the system queries a shared national product database and auto-suggests product details. This eliminates transcription errors, accelerates product registration, and lowers the barrier for staff with limited digital literacy.

**2. Real-Time Multi-Device Synchronization (FS5)**
Inventory changes recorded on any device are instantly propagated across all active sessions within the same store account. This context-awareness—knowing *who* is updating *what* and *when*—prevents double-counting, eliminates version conflicts between staff, and ensures every team member operates on the same ground truth regardless of physical location within the store.

**3. Offline-First Resilience with Context-Aware Sync (QS2)**
The app detects network connectivity status and automatically switches to local persistence when offline, queuing operations for later sync. This adapts to the real infrastructure context of small Colombian retail stores—where connectivity is often unstable—ensuring uninterrupted operations and data integrity regardless of network conditions.

**4. Role and Session Context Awareness (FS4 – Role-Based Adjustments)**
The system is aware of *who* is performing each action and applies corresponding permissions and workflows. An employee's adjustment triggers a mandatory reason code and manager notification; a manager's adjustment follows a different flow. This context-sensitive behavior enforces governance without burdening users with unnecessary friction.

**5. Expiration and Alert Context Awareness (FS3 – Proactive Expiration Alerts)**
The system uses temporal context (proximity to expiration dates) to trigger prioritized alerts and surface actionable items at the right moment. By delivering timely, context-specific notifications rather than overwhelming the user with raw data, InventarIA ensures critical decisions—like discounting expiring products—happen before losses are incurred.


## 2. Native UI Prototype – Implemented Views

The following screens represent the implemented native prototype of InventarIA for iOS. 
Each view applies the defined UI/UX design system: color palette, typography, iconography, 
and navigational patterns established in previous milestones.

---

### View 1 – Create Account (Onboarding)
<img width="377" height="800" alt="image" src="https://github.com/user-attachments/assets/bccdb16c-bfcd-4422-9399-3ebf36b1b04a" />
<img width="377" height="800" alt="image" src="https://github.com/user-attachments/assets/317caef1-4b6d-4df9-8259-05509908a338" />

Entry point of the application. The registration screen follows a dark-themed onboarding 
pattern, collecting the store name as part of the initial setup. This ties the user identity 
directly to a store context from the first interaction, supporting role-based access control 
(FS4, QS3).

---

### View 2 – Inicio (Dark Mode)
<img width="391" height="800" alt="image" src="https://github.com/user-attachments/assets/3d0f1148-282b-4d04-8c5d-77d3f4be5137" />

The home dashboard in dark mode displays a personalized greeting and four KPI summary cards: 
total products, low-stock count, out-of-stock count, and total stock value with a trend 
indicator. A weekly sales area chart provides immediate operational situational awareness. 
The bottom tab bar enables primary navigation (FS1, QS1).

---

### View 3 – Inicio (Light Mode)
<img width="395" height="800" alt="image" src="https://github.com/user-attachments/assets/0763a3e8-e473-4135-9863-4bbc9402f118" />

Same home dashboard rendered in light mode, demonstrating the dual-theme support defined in 
the UI system (QS12). The layout and information hierarchy remain consistent across themes, 
validating the color palette's adaptability.

---

### View 4 – Productos (Inventory List)
<img width="394" height="800" alt="image" src="https://github.com/user-attachments/assets/e76f69b4-7764-40c3-ae67-90da194405fe" />

The inventory list presents all SKUs with their category icon, price, stock status badge 
(En Stock / Stock Bajo / Agotado), and quantity. A segmented filter bar allows rapid switching 
between stock states. The floating "+" button provides direct access to product creation (FS2, 
FS5, PAS5).

---

### View 5 – Detalle del Producto
<img width="393" height="800" alt="image" src="https://github.com/user-attachments/assets/a67504c0-3e95-42f7-98b9-e8c6d129ddec" />


The product detail view consolidates all critical SKU-level information: selling price, cost 
price, gross margin, physical location, minimum stock threshold, and expiration date (highlighted 
in orange when near). This view directly enables margin protection monitoring and expiration 
tracking decisions (FS3, FS9, QS8).

---

### View 6 – Agregar Producto
<img width="392" height="800" alt="image" src="https://github.com/user-attachments/assets/a239bb60-ced3-40f2-b36a-1dfa106ab883" />


The product creation form captures basic information (name, SKU, barcode, category, supplier) 
and pricing fields. The margin is calculated and displayed in real time as the user inputs cost 
and selling price, reinforcing financial awareness at the moment of catalog entry (FS9, PAS7).

---

### View 7 – Escaneo IA
<img width="392" height="800" alt="image" src="https://github.com/user-attachments/assets/53e757c2-37ea-4aad-aee8-180faf777ebb" />

The AI scan screen leverages the device camera as a CAS feature, offering two scanning modes: 
standard barcode recognition and visual product identification by appearance. This screen 
materializes the context-aware value of InventarIA, enabling fast, error-free product 
registration without manual input (FS2, FS7).

---

### View 8 – Notificaciones
<img width="391" height="800" alt="image" src="https://github.com/user-attachments/assets/23ca1ef6-8d6b-4954-a53b-88b6627971c7" />


The notifications center aggregates all system-generated alerts in a unified feed, classified 
by type: Stock Bajo, Producto Agotado, Por Vencer, and Reabastecimiento. Each entry includes 
the affected product, the specific threshold breach, and a timestamp. This view implements the 
alert prioritization strategy defined in QS10 and directly supports FS3.

---

### View 9 – Reabastecimiento (AI Suggestions)
<img width="392" height="800" alt="image" src="https://github.com/user-attachments/assets/bcb84659-b493-485e-b083-b47bbfefeb2d" />

The restocking screen leads with an AI-powered summary card (Sugerencias IA) that classifies 
products into three urgency buckets: to restock, expiring soon, and out of stock. Below, each 
product is ranked by priority with its current/minimum stock ratio and a pre-calculated 
suggested order quantity, enabling one-tap restocking actions (FS1, FS10, Smart Features).

---

### View 10 – Lista de Compra
<img width="393" height="800" alt="image" src="https://github.com/user-attachments/assets/959d0a43-f7d7-43b5-92ed-5003b8b89ffc" />

Generated directly from the restocking suggestions, the purchase list consolidates all pending 
orders with supplier attribution, unit quantities, and individual costs, presenting an estimated 
total for the full order. This view closes the restock decision loop and supports the marketplace 
commission revenue model (FS1, Revenue Model §4).

---

### View 11 – Analítica (Sales & Stock Overview)
<img width="392" height="800" alt="image" src="https://github.com/user-attachments/assets/b23ef0db-e3f0-42c8-841f-3fe0a36277b0" />


The analytics screen opens with three summary KPI cards (total sales, daily average, orders) and 
a sales trend area chart with a configurable time range (7d / 30d / 90d / 1a). Scrolling reveals 
the stock levels chart. This view satisfies the decision support dimension of the value proposition 
and the analytical persona's needs (BQ6, BQ8, VD Map).

---

### View 12 – Analítica (Stock Levels & Category Distribution)
<img width="390" height="800" alt="image" src="https://github.com/user-attachments/assets/a10d6771-66b4-4702-92ea-e63d390e184a" />

Continuing the analytics scroll, this view shows the stacked bar chart for stock levels by 
category (En Stock / Stock Bajo / Agotado) and a donut chart for inventory distribution by 
category with percentage breakdowns. Together these charts provide the rotation and composition 
intelligence needed for strategic assortment decisions (BQ11, BQ12, QS4).

---

### View 13 – Exportar Reporte
<img width="802" height="904" alt="image" src="https://github.com/user-attachments/assets/2824fb5a-2767-47c1-931a-d30d531112f5" />

A bottom sheet modal allows the user to export the current analytics period as a full PDF report 
(with charts) or as an Excel/CSV file for accounting and external sharing. This directly 
implements FS12 and supports tax compliance needs identified in PAS11.

---

### View 14 – Ajustes
<img width="383" height="800" alt="image" src="https://github.com/user-attachments/assets/b4a05f36-5bb6-4db6-b6e6-8e3039b306c7" />

The settings screen exposes store management, team member administration, and security controls 
under a clear grouped list pattern. Preference toggles for dark mode, notifications, and language 
are immediately accessible. This screen anchors the governance and multi-role configuration 
capabilities defined in FS4 and QS3.