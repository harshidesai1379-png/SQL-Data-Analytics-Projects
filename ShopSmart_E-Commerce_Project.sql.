create database my_sample_project;
use my_sample_project;

-- PROJECT TASKS

-- A. BASIC SQL

-- 1. Display all customers.

select *
from my_sample_project.customers;

-- 2. Find customers from Maharashtra.

select *
from my_sample_project.customers as mc
where mc.State = "Maharashtra";

-- 3. Show delivered orders.

select *
from my_sample_project.orders as mo
where mo.OrderStatus = "Delivered";

-- 4. Products priced above 5,000.

select *
from my_sample_project.products as mp
where mp.SellingPrice > 5000;

-- 5. Sort products by price descending.

select *
from my_sample_project.products as mp
order by mp.SellingPrice desc;

-- 6. Find orders from a chosen month.

select *
from my_sample_project.orders as mo
where mo.OrderDate >= '2025-03-01'
and  mo.OrderDate < '2025-04-01';

-- 7. Use LIKE to find customer names containing '1'.

select *
from my_sample_project.customers as mc
where mc.CustomerName like '%1%';

-- 8. Show distinct payment methods.

select distinct mo.PaymentMethod
from my_sample_project.orders as mo;

-- 9. Calculate Gross Amount.

select (mo.Quantity * mo.UnitPrice) as GrossAmount
from my_sample_project.order_items as mo;


-- 10. Calculate Net Sales.
select mo.OrderID, mo.ProductID, mo.Quantity, mo.UnitPrice, mo.DiscountPct,
(mo.Quantity * mo.UnitPrice) as GrossAmount,
(mo.Quantity * mo.UnitPrice * mo.DiscountPct / 100.0) as Discount_Amount,
(mo.Quantity * mo.UnitPrice) - (mo.Quantity * mo.UnitPrice * mo.DiscountPct / 100.0) as Net_sales
from my_sample_project.order_items as mo;

-- ------------------------------------------------------------------------------------------------------------------------------------------------------------

-- B. AGGREGATION


-- 11. Count customers.

select count(mc.CustomerID)
from my_sample_project.customers as mc;

-- 12. Count orders by status.

select mo.OrderStatus, count(mo.OrderID)
from my_sample_project.orders as mo
group by mo.OrderStatus;

-- 13. Total quantity sold by product.

select mo.ProductID,sum(mo.Quantity) as total_qty
from my_sample_project.order_items as mo
group by mo.ProductID;

-- 14. Total sales by product.

select mo.ProductID, sum(mo.Quantity * mo.UnitPrice) as total_sales
from my_sample_project.order_items mo
group by mo.ProductID;

-- 15. Total sales by category

select  mp.Category,sum(mo.Quantity * mo.UnitPrice) as total_sales
from my_sample_project.order_items as mo
join my_sample_project.products as mp
group by mp.Category;

-- 16. Average order value.

select sum((mo.Quantity * mo.UnitPrice) - (mo.Quantity * mo.UnitPrice * mo.DiscountPct / 100.0)) as Net_total_sales,
count(distinct mo.OrderID) as Total_no_of_orders,
(sum((mo.Quantity * mo.UnitPrice) - (mo.Quantity * mo.UnitPrice * mo.DiscountPct / 100.0)) / count(distinct mo.OrderID)) as avg_order_value
from my_sample_project.order_items as mo;

-- 17. Highest and lowest product price.

select max(mp.SellingPrice) as Highest_price,
min(mp.SellingPrice) as Lowest_price
from my_sample_project.products mp;

-- 18. Customers with more than 2 orders.

select mc.CustomerID,count(mo.OrderID) as order_count
from my_sample_project.customers as mc
left join my_sample_project.orders as mo
on mc.CustomerID = mo.CustomerID
group by mc.CustomerID
having order_count > 2;


-- ---------------------------------------------------------------------------------------------------------------------------------------------------------------

-- C. JOINS

-- 19. Customer + Order details.

select *
from my_sample_project.customers as mc
join my_sample_project.orders as mo
on mc.CustomerID = mo.CustomerID;

-- 20. Order + Product details.

select *
from my_sample_project.orders as mo
join my_sample_project.order_items as mi
on mo.OrderID = mi.OrderID
join my_sample_project.products mp
on mi.ProductID = mp.ProductID;

-- 21. Customer + Product + Net Sales.

