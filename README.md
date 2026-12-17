# ShopSmart E-Commerce SQL Mini Project

## Project Overview
This project analyses a sample e-commerce database for ShopSmart using MySQL. It explores customer activity, orders, products, sales performance, payment methods and order cancellations. The objective is to practise SQL analysis and turn query results into practical business observations and recommendations.

## Business Objective
The analysis is designed to identify key customers and products, understand category-level revenue contribution, examine customer order behaviour, measure cancellations and identify the city with the highest net sales.

## Database Structure
| Table | Rows / structure | Purpose |
|---|---:|---|
| customers | 20 rows | Customer details |
| products | 15 rows | Product, category and pricing details |
| orders | 50 rows | Order date, status, customer and payment details |
| order_items | Multiple rows per order | Products, quantities, unit prices and discounts |

### Relationships
- customers.CustomerID → orders.CustomerID
- orders.OrderID → order_items.OrderID
- products.ProductID → order_items.ProductID

## Business Calculations
- Gross Amount = Quantity × UnitPrice
- Discount Amount = Gross Amount × DiscountPct / 100
- Net Sales = Gross Amount − Discount Amount
- Profit = Net Sales − (Quantity × UnitCost)

## Tools
- MySQL
- MySQL Workbench

## SQL Concepts Demonstrated
1. Basic SQL filtering, sorting, pattern matching and distinct values
2. Aggregate functions with GROUP BY and HAVING
3. Joins across customer, order, order-item and product tables
4. Subqueries
5. Common Table Expressions (CTEs)
6. Window functions: RANK(), ROW_NUMBER() and LAG()
7. Views
8. Stored procedure calls and parameters
9. Index creation and query-plan inspection with EXPLAIN

## Business Questions Addressed
The project includes 55 SQL tasks. The final business questions examine the top five customers by net sales; highest-selling product and category; high-frequency, low-value customers; frequently sold, low-revenue products; cancellation rate; most-used payment method; highest-sales city; and business insights and recommendations.

## Key Business Findings
1. **Electronics revenue concentration:** Electronics contributes ₹27,55,120, approximately 82.6% of total net sales.
2. **Sales volume and revenue leaders differ:** Backpack has the highest sales quantity at 39 units, while Laptop Pro 14 records the highest net sales at ₹11,58,000.
3. **Order cancellations:** 7 out of 50 orders are recorded as cancelled, giving a cancellation rate of 14%.

These are findings documented in the SQL project and describe the sample dataset only.

## Business Problems Identified
- **Category concentration risk:** With approximately 82.6% of net sales coming from Electronics, a decline in demand or a supply disruption in that category could materially affect revenue.
- **Volume does not always translate into revenue:** Some products sell in relatively high quantities but contribute comparatively lower net sales. Product performance should be assessed using both volume and revenue.

## Business Recommendations
1. **Grow other product categories:** Use targeted promotions, product bundles and relevant offers to encourage sales in categories such as Stationery, Lifestyle and Bags.
2. **Investigate and reduce cancellations:** Review cancellation reasons, including stock availability, payment issues and delivery delays. Improve inventory accuracy, delivery information and order-status communication.

## How to Run the Project
1. Open MySQL Workbench or another MySQL client.
2. Open `Customer_and_Order_Analysis.sql`.
3. Execute the database creation and table setup scripts required for the project before running the analysis queries.
4. Run the queries section by section and review the result grids.
5. Compare query outputs with the business questions and documented findings.

**Execution note:** The SQL analysis script references the customers, products, orders and order_items tables. Ensure the corresponding table creation and data-loading scripts or source dataset are available in your MySQL environment before executing the analysis.

## Suggested Repository Structure
```text
SQL-Data-Analytics-Projects/
├── README.md
├── SQL/
│   └── Customer_and_Order_Analysis.sql
└── Reports/
    └── ShopSmart_SQL_Project_README.pdf
```

## Project Scope and Limitations
This mini project is based on a sample database containing 20 customers, 15 products and 50 orders. The findings describe this dataset only; they should not be treated as evidence about a real e-commerce business. Recommendations are suggested actions based on the patterns recorded in the project.
