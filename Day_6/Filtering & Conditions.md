
# 6️⃣ Filtering & Conditions 

In SQL, **filtering & conditions** are mostly written inside the `WHERE` clause to decide which rows you want.

In this tutorial we’ll learn:
- ⚙️ **AND**
- ⚙️ **OR**
- 🚫 **NOT**
- 📦 **IN**
- 📏 **BETWEEN**
- 🔎 **LIKE**
- ❓ **IS NULL**
- ✨ **Wildcards** (used with `LIKE`)

---

## 0️⃣ Setup / Example Table

Let’s assume a table:

```sql
CREATE TABLE products (
  product_id INT PRIMARY KEY,
  name VARCHAR(100),
  category VARCHAR(50),
  price DECIMAL(10,2),
  stock INT,
  sku VARCHAR(30)
);
```

---

## 1️⃣ ⚙️ AND

### ✅ Meaning
Both conditions must be true.

### Example
Products that are in `category = 'Electronics'` **and** cost at most 500:

```sql
SELECT *
FROM products
WHERE category = 'Electronics'
  AND price <= 500;
```

### Tip
Use parentheses when mixing logic:
```sql
WHERE (category = 'Electronics' OR category = 'Books')
  AND price <= 300;
```

---

## 2️⃣ ⚙️ OR

### ✅ Meaning
At least one condition must be true.

### Example
Products in Electronics **or** Books:

```sql
SELECT *
FROM products
WHERE category = 'Electronics'
   OR category = 'Books';
```

### Example (with AND)
Expensive electronics **or** out-of-stock items:
```sql
SELECT *
FROM products
WHERE (category = 'Electronics' AND price > 1000)
   OR stock = 0;
```

---

## 3️⃣ 🚫 NOT

### ✅ Meaning
Inverts a condition.

### Example
Products NOT in Electronics:
```sql
SELECT *
FROM products
WHERE NOT category = 'Electronics';
```

Common equivalent:
```sql
WHERE category <> 'Electronics';
```

### Example
Products where stock is NOT 0:
```sql
SELECT *
FROM products
WHERE NOT stock = 0;
```

---

## 4️⃣ 📦 IN

### ✅ Meaning
Checks if a value is within a list.

### Example (categories in a set)
```sql
SELECT *
FROM products
WHERE category IN ('Electronics', 'Books', 'Clothing');
```

### Equivalent form
```sql
WHERE category = 'Electronics'
   OR category = 'Books'
   OR category = 'Clothing';
```

### Example with NOT IN
Products not in a set:
```sql
SELECT *
FROM products
WHERE category NOT IN ('Electronics', 'Books');
```

---

## 5️⃣ 📏 BETWEEN

### ✅ Meaning
Checks if a value is within an inclusive range (`BETWEEN` is typically inclusive).

### Example (price range)
```sql
SELECT *
FROM products
WHERE price BETWEEN 100 AND 300;
```

### Example (stock range)
```sql
SELECT *
FROM products
WHERE stock BETWEEN 10 AND 50;
```

### Notes
- Usually `BETWEEN` includes both endpoints (`>=` and `<=`).
- For dates, use date columns similarly.

---

## 6️⃣ 🔎 LIKE

### ✅ Meaning
Pattern matching for strings.

Used with `WHERE` on text columns like `name` or `sku`.

### Examples
**Starts with "Pro":**
```sql
SELECT *
FROM products
WHERE name LIKE 'Pro%';
```

**Ends with "Max":**
```sql
SELECT *
FROM products
WHERE name LIKE '%Max';
```

**Contains "go":**
```sql
SELECT *
FROM products
WHERE name LIKE '%go%';
```

---

## 7️⃣ ❓ IS NULL

### ✅ Meaning
Checks if a column value is `NULL` (unknown / missing).

### Important
You must use **`IS NULL`** or **`IS NOT NULL`**.
Do **not** use `= NULL` or `<> NULL`.

### Example: products with missing SKU
```sql
SELECT *
FROM products
WHERE sku IS NULL;
```

### Example: products with a SKU
```sql
SELECT *
FROM products
WHERE sku IS NOT NULL;
```

---

## 8️⃣ ✨ Wildcards (for LIKE)

Wildcards are special characters used with `LIKE`:

### 1) `%` (percent)
Matches **any sequence of characters** (including empty).

Examples:
- `name LIKE 'A%'` → starts with A
- `name LIKE '%Z'` → ends with Z
- `name LIKE '%mid%'` → contains "mid"

### 2) `_` (underscore)
Matches **exactly one character**.

Examples:
- `sku LIKE 'AB_1'`  
  `ABX1`, `AB01` (one character between `AB` and `1`)
- `name LIKE 'A__'` → A + two more characters

---

## 9️⃣ Combined Examples (Most Common Real Queries)

### Example A: Electronics priced between 200 and 800
```sql
SELECT *
FROM products
WHERE category = 'Electronics'
  AND price BETWEEN 200 AND 800;
```

### Example B: Name contains "Pro" but not Electronics
```sql
SELECT *
FROM products
WHERE name LIKE '%Pro%'
  AND category <> 'Electronics';
```

### Example C: Category is one of several, and stock is > 0
```sql
SELECT *
FROM products
WHERE category IN ('Electronics', 'Books', 'Clothing')
  AND stock > 0;
```

### Example D: Handle NULL + LIKE
Find products where SKU is missing OR SKU starts with `ELE`
```sql
SELECT *
FROM products
WHERE sku IS NULL
   OR sku LIKE 'ELE%';
```

---

## 10️⃣ Quick Cheat Sheet

| Condition | Syntax | Meaning |
|---|---|---|
| AND | `A AND B` | both true |
| OR | `A OR B` | at least one true |
| NOT | `NOT A` | invert |
| IN | `x IN (a,b,c)` | x is in list |
| BETWEEN | `x BETWEEN m AND n` | range (inclusive) |
| LIKE | `text LIKE pattern` | pattern match |
| IS NULL | `col IS NULL` | col is NULL |
| Wildcards | `%`, `_` | for LIKE patterns |

---

## 11️⃣ Practice Exercises

1. Select products where:
    - category is `Books` OR `Clothing`
    - AND price is less than 100

2. Select products where:
    - price is between 50 and 200
    - AND stock is NOT 0

3. Select products where:
    - name starts with `Pro`
    - OR name ends with `Max`

4. Select products where:
    - sku is NULL
    - OR sku starts with `ELE`

5. Select products where:
    - name matches pattern `A__B` (A, then 2 chars, then B)

---

## ✅ Summary
- Use **AND/OR/NOT** to combine logic.
- Use **IN** for lists, **BETWEEN** for ranges.
- Use **LIKE** with **wildcards**: `%` and `_`.
- Use **IS NULL** / **IS NOT NULL** to check NULL values.

---

If you tell me your DB (MySQL/PostgreSQL/SQL Server/SQLite), I can adjust any syntax differences and give you exercises using your exact schema.
