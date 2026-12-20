# FW26 Luxury Leather Goods Capsule: \$1.5M Open-to-Buy (OTB) Optimization

**Author:** Hope Stephens (B.A. Mathematics)  
**Domain:** Merchandise Planning, Luxury Assortment Allocation & Retail Operations  
**Tools:** Python (`pandas`, `numpy`, `scipy`, `matplotlib`), SQL, Mixed-Integer Linear Programming (MILP), Tableau Public  

---

## Executive Summary
Luxury retail brands face a core allocation trade-off: over-allocating high-ticket runway pieces erodes VIP scarcity and forces brand-diluting markdowns, while under-allocating high-velocity core accessories causes costly stockouts during peak Q4 gifting.

This project formulates a discrete **Mixed-Integer Linear Programming (MILP) / Knapsack optimization model** to allocate a **\$1.5M wholesale Open-to-Buy (OTB) budget** across **12 capsule SKUs** and **5 US flagship boutiques** (`60 Store-SKU slots`) over a 16-week Fall/Winter selling window.

### Key Financial & Operational Results (Deterministic Baseline)

| Metric | Naive Equal-Store Buy (`$300K/door`) | Optimized OTB Model | Impact / Lift |
| :--- | :---: | :---: | :---: |
| **OTB Capital Deployed** | `$1,481,700` | `$1,499,920` | **99.99% Utilization** |
| **Full-Price Revenue** | `$6,134,670` | `$6,654,682` | **`+$520,012` (`+8.5%`)** |
| **Net Gross Margin (\$)** | `$4,652,970` | `$5,154,762` | **`+$501,791` (`+10.8%`)** |
| **Baseline Sell-Through** | `99.4%` | `100.0%` *(Zero Overbuy vs. Forecast)* | **Exceeds `85%` Target Floor** |
| **Public Markdown Dilution** | — | `$0.00` | **Zero Planned Margin Erosion** |

> **Planning Note on Sell-Through:** In deterministic baseline evaluation against expected forecast demand, capping buys at `Expected_Demand(i,j)` yields `100.0%` sell-through (zero planned overbuy). In live retail execution with demand uncertainty, safety stock buffers target an **88%–94% full-price sell-through band** to balance stockout risk against end-of-season markdown liability.

---

## Methodology & Mathematical Formulation

### 1. SQL Aggregation & Multi-Horizon Demand Calibration
Using SQL to query and aggregate **104 weeks (6,240 rows)** of historical boutique POS data (`luxury_capsule_otb_historical_dataset.csv`), expected 16-week Fall/Winter demand is calibrated per Store-SKU slot by blending **10 regular selling weeks** with **6 peak Q4 holiday weeks** (Fiscal Weeks 47–52).

### 2. Integer Optimization Model
* **Decision Variable:** `x(i,j) ∈ ℤ ≥ 0` *(Discrete units of SKU i allocated to flagship store j)*
* **Objective Function (Maximize Net Gross Margin):**

```text
Maximize   ∑_i ∑_j ( Unit_Margin(i,j) × x(i,j) )
```

* **Operational & Brand Governance Constraints:**
  1. **OTB Capital Ceiling:** `∑_i ∑_j ( Unit_Cost(i) × x(i,j) ) ≤ $1,500,000`
  2. **Hero/Runway Scarcity Cap:** `x(i,j) ≤ 19` for all Hero/Runway SKUs *(protects VIP exclusivity on \$3,400–\$4,600 MSRP runway bags)*
  3. **Core Classic Safety Stock:** `x(i,j) ≥ MinFloor(i,j)` for all Core Classics *(protects baseline Q4 holiday gifting availability)*
  4. **Forecast Discipline Cap:** `x(i,j) ≤ Expected_Demand(i,j)` *(eliminates deterministic overbuy and protects full-price brand equity)*

### 3. In-Season Governance (Week 6 Rebalancing Simulation)
Simulating a mid-season demand shock (**+25% surge in Miami Design District** vs. **-15% slowdown in Chicago Oak Street**), a Week 6 read-and-react transfer model shifts **81 excess Core Classic units** from Chicago to Miami, rescuing **`+$41,726` in net full-price margin** (net of `$35/unit` insured luxury courier costs).

---

## Model Limitations & Production Extensions
To bridge the gap between a deterministic baseline and enterprise merchandise planning systems, future iterations would incorporate:
* **Stochastic Demand & Newsvendor Buffers:** Replacing deterministic demand caps with Monte Carlo demand distributions to explicitly model the trade-off between lost sales (stockouts) and end-of-season markdown exposure.
* **Size & Colorway Curve Constraints:** Extending SKU-level optimization to pack-size ratios and regional color preferences.
* **Vendor Lead-Time & MOQ Constraints:** Incorporating factory minimum order quantities (MOQs) and mid-season replenishment lead times.

---

## Visual Outputs & Interactive Links
* **[Interactive Tableau Public Dashboard](https://tableau.com)**
* **[Executive Strategy Presentation (PDF)](FW26_Leather_Goods_OTB_Optimization.pdf)**

![Flagship OTB Capital Allocation](chart1_store_otb_allocation%20(1).png)
![Capsule SKU Matrix](chart2_sku_gmroi_matrix%20(1).png)
![Financial Impact Lift](chart3_naive_vs_optimized_lift.png)

---

## Repository Structure
```text
├── FW26OTB.ipynb                             # End-to-end demand calibration, MILP solver & chart generator
├── luxury_capsule_otb_historical_dataset.csv # 104-week historical POS dataset (6,240 rows)
├── optimized_otb_results.csv                 # Final 60-slot optimized buy & Tableau data source
├── FW26_Leather_Goods_OTB_Optimization.pdf   # 6-slide executive merchandise planning deck
├── chart1_store_otb_allocation.png           # Flagship OTB capital allocation visual
├── chart2_sku_gmroi_matrix.png               # Retail price tier vs. GMROI assortment matrix
└── chart3_naive_vs_optimized_lift.png        # Financial lift comparison chart
```

## How to Run Locally
```bash
pip install numpy pandas scipy matplotlib
jupyter notebook FW26OTB.ipynb
```

