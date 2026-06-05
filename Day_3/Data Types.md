I'll create a comprehensive lecture note on MySQL data types for you.

Perfect! Here's a comprehensive lecture note on MySQL data types:

---

# **📚 MySQL Data Types - Complete Lecture Notes**

## **Overview: Understanding Data Types**

### What are Data Types?

**Definition**: Data types define the kind of data a column can store and how much memory it uses.

```
Database Design
    ↓
Define Columns
    ↓
Assign Data Types
    ↓
Specify Constraints
    ↓
Optimize Performance
```

### Data Type Categories

```
┌────────────────────────────────────────────────────┐
│         MySQL Data Types Categories                │
├──────────────┬──────────────┬──────────────────────┤
│   Numeric    │    String    │   Date/Time          │
├──────────────┼──────────────┼──────────────────────┤
│ INT, FLOAT   │ VARCHAR, TEXT│ DATE, DATETIME       │
│ DECIMAL      │ CHAR, BLOB   │ TIME, TIMESTAMP      │
│ BIGINT       │ ENUM, SET    │ YEAR                 │
└──────────────┴──────────────┴──────────────────────┘
    ↓              ↓                    ↓
  Numbers      Characters         Dates/Times
```

### Storage & Performance Considerations

```
Choosing Data Types
    ↓
Balance:
  ├─ Storage space
  ├─ Performance
  ├─ Data accuracy
  ├─ Scalability
  └─ Future growth
```

---

## **🔹 🔢 Numeric Data Types**

Numeric data types store numbers and are optimized for mathematical operations.

### 1. **INTEGER Types**

#### TINYINT
```sql
-- Syntax
column_name TINYINT[(M)] [UNSIGNED] [ZEROFILL]

-- Specifications
| SIGNED   | -128 to 127 (1 byte)      |
| UNSIGNED | 0 to 255 (1 byte)         |

-- Examples
CREATE TABLE users (
    active TINYINT,  -- 0 = false, 1 = true
    rating TINYINT UNSIGNED  -- 0-255
);

INSERT INTO users VALUES (1, 100);
```

**Use Cases**: Boolean flags, small counters, ratings (0-255)

---

#### SMALLINT
```sql
-- Syntax
column_name SMALLINT[(M)] [UNSIGNED] [ZEROFILL]

-- Specifications
| SIGNED   | -32,768 to 32,767 (2 bytes)        |
| UNSIGNED | 0 to 65,535 (2 bytes)              |

-- Examples
CREATE TABLE products (
    quantity SMALLINT,  -- Inventory count
    discount_percent SMALLINT UNSIGNED  -- 0-100
);

INSERT INTO products VALUES (500, 50);
```

**Use Cases**: Small ranges, inventory counts, percentages

---

#### INT (INTEGER)
```sql
-- Syntax
column_name INT[(M)] [UNSIGNED] [ZEROFILL]

-- Specifications
| SIGNED   | -2,147,483,648 to 2,147,483,647 (4 bytes)    |
| UNSIGNED | 0 to 4,294,967,295 (4 bytes)                 |

-- Examples
CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT,
    amount INT UNSIGNED
);

INSERT INTO orders (customer_id, amount) VALUES (1, 1000000);
```

**Use Cases**: IDs, counters, standard integers, general purpose

---

#### BIGINT
```sql
-- Syntax
column_name BIGINT[(M)] [UNSIGNED] [ZEROFILL]

-- Specifications
| SIGNED   | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 (8 bytes) |
| UNSIGNED | 0 to 18,446,744,073,709,551,615 (8 bytes)                         |

-- Examples
CREATE TABLE analytics (
    analytics_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    impressions BIGINT UNSIGNED,
    total_views BIGINT
);

INSERT INTO analytics VALUES (1, 9999999999999, 5000000000);
```

**Use Cases**: Large counters, timestamps in milliseconds, analytics data

---

### Integer Display Width & ZEROFILL

```sql
-- Display width (M) - cosmetic only in MySQL 8.0+
CREATE TABLE products (
    product_id INT(5)  -- Display with 5 digits minimum
);

-- ZEROFILL: pad with leading zeros
CREATE TABLE codes (
    code INT(5) UNSIGNED ZEROFILL
);

INSERT INTO codes VALUES (42);
SELECT code FROM codes;  -- Output: 00042
```

---

### 2. **DECIMAL / FIXED-POINT Types**

#### DECIMAL (Most Precise)
```sql
-- Syntax
DECIMAL(precision, scale)
-- precision: total digits
-- scale: digits after decimal point

-- Examples
DECIMAL(10, 2)   -- 12345678.90 (8 digits, 2 after decimal)
DECIMAL(19, 4)   -- 9999999999999999.9999

-- Table Example
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    price DECIMAL(10, 2),  -- Max $9,999,999.99
    weight DECIMAL(8, 3)   -- Max 99,999.999
);

INSERT INTO products VALUES (1, 19.99, 2.500);

-- Query with precision
SELECT product_id, price * 1.10 AS new_price FROM products;
```

**Specifications**:
- **Precision**: Total number of significant digits (1-65)
- **Scale**: Number of digits to the right of decimal (0-30)
- **Storage**: (precision + 2) / 9 rounded up

**Use Cases**: Money/currency, financial calculations, precise measurements

---

#### NUMERIC (Alias)
```sql
-- NUMERIC is an alias for DECIMAL
CREATE TABLE accounts (
    balance NUMERIC(15, 2)
);

-- Equivalent to:
CREATE TABLE accounts (
    balance DECIMAL(15, 2)
);
```

