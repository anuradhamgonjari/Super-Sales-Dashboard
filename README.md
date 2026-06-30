1. Project Overview: 

The SuperStore Sales Performance Dashboard is an interactive Retail Analytics solution developed using Power BI. The dashboard provides insights into sales performance, customer segments, product trends, regional analysis, and year-over-year growth to support data-driven business decisions.

2. Business Objectives:

Monitor overall sales performance using key KPIs.
Analyze monthly and quarterly sales trends.
Identify top-performing products and categories.
Compare regional and customer segment performance.
Track YoY sales growth.

3. Dashboard Features:

KPI Metrics
Total Sales
Total Orders
Average Order Value
Sales Growth %
Monthly Sales Trend
Quarterly Sales Performance
Category Analysis
Top 10 Products
Segment Analysis
Regional Sales Performance

4. Data Model:

Date_Table
      |
      | 1 : *
      |
SuperStore_Sales

Relationship:

Date_Table[Date] → SuperStore_Sales[Order Date]

5. Key DAX Measures:

Total Sales =
SUM(SuperStore_Sales[Sales])

Average Order Value =
DIVIDE(
    [Total Sales],
    [Total Orders],
    0
)

Sales Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales],
    0
)

6. Dashboard Preview:

<img width="1302" height="732" alt="image" src="https://github.com/user-attachments/assets/414905dc-0201-4261-a0bf-e5aa7dd4603c" />





