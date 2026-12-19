# Retail Store Sales Dashboard (Power BI)

## Overview
An interactive Power BI report built on a retail sales dataset of about 5,000 orders and 200 products. The project models the data as a star schema, cleans it with Power Query, and uses DAX to create KPIs, percentage-contribution measures and time-intelligence analysis (YTD, QTD, MTD and previous year, quarter and month comparisons). The report lets users explore sales, profit, orders and customers by region, city, brand, category and store.

## Business Questions
- What are the total sales, profit, orders, customers and products?
- Which regions, cities, brands and stores contribute the most to sales and profit?
- How much does each brand contribute as a % of total sales?
- How do customers split across value categories?
- How do sales and profit trend over years, quarters and months compared with the previous period?
- Which products sell the most?

## Dataset and Data Model
- **Size:** about 5,000 orders, 200 products
- **Model:** star schema with one fact table and four dimension tables

| Table | Type | Key fields |
|---|---|---|
| Fact Sales | Fact | Sales, Profit, Quantity, Orders |
| Dim Customer | Dimension | Customer, Region, City |
| Dim Product | Dimension | ProductID, Category, Brand |
| Dim Store | Dimension | StoreID |
| Dim Calendar | Dimension | Year, Quarter, Month |

## Approach
1. **Cleaned and transformed the data** in Power Query.
2. **Built the data model** by connecting the fact table to the Customer, Product, Store and Calendar dimension tables.
3. **Wrote DAX measures** for KPIs, filtered measures, customer categories and percentage contribution.
4. **Added time intelligence** with YTD, QTD and MTD measures and previous-period comparisons (PY, PQ, PM) for Sales, Profit and Quantity.
5. **Designed the report** with KPI cards, slicers and charts across multiple pages.

## Key Insights
- **Overall:** 49.64M in total sales and 11.23M in profit, a profit margin of about 22.6%, from 5K orders and 200 products.
- **South dominates sales:** South generated 20.5M, about 41% of total sales, which is roughly double West (10.1M), North (9.6M) or East (9.5M).
- **South also leads profit growth:** its cumulative profit reaches about 1.1M by December, while the other regions end between about 0.5M and 0.65M.
- **Brand contribution:** BrandD has the largest share of sales (26.43%), followed by BrandE (21.45%) and BrandA (19.98%). BrandC has the smallest share (15.45%).
- **Profit is spread evenly across cities:** each of the five cities contributes between 18.8% and 21.3% of total profit, so no single city carries the business.
- **Customer mix:** 4,642 of 5,000 customers (about 93%) fall into the Elite category, 348 are Medium value and only 10 are Low value.
- **No product dominates:** the top 10 products each have sales of about 0.36M to 0.49M, and the best seller (P50) makes up only about 1% of total sales.
- **Year over year:** yearly sales stay within a narrow band of about 12.3M to 12.6M, peaking in 2023 and declining in later years. Quarterly sales peak in the third quarter, at about 3.4M.

## Recommendations
- Study what works in the South region and apply it to West, North and East.
- Review BrandC, which has the lowest sales share, and double down on BrandD and BrandE.
- Look into why yearly sales have declined since their 2023 peak.

## DAX Measures
| Group | Examples |
|---|---|
| KPIs | Total Sales, Total Profit, Total Orders, Total Customer, Total Product, Average Sales |
| Customer segmentation | Customer Category (Elite, Medium Value, Low Value) |
| Filtered measures (CALCULATE) | Total Sales (BrandA), Total Sales (South), Total Profit (Kolkata) |
| % contribution | % Sales Category, % Profit Category, % Sales Brand, % Profit City, % Qty Store, Total Sales (ALL) |
| Time intelligence | YTD, QTD and MTD for Sales, Profit and Quantity |
| Previous period | PY, PQ and PM for Sales, Profit and Quantity |

## Report Pages
| Page | Purpose |
|---|---|
| Overview | KPI cards, Total Sales by Region, Sales of Brand by Store, Customer Category table, Total Profit by City, % Sales by Brand and slicers |
| Time series Analysis | Current Year vs Previous Year sales, Profit by Month by Region, Current Quarter vs Previous Quarter sales, Top 10 Products and slicers |
| Chart_1 | Sales by region and profit by city charts |
| Filter_to_Row_1, Filter_to_Row_2 | % contribution measures by category, brand, city and store |
| Time_I_A_1, 2, 3 | YTD, QTD, MTD and previous-period measures for Sales, Profit and Quantity |

**Slicers:** Year, Category, Brand, City, Store ID, Region

## Tools and Skills Used
- Power BI Desktop
- Power Query (data cleaning and transformation)
- DAX (CALCULATE, percentage of total, time intelligence)
- Data modeling (star schema)
- Data visualization and KPI design

## Preview
![Overview](images/01_overview.png)
![Time Series Analysis](images/02_time_series_analysis.png)
![Charts](images/03_charts.png)
![Data Model](images/04_data_model.png)

## Files
- `Retail_Store.pbix`: the full Power BI report

## How to Use
1. Download `Retail_Store.pbix`.
2. Open it in Power BI Desktop (free from Microsoft).
3. Use the slicers on the Overview and Time series Analysis pages to explore the data.

## Author
**Neha Mohan K**
[LinkedIn](https://linkedin.com/in/neha-mohan-k) | nehavishakam2005@gmail.com
