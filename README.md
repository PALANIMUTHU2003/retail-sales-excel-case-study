# Retail Sales Analysis: Excel Case Study

An end-to-end data analytics case study on 4,310 retail orders (2020–2024), cleaned down to 4,200 orders and analysed in Excel.

## Business Questions
1. Which regions, cities and categories drive sales and profit?
2. Which products sell a lot but earn low margin?
3. Do higher discounts increase quantity or just reduce profit?
4. Where are return rate and satisfaction worst?
5. Does shipping time affect satisfaction or returns?
6. How do sales trend over time, and which segments matter?

## Pivot Charts
![Pivot Charts](pivot%20charts.png)

## What I Did
- **Cleaning (Power Query):** Removed 30 empty rows and 80 duplicates, standardized gender, status and dates, set impossible values to blank, and kept unusual values unchanged and documented. Every step is recorded in the Cleaning_Log sheet.
- **Helper Columns:** Year, Month, Profit Margin %, Return Flag, Age Group and Discount Band.
- **Analysis:** 6 PivotTables, one for each business question.
- **Visualisation:** PivotCharts to present key findings and business trends.

## Key Findings
- Electronics accounts for 59% of sales but only 39% of profit (12.3% margin).
- Beauty, Books and Clothing have the best margins (36–45%) but only 7% of sales.
- Discounts do not increase order size (average quantity is 5.3–5.65 across every discount band).
- Return rate is 14.6%; satisfaction is approximately 3.0/5 and does not change with shipping speed.
- 8 orders with quantity 999 account for 12% of sales and distort region and year rankings.

## Pivot Tables
![Pivot Tables](pivot%20table.png)

## Limitations
- `sales_amount` is used as reported; it does not equal quantity × price × discount.
- Cancelled and Pending orders are included in totals.
- Currency is assumed to be Indian Rupees (INR).

## Files
- `Retail_Sales_Case_Study.xlsx`: Complete analysis workbook (Raw_Data, Clean_Data, Cleaning_Log, Analysis, Dashboard and Insights).
- `retail_datasets - org.xlsx`: Original retail dataset used for the analysis.
- `pivot charts.png`: PivotCharts screenshots.
- `pivot table.png`: PivotTables screenshots.

## Tools
Excel, Power Query, PivotTables, PivotCharts, Slicers.

## Data Source
Original retail dataset included in this repository: `retail_datasets - org.xlsx`.
