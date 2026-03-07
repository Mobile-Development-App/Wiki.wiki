## 1. Enhanced Value Proposition

### Base Value Proposition (recap)

InventarIA transforms fragmented and manual inventory management processes of small retail stores into a **unified, intelligent, and data-driven operational system**. Traditional inventory practices in small businesses rely heavily on manual tracking, spreadsheets, or fragmented POS tools that lack predictive capabilities and operational visibility. InventarIA addresses these limitations by centralizing inventory events, tracking expiration dates, enabling barcode-based product registration, and generating actionable analytics.

The platform delivers value across four primary dimensions:

- **Operational efficiency** through automation and real-time synchronization  
- **Financial optimization** through margin monitoring and intelligent restocking  
- **Decision support** through predictive analytics and data visualization  
- **User empowerment** by providing intuitive tools that reduce the need for technical expertise  

By combining intelligent automation with a mobile-first design, InventarIA acts not only as an inventory tracking tool but as a **decision-support assistant for small retailers**.

---

## 2. Smart Features

InventarIA integrates several **smart features** that transform traditional inventory tracking into an intelligent operational assistant. These capabilities analyze inventory data, sales patterns, and product lifecycle information in order to generate proactive recommendations and alerts for store managers.

Unlike conventional inventory systems that only store information, InventarIA actively processes operational data to provide **actionable insights that improve inventory control, financial awareness, and purchasing decisions**.

### Predictive Restocking

The system analyzes historical sales trends together with current stock levels to estimate when products are likely to run out. Based on this analysis, InventarIA generates **predictive restocking recommendations** that help store owners replenish inventory before shortages occur.

This feature reduces the risk of lost sales due to stockouts while preventing excessive overstocking.

### Dead Stock Detection

Products that remain unsold for extended periods are automatically identified as potential **dead stock**. The system highlights these items so store managers can take corrective actions such as discounts, promotions, or supplier returns.

This improves inventory turnover and reduces capital locked in stagnant products.

### Smart Cycle Counting

Instead of requiring full inventory audits, the system recommends **priority products for cycle counting** based on indicators such as sales velocity, stock discrepancies, or expiration risk. This targeted approach reduces operational workload while improving inventory accuracy.

### Margin Monitoring

During product registration and price updates, the system automatically calculates the **gross margin** based on cost price and selling price. This real-time feedback helps retailers ensure that newly added products meet profitability expectations.

---

## 3. Context Aware Services (CAS Features)

InventarIA also incorporates **Context Aware Services (CAS)** that adapt system behavior according to the operational context, device capabilities, and real-time inventory conditions.

These services allow the application to respond dynamically to the user's environment, improving usability and operational efficiency.

### Camera-Based Product Scanning

The application uses the **mobile device camera** to scan product barcodes or recognize items through AI-based image detection. This allows employees to register products or update stock levels quickly without manually entering SKU codes.

This significantly accelerates product registration and reduces data entry errors.

### Contextual Inventory Alerts

The system continuously monitors inventory conditions and generates **contextual notifications** when specific thresholds are reached.

Examples include:

- Low stock warnings  
- Out-of-stock alerts  
- Products approaching expiration  

These alerts allow store managers to take corrective action before operational issues arise.

### Role-Based Interface Adaptation

The system supports **role-aware interaction**, meaning that the interface adapts depending on the user profile within the store.

For example:

- Store owners may access analytics and financial reports  
- Employees may focus primarily on scanning products and updating inventory  

This reduces cognitive load and ensures that each user sees only the tools relevant to their responsibilities.

### Offline-Aware Operation

Because small retail environments may experience unstable connectivity, the application supports **offline-aware operation**. Inventory updates and product scans can still be performed without internet access, and the system synchronizes data automatically once connectivity is restored.

---

# 2. UI/UX Design System

The native prototype presented in this milestone follows a **structured UI/UX design system defined in MS6**, ensuring visual consistency and operational clarity across all screens of the application.

This design system was created to support three fundamental goals:

- **Operational clarity**
- **Low cognitive load**
- **Fast interaction during real retail workflows**