---

### 3. **FLOAT / DOUBLE - FLOATING-POINT Types**

#### FLOAT
```sql
-- Syntax (Approximate, uses IEEE 754)
FLOAT[(M, D)]

-- Specifications
- Single precision
- ~7 decimal digits
- 4 bytes storage
- Speed: Very fast
- Precision: Lower

-- Examples
CREATE TABLE measurements (
    temperature FLOAT,
    humidity FLOAT(5, 2)
);

INSERT INTO measurements VALUES (23.5, 65.42);

-- Note: May have rounding errors
SELECT temperature FROM measurements;
-- Might show: 23.499999... instead of 23.5
```

---

#### DOUBLE (REAL)
```sql
-- Syntax
DOUBLE[(M, D)]

-- Specifications
- Double precision
- ~15 decimal digits
- 8 bytes storage
- Speed: Fast
- Precision: Better than FLOAT

-- Examples
CREATE TABLE scientific_data (
    value DOUBLE,
    precision_value DOUBLE(15, 10)
);

INSERT INTO scientific_data VALUES (3.14159265359, 2.7182818284);

-- Better precision than FLOAT
SELECT * FROM scientific_data;
```

---

### Numeric Data Types Comparison

```
┌──────────────┬──────────┬──────────────┬────────────┬────────────┐
│ Type         │ Storage  │ Signed Range │ Precision  │ Use Case   │
├──────────────┼──────────┼──────────────┼────────────┼────────────┤
│ TINYINT      │ 1 byte   │ -128 to 127  │ Exact      │ Flags      │
│ SMALLINT     │ 2 bytes  │ -32K to 32K  │ Exact      │ Small nums │
│ INT          │ 4 bytes  │ -2B to 2B    │ Exact      │ IDs        │
│ BIGINT       │ 8 bytes  │ ±9.2Q        │ Exact      │ Big nums   │
│ DECIMAL      │ Variable │ Configurable │ Exact      │ Money $$   │
│ FLOAT        │ 4 bytes  │ ±3.4E38      │ ~7 digits  │ Science    │
│ DOUBLE       │ 8 bytes  │ ±1.7E308     │ ~15 digits │ Science    │
└──────────────┴──────────┴──────────────┴────────────┴────────────┘
```

### When to Use Each

```sql
-- Use DECIMAL for money
CREATE TABLE orders (
    total DECIMAL(10, 2)  ✓ Correct
);

-- NOT FLOAT for money
CREATE TABLE orders (
    total FLOAT  ✗ Wrong - rounding errors
);

-- Use INT for IDs
CREATE TABLE users (
    user_id INT PRIMARY KEY  ✓ Correct
);

-- Use BIGINT for large counters
CREATE TABLE events (
    event_count BIGINT UNSIGNED  ✓ Correct
);

-- Use FLOAT/DOUBLE for scientific data
CREATE TABLE physics (
    velocity DOUBLE  ✓ Correct
);
```

---

## **🔹 🔤 String Data Types**

String data types store text, characters, and binary data.

### 1. **CHAR - Fixed Length**

```sql
-- Syntax
CHAR(M) [CHARACTER SET charset] [COLLATE collation]

-- Specifications
- Fixed length: Always stores exactly M characters
- Padding: Shorter strings padded with spaces
- Storage: M bytes (where M = 0-255)
- Speed: Faster (predictable size)
- Memory: Wastes space for short strings

-- Examples
CREATE TABLE users (
    country_code CHAR(2),      -- Always 2 chars
    gender CHAR(1),            -- M or F
    status CHAR(10)            -- Fixed 10 chars
);

INSERT INTO users VALUES ('US', 'M', 'active');
-- Stored as: 'US', 'M', 'active    ' (padded)

-- Retrieval
SELECT * FROM users WHERE country_code = 'US';
```

**Use Cases**: Fixed-length codes, postal codes, country codes, gender, status flags

---

### 2. **VARCHAR - Variable Length**

```sql
-- Syntax
VARCHAR(M) [CHARACTER SET charset] [COLLATE collation]

-- Specifications
- Variable length: Stores up to M characters
- No padding: Only uses needed space
- Storage: Actual length + 1 or 2 bytes (for length prefix)
- Speed: Slightly slower than CHAR
- Memory: Efficient for varying lengths

-- Examples
CREATE TABLE employees (
    emp_name VARCHAR(100),     -- Up to 100 chars
    email VARCHAR(255),        -- Email addresses
    phone VARCHAR(20),         -- International phones
    notes VARCHAR(500)         -- Short notes
);

INSERT INTO employees VALUES 
    ('John Doe', 'john@example.com', '+1-555-0123', 'Senior dev');

-- Only stores actual length + overhead
```

**Specifications**:
- M range: 0-65,535 characters
- Storage: L + 1 bytes (if M ≤ 255) or L + 2 bytes (if M > 255)
- L = actual length

**Use Cases**: Names, emails, URLs, descriptions, variable-length text

---

### 3. **BINARY - Fixed Binary Data**

```sql
-- Syntax
BINARY(M)

-- Specifications
- Fixed-length binary
- Stores exactly M bytes
- Case-sensitive (unlike CHAR)
- No character set conversion

-- Examples
CREATE TABLE file_hashes (
    file_id INT,
    md5_hash BINARY(16),   -- 128-bit MD5 hash
    sha1_hash BINARY(20)   -- 160-bit SHA1 hash
);

INSERT INTO file_hashes VALUES 
    (1, 0x5d41402abc4b2a76b9719d911017c592, 0x356a192b7913b04c54574d18c28d46e6395428ab);
```