select mc.CustomerID,
    mc.CustomerName,
    mo.OrderID,
    mp.ProductID,
    mp.ProductName,
    mi.Quantity,
    mi.UnitPrice,
    mi.DiscountPct,
(mi.Quantity * mi.UnitPrice) - (mi.Quantity * mi.UnitPrice * mi.DiscountPct / 100.0) as Net_sales
from my_sample_project.customers as mc
join my_sample_project.orders as mo
on mc.CustomerID = mo.CustomerID
join my_sample_project.order_items as mi
on mo.OrderID = mi.OrderID
join my_sample_project.products as mp
on mi.ProductID = mp.ProductID;


-- 22. Customers with no orders.

Select
    mc.CustomerID,
    mc.CustomerName
from my_sample_project.customers mc
left join my_sample_project.orders mo
    on mc.CustomerID = mo.CustomerID
where mo.OrderID is null;

-- 23. Products never ordered.

select *
from my_sample_project.products as mp
left join my_sample_project.order_items as mi
on mp.ProductID = mi.ProductID
where mi.OrderID is null;

-- ---------------------------------------------------------------------------------------------------------------------------------------------------------------

-- D. SUBQUERIES

-- 25. Orders above average order value.

select mi.OrderID,sum((mi.Quantity * mi.UnitPrice) - ((mi.Quantity * mi.UnitPrice)*mi.DiscountPct / 100.0)) as Net_sales
from my_sample_project.order_items as mi
group by mi.OrderID
having Net_sales >(select
                  (sum((mo.Quantity * mo.UnitPrice) - ((mo.Quantity * mo.UnitPrice)*mo.DiscountPct / 100.0)) / count(distinct mo.OrderID)) as Average_order_val
				  from my_sample_project.order_items as mo);

-- 26. Customers above average customer sales.

select c.CustomerID,c.CustomerName,sum(ot.Quantity*ot.UnitPrice) as total_customer_sales
from my_sample_project.customers c 
inner join my_sample_project.orders o 
on c.CustomerID=o.CustomerID
inner join my_sample_project.order_items ot
on o.OrderID=ot.OrderID
group by c.CustomerID,c.CustomerName
having sum(ot.Quantity*ot.UnitPrice)>
(
select avg(customers_sales)
from 
(
select o.CustomerID,sum(ot.Quantity*ot.UnitPrice) as customers_sales
from my_sample_project.order_items ot 
inner join my_sample_project.orders o 
on ot.OrderID=o.OrderID
group by o.CustomerID) as avg_customer_sale);

-- 27. Most expensive product.

select ProductID,ProductName,SellingPrice
from my_sample_project.products
where SellingPrice = (select max(SellingPrice) 
					 from my_sample_project.products);

-- 28. Products above average price.

select ProductID,ProductName,SellingPrice
from my_sample_project.products
where SellingPrice > (select avg(SellingPrice)
					 from my_sample_project.products);


-- E. CTE

-- 29. CTE for order-level Net Sales.

WITH order_sales AS
(
	SELECT
        mi.OrderID,
        SUM(
            (mi.Quantity * mi.UnitPrice) -
            ((mi.Quantity * mi.UnitPrice) * mi.DiscountPct / 100.0)
        ) AS Net_sales
    FROM my_sample_project.order_items mi
    GROUP BY mi.OrderID
)
SELECT *
FROM order_sales;

-- 30. Customer sales CTE and ranking.

WITH customer_sales AS
(
    SELECT
        c.CustomerID,
        c.CustomerName,
        SUM(
            (mi.Quantity * mi.UnitPrice) -
            ((mi.Quantity * mi.UnitPrice) * mi.DiscountPct / 100.0)
        ) AS Net_sales
    FROM my_sample_project.customers c
    INNER JOIN my_sample_project.orders o
        ON c.CustomerID = o.CustomerID
    INNER JOIN my_sample_project.order_items mi
        ON o.OrderID = mi.OrderID
    GROUP BY
        c.CustomerID,
        c.CustomerName
)
SELECT
    CustomerID,
    CustomerName,
    Net_sales,
    RANK() OVER (ORDER BY Net_sales DESC) AS Sales_Rank
FROM customer_sales
ORDER BY Sales_Rank;

-- 31. Category sales CTE.

