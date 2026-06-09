
# 4️⃣ Constraints 

In SQL, **constraints** are rules that enforce data integrity in your tables. They help ensure that only valid, consistent data is stored.

This tutorial covers these common constraint types:

- 🔹 **Primary Key (PK)**
- 🔗 **Foreign Key (FK)**
- 🌟 **Unique**
- 🚫 **Not Null**
- 📌 **Default**
- ✔ **Check Constraint**

---

## 0️⃣ Prerequisites / Assumptions

This guide uses standard SQL syntax that works across most relational databases (MySQL, PostgreSQL, SQL Server, SQLite—with minor differences in enforcement/behavior).

> If you tell me which database you use (PostgreSQL/MySQL/SQL Server/SQLite), I can tailor the exact syntax.

---

## 1️⃣ 🔑 Primary Key (PRIMARY KEY)

### ✅ What it does
A **Primary Key** uniquely identifies each row in a table.

**Rules:**
- Must be **unique**
- Cannot be **NULL**
- A table usually has **one** primary key (but SQL allows composite keys)

### 🎯 When to use
Use a primary key for the “identity” of an entity:
- `user_id`
- `order_id`
- `product_id`

### 🧾 Example: Single-column Primary Key
```sql
CREATE TABLE users (
  user_id INT PRIMARY KEY,
  username VARCHAR(50) NOT NULL
);
```

### 🧩 Composite Primary Key
A **composite key** uses multiple columns to form a unique identifier.

Example: An order contains items; item identity could be `(order_id, product_id)`:

```sql
CREATE TABLE order_items (
  order_id INT,
  product_id INT,
  quantity INT,
  PRIMARY KEY (order_id, product_id)
);
```

---

## 2️⃣ 🔗 Foreign Key (FOREIGN KEY)

### ✅ What it does
A **Foreign Key** ensures referential integrity between two tables.

It references a **Primary Key** (or **Unique Key**) in another table.

**Rules:**
- Values must either:
    - match a referenced key in the parent table, or
    - be **NULL** (if the FK column allows NULL)

### 🎯 When to use
Use foreign keys to model relationships:
- `orders.customer_id` → `customers.customer_id`
- `order_items.order_id` → `orders.order_id`

### 🧾 Step-by-step Example

#### 2.1 Create parent table
```sql
CREATE TABLE customers (
  customer_id INT PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);
```

#### 2.2 Create child table with foreign key
```sql
CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  customer_id INT,
  order_date DATE NOT NULL,
  FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
);
```

### 🔁 Common FK options
Some databases allow actions on update/delete.

Example:
```sql
FOREIGN KEY (customer_id)
REFERENCES customers(customer_id)
ON DELETE CASCADE
ON UPDATE CASCADE;
```

- `CASCADE`: automatically remove/update dependent rows
- `RESTRICT`: prevent deletion if referenced rows exist
- `SET NULL`: set FK column to NULL when parent row is deleted (requires FK column nullable)

---

## 3️⃣ 🌟 Unique (UNIQUE)

### ✅ What it does
The **UNIQUE** constraint ensures a column (or group of columns) has **no duplicate values**.

### Key differences vs Primary Key
- **Unique column(s) can be NULL** in many SQL databases (depending on DB rules).
- Primary key **cannot be NULL**.

### 🧾 Example: Unique on one column
```sql
CREATE TABLE users (
  user_id INT PRIMARY KEY,
  email VARCHAR(255) UNIQUE
);
```

### 🧩 Composite Unique Constraint
```sql
CREATE TABLE enrollments (
  student_id INT NOT NULL,
  course_id INT NOT NULL,
  semester VARCHAR(20) NOT NULL,
  UNIQUE (student_id, course_id, semester)
);
```

---

## 4️⃣ 🚫 Not Null (NOT NULL)

### ✅ What it does
**NOT NULL** prevents a column from storing `NULL`.

### 🎯 When to use
Use it for fields that must always exist:
- `name`
- `price`
- `created_at`

### 🧾 Example
```sql
CREATE TABLE products (
  product_id INT PRIMARY KEY,
  product_name VARCHAR(100) NOT NULL,
  price DECIMAL(10,2) NOT NULL
);
```

### Note
`NOT NULL` is often paired with:
- Primary Key (implicitly not null for PK)
- Required columns