**Use Cases**: Hash values, checksums, binary data, image thumbnails

---

### 4. **VARBINARY - Variable Binary**

```sql
-- Syntax
VARBINARY(M)

-- Specifications
- Variable-length binary
- Stores up to M bytes
- More space-efficient than BINARY
- For binary data like images, files

-- Examples
CREATE TABLE file_uploads (
    file_id INT PRIMARY KEY,
    file_content VARBINARY(1000000),  -- Up to 1MB
    file_name VARCHAR(255),
    file_size INT
);

INSERT INTO file_uploads VALUES 
    (1, 0x89504e470d0a1a0a, 'image.png', 2048);
```

**Use Cases**: Image thumbnails, file content, encoded data, binary serialized objects

---

### 5. **TEXT - Variable Large Text**

Text types are optimized for large text storage:

#### TEXT (65KB)
```sql
-- Syntax
TEXT[(M)] [CHARACTER SET charset]

-- Specifications
- Max 65,535 characters (65KB)
- Variable length
- Storage: Actual length + 2 bytes
- Slower than VARCHAR for searching
- Good for articles, descriptions

-- Examples
CREATE TABLE articles (
    article_id INT PRIMARY KEY,
    title VARCHAR(255),
    content TEXT,  -- Long articles
    summary TEXT
);

INSERT INTO articles VALUES 
    (1, 'MySQL Guide', 'This is a comprehensive...', 'A guide to MySQL');
```

---

#### TINYTEXT
```sql
-- Syntax
TINYTEXT [CHARACTER SET charset]

-- Specifications
- Max 255 characters
- Use VARCHAR instead (more standard)

-- Examples
CREATE TABLE comments (
    comment TINYTEXT
);
```

---

#### MEDIUMTEXT
```sql
-- Syntax
MEDIUMTEXT [CHARACTER SET charset]

-- Specifications
- Max 16,777,215 characters (16MB)
- For medium-large text

-- Examples
CREATE TABLE documents (
    document_id INT,
    content MEDIUMTEXT  -- Large documents
);
```

---

#### LONGTEXT
```sql
-- Syntax
LONGTEXT [CHARACTER SET charset]

-- Specifications
- Max 4,294,967,295 characters (4GB)
- For extremely large text

-- Examples
CREATE TABLE file_storage (
    file_id INT,
    file_content LONGTEXT  -- Entire file as text
);
```

---

### 6. **BLOB - Binary Large Object**

Binary versions of TEXT types:

```sql
-- TINYBLOB: 255 bytes
CREATE TABLE thumbnails (
    thumbnail TINYBLOB
);

-- BLOB: 65KB (general purpose binary)
CREATE TABLE documents (
    pdf_content BLOB
);

-- MEDIUMBLOB: 16MB
CREATE TABLE video_clips (
    clip_data MEDIUMBLOB
);

-- LONGBLOB: 4GB
CREATE TABLE archives (
    archive_data LONGBLOB
);
```

---

### 7. **ENUM - Enumeration**

```sql
-- Syntax
ENUM('value1', 'value2', ..., 'valueN')

-- Specifications
- Max 65,535 unique values
- Stores as integer internally (1-3 bytes)
- Fast, compact storage
- Case-insensitive
- Predefined list of values

-- Examples
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    status ENUM('active', 'inactive', 'suspended'),
    gender ENUM('Male', 'Female', 'Other'),
    subscription ENUM('free', 'basic', 'premium', 'enterprise')
);

INSERT INTO users VALUES 
    (1, 'active', 'Male', 'premium'),
    (2, 'inactive', 'Female', 'free');

-- Query
SELECT * FROM users WHERE status = 'active';
SELECT * FROM users WHERE gender = 'M';  -- Case-insensitive
```

**Advantages**:
- ✅ Space-efficient (stored as 1-2 bytes)
- ✅ Data validation built-in
- ✅ Fast comparisons
- ✅ Clear domain values

**Disadvantages**:
- ❌ Cannot easily add values without ALTER TABLE
- ❌ Lists are static

**Use Cases**: Status fields, categories, roles, preferences

---

### 8. **SET - Multiple Values**

```sql
-- Syntax
SET('value1', 'value2', ..., 'valueN')

-- Specifications
- Max 64 unique values
- Stores multiple values (comma-separated)
- Stored as bitmask (1-8 bytes)
- Order independent

-- Examples
CREATE TABLE user_permissions (
    user_id INT PRIMARY KEY,
    permissions SET('read', 'write', 'delete', 'admin', 'export')
);

INSERT INTO user_permissions VALUES 
    (1, 'read,write'),
    (2, 'read,write,delete,export'),
    (3, 'read');  -- Single value

-- Query
SELECT * FROM user_permissions WHERE FIND_IN_SET('write', permissions);

-- Check specific permission
SELECT * FROM user_permissions 
WHERE FIND_IN_SET('admin', permissions) > 0;
```

**Use Cases**: User permissions, feature flags, tags, categories (multiple)

---

### String Data Types Comparison