WITH category_sales AS
(
    SELECT
        p.Category,
        SUM(
            (mi.Quantity * mi.UnitPrice) -
            ((mi.Quantity * mi.UnitPrice) * mi.DiscountPct / 100.0)
        ) AS Net_sales
    FROM my_sample_project.products p
    INNER JOIN my_sample_project.order_items mi
        ON p.ProductID = mi.ProductID
    GROUP BY p.Category
)
SELECT
    Category,
    Net_sales
FROM category_sales
ORDER BY Net_sales DESC;


-- 32. Customers with at least 2 delivered orders.

WITH delivered_orders AS
(
    SELECT
        CustomerID,
        COUNT(DISTINCT OrderID) AS Total_Delivered_Orders
    FROM my_sample_project.orders
    WHERE OrderStatus = 'Delivered'
    GROUP BY CustomerID
    HAVING COUNT(DISTINCT OrderID) >= 2
)
SELECT
    c.CustomerID,
    c.CustomerName,
    d.Total_Delivered_Orders
FROM my_sample_project.customers c
INNER JOIN delivered_orders d
    ON c.CustomerID = d.CustomerID
ORDER BY d.Total_Delivered_Orders DESC;



-- F. WINDOW FUNCTIONS

-- 33. Rank customers by sales.

select 
c.CustomerID,
c.CustomerName,
sum(ot.Quantity*ot.UnitPrice) as total_sales,
rank()over(order by sum(ot.Quantity*ot.UnitPrice)) customer_sales_rank
from my_sample_project.customers c 
inner join my_sample_project.orders o
on c.CustomerID=o.CustomerID
inner join my_sample_project.order_items ot 
on o.OrderID=ot.OrderID
group by c.CustomerID,c.CustomerName
order by customer_sales_rank;


-- 34. Rank products within each category.
select 
ProductID,
ProductName,
Category,
SellingPrice,
rank()over(partition by Category order by SellingPrice desc) product_rank_by_catgeory
from my_sql_project.products;


-- 35. Running sales by order date.
select o.OrderDate,
sum(ot.Quantity*ot.UnitPrice)  as daily_sales,
sum(sum(ot.Quantity*ot.UnitPrice))over(order by OrderDate rows between unbounded preceding and current row) running_sales
from my_sample_project.orders o
inner join my_sample_project.order_items ot 
on o.OrderID=ot.OrderID
group by o.orderdate
order by o.orderdate;


-- 36. Order amount vs customer average.
select o.CustomerID,
o.OrderID,
sum(ot.Quantity*ot.UnitPrice) as order_amount,
avg(sum(ot.Quantity*ot.UnitPrice))over (partition by o.CustomerID) as avg_customer_amount
from my_sample_project.orders o 
inner join my_sample_project.order_items ot
on o.OrderID=ot.OrderID
group by o.CustomerID,o.OrderID
order by o.CustomerID,o.OrderID;


-- 37. First order for each customer using ROW_NUMBER.
select *
from 
(
select CustomerID,
OrderID,
orderDate,
row_number()over(partition by CustomerID order by OrderDate asc,OrderID asc) row_num
from  my_sample_project.orders) t
where row_num=1;


-- 38. Compare current vs previous order using LAG.

WITH order_sales AS
(
    SELECT
        o.CustomerID,
        o.OrderID,
        o.OrderDate,
        SUM(
            (mi.Quantity * mi.UnitPrice) -
            ((mi.Quantity * mi.UnitPrice) * mi.DiscountPct / 100.0)
        ) AS Net_sales
    FROM my_sample_project.orders o
    INNER JOIN my_sample_project.order_items mi
        ON o.OrderID = mi.OrderID
    GROUP BY
        o.CustomerID,
        o.OrderID,
        o.OrderDate
)
SELECT
    CustomerID,
    OrderID,
    OrderDate,
    Net_sales AS Current_Order_Sales,
    LAG(Net_sales) OVER
    (
        PARTITION BY CustomerID
        ORDER BY OrderDate, OrderID
    ) AS Previous_Order_Sales
FROM order_sales
ORDER BY CustomerID, OrderDate, OrderID;



-- G. VIEWS

-- 39. Create vw_customer_sales.

CREATE VIEW vw_customer_sales AS
SELECT
    c.CustomerID,
    c.CustomerName,
    COUNT(DISTINCT o.OrderID) AS Total_Orders,
    SUM(mi.Quantity) AS Total_Quantity,
    SUM(
        (mi.Quantity * mi.UnitPrice) -
        ((mi.Quantity * mi.UnitPrice) * mi.DiscountPct / 100.0)
    ) AS Net_sales
