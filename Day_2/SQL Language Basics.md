I'll create a comprehensive lecture note on SQL categories and database/table operations for you.

Let me check if there's existing content in that file:

Perfect! Here's a complete lecture note covering all those topics:

---

# **📚 SQL Language Basics - Complete Lecture Notes**

## **🔹 SQL Categories (DDL, DML, DCL, TCL)**

### Overview

SQL is divided into four main categories based on the type of operations they perform:

```
┌────────────────────────────────────────────────────┐
│              SQL Language Categories               │
├────────────────┬──────────────┬────────────┬───────┤
│      DDL       │     DML      │    DCL     │  TCL  │
│   (Structure)  │   (Data)     │ (Control)  │(Commit)│
└────────────────┴──────────────┴────────────┴───────┘
```

---

### **1. DDL - Data Definition Language**

**Definition**: DDL statements define, modify, and remove database structures (databases, tables, indexes, views, etc.).

#### Characteristics:
- ✅ Deals with **database schema**
- ✅ **Auto-commit** (automatically saves)
- ✅ Cannot be **rolled back** (mostly)
- ✅ Operates on **structure**, not data

#### DDL Commands:

| Command | Purpose | Syntax |
|---------|---------|--------|
| **CREATE** | Create new objects | `CREATE DATABASE/TABLE/INDEX/VIEW` |
| **ALTER** | Modify existing objects | `ALTER TABLE/DATABASE` |
| **DROP** | Delete objects | `DROP DATABASE/TABLE/INDEX/VIEW` |
| **TRUNCATE** | Remove all rows | `TRUNCATE TABLE` |
| **RENAME** | Rename objects | `RENAME TABLE` |

#### Examples:
```sql
-- Create database
CREATE DATABASE company;

-- Create table
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100)
);

-- Alter table
ALTER TABLE employees ADD COLUMN salary DECIMAL(10,2);

-- Drop table
DROP TABLE employees;

-- Truncate table
TRUNCATE TABLE employees;
```

---

### **2. DML - Data Manipulation Language**

**Definition**: DML statements work with data itself (insert, retrieve, update, delete data within tables).

#### Characteristics:
- ✅ Deals with **actual data**
- ✅ **NOT auto-commit** (needs explicit commit)
- ✅ **Can be rolled back** (with transactions)
- ✅ Operates on **data**, not structure

#### DML Commands:

| Command | Purpose | Action |
|---------|---------|--------|
| **SELECT** | Retrieve data | Query/Read |
| **INSERT** | Add new records | Create/Add |
| **UPDATE** | Modify existing records | Modify |
| **DELETE** | Remove records | Remove |

#### Examples:
```sql
-- Insert data
INSERT INTO employees (emp_id, emp_name, salary)
VALUES (1, 'John', 50000);

-- Select data
SELECT * FROM employees;

-- Update data
UPDATE employees SET salary = 55000 WHERE emp_id = 1;

-- Delete data
DELETE FROM employees WHERE emp_id = 1;
```

#### DML with Transactions:
```sql
START TRANSACTION;

INSERT INTO employees VALUES (2, 'Alice', 60000);
UPDATE employees SET salary = 65000 WHERE emp_id = 2;

-- If everything is correct
COMMIT;

-- OR if something went wrong
ROLLBACK;
```

---

### **3. DCL - Data Control Language**

**Definition**: DCL statements control access to data by assigning permissions and privileges to database users.

#### Characteristics:
- ✅ Manages **user permissions**
- ✅ Deals with **security**
- ✅ **Auto-commit** (automatically saves)
- ✅ Operates on **access control**

#### DCL Commands:

| Command | Purpose |
|---------|---------|
| **GRANT** | Give privileges to users |
| **REVOKE** | Remove privileges from users |

#### Examples:
```sql
-- Grant privileges
GRANT SELECT, INSERT, UPDATE ON company.* TO 'user1'@'localhost';

-- Grant all privileges
GRANT ALL PRIVILEGES ON company.* TO 'admin'@'localhost';

-- Grant specific table privileges
GRANT SELECT ON company.employees TO 'viewer'@'localhost';

-- Revoke privileges
REVOKE INSERT, UPDATE ON company.* FROM 'user1'@'localhost';

-- Revoke all privileges
REVOKE ALL PRIVILEGES ON company.* FROM 'user1'@'localhost';

-- Show granted privileges
SHOW GRANTS FOR 'user1'@'localhost';
```

