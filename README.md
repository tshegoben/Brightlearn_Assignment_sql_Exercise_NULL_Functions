# Brightlearn_Assignment_sql_Exercise_NULL_Functions
# Advanced SQL: NULL Functions

**BrightLearn Data Analytics | Exercise 2.1 | Practical SQL Worksheet**

Twenty questions on handling `NULL` values in SQL using `COALESCE()`, `IFNULL()`, `ISNULL()` and `IS NULL`.

- **Platform:** Databricks SQL
- **Skills practised:** replacing NULLs with defaults, filtering NULL rows, counting NULLs, picking the first non-NULL value, mixing data types safely

---

## Quick reference

| Function | What it does | Databricks note |
|---|---|---|
| `COALESCE(a, b, c)` | Returns the first non-NULL value | Standard, works everywhere |
| `IFNULL(a, b)` | Returns `b` if `a` is NULL | Two arguments only |
| `ISNULL(a)` | Returns `TRUE` if `a` is NULL | In Databricks it is a boolean test (in SQL Server it replaces NULLs) |
| `IS NULL` / `IS NOT NULL` | Filters NULL rows | Never use `= NULL` |

**Type rule:** `COALESCE` needs compatible types. To put text like `'Pending'` in a date column, cast the date first: `COALESCE(CAST(delivery_date AS STRING), 'Pending')`.

---

## Table of contents

