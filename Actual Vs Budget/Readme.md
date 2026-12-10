# Actual vs Budget Analysis | Excel

A simple Excel workbook that compares planned spending (budget) with actual spending for 2026, by office, department and subcategory, and calculates the variance and variance % so over- and under-spending is easy to see.

**Tools:** Microsoft Excel · PivotTables · Slicers · Lookup Functions
**Period covered:** January – April 2026

**Variance = Actuals − Budget.** These are expense budgets, so a positive variance means overspending and a negative variance means spending below budget.

---

## Key Takeaways

- Total actual spending was **9,07,774** against a budget of **9,05,200**, so spending was **0.3% over budget** overall.
- **Marketing** was the largest overspend by value (+3,995, +1.4%), while **Human Resources** (−1.0%) and **Operations** (−1.4%) came in under budget.
- At subcategory level, **Cloud Services** was the biggest overspend (+2.8%) and **Recruitment** the biggest underspend (−3.8%).

---

## 1. Actual vs Budget Calculation

![Actual vs Budget Calculation](Actual%20vs%20budget%20calculation.png)

A PivotTable that compares budget and actual amounts by department and subcategory, with variance and variance %. Slicers for Month, Region and Office Name let users filter the numbers instantly.

---

## 2. Final Data (Actual vs Budget)

![Final Data](Final%20Data%20-%20actual%20vs%20budget.png)

The combined table behind the PivotTable. Each row holds the budget, actual amount and variance for one month, office, department and subcategory, with the office name, region and country added.

---

## 3. Actuals by Month Data

![Actuals by Month Data](Actuals%20by%20month%20data.png)

The source table of actual spending by month, office, department and subcategory. It provides the Actuals Amount column.

---

## 4. Budget Data

![Budget Data](Budget%20data.png)

The source table of planned spending for the same month, office, department and subcategory combinations. It provides the Budget Amount column.

---

## 5. Office Lookup Data

![Office Lookup Data](office%20look%20up%20data.png)

A small lookup table that maps each Office ID to its office name, region and country. It is used to add location details to the combined data.

---

## How It Works

1. Budget and actuals are matched on Month, Office ID, Department and Subcategory.
2. The office lookup adds the office name, region and country.
3. Variance is calculated as Actuals − Budget, and Variance % as Variance ÷ Budget.
4. A PivotTable with slicers summarises the results.

---

## Repository Structure

```
Actual Vs Budget/
├── Actual vs budget calculation.png
├── Final Data - actual vs budget.png
├── Actuals by month data.png
├── Budget data.png
├── office look up data.png
└── README.md
```

---

**Author:** [Bhakti Kulkarni] · [GitHub](https://github.com/kbhakti2305)
