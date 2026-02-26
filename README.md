# SQL Sales Performance & Customer Segmentation Analysis

## 📌 Project Overview
This project analyzes sales data using SQL to evaluate company revenue performance, regional sales distribution, top customers, customer segmentation, and monthly sales trends.

The objective was to simulate a real-world business analysis scenario and extract actionable insights using SQL queries.

---

## 🛠 Tools Used
- SQLite
- DB Browser for SQLite
- SQL (Aggregation, GROUP BY, CASE WHEN, Date Functions)

---

## 📊 Key Business Questions

1. What is the total company revenue?
2. Which region generates the highest revenue?
3. Who are the top-performing customers?
4. How can customers be segmented by value?
5. How does revenue trend over time?

---

## 📈 Key Insights

- Total Revenue: **12,650**
- East region generated the highest revenue.
- David and Bob are high-value customers.
- Revenue peaked in January, dropped in February, and partially recovered in March.
- Customer segmentation identified High, Medium, and Low value customers.

---

## 🔎 Example SQL Query (Customer Segmentation)

```sql
SELECT customer,
       SUM(amount) AS total_spent,
       CASE
           WHEN SUM(amount) >= 1800 THEN 'High Value'
           WHEN SUM(amount) BETWEEN 1400 AND 1799 THEN 'Medium Value'
           ELSE 'Low Value'
       END AS customer_segment
FROM sales
GROUP BY customer
ORDER BY total_spent DESC;
---

## 🗂 Dataset Structure

The `sales` table contains the following columns:

- sale_id (Primary Key)
- sale_date (Transaction date)
- customer (Customer name)
- region (Sales region)
- product (Product sold)
- amount (Transaction value)

---
