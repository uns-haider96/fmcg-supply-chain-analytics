# FMCG Supply Chain Analytics — Blinkit Operations Audit

[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)](https://mysql.com)
[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![Orders](https://img.shields.io/badge/Dataset-5,000_Orders-blue?style=flat)]()
[![Revenue](https://img.shields.io/badge/Revenue_Analysed-PKR_11.01M-green?style=flat)]()

> **End-to-end MySQL and Power BI supply chain audit on 5,000 FMCG consumer orders — diagnosing a 30.6% delivery delay rate, 39% inventory damage rate, and delivering an executive KPI dashboard with strategic recommendations.**

---

## Overview

This project is a full supply chain performance audit on a 5,000-order FMCG delivery dataset, structured as a management consulting engagement. The objective was to move beyond surface-level KPIs and identify the root causes of operational inefficiency — then package the findings in a format actionable for senior leadership.

**Business context:** The dataset represents consumer delivery operations in a fast-moving consumer goods environment — the same operational domain as major FMCG conglomerates operating in Pakistan (packaged foods, personal care, household goods). The findings directly mirror the types of supply chain problems that operations managers in FMCG companies face and that supply chain management trainees are tasked with solving.

---

## Dataset Summary

| Metric | Value |
|---|---|
| Total orders | 5,000 |
| Total revenue | PKR 11.01M |
| Average Order Value (AOV) | PKR 2,200 |
| Repeat purchase rate | 94.2% |
| Return on Ad Spend (ROAS) | 1.97 |
| Click-Through Rate (CTR) | 10.09% |

---

## Methodology

### Phase 1 — Data Loading and Cleaning (MySQL)
- Imported raw CSV order data into MySQL relational database
- Standardised date formats, product categories, and delivery status fields
- Identified and handled null values in delivery timestamps
- Created derived columns: delivery delay flag, inventory damage flag, order margin

### Phase 2 — Diagnostic Analysis (MySQL)
Key queries developed:

```sql
-- Delivery delay rate by product category
SELECT 
    product_category,
    COUNT(*) AS total_orders,
    SUM(CASE WHEN delivery_delay = 1 THEN 1 ELSE 0 END) AS delayed_orders,
    ROUND(SUM(CASE WHEN delivery_delay = 1 THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 1) AS delay_rate_pct
FROM orders
GROUP BY product_category
ORDER BY delay_rate_pct DESC;

-- Inventory damage analysis
SELECT 
    warehouse_zone,
    COUNT(*) AS shipments,
    SUM(damaged_units) AS total_damaged,
    ROUND(SUM(damaged_units) * 100.0 / SUM(units_shipped), 1) AS damage_rate_pct
FROM inventory_log
GROUP BY warehouse_zone
ORDER BY damage_rate_pct DESC;
```

### Phase 3 — KPI Dashboard (Power BI)
Built an executive-facing Power BI dashboard with:
- Revenue trend (daily, weekly, monthly)
- Delivery performance KPIs with traffic-light conditional formatting
- Inventory damage heatmap by warehouse zone and product category
- ROAS and CTR tracking by marketing channel
- Repeat purchase cohort analysis

### Phase 4 — Recommendations Memo
Produced a structured multi-section strategic recommendations memo covering:
- Last-mile logistics optimisation (root cause of delay rate)
- Inventory handling protocols (root cause of damage rate)
- Marketing channel efficiency (ROAS improvement pathway)

---

## Key Findings

### 1. Delivery Performance
```
Delivery Delay Rate: 30.6% of all orders
```
More than 1 in 3 orders was delivered late. Analysis identified the primary driver as last-mile routing inefficiency during peak windows, compounded by inadequate driver-to-zone assignment.

### 2. Inventory Damage
```
Inventory Damage Rate: ~39% of stock affected
Damaged Units: ~26,000 units
```
The damage rate was concentrated in specific warehouse zones handling fragile product categories. Root cause traced to inadequate packaging standards for long-distance routes.

### 3. Marketing Efficiency
```
ROAS: 1.97  (target benchmark: 3.0+)
CTR: 10.09%
```
Marketing spend was generating below-target returns despite a healthy CTR, suggesting the conversion funnel had a structural leakage point between click and purchase completion.

### 4. Customer Retention
```
Repeat Purchase Rate: 94.2%
```
The high repeat rate indicates strong product-market fit and customer satisfaction with the product itself — the operational inefficiencies (delay, damage) had not yet eroded customer loyalty, but represented a significant risk to retention if unaddressed.

---

## Strategic Recommendations Summary

| Problem | Root Cause | Recommendation |
|---|---|---|
| 30.6% delivery delay | Last-mile routing inefficiency | Dynamic zone-based routing algorithm, driver reallocation during peak |
| ~39% inventory damage | Inadequate packaging for route distance | Tiered packaging standards by delivery distance and product fragility |
| ROAS 1.97 | Conversion funnel leakage | A/B test checkout flow; retarget abandoned carts within 2-hour window |

---
## 📊 Dashboards

### Overview
![Overview Dashboard](dashboard_overview.png)

### Orders Analysis
![Orders Dashboard](dashboard_orders.png)

### Customer Analysis
![Customer Dashboard](dashboard_customers.png)

### Rating & Delivery
![Rating Dashboard](dashboard_ratings_delivery.png)

### Inventory & Product Performance
![Inventory Dashboard](dashboard_inventory.png)

### Marketing Analysis
![Marketing Dashboard](dashboard_marketing.png)

---

## Project Structure

```
fmcg-supply-chain-analytics/
├── sql/
│   ├── 01_data_loading.sql
│   ├── 02_cleaning_and_transforms.sql
│   ├── 03_delivery_analysis.sql
│   ├── 04_inventory_damage.sql
│   └── 05_marketing_kpis.sql
├── powerbi/
│   └── blinkit_dashboard.pbix        # Power BI dashboard file
├── reports/
│   └── strategic_recommendations.md  # Full recommendations memo
├── screenshots/
│   ├── dashboard_overview.png
│   ├── delivery_kpis.png
│   └── inventory_heatmap.png
└── README.md
```

---

## Tools

- **MySQL** — data warehouse, diagnostic queries, aggregations
- **Power BI** — executive KPI dashboard, conditional formatting, DAX measures
- **Excel** — initial data profiling and validation

---

## Transferability

The analytical pipeline built here maps directly to supply chain analytics work in any major FMCG company:

| This project | Industry equivalent |
|---|---|
| Delivery delay diagnosis | Last-mile logistics optimisation |
| Inventory damage audit | Warehouse and packaging management |
| ROAS / CTR analysis | Trade marketing efficiency |
| Recommendations memo | Supply chain management consulting deliverable |

---

## Author

**Muhammad Uns Haider Shah**  
PEC Registered Mechanical Engineer · MECH/059916  
CMMS Engineer, ADNOC Programme (Invotyx, Islamabad)  
[LinkedIn](https://www.linkedin.com/in/muhammad-uns-haider-shah) · [Email](mailto:shahuns963@gmail.com)
