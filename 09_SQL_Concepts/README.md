# 🗄️ SQL Concepts for TCS NQT

## Overview

This guide covers **essential SQL concepts** frequently asked in TCS NQT. SQL questions typically test database fundamentals, queries, joins, and aggregations.

---

## 📚 Table of Contents

1. [Database Fundamentals](#database-fundamentals)
2. [Basic SQL Queries](#basic-sql-queries)
3. [Filtering and Sorting](#filtering-and-sorting)
4. [Aggregate Functions](#aggregate-functions)
5. [Joins](#joins)
6. [Subqueries](#subqueries)
7. [Practice Questions](#practice-questions)

---

## Database Fundamentals

### What is a Database?

A **database** is an organized collection of structured data stored electronically.

**Key Terms:**

- **Table:** Collection of data organized in rows and columns
- **Row (Record/Tuple):** Single entry in a table
- **Column (Field/Attribute):** Specific data point in a table
- **Primary Key:** Unique identifier for each row
- **Foreign Key:** Reference to primary key in another table

### Sample Database Schema

We'll use this **employee database** for examples:

#### Table: `employees`

| emp_id | name  | department | salary | hire_date  |
| ------ | ----- | ---------- | ------ | ---------- |
| 1      | John  | IT         | 50000  | 2020-01-15 |
| 2      | Alice | HR         | 45000  | 2019-03-20 |
| 3      | Bob   | IT         | 55000  | 2021-06-10 |
| 4      | Carol | Finance    | 60000  | 2018-11-05 |
| 5      | David | IT         | 48000  | 2022-02-28 |

#### Table: `departments`

| dept_id | dept_name | location   |
| ------- | --------- | ---------- |
| 1       | IT        | Building A |
| 2       | HR        | Building B |
| 3       | Finance   | Building C |

---

## Basic SQL Queries

### 1. SELECT - Retrieve Data ⭐⭐⭐⭐⭐

**Syntax:**

```sql
SELECT column1, column2, ...
FROM table_name;
```

**Example 1:** Select all columns

```sql
SELECT * FROM employees;
```

**Example 2:** Select specific columns

```sql
SELECT name, salary FROM employees;
```

**Example 3:** Select with DISTINCT (unique values)

```sql
SELECT DISTINCT department FROM employees;
```

**Output:**

```
IT
HR
Finance
```

---

### 2. WHERE - Filter Records ⭐⭐⭐⭐⭐

**Syntax:**

```sql
SELECT column1, column2
FROM table_name
WHERE condition;
```

**Example 1:** Simple condition

```sql
SELECT name, salary
FROM employees
WHERE department = 'IT';
```

**Output:**

```
John  | 50000
Bob   | 55000
David | 48000
```

**Example 2:** Multiple conditions (AND)

```sql
SELECT name, salary
FROM employees
WHERE department = 'IT' AND salary > 49000;
```

**Output:**

```
John | 50000
Bob  | 55000
```

**Example 3:** Multiple conditions (OR)

```sql
SELECT name, department
FROM employees
WHERE department = 'IT' OR department = 'HR';
```

**Comparison Operators:**

- `=` Equal to
- `!=` or `<>` Not equal to
- `>` Greater than
- `<` Less than
- `>=` Greater than or equal
- `<=` Less than or equal

---

### 3. ORDER BY - Sort Results ⭐⭐⭐⭐

**Syntax:**

```sql
SELECT column1, column2
FROM table_name
ORDER BY column1 [ASC|DESC];
```

**Example 1:** Ascending order (default)

```sql
SELECT name, salary
FROM employees
ORDER BY salary;
```

**Output:**

```
Alice | 45000
David | 48000
John  | 50000
Bob   | 55000
Carol | 60000
```

**Example 2:** Descending order

```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC;
```

**Output:**

```
Carol | 60000
Bob   | 55000
John  | 50000
David | 48000
Alice | 45000
```

**Example 3:** Multiple columns

```sql
SELECT name, department, salary
FROM employees
ORDER BY department ASC, salary DESC;
```

---

### 4. LIMIT - Restrict Number of Rows ⭐⭐⭐

**Syntax:**

```sql
SELECT column1, column2
FROM table_name
LIMIT number;
```

**Example:** Top 3 highest salaries

```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

**Output:**

```
Carol | 60000
Bob   | 55000
John  | 50000
```

---

## Aggregate Functions

Aggregate functions perform calculations on multiple rows and return a single value.

### 1. COUNT() ⭐⭐⭐⭐⭐

Count number of rows.

**Example 1:** Count all employees

```sql
SELECT COUNT(*) AS total_employees
FROM employees;
```

**Output:** `5`

**Example 2:** Count employees in IT

```sql
SELECT COUNT(*) AS it_employees
FROM employees
WHERE department = 'IT';
```

**Output:** `3`

---

### 2. SUM() ⭐⭐⭐⭐

Calculate sum of numerical column.

**Example:** Total salary expense

```sql
SELECT SUM(salary) AS total_salary
FROM employees;
```

**Output:** `258000`

---

### 3. AVG() ⭐⭐⭐⭐

Calculate average of numerical column.

**Example:** Average salary

```sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

**Output:** `51600`

**Example:** Average IT salary

```sql
SELECT AVG(salary) AS avg_it_salary
FROM employees
WHERE department = 'IT';
```

**Output:** `51000`

---

### 4. MAX() and MIN() ⭐⭐⭐⭐

Find maximum and minimum values.

**Example 1:** Highest salary

```sql
SELECT MAX(salary) AS highest_salary
FROM employees;
```

**Output:** `60000`

**Example 2:** Lowest salary

```sql
SELECT MIN(salary) AS lowest_salary
FROM employees;
```

**Output:** `45000`

---

### 5. GROUP BY ⭐⭐⭐⭐⭐

Group rows with same values and apply aggregate functions.

**Syntax:**

```sql
SELECT column1, AGGREGATE_FUNCTION(column2)
FROM table_name
GROUP BY column1;
```

**Example 1:** Count employees per department

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```

**Output:**

```
IT      | 3
HR      | 1
Finance | 1
```

**Example 2:** Average salary per department

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```

**Output:**

```
IT      | 51000
HR      | 45000
Finance | 60000
```

**Example 3:** Total salary per department

```sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC;
```

**Output:**

```
IT      | 153000
Finance | 60000
HR      | 45000
```

---

### 6. HAVING ⭐⭐⭐⭐

Filter groups (use with GROUP BY).

**Difference:** WHERE filters rows, HAVING filters groups.

**Example:** Departments with average salary > 50000

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

**Output:**

```
IT      | 51000
Finance | 60000
```

---

## Joins

Combine rows from two or more tables based on related column.

### Sample Tables for Joins

#### Table: `employees`

| emp_id | name  | dept_id |
| ------ | ----- | ------- |
| 1      | John  | 1       |
| 2      | Alice | 2       |
| 3      | Bob   | 1       |
| 4      | Carol | 3       |
| 5      | David | 4       |

#### Table: `departments`

| dept_id | dept_name |
| ------- | --------- |
| 1       | IT        |
| 2       | HR        |
| 3       | Finance   |

---

### 1. INNER JOIN ⭐⭐⭐⭐⭐

Returns records with matching values in both tables.

**Syntax:**

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

**Example:**

```sql
SELECT employees.name, departments.dept_name
FROM employees
INNER JOIN departments
ON employees.dept_id = departments.dept_id;
```

**Output:**

```
John  | IT
Alice | HR
Bob   | IT
Carol | Finance
```

_Note: David not included (dept_id 4 doesn't exist in departments table)_

---

### 2. LEFT JOIN (LEFT OUTER JOIN) ⭐⭐⭐⭐

Returns all records from left table, matching records from right table.

**Example:**

```sql
SELECT employees.name, departments.dept_name
FROM employees
LEFT JOIN departments
ON employees.dept_id = departments.dept_id;
```

**Output:**

```
John  | IT
Alice | HR
Bob   | IT
Carol | Finance
David | NULL
```

_David included with NULL for dept_name_

---

### 3. RIGHT JOIN (RIGHT OUTER JOIN) ⭐⭐⭐

Returns all records from right table, matching records from left table.

**Example:**

```sql
SELECT employees.name, departments.dept_name
FROM employees
RIGHT JOIN departments
ON employees.dept_id = departments.dept_id;
```

---

### 4. FULL OUTER JOIN ⭐⭐⭐

Returns all records when there's a match in either table.

```sql
SELECT employees.name, departments.dept_name
FROM employees
FULL OUTER JOIN departments
ON employees.dept_id = departments.dept_id;
```

---

### Join Example with Multiple Conditions

```sql
SELECT e.name, d.dept_name, e.salary
FROM employees e
INNER JOIN departments d
ON e.dept_id = d.dept_id
WHERE e.salary > 50000
ORDER BY e.salary DESC;
```

---

## Subqueries

A query within another query.

### 1. Subquery in WHERE ⭐⭐⭐⭐

**Example:** Employees with salary above average

```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

**Output:**

```
Bob   | 55000
Carol | 60000
```

---

### 2. Subquery with IN ⭐⭐⭐⭐

**Example:** Employees in IT or Finance

```sql
SELECT name
FROM employees
WHERE dept_id IN (
    SELECT dept_id
    FROM departments
    WHERE dept_name IN ('IT', 'Finance')
);
```

---

### 3. Correlated Subquery ⭐⭐⭐

Subquery references outer query.

**Example:** Employees earning more than department average

```sql
SELECT e1.name, e1.department, e1.salary
FROM employees e1
WHERE e1.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department = e1.department
);
```

---

## Practice Questions

### Question 1: Basic SELECT ⭐⭐⭐⭐⭐

**Problem:** Write a query to find names of all employees in IT department.

<details>
<summary>Solution</summary>

```sql
SELECT name
FROM employees
WHERE department = 'IT';
```

</details>

---

### Question 2: Aggregate with GROUP BY ⭐⭐⭐⭐

**Problem:** Find department-wise maximum salary.

<details>
<summary>Solution</summary>

```sql
SELECT department, MAX(salary) AS max_salary
FROM employees
GROUP BY department;
```

</details>

---

### Question 3: JOIN ⭐⭐⭐⭐⭐

Given tables:

- `orders`: order_id, customer_id, amount
- `customers`: customer_id, customer_name

**Problem:** Find customer names who have placed orders.

<details>
<summary>Solution</summary>

```sql
SELECT DISTINCT c.customer_name
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id;
```

</details>

---

### Question 4: Subquery ⭐⭐⭐⭐

**Problem:** Find second highest salary.

<details>
<summary>Solution</summary>

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Alternative:**

```sql
SELECT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

</details>

---

### Question 5: Complex Query ⭐⭐⭐⭐

**Problem:** Find departments where average salary > 50000 and employee count > 2.

<details>
<summary>Solution</summary>

```sql
SELECT department, AVG(salary) AS avg_salary, COUNT(*) AS emp_count
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000 AND COUNT(*) > 2;
```

</details>

---

### Question 6: String Operations ⭐⭐⭐

**Problem:** Find employees whose name starts with 'A'.

<details>
<summary>Solution</summary>

```sql
SELECT name
FROM employees
WHERE name LIKE 'A%';
```

**Wildcards:**

- `%` - Any sequence of characters
- `_` - Single character

Examples:

- `'A%'` - Starts with A
- `'%a'` - Ends with a
- `'%an%'` - Contains 'an'
- `'_a%'` - Second character is 'a'
</details>

---

### Question 7: Date Functions ⭐⭐⭐

**Problem:** Find employees hired in 2020.

<details>
<summary>Solution</summary>

```sql
SELECT name, hire_date
FROM employees
WHERE YEAR(hire_date) = 2020;
```

**Alternative:**

```sql
SELECT name, hire_date
FROM employees
WHERE hire_date BETWEEN '2020-01-01' AND '2020-12-31';
```

</details>

---

## Common SQL Interview Questions for TCS NQT

### 1. Difference between WHERE and HAVING? ⭐⭐⭐⭐⭐

| WHERE                            | HAVING                        |
| -------------------------------- | ----------------------------- |
| Filters rows before grouping     | Filters groups after grouping |
| Cannot use aggregate functions   | Can use aggregate functions   |
| Used with SELECT, UPDATE, DELETE | Used with GROUP BY            |

---

### 2. Types of Joins? ⭐⭐⭐⭐⭐

1. **INNER JOIN** - Matching rows from both tables
2. **LEFT JOIN** - All from left + matching from right
3. **RIGHT JOIN** - All from right + matching from left
4. **FULL OUTER JOIN** - All from both tables

---

### 3. Primary Key vs Foreign Key? ⭐⭐⭐⭐⭐

| Primary Key                  | Foreign Key                             |
| ---------------------------- | --------------------------------------- |
| Uniquely identifies each row | References primary key of another table |
| Cannot be NULL               | Can be NULL                             |
| Only one per table           | Multiple per table allowed              |

---

### 4. What is Normalization? ⭐⭐⭐⭐

Process of organizing database to reduce redundancy.

**Normal Forms:**

- **1NF:** Atomic values, no repeating groups
- **2NF:** 1NF + No partial dependencies
- **3NF:** 2NF + No transitive dependencies

---

## 🎯 TCS NQT SQL Tips

1. **Know Joins:** INNER JOIN is most commonly asked
2. **Master GROUP BY:** Often combined with aggregates
3. **Practice Subqueries:** Nested queries are frequent
4. **Understand HAVING vs WHERE:** Common confusion point
5. **Date Functions:** YEAR(), MONTH(), DATE() operations
6. **String Functions:** LIKE, CONCAT, SUBSTRING
7. **NULL Handling:** IS NULL, IS NOT NULL, COALESCE

---

## 📚 Practice Resources

### Must Practice Topics:

- [ ] Basic SELECT with WHERE
- [ ] Aggregate functions (COUNT, SUM, AVG, MAX, MIN)
- [ ] GROUP BY with HAVING
- [ ] INNER JOIN
- [ ] LEFT JOIN
- [ ] Subqueries in WHERE
- [ ] ORDER BY and LIMIT

---

## 💡 Quick Reference

### Common Patterns:

**Find Nth highest salary:**

```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET N-1;
```

**Count duplicates:**

```sql
SELECT column, COUNT(*)
FROM table_name
GROUP BY column
HAVING COUNT(*) > 1;
```

**Delete duplicates (keep one):**

```sql
DELETE t1 FROM table_name t1
INNER JOIN table_name t2
WHERE t1.id > t2.id AND t1.email = t2.email;
```

---

**Master these SQL concepts for TCS NQT success!** 🚀

_SQL is often tested through MCQs or code output prediction in TCS NQT._
