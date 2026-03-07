# MS7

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

### How do Smart Features generate value?

Smart features in InventarIA refer to capabilities powered by **artificial intelligence, machine learning, and predictive analytics** that move beyond passive data storage and actively generate operational insights.

These features transform raw inventory data into **predictive recommendations and proactive alerts**, allowing store owners to make informed decisions without needing advanced analytical skills.

---

**1. Predictive Restocking (FS1 – AI Restock Suggestions)**

The system analyzes historical sales velocity, seasonal trends, and current stock levels to generate demand-based reorder recommendations. Instead of simply notifying users when stock is low, InventarIA estimates the **optimal purchase quantity** required to maintain availability while minimizing excess inventory. This reduces stockouts, prevents overbuying, and protects the store's cash flow.

---

**2. Dead Stock Detection (FS10)**

By analyzing long-term product rotation patterns, InventarIA identifies slow-moving or stagnant items. These products are flagged automatically, and the system suggests corrective actions such as discounts, bundling strategies, or pausing future restocking. This transforms inventory monitoring into a **revenue-recovery mechanism**, reducing capital immobilization and shelf-space waste.

---

**3. Anomaly Detection for Shrinkage (PAS8 – Inventory Adjustment Intelligence)**

The platform monitors inventory adjustment patterns to detect unusual behavior that may indicate theft, undocumented consumption, or operational errors. When anomalies are detected, the system generates alerts and highlights suspicious adjustments for review. This feature introduces **intelligent governance and auditability** into inventory management processes.

---

**4. Smart Cycle Counting (FS6 – Guided Inventory Mode)**

Traditional inventory counting is time-consuming and often disruptive to daily operations. InventarIA optimizes this process by generating **AI-driven counting sequences** based on product priority, location, and historical discrepancy rates. This allows employees to complete inventory verification faster while minimizing human errors and operational interruptions.

---

**5. Margin Protection Alerts (QS8 – Automatic Margin Recalculation)**

Supplier price changes frequently impact product margins without store owners noticing. InventarIA automatically recalculates gross margin whenever new cost information is registered and generates alerts when profitability falls below predefined thresholds. This allows retailers to react quickly by adjusting prices or suppliers, protecting long-term profitability.

---

### How do CAS (Context-Aware Services) Features generate value?

Context-Aware Services (CAS) leverage the **hardware and environmental context of mobile devices**, including camera input, network connectivity, and user identity, to dynamically adapt application behavior.

These capabilities allow InventarIA to operate effectively within the **real operational environments of small retail stores**, where connectivity may be unstable and employees require rapid interactions.

---

**1. Barcode Scanning via Camera (FS2 – Sale Registration / FS7 – Catalog Lookup)**

The mobile device camera functions as a barcode scanner, allowing employees to register sales and incoming stock within seconds. When an unknown barcode is detected, the system queries a shared product database and automatically suggests product information. This eliminates transcription errors and significantly accelerates product registration.

---

**2. Real-Time Multi-Device Synchronization (FS5)**

Inventory updates performed on any device are immediately synchronized across all active sessions within the same store account. This ensures that employees always operate with **consistent, real-time information**, preventing double counting and data conflicts during busy operational hours.

---

**3. Offline-First Resilience with Context-Aware Sync (QS2)**

Recognizing that small retail stores often experience unstable connectivity, InventarIA implements an offline-first architecture. When network interruptions occur, operations are temporarily stored locally and synchronized automatically once connectivity is restored. This ensures uninterrupted inventory operations and protects data integrity.

---

**4. Role and Session Context Awareness (FS4 – Role-Based Adjustments)**

The system is aware of the user performing each action and dynamically adapts workflows based on their role. For example, inventory adjustments made by employees require reason codes and trigger manager notifications, while managers can perform direct adjustments. This contextual behavior reinforces governance without increasing user friction.

---

**5. Expiration and Alert Context Awareness (FS3 – Proactive Expiration Alerts)**

InventarIA continuously monitors expiration dates and automatically prioritizes products nearing their expiration window. The system generates context-aware alerts that encourage proactive actions such as discounts or promotions. This helps retailers reduce waste and improve inventory rotation.

---

# 2. UI/UX Design System

The native prototype presented in this milestone follows a **structured design system defined in previous milestones**, ensuring visual consistency and operational clarity throughout the application.

The interface was designed under three primary objectives:

- **Operational clarity**
- **Low cognitive load**
- **Fast interaction during real retail workflows**

Because employees interact with the system during busy operational periods, the UI prioritizes **readability, minimal interaction steps, and clear visual hierarchy**.

---

## 2.1 Colour Palette and Rationale

InventarIA uses a **balanced complementary color scheme** designed to provide strong contrast while maintaining a professional identity appropriate for data-driven business applications.

<img width="1388" height="549" alt="Color Palette" src="https://github.com/user-attachments/assets/fe20022f-9fc6-4391-8566-346d3dcab19a" />

### Primary Color – Ink Black  
`#00171F`

Used as the structural base of the interface.

Rationale:

- Provides visual authority and structure  
- Improves contrast for text readability  
- Reduces eye fatigue on data-heavy screens  

Usage:

- Navigation bars  
- Primary text  
- Icons in inactive state  

---

### Secondary Color – Dust Gray  
`#DBD3D8`

Used for emphasis and informational hierarchy.

Usage:

- KPI highlights  
- Selected navigation elements  
- Supporting UI components  

---

### Accent Color – Tea Green  
`#D6FFB7`

Primary action color used to guide user interactions.

Usage:

- Primary buttons  
- Floating scan action  
- Confirmation actions  
- AI suggestions  

---

### Neutral System

Deep Space Blue `#003459`  
Used as background containers and structural UI surfaces.

Fresh Sky `#00A8E8`  
Used for secondary text, placeholders, and dividers.

---

### Alert Semantic Colors

To maintain standard UX conventions:

- Critical → `#E74C3C`  
- Warning → `#F39C12`  
- Healthy → `#2ECC71`  

These colors allow users to quickly recognize inventory health states.

---

## 2.2 Typography

InventarIA uses **Inter** as its primary font due to its excellent readability and suitability for digital interfaces.

| Usage | Weight | Size |
|------|------|------|
| Screen titles | Bold | 22–24 pt |
| Section headers | SemiBold | 18 pt |
| Body text | Regular | 14–16 pt |
| Caption text | Medium | 12–13 pt |
| KPI numbers | SemiBold | 16–18 pt |

This hierarchy ensures that **key operational metrics remain visually dominant**.

---

## 2.3 Iconography and Visual Language

The interface uses a **minimalist outline icon system** designed to maintain clarity and reduce cognitive overload.

Design characteristics:

- Rounded edges  
- Consistent stroke width  
- Simple geometric shapes  

Icons are used to represent:

- Inventory categories  
- Notifications  
- Analytics  
- System actions  

Decorative images are intentionally minimized to maintain a **data-first interface philosophy**.

---

## 2.4 Navigation Patterns

InventarIA follows a **bottom tab navigation pattern**, enabling quick thumb-based interaction.

Primary tabs include:

1. Home  
2. Inventory  
3. Scan  
4. Restock  
5. Analytics  

The **Scan feature is placed at the center** as a floating action button because barcode scanning is one of the most frequent operational actions.

This structure allows users to access critical features within **one or two interactions**.

---

## 3. Native UI Prototype – Implemented Views

The following screens represent the implemented native prototype of InventarIA for iOS.  
Each view applies the design system described above, ensuring consistency in color usage, typography, and navigation behavior.
