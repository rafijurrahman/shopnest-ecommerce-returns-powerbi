<p align="left">
  <img src="assets/logo.png" alt="ShopNest logo (fictional brand)" width="160" />
</p>

# ShopNest E-Commerce Orders, Returns & Logistics Dashboard (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. ShopNest is a fictional international online store (North America and Europe) created for portfolio demonstration. No real customer, order, or financial data is used.

## Business Context

Gross revenue hides the real health of an online store when product returns and shipping costs are tracked separately. Operations and merchandising teams need to know net revenue after refunds, which categories suffer high return rates, why customers send items back, and which regions experience slow transit times.

This 3-page Power BI report analyzes 25,000 online orders and 2,513 returns (2024 to 2025, USD) for a fictional e-commerce brand.

## Headline Numbers (2024–2025)

| Metric | Value | Notes |
|---|---|---|
| Delivered Revenue | $2.5M | Across 23,777 delivered orders ($106.37 AOV) |
| Net Revenue (After Refunds) | $2.3M | After deducting $251,365 in refunds |
| Overall Return Rate | 10.6% | 2,513 returns ($100.03 average refund per return) |
| Top Return Reason | Wrong size (996) | Followed by Changed mind (571) and Quality issue (359) |
| Average Delivery Time | 5.9 days | 1.6 ship lead days; 38.1% free shipping |
| Total Shipping Cost | $133,162 | Ranges from 4.8 days (US/Canada) to 10.3 days (Poland) |

## Data Model & Power BI Engineering

* **Star Schema with Role-Playing Date (`USERELATIONSHIP`):** Connected `fact_orders` (25,000 rows) and `fact_returns` (2,513 rows) to `dim_product` (200 SKUs), `dim_customer` (10,000 customers), and `dim_date` (spanning 2024–2026 to capture early-2026 returns). Built an inactive relationship between `fact_returns[return_date]` and `dim_date[date]` and activated it in DAX using `USERELATIONSHIP` so monthly refund trends plot by actual return date rather than order date.
* **DAX Measures:** Built measures for Delivered Revenue, Net Revenue (After Refunds), Return Rate %, Average Refund per Return, Avg Delivery Days, Avg Ship Lead Days, and Free Shipping %.
* **Custom Brand Theme:** Styled with `assets/shopnest-powerbi-theme.json` (indigo `#2B3A8F`, coral `#FF6B4A`, violet `#7C5CBF`, sky `#38BDF8`).

## Key Findings

1. **Sizing Drives Apparel Returns:** Clothing (14.3% return rate) and Footwear (13.4%) account for the highest return rates, led by "Wrong size" (996 returns), whereas Electronics returns are much lower (4.0%).
2. **North America Dominates Revenue & Speed:** North America generates $1.54M of delivered revenue with a 4.8-day average delivery time, while Eastern Europe averages 10.3 days.
3. **Black Friday Seasonality:** Monthly delivered revenue peaks sharply in November 2024 and November 2025, followed by a clear dip in March 2025.

## Report Pages

### 1. Orders Overview
Summarizes delivered revenue, delivered orders, AOV, return rate, net revenue, monthly Black Friday peaks, category/region splits, order status distribution, and yearly revenue vs refunds.

![Orders Overview](screenshots/01-orders-overview.png)

### 2. Returns Analysis
Breaks down return rate % by product category, return reasons, monthly refund value using `USERELATIONSHIP`, and the top 10 most returned products.

![Returns Analysis](screenshots/02-returns-analysis.png)

### 3. Delivery Performance
Tracks average delivery days by region and country, free vs paid shipping order volume, and a country-level summary table pairing delivery days, shipping cost, and return %.

![Delivery Performance](screenshots/03-delivery-performance.png)

## How to Open & Explore

1. Download `pbix/ShopNestEcommerce.pbix` and open it in **Power BI Desktop**.
2. Source CSV tables are stored in `dataset/`.
3. Open `pdf/ShopNestEcommerce.pdf` for a static 3-page export.

## Repository Structure

```text
shopnest-ecommerce-returns-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # fact_orders.csv, fact_returns.csv, dim_product.csv, dim_customer.csv
├── pbix/            # ShopNestEcommerce.pbix
├── pdf/             # ShopNestEcommerce.pdf (3-page export)
├── screenshots/     # Power BI Desktop window captures (3 pages)
└── README.md
```
