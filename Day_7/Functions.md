
# 7️⃣ Functions — Full Tutorial 

SQL **functions** help you transform and compute values inside queries.

This tutorial covers:
- 🔹 🔤 **String Functions**
  - ✨ CONCAT
  - ✨ SUBSTRING
  - ✨ LENGTH
  - ✨ UPPER / LOWER
  - ✨ TRIM
- 🔹 🔢 **Numeric Functions**
  - ✨ ROUND
  - ✨ CEIL
  - ✨ FLOOR
- 🔹 📅 **Date Functions**
  - ✨ NOW
  - ✨ CURDATE
  - ✨ DATE_ADD
  - ✨ DATEDIFF

> Examples below are written in a common MySQL-like style. If you tell me your database (PostgreSQL / SQL Server / SQLite), I can adjust function names + syntax.

---

## 0️⃣ Sample Data

Assume we have:

```sql
CREATE TABLE users (
  user_id INT PRIMARY KEY,
  full_name VARCHAR(100),
  username VARCHAR(50),
  age INT,
  created_at DATETIME
);
```

---

## 1️⃣ 🔤 String Functions

### 1.1 ✨ CONCAT
**Purpose:** join strings together.

```sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM users;
```

Example with multiple parts:
```sql
SELECT CONCAT('User: ', username) AS label
FROM users;
```

> Note: In some DBs, NULL handling differs. In many SQL dialects, if any argument is NULL, the result may become NULL.

---

### 1.2 ✨ SUBSTRING
**Purpose:** extract part of a string.

Common forms:
- `SUBSTRING(str, start, length)`
- `SUBSTR(str, start, length)` (some DBs)

Example:
```sql
SELECT SUBSTRING(full_name, 1, 5) AS first_5_chars
FROM users;
```

Extract from a position to the end:
```sql
SELECT SUBSTRING(username, 3) AS username_from_3
FROM users;
```

---

### 1.3 ✨ LENGTH
**Purpose:** get number of characters in a string.

```sql
SELECT full_name, LENGTH(full_name) AS name_length
FROM users;
```

---

### 1.4 ✨ UPPER / LOWER
**Purpose:** change letter casing.

```sql
SELECT UPPER(username) AS upper_user
FROM users;
```

```sql
SELECT LOWER(full_name) AS lower_name
FROM users;
```

---

### 1.5 ✨ TRIM
**Purpose:** remove spaces (or other specified characters).

Common:
```sql
SELECT TRIM(full_name) AS trimmed_name
FROM users;
```

Remove leading/trailing characters (pattern differs by DB):
- MySQL-like:
```sql
SELECT TRIM('---abc---');
```

---

## 2️⃣ 🔢 Numeric Functions

### 2.1 ✨ ROUND
**Purpose:** round to nearest value.

```sql
SELECT ROUND(3.14159, 2) AS rounded_2_decimals;
```

- If you omit decimals, rounds to an integer:
```sql
SELECT ROUND(3.14159) AS rounded_int;
```

Common usage:
```sql
SELECT ROUND(age, 0) AS age_rounded
FROM users;
```

---

### 2.2 ✨ CEIL (Ceiling)
**Purpose:** round **up** to the smallest integer >= value.

```sql
SELECT CEIL(3.1)  AS ceil_1;
SELECT CEIL(-3.1) AS ceil_2;
```

---

### 2.3 ✨ FLOOR
**Purpose:** round **down** to the largest integer <= value.

```sql
SELECT FLOOR(3.9)  AS floor_1;
SELECT FLOOR(-3.9) AS floor_2;
```

---

## 3️⃣ 📅 Date Functions

> Date functions differ a bit across databases. Below is a MySQL-like set.

### 3.1 ✨ NOW
**Purpose:** current date + time.

```sql
SELECT NOW() AS current_datetime;
```

Example usage:
```sql
SELECT user_id, created_at, NOW() AS query_time
FROM users;
```

---

### 3.2 ✨ CURDATE
**Purpose:** current date only (no time).

```sql
SELECT CURDATE() AS current_date;
```

---

### 3.3 ✨ DATE_ADD
**Purpose:** add an interval to a date/datetime.

Syntax (MySQL-like):
- `DATE_ADD(date, INTERVAL n UNIT)`

Add 7 days:
```sql
SELECT DATE_ADD(CURDATE(), INTERVAL 7 DAY) AS in_7_days;
```

Add 1 month:
```sql
SELECT DATE_ADD(CURDATE(), INTERVAL 1 MONTH) AS in_1_month;
```

Add 1 year:
```sql
SELECT DATE_ADD(CURDATE(), INTERVAL 1 YEAR) AS in_1_year;
```

Use with a column:
```sql
SELECT
  user_id,
  created_at,
  DATE_ADD(created_at, INTERVAL 30 DAY) AS created_plus_30_days
FROM users;
```

---

### 3.4 ✨ DATEDIFF
**Purpose:** difference in days between two dates.

MySQL-like:
```sql
SELECT DATEDIFF('2026-06-01', '2026-05-01') AS days_diff;
```

Common usage:
```sql
SELECT
  user_id,
  created_at,
  DATEDIFF(CURDATE(), DATE(created_at)) AS days_since_created
FROM users;
```

> Note: `DATEDIFF` may behave differently across DBs (some return integer days, some support different signatures).

---

## 4️⃣ Combined Examples (Realistic Queries)

### Example A: Clean + show uppercase usernames and length
```sql
SELECT
  UPPER(TRIM(username)) AS clean_username,
  LENGTH(TRIM(username)) AS username_len
FROM users;
```

---

### Example B: Create an “age group” using numeric rounding
```sql
SELECT
  user_id,
  age,
  ROUND(age / 10.0) * 10 AS rounded_age_bucket
FROM users;
```

---

### Example C: Users created within the last 30 days
```sql
SELECT *
FROM users
WHERE created_at >= DATE_ADD(CURDATE(), INTERVAL -30 DAY);
```

---

## 5️⃣ Practice Exercises

1. String: Return `full_name` in lowercase and the number of characters.
2. String: Extract the first 4 characters of `username`.
3. Numeric: Round `age` to the nearest integer, floor it, and ceil it (three columns).
4. Date: Show today’s date and the date 10 days from today.
5. Date: For each user, calculate `days_since_created` (difference between today and created_at).

---

## ✅ Summary Cheat Sheet

### String
- **CONCAT(a,b,...)** → join strings
- **SUBSTRING(str, start, length)** → slice string
- **LENGTH(str)** → string length
- **UPPER(str)** / **LOWER(str)** → case conversion
- **TRIM(str)** → remove spaces (or trim characters depending on DB)

### Numeric
- **ROUND(x, decimals)** → nearest value
- **CEIL(x)** → round up
- **FLOOR(x)** → round down

### Date
- **NOW()** → current datetime
- **CURDATE()** → current date
- **DATE_ADD(date, INTERVAL n UNIT)** → add time interval
- **DATEDIFF(date1, date2)** → difference in days

---

If you tell me which DB you’re using (MySQL, PostgreSQL, SQL Server, or SQLite), I’ll rewrite the date functions to match the exact syntax for your database.