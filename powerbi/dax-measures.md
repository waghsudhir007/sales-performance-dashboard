# DAX Measures — Sales Performance Dashboard

All measures are created on the `Sales` table (the imported
`data/sales_data.csv`). In Power BI Desktop: **Modeling → New measure**,
paste the formula, press Enter. Format money measures as currency (₹ / INR)
and percentages as %.

> Key idea: a **measure** is a formula that recalculates based on the
> current filter context — that is why the KPI cards change when you click
> a slicer. A calculated column, by contrast, is fixed row by row.

---

## 1. Total Revenue

```dax
Total Revenue = SUM(Sales[total_amount])
```

Adds up the `total_amount` column for whatever rows the slicers currently
allow. With no filters: **₹98,00,244**.

## 2. Total Orders

```dax
Total Orders = COUNTROWS(Sales)
```

Counts rows in the table — one row is one order. With no filters: **300**.
(`COUNT(Sales[order_id])` gives the same answer; `COUNTROWS` is simpler.)

## 3. Average Order Value

```dax
Average Order Value = DIVIDE([Total Revenue], [Total Orders])
```

Revenue per order. `DIVIDE` is used instead of `/` because it returns
blank instead of an error if the denominator is zero (e.g. a filter
combination with no orders). With no filters: **₹32,667.48**.

## 4. Total Units Sold

```dax
Total Units Sold = SUM(Sales[quantity])
```

With no filters: **914 units**.

## 5. Revenue Share %

```dax
Revenue Share % =
DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALL(Sales[category]))
)
```

Used in the category chart. The numerator is the category's revenue
(after the chart's own category filter). `CALCULATE(..., ALL(Sales[category]))`
removes the category filter to get the grand total, so the result is the
category's share — Electronics shows **73.43%**. Format as percentage.

## 6. Orders by Category (for labels/tooltips)

```dax
Category Orders = COUNTROWS(Sales)
```

Same formula as Total Orders — in a category visual the filter context
already limits it to that category, so Electronics shows **97 orders**,
Furniture **84**, Stationery **80**, Home **39**. (In practice you can
reuse `[Total Orders]`; this separate name just makes report labels clearer
while learning.)

## 7. Highest Single Order

```dax
Highest Order Value = MAX(Sales[total_amount])
```

With no filters: **₹2,75,000** (an order of 5 laptops).

## 8. Month label (calculated column, for the trend chart)

Create this as a **calculated column**, not a measure
(**Modeling → New column**):

```dax
Month = FORMAT(Sales[order_date], "YYYY-MM")
```

Gives values like `2026-12`, which sort correctly as text. Use it as the
axis of the monthly trend chart with `[Total Revenue]` as values.
December 2026 is the peak month at **₹10,87,348**.

---

## Expected values with no filters (sanity check)

| Measure | Expected |
| --- | --- |
| Total Revenue | ₹98,00,244 |
| Total Orders | 300 |
| Average Order Value | ₹32,667.48 |
| Total Units Sold | 914 |
| Highest Order Value | ₹2,75,000 |
| Revenue Share % — Electronics | 73.43% |

If your numbers differ, check that `total_amount` and `quantity` were
imported as whole numbers, not text.
