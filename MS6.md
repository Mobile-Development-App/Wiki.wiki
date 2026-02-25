# MS6 – Detailed Description  
## InventarIA  


# 1. Value Proposition (Deep Analysis)

## 1.1 Core Value Proposition

**InventarIA transforms small retail inventory management from reactive manual control into predictive, data-driven decision support through an intelligent, mobile-first system tailored to operational realities of small businesses.**

InventarIA is not simply an inventory tracking app. It is a decision-support system disguised as an easy-to-use mobile tool.

---

## 1.2 What Makes InventarIA Different?

Existing solutions fall into three categories:

1. Spreadsheets (Excel/Google Sheets)  
   - Manual updates  
   - No automation  
   - No predictive insights  
   - High error rate  

2. Generic POS systems  
   - Designed for billing, not inventory intelligence  
   - Limited SKU-level profitability tracking  
   - No expiration optimization  
   - Weak restocking analytics  

3. Enterprise ERP systems  
   - Too complex  
   - Expensive  
   - Not adapted to micro and small retail stores  

---

## 1.3 Differentiation Dimensions

### 1. Predictive Restocking (Not Just Alerts)

Most tools provide low stock notifications.

InventarIA provides:
- Demand velocity tracking
- Restocking quantity suggestions
- Margin-aware recommendations
- Expiration-aware replenishment

It answers:
“How much should I buy and why?”

---

### 2. Expiration Intelligence

Most inventory apps store expiration dates.

InventarIA:
- Tracks batch-level expiration
- Prioritizes items by urgency
- Suggests actions (discount, bundle, return)
- Measures waste reduction effectiveness

---

### 3. Margin Protection Engine

Small retailers often lose money without noticing due to supplier price changes.

InventarIA:
- Tracks batch-level cost variation
- Calculates real SKU margin
- Suggests updated selling price
- Prevents silent margin erosion

---

### 4. Auditability & Shrinkage Control

Role-based adjustments + reason codes + anomaly detection  
→ Improves trust in data and reduces shrinkage risk.

---

### 5. Designed for Operational Reality

InventarIA is:
- Mobile-first
- Fast to use during peak hours
- Optimized for barcode scanning
- Designed for one-handed usage
- Built for noisy, high-pressure environments

---

## 1.4 Quantifiable Impact

| Problem | Impact Without InventarIA | Impact With InventarIA |
|----------|--------------------------|-------------------------|
| Stockouts | Lost sales | Demand-aligned restocking |
| Overstock | Cash immobilization | Optimized purchase quantity |
| Expiration | Waste | Proactive discounting |
| Margin erosion | Invisible losses | Automatic margin alerts |
| Manual counts | Time-consuming | Smart cycle counting |

---

## 1.5 Emotional Value

InventarIA provides:

- Control → Clear real-time stock visibility  
- Confidence → Reliable data for decisions  
- Peace of mind → Reduced uncertainty  
- Professionalization → Data-driven business  

---

# 2. UI/UX Design Specification

---

# 2.1 Colour Palette and Rationale

## Design Principles

- Trust and reliability  
- Operational clarity  
- Low cognitive overload  
- High contrast for fast reading  
- Professional but modern aesthetic  

---

## Primary Color

Deep Indigo Blue  
`#1E2A38`

Rationale:
- Conveys stability and trust  
- Associated with professionalism  
- Reduces visual fatigue  
- Works well in dashboards  

---

## Secondary Color

Intelligent Teal  
`#1ABC9C`

Rationale:
- Represents growth and optimization  
- Used for positive actions and confirmations  
- Reinforces idea of smart decisions  

---

## Alert Colors

- Red `#E74C3C` → Critical (Out of stock, margin drop)  
- Orange `#F39C12` → Warning (Low stock, expiring soon)  
- Green `#2ECC71` → Healthy stock  
- Gray `#95A5A6` → Neutral/inactive  

---

## Background System

- Light mode default: `#F8F9FB`  
- Cards: White `#FFFFFF`  

---

# 2.2 Fonts

## Primary Font: Inter

Why:
- Highly readable on small screens  
- Optimized for digital interfaces  
- Neutral and professional  
- Great numeric readability  

---

## Hierarchy

| Usage | Font Weight | Size |
|--------|------------|------|
| Screen Title | Bold | 22–24 pt |
| Section Header | SemiBold | 18 pt |
| Body | Regular | 14–16 pt |
| Caption | Medium | 12–13 pt |
| Numbers (Stock/Margin) | SemiBold | 16–18 pt |

---

# 2.3 Icons and Images

## Icon System

Style:
- Outline icons  
- Rounded corners  
- Minimalist  
- Consistent stroke width  

Categories:
- Inventory  
- Scan/Search  
- Analytics  
- Alerts  
- Roles  
- Reports  
- Restock  

---

## Images Usage

Very limited use of decorative images.

Used for:
- Empty states  
- Onboarding screens  
- Success states  

Reason:
The app is data-focused. Images should not distract from metrics.

---

# 2.4 UI Prototype (High-Level Description)

## 1. Login Screen

Elements:
- Logo centered  
- Email field  
- Password field  
- “Login” primary button (teal)  
- “Forgot password” link  
- Light neutral background  

---

## 2. Dashboard (Home Screen)

Top:
- Store name  
- Notification bell  

Main body:
- 4 KPI cards:
  - Total Stock Value  
  - Low Stock Items  
  - Expiring Soon  
  - Margin Alerts  

Below:
- Sales trend mini chart  
- Quick actions:
  - Scan Product  
  - Restock List  
  - Smart Count  

Design principles:
- Card-based layout  
- Immediate overview in <5 seconds  

---

## 3. Inventory Screen

Features:
- Search bar  
- Filter by category  
- Stock status indicator color  
- Tap to open product detail  

Product Detail View:
- Current stock  
- Minimum stock  
- Cost  
- Selling price  
- Margin %  
- Expiration batches  
- Adjust stock button  

---

## 4. Restock Screen

Sections:
- AI Suggested Restock  
- Manually Added  
- Purchase List Summary  

Each item shows:
- Current stock  
- Suggested quantity  
- Estimated cost  
- Margin after restock  

Primary CTA:
“Generate Purchase Order”

---

## 5. Analytics Screen

Tabs:
- Sales  
- Rotation  
- Margins  
- Waste  

Charts:
- Bar charts  
- Line charts  
- Limited pie charts  

---

# 2.5 Navigational Patterns

## Navigation Type: Bottom Navigation Bar

5 Tabs:
1. Home  
2. Inventory  
3. Scan (center primary action)  
4. Restock  
5. Analytics  

---

## Interaction Patterns

Primary Actions:
- Teal filled buttons  

Secondary Actions:
- Outline buttons  

Destructive Actions:
- Red confirmation dialog  

Feedback Patterns:
- Instant confirmation after scan  
- Snackbar for small updates  
- Modal only for critical actions  

---

# 3. UX Design Principles Summary

InventarIA UI is designed under:

1. Clarity over decoration  
2. Data-first visualization  
3. Speed under pressure  
4. Predictive guidance, not passive data  
5. Reduced cognitive overload  
6. Actionable dashboards  

---

# Final Statement

InventarIA is positioned as an intelligent operational assistant for small retailers, combining predictive analytics, margin control, expiration optimization, and intuitive mobile design.

This MS6 establishes the conceptual and visual foundation required for MS7 and the complete GUI development of the application.