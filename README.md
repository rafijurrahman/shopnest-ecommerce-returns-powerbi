<p align="left">
  <img src="assets/logo.png" alt="ShopNest logo (fictional brand)" width="170" />
</p>

# ShopNest E-Commerce Orders, Returns & Logistics

## Business Problem

Gross order sales look deceptively healthy on an e-commerce store until product returns, refund payouts, and outbound shipping fees get matched back to each order. Merchandising and operations managers at ShopNest struggled with four blind spots across 25,000 orders placed between January 2024 and December 2025:

* Cancelled and unshipped orders bloated top-line sales. Out of 25,000 rows in `fact_orders`, 1,079 orders (4.3%) were cancelled before leaving the warehouse and 144 (0.6%) remained in transit. Counting every row mixed uncollected revenue into delivered sales.
* Returns landed in a separate table with shifted timelines. A winter coat ordered in late December 2025 often came back in January or February 2026. Charting `fact_returns` strictly by `order_date` distorted monthly cash outflow for finance.
* High-volume apparel hid profit leakage. Merchandising managers knew Clothing sold well, yet they lacked category-level return rates separating sizing friction in apparel from damage or defects in electronics.
* International transit gaps lacked cost pairing. Free shipping promotions boosted basket conversion across North America and Europe without showing whether slow lanes in Eastern and Southern Europe drove higher return rates or eroded shipping margin.

I modeled `fact_orders`, `fact_returns`, `dim_product`, `dim_customer`, and a three-year `dim_date` calendar (2024–2026) in Power BI Desktop to reconcile net revenue after refunds and trace returns back to specific SKUs and shipping corridors.

---

## Key Analytical Findings

### 1. Delivered revenue vs true net revenue after refunds
Out of 25,000 total orders, 23,777 (95.1%) were delivered, bringing in $2,529,103 ($2.5M) at an average order value of $106.37 after discounts and before shipping. Subtracting $251,365 paid back across 2,513 returned orders drops true Net Revenue to $2.3M. Overall return rate sits at 10.6%, with each return costing an average refund of $100.03.

### 2. Apparel sizing drives 40% of all returns while electronics stays quiet
Category splits show two completely different return problems:
* Clothing: 14.3% return rate (588 of its returns stem from Wrong size alone)
* Footwear: 13.4% return rate (393 Wrong size returns)
* Accessories: 6.6% return rate
* Electronics: 4.0% return rate (0 Wrong size returns; 72 Damaged claims)

Across the entire store, Wrong size leads return reasons with 996 cases, followed by Changed mind (571), Quality issue (359), Damaged (238), Late delivery (202), and Wrong item (147). Out of 200 SKUs, *Velmora Graphic Print T-Shirt (Black, L)* tops the return volume table at 94 returns out of 556 delivered units (16.9%), while *Stridova Waterproof Hiking Boots (Slate Blue, UK 11)* sits at 16.6% (54 of 326).

### 3. Black Friday spikes and the March 2025 supply dip
Delivered revenue stays fairly level through mid-2024 around $100K per month, spikes sharply in November 2024 and November 2025 during Black Friday weekends, and suffers a sharp slump across February–March 2025 before recovering in April. When `Refund Amount` is plotted by actual `return_date` via an inactive date relationship, December holiday surges produce immediate refund spikes in December and January 2026.

### 4. Shipping speed splits North America from Europe
Across 23,777 delivered orders, average transit time sits at 5.9 days (1.6 average ship lead days), total shipping cost reaches $133,162, and 38.1% of orders qualify for free shipping ($75+ threshold in North America, $100–$120 in Europe). Transit speed degrades steadily by distance:
* North America: 4.8 days (US 12,866 orders at 4.8 days, Canada 1,674 orders at 4.8 days)
* Western Europe: 7.1 days (UK 7.1, Netherlands 7.1, Germany 7.2, France 7.2)
* Northern Europe: 8.2 days (Sweden)
* Southern Europe: 8.8 days (Italy, Spain)
* Eastern Europe: 10.3 days (Poland)

For logistics planning, Poland (10.3 days, 10.1% return rate) and Sweden (8.2 days, 7.2% return rate) show lower or similar overall return rates than the United States (4.8 days, 11.1% return rate), showing that product mix (apparel vs electronics) drives return frequency more strongly than transit distance alone.

---

## Business Recommendations

