# MySQL Assignment 1 – DDL Commands and Constraints

## Project Overview
This project demonstrates MySQL Data Definition Language (DDL) commands and database constraints. It covers database creation, table creation, table modifications, table renaming, truncation, dropping tables, and implementing constraints to maintain data accuracy and integrity.

## Tools Used
- MySQL
- MySQL Workbench
- SQL

## Part 1: DDL Commands

The following operations were performed:

1. **CREATE** – Created the database `employees_db` and three tables:
   - Departments
   - Location
   - Employees

2. **ALTER** – Modified the Employees table:
   - Added an `email` column.
   - Modified the `designation` column size from VARCHAR(100) to VARCHAR(250).
   - Dropped the `age` column.
   - Renamed `hire_date` to `date_of_joining`.

3. **RENAME** – Renamed:
   - Departments to `departments_info`.
   - Location to `locations`.

4. **TRUNCATE** – Removed all records from the Employees table while retaining its structure.

5. **DROP** – Dropped the Employees table and the `employees_db` database.

## Part 2: Database Constraints

Recreated the `employee` database and created three tables with the following constraints:

| Table | Constraints |
|---|---|
| Departments | PRIMARY KEY, NOT NULL, UNIQUE |
| Locations | PRIMARY KEY, AUTO_INCREMENT, NOT NULL, UNIQUE |
| Employees | PRIMARY KEY, AUTO_INCREMENT, NOT NULL, ENUM, CHECK, DEFAULT, FOREIGN KEY |

### Constraint Testing

The following constraints were tested:

- PRIMARY KEY – Prevents duplicate identifiers.
- AUTO_INCREMENT – Generates sequential IDs.
- NOT NULL – Prevents missing employee names.
- UNIQUE – Prevents duplicate department names.
- ENUM – Allows only 'M' or 'F' for gender.
- CHECK – Ensures employee age is 18 or above.
- DEFAULT – Automatically assigns the current date to `hire_date`.
- FOREIGN KEY – Maintains valid department and location references.

## Key Learning Outcomes

- Understanding MySQL DDL commands.
- Creating relational database tables.
- Applying primary and foreign key relationships.
- Modifying existing table structures.
- Implementing constraints for data integrity.
- Identifying and correcting SQL errors.

## Conclusion

This assignment provided practical experience in database creation, table management, SQL constraints, and relational database design using MySQL.

**Author:** Subashini RK
