# Build Steps — Recreate This Dashboard in Power BI Desktop

Follow these steps to rebuild the Sales Performance Dashboard from
`data/sales_data.csv`. Written so I can repeat and explain the build myself.

## Step 1 — Import the data

1. Open **Power BI Desktop** → **Home → Get data → Text/CSV**
2. Select `data/sales_data.csv` → **Load** (not Transform, for now)
3. In the Fields pane, rename the table to **Sales**
   (right-click table → Rename)

## Step 2 — Fix data types

Go to **Table view** and check each column's type
(select column → **Column tools → Data type**):

| Column | Type |
| --- | --- |
| `order_id` | Whole number |
| `order_date` | Date |
| `customer` | Text |
| `city` | Text |
| `product` | Text |
| `category` | Text |
| `quantity` | Whole number |
| `unit_price` | Whole number |
| `total_amount` | Whole number |

If `total_amount` comes in as text, every money measure will fail —
this is the most common beginner mistake. Set its format to
**Currency (₹ English (India))** so values show as ₹98,00,244.

## Step 3 — Create the measures

**Modeling → New measure** for each formula in
[`dax-measures.md`](dax-measures.md):

- `Total Revenue`, `Total Orders`, `Average Order Value`,
  `Total Units Sold`, `Revenue Share %`, `Highest Order Value`
- Plus the `Month` calculated column (**Modeling → New column**)

Sanity check before building visuals: drop `Total Revenue` into a card.
It must show **₹98,00,244**. If not, go back to Step 2.

## Step 4 — KPI cards (top row)

For each KPI: **Insert → Card visual**, then drag the measure into it.

1. Total Orders → **300**
2. Total Revenue → **₹98,00,244**
3. Average Order Value → **₹32,667**
4. Total Units Sold → **914**

Line the four cards up across the top of the page.

## Step 5 — Charts

1. **Revenue by category** — Clustered bar chart:
   Y-axis = `category`, X-axis = `Total Revenue`.
   Sort descending. Electronics (₹71,96,500) should be on top.
   Add `Revenue Share %` as a tooltip or data label.
2. **Revenue by city** — Clustered bar chart:
   Y-axis = `city`, X-axis = `Total Revenue`.
   Nagpur (₹22,50,221) on top, Nandurbar (₹15,15,866) at the bottom.
3. **Monthly revenue trend** — Clustered column chart (or line chart):
   X-axis = `Month` column, Y-axis = `Total Revenue`.
   Sort by Month ascending. December 2026 (₹10,87,348) is the tallest bar.

Turn on **data labels** for each chart so values are readable without
hovering.

## Step 6 — Slicers (filters)

**Insert → Slicer** three times, one per field:

- `city` — list style
- `category` — list style
- `Month` — dropdown style (12 values is long for a list)

Now click **Nagpur** in the city slicer: every card and chart should
recalculate (Total Revenue becomes ₹22,50,221, Total Orders 60).
Click it again to clear. This is the filter context that DAX measures
respond to — the whole point of measures over static numbers.

## Step 7 — Title and finishing

1. **Insert → Text box** → title: *Sales Performance Dashboard*
2. Subtitle: *300 sample orders · Jan–Dec 2026 · Sample data for practice*
3. Align visuals (select several → **Format → Align**), keep one accent
   colour for bars so the page looks calm and professional.
4. **File → Save** as `Sales_Performance_Dashboard.pbix`.

## How to explain this project in an interview

- "I imported a 300-order sample sales CSV into Power BI, fixed the data
  types, and built DAX measures for revenue, orders and average order
  value using SUM, COUNTROWS and DIVIDE."
- "Revenue Share % uses CALCULATE with ALL to compare each category
  against the grand total — Electronics is 73.43% of revenue."
- "Slicers for city, category and month filter every visual together,
  because measures recalculate in the current filter context."
- "I cross-checked the dashboard totals against SQL queries on the same
  data — both give ₹98,00,244 total revenue."
