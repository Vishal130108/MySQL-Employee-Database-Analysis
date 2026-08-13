# MySQL Employee Database Analysis

## Project Overview

This project demonstrates the practical use of **MySQL and SQL** for creating, managing, and analyzing employee data within a relational database.

The project covers database and table creation, data insertion, data retrieval, filtering, sorting, aggregation, grouping, conditional filtering, data updates, and SQL JOIN operations.

The analysis is performed using an Employee database containing **Departments, Locations, and Employees** tables.

## Objectives

- Build a relational employee database using MySQL
- Work with multiple related tables
- Insert and manage employee data
- Retrieve unique values using `DISTINCT`
- Use column aliases with `AS`
- Filter records using `WHERE`
- Update missing data using `UPDATE`
- Sort records using `ORDER BY`
- Restrict results using `LIMIT`
- Perform aggregate calculations
- Analyze grouped data using `GROUP BY`
- Filter grouped results using `HAVING`
- Combine related data using `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN`

## Database Schema

The database consists of three tables:

### Departments

| Column | Description |
|---|---|
| `department_id` | Unique identifier for a department |
| `department_name` | Name of the department |

### Locations

| Column | Description |
|---|---|
| `location_id` | Unique identifier for a location |
| `location_name` | Name of the location |

### Employees

| Column | Description |
|---|---|
| `employee_id` | Unique identifier for an employee |
| `employee_name` | Employee name |
| `gender` | Employee gender |
| `age` | Employee age |
| `hire_date` | Employee joining date |
| `designation` | Employee job designation |
| `department_id` | Reference to the Departments table |
| `location_id` | Reference to the Locations table |
| `salary` | Employee salary |

## Database Relationships

The database uses foreign-key relationships to connect employee records with their departments and locations.

- `Employees.department_id` → `Departments.department_id`
- `Employees.location_id` → `Locations.location_id`

```text
Departments
    |
    | department_id
    |
    v
Employees
    |
    | location_id
    |
    v
Locations
```

## SQL Analysis

### 1. Distinct Salaries

Retrieve unique salary values from the Employees table.

```sql
SELECT DISTINCT salary
FROM Employees;
```

### 2. Column Aliases

Display employee age and salary using meaningful aliases.

```sql
SELECT
    age AS Employee_Age,
    salary AS Employee_Salary
FROM Employees;
```

### 3. Filtering with WHERE

Retrieve employees with a salary greater than 50,000 who were hired before January 1, 2016.

```sql
SELECT *
FROM Employees
WHERE salary > 50000
  AND hire_date < '2016-01-01';
```

### 4. Updating Missing Data

Update the missing designation for the relevant employee record.

```sql
UPDATE Employees
SET designation = 'Data Scientist'
WHERE employee_id = 5004;
```

### 5. Sorting with ORDER BY

Sort employees by department ID in ascending order and salary in descending order.

```sql
SELECT *
FROM Employees
ORDER BY department_id ASC, salary DESC;
```

### 6. Limiting Results

Display the first five employees hired in 2018.

```sql
SELECT *
FROM Employees
WHERE hire_date >= '2018-01-01'
  AND hire_date < '2019-01-01'
ORDER BY hire_date ASC
LIMIT 5;
```

## Aggregate Functions

### Total Finance Department Salary

```sql
SELECT SUM(salary) AS Total_Finance_Salary
FROM Employees
WHERE department_id = 7;
```

### Minimum Employee Age

```sql
SELECT MIN(age) AS Minimum_Age
FROM Employees;
```

## GROUP BY Analysis

### Maximum Salary by Location

```sql
SELECT
    location_id,
    MAX(salary) AS Maximum_Salary
FROM Employees
GROUP BY location_id;
```

### Average Salary for Analyst Designations

```sql
SELECT
    designation,
    AVG(salary) AS Average_Salary
FROM Employees
WHERE designation LIKE '%Analyst%'
GROUP BY designation;
```

## HAVING Analysis

### Departments with Fewer Than Three Employees

```sql
SELECT
    department_id,
    COUNT(*) AS Employee_Count
FROM Employees
GROUP BY department_id
HAVING COUNT(*) < 3;
```

### Locations with Female Employees Having Average Age Below 30

```sql
SELECT
    location_id,
    AVG(age) AS Average_Age
FROM Employees
WHERE gender = 'F'
GROUP BY location_id
HAVING AVG(age) < 30;
```

## JOIN Analysis

### INNER JOIN

Retrieve employee names, designations, and department names.

```sql
SELECT
    e.employee_name,
    e.designation,
    d.department_name
FROM Employees e
INNER JOIN Departments d
    ON e.department_id = d.department_id;
```

### LEFT JOIN

Display all departments and the number of employees in each department, including departments with no employees.

```sql
SELECT
    d.department_name,
    COUNT(e.employee_id) AS Employee_Count
FROM Departments d
LEFT JOIN Employees e
    ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;
```

### RIGHT JOIN

Display all locations and the employees assigned to each location.

```sql
SELECT
    l.location_name,
    e.employee_name
FROM Employees e
RIGHT JOIN Locations l
    ON e.location_id = l.location_id;
```

## SQL Concepts Demonstrated

- `SELECT`
- `DISTINCT`
- `AS`
- `WHERE`
- `AND`
- `LIKE`
- `UPDATE`
- `ORDER BY`
- `LIMIT`
- `SUM()`
- `MIN()`
- `MAX()`
- `AVG()`
- `COUNT()`
- `GROUP BY`
- `HAVING`
- `INNER JOIN`
- `LEFT JOIN`
- `RIGHT JOIN`
- Primary Keys
- Foreign Keys
- Relational Database Concepts

## Tools & Technologies

- **MySQL**
- **MySQL Workbench**
- **SQL**

## Project Structure

```text
MySQL-Employee-Database-Analysis/
├── README.md
├── SQL/
│   ├── database_setup.sql
│   ├── data_insertion.sql
│   └── assignment_queries.sql
└── Screenshots/
    ├── database_creation.png
    ├── table_creation.png
    ├── data_insertion.png
    ├── distinct_salary.png
    ├── aliases.png
    ├── where_clause.png
    ├── update_missing_data.png
    ├── order_by.png
    ├── limit.png
    ├── aggregate_functions.png
    ├── group_by.png
    ├── having.png
    ├── inner_join.png
    ├── left_join.png
    └── right_join.png
```
## Key Learning Outcomes

This project provided hands-on experience in:

- Designing a relational database structure
- Working with multiple related tables
- Writing SQL queries for data analysis
- Filtering and sorting records
- Performing aggregate calculations
- Grouping data for analytical purposes
- Applying conditions to grouped data
- Updating missing records
- Working with primary and foreign keys
- Combining data from multiple tables using JOIN operations
- Using MySQL Workbench for SQL development and analysis

## Author

**Vishal Kannan**

Aspiring Data Analyst

**Skills:** SQL | MySQL | Excel | Power BI | Python | Data Analysis | Data Visualization
