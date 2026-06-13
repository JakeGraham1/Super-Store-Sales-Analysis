## Superstore Sales Analysis (SQL + Python)

I analysed a retail superstore dataset using SQL (SQLite) and Python to extract 
business insights across regions, product categories and time periods.

**Tools used:** Python, pandas, SQLite, matplotlib

**Key findings:**

| Metric | Result |
|--------|--------|
| Top region by sales | West ($710,219) |
| Top category by sales | Technology ($827,455) |
| Highest avg order value | Copiers ($2,215 per order) |
| Sales growth 2015–2018 | $479,856 → $722,052 (+50%) |

- The West region outperformed all others in total revenue
- Technology led by total sales despite fewer orders than Office Supplies, 
  indicating higher average order value
- Copiers and Machines generate the highest revenue per order despite low 
  order volumes — classic low-volume, high-value product behaviour
- Sales grew consistently year-on-year, with a 50% increase from 2015 to 2018

![Superstore Analysis](superstore_analysis.png)

**What I learned:** Combining SQL queries with Python and pandas for real-world 
data cleaning, business analysis and visualization. Also handled messy 
mixed-format date data — a common real-world data quality challenge.