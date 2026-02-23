# SQL Customer Revenue Analysis

## Project Overview
This project analyzes customer and regional revenue using SQL.  
The goal is to demonstrate core SQL skills including table joins, aggregation, filtering, grouping, and sorting.

The analysis was performed using **DB Browser for SQLite** on a relational dataset containing customers and orders.

---

## Dataset Structure

### Customers Table
- customer_id (Primary Key)
- customer_name
- region

### Orders Table
- order_id
- customer_id (Foreign Key)
- revenue

---

## Key SQL Queries

### 1. Total Revenue by Customer
```sql
SELECT
  customers.customer_name,
  SUM(orders.revenue) AS total_revenue
FROM customers
JOIN orders
  ON customers.customer_id = orders.customer_id
GROUP BY customers.customer_name
ORDER BY total_revenue DESC;
SELECT
  customers.customer_name,
  SUM(orders.revenue) AS total_revenue
FROM customers
JOIN orders
  ON customers.customer_id = orders.customer_id
GROUP BY customers.customer_name
HAVING SUM(orders.revenue) > 1500
ORDER BY total_revenue DESC;
SELECT
  customers.region,
  SUM(orders.revenue) AS total_revenue
FROM customers
JOIN orders
  ON customers.customer_id = orders.customer_id
GROUP BY customers.region
ORDER BY total_revenue DESC;
## Key Insights
- GlobalTech and BlueWave Inc generated the highest total revenue.
- Applying a HAVING clause helped identify high-value customers.
- The East region produced the highest overall revenue compared to other regions.
- SQL joins and aggregations were used to transform raw data into meaningful insights.
## Tools & Skills Demonstrated
- SQL (SQLite)
- JOINs (INNER JOIN)
- Aggregation functions (SUM)
- GROUP BY and HAVING
- ORDER BY sorting
- Data analysis and insight generation
- DB Browser for SQLite