Retail employees frequently interact with the application during busy operational periods. For this reason, the interface prioritizes **high contrast, minimal interaction steps, and strong visual hierarchy**, allowing users to interpret information and perform actions in only a few seconds.

The visual identity of InventarIA is derived from a **balanced complementary color palette**, which establishes both the aesthetic foundation and the semantic hierarchy of the interface.

---

## 2.1 Colour Palette and Rationale

The visual system of InventarIA originates from the following palette defined in MS6.

<img width="1388" height="549" alt="Color Palette" src="https://github.com/user-attachments/assets/fe20022f-9fc6-4391-8566-346d3dcab19a" />

From this palette, the entire interface structure was defined, including navigation elements, action buttons, information hierarchy, and alert semantics.

### Primary Color – Ink Black  
`#00171F`

Used as the structural base of the interface.

Rationale:

- Provides visual authority and structure  
- Improves contrast for text readability  
- Reduces eye fatigue in data-heavy screens  

Usage:

- Navigation bars  
- Primary text  
- Structural UI elements  

---

### Secondary Color – Dust Gray  
`#DBD3D8`

Used to emphasize important informational elements.

Usage:

- KPI highlights  
- Selected navigation states  
- Supporting UI components  

---

### Accent Color – Tea Green  
`#D6FFB7`

This color serves as the **primary action color**.

Usage:

- Primary buttons  
- Floating action button (Scan)  
- Confirmation actions  
- AI-generated suggestions  

The strong contrast between Tea Green and the darker base tones ensures that **interactive elements are immediately recognizable**.

---

### Neutral System

Deep Space Blue `#003459`  
Used as background surfaces to maintain visual depth while minimizing noise.

Fresh Sky `#00A8E8`  
Used for secondary text, dividers, and placeholders.

---

### Semantic Alert Colors

To maintain universal UX conventions:

- Critical → `#E74C3C`
- Warning → `#F39C12`
- Healthy → `#2ECC71`

These colors provide immediate recognition of **inventory health states and system alerts**.

---

## 2.2 Typography

InventarIA uses **Inter** as the primary typeface due to its excellent readability and suitability for mobile interfaces.

| Usage | Weight | Size |
|------|------|------|
| Screen titles | Bold | 22–24 pt |
| Section headers | SemiBold | 18 pt |
| Body text | Regular | 14–16 pt |
| Caption text | Medium | 12–13 pt |
| KPI numbers | SemiBold | 16–18 pt |

This hierarchy ensures that **numerical information and operational metrics remain visually dominant**, facilitating rapid interpretation.

---

## 2.3 Iconography and Visual Language

The application adopts a **minimalist outline icon system** with the following characteristics:

- Rounded edges
- Consistent stroke width
- Simple geometric structure

This iconography improves usability by allowing users to quickly identify actions such as:

- Inventory management  
- Notifications  
- Analytics  
- System settings  

Decorative images are intentionally minimized to preserve a **data-first interface philosophy**.

---

## 2.4 Navigation Patterns

InventarIA follows a **bottom tab navigation model**, which enables quick thumb-based interaction.

The main navigation includes five primary tabs:

1. Home  
2. Inventory  
3. Scan  
4. Restock  
5. Analytics  

The **Scan action is placed in the center as a floating action button** because barcode scanning is one of the most frequent tasks performed by store employees.

This navigation pattern ensures that the most common workflows can be completed in **one or two interactions**.

---

## 3. Native UI Prototype – Implemented Views

The following screens represent the implemented native prototype of **InventarIA** for iOS.  
Each view applies the previously defined **UI/UX design system**, including the color palette, typography hierarchy, iconography, and navigation patterns.  

The goal of these views is to demonstrate how the conceptual features defined in previous milestones are translated into **real user interactions within a mobile environment**, supporting inventory operations in small retail stores.

---

### View 1 – Create Account (Onboarding)

<img width="377" height="800" alt="image" src="https://github.com/user-attachments/assets/bccdb16c-bfcd-4422-9399-3ebf36b1b04a" />
<img width="377" height="800" alt="image" src="https://github.com/user-attachments/assets/317caef1-4b6d-4df9-8259-05509908a338" />

This screen represents the **initial onboarding and account creation process**.  
Users register their store by entering essential information such as the store name, email, and password.  

