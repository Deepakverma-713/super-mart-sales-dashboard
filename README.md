🛒 Super Mart Sales Dashboard (Power BI)

An end-to-end Power BI project analyzing retail sales performance for a superstore — from raw CSV to a clean data model to an interactive two-page report with built-in sales forecasting.

📌 Project Summary

This project covers the full Power BI workflow:
Extract & clean order-level retail data using Power Query
Model the data with a DAX calculated column and a DAX calculated table
Visualize sales, profit, and delivery performance across an executive dashboard
Forecast sales 15 days into the future using Power BI's native forecasting analytics
Tools used: Power BI Desktop, Power Query (M), DAX

🗂️ Dataset

Single CSV, one row per order line item:
Field	Description
Order ID / Row ID	Unique order and line-item identifiers
Order Date / Ship Date	When the order was placed and shipped
Ship Mode	Shipping method (Standard, First, Second Class, etc.)
Customer ID / Customer Name / Segment	Customer identity and segment
Country / City / State / Region	Order geography
Product ID / Category / Sub-Category / Product Name	Product hierarchy
Sales / Quantity / Profit	Core financial and volume metrics
Returns	Whether the order was returned
Payment Mode	How the customer paid
Full field-level notes: `docs/data-dictionary.md`

🧹 Data Preparation (Power Query)

Promoted headers and explicitly typed every column (dates → Date, Sales/Profit → decimal Number, Quantity → whole number)
Removed unused index/helper columns left over from the source export
Replaced `#N/A` text values in the `Returns` column with `0` so they wouldn't break aggregations downstream

🧮 Data Model

Fact table: `SuperStore_Sales_Dataset` — one flat table holding all order-level metrics and dimensions
Calculated column:
```dax
  Avg_delivery = DATEDIFF('SuperStore_Sales_Dataset'[Order Date], 'SuperStore_Sales_Dataset'[Ship Date], DAY)
  ```
Per-order delivery time in days, aggregated on a KPI card.
Calculated table:
```dax
  Salesforecast = SUMMARIZE(
      'SuperStore_Sales_Dataset',
      'SuperStore_Sales_Dataset'[Order Date],
      "Total sales", SUM('SuperStore_Sales_Dataset'[Sales])
  )
  ```

Pre-aggregates total sales per date into a clean time series, purpose-built to feed the forecast visual.
Power BI's auto-generated Date tables provide Year/Quarter/Month/Day drill-down on Order Date and Ship Date.

📊 Report Pages
Page 1 — Sales & Profit Overview
KPI cards: Total Sales, Total Quantity, Total Profit, Average Delivery (days)
Sales by Category, Sub-Category, and Ship Mode (bar charts)
Sales & Profit trend over time (stacked area charts)
Sales & Profit by State (map)
Sales by Segment, Payment Mode, and Region (donut charts)
Region slicer for interactive filtering

https://github.com/Deepakverma-713/super-mart-sales-dashboard/blob/main/page-1.png

Page 2 — Sales Forecast (15-Day Forecast)
Two line charts using Power BI's built-in forecasting analytics (exponential smoothing with confidence interval)
Sales by State (bar chart) for regional context

🚀 How to Explore This Project

Download `super-mart_sales_dashboard.pbit`
Open it in Power BI Desktop (free)
When prompted, point it to the CSV in `data/`
Explore both report pages and interact with the Region slicer

🔮 Future Enhancements

Convert implicit (auto-sum) aggregations into explicit DAX measures (Total Sales, Profit Margin %, YoY Growth)
Normalize the flat fact table into a proper star schema (separate Customer, Product, and Geography dimension tables)
Replace auto date/time tables with one shared, manually-built Date dimension
Add a Returns Rate KPI and dedicated returns-analysis visual
Add Profit Margin % as a measure and visual
Upgrade forecasting to a Python/R model (e.g., Prophet) that accounts for seasonality and promotions
Add row-level security (RLS) for region-based access control
Publish to Power BI Service with scheduled data refresh.