```
┌─────────────┬──────────┬──────────────┬─────────────────────┐
│ Type        │ Storage  │ Max Size     │ Best For            │
├─────────────┼──────────┼──────────────┼─────────────────────┤
│ CHAR(n)     │ n bytes  │ 255 chars    │ Fixed codes, status │
│ VARCHAR(n)  │ L+1-2    │ 65K chars    │ Names, emails, URLs │
│ TINYTEXT    │ L+1      │ 255 chars    │ Small text          │
│ TEXT        │ L+2      │ 65KB         │ Articles, content   │
│ MEDIUMTEXT  │ L+3      │ 16MB         │ Large documents     │
│ LONGTEXT    │ L+4      │ 4GB          │ Huge documents      │
│ BINARY(n)   │ n bytes  │ 255 bytes    │ Fixed binary data   │
│ VARBINARY(n)│ L+1-2    │ 65KB bytes   │ Variable binary     │
│ BLOB        │ L+2      │ 65KB         │ Images, files       │
│ MEDIUMBLOB  │ L+3      │ 16MB         │ Large files         │
│ LONGBLOB    │ L+4      │ 4GB          │ Huge files          │
│ ENUM        │ 1-2      │ 65535 values │ Fixed choices       │
│ SET         │ 1-8      │ 64 values    │ Multiple choices    │
└─────────────┴──────────┴──────────────┴─────────────────────┘
```

---

## **🔹 📅 Date & Time Data Types**

Date and time types store temporal data with various precision levels.

### 1. **DATE - Date Only**

```sql
-- Syntax
DATE

-- Specifications
- Format: 'YYYY-MM-DD'
- Range: '1000-01-01' to '9999-12-31'
- Storage: 3 bytes
- No time component

-- Examples
CREATE TABLE events (
    event_id INT PRIMARY KEY,
    event_date DATE,
    birth_date DATE
);

INSERT INTO events VALUES 
    (1, '2024-06-05', '1990-05-15');

-- Current date
INSERT INTO events VALUES (2, CURDATE(), CURDATE());

-- Query
SELECT * FROM events WHERE event_date > '2024-01-01';
SELECT * FROM events WHERE YEAR(event_date) = 2024;
```

**Use Cases**: Birthdays, event dates, registration dates, holidays

---

### 2. **TIME - Time Only**

```sql
-- Syntax
TIME[(fsp)]
-- fsp = fractional seconds precision (0-6)

-- Specifications
- Format: 'HH:MM:SS' or 'HHH:MM:SS'
- Range: '-838:59:59' to '838:59:59'
- Storage: 3 bytes (+ 0-3 bytes for fractional seconds)
- Hours can exceed 24 (for durations)

-- Examples
CREATE TABLE work_shifts (
    shift_id INT,
    start_time TIME,
    end_time TIME,
    response_time TIME(3)  -- With milliseconds
);

INSERT INTO work_shifts VALUES 
    (1, '09:00:00', '17:00:00', '00:00:150'),
    (2, '08:30:15', '16:45:30', '00:02:345');

-- Current time
INSERT INTO work_shifts VALUES (3, CURTIME(), CURTIME(), CURTIME(3));

-- Query
SELECT * FROM work_shifts WHERE start_time > '08:00:00';
SELECT HOUR(start_time) AS hour FROM work_shifts;
```

**Use Cases**: Clock times, shift times, durations, response times

---

### 3. **DATETIME - Date and Time**

```sql
-- Syntax
DATETIME[(fsp)]

-- Specifications
- Format: 'YYYY-MM-DD HH:MM:SS'
- Range: '1000-01-01 00:00:00' to '9999-12-31 23:59:59'
- Storage: 8 bytes (+ 0-3 bytes for fractional seconds)
- No timezone info
- NOT affected by timezone settings

-- Examples
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    order_datetime DATETIME,
    updated_at DATETIME(6)  -- Microsecond precision
);

INSERT INTO orders VALUES 
    (1, '2024-06-05 14:30:45', '2024-06-05 14:30:45.123456'),
    (2, '2024-06-05 09:15:20', NOW()),
    (3, NOW(3), NOW(3));  -- Current time with milliseconds

-- Query
SELECT * FROM orders 
WHERE order_datetime BETWEEN '2024-06-01' AND '2024-06-30';

SELECT DATE(order_datetime) AS order_date FROM orders;
SELECT TIME(order_datetime) AS order_time FROM orders;
```

**Use Cases**: Transaction timestamps, event logs, created/updated times, audit trails

---

### 4. **TIMESTAMP - Timezone-Aware DateTime**

```sql
-- Syntax
TIMESTAMP[(fsp)]

-- Specifications
- Format: 'YYYY-MM-DD HH:MM:SS'
- Range: '1970-01-01 00:00:01' UTC to '2038-01-19 03:14:07' UTC
- Storage: 4 bytes (+ 0-3 bytes for fractional seconds)
- Timezone-aware (stored in UTC, converted on retrieval)
- Auto-updates on modification
- Can be DEFAULT CURRENT_TIMESTAMP

-- Examples
CREATE TABLE posts (
    post_id INT PRIMARY KEY,
    title VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP 
        ON UPDATE CURRENT_TIMESTAMP,
    published_at TIMESTAMP NULL
);

INSERT INTO posts (title) VALUES ('My First Post');
-- created_at auto-set to current time
-- updated_at auto-set to current time

-- Update post
UPDATE posts SET title = 'Updated Title' WHERE post_id = 1;
-- updated_at automatically changes to current time

-- Query
SELECT * FROM posts WHERE created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY);
```

**Advantages**:
- ✅ Automatic update on row modification
- ✅ Timezone conversion support
- ✅ Compact storage (4 bytes vs 8)

**Disadvantages**:
- ❌ Limited range (until 2038)
- ❌ UTC only storage

