<p align="left">
  <img src="assets/logo.png" alt="ShopNest logo (fictional brand)" width="170" />
</p>

# ShopNest E-Commerce Orders, Returns & Logistics: Case Study (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. ShopNest is a fictional international online store (North America and Europe) created for portfolio demonstration. Product brands, customer names, and order records are synthetic sample data. No real customer or financial data is used.

## 1. Business Problem

Top-line e-commerce sales look healthy until product returns, refund payouts, and international shipping costs are factored in. Merchandising and logistics teams at an online store need clear answers to three operational questions:
* What is true net revenue after deducting refunds?
* Which product categories and return reasons cause the highest return rates?
* How do delivery lead times and shipping costs vary across North America and Europe?

This 3-page Power BI case study models two years of international orders (January 2024 to December 2025, USD) along with post-delivery returns extending into early 2026.

## 2. Dataset & Schema Architecture

| Table | Role | Rows | Key Columns |
|---|---|---|---|
| `fact_orders` | Order fact table | 25,000 | `order_id`, `order_date`, `ship_date`, `delivery_date`, `customer_id`, `product_id`, `quantity`, `unit_price`, `discount_pct`, `shipping_cost`, `order_status` |
| `fact_returns` | Returns fact table | 2,513 | `return_id`, `order_id`, `return_date`, `return_reason`, `refund_amount` |
| `dim_product` | Product lookup | 200 | `product_id`, `product_name`, `category` (Clothing 70, Footwear 50, Electronics 45, Accessories 35), `subcategory`, `brand`, `cost_price`, `list_price` |
| `dim_customer` | Customer lookup | 10,000 | `customer_id`, `customer_name`, `gender`, `age_group`, `city`, `country`, `region`, `signup_date` |
| `dim_date` | DAX calendar (2024–2026) | 1,096 | Covers 2024–2026 so December 2025 orders returned in Jan–Feb 2026 join cleanly |

## 3. Modeling, DAX & Engineering Challenges Solved

* **Fact-to-Fact Return Linking:** `fact_returns` links to `fact_orders` via `order_id`, while `return_date` occurs days or weeks after `order_date`. Created an inactive relationship between `fact_returns[return_date]` and `dim_date[date]` and activated it in DAX using `USERELATIONSHIP` so monthly refund curves reflect when refunds actually happened.
* **Order Status Integrity:** Only delivered orders (95.1%, 23,777 orders) count toward Delivered Revenue and Return Rate denominators. Cancelled orders (4.3%, 1,079 orders) carry blank `ship_date` and `delivery_date`, and in-transit orders (0.6%) carry blank `delivery_date`.
* **Custom Brand Theme:** Styled with `assets/shopnest-powerbi-theme.json` (indigo `#2B3A8F`, dark indigo `#1B2560`, coral `#FF6B4A` reserved for returns/refunds, violet `#7C5CBF`, sky `#38BDF8`).

## 4. Key Analytical Findings

1. **Net Revenue Impact of Returns:** Delivered revenue totals **$2.5M ($2,529,103)** across 23,777 delivered orders (**$106.37 AOV**). After deducting **$251,365** across **2,513 returns** (10.6% return rate, $100.03 average refund), true Net Revenue drops to **$2.3M**.
2. **Apparel Sizing Dominates Return Volume:** Clothing (**14.3%** return rate) and Footwear (**13.4%**) drive the majority of returns, whereas Electronics sits at **4.0%** and Accessories at **6.6%**. Across all categories, *Wrong size* is the #1 return reason (996 cases, ~40% of all returns), followed by *Changed mind* (571) and *Quality issue* (359).
3. **Black Friday Peaks & Supply Shock:** Monthly delivered revenue spikes sharply in November 2024 and November 2025 (Black Friday), with a noticeable supply dip in March 2025 that recovers in April.
4. **Distance Drives Delivery Lag:** Overall average delivery time is **5.9 days** (1.6 ship lead days), costing **$133,162** in total shipping with **38.1%** free shipping orders. North America averages **4.8 days** (US 4.8, Canada 4.8), Western Europe **7.1 days** (UK 7.1, Germany 7.2, France 7.2), Northern Europe **8.2 days** (Sweden), Southern Europe **8.8 days** (Italy, Spain), and Eastern Europe **10.3 days** (Poland).

## 5. Business Recommendations

* **Add Size-Fit Guidance on Apparel SKUs:** Introducing fit feedback and measurement guides on top-returned Clothing and Footwear SKUs (such as *Velmora Graphic Print T-Shirt* at 16.9% return rate) directly targets the 996 *Wrong size* returns.
* **Review European Fulfillment Routing:** Eastern and Southern Europe face 8.8 to 10.3-day transit times; regional warehouse staging or carrier optimization would cut transit lag without raising shipping subsidies.

## 6. Report Pages & Power BI Desktop Captures

### Page 1: Orders Overview
Delivered revenue, delivered orders, AOV, return rate %, net revenue after refunds, monthly revenue trend, category and region splits, order status donut, and yearly revenue vs refunds.

![Orders Overview](screenshots/01-orders-overview.png)

### Page 2: Returns Analysis
Return rate % by product category, return reasons breakdown, monthly refund value by return date (via `USERELATIONSHIP`), and top 10 most returned products.

![Returns Analysis](screenshots/02-returns-analysis.png)

### Page 3: Delivery Performance
Average delivery days by region and country, free vs paid shipping comparison by region, and a country-level delivery and return summary table.

![Delivery Performance](screenshots/03-delivery-performance.png)

## 7. How to Open & Explore

1. Download `pbix/ShopNestEcommerce.pbix` and open it in **Power BI Desktop**.
2. Inspect the CSV tables inside `dataset/`.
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