The onboarding process establishes the **store context** that will be associated with all future inventory operations, enabling multi-device synchronization and role-based permissions within the platform.

From a UX perspective, the interface follows a **dark theme layout** with a minimal form structure and clear primary actions to reduce friction during the first interaction. This screen also initiates the **identity layer of the system**, which supports role-based governance (FS4) and multi-user collaboration across devices.

---

### View 2 – Inicio (Home Dashboard – Dark Mode)

<img width="391" height="800" alt="image" src="https://github.com/user-attachments/assets/3d0f1148-282b-4d04-8c5d-77d3f4be5137" />

The home dashboard acts as the **central operational overview** of the application.  
It provides a quick snapshot of the store’s current inventory health and operational metrics.

The interface presents four key KPI cards:

- Total number of products in inventory  
- Products with low stock levels  
- Products that are out of stock  
- Total estimated value of the current inventory  

Below the KPI cards, a **weekly sales trend chart** visualizes recent sales performance, helping store owners quickly identify patterns or anomalies in demand.

The **bottom navigation bar** allows users to move quickly between the primary sections of the application: Home, Inventory, Scan, Restock, and Analytics. This structure minimizes navigation depth and supports fast access during busy store operations.

---

### View 3 – Inicio (Home Dashboard – Light Mode)

<img width="395" height="800" alt="image" src="https://github.com/user-attachments/assets/0763a3e8-e473-4135-9863-4bbc9402f118" />

This screen demonstrates the **light theme version of the home dashboard**.  
The layout and information hierarchy remain identical to the dark mode version, ensuring **visual consistency across themes**.

Supporting both light and dark modes improves usability under different environmental lighting conditions and aligns with modern mobile design standards.

The ability to switch themes reflects the adaptability of the UI design system (QS12) while maintaining readability and interface clarity.

---

### View 4 – Productos (Inventory List)

<img width="394" height="800" alt="image" src="https://github.com/user-attachments/assets/e76f69b4-7764-40c3-ae67-90da194405fe" />

The inventory list screen displays all products registered in the store catalog.  
Each item is presented with essential information including:

- Product name  
- Category icon  
- Unit price  
- Stock status indicator  
- Available quantity  

Stock status is visually categorized using color-coded labels such as **En Stock**, **Stock Bajo**, and **Agotado**, allowing employees to quickly identify potential issues.

At the top of the screen, a **segmented filter bar** enables users to filter products by stock condition. This simplifies the process of identifying items that require attention.

A floating **“+” action button** allows users to quickly add new products to the inventory, supporting rapid catalog expansion during operational workflows.

---

### View 5 – Detalle del Producto

<img width="393" height="800" alt="image" src="https://github.com/user-attachments/assets/a67504c0-3e95-42f7-98b9-e8c6d129ddec" />

This screen displays **detailed information for a selected product**.

Key information included:

- Selling price  
- Cost price  
- Gross margin percentage  
- Physical storage location  
- Minimum stock threshold  
- Expiration date  

If a product is approaching expiration, the date is highlighted visually to draw attention.

This screen allows store managers to quickly assess **profitability, stock health, and expiration risk** for individual SKUs. The real-time margin visibility also supports financial decision-making and aligns with the **Margin Protection Alerts feature (QS8)**.

---

### View 6 – Agregar Producto (Add Product)

<img width="392" height="800" alt="image" src="https://github.com/user-attachments/assets/a239bb60-ced3-40f2-b36a-1dfa106ab883" />

The product creation interface allows users to register new items in the inventory catalog.

The form captures the following information:

- Product name  
- SKU or barcode  
- Product category  
- Supplier information  
- Cost price  
- Selling price  

As the user enters pricing information, the system **automatically calculates the gross margin**, providing immediate financial feedback.

This encourages store owners to maintain **healthy profit margins at the moment of product registration**, reinforcing financial awareness in day-to-day operations.

---

### View 7 – Escaneo IA (AI Scan Interface)

<img width="392" height="800" alt="image" src="https://github.com/user-attachments/assets/53e757c2-37ea-4aad-aee8-180faf777ebb" />

The AI scanning interface uses the **device camera as a context-aware service** to register products quickly.