**Use Cases**: Creation timestamps, modification tracking, audit trails, recent data queries

---

### 5. **YEAR - Year Only**

```sql
-- Syntax
YEAR[(M)]
-- M = 2 or 4 digits

-- Specifications
- Format: 'YYYY'
- Range (4-digit): 1901-2155
- Range (2-digit): 00-99 (1900-2099)
- Storage: 1 byte

-- Examples
CREATE TABLE products (
    product_id INT,
    year_released YEAR,
    year_discontinued YEAR
);

INSERT INTO products VALUES 
    (1, 2020, 2024),
    (2, 2023, 0000);  -- 0000 = NULL

-- Current year
INSERT INTO products VALUES (3, YEAR(NOW()), 0);

-- Query
SELECT * FROM products WHERE year_released >= 2020;
```

**Use Cases**: Manufacturing year, release year, graduation year

---

### Date/Time Functions

```sql
-- Current date/time
NOW()              -- Current date and time
CURDATE()          -- Current date
CURTIME()          -- Current time
CURRENT_TIMESTAMP  -- Alias for NOW()

-- Date arithmetic
DATE_ADD(date, INTERVAL value unit)
DATE_SUB(date, INTERVAL value unit)

-- Examples
SELECT NOW();  -- 2024-06-05 14:30:45
SELECT CURDATE();  -- 2024-06-05
SELECT CURTIME();  -- 14:30:45

-- Add 7 days
SELECT DATE_ADD(NOW(), INTERVAL 7 DAY);  -- 2024-06-12 14:30:45

-- Subtract 1 month
SELECT DATE_SUB(NOW(), INTERVAL 1 MONTH);  -- 2024-05-05 14:30:45

-- Extract components
YEAR(date)         -- Extract year
MONTH(date)        -- Extract month
DAY(date)          -- Extract day
HOUR(time)         -- Extract hour
MINUTE(time)       -- Extract minute
SECOND(time)       -- Extract second
QUARTER(date)      -- Quarter (1-4)
DAYOFWEEK(date)    -- Day of week (1=Sunday, 7=Saturday)

-- Examples
SELECT YEAR(NOW());  -- 2024
SELECT MONTH(NOW());  -- 6
SELECT DAY(NOW());  -- 5
SELECT DAYOFWEEK(NOW());  -- (day number)
```

---

### Date/Time Data Types Comparison

```
┌───────────┬─────────────────────┬──────────┬────────────────────┐
│ Type      │ Format              │ Storage  │ Range              │
├───────────┼─────────────────────┼──────────┼────────────────────┤
│ DATE      │ YYYY-MM-DD          │ 3 bytes  │ 1000-9999          │
│ TIME      │ HH:MM:SS            │ 3 bytes  │ -838:59:59-838:59  │
│ DATETIME  │ YYYY-MM-DD HH:MM:SS │ 8 bytes  │ 1000-9999 + time   │
│ TIMESTAMP │ YYYY-MM-DD HH:MM:SS │ 4 bytes  │ 1970-2038 UTC      │
│ YEAR      │ YYYY                │ 1 byte   │ 1901-2155          │
└───────────┴─────────────────────┴──────────┴────────────────────┘
```

---

## **🔹 ✅ Boolean Type**

MySQL doesn't have a native BOOLEAN type, but uses TINYINT instead.

### Boolean Representation

```sql
-- Method 1: TINYINT(1)
CREATE TABLE features (
    feature_id INT PRIMARY KEY,
    is_active TINYINT(1),      -- 0 = false, 1 = true
    is_deleted BOOLEAN         -- Alias for TINYINT(1)
);

-- Method 2: BOOLEAN (alias)
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    is_admin BOOLEAN,
    is_verified BOOLEAN,
    is_premium BOOLEAN
);

-- Insert values
INSERT INTO features VALUES 
    (1, TRUE),   -- Stored as 1
    (2, FALSE),  -- Stored as 0
    (3, 1),      -- Explicit 1
    (4, 0);      -- Explicit 0

-- Insert using BOOLEAN keyword
INSERT INTO users VALUES 
    (1, TRUE, FALSE, TRUE),
    (2, FALSE, TRUE, FALSE);

-- Query
SELECT * FROM features WHERE is_active = TRUE;
SELECT * FROM features WHERE is_active = 1;  -- Same result

SELECT * FROM users WHERE is_admin = FALSE;
SELECT * FROM users WHERE is_admin = 0;  -- Same result

-- Toggle boolean
UPDATE features SET is_active = NOT is_active WHERE feature_id = 1;
```

### Important Notes

```sql
-- BOOLEAN is an alias for TINYINT(1)
-- These are equivalent:
CREATE TABLE t1 (flag BOOLEAN);
CREATE TABLE t2 (flag TINYINT(1));

-- Both create same table structure

-- Comparison operators work
SELECT * FROM users WHERE is_admin;  -- TRUE
SELECT * FROM users WHERE !is_admin;  -- FALSE (negation)
SELECT * FROM users WHERE NOT is_admin;  -- FALSE

-- Storage
-- FALSE/0: 1 byte (value 0)
-- TRUE/1: 1 byte (value 1)
```

### Use Cases

```sql
-- Feature flags
CREATE TABLE feature_flags (
    feature_name VARCHAR(100),
    is_enabled BOOLEAN DEFAULT TRUE
);

-- User permissions
CREATE TABLE permissions (
    can_read BOOLEAN,
    can_write BOOLEAN,
    can_delete BOOLEAN,
    can_admin BOOLEAN
);

-- Status checks
CREATE TABLE records (
    is_verified BOOLEAN,
    is_archived BOOLEAN,
    is_published BOOLEAN,
    is_private BOOLEAN
);
```

