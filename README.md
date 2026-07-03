# 📦 Inventory & Supply Chain Performance Dashboard

An end-to-end analysis of a 5-year inventory and logistics dataset, built into an interactive Power BI dashboard that tracks how well goods move from suppliers to warehouses to customers — and where the chain breaks down.

---

## 🧭 Overview

Supply chains generate huge volumes of operational data, but raw numbers rarely tell managers what to *do*. This project takes a 1,200-record transactional dataset spanning **January 2020 – December 2024** and turns it into a decision-ready dashboard covering three core pillars of supply chain health:

- **Inventory performance** — stock levels, average inventory, and warehouse capacity utilization
- **Transportation efficiency** — freight cost trends and cost-to-serve by region
- **Order fulfillment quality** — order accuracy, lead times, and backorder rates

The goal was to simulate the kind of reporting a Supply Chain / Operations Analyst would build to help a business identify bottlenecks, reduce cost leakage, and improve service levels.

---

## 🎯 Business Questions Answered

1. Which regions and categories drive the most backorders, and why?
2. How efficiently is warehouse capacity being utilized across locations?
3. Where is transportation cost concentrated, and how does it trend over time?
4. Are order accuracy and lead time consistent across suppliers and warehouses?
5. Which product categories move the most volume relative to inventory held?

---

## 🗃️ Dataset

| Attribute | Detail |
|---|---|
| **Records** | 1,200 transactions |
| **Time span** | Jan 2020 – Dec 2024 |
| **Regions** | North, South, East, West |
| **Categories** | Accessories, Electronics, Furniture, Clothing |
| **Suppliers** | Supplier A–D |
| **Warehouses** | Warehouse 1–3 |

**Fields:** Date, Region, Category, Supplier, Warehouse, Order Status (Fulfilled / Canceled / Pending), Units Sold, Inventory Level, Transportation Cost, Order Accuracy, Lead Time (Days), Backorder, Cost of Goods Sold (COGS), Average Inventory, Warehouse Capacity.

📄 File: [`Inventory_SupplyChain_Dataset.csv`](./Inventory_SupplyChain_Dataset.csv)

---

## 📊 Dashboard

Built in **Power BI**, the dashboard is organized around KPI cards and drill-down visuals for inventory, transportation, and order performance — sliceable by region, category, warehouse, and time period.

📄 File: [`Inventory_and_Supply_Chain_Analysis.pbix`](./Inventory_and_Supply_Chain_Analysis.pbix)

### Key KPIs tracked
- Total Units Sold, Total COGS, Total Transportation Cost
- Order Accuracy Rate
- Backorder Rate
- Average Lead Time (Days)
- Warehouse Capacity Utilization

### Core visuals
- Sales and inventory trends over time
- Backorder rate by region and category
- Transportation cost by region and warehouse
- Order status breakdown (Fulfilled / Canceled / Pending)
- Warehouse capacity vs. average inventory held
- Supplier-level comparison on lead time and accuracy

---

## 🔍 Highlighted Insights

- **Clothing and Electronics** lead in total units sold (~168K units each over 5 years), narrowly ahead of Furniture and Accessories.
- **Backorder rates vary by region** — North runs highest at ~11%, while East is lowest at ~8%, pointing to regional replenishment or demand-planning gaps.
- **Warehouse capacity utilization is consistent** across all three warehouses (~34% average inventory-to-capacity ratio), suggesting balanced load distribution but also possible over-provisioned capacity.
- **Overall order accuracy sits at ~91%**, with an average lead time of ~16 days — useful benchmarks for supplier scorecards.
- Transportation cost (~$9.3M total) and COGS (~$71.2M total) were analyzed together to highlight where logistics spend is disproportionate to sales volume.

---

## 🛠️ Tools & Skills Used

- **Power BI** — data modeling, DAX measures, KPI cards, interactive slicers, and cross-filtered visuals
- **Data cleaning & structuring** — standardizing categorical fields (region, category, order status) for reliable aggregation
- **Supply chain analytics** — backorder analysis, capacity utilization, lead time and order accuracy benchmarking

---

## 🚀 How to Explore

1. Clone or download this repository.
2. Open `Inventory_and_Supply_Chain_Analysis.pbix` in **Power BI Desktop**.
3. Use the slicers (Region, Category, Warehouse, Date) to filter KPIs and visuals interactively.
4. Refer to `Inventory_SupplyChain_Dataset.csv` for the underlying raw data if you'd like to reproduce or extend the analysis (e.g., in Python/SQL).

---

## 📌 About This Project

This project was built as part of a data analytics portfolio with a focus on supply chain and operations analytics — bridging a production engineering background with data-driven decision-making. Feedback and suggestions are welcome!

