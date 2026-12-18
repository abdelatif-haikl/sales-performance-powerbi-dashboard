# Sales Performance Dashboard — Power BI

![Sales Performance Dashboard](dashboard-preview.png)

A Power BI dashboard that answers one question: where do sales and profit actually come from, by item and by state?

## What it shows
- KPI cards for total sales, COGS, profit, and profitability
- Top 10 items by sales, ranked in descending order
- Sales and profit trend by month
- Sales by state, ranked so the strongest markets are visible first
- Slicers for customer, buying group, city, and employee, so any segment can be isolated in seconds

## Model
Star schema: one fact table for sales, with dimension tables for customer, city, employee, date, and stock item. Measures are written in DAX, including total sales, profit, COGS, profitability, and quantity.

## Headline numbers
- Total sales: 20M
- COGS: 9.96M
- Profit: 9.92M
- Profitability: 49.9%

## Tools
Power BI, DAX, Power Query, star-schema data modeling.

## Author
Abdelatif Mohamed Haikl — Data Analyst (SQL, Power BI, Excel).