---

## **🔹 🏷 ENUM & SET (Detailed)**

### ENUM - Single Choice from List

```sql
-- Syntax
ENUM('value1', 'value2', 'value3', ...)

-- Max 65,535 unique values

-- Comprehensive Example
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100),
    status ENUM('available', 'out_of_stock', 'discontinued', 'on_order'),
    category ENUM('electronics', 'clothing', 'food', 'books', 'other'),
    condition ENUM('new', 'refurbished', 'used', 'damaged')
);

-- Insert values
INSERT INTO products (product_name, status, category, condition) VALUES
    ('Laptop', 'available', 'electronics', 'new'),
    ('T-Shirt', 'available', 'clothing', 'new'),
    ('Used Book', 'available', 'books', 'used'),
    ('Broken Phone', 'discontinued', 'electronics', 'damaged');

-- Queries
SELECT * FROM products WHERE status = 'available';
SELECT * FROM products WHERE category = 'electronics';

-- Case-insensitive
SELECT * FROM products WHERE status = 'AVAILABLE';  -- Works

-- Get ENUM values
SHOW COLUMNS FROM products WHERE Field = 'status';

-- Get numeric position (1-indexed)
INSERT INTO products (product_name, status, category, condition) 
VALUES ('Item', 1, 1, 1);  -- Use numeric index

SELECT product_id, status FROM products;
-- Returns: 'available', 'out_of_stock', etc. (string values shown)
```

**Internal Storage**:
- 1-2 bytes depending on number of values
- Stored as integer (index in the list)
- Faster comparisons than string

**Adding New ENUM Value**:
```sql
-- Need ALTER TABLE to add values
ALTER TABLE products 
MODIFY COLUMN status ENUM(
    'available', 
    'out_of_stock', 
    'discontinued', 
    'on_order',
    'pre_order'  -- New value
);
```

**ENUM Advantages**:
- ✅ Space-efficient
- ✅ Data validation built-in
- ✅ Fast comparisons
- ✅ Clear domain constraints

**ENUM Disadvantages**:
- ❌ Adding values requires ALTER TABLE
- ❌ Difficult to refactor
- ❌ Not flexible for dynamic values

---

### SET - Multiple Choices

```sql
-- Syntax
SET('value1', 'value2', 'value3', ...)

-- Max 64 unique values

-- Comprehensive Example
CREATE TABLE user_preferences (
    user_id INT PRIMARY KEY,
    interests SET(
        'sports',
        'music',
        'reading',
        'traveling',
        'cooking',
        'gaming',
        'movies',
        'technology'
    ),
    notifications SET(
        'email',
        'sms',
        'push_notification',
        'in_app_message'
    )
);

-- Insert values
INSERT INTO user_preferences VALUES
    (1, 'sports,music,traveling', 'email,push_notification'),
    (2, 'reading,cooking', 'email,sms'),
    (3, 'music,gaming,movies', 'push_notification'),
    (4, 'sports', 'email,sms,push_notification');

-- Query - Check if value exists
SELECT * FROM user_preferences 
WHERE FIND_IN_SET('sports', interests) > 0;

SELECT * FROM user_preferences 
WHERE FIND_IN_SET('email', notifications) > 0;

-- Query - Multiple conditions
SELECT * FROM user_preferences 
WHERE FIND_IN_SET('music', interests) > 0
  AND FIND_IN_SET('email', notifications) > 0;

-- Check for any value in SET
SELECT * FROM user_preferences 
WHERE interests != '';  -- Has at least one interest

-- Count values in SET
SELECT user_id, 
       CHAR_LENGTH(interests) - CHAR_LENGTH(REPLACE(interests, ',', '')) + 1 AS count_interests
FROM user_preferences;

-- Alternative count using FIND_IN_SET
SELECT user_id,
       (FIND_IN_SET('sports', interests) > 0) +
       (FIND_IN_SET('music', interests) > 0) +
       (FIND_IN_SET('reading', interests) > 0) AS matching_count
FROM user_preferences;
```

**Internal Storage**:
- 1-8 bytes depending on number of values
- Stored as bitmask

**Example with Permissions**:
```sql
CREATE TABLE user_roles (
    user_id INT PRIMARY KEY,
    permissions SET(
        'read',
        'write',
        'delete',
        'create',
        'admin',
        'export'
    )
);

INSERT INTO user_roles VALUES
    (1, 'read'),
    (2, 'read,write'),
    (3, 'read,write,delete,export'),
    (4, 'read,write,delete,create,admin,export');

-- Check specific permission
SELECT * FROM user_roles 
WHERE FIND_IN_SET('admin', permissions) > 0;

-- Grant permission (add to SET)
UPDATE user_roles 
SET permissions = CONCAT(permissions, ',admin') 
WHERE user_id = 2
  AND FIND_IN_SET('admin', permissions) = 0;

-- Revoke permission (remove from SET)
UPDATE user_roles 
SET permissions = TRIM(BOTH ',' FROM REPLACE(CONCAT(',', permissions, ','), ',admin,', ','))
WHERE user_id = 2;
```

---

### ENUM vs SET Comparison

