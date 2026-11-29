# Tableau Sales Big — Power BI Analytics Project

A Power BI Project (`.pbip` / PBIR + TMDL) analyzing five years of multi-country retail sales, profitability, discounting, geography, and fulfillment performance (`2018–2022`).

---

## Dataset Overview

Located in [`data/`](data/):

| File | Rows | Key Columns |
|---|---:|---|
| [`Orders.csv`](data/Orders.csv) | 11,807 | `Order_ID`, `Customer_ID`, `Product_ID`, `Order_Date`, `Shipping_Date`, `Sales`, `Quantity`, `Discount`, `Profit`, `Unit_Price` |
| [`Customers.csv`](data/Customers.csv) | 800 | `Customer_ID`, `First_Name`, `Last_Name`, `Postal_Code`, `City`, `Country`, `Score` |
| [`Products.csv`](data/Products.csv) | 1,850 | `Product_ID`, `Product_Name`, `Category`, `Sub_Category` |

### Key Baseline Metrics (2018–2022)
- **Total Sales:** `$2,844,469.20` (`$279.3K` in 2018 → `$964.8K` in 2022)
- **Total Profit:** `$303,066.69` (`10.65%` overall margin)
- **Units Sold:** `46,421` across `11,807` orders
- **Markets:** France (`$919.0K`), USA (`$904.3K`), Germany (`$829.1K`), Italy (`$192.1K`)
- **Average Shipping Lead Time:** `15.37` days (`1–30` days)
- **Discount Impact:** Full-price (`0%`) orders generate `+$374.9K` profit, while orders discounted `>20%` incur `-$178.1K` in net losses (`Tables`, `Machines`, `Bookcases`, `Supplies`).

---

## Report Pages (`Dashboard.Report`)

The report uses a **1920 × 1080 (16:9)** canvas with a **Swiss Cobalt** Left-Rail 12-Column layout (`240px` `#0F172A` navigation & slicer rail + `1680px` `#F1F5F9` content grid):

1. **Executive Pulse** — Top KPI cards (`Total Sales`, `Net Profit`, `Total Orders`, `Avg Discount`), monthly sales & profit combo cadence, category mix matrix, sub-category profit ranking, and country sales breakdown.
2. **Margin & Discount** — Full-price vs. over-discount KPIs, 17 sub-categories profit/loss ranking, profit by `Discount Band` (`0% Full Price`, `1-20%`, `21-40%`, `>40%`), category/sub-category margin matrix, and discount band economics table.
3. **Geography & Cities** — Country sales KPIs (`France`, `USA`, `Germany`, `Italy`), city bubble map, country × category matrix, city performance leaderboard, and country sales vs. profit comparison.
4. **Customer & SLA** — Active customers, average ship lead time, units shipped, loyalty score KPIs, top customers detail table, `Ship Lead Band` distribution (`1-7`, `8-14`, `15-21`, `22-30` days), monthly order & unit volume cadence, and fulfillment SLA summary.

*(Legacy reference pages `Executive KPI Overview`, `Page 1`, and `Page 2` are also preserved in `Dashboard.Report/definition/pages/`.)*

---

## Screenshots

### Executive Pulse
![Executive Pulse](screenshots/executive.png)

### Margin & Discount
![Margin & Discount](screenshots/margin%20and%20discount.png)

### Customer & SLA
![Customer & SLA](screenshots/people.png)

---

## Semantic Model (`Dashboard.SemanticModel`)

- **Tables:** `Orders`, `Customers`, `Products`, `Calendar`, `Zero` (Measures table), `_`
- **Calculated Columns Added to `Orders`:**
  - `Discount Band` (`0% Full Price`, `1-20%`, `21-40%`, `>40%`)
  - `Ship Lead Band` (`1-7 Days`, `8-14 Days`, `15-21 Days`, `22-30 Days`)
- **Swiss Cobalt Measures in `Zero`:**
  - `Total Sales`, `Total Profit`, `Profit Margin %`, `Total Orders`, `Avg Discount %`
  - `Full Price Profit`, `Over-Discount Loss`, `Over-Discount Orders`, `Profit Status Color`
  - `France Sales`, `USA Sales`, `Germany Sales`, `Italy Sales`
  - `Active Customers`, `Avg Ship Days`, `Total Units`, `Avg Customer Score`

---

## Design Guidelines & HTML Companions

- [`PowerBI_Design_Guideline_v2.html`](PowerBI_Design_Guideline_v2.html) — Swiss Cobalt Power BI design system, interactive 4-page pixel coordinate blueprint, 12-column grid overlay, copyable `Theme.json`, DAX blueprints, and star schema checklist.
- [`PowerBI_Dashboard_Design.html`](PowerBI_Dashboard_Design.html) — Original Frontier-theme Power BI specification and interactive layout mockup.
- [`Sales_Intelligence_Studio.html`](Sales_Intelligence_Studio.html) — Standalone data-driven web analytics app powered by pre-aggregated cubes from the CSV files.

---

## Project Structure

```text
Tableau-Sales-Dataset-Big/
├── Dashboard.pbip                  # Power BI Project entry point
├── Dashboard.Report/               # PBIR report definition, pages, and visuals
├── Dashboard.SemanticModel/        # TMDL semantic model, relationships, and DAX
├── data/                           # Source CSVs (Orders, Customers, Products)
├── icons/                          # Report icon assets
├── screenshots/                    # Dashboard page screenshots
├── PowerBI_Design_Guideline_v2.html
├── PowerBI_Dashboard_Design.html
├── Sales_Intelligence_Studio.html
└── README.md
```

---

## How to Open

1. Install **Power BI Desktop** (with `.pbip` / PBIR preview features enabled if prompted).
2. Double-click [`Dashboard.pbip`](Dashboard.pbip) to open the report and semantic model together.
3. If data source paths differ on your machine, update the `address` parameter in Power Query (`Dashboard.SemanticModel/definition/expressions.tmdl`) to point to your local `data/` folder and click **Refresh**.

---


| Contact | Link |
|--------|------|
| 💼 LinkedIn | [Shubham Singh](https://www.linkedin.com/in/shubham-singh-64827a228/) |
| 📧 Email | [iatco5h@gmail.com](mailto:iatco5h@gmail.com) |
| 📞 Phone | [+91 9520132466](tel:+919520132466) |