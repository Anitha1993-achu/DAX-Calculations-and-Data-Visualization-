# Power BI – DAX Calculations and Data Visualization
<img width="642" height="367" alt="Screenshot 2026-11-29 121546" src="https://github.com/user-attachments/assets/80432126-3c80-4f03-8f41-36861ea3b14f" />


## Project Overview
This project focuses on analyzing sales performance using **Power BI, DAX Calculations, and Data Visualization**. The main objective is to create calculated columns, measures, establish data model relationships, and develop an interactive sales performance dashboard to gain meaningful business insights.

## Dataset Description

The project uses three datasets:

### 1. List of Orders
- Order ID
- Order Date
- Customer Name
- City
- State

### 2. Order Details
- Order ID
- Category
- Sub-Category
- Quantity
- Amount
- Profit

### 3. Sales Target
- Category
- Month of Order Date
- Target

## 1. DAX Calculations

### Calculated Columns

**1. Category Type**

Combines Category and Sub-Category into a single column.

```dax
Category Type =
'Order Details'[Category] & " - " &
'Order Details'[Sub-Category]
```

**2. Revenue per Order**

Calculates revenue using Amount and Quantity.

```dax
Revenue per Order =
'Order Details'[Amount] *
'Order Details'[Quantity]
```

**3. Sales Category**

Categorizes sales into Above Average and Below Average.

```dax
Sales Category =
IF(
    'Order Details'[Amount] >
    AVERAGE('Order Details'[Amount]),
    "Above Average",
    "Below Average"
)
```

## 2. DAX Measures

**1. Order Count**

```dax
Order Count =
DISTINCTCOUNT('Order Details'[Order ID])
```

**2. Average Profit in Delhi**

```dax
Average Profit in Delhi =
CALCULATE(
    AVERAGE('Order Details'[Profit]),
    'List of Orders'[City] = "Delhi"
)
```

**3. Total Sales**

```dax
Total Sales =
SUM('Order Details'[Amount])
```

**4. YTD Sales**

```dax
YTD Sales =
TOTALYTD(
    [Total Sales],
    'Calendar'[Date]
)
```

A Calendar table was created using DAX with Year, Month Number, Month Name, Quarter, and Day columns.

Calendar = 
ADDCOLUMNS (
   ##### CALENDAR (MIN ('List of Order'[Order Date]), MAX ('List of Order'[Order Date])),
   ##### "Year", YEAR([Date]),
   ##### "Month Number", MONTH([Date]),
   ##### "Month Name", FORMAT([Date], "MMMM"),
   ##### "Short Month", FORMAT([Date], "MMM"),
  ##### "Quarter", "Q" & FORMAT([Date], "Q"),
   ##### "Day", DAY([Date]),
   ##### "Day Name", FORMAT([Date], "DDDD"),
   ##### "Day Name", FORMAT([Date], "DDDD"),
   ##### "Day Number", WEEKDAY([Date]),
   ##### "Week Number", WEEKNUM([Date],1),
   ##### "Year-Month", FORMAT([Date], "YYYY-MM")
)

## 3. Data Visualization

The following visualizations were created in Power BI:

1. **Sales Target Achievement by Category** – Clustered Column Chart to compare actual sales with sales targets.
2. **Max Profit Margin by Sub-Category** – Donut Chart to analyze maximum profit margins.
3. **Monthly Sales Trend** – Line Chart to identify monthly sales trends.
4. **Comparison of Profit and Quantity by Sub-Category** – Scatter Chart to analyze the relationship between profit and quantity.
5. **Comparison of Total Sales Amount and Target** – Card visuals to display total sales and sales targets.
6. **Sales Performance Matrix** – Matrix visual to compare sales and targets by category and month.
7. **Geographic Sales Analysis** – Map visual to analyze sales across different cities.
8. **Sales Distribution by Sub-Category** – Treemap to represent sales distribution across categories and sub-categories.
9. **Order Count Analysis by State** – Funnel Chart to analyze order counts across different states.

## 4. Data Model Relationships

Established relationships between the three datasets and Calendar table to support accurate filtering and analysis.

- List of Orders and Order Details are connected using Order ID.
- Calendar and List of Orders are connected using Order Date.
- Sales Target is connected through the relevant Category and Month fields.

## Tools & Technologies Used

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- Data Visualization
- Interactive Charts and Reports

## Conclusion

This project helped develop practical knowledge of DAX calculations, calculated columns, measures, calendar tables, data modeling, and Power BI visualizations. The final dashboard provides a clear overview of sales performance, profitability, target achievement, and geographical sales distribution, supporting better business analysis and decision-making.
