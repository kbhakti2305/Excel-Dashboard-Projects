# Vrinda Store Data Analysis | Excel Dashboard

An Excel dashboard that analyses a year of online sales for Vrinda Store, a fashion retailer selling through marketplaces like Amazon, Myntra and Flipkart, to find who buys, where they live, which channels bring the most sales and how to grow sales next year.

**Tools:** Microsoft Excel · Data Cleaning · Text Functions · PivotTables · Slicers · Charts
**Period covered:** January – December 2022

---

## Key Insights

- **Women drive the sales:** women account for about **64%** of sales, and men for about **36%**.
- **Adults are the biggest group:** adult customers are the largest age segment, and adult women alone make up about **54%** of orders.
- **Top 3 states by sales:** Maharashtra (about ₹29.9 lakh), Karnataka (about ₹26.5 lakh) and Uttar Pradesh (about ₹21.0 lakh).
- **Three channels dominate:** Amazon (35.5%), Myntra (23.4%) and Flipkart (21.6%) together bring in about **80%** of the business.
- **About 92% of orders are delivered**, and cancelled, refunded and returned orders together make up the remaining 8%.
- **Sales and orders peak early in the year** (around March) and then fall gradually towards the end of the year.

**Recommendation:** Target adult women in Maharashtra, Karnataka and Uttar Pradesh with ads, offers and coupons on Amazon, Myntra and Flipkart.

---

## Report Preview

| Dashboard | Summary Steps |
|:---:|:---:|
| ![Dashboard](Dashboard.png) | ![Summary Steps](summary%20steps.png) |

| Working Data | Raw Data |
|:---:|:---:|
| ![Working Data](workong%20data.png) | ![Raw Data](Raw%20data.png) |

---

## 1. Business Problem

Vrinda Store wants to understand its 2022 sales so it can plan for the next year. The key questions are:

- Which months and channels bring the most sales and orders?
- Who buys more: men or women, and which age groups?
- Which states contribute the most sales?
- How many orders are delivered, cancelled, returned or refunded?
- Where should the store focus its marketing to grow sales?

This workbook turns the raw order data into an interactive dashboard that answers these questions.

---

## 2. Dataset & Data Preparation

The raw data has one row per order, with these columns:

| Column | Description |
|---|---|
| Order ID, Cust ID | Order and customer identifiers |
| Gender, Age | Customer details |
| Date, Status | Order date and order status (Delivered, Cancelled, Refunded, Returned) |
| Channel | Sales channel (Amazon, Myntra, Flipkart, Ajio, Nalli, Meesho, Others) |
| SKU, Category, Size, Qty | Product details (categories include kurta, Set, Top, Western Dress, Blouse, Bottom, Ethnic Dress) |
| Amount | Sales amount |
| Ship City, State, Postal Code | Delivery location |
| B2B | Whether the order is business-to-business |

**Data cleaning**

1. Checked all columns for inconsistent data.
2. Standardised the Gender and Quantity (Qty) columns, which had inconsistent values (for example "W" instead of "Women" and "One" instead of "1").
3. Converted Ship City and Ship State to a standard text format using text functions.
4. Removed the Currency and Ship Country columns because they held only one value (INR and IN) throughout.
5. Checked for blank values. None were found (blanks would have been replaced with "NA").

**Data processing: custom columns created**

| Column | Purpose |
|---|---|
| Age Group | Groups customers into Teenager, Adult and Senior for demographic analysis |
| Month | Extracted from the order date for monthly trend analysis |

---

## 3. Workbook Sheets

### 3.1 Annual Report 2022 (Dashboard)

**What this sheet is for:** This is the main page and gives the full picture of the 2022 sales in one view. It shows how orders and sales moved month by month, how sales split between men and women, what happened to the orders (delivered, cancelled, returned or refunded), which states bring in the most sales, how orders differ by age group and gender, and which channels contribute most. The slicers on the left (Month, Channel and Category) filter every chart at once, so users can look at one month, one channel or one product category without any formulas.

**Key visuals**
- Orders vs Sales (monthly sales as columns, number of orders as a line)
- Sales: Men vs Women (pie chart)
- Order Status (pie chart)
- Top 5 States by sales
- Orders: Age vs Gender (column chart)
- Channels (share of sales by channel)
- Slicers: Month, Channel, Category

![Dashboard](Dashboard.png)

### 3.2 Summary Steps

**What this sheet is for:** This sheet documents the whole project in plain language. It lists the data cleaning steps, the custom columns that were created, the sample insights, and the final conclusion on how Vrinda Store can improve its sales. It lets anyone who opens the workbook understand what was done to the data and why, without having to ask.

![Summary Steps](summary%20steps.png)

### 3.3 Working Data

**What this sheet is for:** This is the cleaned data that every chart is built on. It keeps the raw columns that matter for the analysis, and adds the Age Group and Month columns, with consistent values for gender, quantity, city and state. The data is kept in one filtered table so the PivotTables behind each chart read from a single clean source.

![Working Data](workong%20data.png)

### 3.4 Raw Data

**What this sheet is for:** This is the original, untouched data, kept so the cleaning can be checked and repeated. It still contains the inconsistent values (for example gender entered as "W", quantity written as "One", cities in capital letters) and the single-value Currency and Ship Country columns that were removed later.

![Raw Data](Raw%20data.png)

### 3.5 Supporting PivotTable Sheets

Each dashboard chart has its own sheet with a PivotTable and chart behind it:

- **Channels:** share of sales by channel
- **Age n gender:** orders by age group and gender
- **Order status:** share of orders by status
- **Top 5 states:** the five states with the highest sales
- **Men vs Women:** sales split by gender
- **Orders vs Sales:** monthly orders and sales

---

## 4. Features

- Interactive dashboard with Month, Channel and Category slicers connected to every chart
- Combination chart comparing orders and sales by month
- Pie, column and bar charts built from PivotTables
- Data cleaning with text functions and standardisation of inconsistent values
- Custom columns for Age Group and Month
- A documented summary of steps, insights and recommendation

---

## 5. Skills Demonstrated

- Data cleaning and preparation in Excel
- PivotTables, slicers and combination charts
- Customer segmentation by gender, age group, state and channel
- Dashboard design and data storytelling
- Turning data into a business recommendation

---

## 6. Repository Structure

```
Vrinda Store Data Analysis/
├── Dashboard.png
├── summary steps.png
├── workong data.png
├── Raw data.png
└── README.md
```

---

## 7. How to Use

1. Download the Excel workbook (if shared) and open it in Microsoft Excel.
2. Go to the **Annual Report 2022** sheet.
3. Use the Month, Channel and Category slicers to filter the dashboard.
4. Open **Summary steps** to read the cleaning steps and conclusions, and the other sheets to see the PivotTables and data.

---

## 8. Author

**[Bhakti Kulkarni]**
Developer
LinkedIn: [-] · GitHub: [kbhakti2305](https://github.com/kbhakti2305)