```
┌──────────────┬────────────────────┬──────────────────────┐
│ Feature      │ ENUM               │ SET                  │
├──────────────┼────────────────────┼──────────────────────┤
│ Values       │ Single value       │ Multiple values      │
│ Max Values   │ 65,535             │ 64                   │
│ Storage      │ 1-2 bytes          │ 1-8 bytes            │
│ Use Case     │ Status, Category   │ Permissions, Flags   │
│ Query        │ Direct =           │ FIND_IN_SET()        │
│ Add Value    │ ALTER TABLE needed │ ALTER TABLE needed   │
│ Ordering     │ By insertion order │ By insertion order   │
└──────────────┴────────────────────┴──────────────────────┘
```

---

## **🔹 🧩 JSON Data Type**

JSON (JavaScript Object Notation) allows storing structured data as text.

### Basic Syntax

```sql
-- Syntax
JSON

-- Specifications
- Stores JSON documents
- Validates JSON format
- Text storage, internally parsed
- UTF-8 encoding
- Max size: 4GB (limited by LONGTEXT)

-- Examples
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    profile JSON,
    metadata JSON
);
```

### Inserting JSON

```sql
-- Insert JSON object
INSERT INTO users (name, profile) VALUES 
    ('Alice', '{"age": 30, "city": "New York", "email": "alice@example.com"}');

-- Insert JSON array
INSERT INTO users (name, metadata) VALUES 
    ('Bob', '["tag1", "tag2", "tag3"]');

-- Insert JSON with nested objects
INSERT INTO users (name, profile) VALUES
    ('Charlie', '{
        "age": 28,
        "address": {
            "street": "123 Main St",
            "city": "Boston",
            "zip": "02101"
        },
        "hobbies": ["reading", "gaming", "sports"]
    }');

-- Insert empty JSON object/array
INSERT INTO users (name, profile) VALUES ('David', '{}');
INSERT INTO users (name, metadata) VALUES ('Eve', '[]');
```

### Querying JSON

#### Extract JSON values

```sql
-- Extract value using path (returns quoted string)
SELECT JSON_EXTRACT(profile, '$.age') FROM users WHERE name = 'Alice';
-- Returns: 30

SELECT JSON_EXTRACT(profile, '$.address.city') FROM users WHERE name = 'Charlie';
-- Returns: "Boston"

-- Extract without quotes
SELECT JSON_UNQUOTE(JSON_EXTRACT(profile, '$.age')) FROM users;
-- Returns: 30 (as number)

-- Shorthand syntax (MySQL 5.7+)
SELECT profile->'$.age' FROM users;  -- Returns: 30
SELECT profile->>'$.age' FROM users;  -- Returns: 30 (unquoted)

-- Extract from arrays
SELECT JSON_EXTRACT(metadata, '$[0]') FROM users;  -- First element
SELECT JSON_EXTRACT(metadata, '$[1]') FROM users;  -- Second element
```

#### Filter with JSON

```sql
-- WHERE clause with JSON
SELECT * FROM users 
WHERE JSON_EXTRACT(profile, '$.age') > 25;

-- WHERE with nested JSON
SELECT * FROM users 
WHERE JSON_EXTRACT(profile, '$.address.city') = 'Boston';

-- WHERE with JSON array contains
SELECT * FROM users 
WHERE JSON_CONTAINS(metadata, '"reading"');  -- Contains value

-- Find users older than 30
SELECT * FROM users 
WHERE JSON_UNQUOTE(JSON_EXTRACT(profile, '$.age')) > 30;
```

#### Modify JSON

```sql
-- Set/update JSON value
UPDATE users 
SET profile = JSON_SET(profile, '$.age', 31) 
WHERE name = 'Alice';

-- Add new field
UPDATE users 
SET profile = JSON_SET(profile, '$.country', 'USA') 
WHERE name = 'Alice';

-- Replace entire field
UPDATE users 
SET profile = JSON_REPLACE(profile, '$.city', 'Los Angeles') 
WHERE name = 'Alice';

-- Remove field
UPDATE users 
SET profile = JSON_REMOVE(profile, '$.city') 
WHERE name = 'Alice';

-- Insert into array
UPDATE users 
SET metadata = JSON_ARRAY_INSERT(metadata, '$[2]', 'tag3') 
WHERE name = 'Bob';

-- Append to array
UPDATE users 
SET metadata = JSON_ARRAY_APPEND(metadata, '$', 'new_tag') 
WHERE name = 'Bob';
```

#### JSON Functions

| Function | Purpose | Example |
|----------|---------|---------|
| **JSON_EXTRACT** | Extract value by path | `JSON_EXTRACT(json, '$.key')` |
| **JSON_UNQUOTE** | Remove quotes from string | `JSON_UNQUOTE(JSON_EXTRACT(...))` |
| **JSON_SET** | Set/update value | `JSON_SET(json, '$.key', value)` |
| **JSON_REPLACE** | Replace value | `JSON_REPLACE(json, '$.key', value)` |
| **JSON_REMOVE** | Remove field | `JSON_REMOVE(json, '$.key')` |
| **JSON_CONTAINS** | Check if contains value | `JSON_CONTAINS(json, value)` |
| **JSON_ARRAY** | Create array | `JSON_ARRAY(val1, val2)` |
| **JSON_OBJECT** | Create object | `JSON_OBJECT('key', val)` |
| **JSON_LENGTH** | Get length | `JSON_LENGTH(json)` |
| **JSON_KEYS** | Get object keys | `JSON_KEYS(json)` |
| **JSON_TYPE** | Get value type | `JSON_TYPE(json)` |

### Comprehensive JSON Example

