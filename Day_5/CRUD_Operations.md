
# 5️⃣ CRUD Operations — Full Tutorial (INSERT, UPDATE, DELETE, SELECT + WHERE, ORDER BY, LIMIT, DISTINCT)

CRUD stands for the four main operations you do with data in a database:

- ➕ **Insert** (create new rows)
- ✏️ **Update** (modify existing rows)
- ❌ **Delete** (remove rows)
- 🔍 **Select** (read/query rows)

This tutorial also covers the most used query features:
- 📍 **WHERE**
- 📊 **ORDER BY**
- 🎯 **LIMIT**
- 🌈 **DISTINCT**

---

## 0️⃣ Prerequisites (Assumed Basics)

We’ll use a sample table called `students`:

```sql
CREATE TABLE students (
  student_id INT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  major VARCHAR(50) NOT NULL,
  age INT,
  gpa DECIMAL(3,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 1️⃣ ➕ INSERT (Create Data)

### 1.1 Insert a single row (full column list)
```sql
INSERT INTO students (student_id, name, major, age, gpa)
VALUES (1, 'Ava', 'Computer Science', 20, 3.80);
```

### 1.2 Insert a single row (partial column list)
If columns have defaults or allow NULL:
```sql
INSERT INTO students (student_id, name, major, age)
VALUES (2, 'Noah', 'Mathematics', 21);
```

### 1.3 Insert multiple rows at once
```sql
INSERT INTO students (student_id, name, major, age, gpa)
VALUES
(3, 'Mia', 'Physics', 19, 3.60),
(4, 'Ethan', 'Chemistry', 22, 3.20);
```

### 1.4 Insert + check example
If you violate constraints (PK duplicate, NOT NULL, CHECK), the database will reject the insert.

---

## 2️⃣ ✏️ UPDATE (Modify Data)

### 2.1 Update with WHERE (recommended)
Always use `WHERE` unless you intentionally want to update all rows.

```sql
UPDATE students
SET gpa = 4.00
WHERE student_id = 1;
```

### 2.2 Update multiple columns
```sql
UPDATE students
SET major = 'Data Science', age = age + 1
WHERE name = 'Noah';
```

### 2.3 Update with caution
✅ Good:
- You filter with `WHERE`

❌ Dangerous:
```sql
UPDATE students
SET major = 'Undeclared';
```
(That updates every row.)

---

## 3️⃣ ❌ DELETE (Remove Data)

### 3.1 Delete a single row
```sql
DELETE FROM students
WHERE student_id = 4;
```

### 3.2 Delete multiple rows
```sql
DELETE FROM students
WHERE major = 'Physics';
```

### 3.3 Delete all rows (not typical, but possible)
```sql
DELETE FROM students;
```

> If you want to *clear a table quickly*, some systems use `TRUNCATE TABLE`, but that behaves differently (transaction/logging, identity reset, FK handling).

---

## 4️⃣ 🔍 SELECT (Read / Query Data)

### 4.1 Select all columns
```sql
SELECT * FROM students;
```

### 4.2 Select specific columns
```sql
SELECT student_id, name, major
FROM students;
```

### 4.3 Select with expressions (simple examples)
```sql
SELECT name, gpa, (gpa * 10) AS gpa_score
FROM students;
```

---

## 5️⃣ 📍 WHERE Clause (Filter Rows)

`WHERE` filters which rows you want.

### 5.1 Basic comparison operators
```sql
SELECT *
FROM students
WHERE age = 20;
```

```sql
SELECT *
FROM students
WHERE gpa >= 3.50;
```

### 5.2 AND / OR
```sql
SELECT *
FROM students
WHERE major = 'Computer Science' AND gpa >= 3.70;
```

```sql
SELECT *
FROM students
WHERE major = 'Mathematics' OR major = 'Physics';
```

### 5.3 IN (matches a list)
```sql
SELECT *
FROM students
WHERE major IN ('Computer Science', 'Physics');
```

### 5.4 BETWEEN (range)
```sql
SELECT *
FROM students
WHERE age BETWEEN 19 AND 21;
```

### 5.5 LIKE (pattern matching)
```sql
SELECT *
FROM students
WHERE name LIKE 'A%';   -- starts with A
```

```sql
SELECT *
FROM students
WHERE name LIKE '%n%';  -- contains n
```

### 5.6 NULL checks (important)
- Use `IS NULL` / `IS NOT NULL`

```sql
SELECT *
FROM students
WHERE gpa IS NULL;
```

---

## 6️⃣ 📊 ORDER BY (Sort Results)

Use `ORDER BY` to sort query output.

### 6.1 Ascending (default)
```sql
SELECT *
FROM students
ORDER BY gpa ASC;
```

### 6.2 Descending
```sql
SELECT *
FROM students
ORDER BY gpa DESC;
```

### 6.3 Sort by multiple columns
```sql
SELECT *
FROM students
ORDER BY major ASC, gpa DESC;
```

---

## 7️⃣ 🎯 LIMIT (Restrict Number of Rows)

`LIMIT` returns only the first N rows.

### 7.1 Basic usage
```sql
SELECT *
FROM students
ORDER BY gpa DESC
LIMIT 3;
```

> Note: Some databases use different syntax:
- PostgreSQL/MySQL/SQLite: `LIMIT`
- SQL Server: uses `TOP` (or `FETCH`)
- Oracle: uses `FETCH FIRST ... ROWS ONLY`

If you tell me your DB, I’ll adjust examples.

---

## 8️⃣ 🌈 DISTINCT (Remove Duplicates)

`DISTINCT` returns unique values.

### 8.1 Find unique majors
```sql
SELECT DISTINCT major
FROM students;
```

### 8.2 Distinct with multiple columns
```sql
SELECT DISTINCT major, age
FROM students;
```

---

## 9️⃣ Complete Example Queries (Combining Everything)

### 9.1 Top students in Computer Science with good GPA
```sql
SELECT student_id, name, major, gpa
FROM students
WHERE major = 'Computer Science' AND gpa >= 3.70
ORDER BY gpa DESC
LIMIT 5;
```

### 9.2 List unique majors older than 20
```sql
SELECT DISTINCT major
FROM students
WHERE age > 20
ORDER BY major ASC;
```

### 9.3 Give a GPA boost to everyone in Math
```sql
UPDATE students
SET gpa = gpa + 0.05
WHERE major = 'Mathematics';
```

---

## 10️⃣ Common Mistakes (Quick Warnings)

### ❌ Forgetting WHERE in UPDATE/DELETE
You may accidentally update/delete the entire table.

### ❌ Using `=` instead of `IS` for NULL
Correct:
```sql
WHERE gpa IS NULL
```
Wrong:
```sql
WHERE gpa = NULL
```

### ❌ Assuming order is guaranteed without ORDER BY
Without `ORDER BY`, result order is not reliable.

---

## 11️⃣ Practice Exercises

### Exercise 1
Insert 3 new students into `students`.

### Exercise 2
Update `age` to `age + 1` for all students majoring in `Physics`.

### Exercise 3
Delete all students with `gpa < 3.0`.

### Exercise 4
Select students where:
- `major` is `Computer Science` OR `Mathematics`
- `gpa >= 3.5`
  Then sort by `gpa DESC` and limit to 4 rows.

### Exercise 5
Select distinct majors where `age` is between 19 and 21.

---

## ✅ Summary (Cheat Sheet)

- **INSERT**: add rows
- **UPDATE**: modify rows (`WHERE` matters!)
- **DELETE**: remove rows (`WHERE` matters!)
- **SELECT**: read/query data
- **WHERE**: filter rows
- **ORDER BY**: sort results
- **LIMIT**: restrict number of rows
- **DISTINCT**: remove duplicates

---

## Next Step
Tell me which SQL database you’re using (MySQL / PostgreSQL / SQL Server / SQLite). I can:
- adjust `LIMIT` to the correct equivalent (`TOP` / `FETCH`)
- add JOIN-based CRUD examples too
