# DAX Measures

All measures used in `retail_store_dashboard.pbix`. The model is a star schema with one fact table (`Fact Sales`) and four dimension tables (`Dim Customer`, `Dim Product`, `Dim Store`, `Dim Calendar`).

## 1. Basic Measures
Simple aggregations over the fact and dimension tables.

```dax
-- Sum of all sales
Total Sales = SUM('Fact Sales'[Sales])

-- Average sales value per row
Average Sales = AVERAGE('Fact Sales'[Sales])

-- Sum of all profit
Total Profit = SUM('Fact Sales'[Profit])

-- Highest profit value
Max Profit = MAX('Fact Sales'[Profit])

-- Lowest profit value
Min Profit = MIN('Fact Sales'[Profit])

-- Total units sold
Total Quantity = SUM('Fact Sales'[Quantity])

-- Count of order IDs
Total Orders = COUNTA('Fact Sales'[OrderID])

-- Count of customer IDs in the sales table
Total Customer = COUNTA('Fact Sales'[CustomerID])

-- Count of product IDs in the product table
Total Product = COUNTA('Dim Product'[ProductID])

-- Highest cost price
Max CostPrice = MAX('Fact Sales'[CostPrice])

-- Highest unit (selling) price
Max SellingPrice = MAX('Fact Sales'[UnitPrice])
```

## 2. Row-by-Row Calculations (Iterator Functions)
Measures using SUMX and AVERAGEX to calculate row by row before aggregating (18% tax).

```dax
-- Unit price plus 18% tax, summed over every row
Total unit Price(18%) =
SUMX('Fact Sales',
('Fact Sales'[UnitPrice]*0.18)
+
('Fact Sales'[UnitPrice]))

-- 18% tax on unit price, summed over every row
Total Tax (unit price) =
SUMX('Fact Sales',
'Fact Sales'[UnitPrice]*0.18)

-- Sales minus cost (including 18% tax on cost), summed over every row
Total Profit(18%) =
SUMX('Fact Sales',
('Fact Sales'[Sales])
-
(('Fact Sales'[CostPrice]*'Fact Sales'[Quantity]*0.18)+('Fact Sales'[CostPrice]*'Fact Sales'[Quantity])))

-- Row-by-row profit, averaged
Average Profit =
AVERAGEX('Fact Sales',('Fact Sales'[Sales])
-
('Fact Sales'[CostPrice]*'Fact Sales'[Quantity]*0.18)
+
('Fact Sales'[CostPrice]*'Fact Sales'[Quantity]))
```

## 3. Filtered Measures (CALCULATE)
Measures that apply a fixed filter using CALCULATE.

```dax
-- Total sales for BrandA only
Total Sales (BrandA) =
CALCULATE([Total Sales],'Dim Product'[Brand]="BrandA")

-- Total sales for the South region
Total Sales(South) =
CALCULATE([Total Sales],'Dim Customer'[Region]="South")

-- Total profit for Kolkata
Total Profit (Kolkata) =
CALCULATE([Total Profit],'Dim Customer'[City]="Kolkata")

-- Customer count for Bangalore
Total customers(Banglore) =
CALCULATE([Total Customer],'Dim Customer'[City]="Bangalore")

-- Product count in the Beauty category
Total Products(Beauty segment) =
CALCULATE([Total Product],'Dim Product'[Category]="Beauty")

-- Largest quantity sold in Electronics
Maximum Quantity (Electronics) =
CALCULATE(MAX('Fact Sales'[Quantity]),'Dim Product'[Category]="Electronics")

-- Total units sold in Electronics
Total Quantity (Electronics) =
CALCULATE(SUM('Fact Sales'[Quantity]),'Dim Product'[Category]="Electronics")

-- Highest unit price in Beauty
Maximum Unit Price(Beauty) =
CALCULATE(MAX('Fact Sales'[UnitPrice]),'Dim Product'[Category]="Beauty")
```

## 4. Filter Context and Percentage of Total
Measures using ALL, REMOVEFILTERS and ALLEXCEPT to control filter context and calculate shares.