1. [Employees (Q1-Q2)](#employees)
2. [Orders (Q3-Q4)](#orders)
3. [Students (Q5-Q6)](#students)
4. [Products (Q7)](#products)
5. [Customers (Q8-Q9)](#customers)
6. [Payments (Q10)](#payments)
7. [Inventory (Q11)](#inventory)
8. [Employees_Extra (Q12)](#employees_extra)
9. [Classes (Q13)](#classes)
10. [Attendance (Q14)](#attendance)
11. [Bank_Accounts (Q15)](#bank_accounts)
12. [Projects (Q16)](#projects)
13. [Reviews (Q17)](#reviews)
14. [Suppliers (Q18)](#suppliers)
15. [User_Settings (Q19)](#user_settings)
16. [Maintenance (Q20)](#maintenance)

---

## Employees

| employee_id | name | department | salary |
|---|---|---|---|
| 1 | Alice | HR | 5000 |
| 2 | Bob | IT | NULL |
| 3 | Charlie | NULL | 7000 |
| 4 | Dana | Finance | NULL |

### Q1. Show all employees with their salary. If salary is NULL, display 0.

```sql
SELECT
    employee_id,
    name,
    COALESCE(salary, 0) AS salary_with_default
FROM Employees;
```

| employee_id | name | salary_with_default |
|---|---|---|
| 1 | Alice | 5000 |
| 2 | Bob | 0 |
| 3 | Charlie | 7000 |
| 4 | Dana | 0 |

### Q2. Show employee names with their department. If department is NULL, show "Not Assigned".

```sql
SELECT
    employee_id,
    name,
    COALESCE(department, 'Not Assigned') AS department_name
FROM Employees;
```

| employee_id | name | department_name |
|---|---|---|
| 1 | Alice | HR |
| 2 | Bob | IT |
| 3 | Charlie | Not Assigned |
| 4 | Dana | Finance |

---

## Orders

| order_id | customer_id | delivery_date |
|---|---|---|
| 101 | 201 | 2024-12-01 |
| 102 | 202 | NULL |
| 103 | NULL | 2024-12-03 |

### Q3. Find orders with NULL customer_id using ISNULL().

```sql
SELECT
    order_id,
    customer_id
FROM Orders
WHERE ISNULL(customer_id);
```

| order_id | customer_id |
|---|---|
| 103 | NULL |

> In SQL Server the equivalent filter is `WHERE customer_id IS NULL`, because `ISNULL()` there is a replacement function.

### Q4. Show all orders. If delivery_date is NULL, show 'Pending'.

```sql
SELECT
    order_id,
    customer_id,
    COALESCE(CAST(delivery_date AS STRING), 'Pending') AS delivery_status
FROM Orders;
```

| order_id | customer_id | delivery_status |
|---|---|---|
| 101 | 201 | 2024-12-01 |
| 102 | 202 | Pending |
| 103 | NULL | 2024-12-03 |

---

## Students

| student_id | name | grade |
|---|---|---|
| 1 | Ethan | 85 |
| 2 | Maya | NULL |
| 3 | Olivia | 90 |

### Q5. Show all students and their grades. Replace NULL with 0.

```sql
SELECT
    student_id,
    name,
    COALESCE(grade, 0) AS final_grade
FROM Students;
```

| student_id | name | final_grade |
|---|---|---|
| 1 | Ethan | 85 |
| 2 | Maya | 0 |
| 3 | Olivia | 90 |

### Q6. Count students who haven't been graded.

```sql
SELECT
    COUNT(*) AS not_graded_count
FROM Students
WHERE grade IS NULL;
```

| not_graded_count |
|---|
| 1 |

---

## Products

| product_id | name | price | discount |
|---|---|---|---|
| 501 | Keyboard | 25 | NULL |
| 502 | Mouse | 15 | 5 |
| 503 | Monitor | 100 | NULL |

### Q7. Show product name, price, and final price after discount (assume 0 if discount is NULL).

```sql
SELECT
    product_id,
    name,
    price - COALESCE(discount, 0) AS final_price
FROM Products;
```

| product_id | name | final_price |
|---|---|---|
| 501 | Keyboard | 25 |
| 502 | Mouse | 10 |
| 503 | Monitor | 100 |

> Assumption: `discount` is a rand/currency amount, not a percentage. For a percentage use `price * (1 - COALESCE(discount, 0) / 100)`.

---

## Customers

| customer_id | name | email |
|---|---|---|
| 1 | Linda | NULL |
| 2 | Joseph | joseph@mail.com |
| 3 | Nia | NULL |

### Q8. Count how many customers have no email.

```sql
SELECT
    COUNT(*) AS missing_email_count
FROM Customers
WHERE email IS NULL;
```

| missing_email_count |
|---|
| 2 |

### Q9. Show all customers with email. If NULL, display "No Email".

```sql
SELECT
    customer_id,
    name,
    COALESCE(email, 'No Email') AS email_display
FROM Customers;
```

| customer_id | name | email_display |
|---|---|---|
| 1 | Linda | No Email |
| 2 | Joseph | joseph@mail.com |
| 3 | Nia | No Email |

---

## Payments

| payment_id | method | status |
|---|---|---|
| 301 | Credit | NULL |
| 302 | PayPal | Success |
| 303 | NULL | Failed |

### Q10. Show payment details with method replaced by "Unknown" if NULL.

```sql
SELECT
    payment_id,
    COALESCE(method, 'Unknown') AS method_display,
    status
FROM Payments;
```

| payment_id | method_display | status |
|---|---|---|
| 301 | Credit | NULL |
| 302 | PayPal | Success |
| 303 | Unknown | Failed |

---

## Inventory

| item_id | item_name | quantity |
|---|---|---|
| 1 | Pen | NULL |
| 2 | Notebook | 150 |
| 3 | Eraser | NULL |

### Q11. Show items and their quantity (0 if NULL).

```sql
SELECT
    item_id,
    item_name,
    IFNULL(quantity, 0) AS quantity_checked
FROM Inventory;
```

| item_id | item_name | quantity_checked |
|---|---|---|
| 1 | Pen | 0 |
| 2 | Notebook | 150 |
| 3 | Eraser | 0 |

---

## Employees_Extra

| emp_id | bonus | commission |
|---|---|---|
| 1 | NULL | 300 |
| 2 | 100 | NULL |
| 3 | NULL | NULL |

### Q12. Show employee ID and the first available value among bonus or commission.

```sql
SELECT
    emp_id,
    COALESCE(bonus, commission) AS first_available_reward
FROM Employees_Extra;
```

| emp_id | first_available_reward |
|---|---|
| 1 | 300 |
| 2 | 100 |
| 3 | NULL |

> Employee 3 has neither value, so `NULL` is the honest answer. Add a final fallback, `COALESCE(bonus, commission, 0)`, if the report should show 0 instead.

---

## Classes

| class_id | subject | room |
|---|---|---|
| 11 | Math | NULL |
| 12 | Science | Lab A |
| 13 | English | NULL |

### Q13. Count classes that don't have a room assigned.

```sql
SELECT
    COUNT(*) AS no_room_count
FROM Classes
WHERE room IS NULL;
```

| no_room_count |
|---|
| 2 |

---

## Attendance

| student_id | date | status |
|---|---|---|
| 1 | 2025-04-01 | NULL |
| 2 | 2025-04-01 | Present |
| 3 | 2025-04-01 | Absent |

### Q14. Show attendance records with status. Replace NULL with "Not Marked".

```sql
SELECT
    student_id,
    `date`,
    COALESCE(status, 'Not Marked') AS attendance_status
FROM Attendance;
```

| student_id | date | attendance_status |
|---|---|---|
| 1 | 2025-04-01 | Not Marked |
| 2 | 2025-04-01 | Present |
| 3 | 2025-04-01 | Absent |

> `date` is also a type name, so wrapping it in backticks avoids any ambiguity.

---

## Bank_Accounts

| account_id | account_type | balance |
|---|---|---|
| A1 | Savings | NULL |
| A2 | Current | 5000 |
| A3 | NULL | 2000 |

### Q15. Show account ID, account_type (or 'Unknown'), and balance (or 0).

```sql
SELECT
    account_id,
    COALESCE(account_type, 'Unknown') AS type_display,
    COALESCE(balance, 0) AS balance_checked
FROM Bank_Accounts;
```

| account_id | type_display | balance_checked |
|---|---|---|
| A1 | Savings | 0 |
| A2 | Current | 5000 |
| A3 | Unknown | 2000 |

---

## Projects

| project_id | title | start_date | end_date |
|---|---|---|---|
| 1 | Website Revamp | 2025-01-10 | NULL |
| 2 | Mobile App | NULL | 2025-06-01 |
| 3 | Data Migration | NULL | NULL |

### Q16. Show all projects with a start date. If start_date is NULL, display 'TBD'.

```sql
SELECT
    project_id,
    title,
    COALESCE(CAST(start_date AS STRING), 'TBD') AS start_display
FROM Projects;
```

| project_id | title | start_display |
|---|---|---|
| 1 | Website Revamp | 2025-01-10 |
| 2 | Mobile App | TBD |
| 3 | Data Migration | TBD |

---

## Reviews

| review_id | product_id | comment | rating |
|---|---|---|---|
| 1 | 501 | Great product | 4 |
| 2 | 502 | NULL | NULL |
| 3 | 503 | Works fine | 3 |

### Q17. Display reviews showing comment (or 'No Comment') and rating (or 0).

```sql
SELECT
    review_id,
    product_id,
    COALESCE(comment, 'No Comment') AS comment_display,
    COALESCE(rating, 0) AS rating_display
FROM Reviews;
```

| review_id | product_id | comment_display | rating_display |
|---|---|---|---|
| 1 | 501 | Great product | 4 |
| 2 | 502 | No Comment | 0 |
| 3 | 503 | Works fine | 3 |

---

## Suppliers

| supplier_id | name | phone | alt_phone |
|---|---|---|---|
| 1 | Global Goods | NULL | 123456789 |
| 2 | Best Supplies | 987654321 | NULL |
| 3 | ValueSource | NULL | NULL |

### Q18. Show the supplier contact number. Use COALESCE(phone, alt_phone, 'No Contact').

```sql
SELECT
    supplier_id,
    name,
    COALESCE(phone, alt_phone, 'No Contact') AS contact_number
FROM Suppliers;
```

| supplier_id | name | contact_number |
|---|---|---|
| 1 | Global Goods | 123456789 |
| 2 | Best Supplies | 987654321 |
| 3 | ValueSource | No Contact |

> Phone numbers should be stored as `STRING`. If they are numeric, cast them first: `COALESCE(CAST(phone AS STRING), CAST(alt_phone AS STRING), 'No Contact')`.

---

## User_Settings

| user_id | theme | language | timezone |
|---|---|---|---|
| 1 | NULL | English | NULL |
| 2 | Dark | NULL | UTC+1 |
| 3 | NULL | NULL | NULL |

### Q19. Show all users and their preferences. Replace all NULLs with defaults (Theme: Light, Language: English, Timezone: UTC).

```sql
SELECT
    user_id,
    COALESCE(theme, 'Light')       AS theme_set,
    COALESCE(language, 'English')  AS language_set,
    COALESCE(timezone, 'UTC')      AS timezone_set
FROM User_Settings;
```

| user_id | theme_set | language_set | timezone_set |
|---|---|---|---|
| 1 | Light | English | UTC |
| 2 | Dark | English | UTC+1 |
| 3 | Light | English | UTC |

---

## Maintenance

| record_id | machine_id | issue | technician |
|---|---|---|---|
| 1 | M101 | Overheating | NULL |
| 2 | M102 | NULL | NULL |
| 3 | M103 | Jammed | Alex |

### Q20. Show maintenance log with issue defaulting to "Unknown Issue" and technician defaulting to "Not Assigned".

```sql
SELECT
    record_id,
    machine_id,
    COALESCE(issue, 'Unknown Issue')         AS issue_log,
    COALESCE(technician, 'Not Assigned')     AS technician_name
FROM Maintenance;
```

| record_id | machine_id | issue_log | technician_name |
|---|---|---|---|
| 1 | M101 | Overheating | Not Assigned |
| 2 | M102 | Unknown Issue | Not Assigned |
| 3 | M103 | Jammed | Alex |

---

## Key takeaways

- `COALESCE` is the most portable choice: it works in Databricks, MySQL, PostgreSQL, BigQuery and SQL Server, and it handles more than two fallbacks.
- Count or filter NULLs with `IS NULL`. `COUNT(column)` skips NULLs, while `COUNT(*)` counts every row, so the filter must come first.
- Arithmetic with NULL returns NULL (`25 - NULL = NULL`), which is why Q7 wraps `discount` in `COALESCE`.
- Cast dates and numbers to `STRING` before swapping in a text default.