#### Privilege Types:

| Privilege | Description |
|-----------|-------------|
| **SELECT** | Query data from tables |
| **INSERT** | Add new records |
| **UPDATE** | Modify existing records |
| **DELETE** | Remove records |
| **ALTER** | Modify table structure |
| **DROP** | Delete tables/databases |
| **CREATE** | Create new objects |
| **INDEX** | Create/drop indexes |
| **ALL** | All privileges |

---

### **4. TCL - Transaction Control Language**

**Definition**: TCL statements manage transactions to ensure data integrity and consistency during multiple operations.

#### Characteristics:
- ✅ Manages **transactions**
- ✅ Ensures **data consistency**
- ✅ Allows **rollback** of changes
- ✅ Implements **ACID properties**

#### TCL Commands:

| Command | Purpose |
|---------|---------|
| **COMMIT** | Save all changes permanently |
| **ROLLBACK** | Undo all changes since transaction start |
| **SAVEPOINT** | Create a rollback point within transaction |
| **START TRANSACTION** | Begin a transaction |

#### Examples:

**Basic Transaction:**
```sql
START TRANSACTION;

INSERT INTO employees (emp_id, emp_name) VALUES (1, 'John');
INSERT INTO employees (emp_id, emp_name) VALUES (2, 'Alice');

COMMIT;  -- Save all changes
```

**Transaction with Rollback:**
```sql
START TRANSACTION;

INSERT INTO employees VALUES (1, 'John', 50000);
UPDATE employees SET salary = 60000 WHERE emp_id = 1;

-- If error occurs or you change your mind
ROLLBACK;  -- Undo all changes
```

**Using Savepoint:**
```sql
START TRANSACTION;

INSERT INTO employees VALUES (1, 'John', 50000);
SAVEPOINT point1;

INSERT INTO employees VALUES (2, 'Alice', 55000);
SAVEPOINT point2;

-- Rollback to point2 (undo second insert only)
ROLLBACK TO SAVEPOINT point2;

COMMIT;  -- Only first insert is saved
```

---

### **SQL Categories - Quick Comparison**

| Aspect | DDL | DML | DCL | TCL |
|--------|-----|-----|-----|-----|
| **Purpose** | Define structure | Manipulate data | Control access | Manage transactions |
| **Auto-commit** | Yes | No | Yes | No |
| **Rollback** | No | Yes | No | Yes |
| **Affects** | Schema/Objects | Data | Permissions | Transactions |
| **Examples** | CREATE, ALTER, DROP | INSERT, UPDATE, DELETE, SELECT | GRANT, REVOKE | COMMIT, ROLLBACK |

---

## **🔹 Creating Database**

### Syntax

```sql
CREATE DATABASE database_name;
```

### Basic Example

```sql
-- Create a simple database
CREATE DATABASE company;
```

### Full Example with Options

```sql
-- Create database with character set and collation
CREATE DATABASE company
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

### Parameters Explained

| Parameter | Description | Example |
|-----------|-------------|---------|
| **CHARACTER SET** | Define character encoding | `utf8mb4`, `latin1`, `utf8` |
| **COLLATE** | Define sorting/comparison rules | `utf8mb4_unicode_ci` |

### Character Sets & Collations

**Common Character Sets:**
```sql
-- UTF-8 (recommended for international text)
CREATE DATABASE company CHARACTER SET utf8mb4;

-- Latin1 (English/Western European)
CREATE DATABASE company CHARACTER SET latin1;

-- ASCII (English only)
CREATE DATABASE company CHARACTER SET ascii;
```

**Collation Examples:**
```sql
-- Case-insensitive (ci)
utf8mb4_unicode_ci

-- Case-sensitive (cs)
utf8mb4_unicode_cs

-- Binary (exact byte comparison)
utf8mb4_bin
```

### Conditional Creation

```sql
-- Create database only if it doesn't exist
CREATE DATABASE IF NOT EXISTS company;
```

### Listing Databases

```sql
-- Show all databases
SHOW DATABASES;

-- Show specific database info
SHOW CREATE DATABASE company;
```

### Using a Database

```sql
-- Select a database to use
USE company;

