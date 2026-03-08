# SQL Task 10: Employees and Departments

This project demonstrates the use of SQL for database creation, table relations, complex joins, and SQL views. It highlights the workflow of managing employee and department data and explores the limitations of updating views that involve multiple tables.

## Project Overview

The main objective of this project is to:

1.  **Design a relational database** with two related tables: `employees` and `departments`.
2.  **Perform data analysis** using complex `JOIN` operations.
3.  **Encapsulate business logic** using SQL `VIEW`s.
4.  **Understand the restrictions** when inserting data into views that contain joins.

## Database Schema

### Departments Table

- `dept_id` (INT, PRIMARY KEY): Unique identifier for the department.
- `dept_name` (VARCHAR): Name of the department (e.g., HR, IT, Finance).

### Employees Table

- `emp_id` (INT, PRIMARY KEY): Unique identifier for the employee.
- `emp_name` (VARCHAR): Name of the employee.
- `salary` (DECIMAL): Employee's salary.
- `dept_id` (INT, FOREIGN KEY): Reference to the department the employee belongs to.

## SQL Operations

The script `task10.sql` performs the following operations:

- **Setup**: Creates the `task10` database and defines the `departments` and `employees` tables with a foreign key relationship.
- **Data Population**: Inserts sample data into both tables.
- **Joint Analysis**: Executes a query that joins `employees` and `departments` to display employee details along with their department names.
- **View Creation**: Creates a view named `emp_department_view` based on the join query for easier access to combined data.
- **Filtering & Sorting**: Demonstrates how to query the view with specific conditions (e.g., filtering by 'IT' department) and sorting results by salary.
- **View Updatability Test**: Attempts to insert data through the view and documents why it fails (due to the join operation).

## How to Run

1.  Open your SQL environment (e.g., MySQL Workbench, PostgreSQL, etc.).
2.  Run the script provided in `task10.sql`.
3.  Observe the results of the queries and the output of the view insertion test.
