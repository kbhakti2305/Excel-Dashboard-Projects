# Interactive Excel Sales Dashboard

An interactive Excel dashboard that tracks revenue, gross profit, units sold and average price for a 2026 outdoor and travel products business selling across Europe, with slicers to filter by date, customer type, region and sales channel.

**Tools:** Microsoft Excel · PivotTables · Slicers & Timeline · Charts & Maps · Calculated Columns
**Period covered:** January – December 2026 (all figures in USD)

---

## Key Insights

- The business generated **$203.8K revenue** and **$90.1K gross profit** (about **44% gross margin**) from **2,134 units sold**.
- **Revenue peaks in May and June** (about $22K–$23K a month) and falls to about $15K in July, so the strongest season is late spring to early summer.
- **Hiking ($58.0K) and Camping ($57.6K)** are the top product categories and together bring in about **57%** of revenue. Fitness is the smallest at $13.9K.
- **Germany ($20.5K), the United Kingdom ($20.5K) and France ($19.7K)** are the top countries and contribute about **30%** of revenue.
- **Trail Boots** is the bestselling product with 178 units, followed by Trail Bike Light (151), Carry-On Duffel (150), Travel Backpack 35L (145) and Compact Sleeping Bag (139). These five products account for about **36%** of all units sold.
- **Gross profit tracks revenue** through the year, reaching its highest point of about **$10K in May**.

---

## Report Preview

| Dashboard | Source Data |
|:---:|:---:|
| ![Dashboard](Dashboard.png) | ![Source Data](worksheet%20Data.png) |

| Pivot Tables 1 | Pivot Tables 2 |
|:---:|:---:|
| ![Pivot 1](Pivot%201.png) | ![Pivot 2](Pivot%202.png) |

---

## 1. Business Problem

A sales team selling outdoor, camping, cycling and travel products across Europe needs one place to answer questions like:

- How much revenue and profit did we make in 2026, and how many units did we sell?
- Which months, countries and product categories bring in the most revenue?
- Which products are the bestsellers?
- How do results differ by region, sales channel and customer type?

This workbook turns the raw sales records into an interactive dashboard that answers these questions with a few clicks.

---

## 2. Dataset

The `Data` sheet holds one row per sales record, with these columns:

| Column | Description |
|---|---|
| ID, Order Date | Order ID and the date of the sale |
| Region, Country | Western, Central, Northern and Southern Europe, and the country |
| Sales Channel | Corporate, Marketplace, Online Store, Retail Partners |
| Customer Type | New, Returning, Business |
| Product Category, Product | 5 categories (Hiking, Camping, Travel, Cycling, Fitness) and the product name |
| Units Sold, Unit Price, Discount %, Unit Cost | Sales inputs for each record |
| Revenue, COGS, Gross Profit, Gross Margin % | Calculated columns |
| Year, Quarter, MonthNo, Month | Date helper columns used for the monthly trend and the timeline |

**Calculated columns**

| Column | Logic |
|---|---|
| Revenue | Units Sold × Unit Price × (1 − Discount %) |
| COGS | Units Sold × Unit Cost |
| Gross Profit | Revenue − COGS |
| Gross Margin % | Gross Profit ÷ Revenue |

> **Note:** The data is simulated for portfolio purposes.

---

## 3. Workbook Sheets

### 3.1 Dashboard

**What this sheet is for:** This is the main page and the only one a business user needs. It gives a quick view of how the business performed in 2026. The four cards at the top show total revenue, gross profit, average price and units sold. Below them, the charts show the monthly trend, the top product categories, the five bestselling products and a map of revenue by country. The slicers on the left filter every card and chart at once, so users can look at a specific quarter, region, sales channel or customer type without any formulas.

**Key visuals**
- KPI cards: Total Revenue, Gross Profit, Avg. Price, Units Sold
- Revenue & Gross Profit by month (line chart)
- Revenue by Product Category (bar chart)
- Top 5 Bestsellers by units sold (bar chart)
- Revenue by Country (filled map of Europe)
- Slicers: Order Date (timeline by quarter), Customer Type, Region, Sales Channel
- Navigation buttons to the Analyze and Data sheets

![Dashboard](Dashboard.png)

### 3.2 Data

**What this sheet is for:** This sheet holds the clean source data behind the whole dashboard. Every row is one sales record, with the calculated columns for revenue, cost of goods sold, gross profit and margin already added. Keeping the data in one table means the PivotTables update from one place whenever new rows are added, and users can filter or check the individual records behind any number on the dashboard.

![Source Data](worksheet%20Data.png)

### 3.3 Analyze (PivotTables)

**What this sheet is for:** This sheet is the engine of the dashboard. It contains the PivotTables that calculate every number and chart on the Dashboard sheet, and the dashboard visuals are built on top of them. The first group holds the headline totals and the monthly revenue and gross profit trend. The second group holds revenue by country (which feeds the map), revenue by product category, and the top 5 products by units sold using a Top 10 filter. Keeping the calculations here keeps the dashboard sheet clean.

**PivotTables**
- Total Revenue, Gross Profit, Units Sold and Average Revenue
- Revenue and Gross Profit by Month
- Revenue by Country
- Revenue by Product Category (sorted largest to smallest)
- Top 5 Products by Units Sold (Top N value filter)

![Pivot 1](Pivot%201.png)

![Pivot 2](Pivot%202.png)

---

## 4. Features

- Interactive slicers and a timeline slicer connected to every PivotTable and chart
- KPI cards linked to PivotTables, so they update with the filters
- Line, bar and filled map visuals built from PivotTables
- Top N filter for bestselling products
- Calculated columns for revenue, COGS, gross profit and margin %
- Clean layout with navigation buttons between sheets

---

## 5. Skills Demonstrated

- Building interactive dashboards in Excel
- PivotTables, slicers and timelines connected to multiple tables and charts
- Data preparation and calculated columns (revenue, COGS, margin)
- Data visualisation and dashboard design
- Turning sales data into business insights

---

## 6. Repository Structure

```
Interactive Excel Sales Dashboard/
├── Dashboard.png
├── worksheet Data.png
├── Pivot 1.png
├── Pivot 2.png
└── README.md
```

---

## 7. How to Use

1. Download the Excel workbook (if shared) and open it in Microsoft Excel (Microsoft 365 recommended for the map chart).
2. Go to the **Dashboard** sheet.
3. Use the timeline and slicers on the left to filter by quarter, customer type, region and sales channel.
4. Go to the **Analyze** sheet to see the PivotTables, and the **Data** sheet to see the source records.

---

## 8. Author

**[Bhakti Kulkarni]**
Developer
LinkedIn: [-] · GitHub: [kbhakti2305](https://github.com/kbhakti2305)