-- All subsequent queries will be on this database
```

### Best Practices

✅ Always use `IF NOT EXISTS` in scripts  
✅ Use `utf8mb4` for international support  
✅ Use meaningful database names  
✅ Use lowercase for consistency

---

## **🔹 Dropping Database**

### Syntax

```sql
DROP DATABASE database_name;
```

### Basic Example

```sql
-- Drop a database permanently
DROP DATABASE company;
```

### Safe Deletion

```sql
-- Drop database only if it exists (prevents errors)
DROP DATABASE IF EXISTS company;
```

### ⚠️ Important Warnings

🔴 **Permanent**: Deletes entire database and all tables  
🔴 **Cannot be undone**: No automatic backup  
🔴 **Users affected**: All users lose access  
🔴 **No rollback**: Cannot undo with ROLLBACK

### Verification Before Dropping

```sql
-- Check if database exists
SHOW DATABASES;

-- Show all tables in database (backup info)
USE company;
SHOW TABLES;

-- Get database creation statement
SHOW CREATE DATABASE company;
```

### Backup Before Dropping (Recommended)

#### Using mysqldump:
```bash
# Backup database before dropping
mysqldump -u root -p company > company_backup.sql

# Then drop
DROP DATABASE company;

# Restore if needed
mysql -u root -p company < company_backup.sql
```

### Drop Multiple Databases

```sql
-- Drop multiple databases
DROP DATABASE IF EXISTS company;
DROP DATABASE IF EXISTS school;
DROP DATABASE IF EXISTS hospital;
```

---

## **🔹 Creating Table**

### Basic Syntax

```sql
CREATE TABLE table_name (
    column_name1 data_type constraint,
    column_name2 data_type constraint,
    ...
    PRIMARY KEY (column_name)
);
```

### Simple Example

```sql
CREATE TABLE students (
    student_id INT,
    name VARCHAR(100),
    email VARCHAR(100),
    age INT
);
```

### Comprehensive Example

```sql
CREATE TABLE employees (
    -- Column definitions
    emp_id INT AUTO_INCREMENT PRIMARY KEY,
    emp_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    salary DECIMAL(10, 2) DEFAULT 30000,
    department VARCHAR(50),
    hire_date DATE NOT NULL,
    
    -- Table constraints
    UNIQUE KEY unique_email (email),
    FOREIGN KEY (department) REFERENCES departments(dept_name)
);
```

### Data Types

#### Numeric Types:
| Type | Range | Use Case |
|------|-------|----------|
| **TINYINT** | -128 to 127 | Boolean, small integers |
| **SMALLINT** | -32,768 to 32,767 | Small ranges |
| **INT** | -2.1B to 2.1B | General integers |
| **BIGINT** | -9.2Q to 9.2Q | Large integers |
| **DECIMAL(p,s)** | Precise decimals | Money, percentages |
| **FLOAT** | Approximate decimals | Scientific calculations |

#### String Types:
| Type | Max Length | Use Case |
|------|-----------|----------|
| **CHAR(n)** | n bytes | Fixed length (IDs) |
| **VARCHAR(n)** | n bytes | Variable length (names) |
| **TEXT** | 65KB | Long text |
| **LONGTEXT** | 4GB | Very long text |

#### Date/Time Types:
| Type | Format | Range |
|------|--------|-------|
| **DATE** | YYYY-MM-DD | 1000-01-01 to 9999-12-31 |
| **TIME** | HH:MM:SS | -838:59:59 to 838:59:59 |
| **DATETIME** | YYYY-MM-DD HH:MM:SS | Combined date and time |
| **TIMESTAMP** | YYYY-MM-DD HH:MM:SS | With timezone support |
| **YEAR** | YYYY | 1901-2155 |

### Column Constraints

| Constraint | Description | Example |
|-----------|-------------|---------|
| **PRIMARY KEY** | Unique identifier, cannot be NULL | `emp_id INT PRIMARY KEY` |
| **UNIQUE** | All values must be unique | `email VARCHAR(100) UNIQUE` |
| **NOT NULL** | Column must have a value | `name VARCHAR(100) NOT NULL` |
| **NULL** | Column can be empty (default) | `phone VARCHAR(15) NULL` |
| **DEFAULT** | Set default value | `status VARCHAR(20) DEFAULT 'active'` |
| **CHECK** | Validate data | `age INT CHECK (age >= 18)` |
| **AUTO_INCREMENT** | Auto-generate sequential values | `id INT AUTO_INCREMENT` |
| **FOREIGN KEY** | Reference another table | `dept_id INT FOREIGN KEY` |

### Full Example with All Constraints

```sql
CREATE TABLE users (
    -- Primary key with auto-increment
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    
    -- Not null and unique
    username VARCHAR(50) NOT NULL UNIQUE,
    
    -- Not null with default
    email VARCHAR(100) NOT NULL,
    
    -- Data validation
    age INT CHECK (age >= 18),
    
    -- Default value
    status VARCHAR(20) DEFAULT 'active',
    
    -- Foreign key relationship
    company_id INT,
    FOREIGN KEY (company_id) REFERENCES companies(company_id),
    
    -- Timestamp for creation
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Unique constraint on multiple columns
    UNIQUE KEY unique_email (email)
);
```

### Checking Table Structure

```sql
-- Show table creation statement
SHOW CREATE TABLE employees;