Two scanning modes are supported:

- Barcode scanning  
- Visual product recognition using AI

Barcode scanning enables instant product lookup or registration without manual typing.  
If the scanned product is unknown, the system attempts to retrieve product information from an external database.

This feature significantly **reduces data entry errors and speeds up inventory registration**, particularly in fast-paced retail environments.

---

### View 8 – Notificaciones

<img width="391" height="800" alt="image" src="https://github.com/user-attachments/assets/23ca1ef6-8d6b-4954-a53b-88b6627971c7" />

The notification center aggregates all system alerts generated by the platform.

Notifications may include:

- Low stock alerts  
- Out-of-stock alerts  
- Products nearing expiration  
- Recommended restocking actions  

Each notification entry includes contextual information such as the affected product and the time the alert was generated.

This screen centralizes operational alerts and helps store managers prioritize corrective actions quickly.

---

### View 9 – Reabastecimiento (AI Restock Suggestions)

<img width="392" height="800" alt="image" src="https://github.com/user-attachments/assets/bcb84659-b493-485e-b083-b47bbfefeb2d" />

The restocking interface presents **AI-generated purchase recommendations**.

The system analyzes historical sales patterns and current stock levels to determine which products require restocking.

Items are categorized into urgency groups:

- Restock required  
- Expiring soon  
- Out of stock  

For each product, the system calculates a **suggested order quantity** based on predicted demand.

This feature transforms raw inventory data into **actionable purchasing decisions**, helping store owners maintain optimal stock levels.

---

### View 10 – Lista de Compra (Purchase List)

<img width="393" height="800" alt="image" src="https://github.com/user-attachments/assets/959d0a43-f7d7-43b5-92ed-5003b8b89ffc" />

The purchase list consolidates all products selected for restocking into a single structured order.

For each product, the interface displays:

- Supplier name  
- Quantity to order  
- Unit cost  
- Estimated total cost  

At the bottom of the screen, the system calculates the **total purchase value** for the entire order.

This screen helps retailers convert restocking recommendations into **actionable procurement decisions**.

---

### View 11 – Analítica (Sales Overview)

<img width="392" height="800" alt="image" src="https://github.com/user-attachments/assets/b23ef0db-e3f0-42c8-841f-3fe0a36277b0" />

The analytics screen provides a **high-level overview of store performance**.

Displayed metrics include:

- Total sales  
- Average daily sales  
- Number of completed orders  

A configurable **sales trend chart** allows users to analyze performance across different time ranges (7 days, 30 days, 90 days, or 1 year).

This view supports the **decision-support dimension** of the value proposition by transforming operational data into clear business insights.

---

### View 12 – Analítica (Stock Levels & Category Distribution)

<img width="390" height="800" alt="image" src="https://github.com/user-attachments/assets/a10d6771-66b4-4702-92ea-e63d390e184a" />

Continuing the analytics section, this screen visualizes inventory composition and health.

Two main charts are presented:

- A stacked bar chart showing stock levels by category  
- A donut chart representing product distribution across categories  

These visualizations help store owners understand **inventory balance, product mix, and category performance**, supporting better purchasing and assortment strategies.

---

### View 13 – Exportar Reporte

<img width="401" height="452" alt="image" src="https://github.com/user-attachments/assets/2824fb5a-2767-47c1-931a-d30d531112f5" />

This interface allows users to export analytical data into external formats.

Two export options are available:

- PDF report with visual charts  
- Excel/CSV file for further analysis

These exports support accounting workflows, financial reviews, and external reporting requirements.

The feature is particularly valuable for small retailers that rely on spreadsheets for tax reporting or supplier negotiations.

---

### View 14 – Ajustes (Settings)

<img width="383" height="800" alt="image" src="https://github.com/user-attachments/assets/b4a05f36-5bb6-4db6-b6e6-8e3039b306c7" />

The settings screen provides access to system configuration and administrative controls.

Key options include:

- Store information management  
- Team member administration  
- Notification preferences  
- Dark/light theme configuration  
- Language settings  

This screen supports the **governance and customization layer** of the system, allowing managers to adapt the platform to their operational preferences and team structure.