---

## 5️⃣ 📌 Default (DEFAULT)

### ✅ What it does
**DEFAULT** provides a fallback value when you do not explicitly supply a value.

### 🎯 When to use
Use it for:
- timestamps
- status flags
- numeric defaults (like 0)
- boolean defaults (like false)

### 🧾 Example: Default status
```sql
CREATE TABLE tickets (
  ticket_id INT PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  status VARCHAR(20) DEFAULT 'open'
);
```

### 🧾 Example: Default quantity
```sql
CREATE TABLE order_items (
  order_id INT,
  product_id INT,
  quantity INT DEFAULT 1,
  PRIMARY KEY (order_id, product_id)
);
```

### 🕒 Example: Default date/time (varies by DB)
PostgreSQL:
```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

MySQL:
```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

SQL Server:
```sql
created_at DATETIME DEFAULT GETDATE()
```

---

## 6️⃣ ✔ Check Constraint (CHECK)

### ✅ What it does
A **CHECK** constraint validates that values satisfy a logical condition.

It prevents invalid values from being inserted/updated.

### 🎯 When to use
- enforce ranges: `age >= 0`
- enforce allowed values: `status IN ('open','closed')`
- enforce formatting rules (basic checks)

### 🧾 Example: Range constraint
```sql
CREATE TABLE users (
  user_id INT PRIMARY KEY,
  age INT CHECK (age >= 0 AND age <= 120)
);
```

### 🧾 Example: Allowed values
```sql
CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  status VARCHAR(20) CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled'))
);
```

### ⚠ Important behavior
- CHECK constraints are evaluated by the database engine.
- Different databases vary in how/when they enforce checks (especially with older versions), but the concept is consistent.

---

## 7️⃣ Putting It All Together (Complete Example)

Let’s design a small database:

- `customers`
    - primary key
- `orders`
    - foreign key to customers
    - default status
    - check constraint on order total
- `order_items`
    - composite primary key
    - quantity cannot be negative
    - foreign keys

### 🧾 Full SQL Example
```sql
CREATE TABLE customers (
  customer_id INT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  customer_id INT NOT NULL,
  total_amount DECIMAL(10,2) NOT NULL CHECK (total_amount >= 0),
  status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled')),
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
  order_id INT,
  product_id INT,
  quantity INT NOT NULL CHECK (quantity > 0),
  unit_price DECIMAL(10,2) NOT NULL CHECK (unit_price >= 0),
  PRIMARY KEY (order_id, product_id),
  FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

---

## 8️⃣ Common Mistakes (Quick Warnings)

### ❌ Expecting FK to work without matching parent keys
Foreign keys must reference a valid existing value in the parent table.

### ❌ Using CHECK for complex rules that need multiple-table logic
CHECK constraints validate only row-level conditions (usually within one row).

### ❌ Forgetting NULL behavior
- `NOT NULL` stops NULLs
- `UNIQUE` may allow multiple NULLs depending on the DB

---

## 9️⃣ Practice Exercises

### Exercise 1
Create a `books` table with:
- `book_id` as primary key
- `title` as not null
- `isbn` as unique
- `published_year` with a check constraint: between 1450 and 2100

### Exercise 2
Create an `authors` table and an `author_books` table:
- `author_books` should use a composite primary key `(author_id, book_id)`
- add foreign keys to both parent tables

### Exercise 3
Create a `payments` table with:
- `amount` not null
- `amount` check constraint: `amount > 0`
- `payment_method` default: `'card'`
- `payment_method` check: only `'card'`, `'cash'`, `'bank_transfer'`

---

## 🔟 Summary

| Constraint | Purpose |
|------------|---------|
| ✅ Primary Key | Unique row identifier (not null + unique) |
| 🔗 Foreign Key | Validates relationship to another table |
| 🌟 Unique | Prevents duplicate values |
| 🚫 Not Null | Prevents NULL |
| 📌 Default | Supplies automatic value if missing |
| ✔ Check | Enforces logical condition on data |

---

## Next Steps
If you want, tell me:
1. Your database (PostgreSQL/MySQL/SQL Server/SQLite)
2. A sample table you’re working on

…and I’ll generate a tailored constraint-heavy schema and example queries.