-- Show table structure
DESC employees;
-- OR
DESCRIBE employees;

-- Show columns information
SHOW COLUMNS FROM employees;

-- Show table status
SHOW TABLE STATUS FROM database_name WHERE Name='employees';
```

### Creating Table from Another Table

```sql
-- Copy structure and data
CREATE TABLE employees_backup AS
SELECT * FROM employees;

-- Copy structure only (WHERE 0 makes it false)
CREATE TABLE employees_copy AS
SELECT * FROM employees WHERE 0=1;
```

---

## **🔹 Alter Table**

### Purpose
Modify table structure after creation (add, modify, delete columns, add constraints, etc.).

### Adding Columns

```sql
-- Add single column
ALTER TABLE employees
ADD COLUMN phone VARCHAR(15);

-- Add column at specific position
ALTER TABLE employees
ADD COLUMN phone VARCHAR(15) AFTER email;

-- Add column at beginning
ALTER TABLE employees
ADD COLUMN phone VARCHAR(15) FIRST;

-- Add multiple columns
ALTER TABLE employees
ADD COLUMN phone VARCHAR(15),
ADD COLUMN address TEXT,
ADD COLUMN hire_date DATE;
```

### Modifying Columns

```sql
-- Change data type
ALTER TABLE employees
MODIFY COLUMN salary DECIMAL(12, 2);

-- Change column name and type
ALTER TABLE employees
CHANGE COLUMN emp_name employee_name VARCHAR(150);

-- Add NOT NULL constraint
ALTER TABLE employees
MODIFY COLUMN email VARCHAR(100) NOT NULL;

-- Change default value
ALTER TABLE employees
MODIFY COLUMN status VARCHAR(20) DEFAULT 'inactive';
```

### Dropping Columns

```sql
-- Drop single column
ALTER TABLE employees
DROP COLUMN phone;

-- Drop multiple columns
ALTER TABLE employees
DROP COLUMN phone,
DROP COLUMN address;
```

### Adding Constraints

```sql
-- Add primary key
ALTER TABLE employees
ADD PRIMARY KEY (emp_id);

-- Add unique constraint
ALTER TABLE employees
ADD UNIQUE (email);

-- Add foreign key
ALTER TABLE employees
ADD FOREIGN KEY (dept_id) REFERENCES departments(dept_id);

-- Add check constraint
ALTER TABLE employees
ADD CONSTRAINT check_salary CHECK (salary > 0);
```

### Dropping Constraints

```sql
-- Drop primary key
ALTER TABLE employees
DROP PRIMARY KEY;

-- Drop unique constraint
ALTER TABLE employees
DROP INDEX unique_email;

-- Drop foreign key
ALTER TABLE employees
DROP FOREIGN KEY employees_ibfk_1;

-- Drop check constraint
ALTER TABLE employees
DROP CONSTRAINT check_salary;
```

### Renaming Columns

```sql
-- Rename column (also can change type)
ALTER TABLE employees
CHANGE COLUMN old_name new_name VARCHAR(100);

-- Using RENAME COLUMN (MySQL 8.0+)
ALTER TABLE employees
RENAME COLUMN emp_name TO employee_name;
```

### Comprehensive Alter Examples

```sql
-- Add and modify multiple things
ALTER TABLE employees
ADD COLUMN performance_rating DECIMAL(3,2) DEFAULT 0,
MODIFY COLUMN salary DECIMAL(12,2),
CHANGE COLUMN emp_name full_name VARCHAR(150) NOT NULL,
DROP COLUMN outdated_field;

-- Change table engine
ALTER TABLE employees
ENGINE=InnoDB;

-- Change character set
ALTER TABLE employees
CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Change auto-increment value
ALTER TABLE employees
AUTO_INCREMENT=1000;