```sql
-- Create table with JSON
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100),
    details JSON
);

-- Insert complex JSON
INSERT INTO products (product_name, details) VALUES
    ('Laptop', '{
        "brand": "Dell",
        "price": 1200.00,
        "specs": {
            "processor": "Intel i7",
            "ram": 16,
            "storage": 512
        },
        "available_colors": ["black", "silver", "gold"],
        "reviews": [
            {"rating": 5, "comment": "Great laptop"},
            {"rating": 4, "comment": "Good value"}
        ]
    }');

-- Query
SELECT product_name,
       JSON_UNQUOTE(JSON_EXTRACT(details, '$.brand')) AS brand,
       JSON_UNQUOTE(JSON_EXTRACT(details, '$.price')) AS price,
       JSON_UNQUOTE(JSON_EXTRACT(details, '$.specs.processor')) AS processor
FROM products;

-- Filter by price
SELECT * FROM products 
WHERE JSON_EXTRACT(details, '$.price') > 1000;

-- Find products with specific color
SELECT * FROM products 
WHERE JSON_CONTAINS(details->'$.available_colors', '"black"');

-- Update price
UPDATE products 
SET details = JSON_SET(details, '$.price', 1100)
WHERE product_id = 1;

-- Add new field
UPDATE products 
SET details = JSON_SET(details, '$.warranty_months', 24)
WHERE product_id = 1;

-- Add review
UPDATE products 
SET details = JSON_ARRAY_APPEND(
    details, 
    '$.reviews', 
    JSON_OBJECT('rating', 5, 'comment', 'Amazing product')
)
WHERE product_id = 1;
```

### JSON Advantages & Disadvantages

**Advantages**:
- ✅ Flexible schema (no predefined structure)
- ✅ Nested data support
- ✅ Handle complex data structures
- ✅ Version control friendly (readable format)

**Disadvantages**:
- ❌ Slower queries vs structured columns
- ❌ Larger storage size
- ❌ Harder to normalize data
- ❌ Query optimization challenges

### When to Use JSON

```sql
-- Good use cases:
-- 1. Dynamic/flexible data
CREATE TABLE user_settings (
    user_id INT PRIMARY KEY,
    settings JSON  -- Any setting can be added
);

-- 2. Nested structures
CREATE TABLE documents (
    doc_id INT PRIMARY KEY,
    content JSON  -- Hierarchical data
);

-- 3. No strict schema
CREATE TABLE audit_log (
    log_id INT PRIMARY KEY,
    event_data JSON  -- Varies by event type
);

-- NOT recommended:
-- 1. Highly relational data - use normalized tables
-- 2. Large-scale analytics - better with columns
-- 3. Frequently queried fields - define columns instead
```

---

## **📊 Data Types Quick Reference**

```
┌─────────────────┬──────────┬─────────────────────────────────┐
│ Category        │ Type     │ Use Case                        │
├─────────────────┼──────────┼─────────────────────────────────┤
│ NUMERIC         │ INT      │ IDs, counts, general integers   │
│                 │ DECIMAL  │ Money, precise values           │
│                 │ FLOAT    │ Scientific, approximate values  │
├─────────────────┼──────────┼─────────────────────────────────┤
│ STRING          │ VARCHAR  │ Names, emails, URLs             │
│                 │ CHAR     │ Fixed-length codes              │
│                 │ TEXT     │ Long articles, descriptions     │
│                 │ ENUM     │ Single choice from list         │
│                 │ SET      │ Multiple choices                │
├─────────────────┼──────────┼─────────────────────────────────┤
│ DATE/TIME       │ DATE     │ Just the date                   │
│                 │ TIME     │ Just the time                   │
│                 │ DATETIME │ Date and time (no timezone)     │
│                 │ TIMESTAMP│ Date/time with timezone support │
├─────────────────┼──────────┼─────────────────────────────────┤
│ BOOLEAN         │ TINYINT  │ True/False values               │
├─────────────────┼──────────┼─────────────────────────────────┤
│ STRUCTURED      │ JSON     │ Flexible nested data            │
└─────────────────┴──────────┴─────────────────────────────────┘
```

---

## **🎯 Best Practices Summary**

```
1. NUMERIC TYPES
   ✅ Use INT for IDs and general counts
   ✅ Use DECIMAL for money/prices
   ✅ Use BIGINT for large counters
   ❌ Don't use FLOAT for money

2. STRING TYPES
   ✅ Use VARCHAR for variable text
   ✅ Use CHAR for fixed-length codes
   ✅ Use TEXT only for large content
   ✅ Use ENUM for predefined choices
   ❌ Don't use TEXT for short strings

3. DATE/TIME TYPES
   ✅ Use DATE for dates only
   ✅ Use DATETIME for timestamps without timezone
   ✅ Use TIMESTAMP for timezone-aware timestamps
   ✅ Use YEAR for year only
   ❌ Don't use STRING for dates

4. BOOLEAN
   ✅ Use BOOLEAN/TINYINT(1) for flags
   ✅ Use 0 for FALSE, 1 for TRUE
   ❌ Don't use 'yes'/'no' strings

5. ENUM/SET
   ✅ Use ENUM for single fixed choices
   ✅ Use SET for multiple fixed choices
   ✅ Use when values rarely change
   ❌ Don't use for frequently changing values

6. JSON
   ✅ Use for flexible/unstructured data
   ✅ Use for nested complex data
   ❌ Don't use instead of proper normalization
   ❌ Don't use for simple tabular data
```

---

This comprehensive lecture covers all MySQL data types! You can copy this into your **Data Types.md** file in Day_3.