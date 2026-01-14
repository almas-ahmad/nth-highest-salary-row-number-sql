# Fetch Nth Highest Salary using ROW_NUMBER() (SQL)

## 📌 Problem Statement
The objective of this query is to retrieve the **Nth highest salary** from the `employees` table.
In this example, we are fetching the **3rd highest salary** using the `ROW_NUMBER()` window function.

This is a commonly asked SQL interview question and is widely used in ranking and analytics scenarios.

---

## 🛠️ SQL Query
```sql
SELECT *
FROM (
    SELECT name,
           salary,
           ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn
    FROM employees
) AS sub
WHERE rn = 3;