1. Deploy size-fit feedback widgets on top Clothing and Footwear SKUs. Wrong size causes 996 returns (588 in Clothing, 393 in Footwear). Adding verified customer height/fit guidance and UK-US shoe conversion charts on SKUs above a 13% return rate directly targets nearly 40% of total refund volume.
2. Audit packaging standards for Electronics before Q4 volume. While Electronics enjoys a low 4.0% overall return rate, Damaged items make up its largest controllable loss (72 returns). Upgraded box cushioning on high-value audio and display gear cuts preventable replacement payouts without touching price.
3. Shift European fulfillment staging toward Western/Central hubs. Shipping to Italy, Spain, and Poland takes 8.8 to 10.3 days compared to 4.8 days in North America. Pre-positioning top-selling Clothing and Footwear SKUs with a continental 3PL cuts European transit time below 6 days and reduces Late delivery refunds (202 cases).
4. Review free-shipping basket thresholds by region. With 38.1% of orders shipping free and $133,162 in outbound freight expense, testing a slightly higher European threshold ($120 flat) protects per-order contribution margin where shipping rates average over $8–$11 per parcel.

---

## Data Model & DAX Implementation

Connecting `fact_orders` (25,000 rows) to `fact_returns` (2,513 rows) creates a classic fact-to-fact relationship on `order_id`. Leaving a standard single-direction link between them breaks slicing return counts by `dim_product` or `dim_customer`. In addition, plotting returns by `order_date` hides early-2026 refund settlements from December 2025 purchases.

I kept the `dim_date` calendar running from January 2024 through 2026 and solved both constraints directly inside DAX measures without introducing model ambiguity:

```dax
Delivered Revenue =
CALCULATE (
    SUMX (
        fact_orders,
        fact_orders[quantity] * fact_orders[unit_price] * ( 1 - fact_orders[discount_pct] / 100 )
    ),
    fact_orders[order_status] = "Delivered"
)

Total Returns =
CALCULATE (
    COUNTROWS ( fact_returns ),
    CROSSFILTER ( fact_returns[order_id], fact_orders[order_id], Both )
)

Refund Amount (by Return Date) =
CALCULATE (
    SUM ( fact_returns[refund_amount] ),
    USERELATIONSHIP ( fact_returns[return_date], dim_date[Date] )
)
```

Using `CROSSFILTER(..., Both)` only inside the return measures lets `dim_product` and `dim_customer` filter returns cleanly while keeping default relationships single-directional. `USERELATIONSHIP` activates the inactive link from `fact_returns[return_date]` to `dim_date[Date]` specifically on the monthly refund trend chart. Custom brand styling comes from `assets/shopnest-powerbi-theme.json`.

---

## Report Pages & Power BI Desktop Captures

### 1. Orders Overview
Headline KPIs ($2.5M delivered revenue, 23,777 orders, $106.37 AOV, 10.6% return rate, $2.3M net revenue), monthly trend showing Black Friday peaks and the March 2025 dip, category and region bars, order status donut, and yearly revenue vs refunds.

![Orders Overview](screenshots/01-orders-overview.png)

### 2. Returns Analysis
Return rate % by product category, 6 return reasons ranked by count, monthly refund value sliced by `return_date` via `USERELATIONSHIP` (extending into 2026-01 and 2026-02), and top 10 most returned products.

![Returns Analysis](screenshots/02-returns-analysis.png)

### 3. Delivery Performance
Average delivery days by region and country, free vs paid shipping order split across regions, and a country-level logistics table pairing delivered volume, transit days, shipping cost, and return %.

![Delivery Performance](screenshots/03-delivery-performance.png)

---

## How to Open & Files Included

1. Download `pbix/ShopNestEcommerce.pbix` and open it in Power BI Desktop.
2. Inspect the source CSVs inside `dataset/` or open `pdf/ShopNestEcommerce.pdf` for a static 3-page export.

```text
shopnest-ecommerce-returns-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # fact_orders.csv, fact_returns.csv, dim_product.csv, dim_customer.csv
├── pbix/            # ShopNestEcommerce.pbix
├── pdf/             # ShopNestEcommerce.pdf (3-page export)
├── screenshots/     # Power BI Desktop window captures (3 pages)
└── README.md
```

---

> **Sample Data Notice:** This is a Sample Data Project. ShopNest is a fictional international online store created for portfolio demonstration. Product brands, customer names, orders, and return transactions are synthetic sample data. No real customer or business data is used.