-- Add table comment
ALTER TABLE employees
COMMENT = 'Stores employee information';
```

---

## **🔹 Rename Table**

### Method 1: Using RENAME

```sql
-- Simple rename
RENAME TABLE old_table_name TO new_table_name;

-- Rename multiple tables
RENAME TABLE 
    table1 TO table1_old,
    table2 TO table2_new,
    table3 TO table3_archive;
```

### Method 2: Using ALTER TABLE

```sql
-- Rename using ALTER
ALTER TABLE old_table_name 
RENAME TO new_table_name;

-- Alternative syntax
ALTER TABLE old_table_name 
RENAME new_table_name;
```

### Renaming Across Databases

```sql
-- Move table to different database
RENAME TABLE current_db.table_name TO new_db.table_name;

-- Using ALTER
ALTER TABLE current_db.table_name 
RENAME TO new_db.new_table_name;
```

### Complete Examples

```sql
-- Rename employees table to staff
RENAME TABLE employees TO staff;

-- Rename and move
RENAME TABLE company.employees TO company_archive.employees_2024;

-- Multiple renames at once
RENAME TABLE 
    users TO customers,
    products TO items,
    orders TO transactions;
```

### Important Notes

⚠️ **Cannot rename** table while it's locked  
⚠️ **Foreign keys** may be affected (check references)  
⚠️ **Applications** using old name will break  
⚠️ **Views** referencing old name may need updating

### Checking Table Names

```sql
-- List all tables
SHOW TABLES;

-- Find table by pattern
SHOW TABLES LIKE 'employee%';

-- Get table creation statement
SHOW CREATE TABLE table_name;
```

---

## **🔹 Truncate Table**

### Syntax

```sql
TRUNCATE TABLE table_name;
```

### What TRUNCATE Does

```
Removes all rows from table
↓
Keeps table structure intact
↓
Cannot be rolled back (mostly)
↓
Resets AUTO_INCREMENT
```

### Basic Example

```sql
-- Remove all data from employees table
TRUNCATE TABLE employees;

-- Table structure remains, all rows deleted
```

### TRUNCATE vs DELETE vs DROP

| Operation | Rows | Structure | Speed | Auto_Increment | Rollback |
|-----------|------|-----------|-------|----------------|----------|
| **TRUNCATE** | ❌ Removed | ✅ Kept | ⚡ Fast | 🔄 Reset | ❌ No |
| **DELETE** | ❌ Removed | ✅ Kept | 🐢 Slow | ✅ Kept | ✅ Yes |
| **DROP** | ❌ Removed | ❌ Removed | ⚡ Fast | N/A | ❌ No |

### Detailed Comparison

```sql
-- DELETE: Slow, can rollback, keeps auto_increment
DELETE FROM employees;  -- Removes rows one by one
ROLLBACK;  -- Can undo this

-- TRUNCATE: Fast, cannot rollback, resets auto_increment
TRUNCATE TABLE employees;  -- Removes all at once
-- Cannot be undone

-- DROP: Removes entire table
DROP TABLE employees;  -- Table structure also removed
```

### Examples

```sql
-- Truncate single table
TRUNCATE TABLE employees;

-- Truncate and verify
TRUNCATE TABLE orders;
SELECT COUNT(*) FROM orders;  -- Returns 0

-- Check auto_increment reset
SELECT AUTO_INCREMENT 
FROM information_schema.TABLES 
WHERE TABLE_NAME='employees';  -- Will be 1

-- Truncate multiple tables (one at a time)
TRUNCATE TABLE customers;
TRUNCATE TABLE orders;
TRUNCATE TABLE payments;
```

### Foreign Key Constraints with TRUNCATE

```sql
-- If table has foreign key references, use:
SET FOREIGN_KEY_CHECKS=0;
TRUNCATE TABLE employees;
SET FOREIGN_KEY_CHECKS=1;

-- Or delete with CASCADE
DELETE FROM employees;
FLUSH TABLES;
TRUNCATE TABLE employees;
```

### When to Use TRUNCATE

✅ Need to **clear all data** quickly  
✅ Don't need to **preserve auto_increment**  
✅ **No rollback needed**  
✅ **Performance critical** (large tables)

### When NOT to Use TRUNCATE

❌ Need to **rollback** changes  
❌ Foreign key constraints  
❌ Want to **keep auto_increment** value  
❌ Need to **log deletions**

---

## **🔹 Drop Table**

### Syntax

```sql
DROP TABLE table_name;
```

### Basic Example

```sql
-- Remove table permanently
DROP TABLE employees;
```

### Safe Deletion

```sql
-- Drop only if table exists (prevents errors)
DROP TABLE IF EXISTS employees;
```

### Dropping Multiple Tables

```sql
-- Drop multiple tables at once
DROP TABLE IF EXISTS employees, departments, salary;

