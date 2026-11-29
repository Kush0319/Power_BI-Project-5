<div align="center">
  <img src="Assets/Asian-Paints-Logo.png" alt="Asian Paints Logo" width="220" />
  <h1>🎨 Asian Paints Enterprise Sales & Performance Analytics</h1>
  <p><strong>An End-to-End Interactive Power BI Business Intelligence Dashboard</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
    <img src="https://img.shields.io/badge/Data_Modeling-Star_Schema-0078D4?style=for-the-badge&logo=databricks&logoColor=white" alt="Star Schema" />
    <img src="https://img.shields.io/badge/DAX-Advanced_Analytics-success?style=for-the-badge" alt="DAX" />
    <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Status" />
  </p>
</div>

---

## 📌 Project Overview

The **Asian Paints Enterprise Sales & Performance Analytics** dashboard is a multi-page Business Intelligence solution built in **Microsoft Power BI**. Designed for executive leadership, regional sales managers, and supply chain analysts, this project transforms raw transactional, inventory, dealer, and marketing data into actionable strategic insights.

By integrating **11 relational datasets** into an optimized **Star Schema** data model, the report delivers complete visibility into revenue growth, gross margins, target achievement, dealer network efficiency, SKU performance, and inventory health across India.

---

## 🎯 Key Business Objectives

* **Executive Revenue & Margin Tracking:** Monitor Gross Revenue, Net Sales, COGS, Gross Profit %, and Target Achievement against corporate benchmarks.
* **Regional & Zone Performance:** Evaluate sales velocity, market penetration, and target variance across North, South, East, West, and Central zones.
* **Dealer Network Optimization:** Analyze dealer tier contributions, field visit frequency vs. conversion rates, and top/bottom performing channel partners.
* **Product & SKU Analytics:** Identify high-margin paint categories (Interior, Exterior, Wood Finishes, Waterproofing), pack sizes, and slow-moving inventory.
* **Time-Intelligence & Forecasting:** Track Month-over-Month (MoM), Quarter-over-Quarter (QoQ), and Year-over-Year (YoY) growth alongside marketing campaign ROI.

---

## 📸 Dashboard Previews

### 1. Executive Overview
*High-level KPI scorecard tracking Total Revenue, Gross Margin, Order Volume, Target Attainment, and Zone-wise Revenue Split.*
<div align="center">
  <img src="Output/Overview.png" alt="Overview Dashboard" width="90%" />
</div>

### 2. Trends & Executive Summary
*Time-series performance analysis highlighting seasonal demand spikes, YoY growth trajectories, and promotional campaign impact.*
<div align="center">
  <img src="Output/Trends%20%26%20Executive%20Summary.png" alt="Trends & Executive Summary" width="90%" />
</div>

### 3. Regional Performance
*Geographic drill-down across states, cities, and sales territories comparing actual sales against regional targets.*
<div align="center">
  <img src="Output/Regional%20Performance.png" alt="Regional Performance" width="90%" />
</div>

### 4. Dealer Performance
*Channel partner evaluation correlating sales representative visits (`FactDealerVisits`) with dealer revenue and order frequency.*
<div align="center">
  <img src="Output/Dealer%20Performance.png" alt="Dealer Performance" width="90%" />
</div>

### 5. Product Analytics
*Granular SKU profitability matrix, cost-to-price variance, category mix, and stock turnover levels (`FactInventory`).*
<div align="center">
  <img src="Output/Product%20Analytics.png" alt="Product Analytics" width="90%" />
</div>

---

## 🗂️ Data Architecture & Dataset Breakdown

The underlying data model connects **5 Fact Tables** and **6 Dimension/Master Tables** using clean one-to-many relationships:

### 📊 Fact Tables
| Dataset File | Description | Key Metrics / Granularity |
| :--- | :--- | :--- |
| `FactSales.csv` | Core transactional sales ledger | Invoice amount, quantity sold, discounts, taxes, transaction date |
| `FactTargets.csv` | Monthly/Quarterly sales quotas | Target revenue and volume benchmarks by region, dealer, and product |
| `FactInventory.csv` | Warehouse & depot stock snapshots | Opening stock, closing stock, reorder levels, stock-out flags |
| `FactDealerVisits.csv` | Field sales representative visit logs | Visit dates, dealer IDs, visit outcomes, follow-up actions |
| `MarketingCampaigns.csv` | Promotional & ad spend records | Campaign budgets, channels, start/end dates, attributed conversions |

### 📐 Dimension & Master Tables
| Dataset File | Description | Key Attributes |
| :--- | :--- | :--- |
| `DimCustomer.csv` | End-customer & contractor profiles | Customer segment (Retail, Contractor, Industrial), loyalty tier |
| `DimDealer.csv` | Authorized dealer network master | Dealer name, tier (Platinum, Gold, Silver), onboarding date, credit limit |
| `DimProduct.csv` | Paint SKU & product catalog | Product name, category, finish type, shade family, pack size (Liters) |
| `DimRegion.csv` | Geographic hierarchy master | Zone, State, City, Territory Manager |
| `DimDate.csv` | Continuous calendar dimension | Date, Year, Quarter, Month, Week, Fiscal Year, Weekend/Holiday flags |
| `ProductCostMaster.csv` | Standard manufacturing & COGS table | Unit manufacturing cost, packaging cost, standard MRP |

---

## 🧮 Key DAX Measures & Technical Highlights

* **Dynamic KPI Scorecards:** Custom conditional formatting indicators (`▲` / `▼`) for YoY Growth and Target Variance.
* **Time-Intelligence Suite:** `TOTALYTD`, `SAMEPERIODLASTYEAR`, and `DATEADD` calculations for rolling 3-month and 12-month trend comparisons.
* **Dealer Visit Effectiveness:** Calculated conversion ratios linking field visits to subsequent 30-day dealer order volume.
* **Margin & Cost Modeling:** Integrated `ProductCostMaster` with `FactSales` to dynamically compute Net Gross Margin % after trade discounts.
* **Custom Navigation & UX:** Interactive page navigation bar utilizing custom vector icons (`Assets/`) and synchronized slicers across all 5 report views.

---

## 📁 Repository Structure

```text
Power-Bi-PR5/
├── Assets/                          # Custom UI icons, logos & navigation graphics
│   ├── Asian-Paints-Logo.png
│   ├── bar-chart.png
│   ├── brush.png
│   ├── home.png
│   └── ... (19 UI icon assets)
├── Datasets/                        # Raw CSV data sources (Star Schema)
│   ├── DimCustomer.csv
│   ├── DimDate.csv
│   ├── DimDealer.csv
│   ├── DimProduct.csv
│   ├── DimRegion.csv
│   ├── FactDealerVisits.csv
│   ├── FactInventory.csv
│   ├── FactSales.csv
│   ├── FactTargets.csv
│   ├── MarketingCampaigns.csv
│   ├── ProductCostMaster.csv
│   └── Dataset.zip
├── Output/                          # High-resolution dashboard exports
│   ├── Overview.png
│   ├── Trends & Executive Summary.png
│   ├── Regional Performance.png
│   ├── Dealer Performance.png
│   └── Product Analytics.png
├── Dashboard-PR5.pbix               # Main Power BI Desktop project file
└── README.md                        # Project documentation