FROM my_sample_project.customers c
INNER JOIN my_sample_project.orders o
    ON c.CustomerID = o.CustomerID
INNER JOIN my_sample_project.order_items mi
    ON o.OrderID = mi.OrderID
GROUP BY
    c.CustomerID,
    c.CustomerName;
SELECT *
FROM vw_customer_sales
ORDER BY Net_sales DESC;


-- 40. Create vw_product_sales.

CREATE VIEW vw_product_sales AS
SELECT
    p.ProductID,
    p.ProductName,
    p.Category,
    SUM(mi.Quantity) AS Total_Quantity_Sold,
    SUM(
        (mi.Quantity * mi.UnitPrice) -
        ((mi.Quantity * mi.UnitPrice) * mi.DiscountPct / 100.0)
    ) AS Net_sales
FROM my_sample_project.products p
INNER JOIN my_sample_project.order_items mi
    ON p.ProductID = mi.ProductID
GROUP BY
    p.ProductID,
    p.ProductName,
    p.Category;
SELECT *
FROM vw_product_sales
ORDER BY Net_sales DESC;


-- H. STORED PROCEDURES

-- 41. Procedure accepting CustomerID and returning orders.

CALL Get_Customer_Orders(5);

-- 42. Procedure with OUT parameter returning customer sales.

CALL Get_Customer_Sales(5, @TotalSales);

SELECT @TotalSales;

-- 43. Procedure accepting Category and returning category sales.

CALL Get_Category_Sales('Electronics');
CALL Get_Category_Sales('Furniture');


-- I. INDEXES

-- 44. Index orders.CustomerID.

CREATE INDEX idx_customerid
ON my_sample_project.orders(CustomerID);

-- 45. Index order_items.ProductID.

CREATE INDEX idx_productid
ON my_sample_project.order_items(ProductID);

-- 46. Use EXPLAIN to inspect index usage.

EXPLAIN
SELECT *
FROM my_sample_project.orders
WHERE CustomerID = 5;


EXPLAIN
SELECT *
FROM my_sample_project.order_items
WHERE ProductID = 3;

SHOW INDEX FROM my_sample_project.orders;

SHOW INDEX FROM my_sample_project.order_items;


-- FINAL BUSINESS QUESTIONS

-- 47. Top 5 customers by Net Sales?

select c.CustomerID,c.CustomerName,sum((ot.quantity *ot.unitprice)-(ot.quantity*ot.unitprice*ot.discountpct)/100) as net_sales
from my_sample_project.customers c  
inner join my_sample_project.orders o
on c.CustomerID=o.CustomerID
inner join my_sample_project.order_items ot
on o.OrderID=ot.OrderID
group by c.CustomerID,c.CustomerName
order by net_sales desc
limit 5;


-- 48. Highest-selling product?

select p.ProductID,p.ProductName,sum((ot.Quantity*ot.UnitPrice)-(ot.Quantity*ot.UnitPrice*ot.DiscountPct)/100.0) as total_net_sales
from my_sample_project.products p 
inner join my_sample_project.order_items ot
on p.ProductID=ot.ProductID
group by p.ProductID,p.ProductName
order by total_net_sales desc
limit 1;


-- 49. Highest-selling category?

select p.Category,sum((ot.Quantity*ot.UnitPrice)-(ot.Quantity*ot.UnitPrice*ot.DiscountPct)/100.0) as total_net_Sales
from my_sample_project.products p 
inner join my_sample_project.order_items  ot
on p.ProductID=ot.ProductID
group by p.Category
order by total_net_Sales desc
limit 1;


-- 50. High-frequency but low-value customers?

select c.CustomerID,c.CustomerName,count(distinct  o.OrderID) as total_orders,
sum((ot.Quantity*ot.UnitPrice)-(ot.Quantity*ot.UnitPrice*ot.DiscountPct)/100.0) as total_net_sales,
sum((ot.Quantity*ot.UnitPrice)-(ot.Quantity*ot.UnitPrice*ot.DiscountPct)/100.0)/count(distinct  o.OrderID) as avg_order_value
from my_sample_project.customers c 
inner join my_sample_project.orders o 
on c.CustomerID=o.CustomerID
inner join my_sample_project.order_items ot 
on o.OrderID=ot.OrderID
group by c.CustomerID,c.CustomerName
having count(distinct  o.OrderID)>5 and avg_order_value < 1000
order by total_orders desc;


