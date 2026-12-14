# ShopNest E-Commerce Orders & Returns Dashboard (Sample Data Project)

**Note:** This is a **Sample Data Project**. ShopNest is a fictional international online store (North America and Europe) created for portfolio demonstration. No real client or company data is used.

## Overview

This Power BI report analyzes 25,000 online orders and 2,513 product returns (2024 to 2025, USD) for a fictional e-commerce brand. The focus is on net revenue after refunds, return drivers across product categories, and regional delivery speed vs shipping cost.

## Key Metrics (From Sample Dataset)

* **Delivered Revenue:** $2.5M across 23,777 delivered orders ($106.37 AOV)
* **Net Revenue (After Refunds):** $2.3M
* **Return Rate:** 10.6% (2,513 returns, $251,365 total refunds, $100.03 average refund)
* **Delivery Performance:** 5.9 average delivery days, 1.6 ship lead days, $133,162 shipping cost, 38.1% free shipping

## What Was Built

* **Data Model & Inactive Relationships:** Connected `fact_orders` and `fact_returns` to `dim_product`, `dim_customer`, and `dim_date`. Used `USERELATIONSHIP` on `dim_date` so monthly refund trends can be sliced accurately by actual return date instead of order date.
* **DAX Measures:** Calculated delivered revenue, net revenue after refunds, return rate %, average refund per return, average delivery days, and free vs paid shipping splits.
* **3-Page Report:**
  1. `Orders Overview`: Delivered revenue, monthly trend (Black Friday peaks and March 2025 dip), category and region splits, order status donut, and yearly revenue vs refunds.
  2. `Returns Analysis`: Return rate by category (Clothing 14.3%, Footwear 13.4%, Electronics 4.0%), return reasons (Wrong size leads with 996 cases), monthly refund trend via `USERELATIONSHIP`, and top 10 returned products.
  3. `Delivery Performance`: Average delivery days by region and country, free vs paid shipping volume, and a country-level logistics summary table.

## Dashboard Screenshots

### 1. Orders Overview
![Orders Overview](screenshots/01-orders-overview.png)

### 2. Returns Analysis
![Returns Analysis](screenshots/02-returns-analysis.png)

### 3. Delivery Performance
![Delivery Performance](screenshots/03-delivery-performance.png)

## Repository Contents

* `pbix/ShopNestEcommerce.pbix`: Full Power BI Desktop file
* `pdf/ShopNestEcommerce.pdf`: Exported 3-page PDF report
* `screenshots/`: Power BI Desktop window captures for all 3 pages
* `dataset/`: Source CSV tables (`fact_orders.csv`, `fact_returns.csv`, `dim_product.csv`, `dim_customer.csv`)