-- Drop multiple (without IF EXISTS)
DROP TABLE employees, departments;
```

### What DROP Does

```
Removes complete table
↓
Deletes all data
↓
Deletes structure
↓
Deletes indexes
↓
Deletes constraints
↓
Cannot be rolled back
```

### DROP vs TRUNCATE vs DELETE

| Aspect | DROP | TRUNCATE | DELETE |
|--------|------|----------|--------|
| **Data Removed** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Structure Removed** | ✅ Yes | ❌ No | ❌ No |
| **Indexes Removed** | ✅ Yes | ❌ No | ❌ No |
| **Constraints Removed** | ✅ Yes | ❌ No | ❌ No |
| **Speed** | ⚡ Fast | ⚡ Very Fast | 🐢 Slow |
| **Rollback Possible** | ❌ No | ❌ No | ✅ Yes (in transaction) |
| **Space Released** | ✅ Yes | ✅ Yes | ❌ No |

### Before Dropping - Important Steps

#### 1. Verify Table Contents
```sql
-- Check table structure
DESC table_name;

-- Count rows
SELECT COUNT(*) FROM table_name;

-- Preview data
SELECT * FROM table_name LIMIT 5;
```

#### 2. Check Dependencies
```sql
-- Find foreign key references
SELECT TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_NAME = 'employees'
AND TABLE_SCHEMA = 'company';

-- Find views using table
SELECT TABLE_NAME FROM INFORMATION_SCHEMA.VIEWS
WHERE TABLE_SCHEMA = 'company';
```

#### 3. Backup Data
```sql
-- Export table data
mysqldump -u root -p company employees > employees_backup.sql

-- Create backup table
CREATE TABLE employees_backup AS SELECT * FROM employees;
```

### Examples

```sql
-- Drop single table
DROP TABLE employees;

-- Drop with condition
DROP TABLE IF EXISTS temp_employees;

-- Drop multiple tables
DROP TABLE IF EXISTS 
    employees, 
    departments, 
    salary, 
    projects;

-- Drop table and recreate
DROP TABLE IF EXISTS users;
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE
);
```

### Handling Foreign Keys

```sql
-- If table has foreign key constraints:

-- Option 1: Disable checks temporarily
SET FOREIGN_KEY_CHECKS=0;
DROP TABLE employees;
SET FOREIGN_KEY_CHECKS=1;

-- Option 2: Drop dependent tables first
DROP TABLE IF EXISTS salary;
DROP TABLE IF EXISTS attendance;
DROP TABLE IF EXISTS employees;

-- Option 3: Drop parent table with CASCADE
-- (Depends on constraint definition)
```

### ⚠️ Critical Warnings

🔴 **Permanent deletion** - Cannot undo without backup  
🔴 **Cascading deletes** - May affect related tables  
🔴 **Data loss** - All data is gone  
🔴 **Application impact** - Queries will fail  
🔴 **No rollback** - Cannot use ROLLBACK

### Recovery After Accidental DROP

```bash
# Restore from backup (if available)
mysql -u root -p database_name < table_backup.sql

# Check binary logs (if enabled)
mysqlbinlog mysql-bin.000001 | grep "DROP TABLE"
```

---

## **📊 Quick Reference Table**

| Operation | Command | Effect | Rollback | Speed |
|-----------|---------|--------|----------|-------|
| **CREATE DB** | `CREATE DATABASE db` | New database | No | Fast |
| **DROP DB** | `DROP DATABASE db` | Delete database | No | Fast |
| **CREATE TABLE** | `CREATE TABLE t` | New table | No | Fast |
| **ALTER TABLE** | `ALTER TABLE t` | Modify structure | No | Varies |
| **RENAME TABLE** | `RENAME TABLE t` | Rename table | No | Fast |
| **TRUNCATE** | `TRUNCATE TABLE t` | Delete all rows | No* | Very Fast |
| **DROP TABLE** | `DROP TABLE t` | Delete table | No | Fast |

*TRUNCATE might be rollback-able in transaction mode depending on settings.

---

This comprehensive lecture note covers all SQL basics! You can now copy this into your **SQL Language Basics.md** file in Day_2.