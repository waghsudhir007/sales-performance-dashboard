# Sales Performance Dashboard

A sales dashboard over 300 sample orders: headline KPIs, revenue by
category, city and month, and slicers (filters) that recompute everything.

**Author:** Sudhir Wagh — [GitHub](https://github.com/waghsudhir007) ·
[Portfolio](https://waghsudhir007.github.io/) ·
waghsudhir007@gmail.com

> **Honest note:** the data is a **sample/practice dataset** (300 orders,
> Jan–Dec 2026), not a real company's sales. I am learning Power BI, and
> this project is my hands-on practice. `index.html` in this repo is an
> **interactive web preview of the same dashboard** — same data, same KPIs,
> same slicers — so anyone can try it in a browser without Power BI.
> The Power BI version itself is documented step by step in
> [`powerbi/build-steps.md`](powerbi/build-steps.md) with every DAX measure
> in [`powerbi/dax-measures.md`](powerbi/dax-measures.md), so it can be
> recreated exactly in Power BI Desktop. (No `.pbix` file is included —
> Power BI files are binary; the documented build is the source of truth.)

## Try it

Open [`index.html`](index.html) in any browser (no server needed), or view
it live via GitHub Pages once enabled for this repo. Use the City /
Category / Month filters — KPIs and all three charts update together,
exactly like Power BI slicers.

## KPIs (full data, no filters)

| KPI | Value |
| --- | --- |
| Total orders | 300 |
| Total revenue | ₹98,00,244 |
| Average order value | ₹32,667 |
| Cities | 5 (Mumbai, Pune, Nagpur, Nashik, Nandurbar) |
| Top category | Electronics — ₹71,96,500 (73.43% of revenue) |
| Top city | Nagpur — ₹22,50,221 (22.96%) |
| Best month | December 2026 — ₹10,87,348 |

Every number is computed from [`data/sales_data.csv`](data/sales_data.csv)
and cross-checked against the SQL analysis of the same data:
[sql-sales-analysis](https://github.com/waghsudhir007/sql-sales-analysis).

## What the dashboard shows

- **KPI cards** — total orders, total revenue, average order value, cities
- **Revenue by category** — Electronics dominates (73.43%); Furniture is
  25.50%; Home and Stationery together are about 1%
- **Revenue by city** — Nagpur leads, Nandurbar has the most orders (64)
  but the lowest average order value (₹23,685)
- **Monthly revenue trend** — December is the peak month (₹10,87,348),
  January the lowest (₹4,97,955)
- **Slicers** — City, Category, Month; every visual responds to them

## How the Power BI version is built

1. **Get Data → Text/CSV** → import `data/sales_data.csv`
2. Set data types (date, whole numbers) and rename the table to `Sales`
3. Create the DAX measures in [`powerbi/dax-measures.md`](powerbi/dax-measures.md)
   (Total Revenue, Total Orders, Average Order Value, Revenue Share %, …)
4. Add KPI cards, bar charts (category, city), a monthly trend chart
5. Add slicers for City, Category and Month

Full click-by-click guide: [`powerbi/build-steps.md`](powerbi/build-steps.md)

## Project structure

```
sales-performance-dashboard/
├── README.md
├── index.html                  # interactive web preview (filters work)
├── data/
│   └── sales_data.csv          # 300 sample orders
└── powerbi/
    ├── dax-measures.md         # every DAX measure, explained
    └── build-steps.md          # recreate it in Power BI Desktop
```

## Skills demonstrated

- Power BI (learning): data import, data types, DAX measures, cards,
  bar/column charts, slicers
- KPI design: revenue, orders, average order value, revenue share
- HTML/CSS/JavaScript: the interactive preview, Indian-format currency
  (`₹98,00,244`), responsive layout
