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

# 3. Native UI Prototype – Implemented Views (MVP)

The following screens represent the **Minimum Viable Product (MVP) prototype of InventarIA implemented for iOS**.

These views apply the previously defined design system, demonstrating how the **color palette, typography hierarchy, navigation patterns, and interaction principles** are materialized in the actual user interface.

The prototype was designed to simulate **real operational workflows of small retail stores**, allowing employees to quickly perform tasks such as scanning products, reviewing inventory levels, receiving alerts, and generating restocking decisions.

Each screen below illustrates a key part of the operational flow supported by the application.