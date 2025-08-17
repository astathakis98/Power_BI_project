# 📊 Global Electronics Retailer - Power BI Dashboard

This project analyzes sales, quantity, and gross profit performance of a **global electronics retailer** from 2016–2021.  
The dashboard provides insights into **year-to-date (YTD), prior-year-to-date (PYTD), and year-over-year (YoY) growth**, broken down by age group, country, product category, and sales channel (online vs. physical).

## 🚀 Features

- **Dynamic Metric Selection**  
  Switch between *Sales, Quantity,* and *Gross Profit* with a single button.

- **YTD vs PYTD Analysis**  
  Compare current year vs. previous year performance.

- **YoY Growth Metrics**  
  Both absolute and percentage change displayed.

- **Demographic Insights**  
  Breakdown of sales by age group.

- **Category & Country Performance**  
  Bar charts comparing YTD vs PYTD.

- **Channel Analysis**  
  Online vs Physical sales over time (line chart + % stacked version).

- **Dynamic Titles**  
  Titles adjust automatically to selected metric & year (e.g., *Sales 2018 vs 2017*).

## 📸 Dashboard Preview

**2018 Sales**
![Sales](Screenshots/Sales.png)
**2017 Gross Profit**
![Gross Profit Visualization](Screenshots/Gross_Profit.png)
**2019 Quantity**
![Quantity View](Screenshots/Quantity.png)
**Model View**
![Model View](Screenshots/Model_View.png)

## 🛠️ Tech Stack

- **Power BI** for data modeling, DAX calculations, and visualization
- **DAX** for custom measures:
  - YTD / PYTD
  - YoY Growth (% and Absolute)
  - Dynamic Titles

## 📈 Key DAX Measures

Examples:
```DAX
YTD =
TOTALYTD([Selected Metric], dim_date[Date])

YoY Growth % =
DIVIDE([YTD] - [PYTD], [PYTD])

Report_Title =
SELECTEDVALUE('Metric Selector'[Metric]) &
" Performance " & SELECTEDVALUE(dim_date[Year]) &
" | Global Electronics Retailer"