-- 51. Frequently sold but low-revenue products?

select p.ProductID,p.ProductName,count(distinct ot.OrderID) as total_orders,
sum(ot.Quantity) as total_qunatity_sold,
sum((ot.Quantity*ot.UnitPrice)-(ot.Quantity*ot.UnitPrice*ot.DiscountPct)/100.0) as total_net_sales
from my_sample_project.products p
inner join my_sample_project.order_items ot
on p.ProductID=ot.ProductID
group by p.ProductID,p.ProductName
having sum(ot.Quantity) >5
and total_net_sales<5000
order by total_orders desc;


-- 52. Cancellation rate?

select count(*) as total_orders,
sum(case
			when OrderStatus="cancelled" then 1 else 0
	end) as  canvelled_orders,
round(
sum(case
		when OrderStatus="cancelled" then 1 else 0
        end ) *100.0 /count(*),2) as cancellation_rate
from my_sample_project.orders;


-- 53. Most-used payment method?

select PaymentMethod,count(*) as total_transactions
from my_sample_project.orders
group by PaymentMethod
order by total_transactions desc
limit 1;


-- 54. Highest-sales city?

select c.City,sum((ot.Quantity*ot.UnitPrice)-(ot.Quantity*ot.UnitPrice*ot.DiscountPct)/100.0) as total_net_sales
from my_sample_project.customers c 
inner join my_sample_project.orders o 
on c.CustomerID=c.CustomerID
inner join my_sample_project.order_items ot
on o.OrderID=ot.OrderID
group by c.City
order by total_net_sales desc
limit 1;


-- 55. Three Business Insights and Two Business Recommendations

-- Business Insights

-- Insight 1: High Revenue Contribution from Electronics
 
-- Electronics is the highest revenue-generating category, contributing ₹27,55,120, which represents approximately 82.6% of total Net Sales. 
-- This indicates that the business is highly dependent on the Electronics category for its revenue.
-- Other categories, such as Furniture, Bags, Stationery and Lifestyle, contribute comparatively less.


-- Insight 2: Difference Between Product Sales Volume and Revenue Contribution

-- Backpack recorded the highest sales quantity, with 39 units sold. However, Laptop Pro 14 generated the highest Net Sales of ₹11,58,000. 
-- This shows that the product with the highest quantity sold does not necessarily generate the highest revenue.
-- Product performance should be evaluated using both sales volume and revenue. 
-- Focusing only on the number of units sold may not provide a complete picture of business performance.

-- Insight 3: Order Cancellation Rate

-- Out of 50 total orders, 7 orders were cancelled, resulting in a cancellation rate of 14%.
-- This indicates that order cancellations are an area that requires attention. 
-- Possible reasons could include product unavailability, delivery delays, payment-related issues or changes in customer decisions.



-- B. Business Recommendations

-- 1. Increase Sales in Other Product Categories

-- ShopSmart should focus on improving sales in categories such as Stationery, Lifestyle, and Bags, as their contribution to total revenue is currently low. 
-- The company can introduce special offers, product combinations, and discounts to encourage customers to purchase products from these categories.

-- For example, ShopSmart can offer a Backpack along with a Water Bottle or a Notebook Pack along with a Premium Pen Set. 
-- This may encourage customers to purchase more products and increase revenue from other categories.


-- 2. Take Steps to Reduce Order Cancellations

-- ShopSmart should identify the reasons why customers are cancelling their orders.
-- The company can check whether cancellations are related to product availability, payment problems, delivery delays, or other issues.

-- It should maintain proper stock records, provide clear delivery information, and regularly update customers about their order status.
-- These steps can help reduce cancellations and improve customer satisfaction.



-- Business Problem 1: High dependency on Electronics

-- The business generates 82.6% of its Net Sales from Electronics.
-- If demand for Electronics decreases or there is a supply problem, the overall revenue may be affected.


-- Business Problem 2: High quantity but comparatively low revenue

-- Products such as Backpack, Printer Paper, Water Bottle and Notebook Pack sell in good quantities but generate comparatively lower Net Sales.
-- The business may be generating more orders without achieving proportionate revenue.