```dax
-- Grand total of sales, ignoring every filter
Total Sales(ALL) =
CALCULATE([Total Sales],ALL())

-- Total sales ignoring product filters
Total sales(ALL Product) =
CALCULATE([Total Sales],ALL('Dim Product'))

-- Share of total sales
% Sales category =
DIVIDE([Total Sales],[Total Sales(ALL)])

-- Total profit ignoring product filters
Total Profit(ALL) =
CALCULATE([Total Profit],ALL('Dim Product'))

-- Share of total profit
% Profit category =
DIVIDE([Total Profit],[Total Profit(ALL)])

-- Share of profit with the product filter removed
% Profit Cat(remove filter) =
DIVIDE([Total Profit], CALCULATE([Total Profit],REMOVEFILTERS('Dim Product')))

-- Share of quantity sold by each store
% Qty Store =
DIVIDE([Total Quantity],CALCULATE([Total Quantity],ALL('Dim Store')))

-- Each brand's share of total sales
% Sales Brand =
DIVIDE([Total Sales],
CALCULATE([Total Sales],REMOVEFILTERS('Dim Product'[Brand])))

-- Each city's share of total profit
% Profit city =
DIVIDE([Total Profit],
CALCULATE([Total Profit],REMOVEFILTERS('Dim Customer'[City])))

-- Total sales keeping only the Region filter
Total Sales(AE) =
CALCULATE([Total Sales],
ALLEXCEPT('Dim Customer','Dim Customer'[Region]))
```

## 5. Period-to-Date with CALCULATE (DATESYTD / DATESMTD / DATESQTD)
Running totals since the start of the year, month or quarter.

```dax
-- Sales
DatesYTD(Sales) = calculate([Total Sales],DATESYTD('Dim Calendar'[Date]))
DatesMTD(Sales) = calculate([Total Sales],DATESMTD('Dim Calendar'[Date]))
DatesQTD(Sales) = calculate([Total Sales],DATESQTD('Dim Calendar'[Date]))

-- Profit
DatesYTD(Profit) = calculate([Total Profit],DATESYTD('Dim Calendar'[Date]))
DatesMTD(Profit) = calculate([Total Profit],DATESMTD('Dim Calendar'[Date]))
DatesQTD(Profit) = calculate([Total Profit],DATESQTD('Dim Calendar'[Date]))

-- Quantity
DatesYTD(qty) = calculate([Total Quantity],DATESYTD('Dim Calendar'[Date]))
DatesMTD(qty) = calculate([Total Quantity],DATESMTD('Dim Calendar'[Date]))
DatesQTD(qty) = calculate([Total Quantity],DATESQTD('Dim Calendar'[Date]))
```

## 6. Period-to-Date with Shortcuts (TOTALYTD / TOTALMTD / TOTALQTD)
The same running totals using the dedicated time-intelligence functions.

```dax
-- Sales
Totalytd(Sales) = TOTALYTD([Total Sales],'Dim Calendar'[Date])
Totalmtd(Sales) = TOTALMTD([Total Sales],'Dim Calendar'[Date])
Totalqtd(Sales) = TOTALQTD([Total Sales],'Dim Calendar'[Date])

-- Profit
Totalytd(Profit) = TOTALYTD([Total Profit],'Dim Calendar'[Date])
Totalmtd(Profit) = TOTALMTD([Total Profit],'Dim Calendar'[Date])
Totalqtd(Profit) = TOTALQTD([Total Profit],'Dim Calendar'[Date])

-- Quantity
Totalytd(Qty) = TOTALYTD([Total Quantity],'Dim Calendar'[Date])
Totalmtd(Qty) = TOTALMTD([Total Quantity],'Dim Calendar'[Date])
Totalqtd(Qty) = TOTALQTD([Total Quantity],'Dim Calendar'[Date])
```

## 7. Previous Period Comparisons
Values for the previous year, month or quarter, used for comparisons.

```dax
-- Sales
PY(Sales) = calculate([Total Sales],PREVIOUSYEAR('Dim Calendar'[Date]))
PM(Sales) = calculate([Total Sales],PREVIOUSMONTH('Dim Calendar'[Date]))
PQ(Sales) = calculate([Total Sales],PREVIOUSQUARTER('Dim Calendar'[Date]))

-- Profit
PY(Profit) = calculate([Total Profit],PREVIOUSYEAR('Dim Calendar'[Date]))
PM(Profit) = calculate([Total Profit],PREVIOUSMONTH('Dim Calendar'[Date]))
PQ(Profit) = calculate([Total Profit],PREVIOUSQUARTER('Dim Calendar'[Date]))

-- Quantity
PY(Qty) = calculate([Total Quantity],PREVIOUSYEAR('Dim Calendar'[Date]))
PM(Qty) = calculate([Total Quantity],PREVIOUSMONTH('Dim Calendar'[Date]))
PQ(Qty) = calculate([Total Quantity],PREVIOUSQUARTER('Dim Calendar'[Date]))
```