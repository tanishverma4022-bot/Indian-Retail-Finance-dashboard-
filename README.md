Indian-Retail-Finance-dashboard-Indian Retail Finance Dashboard

A two-page Power BI project exploring sales and profitability in an Indian retail practice dataset. The report focuses on financial performance and makes it easy to compare results by month, state, product category, and sub-category.

> **Portfolio project:** The dataset is public practice data. It is not audited company data, and its results should not be presented as actual company financials.

 Dashboard pages

1. Financial Overview

- Total sales, total profit, profit margin, and distinct order count
- Monthly sales and estimated cost trend
- Sales mix by category
- Monthly profit and category profit comparison
- Slicers for state, category, and month

 2. Profitability Analysis

- Profit by state
- Profit by sub-category
- Profit margin by category
- The same summary KPIs and slicers, so results can be explored interactively

 Dataset

The report uses 1,500 line-item records from the public [Indian E-Commerce Sales Analysis dataset](https://github.com/AtharvaZalkikar/indian-ecommerce-sales-analysis), covering April 2018 to March 2019. The data has 500 distinct order IDs and includes:

| Field | Description |
| --- | --- |
| Order ID, Order Date | Order identifier and transaction date |
| CustomerName | Customer name in the practice dataset |
| State, City | Indian customer location |
| Amount, Profit | Sales amount and reported profit, in rupees |
| Quantity | Units recorded on the line item |
| Category, Sub-Category | Product group and product type |

The project adds a **Month** field for trend analysis and estimates **Cost = Amount − Profit**. This is a derived analytical value, not a separately reported cost figure.

Key measures

- **Revenue:** Sum of `Amount`
- **Total Profit:** Sum of `Profit`
- **Total Cost:** Sum of `Cost` (derived as revenue less reported profit)
- **Margin:** Total Profit divided by Revenue
- **Orders:** Distinct count of `Order ID`
- **Units:** Sum of `Quantity`
- **Average Order Value:** Revenue divided by distinct orders

The current unfiltered totals are ₹4,31,502 sales, ₹23,955 profit, 5.6% profit margin, and 500 orders.

Open the project

1. Download or clone this repository.
2. Open `Indian Retail Finance.pbix` in Power BI Desktop.
3. If you open the PBIP project instead, keep the report, semantic model, and `Indian_Retail_Sales.csv` in their current relative locations.
4. Use the slicers on either page to explore the report.

Files

- `Indian Retail Finance.pbix` — ready-to-open Power BI report
- `Indian Retail Finance.pbip` — Power BI project entry point
- `Retail.Report/` — report definition
- `Retail.SemanticModel/` — semantic model definition and local Power BI cache
- `Indian_Retail_Sales.csv` — dataset used by the project

Tools

- Microsoft Power BI Desktop
- CSV dataset
- DAX measures and Power Query (M)


Dataset source: [AtharvaZalkikar/indian-ecommerce-sales-analysis](https://github.com/AtharvaZalkikar/indian-ecommerce-sales-analysis). Please check the source repository for its license and attribution requirements before redistributing the data.
