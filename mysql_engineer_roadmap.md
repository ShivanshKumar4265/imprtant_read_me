# MySQL Zero → Engineer: The Complete Roadmap
> **Goal:** Not just someone who writes queries — someone who understands MySQL deeply enough to design schemas, tune engines, build data layers, write drivers, and make architectural decisions that scale.

---

## Table of Contents

1. [Engineer vs Developer Mindset](#0-engineer-vs-developer-mindset)
2. [Phase 1 — Foundations: SQL & MySQL Basics](#phase-1--foundations-sql--mysql-basics)
3. [Phase 2 — Data Definition Language (DDL)](#phase-2--data-definition-language-ddl)
4. [Phase 3 — Data Types (Complete Mastery)](#phase-3--data-types-complete-mastery)
5. [Phase 4 — Data Manipulation Language (DML)](#phase-4--data-manipulation-language-dml)
6. [Phase 5 — Querying: SELECT (Complete Mastery)](#phase-5--querying-select-complete-mastery)
7. [Phase 6 — Joins (Every Type, Every Edge Case)](#phase-6--joins)
8. [Phase 7 — Subqueries & CTEs](#phase-7--subqueries--ctes)
9. [Phase 8 — Aggregations, Grouping & Window Functions](#phase-8--aggregations-grouping--window-functions)
10. [Phase 9 — Indexes (The Most Critical Topic)](#phase-9--indexes)
11. [Phase 10 — Constraints & Data Integrity](#phase-10--constraints--data-integrity)
12. [Phase 11 — Views, Stored Procedures, Functions & Triggers](#phase-11--views-stored-procedures-functions--triggers)
13. [Phase 12 — Transactions & Concurrency](#phase-12--transactions--concurrency)
14. [Phase 13 — MySQL Internals (InnoDB Engine)](#phase-13--mysql-internals-innodb-engine)
15. [Phase 14 — Query Optimization & EXPLAIN](#phase-14--query-optimization--explain)
16. [Phase 15 — Schema Design & Normalization](#phase-15--schema-design--normalization)
17. [Phase 16 — Advanced MySQL Features](#phase-16--advanced-mysql-features)
18. [Phase 17 — Partitioning](#phase-17--partitioning)
19. [Phase 18 — Replication & High Availability](#phase-18--replication--high-availability)
20. [Phase 19 — Backup, Recovery & Security](#phase-19--backup-recovery--security)
21. [Phase 20 — Performance Engineering](#phase-20--performance-engineering)
22. [Phase 21 — MySQL with Java / Spring Boot](#phase-21--mysql-with-java--spring-boot)
23. [Phase 22 — Building Tools on Top of MySQL](#phase-22--building-tools-on-top-of-mysql)
24. [Phase 23 — MySQL Internals: Build Your Own Mini Driver](#phase-23--mysql-internals-build-your-own-mini-driver)
25. [Month-by-Month Timeline](#month-by-month-timeline)
26. [Projects to Build at Each Level](#projects-to-build-at-each-level)

---

## 0. Engineer vs Developer Mindset

| Dimension | SQL Developer | MySQL Engineer |
|---|---|---|
| **Thinking** | "Does this query return the right rows?" | "What is MySQL doing internally to execute this?" |
| **Indexes** | Knows what they are | Knows B-tree internals, covering index, index selectivity |
| **Query tuning** | Adds an index and hopes | Reads EXPLAIN output, trace optimizer, rewrites queries |
| **Schema** | Tables with columns | Normalized schemas, access patterns, cardinality analysis |
| **Transactions** | Wraps in BEGIN/COMMIT | Understands MVCC, isolation levels, phantom reads, deadlock analysis |
| **Performance** | "It's slow" | "Buffer pool hit rate is low / this is a full table scan / I need a composite index" |
| **Scaling** | Adds more RAM | Knows read replicas, sharding, partitioning, query routing |
| **Drivers** | Uses one | Understands MySQL wire protocol, connection pooling internals |
| **Security** | Username + password | Privilege model, SQL injection vectors, audit logs, encryption |
| **Architecture** | MySQL for everything | Knows when to use MySQL, when to use a different store |

> **Engineer rule:** Every slow query is a puzzle. You don't just fix it — you explain *why* it was slow, *what MySQL was doing*, and *what you changed and why it's faster now*.

---

## Phase 1 — Foundations: SQL & MySQL Basics

---

### 1.1 What is MySQL?

- **RDBMS** — Relational Database Management System
- Stores data in **tables** (relations) with rows and columns
- Uses **SQL** (Structured Query Language) — declarative, not imperative
- MySQL vs MariaDB vs PostgreSQL vs SQLite — know the differences
- MySQL editions: Community (free), Enterprise (paid)
- MySQL vs NoSQL — when to use which
- Current MySQL versions: 8.0, 8.4, 9.x — know the major release features

---

### 1.2 Installation & Setup

#### 1.2.1 Install MySQL
- Ubuntu/Debian: `sudo apt install mysql-server`
- macOS: `brew install mysql`
- Docker: `docker run -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 mysql:8.0`
- Windows: MySQL Installer

#### 1.2.2 MySQL CLI Client
- Connect: `mysql -u root -p`
- Connect to database: `mysql -u user -p dbname`
- Connect to remote: `mysql -h hostname -P 3306 -u user -p`
- Exit: `exit` or `quit` or `\q`
- Help: `help` or `\h`
- Status: `\s`
- Execute file: `mysql -u user -p db < script.sql`
- `-e` flag: `mysql -u user -p -e "SELECT 1;"`

#### 1.2.3 MySQL Workbench
- GUI client — connection management, schema browser, query editor
- EXPLAIN visual — graphical query plan
- Schema designer — EER diagrams
- Performance Dashboard

#### 1.2.4 Other Tools
- **DBeaver** — universal DB client, excellent for MySQL
- **TablePlus** — macOS/Windows, fast and lightweight
- **DataGrip** — JetBrains, best intellisense
- **phpMyAdmin** — browser-based, for servers

---

### 1.3 MySQL Configuration

#### 1.3.1 Configuration File
- Location: `/etc/mysql/my.cnf` or `/etc/my.cnf` or `~/.my.cnf`
- Structure:
```ini
[mysqld]
innodb_buffer_pool_size = 1G
max_connections = 200
slow_query_log = ON
long_query_time = 1

[mysql]
default-character-set = utf8mb4

[client]
default-character-set = utf8mb4
```
- `SHOW VARIABLES;` — view all system variables
- `SHOW VARIABLES LIKE 'innodb%';` — filtered view
- `SET GLOBAL variable_name = value;` — change at runtime
- `SET SESSION variable_name = value;` — session only

#### 1.3.2 System Databases
- `information_schema` — metadata about all databases/tables/columns
- `performance_schema` — runtime performance data
- `mysql` — users, privileges, system tables
- `sys` — human-readable views over performance_schema

---

### 1.4 Databases (Schemas)

```sql
-- Create database
CREATE DATABASE myapp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- List databases
SHOW DATABASES;

-- Select database
USE myapp;

-- Current database
SELECT DATABASE();

-- Drop database (destructive!)
DROP DATABASE myapp;

-- Show create statement
SHOW CREATE DATABASE myapp;
```

- **Character set:** encoding for storing text. Always use `utf8mb4` (not `utf8` — MySQL's utf8 is broken, only 3 bytes)
- **Collation:** rules for comparing/sorting text
  - `utf8mb4_unicode_ci` — Unicode rules, case insensitive
  - `utf8mb4_bin` — byte comparison, case sensitive
  - `utf8mb4_0900_ai_ci` — MySQL 8.0 default, Unicode 9.0, accent insensitive

---

## Phase 2 — Data Definition Language (DDL)

---

### 2.1 CREATE TABLE

```sql
CREATE TABLE users (
    id          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    username    VARCHAR(50)     NOT NULL,
    email       VARCHAR(255)    NOT NULL,
    password    VARCHAR(255)    NOT NULL,
    created_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at  DATETIME        NULL,

    PRIMARY KEY (id),
    UNIQUE KEY uq_users_email (email),
    UNIQUE KEY uq_users_username (username),
    INDEX       idx_users_created_at (created_at)
) ENGINE = InnoDB
  DEFAULT CHARSET = utf8mb4
  COLLATE = utf8mb4_unicode_ci;
```

- `ENGINE = InnoDB` — default, always use InnoDB (supports transactions, FK)
- `AUTO_INCREMENT` — starts at 1, increment by 1
- `DEFAULT CURRENT_TIMESTAMP` — server-side default
- `ON UPDATE CURRENT_TIMESTAMP` — auto-update on row change
- `COMMENT 'Users of the application'` — document your tables

---

### 2.2 ALTER TABLE

```sql
-- Add column
ALTER TABLE users ADD COLUMN phone VARCHAR(20) NULL AFTER email;

-- Modify column (change type/constraints)
ALTER TABLE users MODIFY COLUMN phone VARCHAR(30) NOT NULL;

-- Rename column (MySQL 8.0+)
ALTER TABLE users RENAME COLUMN phone TO phone_number;

-- Drop column
ALTER TABLE users DROP COLUMN phone_number;

-- Add index
ALTER TABLE users ADD INDEX idx_users_deleted_at (deleted_at);

-- Drop index
ALTER TABLE users DROP INDEX idx_users_deleted_at;

-- Add foreign key
ALTER TABLE posts ADD CONSTRAINT fk_posts_user
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;

-- Drop foreign key
ALTER TABLE posts DROP FOREIGN KEY fk_posts_user;

-- Rename table
ALTER TABLE users RENAME TO app_users;
-- or:
RENAME TABLE users TO app_users;

-- Change table options
ALTER TABLE users
    ENGINE = InnoDB
    ROW_FORMAT = DYNAMIC
    CHARACTER SET = utf8mb4;

-- Multiple changes in one statement (efficient — one table rebuild)
ALTER TABLE users
    ADD COLUMN age TINYINT UNSIGNED NULL,
    ADD COLUMN bio TEXT NULL,
    ADD INDEX idx_users_age (age);
```

---

### 2.3 DROP & TRUNCATE

```sql
-- Drop table (structure + data)
DROP TABLE users;

-- Drop if exists (safe)
DROP TABLE IF EXISTS users;

-- Truncate (delete all rows, reset AUTO_INCREMENT, faster than DELETE)
TRUNCATE TABLE users;

-- Truncate vs DELETE:
-- TRUNCATE: DDL, no WHERE, resets AUTO_INCREMENT, non-transactional, faster
-- DELETE: DML, supports WHERE, transactional, triggers fire
```

---

### 2.4 CREATE TABLE AS SELECT

```sql
-- Create new table from query result (copies data, not indexes/FKs)
CREATE TABLE users_backup AS
    SELECT * FROM users WHERE created_at < '2024-01-01';

-- Create empty table with same structure (no data)
CREATE TABLE users_temp LIKE users;
```

---

### 2.5 SHOW Commands

```sql
SHOW TABLES;
SHOW TABLES LIKE 'user%';
SHOW FULL TABLES;                    -- shows table type (BASE TABLE/VIEW)
SHOW COLUMNS FROM users;             -- column definitions
SHOW FULL COLUMNS FROM users;        -- includes collation, privileges, comment
DESCRIBE users;                      -- shorthand for SHOW COLUMNS
DESC users;                          -- even shorter
SHOW CREATE TABLE users;             -- full CREATE TABLE statement
SHOW INDEX FROM users;               -- all indexes on table
SHOW TABLE STATUS LIKE 'users';      -- engine, rows, size, AUTO_INCREMENT
```

---

## Phase 3 — Data Types (Complete Mastery)

> Choosing the wrong data type is a schema design bug. It wastes storage and hurts performance.

---

### 3.1 Integer Types

| Type | Storage | Signed Range | Unsigned Range |
|---|---|---|---|
| `TINYINT` | 1 byte | -128 to 127 | 0 to 255 |
| `SMALLINT` | 2 bytes | -32,768 to 32,767 | 0 to 65,535 |
| `MEDIUMINT` | 3 bytes | -8M to 8M | 0 to 16M |
| `INT` / `INTEGER` | 4 bytes | -2.1B to 2.1B | 0 to 4.2B |
| `BIGINT` | 8 bytes | ±9.2 × 10¹⁸ | 0 to 18.4 × 10¹⁸ |

- **UNSIGNED** — doubles positive range, rejects negative values
- `INT(11)` — the width is a display hint only, NOT a storage limit (deprecated in MySQL 8.0)
- `AUTO_INCREMENT` always use `BIGINT UNSIGNED` for PKs in large tables
- `BOOL` / `BOOLEAN` — alias for `TINYINT(1)`: 0 = false, 1 = true
- Engineer decision: don't use `INT` for IDs if table will exceed 2 billion rows — use `BIGINT`

---

### 3.2 Floating-Point & Fixed-Point

| Type | Storage | Precision |
|---|---|---|
| `FLOAT` | 4 bytes | ~7 decimal digits |
| `DOUBLE` | 8 bytes | ~15 decimal digits |
| `DECIMAL(M,D)` | Variable | Exact, M total digits, D after decimal |

- `FLOAT`/`DOUBLE` — approximate (binary floating point). Never use for money
- `DECIMAL(10,2)` — exact. Use for money, tax, prices: e.g., `DECIMAL(15,4)`
- `DECIMAL` stores as string internally — slower arithmetic but exact

---

### 3.3 String Types

| Type | Max Size | Notes |
|---|---|---|
| `CHAR(N)` | 255 chars | Fixed length, right-padded with spaces |
| `VARCHAR(N)` | 65,535 bytes | Variable length, 1-2 byte length prefix |
| `TINYTEXT` | 255 bytes | Text with 1-byte length prefix |
| `TEXT` | 65,535 bytes | Text with 2-byte length prefix |
| `MEDIUMTEXT` | 16 MB | 3-byte prefix |
| `LONGTEXT` | 4 GB | 4-byte prefix |
| `BINARY(N)` | 255 bytes | Fixed-length binary |
| `VARBINARY(N)` | 65,535 bytes | Variable binary |
| `TINYBLOB` | 255 bytes | Binary blob |
| `BLOB` | 65,535 bytes | Binary blob |
| `MEDIUMBLOB` | 16 MB | Binary blob |
| `LONGBLOB` | 4 GB | Binary blob |

- `CHAR(N)`: use for fixed-length data (ISO country codes, MD5 hashes)
- `VARCHAR(N)`: use for variable-length strings; MySQL allocates only what's needed
- `TEXT` types: stored off-page (not inline in row) — slower for indexed lookups
- Never index full TEXT columns — use `FULLTEXT` index or prefix index
- `VARCHAR(255)` vs `VARCHAR(65535)` — doesn't cost more storage, but index prefix must be `VARCHAR(255)` max without row format changes
- **Always use `utf8mb4`** — other charsets won't store emojis

---

### 3.4 Date & Time Types

| Type | Storage | Format | Range |
|---|---|---|---|
| `DATE` | 3 bytes | `YYYY-MM-DD` | 1000-01-01 to 9999-12-31 |
| `TIME` | 3 bytes | `HH:MM:SS` | -838:59:59 to 838:59:59 |
| `DATETIME` | 5 bytes | `YYYY-MM-DD HH:MM:SS` | 1000-01-01 to 9999-12-31 |
| `TIMESTAMP` | 4 bytes | `YYYY-MM-DD HH:MM:SS` | 1970-01-01 to 2038-01-19 |
| `YEAR` | 1 byte | `YYYY` | 1901 to 2155 |

- `TIMESTAMP` — stored as UTC, converted to session timezone on read. **Use for audit timestamps.**
- `DATETIME` — stored as-is, no timezone conversion. **Use for scheduled times, business dates.**
- `TIMESTAMP` 2038 problem — many systems migrating to `DATETIME` or `BIGINT` (Unix epoch ms)
- `DATETIME(6)` / `TIMESTAMP(6)` — microsecond precision (6 fractional digits)
- `DEFAULT CURRENT_TIMESTAMP` only works on `TIMESTAMP` and `DATETIME`

---

### 3.5 Special Types

#### 3.5.1 ENUM
```sql
status ENUM('active', 'inactive', 'pending', 'banned') NOT NULL DEFAULT 'pending'
```
- Stored as integer (1,2,3...) internally — very storage efficient
- Sorted by definition order, not alphabetically
- Adding a value in the middle requires `ALTER TABLE` (expensive)
- Checking valid values at DB level
- Alternative: lookup table + FK — more flexible but more joins

#### 3.5.2 SET
```sql
permissions SET('read', 'write', 'delete', 'admin')
```
- Multiple values selected simultaneously
- Stored as bitmask
- Rarely used — prefer junction tables

#### 3.5.3 JSON (MySQL 5.7.8+)
```sql
metadata JSON NULL
```
- Stored as binary JSON — validated on insert
- `JSON_EXTRACT(metadata, '$.key')` — or `metadata->>'$.key'`
- `JSON_SET()`, `JSON_REMOVE()`, `JSON_ARRAY()`, `JSON_OBJECT()`
- `JSON_CONTAINS()`, `JSON_SEARCH()`
- Multi-valued indexes on JSON arrays (MySQL 8.0+)
- Generated columns from JSON paths
- Use JSON for truly schemaless data — not as a crutch to avoid schema design

#### 3.5.4 Spatial Types
```sql
location POINT NOT NULL SRID 4326
```
- `POINT`, `LINESTRING`, `POLYGON`, `MULTIPOINT`, `MULTIPOLYGON`, `GEOMETRY`, `GEOMETRYCOLLECTION`
- `ST_Distance()`, `ST_Contains()`, `ST_Within()`, `ST_Intersects()`
- `ST_GeomFromText('POINT(77.2090 28.6139)')` — WKT format
- `MBRContains()`, `MBRIntersects()` — bounding box functions
- Spatial indexes: `SPATIAL INDEX (location)` — R-tree based
- SRID 4326 — WGS 84 (GPS coordinates, lat/lng)
- SRID 0 — flat plane (no geographic meaning)
- Used in CoRide for pickup/dropoff points

#### 3.5.5 BIT
```sql
flags BIT(8)
```
- `BIT(M)` — M-bit field (1 to 64)
- Useful for boolean flags packed together
- `b'10101010'` — binary literal

---

## Phase 4 — Data Manipulation Language (DML)

---

### 4.1 INSERT

```sql
-- Basic
INSERT INTO users (username, email, password)
VALUES ('john', 'john@example.com', 'hashed_pw');

-- Multiple rows (efficient — one round trip)
INSERT INTO users (username, email, password)
VALUES
    ('alice', 'alice@example.com', 'hash1'),
    ('bob',   'bob@example.com',   'hash2'),
    ('carol', 'carol@example.com', 'hash3');

-- Insert from SELECT
INSERT INTO users_archive (id, username, email)
SELECT id, username, email FROM users WHERE deleted_at IS NOT NULL;

-- INSERT IGNORE — skip rows that violate unique constraints
INSERT IGNORE INTO users (username, email) VALUES ('john', 'john@example.com');

-- INSERT ... ON DUPLICATE KEY UPDATE — upsert
INSERT INTO page_views (page_id, count)
VALUES (42, 1)
ON DUPLICATE KEY UPDATE count = count + 1;

-- REPLACE INTO — delete + insert if duplicate (use with caution)
REPLACE INTO settings (key, value) VALUES ('theme', 'dark');

-- LAST_INSERT_ID() — get AUTO_INCREMENT of last insert
SELECT LAST_INSERT_ID();

-- ROW_COUNT() — rows affected by last DML
SELECT ROW_COUNT();
```

---

### 4.2 UPDATE

```sql
-- Basic
UPDATE users SET email = 'new@example.com' WHERE id = 42;

-- Multiple columns
UPDATE users
SET
    email      = 'new@example.com',
    updated_at = NOW()
WHERE id = 42;

-- Update with JOIN
UPDATE orders o
JOIN users u ON o.user_id = u.id
SET o.user_email = u.email
WHERE o.user_email IS NULL;

-- Update with subquery
UPDATE products
SET price = price * 1.10
WHERE category_id IN (
    SELECT id FROM categories WHERE name = 'Electronics'
);

-- LIMIT (MySQL extension — limit rows updated)
UPDATE users SET status = 'inactive' WHERE last_login < '2023-01-01' LIMIT 1000;

-- Update multiple tables (MySQL extension)
UPDATE users u, profiles p
SET u.name = 'John', p.bio = 'Updated'
WHERE u.id = p.user_id AND u.id = 42;
```

---

### 4.3 DELETE

```sql
-- Basic
DELETE FROM users WHERE id = 42;

-- Delete with LIMIT (safe — don't delete more than intended)
DELETE FROM logs WHERE created_at < '2023-01-01' LIMIT 10000;

-- Delete with JOIN
DELETE u FROM users u
JOIN blacklist b ON u.email = b.email;

-- Delete all rows (slow — use TRUNCATE for that)
DELETE FROM temp_data;

-- Soft delete pattern (recommended for most apps)
UPDATE users SET deleted_at = NOW() WHERE id = 42;
-- Then always filter: WHERE deleted_at IS NULL

-- Cascading deletes via FK ON DELETE CASCADE
-- (rows in child tables auto-deleted when parent is deleted)
```

---

### 4.4 SELECT (Basic — Full depth in Phase 5)

```sql
-- All columns (avoid in production code)
SELECT * FROM users;

-- Specific columns
SELECT id, username, email FROM users;

-- Aliases
SELECT id AS user_id, username AS name FROM users;

-- Expressions
SELECT
    id,
    username,
    CONCAT(first_name, ' ', last_name) AS full_name,
    DATEDIFF(NOW(), created_at) AS days_since_signup
FROM users;

-- Distinct (de-duplicate rows)
SELECT DISTINCT country FROM users;

-- Limit rows
SELECT * FROM users LIMIT 10;
SELECT * FROM users LIMIT 10 OFFSET 20;  -- rows 21-30
SELECT * FROM users LIMIT 20, 10;         -- same as above (offset, count)
```

---

## Phase 5 — Querying: SELECT (Complete Mastery)

---

### 5.1 WHERE Clause

```sql
-- Comparison operators
WHERE age > 18
WHERE age >= 18
WHERE age < 65
WHERE age BETWEEN 18 AND 65      -- inclusive on both ends
WHERE age NOT BETWEEN 18 AND 65

-- NULL comparison (NEVER use = NULL)
WHERE deleted_at IS NULL
WHERE deleted_at IS NOT NULL

-- String matching
WHERE username = 'john'           -- exact match (case insensitive by default in ci collation)
WHERE username LIKE 'jo%'         -- starts with
WHERE username LIKE '%ohn'        -- ends with
WHERE username LIKE '%oh%'        -- contains
WHERE username LIKE 'j_hn'        -- _ = any single char
WHERE username NOT LIKE 'test%'

-- Escape in LIKE
WHERE path LIKE '50\%%' ESCAPE '\'  -- literal % after 50

-- Case-sensitive LIKE
WHERE username LIKE BINARY 'John%'

-- IN / NOT IN
WHERE status IN ('active', 'pending')
WHERE id NOT IN (1, 2, 3)
WHERE user_id IN (SELECT id FROM users WHERE country = 'IN')  -- correlated subquery

-- Logical operators
WHERE age > 18 AND country = 'IN'
WHERE status = 'active' OR status = 'pending'
WHERE NOT (status = 'banned')

-- Operator precedence: AND binds tighter than OR
WHERE (status = 'active' OR status = 'pending') AND country = 'IN'

-- XOR (MySQL extension)
WHERE a = 1 XOR b = 1  -- true if exactly one is true

-- REGEXP / RLIKE
WHERE username REGEXP '^[a-z][a-z0-9_]{2,19}$'

-- SOUNDS LIKE (Soundex)
WHERE first_name SOUNDS LIKE 'John'
```

---

### 5.2 ORDER BY

```sql
-- Ascending (default)
SELECT * FROM users ORDER BY username;
SELECT * FROM users ORDER BY username ASC;

-- Descending
SELECT * FROM users ORDER BY created_at DESC;

-- Multiple columns
SELECT * FROM users ORDER BY country ASC, username ASC;

-- NULL handling (NULLs sort first in ASC, last in DESC)
SELECT * FROM users ORDER BY deleted_at IS NULL, deleted_at;  -- NULLs last

-- Order by expression
SELECT * FROM orders ORDER BY total_price * quantity DESC;

-- Order by column alias
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM users ORDER BY full_name;

-- Order by column position (avoid — fragile)
SELECT id, username FROM users ORDER BY 2;

-- FIELD() — custom order
SELECT * FROM users ORDER BY FIELD(status, 'active', 'pending', 'inactive', 'banned');
```

---

### 5.3 Functions (Complete Reference)

#### 5.3.1 String Functions
```sql
CONCAT('a', 'b', 'c')              -- 'abc'
CONCAT_WS('-', 'a', 'b', 'c')      -- 'a-b-c' (with separator)
LENGTH('hello')                     -- 5 (bytes)
CHAR_LENGTH('hello')                -- 5 (characters, differs for multibyte)
UPPER('hello')                      -- 'HELLO'
LOWER('HELLO')                      -- 'hello'
TRIM('  hello  ')                   -- 'hello'
LTRIM('  hello')                    -- 'hello'
RTRIM('hello  ')                    -- 'hello'
SUBSTRING('hello', 2, 3)            -- 'ell' (1-indexed)
SUBSTR('hello', -3)                 -- 'llo' (from end)
LEFT('hello', 3)                    -- 'hel'
RIGHT('hello', 3)                   -- 'llo'
INSTR('hello world', 'world')       -- 7 (position)
LOCATE('world', 'hello world')      -- 7
REPLACE('hello world', 'world', 'MySQL')  -- 'hello MySQL'
REVERSE('hello')                    -- 'olleh'
REPEAT('ab', 3)                     -- 'ababab'
LPAD('42', 5, '0')                  -- '00042'
RPAD('hello', 8, '.')               -- 'hello...'
SPACE(3)                            -- '   '
FORMAT(1234567.891, 2)              -- '1,234,567.89'
HEX('A')                            -- '41'
UNHEX('41')                         -- 'A'
MD5('password')                     -- 32-char hex hash
SHA2('password', 256)               -- SHA-256 hash
UUID()                              -- 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
```

#### 5.3.2 Numeric Functions
```sql
ABS(-5)                -- 5
CEIL(4.1)              -- 5
FLOOR(4.9)             -- 4
ROUND(4.567, 2)        -- 4.57
TRUNCATE(4.567, 2)     -- 4.56 (no rounding)
MOD(10, 3)             -- 1 (same as 10 % 3)
POWER(2, 10)           -- 1024
SQRT(16)               -- 4
LOG(100)               -- 4.60... (natural log)
LOG10(100)             -- 2
LOG2(8)                -- 3
EXP(1)                 -- 2.718...
PI()                   -- 3.14159...
RAND()                 -- random float 0 to 1
RAND(42)               -- seeded random (deterministic)
SIGN(-5)               -- -1 (or 0 or 1)
GREATEST(1, 5, 3)      -- 5
LEAST(1, 5, 3)         -- 1
```

#### 5.3.3 Date & Time Functions
```sql
NOW()                              -- current datetime (DATETIME)
SYSDATE()                          -- current datetime (evaluated at call time)
CURRENT_TIMESTAMP()                -- same as NOW()
CURDATE() / CURRENT_DATE()         -- current date
CURTIME() / CURRENT_TIME()         -- current time
UTC_TIMESTAMP()                    -- UTC datetime

DATE(datetime_col)                 -- extract date part
TIME(datetime_col)                 -- extract time part
YEAR(date_col)                     -- extract year
MONTH(date_col)                    -- 1-12
DAY(date_col) / DAYOFMONTH()       -- 1-31
HOUR(time_col)                     -- 0-23
MINUTE(time_col)                   -- 0-59
SECOND(time_col)                   -- 0-59
DAYOFWEEK(date)                    -- 1=Sunday, 7=Saturday
DAYOFYEAR(date)                    -- 1-366
WEEK(date)                         -- week number
QUARTER(date)                      -- 1-4
LAST_DAY(date)                     -- last day of the month
MONTHNAME(date)                    -- 'January', 'February'...
DAYNAME(date)                      -- 'Monday', 'Tuesday'...

DATE_ADD(date, INTERVAL 7 DAY)     -- add 7 days
DATE_SUB(date, INTERVAL 1 MONTH)   -- subtract 1 month
-- Intervals: SECOND, MINUTE, HOUR, DAY, WEEK, MONTH, QUARTER, YEAR
-- Also: HOUR_MINUTE, DAY_HOUR, YEAR_MONTH, DAY_SECOND

DATEDIFF('2025-01-01', '2024-01-01')  -- 366 (date1 - date2 in days)
TIMESTAMPDIFF(MONTH, '2024-01-01', '2025-01-01')  -- 12

DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i:%s')  -- '2025-01-15 14:30:00'
DATE_FORMAT(NOW(), '%d/%m/%Y')           -- '15/01/2025'
STR_TO_DATE('15/01/2025', '%d/%m/%Y')    -- '2025-01-15' (parse string to date)

FROM_UNIXTIME(1705324200)              -- Unix timestamp → DATETIME
UNIX_TIMESTAMP(datetime_col)           -- DATETIME → Unix timestamp
UNIX_TIMESTAMP()                       -- current Unix timestamp
```

#### 5.3.4 Conditional Functions
```sql
-- CASE expression
CASE status
    WHEN 'active'   THEN 'Active User'
    WHEN 'inactive' THEN 'Inactive User'
    ELSE 'Unknown'
END

-- Searched CASE
CASE
    WHEN age < 18  THEN 'Minor'
    WHEN age < 65  THEN 'Adult'
    ELSE 'Senior'
END

-- IF
IF(age >= 18, 'Adult', 'Minor')

-- IFNULL — return alternative if first arg is NULL
IFNULL(deleted_at, 'Not deleted')

-- NULLIF — return NULL if two values are equal
NULLIF(score, 0)  -- returns NULL if score = 0

-- COALESCE — first non-NULL value
COALESCE(nickname, first_name, 'Anonymous')
```

#### 5.3.5 Type Conversion Functions
```sql
CAST(price AS DECIMAL(10,2))
CAST(id AS CHAR)
CAST('2025-01-15' AS DATE)
CONVERT(name USING utf8mb4)
CONVERT(price, UNSIGNED INT)
```

---

### 5.4 WHERE with Functions (Performance Note)

**Anti-pattern — breaks index usage:**
```sql
-- BAD: wrapping an indexed column in a function prevents index use
WHERE YEAR(created_at) = 2024
WHERE UPPER(username) = 'JOHN'
WHERE DATE(created_at) = '2024-01-15'
```

**Fix — use range conditions instead:**
```sql
-- GOOD: range condition uses the index
WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31 23:59:59'
WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'

-- GOOD: functional index (MySQL 8.0+)
ALTER TABLE users ADD INDEX idx_users_lower_username ((LOWER(username)));
WHERE LOWER(username) = 'john'

-- GOOD: generated column + index
ALTER TABLE users
    ADD COLUMN username_lower VARCHAR(50) GENERATED ALWAYS AS (LOWER(username)) STORED,
    ADD INDEX idx_username_lower (username_lower);
```

---

## Phase 6 — Joins

> Joins are the heart of relational databases. Master every type, every edge case.

---

### 6.1 INNER JOIN

Returns rows where condition matches in **both** tables.

```sql
SELECT u.id, u.username, o.id AS order_id, o.total
FROM users u
INNER JOIN orders o ON o.user_id = u.id;

-- Multiple joins
SELECT
    u.username,
    o.id AS order_id,
    p.name AS product_name,
    oi.quantity
FROM users u
JOIN orders o         ON o.user_id   = u.id
JOIN order_items oi   ON oi.order_id = o.id
JOIN products p       ON p.id        = oi.product_id
WHERE u.id = 42;
```

---

### 6.2 LEFT JOIN (LEFT OUTER JOIN)

Returns **all rows from left table**, matching rows from right (NULL if no match).

```sql
-- Find users with no orders
SELECT u.id, u.username, o.id AS order_id
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;

-- All users with their latest order (or NULL)
SELECT u.username, MAX(o.created_at) AS last_order
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id, u.username;
```

---

### 6.3 RIGHT JOIN

Returns all rows from right table, matching from left. Rarely used — rewrite as LEFT JOIN by swapping tables.

---

### 6.4 FULL OUTER JOIN

MySQL doesn't have FULL OUTER JOIN. Simulate with UNION:

```sql
SELECT u.id, u.username, o.id AS order_id
FROM users u
LEFT JOIN orders o ON o.user_id = u.id

UNION

SELECT u.id, u.username, o.id AS order_id
FROM users u
RIGHT JOIN orders o ON o.user_id = u.id
WHERE u.id IS NULL;
```

---

### 6.5 CROSS JOIN

Cartesian product — every row in A × every row in B.

```sql
-- Generate all possible pairs (use carefully — M×N rows)
SELECT a.name AS size, b.name AS color
FROM sizes a
CROSS JOIN colors b;

-- Implicit CROSS JOIN (comma syntax)
SELECT * FROM a, b;  -- same as CROSS JOIN
```

---

### 6.6 SELF JOIN

Table joined to itself.

```sql
-- Organizational hierarchy: find manager for each employee
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;

-- Find users who share the same email domain
SELECT a.username, b.username, SUBSTRING_INDEX(a.email, '@', -1) AS domain
FROM users a
JOIN users b ON SUBSTRING_INDEX(a.email, '@', -1) = SUBSTRING_INDEX(b.email, '@', -1)
WHERE a.id < b.id;  -- avoid duplicates
```

---

### 6.7 Join Performance

- Index the join columns — always
- Join on the same data type (implicit cast kills index usage)
- The driving table (smaller result set after WHERE) should be first
- `STRAIGHT_JOIN` — force MySQL to use tables in specified order
- `USE INDEX`, `FORCE INDEX` — hint optimizer
- `EXPLAIN` shows join type: `system`, `const`, `eq_ref`, `ref`, `range`, `index`, `ALL`
  - `ALL` = full table scan = almost always a problem

---

### 6.8 USING Clause

```sql
-- Shorthand when column names are identical
SELECT u.username, o.total
FROM users u
JOIN orders o USING (user_id);
-- equivalent to: ON u.user_id = o.user_id AND same column name in both
```

---

### 6.9 NATURAL JOIN

Joins on all columns with the same name — avoid in production (fragile, implicit).

---

## Phase 7 — Subqueries & CTEs

---

### 7.1 Scalar Subquery

Returns exactly one value.

```sql
SELECT
    u.username,
    (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.id) AS order_count
FROM users u;
```

---

### 7.2 Row Subquery

Returns one row.

```sql
SELECT * FROM users
WHERE (first_name, last_name) = (SELECT first_name, last_name FROM vip_users WHERE id = 1);
```

---

### 7.3 Table Subquery (Derived Table)

Returns a result set, used as a table.

```sql
SELECT user_id, order_count
FROM (
    SELECT user_id, COUNT(*) AS order_count
    FROM orders
    GROUP BY user_id
) AS order_summary
WHERE order_count > 5;
```

---

### 7.4 EXISTS / NOT EXISTS

```sql
-- Users who have at least one order
SELECT u.* FROM users u
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);

-- Users with no orders
SELECT u.* FROM users u
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);

-- EXISTS vs IN: EXISTS stops at first match, IN materializes full set
-- Use EXISTS for large subquery result sets
```

---

### 7.5 ALL / ANY / SOME

```sql
-- More expensive than all other products in category 1
SELECT * FROM products
WHERE price > ALL (
    SELECT price FROM products WHERE category_id = 1
);

-- Cheaper than at least one product in category 1
SELECT * FROM products
WHERE price < ANY (
    SELECT price FROM products WHERE category_id = 1
);
-- SOME is synonym for ANY
```

---

### 7.6 Common Table Expressions (CTEs)

CTEs are named temporary result sets. MySQL 8.0+.

#### 7.6.1 Non-Recursive CTE

```sql
WITH
    active_users AS (
        SELECT id, username, email
        FROM users
        WHERE status = 'active' AND deleted_at IS NULL
    ),
    recent_orders AS (
        SELECT user_id, COUNT(*) AS cnt, SUM(total) AS total_spent
        FROM orders
        WHERE created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
        GROUP BY user_id
    )
SELECT
    u.username,
    COALESCE(r.cnt, 0) AS recent_orders,
    COALESCE(r.total_spent, 0) AS total_spent
FROM active_users u
LEFT JOIN recent_orders r ON r.user_id = u.id
ORDER BY total_spent DESC;
```

#### 7.6.2 Recursive CTE

```sql
-- Traverse hierarchical data (org chart, category tree)
WITH RECURSIVE category_tree AS (
    -- Base case: root categories
    SELECT id, name, parent_id, 0 AS depth, CAST(name AS CHAR(500)) AS path
    FROM categories
    WHERE parent_id IS NULL

    UNION ALL

    -- Recursive case: children
    SELECT c.id, c.name, c.parent_id, ct.depth + 1, CONCAT(ct.path, ' > ', c.name)
    FROM categories c
    JOIN category_tree ct ON ct.id = c.parent_id
)
SELECT id, name, depth, path
FROM category_tree
ORDER BY path;

-- Generate a sequence of numbers
WITH RECURSIVE seq AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM seq WHERE n < 100
)
SELECT n FROM seq;

-- Safety: SET max_sp_recursion_depth (default 1000)
```

---

### 7.7 Lateral Joins (MySQL 8.0.14+)

```sql
-- LATERAL: subquery references column from preceding table in FROM
SELECT u.username, latest.order_date, latest.total
FROM users u
JOIN LATERAL (
    SELECT created_at AS order_date, total
    FROM orders o
    WHERE o.user_id = u.id
    ORDER BY created_at DESC
    LIMIT 1
) AS latest ON TRUE;
```

---

## Phase 8 — Aggregations, Grouping & Window Functions

---

### 8.1 Aggregate Functions

```sql
COUNT(*)             -- count all rows
COUNT(col)           -- count non-NULL values
COUNT(DISTINCT col)  -- count distinct non-NULL values
SUM(col)             -- sum (ignores NULL)
AVG(col)             -- average (ignores NULL)
MIN(col)             -- minimum
MAX(col)             -- maximum
GROUP_CONCAT(col)                          -- concatenate group values
GROUP_CONCAT(col ORDER BY col SEPARATOR '|')  -- ordered, custom separator
BIT_AND(col), BIT_OR(col), BIT_XOR(col)  -- bitwise aggregates
STD(col), STDDEV(col)                     -- standard deviation
VARIANCE(col)                             -- variance
JSON_ARRAYAGG(col)                        -- aggregate to JSON array (MySQL 5.7.22+)
JSON_OBJECTAGG(key, value)               -- aggregate to JSON object
```

---

### 8.2 GROUP BY

```sql
-- Basic grouping
SELECT status, COUNT(*) AS count
FROM users
GROUP BY status;

-- Multiple grouping columns
SELECT country, status, COUNT(*) AS count
FROM users
GROUP BY country, status
ORDER BY country, count DESC;

-- HAVING — filter after aggregation (unlike WHERE which filters before)
SELECT user_id, COUNT(*) AS order_count, SUM(total) AS total_spent
FROM orders
GROUP BY user_id
HAVING order_count > 5 AND total_spent > 10000;

-- GROUP BY with ROLLUP — adds subtotal/total rows
SELECT country, status, COUNT(*) AS count
FROM users
GROUP BY country, status WITH ROLLUP;
-- Adds: count per country, then grand total (NULL in grouping cols)

-- GROUPING() function — detect ROLLUP null vs real null
SELECT
    GROUPING(country) AS is_country_total,
    country,
    COUNT(*) AS count
FROM users
GROUP BY country WITH ROLLUP;
```

---

### 8.3 Window Functions (MySQL 8.0+)

> Window functions compute across a set of rows related to the current row — without collapsing rows like GROUP BY does.

```sql
function_name() OVER (
    [PARTITION BY col1, col2]    -- divide into groups
    [ORDER BY col3 ASC/DESC]     -- order within group
    [ROWS/RANGE frame_spec]      -- define the window frame
)
```

#### 8.3.1 Ranking Functions

```sql
-- ROW_NUMBER: unique sequential number within partition
SELECT
    id,
    user_id,
    total,
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS row_num
FROM orders;

-- RANK: same rank for ties, gaps after ties (1,1,3)
SELECT
    name,
    score,
    RANK() OVER (ORDER BY score DESC) AS rank
FROM scores;

-- DENSE_RANK: same rank for ties, no gaps (1,1,2)
SELECT
    name,
    score,
    DENSE_RANK() OVER (ORDER BY score DESC) AS rank
FROM scores;

-- NTILE: divide into N buckets
SELECT
    name,
    score,
    NTILE(4) OVER (ORDER BY score) AS quartile
FROM scores;

-- PERCENT_RANK: relative rank (0 to 1)
SELECT
    name,
    PERCENT_RANK() OVER (ORDER BY score) AS pct_rank
FROM scores;

-- CUME_DIST: cumulative distribution
SELECT
    name,
    CUME_DIST() OVER (ORDER BY score) AS cumulative
FROM scores;
```

#### 8.3.2 Value Functions

```sql
-- LAG: access previous row's value
SELECT
    order_date,
    revenue,
    LAG(revenue, 1, 0) OVER (ORDER BY order_date) AS prev_revenue,
    revenue - LAG(revenue, 1, 0) OVER (ORDER BY order_date) AS change
FROM daily_revenue;

-- LEAD: access next row's value
SELECT
    order_date,
    revenue,
    LEAD(revenue, 1) OVER (ORDER BY order_date) AS next_revenue
FROM daily_revenue;

-- FIRST_VALUE: first value in window
SELECT
    user_id,
    order_date,
    total,
    FIRST_VALUE(total) OVER (PARTITION BY user_id ORDER BY order_date) AS first_order_total
FROM orders;

-- LAST_VALUE: last value in window (need frame spec)
SELECT
    user_id,
    total,
    LAST_VALUE(total) OVER (
        PARTITION BY user_id
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS last_order_total
FROM orders;

-- NTH_VALUE
SELECT
    user_id,
    NTH_VALUE(total, 2) OVER (PARTITION BY user_id ORDER BY order_date) AS second_order
FROM orders;
```

#### 8.3.3 Aggregate Window Functions

```sql
-- Running total
SELECT
    order_date,
    total,
    SUM(total) OVER (ORDER BY order_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM orders;

-- Moving average (last 7 days)
SELECT
    order_date,
    total,
    AVG(total) OVER (ORDER BY order_date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS moving_avg_7
FROM daily_totals;

-- Partition-level count without collapsing
SELECT
    id,
    user_id,
    total,
    COUNT(*) OVER (PARTITION BY user_id) AS user_total_orders
FROM orders;
```

#### 8.3.4 Window Frame Specification

```sql
ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW    -- from start to current
ROWS BETWEEN 2 PRECEDING AND CURRENT ROW            -- 2 rows before + current
ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING    -- current to end
ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING            -- sliding window of 3
ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING  -- entire partition

-- RANGE vs ROWS:
-- ROWS: physical rows
-- RANGE: rows with same ORDER BY value as current (logical grouping)
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

---

## Phase 9 — Indexes

> Indexes are the single most impactful thing you can understand for MySQL performance. This phase is the most important one.

---

### 9.1 What is an Index?

- A separate data structure that allows MySQL to find rows without scanning the whole table
- Trade-off: faster reads, slower writes (index must be maintained on every INSERT/UPDATE/DELETE)
- Without index: **full table scan** = O(n)
- With index: **B-tree lookup** = O(log n)

---

### 9.2 B-Tree Index (InnoDB Default)

#### 9.2.1 Structure
- **B+ Tree** (a variant of B-tree):
  - Internal nodes: keys only, no data
  - Leaf nodes: keys + data (or row pointer)
  - Leaf nodes linked in sorted order (for range scans)
- Tree height is typically 2-4 levels for millions of rows
- Each page is 16KB (InnoDB default)
- Each level read = one disk I/O (or buffer pool hit)

#### 9.2.2 Clustered Index (Primary Key Index)
- InnoDB stores table data **in the B-tree itself**
- The primary key IS the clustered index
- Leaf nodes contain the full row data
- Only one clustered index per table
- If no PK defined: first UNIQUE NOT NULL column becomes clustered index; else hidden 6-byte rowid
- Row access via PK = 1 B-tree traversal
- Always choose a short, monotonically increasing PK (`BIGINT AUTO_INCREMENT`) — avoids page splits

#### 9.2.3 Secondary Index
- Separate B-tree from clustered index
- Leaf nodes contain: indexed columns + **primary key value** (not row data)
- To read full row: secondary index lookup → get PK → clustered index lookup
- This extra step is called **double lookup** or **bookmark lookup**
- Covering index eliminates this (see 9.5)

---

### 9.3 Index Types

#### 9.3.1 Single Column Index
```sql
CREATE INDEX idx_users_email ON users (email);
ALTER TABLE users ADD INDEX idx_users_email (email);
```

#### 9.3.2 Composite Index (Multi-Column)
```sql
CREATE INDEX idx_orders_user_status ON orders (user_id, status);
```
- Leftmost prefix rule: index on `(A, B, C)` can be used for:
  - `WHERE A = x`
  - `WHERE A = x AND B = y`
  - `WHERE A = x AND B = y AND C = z`
  - `WHERE A = x AND B BETWEEN 1 AND 10` (range on last used column)
  - `ORDER BY A, B` (with appropriate WHERE on A or B)
- Cannot use index for: `WHERE B = y` (no A), `WHERE C = z`

#### 9.3.3 Unique Index
```sql
CREATE UNIQUE INDEX uq_users_email ON users (email);
ALTER TABLE users ADD UNIQUE KEY uq_users_email (email);
```
- Enforces uniqueness at DB level
- Also improves query performance (optimizer knows at most one match)

#### 9.3.4 FULLTEXT Index
```sql
ALTER TABLE articles ADD FULLTEXT INDEX ft_articles_content (title, body);
SELECT * FROM articles
WHERE MATCH(title, body) AGAINST('mysql performance' IN BOOLEAN MODE);
-- IN NATURAL LANGUAGE MODE (default)
-- IN BOOLEAN MODE: +required -excluded "exact phrase" wildcard*
-- WITH QUERY EXPANSION: expands to related terms
```
- For text search across large text columns
- Relevance scoring with `MATCH()...AGAINST()` returns a float score
- InnoDB FULLTEXT indexes maintained as a shadow index with deletions merged periodically

#### 9.3.5 SPATIAL Index
```sql
ALTER TABLE locations ADD SPATIAL INDEX idx_locations_point (coordinates);
```
- R-tree structure for spatial queries
- Used with `ST_*` functions

#### 9.3.6 Prefix Index
```sql
-- Index only first N characters
ALTER TABLE users ADD INDEX idx_users_email_prefix (email(20));
```
- Reduces index size for long strings
- Cannot be used as covering index
- Choose prefix length: `SELECT COUNT(DISTINCT LEFT(email, 20)) / COUNT(*) FROM users;` (selectivity)

#### 9.3.7 Functional Index (MySQL 8.0+)
```sql
ALTER TABLE users ADD INDEX idx_lower_email ((LOWER(email)));
-- Now this uses the index:
WHERE LOWER(email) = 'john@example.com'
```

#### 9.3.8 Invisible Index (MySQL 8.0+)
```sql
ALTER TABLE users ALTER INDEX idx_users_email INVISIBLE;
-- Optimizer ignores it, but it's still maintained
-- Use to test impact of dropping an index without actually dropping
ALTER TABLE users ALTER INDEX idx_users_email VISIBLE;
```

#### 9.3.9 Descending Index (MySQL 8.0+)
```sql
CREATE INDEX idx_orders_date_desc ON orders (created_at DESC);
-- Useful for ORDER BY ... DESC queries
-- Composite: CREATE INDEX idx ON t (a ASC, b DESC)
```

---

### 9.4 Index Design Rules (Engineer Level)

#### 9.4.1 Selectivity
- Selectivity = `COUNT(DISTINCT col) / COUNT(*)`
- 1.0 = perfectly selective (UUID, PK) — best for indexes
- 0.0 = no selectivity (boolean column) — index useless
- Index on `status` (3 values in 1M rows) = low selectivity = often ignored by optimizer
- Rule: index is useful when selectivity > 0.1 approximately

#### 9.4.2 Cardinality
- `SHOW INDEX FROM users;` shows Cardinality — estimated distinct values
- Higher cardinality = better index candidate

#### 9.4.3 Index Design for a Query
```sql
-- Query: SELECT * FROM orders WHERE user_id = ? AND status = 'pending' ORDER BY created_at DESC LIMIT 10;

-- Option A: (user_id, status, created_at)
-- Option B: (user_id, created_at)

-- Analysis:
-- If status is low-selectivity (only 2-3 values): Option B may be better
-- Index covers: WHERE user_id (equality) + ORDER BY created_at (sorted)
-- Option A: equality on user_id, equality on status, then sorted on created_at
-- Rule: equality columns first, then range/ORDER BY columns last
```

#### 9.4.4 The Three-Star Index System
- **Star 1:** All WHERE equality columns are in the index
- **Star 2:** ORDER BY columns are in the index (in same direction)
- **Star 3:** All SELECT columns are in the index (covering index)
- Three-star index = ideal index for a query

#### 9.4.5 Index Merging (Avoid Relying On It)
- MySQL can merge results of multiple indexes for one query
- `index_merge` in EXPLAIN
- Usually means you need a composite index instead

---

### 9.5 Covering Index

A covering index contains all columns the query needs — no clustered index lookup required.

```sql
-- Query: SELECT id, username FROM users WHERE status = 'active';
-- Covering index: (status, id, username) or (status, username) — includes all SELECTed columns
-- EXPLAIN shows: "Using index" (no table lookup needed)

-- Example
CREATE INDEX idx_users_status_covering ON users (status, username, id);

-- Now this is fully covered:
SELECT id, username FROM users WHERE status = 'active';
```

---

### 9.6 Index Misses (When Index is Not Used)

```sql
-- 1. Function on indexed column
WHERE YEAR(created_at) = 2024        -- ❌ Use: WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'

-- 2. Implicit type conversion
WHERE user_id = '42'                  -- ❌ if user_id is INT; string vs int comparison
WHERE phone = 0                       -- ❌ if phone is VARCHAR

-- 3. LIKE with leading wildcard
WHERE username LIKE '%john%'          -- ❌ full scan; use FULLTEXT instead

-- 4. OR conditions (index merge may help but unreliable)
WHERE status = 'active' OR country = 'IN'  -- use UNION instead

-- 5. NOT conditions
WHERE status != 'banned'             -- ❌ generally can't use index (low selectivity)

-- 6. Not leftmost prefix
WHERE status = 'active'              -- ❌ if index is (user_id, status)

-- 7. Range on non-last column stops using index for subsequent columns
WHERE user_id BETWEEN 1 AND 100 AND status = 'active'
-- Only user_id range is indexed; status not used in index scan
```

---

### 9.7 Managing Indexes

```sql
SHOW INDEX FROM users;             -- list all indexes
SHOW CREATE TABLE users;           -- see index definitions

-- Find unused indexes (performance_schema)
SELECT object_schema, object_name, index_name
FROM performance_schema.table_io_waits_summary_by_index_usage
WHERE index_name IS NOT NULL
  AND count_star = 0
  AND object_schema NOT IN ('mysql', 'performance_schema');

-- Duplicate indexes
SELECT * FROM sys.schema_redundant_indexes;
```

---

## Phase 10 — Constraints & Data Integrity

---

### 10.1 PRIMARY KEY

```sql
PRIMARY KEY (id)                          -- single column
PRIMARY KEY (user_id, role_id)            -- composite PK (junction table)
```
- NOT NULL + UNIQUE enforced automatically
- One per table
- Becomes the clustered index (InnoDB)

---

### 10.2 FOREIGN KEY

```sql
CONSTRAINT fk_orders_user
    FOREIGN KEY (user_id)
    REFERENCES users (id)
    ON DELETE CASCADE
    ON UPDATE CASCADE
```

Referential actions:
- `RESTRICT` — prevent delete/update if referenced (default)
- `CASCADE` — propagate delete/update to child rows
- `SET NULL` — set FK column to NULL in child
- `SET DEFAULT` — set FK to default value (rarely supported)
- `NO ACTION` — same as RESTRICT in MySQL (checked at statement end)

Foreign key tips:
- Always index FK columns (MySQL doesn't do this automatically — though it will for FK if no index exists)
- FK checking can be disabled: `SET foreign_key_checks = 0;` (use carefully for bulk loads)
- `SHOW ENGINE INNODB STATUS` — shows current FK violations
- FK columns must be same data type as referenced column

---

### 10.3 UNIQUE

```sql
UNIQUE KEY uq_users_email (email)
UNIQUE KEY uq_users_username (username)
UNIQUE KEY uq_team_member (team_id, user_id)  -- composite unique
```
- NULL values are not considered equal — multiple NULLs allowed in UNIQUE column

---

### 10.4 NOT NULL

```sql
username VARCHAR(50) NOT NULL
```
- Rejects NULL on INSERT/UPDATE
- Columns with NOT NULL are more efficiently stored (no null bitmap overhead)
- Rule: default to NOT NULL; use NULL only when "unknown" or "optional" is semantically meaningful

---

### 10.5 DEFAULT

```sql
status     VARCHAR(20)  NOT NULL DEFAULT 'pending'
created_at DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP
score      INT          NOT NULL DEFAULT 0
is_active  TINYINT(1)   NOT NULL DEFAULT 1
```

---

### 10.6 CHECK Constraints (MySQL 8.0.16+)

```sql
age    INT          CHECK (age >= 0 AND age <= 150)
score  DECIMAL(5,2) CHECK (score BETWEEN 0 AND 100)
email  VARCHAR(255) CHECK (email LIKE '%@%.%')

-- Inline vs named constraint
CONSTRAINT chk_positive_price CHECK (price > 0)
```
- Pre-8.0.16: CHECK was parsed but NOT enforced — use trigger instead

---

### 10.7 Generated Columns

```sql
-- Stored (computed and stored physically)
full_name VARCHAR(200) GENERATED ALWAYS AS (CONCAT(first_name, ' ', last_name)) STORED

-- Virtual (computed on read, no storage)
full_name VARCHAR(200) GENERATED ALWAYS AS (CONCAT(first_name, ' ', last_name)) VIRTUAL

-- Can be indexed (only STORED can have a regular index; VIRTUAL can have functional index)
ALTER TABLE users ADD INDEX idx_full_name (full_name);

-- Practical: extract JSON field for indexing
ALTER TABLE events
    ADD COLUMN event_type VARCHAR(50) GENERATED ALWAYS AS (metadata->>'$.type') STORED,
    ADD INDEX idx_event_type (event_type);
```

---

## Phase 11 — Views, Stored Procedures, Functions & Triggers

---

### 11.1 Views

```sql
-- Create view
CREATE VIEW active_users AS
    SELECT id, username, email, created_at
    FROM users
    WHERE status = 'active' AND deleted_at IS NULL;

-- Use like a table
SELECT * FROM active_users WHERE username LIKE 'j%';

-- Update view data (only if updatable)
UPDATE active_users SET email = 'new@example.com' WHERE id = 42;

-- View is NOT updatable if: DISTINCT, GROUP BY, aggregate, subquery in SELECT, UNION

-- Replace view
CREATE OR REPLACE VIEW active_users AS ...;

-- Show view definition
SHOW CREATE VIEW active_users;

-- Drop view
DROP VIEW IF EXISTS active_users;

-- WITH CHECK OPTION — prevent updates that make row invisible from view
CREATE VIEW pending_orders AS
    SELECT * FROM orders WHERE status = 'pending'
WITH CHECK OPTION;
```

---

### 11.2 Stored Procedures

```sql
DELIMITER $$

CREATE PROCEDURE get_user_orders(
    IN  p_user_id    BIGINT,
    IN  p_limit      INT,
    OUT p_total      BIGINT
)
BEGIN
    -- Variables
    DECLARE v_count INT DEFAULT 0;

    -- Error handling
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    -- Main logic
    SELECT COUNT(*) INTO p_total
    FROM orders
    WHERE user_id = p_user_id;

    SELECT id, total, status, created_at
    FROM orders
    WHERE user_id = p_user_id
    ORDER BY created_at DESC
    LIMIT p_limit;
END$$

DELIMITER ;

-- Call procedure
CALL get_user_orders(42, 10, @total);
SELECT @total;

-- Drop procedure
DROP PROCEDURE IF EXISTS get_user_orders;
SHOW PROCEDURE STATUS LIKE 'get_%';
SHOW CREATE PROCEDURE get_user_orders;
```

#### Stored Procedure Control Flow

```sql
-- IF/ELSEIF/ELSE
IF condition THEN
    statements;
ELSEIF condition THEN
    statements;
ELSE
    statements;
END IF;

-- CASE
CASE variable
    WHEN value1 THEN statements;
    WHEN value2 THEN statements;
    ELSE statements;
END CASE;

-- LOOP
label: LOOP
    IF condition THEN LEAVE label; END IF;
    statements;
END LOOP;

-- WHILE
WHILE condition DO
    statements;
END WHILE;

-- REPEAT (do-while equivalent)
REPEAT
    statements;
UNTIL condition END REPEAT;

-- Cursor (iterate over result set)
DECLARE cur CURSOR FOR SELECT id FROM users WHERE status = 'active';
DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
OPEN cur;
read_loop: LOOP
    FETCH cur INTO v_id;
    IF done THEN LEAVE read_loop; END IF;
    -- process v_id
END LOOP;
CLOSE cur;
```

---

### 11.3 Stored Functions

```sql
DELIMITER $$

CREATE FUNCTION calculate_discount(
    p_price    DECIMAL(10,2),
    p_percent  INT
)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN p_price * (1 - p_percent / 100);
END$$

DELIMITER ;

-- Use in query
SELECT name, price, calculate_discount(price, 10) AS discounted_price FROM products;
```

- `DETERMINISTIC` — same input always gives same output (important for replication)
- `NOT DETERMINISTIC` — can return different results (uses RAND, NOW, etc.)
- `READS SQL DATA` / `MODIFIES SQL DATA` / `NO SQL` / `CONTAINS SQL`

---

### 11.4 Triggers

```sql
-- Trigger fires BEFORE or AFTER INSERT/UPDATE/DELETE
DELIMITER $$

CREATE TRIGGER trg_users_after_insert
AFTER INSERT ON users
FOR EACH ROW
BEGIN
    INSERT INTO audit_log (table_name, action, record_id, timestamp)
    VALUES ('users', 'INSERT', NEW.id, NOW());
END$$

CREATE TRIGGER trg_orders_before_update
BEFORE UPDATE ON orders
FOR EACH ROW
BEGIN
    IF NEW.total < 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Order total cannot be negative';
    END IF;
    SET NEW.updated_at = NOW();
END$$

DELIMITER ;

-- NEW vs OLD:
-- INSERT: only NEW available
-- DELETE: only OLD available
-- UPDATE: both NEW (after) and OLD (before)

-- List triggers
SHOW TRIGGERS FROM mydb;
SHOW TRIGGERS LIKE 'users%';
SHOW CREATE TRIGGER trg_users_after_insert;
DROP TRIGGER IF EXISTS trg_users_after_insert;

-- Trigger order: PRECEDES / FOLLOWS (multiple triggers same event/timing)
CREATE TRIGGER trg_after_insert_2 AFTER INSERT ON users
FOR EACH ROW FOLLOWS trg_after_insert_1 BEGIN ... END;
```

---

### 11.5 Events (Scheduled Jobs)

```sql
-- Enable event scheduler
SET GLOBAL event_scheduler = ON;

DELIMITER $$

-- Run once
CREATE EVENT evt_one_time_cleanup
ON SCHEDULE AT '2025-12-31 23:59:59'
DO BEGIN
    DELETE FROM temp_data WHERE created_at < DATE_SUB(NOW(), INTERVAL 90 DAY);
END$$

-- Recurring
CREATE EVENT evt_daily_report
ON SCHEDULE EVERY 1 DAY
STARTS '2025-01-01 02:00:00'
DO BEGIN
    CALL generate_daily_report();
END$$

DELIMITER ;

SHOW EVENTS;
ALTER EVENT evt_daily_report DISABLE;
DROP EVENT IF EXISTS evt_daily_report;
```

---

## Phase 12 — Transactions & Concurrency

---

### 12.1 ACID Properties

| Property | Meaning | InnoDB Mechanism |
|---|---|---|
| **Atomicity** | All or nothing — whole transaction succeeds or none of it does | Undo logs |
| **Consistency** | DB moves from one valid state to another | Constraints, triggers, undo logs |
| **Isolation** | Concurrent transactions don't interfere | Locks, MVCC |
| **Durability** | Committed data survives crash | Redo logs (WAL), doublewrite buffer |

---

### 12.2 Transactions

```sql
-- Explicit transaction
START TRANSACTION;
    UPDATE accounts SET balance = balance - 500 WHERE id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE id = 2;
    -- Check business rules
    IF (SELECT balance FROM accounts WHERE id = 1) < 0 THEN
        ROLLBACK;
    ELSE
        COMMIT;
    END IF;

-- Shorthand: BEGIN; (same as START TRANSACTION)

-- SAVEPOINT — partial rollback
START TRANSACTION;
    INSERT INTO orders (user_id, total) VALUES (42, 100.00);
    SAVEPOINT after_order;
    INSERT INTO order_items (order_id, product_id) VALUES (LAST_INSERT_ID(), 99);  -- might fail
    -- On error:
    ROLLBACK TO SAVEPOINT after_order;
    -- Continue without the item
COMMIT;

-- Autocommit (default ON in MySQL)
SET autocommit = 0;  -- requires explicit COMMIT
SET autocommit = 1;  -- each statement auto-committed

-- Check autocommit
SELECT @@autocommit;
```

---

### 12.3 Isolation Levels

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
-- Options: READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE
```

| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| `READ UNCOMMITTED` | ✅ possible | ✅ possible | ✅ possible |
| `READ COMMITTED` | ❌ prevented | ✅ possible | ✅ possible |
| `REPEATABLE READ` | ❌ prevented | ❌ prevented | ✅ possible* |
| `SERIALIZABLE` | ❌ prevented | ❌ prevented | ❌ prevented |

*InnoDB REPEATABLE READ prevents phantom reads via MVCC + gap locks (de facto SERIALIZABLE in most cases)

- **Default: REPEATABLE READ** in MySQL InnoDB
- **Dirty read:** reading uncommitted changes from another transaction
- **Non-repeatable read:** same query returns different rows within same transaction (row was updated)
- **Phantom read:** same query returns different row count within same transaction (row was inserted/deleted)

---

### 12.4 MVCC (Multi-Version Concurrency Control)

- InnoDB maintains **multiple versions** of each row
- Each row has hidden columns: `DB_TRX_ID` (transaction ID that last modified), `DB_ROLL_PTR` (pointer to undo log)
- Every transaction has a **read view** (snapshot) taken at transaction start (REPEATABLE READ) or statement start (READ COMMITTED)
- Read view defines which row versions are visible
- Readers don't block writers; writers don't block readers
- Undo log — old row versions stored here, used for both MVCC reads and rollbacks
- Undo log purge — background thread removes old versions when no transaction needs them

---

### 12.5 Locking

#### 12.5.1 Lock Types

**Table-Level Locks:**
- `READ LOCK` (shared) — other sessions can read, not write
- `WRITE LOCK` (exclusive) — no other sessions can read or write
- `LOCK TABLES users READ; ... UNLOCK TABLES;`
- Avoid table locks in InnoDB — row locks are almost always better

**Row-Level Locks (InnoDB):**
- `LOCK IN SHARE MODE` / `FOR SHARE` — shared lock, others can read
- `FOR UPDATE` — exclusive lock, others can't read or write

```sql
-- Lock rows for update
SELECT * FROM products WHERE id IN (1,2,3) FOR UPDATE;

-- Lock with NOWAIT (fail immediately if locked)
SELECT * FROM products WHERE id = 1 FOR UPDATE NOWAIT;

-- Lock with SKIP LOCKED (skip locked rows)
SELECT * FROM products WHERE status = 'pending' LIMIT 10 FOR UPDATE SKIP LOCKED;
-- Useful for job queue pattern: multiple workers processing queue without conflicts
```

#### 12.5.2 InnoDB Lock Types (Internal)

- **Record lock** — locks a specific index record
- **Gap lock** — locks gap between index records (prevents phantom reads)
- **Next-key lock** — record lock + gap lock on preceding gap (default in REPEATABLE READ)
- **Insert intention lock** — intent to insert, compatible with other inserts in same gap
- **Auto-increment lock** — table-level, briefly held for AUTO_INCREMENT generation

#### 12.5.3 Intention Locks

- **IS (Intent Shared)** — intent to place shared lock on rows
- **IX (Intent Exclusive)** — intent to place exclusive lock on rows
- Table-level, allow row locks to coexist with table-level lock checks

---

### 12.6 Deadlocks

- Two transactions each holding a lock the other needs → neither can proceed
- InnoDB detects and kills the transaction with less undo log work
- `SHOW ENGINE INNODB STATUS;` → LATEST DETECTED DEADLOCK section

**Preventing deadlocks:**
- Always acquire locks in same order across transactions
- Keep transactions short
- Use `SELECT ... FOR UPDATE` consistently
- Use lower isolation level if possible
- Use `NOWAIT` or `SKIP LOCKED` for queue processing
- `innodb_deadlock_detect = ON` (default) — auto detection

---

## Phase 13 — MySQL Internals (InnoDB Engine)

---

### 13.1 InnoDB Architecture

```
[Client] ──SQL──► [SQL Layer: Parser → Optimizer → Executor]
                                         │
                                   [Storage Engine API]
                                         │
                             [InnoDB Storage Engine]
                    ┌────────────────────┴────────────────────┐
                    │                                          │
              [Buffer Pool]                          [Transaction System]
         (Index + Data pages)                     (Undo Log, Redo Log)
                    │                                          │
              [Disk I/O]                              [MVCC + Locking]
         (Tablespace files)
```

---

### 13.2 Buffer Pool

- In-memory cache of disk pages (data pages + index pages)
- **Most important InnoDB tuning knob:** `innodb_buffer_pool_size`
  - Set to 70-80% of available RAM for dedicated MySQL server
  - Default: 128MB — almost always too small
- **LRU algorithm** (modified): pages evicted when buffer pool full
  - Young sublist (new, recently accessed)
  - Old sublist (candidates for eviction)
  - New page enters old sublist first → moves to young if accessed again within `innodb_old_blocks_time`
- Buffer pool hit rate: `SHOW STATUS LIKE 'Innodb_buffer_pool_read%';`
  - `Innodb_buffer_pool_reads` / `Innodb_buffer_pool_read_requests` — misses/total
  - Target: >99% hit rate
- Multiple buffer pool instances: `innodb_buffer_pool_instances` (8+ for multi-core)
- `innodb_buffer_pool_dump_at_shutdown = ON` — warm up buffer pool on restart

---

### 13.3 Redo Log (Write-Ahead Log)

- Every change is first written to redo log (sequential, fast)
- Then pages are written to tablespace (random, slow, deferred)
- On crash: replay redo log to recover committed but not yet written changes
- Redo log files: `ib_logfile0`, `ib_logfile1` (MySQL 8.0 — single `#innodb_redo/`)
- `innodb_log_buffer_size` — in-memory log buffer (default 16MB)
- `innodb_flush_log_at_trx_commit`:
  - `1` (default) — fsync on every commit (ACID compliant, safest)
  - `2` — write to OS cache on commit, fsync every second (may lose 1 second on crash)
  - `0` — write and fsync every second (can lose 1 second of commits)

---

### 13.4 Undo Log

- Stores the **before image** of every modified row
- Used for: MVCC (old row versions for readers), ROLLBACK
- Stored in undo tablespaces (`.ibu` files, MySQL 8.0+)
- Purge thread cleans old undo logs no transaction needs
- Long-running transactions accumulate undo log — avoid

---

### 13.5 Tablespace Files

- `ibdata1` — system tablespace (undo logs pre-8.0, double write buffer)
- `innodb_file_per_table = ON` (default since 5.6) — each table in its own `.ibd` file
- `.ibd` — table data + indexes combined
- Doublewrite buffer — protects against partial page writes on crash
- `innodb_data_home_dir` — data directory location

---

### 13.6 InnoDB Page

- Default page size: 16KB (`innodb_page_size`)
- Other options: 4KB, 8KB, 32KB, 64KB
- Page types: data page, index page, undo page, redo log page, blob page
- Page structure: header, user records, free space, page directory, trailer
- Page checksum — detects corruption
- `ROW_FORMAT`:
  - `COMPACT` — original InnoDB
  - `REDUNDANT` — legacy
  - `DYNAMIC` (default) — variable-length fields stored off-page
  - `COMPRESSED` — compressed pages

---

### 13.7 Row Formats & Storage

- `DYNAMIC` (default MySQL 8.0): variable-length columns (VARCHAR, TEXT, BLOB) stored off-page if large
- Overflow pages — for large columns; row contains 20-byte pointer
- `innodb_strict_mode` — strict validation
- `ROW_FORMAT=COMPRESSED KEY_BLOCK_SIZE=8` — compressed pages (2x-4x storage reduction, CPU cost)

---

### 13.8 InnoDB Metrics

```sql
SHOW ENGINE INNODB STATUS\G    -- comprehensive status

-- Key sections:
-- TRANSACTIONS: active transactions, deadlocks
-- FILE I/O: read/write operations, pending I/O
-- INSERT BUFFER AND ADAPTIVE HASH INDEX
-- LOG: log sequence numbers, checkpoint
-- BUFFER POOL AND MEMORY: buffer pool hit rate
-- ROW OPERATIONS: rows read/inserted/updated/deleted

-- Performance Schema (MySQL 8.0)
SELECT * FROM performance_schema.global_status WHERE VARIABLE_NAME LIKE 'Innodb%';
SELECT * FROM sys.innodb_buffer_stats_by_schema;
SELECT * FROM sys.innodb_buffer_stats_by_table;
```

---

## Phase 14 — Query Optimization & EXPLAIN

---

### 14.1 EXPLAIN

```sql
EXPLAIN SELECT u.username, COUNT(o.id) AS orders
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE u.status = 'active'
GROUP BY u.id;
```

EXPLAIN output columns:

| Column | Meaning |
|---|---|
| `id` | SELECT identifier — higher = executed later |
| `select_type` | SIMPLE, PRIMARY, SUBQUERY, DERIVED, UNION |
| `table` | Table being accessed |
| `partitions` | Partitions accessed |
| `type` | **Join type — most important column** |
| `possible_keys` | Indexes that could be used |
| `key` | Index actually chosen |
| `key_len` | Bytes of index used |
| `ref` | Column/const compared to key |
| `rows` | **Estimated rows examined** (not returned) |
| `filtered` | % of rows after WHERE filtering |
| `Extra` | Additional info |

#### Join type (best to worst):

| Type | Meaning |
|---|---|
| `system` | 1-row table |
| `const` | Single row matched by PK or unique key |
| `eq_ref` | One row per join from previous table via PK/unique |
| `ref` | Non-unique index lookup |
| `fulltext` | FULLTEXT index |
| `ref_or_null` | Like ref but also searches for NULL |
| `index_merge` | Multiple indexes merged |
| `range` | Index range scan |
| `index` | Full index scan (better than ALL, but watch out) |
| `ALL` | **Full table scan — red flag** |

#### Extra values:

| Value | Meaning |
|---|---|
| `Using index` | ✅ Covering index — no table lookup |
| `Using where` | WHERE filter applied after fetch |
| `Using filesort` | ❌ Sort not using index — expensive |
| `Using temporary` | ❌ Temp table for GROUP BY/ORDER BY |
| `Using join buffer` | ❌ Hash join — no index on join column |
| `Impossible WHERE` | WHERE can never be true |
| `Select tables optimized away` | MIN/MAX answered directly from index |
| `Using index condition` | Index Condition Pushdown (ICP) |

---

### 14.2 EXPLAIN ANALYZE (MySQL 8.0.18+)

```sql
EXPLAIN ANALYZE SELECT ...;
```
- Actually executes the query
- Shows actual row counts vs estimated, actual time
- `(actual time=0.123..4.567 rows=1234 loops=1)`
- Identifies where optimizer estimates are wrong

---

### 14.3 EXPLAIN FORMAT=JSON

```sql
EXPLAIN FORMAT=JSON SELECT ...;
```
- Full detail in JSON — cost estimates, all join info

---

### 14.4 Optimizer Hints

```sql
SELECT /*+ INDEX(users idx_users_email) */ * FROM users WHERE email = 'x@x.com';
SELECT /*+ NO_INDEX(users idx_users_email) */ * FROM users;
SELECT /*+ JOIN_ORDER(o, u) */ u.username, o.total FROM orders o JOIN users u ON u.id = o.user_id;
SELECT /*+ MAX_EXECUTION_TIME(1000) */ * FROM large_table;  -- 1000ms timeout
SELECT /*+ SET_VAR(sort_buffer_size=1M) */ * FROM large_table ORDER BY col;
```

---

### 14.5 The Query Optimizer

- **Cost-based optimizer** — estimates cost of each execution plan, chooses cheapest
- Costs factors: row estimates, index selectivity, I/O cost, CPU cost
- Statistics: `information_schema.INNODB_TABLE_STATS`, `INNODB_INDEX_STATS`
- Update stats: `ANALYZE TABLE users;`
- Optimizer switches: `SET optimizer_switch = 'mrr=on,batched_key_access=on';`
  - MRR (Multi-Range Read) — sort rowids before lookup to reduce random I/O
  - BKA (Batched Key Access) — batch secondary index lookups
  - ICP (Index Condition Pushdown) — push WHERE to storage engine level
- `OPTIMIZER_TRACE` — see optimizer's decision-making:
```sql
SET optimizer_trace = 'enabled=on';
SELECT ...;
SELECT * FROM information_schema.OPTIMIZER_TRACE;
SET optimizer_trace = 'enabled=off';
```

---

### 14.6 Slow Query Log

```sql
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 1;       -- queries > 1 second
SET GLOBAL log_queries_not_using_indexes = ON;
SHOW VARIABLES LIKE 'slow_query_log_file';
```

- `mysqldumpslow` — summarize slow query log
- `pt-query-digest` (Percona Toolkit) — detailed analysis
- `SHOW PROCESSLIST` — currently executing queries
- `SHOW FULL PROCESSLIST` — with full query text
- `KILL query_id` — kill a query

---

### 14.7 Common Performance Patterns

#### 14.7.1 Pagination Anti-Pattern

```sql
-- BAD: OFFSET 100000 still scans 100,000 rows
SELECT * FROM orders ORDER BY created_at DESC LIMIT 10 OFFSET 100000;

-- GOOD: Keyset pagination (seek method)
SELECT * FROM orders
WHERE created_at < '2024-06-01 12:00:00' -- last value from previous page
ORDER BY created_at DESC
LIMIT 10;
```

#### 14.7.2 N+1 Query Problem

```sql
-- BAD: 1 query for users + N queries for each user's orders
SELECT * FROM users;
-- then for each user: SELECT * FROM orders WHERE user_id = ?

-- GOOD: one JOIN
SELECT u.id, u.username, o.id, o.total
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;

-- GOOD: IN query
SELECT * FROM orders WHERE user_id IN (1,2,3,...all_user_ids);
```

#### 14.7.3 COUNT(*) Optimization

```sql
-- Fast: COUNT(*) on indexed table (InnoDB counts from secondary index)
SELECT COUNT(*) FROM users;

-- Faster for approximate count on large tables
SELECT table_rows FROM information_schema.tables WHERE table_name = 'users';
```

#### 14.7.4 Batch Large Operations

```sql
-- BAD: delete 10M rows at once (locks table, fills undo log, kills performance)
DELETE FROM logs WHERE created_at < '2024-01-01';

-- GOOD: batch delete in chunks
DELETE FROM logs WHERE created_at < '2024-01-01' LIMIT 10000;
-- Repeat until ROW_COUNT() = 0

-- With sleep to reduce I/O pressure:
-- Implement in application code with SLEEP(0.1) between batches
```

---

## Phase 15 — Schema Design & Normalization

---

### 15.1 Normalization

#### 15.1.1 First Normal Form (1NF)
- Each column has a single atomic value
- No repeating groups
- Rows identified by PK
- **Violation:** `tags VARCHAR(255)` storing `'mysql,performance,indexing'` → separate table

#### 15.1.2 Second Normal Form (2NF)
- In 1NF
- Every non-key attribute fully depends on the whole PK (no partial dependency)
- Applies to tables with composite PK only
- **Violation:** `order_items(order_id, product_id, product_name)` — `product_name` depends on `product_id` only

#### 15.1.3 Third Normal Form (3NF)
- In 2NF
- No transitive dependencies (non-key attribute depends on another non-key attribute)
- **Violation:** `users(id, zip_code, city, state)` — `city` and `state` depend on `zip_code`, not `id`
- **Fix:** separate `zip_codes(zip_code, city, state)` table

#### 15.1.4 Boyce-Codd Normal Form (BCNF)
- Stricter than 3NF
- Every determinant is a candidate key
- Rarely violated in practice

#### 15.1.5 4NF
- No multi-valued dependencies
- `(professor, subject, textbook)` — professor's subjects and textbooks are independent

#### 15.1.6 Denormalization (Intentional)
- Add redundant data for performance
- Examples:
  - Cache `order_count` on user table (avoid COUNT query)
  - Duplicate `user_email` on orders table (avoid join)
  - Store `full_name` alongside `first_name`/`last_name`
- Trade-off: faster reads, must keep denormalized data in sync
- Use triggers or application logic to maintain

---

### 15.2 Entity Relationship Modeling

- **Entity** → table
- **Attribute** → column
- **Relationship types:**
  - 1:1 — same entity or FK with UNIQUE
  - 1:N — FK on many side
  - M:N — junction table with two FKs
- **EER Diagram** (Enhanced Entity-Relationship) — visual schema design
- **Cardinality notation:** crow's foot notation

---

### 15.3 Junction Tables (M:N)

```sql
CREATE TABLE user_roles (
    user_id   BIGINT UNSIGNED NOT NULL,
    role_id   INT UNSIGNED    NOT NULL,
    granted_at DATETIME       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    granted_by BIGINT UNSIGNED NULL,

    PRIMARY KEY (user_id, role_id),
    FOREIGN KEY (user_id)   REFERENCES users(id)  ON DELETE CASCADE,
    FOREIGN KEY (role_id)   REFERENCES roles(id)  ON DELETE CASCADE,
    FOREIGN KEY (granted_by) REFERENCES users(id) ON DELETE SET NULL,
    INDEX (role_id)   -- needed for reverse lookup (user_id is leftmost in PK)
);
```

---

### 15.4 Common Schema Patterns

#### 15.4.1 Soft Delete
```sql
deleted_at DATETIME NULL DEFAULT NULL,
INDEX idx_deleted_at (deleted_at)
-- Always filter: WHERE deleted_at IS NULL
```

#### 15.4.2 Audit Trail
```sql
CREATE TABLE audit_log (
    id         BIGINT UNSIGNED  AUTO_INCREMENT PRIMARY KEY,
    table_name VARCHAR(64)      NOT NULL,
    record_id  BIGINT UNSIGNED  NOT NULL,
    action     ENUM('INSERT','UPDATE','DELETE') NOT NULL,
    old_data   JSON             NULL,
    new_data   JSON             NULL,
    user_id    BIGINT UNSIGNED  NULL,
    ip_address VARCHAR(45)      NULL,
    created_at DATETIME         NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_audit_table_record (table_name, record_id),
    INDEX idx_audit_created_at   (created_at)
);
```

#### 15.4.3 Optimistic Locking
```sql
version INT NOT NULL DEFAULT 0

-- On update: check version, increment
UPDATE orders SET status = 'shipped', version = version + 1
WHERE id = 42 AND version = 5;  -- fails if someone else updated first
-- Check ROW_COUNT() — if 0, conflict occurred
```

#### 15.4.4 Status Machines
```sql
status ENUM('draft','submitted','approved','rejected','cancelled') NOT NULL DEFAULT 'draft'
-- Validate transitions in application or stored procedure
```

#### 15.4.5 Hierarchical Data

**Adjacency List** (simplest, join for tree traversal):
```sql
parent_id BIGINT UNSIGNED NULL REFERENCES categories(id)
-- Use recursive CTE for tree traversal
```

**Nested Sets** (fast read, complex write):
```sql
lft INT UNSIGNED NOT NULL,
rgt INT UNSIGNED NOT NULL,
-- lft < rgt; parent.lft < child.lft < child.rgt < parent.rgt
-- Find all descendants: WHERE lft > parent.lft AND rgt < parent.rgt
```

**Closure Table** (best for read-heavy hierarchies):
```sql
CREATE TABLE category_ancestors (
    ancestor_id   BIGINT UNSIGNED NOT NULL,
    descendant_id BIGINT UNSIGNED NOT NULL,
    depth         INT NOT NULL,
    PRIMARY KEY (ancestor_id, descendant_id)
);
```

#### 15.4.6 Polymorphic Associations
```sql
-- One table, references multiple parent tables
CREATE TABLE comments (
    id              BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    commentable_type VARCHAR(50) NOT NULL,   -- 'Post', 'Video', 'Product'
    commentable_id   BIGINT UNSIGNED NOT NULL,
    body             TEXT NOT NULL,
    INDEX idx_commentable (commentable_type, commentable_id)
);
-- Cannot use FK (polymorphic). Enforce in application.
```

---

### 15.5 Schema Design for CoRide (Example)

```sql
-- Core entities for a ride-sharing system
users, vehicles, ride_templates, ride_occurrences, bookings, payments
-- ride_templates: recurring ride definition (days, time, route)
-- ride_occurrences: each instance of the template (lazy materialized)
-- bookings: user books a seat on an occurrence
-- Key indexes: spatial index on pickup/dropoff POINT columns
-- Geospatial queries: ST_Distance_Sphere(), ST_Within()
```

---

## Phase 16 — Advanced MySQL Features

---

### 16.1 JSON Functions (Complete)

```sql
-- Create
SELECT JSON_OBJECT('name', 'John', 'age', 30);    -- {"name":"John","age":30}
SELECT JSON_ARRAY(1, 'two', true, null);           -- [1,"two",true,null]

-- Extract
SELECT JSON_EXTRACT(metadata, '$.name');           -- returns JSON
SELECT metadata->>'$.name';                        -- returns string (unquoted)
SELECT metadata->'$.tags[0]';                      -- first element of array

-- Modify
SELECT JSON_SET(metadata, '$.age', 31);            -- set/replace
SELECT JSON_INSERT(metadata, '$.age', 31);         -- insert only (no overwrite)
SELECT JSON_REPLACE(metadata, '$.age', 31);        -- replace only (must exist)
SELECT JSON_REMOVE(metadata, '$.age');             -- remove path

-- Check
SELECT JSON_CONTAINS(metadata, '"mysql"', '$.tags');   -- does $.tags contain "mysql"?
SELECT JSON_CONTAINS_PATH(metadata, 'one', '$.address');  -- does path exist?
SELECT JSON_TYPE(metadata);                        -- OBJECT, ARRAY, STRING, INTEGER...
SELECT JSON_VALID(metadata);                       -- is valid JSON?
SELECT JSON_DEPTH(metadata);                       -- nesting depth
SELECT JSON_LENGTH(metadata);                      -- number of keys/elements

-- Search
SELECT JSON_SEARCH(metadata, 'all', 'John');       -- find all paths containing 'John'

-- Pretty print
SELECT JSON_PRETTY(metadata);

-- Merge
SELECT JSON_MERGE_PATCH('{"a":1}', '{"b":2}');    -- {"a":1,"b":2}
SELECT JSON_MERGE_PRESERVE('{"a":[1]}', '{"a":[2]}');  -- {"a":[1,2]}

-- Aggregate
SELECT JSON_ARRAYAGG(name) FROM tags WHERE post_id = 1;
SELECT JSON_OBJECTAGG(key_col, value_col) FROM settings;

-- Multi-valued index on JSON array (MySQL 8.0.17+)
ALTER TABLE posts ADD INDEX idx_tags ((CAST(tags->'$.list' AS CHAR(64) ARRAY)));
WHERE JSON_OVERLAPS(tags->'$.list', '["mysql","performance"]')
```

---

### 16.2 Full-Text Search

```sql
-- Natural language mode (default)
SELECT *, MATCH(title, body) AGAINST('database indexing') AS score
FROM articles
WHERE MATCH(title, body) AGAINST('database indexing')
ORDER BY score DESC;

-- Boolean mode
SELECT * FROM articles
WHERE MATCH(title, body) AGAINST('+mysql +performance -oracle' IN BOOLEAN MODE);
-- + required, - excluded, * wildcard, "" exact phrase, > higher rank

-- Query expansion
SELECT * FROM articles
WHERE MATCH(title, body) AGAINST('database' WITH QUERY EXPANSION);

-- FTS minimum word length
SHOW VARIABLES LIKE 'ft_min_word_len';
-- default 4 — words shorter than 4 chars not indexed
SET GLOBAL ft_min_word_len = 3;
-- Rebuild: REPAIR TABLE articles QUICK;

-- Stopwords
SHOW VARIABLES LIKE 'ft_stopword_file';
```

---

### 16.3 MySQL 8.0 Key Features

- **Window functions** (Phase 8)
- **CTEs** including recursive (Phase 7)
- **JSON improvements** — multi-valued indexes, JSON_TABLE()
- **Invisible indexes** (Phase 9)
- **Descending indexes** (Phase 9)
- **Functional indexes** (Phase 9)
- **NOWAIT / SKIP LOCKED** (Phase 12)
- **Atomic DDL** — DDL operations are transactional
- **Data dictionary** — stored in InnoDB (not .frm files)
- **Roles** — group privileges
- **caching_sha2_password** — default auth plugin (replaces mysql_native_password)
- **utf8mb4** default charset (finally)
- **EXPLAIN ANALYZE**
- **CHECK constraints** enforced

---

### 16.4 MySQL 8.0 — JSON_TABLE

```sql
-- Convert JSON array to rows
SELECT jt.*
FROM metadata_table,
     JSON_TABLE(metadata, '$.items[*]'
         COLUMNS (
             item_id    INT          PATH '$.id',
             item_name  VARCHAR(100) PATH '$.name',
             item_price DECIMAL(10,2) PATH '$.price'
         )
     ) AS jt;
```

---

## Phase 17 — Partitioning

---

### 17.1 What is Partitioning?

- Divide a large table into smaller physical storage units (partitions)
- Each partition is a separate `.ibd` file
- Queries hitting one partition skip others (partition pruning)
- Best for: time-series data, archiving, very large tables

---

### 17.2 Partition Types

#### 17.2.1 RANGE Partitioning
```sql
CREATE TABLE orders (
    id         BIGINT,
    user_id    BIGINT,
    created_at DATE,
    total      DECIMAL(10,2)
)
PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

#### 17.2.2 LIST Partitioning
```sql
PARTITION BY LIST (status) (
    PARTITION p_active   VALUES IN (1, 2),
    PARTITION p_inactive VALUES IN (3, 4)
);
```

#### 17.2.3 HASH Partitioning
```sql
PARTITION BY HASH (user_id) PARTITIONS 8;
-- Distributes rows evenly across 8 partitions
```

#### 17.2.4 KEY Partitioning
```sql
PARTITION BY KEY (id) PARTITIONS 8;
-- Like HASH but uses MySQL's internal hash function
-- Works with non-integer columns
```

#### 17.2.5 RANGE COLUMNS / LIST COLUMNS
```sql
PARTITION BY RANGE COLUMNS (created_at) (
    PARTITION p2022 VALUES LESS THAN ('2023-01-01'),
    PARTITION p2023 VALUES LESS THAN ('2024-01-01')
);
-- Works with DATE/DATETIME directly without function
```

---

### 17.3 Partition Management

```sql
-- Add partition
ALTER TABLE orders ADD PARTITION (PARTITION p2025 VALUES LESS THAN (2026));

-- Drop partition (deletes data!)
ALTER TABLE orders DROP PARTITION p2022;

-- Truncate partition (empty without dropping structure)
ALTER TABLE orders TRUNCATE PARTITION p2022;

-- Reorganize (split/merge)
ALTER TABLE orders REORGANIZE PARTITION p_future INTO (
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);

-- Check partition info
SELECT * FROM information_schema.partitions WHERE table_name = 'orders';

-- Verify partition pruning in EXPLAIN
EXPLAIN SELECT * FROM orders WHERE created_at = '2024-06-15';
-- partitions column shows which partitions accessed
```

---

### 17.4 Subpartitioning

```sql
PARTITION BY RANGE (YEAR(created_at))
SUBPARTITION BY HASH (user_id) SUBPARTITIONS 4 (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026)
);
```

---

## Phase 18 — Replication & High Availability

---

### 18.1 MySQL Replication

- **Source (Primary)** writes; **Replica (Secondary)** reads
- Binary log (binlog) — records every change on source
- Replica reads binlog, applies changes

#### 18.1.1 Binary Log

```sql
SHOW VARIABLES LIKE 'log_bin';
SHOW BINARY LOGS;
SHOW BINLOG EVENTS IN 'mysql-bin.000001';
```

- Binlog formats:
  - `STATEMENT` — logs SQL statements (small, but non-deterministic statements are risky)
  - `ROW` — logs actual row changes (large, but safe for all statements) — **recommended**
  - `MIXED` — STATEMENT by default, ROW for unsafe statements

#### 18.1.2 Replication Setup

```sql
-- Source: enable binlog
[mysqld]
log_bin = mysql-bin
server_id = 1
binlog_format = ROW
gtid_mode = ON
enforce_gtid_consistency = ON

-- Create replication user
CREATE USER 'replicator'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replicator'@'%';

-- Replica: configure
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = '192.168.1.100',
    SOURCE_USER = 'replicator',
    SOURCE_PASSWORD = 'password',
    SOURCE_AUTO_POSITION = 1;  -- GTID-based

START REPLICA;
SHOW REPLICA STATUS\G
```

#### 18.1.3 GTID (Global Transaction Identifier)

- `server_uuid:transaction_id` — unique ID for every committed transaction
- Simplifies replication: no need to track binlog file + position
- Enables automatic failover
- `SET GLOBAL gtid_mode = ON;`

---

### 18.2 Replication Topologies

- **Single source, single replica** — basic HA/read scale
- **Single source, multiple replicas** — scale reads
- **Chain replication** — source → relay → replica
- **Multi-source replication** — replica has multiple sources
- **Group Replication (MGR)** — built-in HA, consensus-based (MySQL 5.7.17+)
- **InnoDB Cluster** = Group Replication + MySQL Router + MySQL Shell

---

### 18.3 Read/Write Splitting

- Application sends writes to source, reads to replica
- MySQL Router — transparent proxy for read/write splitting
- ProxySQL — advanced proxy with query routing rules

---

### 18.4 Failover & HA

- **MHA (Master High Availability)** — auto-failover tool
- **Orchestrator** — replication topology management + failover
- **InnoDB Cluster** — built-in automatic failover (3+ nodes)
- **ProxySQL** — maintains connection during failover
- **Semi-synchronous replication** — at least one replica confirms before source commits

---

## Phase 19 — Backup, Recovery & Security

---

### 19.1 Logical Backups

```bash
# Single database
mysqldump -u root -p myapp > backup.sql

# With options
mysqldump -u root -p \
    --single-transaction \   # consistent snapshot without locking (InnoDB)
    --routines \             # include stored procedures/functions
    --triggers \             # include triggers
    --events \               # include events
    --set-gtid-purged=OFF \  # don't include GTID info
    myapp > backup.sql

# All databases
mysqldump --all-databases > all_backup.sql

# Restore
mysql -u root -p myapp < backup.sql

# Compress on the fly
mysqldump myapp | gzip > backup.sql.gz
gunzip < backup.sql.gz | mysql myapp
```

---

### 19.2 Physical Backups

- **Percona XtraBackup** — hot backup without locking
  - `xtrabackup --backup --target-dir=/backup/`
  - `xtrabackup --prepare --target-dir=/backup/`
  - Incremental backup support
- `mysqlbackup` (MySQL Enterprise) — official hot backup
- Binary log backup — enable point-in-time recovery

---

### 19.3 Point-in-Time Recovery (PITR)

```bash
# 1. Restore full backup
mysql -u root -p myapp < full_backup.sql

# 2. Apply binary logs from backup point to desired time
mysqlbinlog \
    --start-datetime="2025-01-15 00:00:00" \
    --stop-datetime="2025-01-15 14:30:00" \
    /var/log/mysql/mysql-bin.000001 | mysql -u root -p
```

---

### 19.4 Security

#### 19.4.1 User Management

```sql
-- Create user
CREATE USER 'appuser'@'192.168.1.%' IDENTIFIED BY 'strong_password';
CREATE USER 'appuser'@'%' IDENTIFIED WITH caching_sha2_password BY 'password';

-- Grant privileges
GRANT SELECT, INSERT, UPDATE, DELETE ON myapp.* TO 'appuser'@'%';
GRANT SELECT ON myapp.users TO 'readonly'@'%';
GRANT ALL PRIVILEGES ON myapp.* TO 'admin'@'localhost';

-- Revoke
REVOKE DELETE ON myapp.* FROM 'appuser'@'%';

-- Show grants
SHOW GRANTS FOR 'appuser'@'%';

-- Roles (MySQL 8.0+)
CREATE ROLE 'app_reader', 'app_writer';
GRANT SELECT ON myapp.* TO 'app_reader';
GRANT INSERT, UPDATE, DELETE ON myapp.* TO 'app_writer';
GRANT 'app_reader', 'app_writer' TO 'appuser'@'%';
SET DEFAULT ROLE ALL TO 'appuser'@'%';

-- Password policies
SET GLOBAL validate_password.policy = STRONG;
SET GLOBAL validate_password.length = 12;

-- Account locking
ALTER USER 'appuser'@'%' PASSWORD EXPIRE INTERVAL 90 DAY;
ALTER USER 'appuser'@'%' FAILED_LOGIN_ATTEMPTS 5 PASSWORD_LOCK_TIME 1;

-- Drop user
DROP USER 'appuser'@'%';
```

#### 19.4.2 SQL Injection Prevention

```sql
-- VULNERABLE (never do this — concatenating user input)
query = "SELECT * FROM users WHERE username = '" + username + "'";
-- If username = "' OR '1'='1" → returns all rows

-- SAFE: use prepared statements in every language/driver
-- Java: PreparedStatement
PreparedStatement stmt = conn.prepareStatement("SELECT * FROM users WHERE username = ?");
stmt.setString(1, username);

-- Spring Boot JPA: always parameterized by default
-- Native queries: always use :param notation
@Query("SELECT u FROM User u WHERE u.username = :username")
```

#### 19.4.3 Encryption

```sql
-- At rest: InnoDB tablespace encryption
ALTER TABLE users ENCRYPTION = 'Y';
SHOW VARIABLES LIKE 'innodb_encrypt%';

-- In transit: SSL/TLS
SHOW VARIABLES LIKE '%ssl%';
-- Require SSL for user:
ALTER USER 'appuser'@'%' REQUIRE SSL;

-- Column-level encryption (application-side)
-- Store as AES_ENCRYPT(data, key) — but then can't index
-- Better: encrypt at application layer before storing

-- MySQL Enterprise Transparent Data Encryption (TDE)
```

#### 19.4.4 Audit Log

```sql
-- MySQL Enterprise Audit Plugin
INSTALL PLUGIN audit_log SONAME 'audit_log.so';
SET GLOBAL audit_log_policy = 'ALL';
-- Logs to JSON file: who, what, when, from where
```

---

## Phase 20 — Performance Engineering

---

### 20.1 System Variables Tuning

```ini
[mysqld]
# Buffer pool — most important
innodb_buffer_pool_size = 12G         # 70-80% of RAM
innodb_buffer_pool_instances = 8      # one per GB, max 64

# Redo log
innodb_log_buffer_size = 64M
innodb_flush_log_at_trx_commit = 1   # 1 for ACID, 2 for performance

# I/O
innodb_flush_method = O_DIRECT        # bypass OS cache (when buffer pool is large)
innodb_io_capacity = 2000             # IOPS your storage can do
innodb_io_capacity_max = 4000
innodb_read_io_threads = 4
innodb_write_io_threads = 4

# Connections
max_connections = 500                 # avoid too many (each uses memory)
thread_stack = 256K
thread_cache_size = 50

# Query cache (REMOVED in MySQL 8.0)
# Don't use query_cache in 5.7 either — it's a global mutex

# Sort & join buffers (per-connection, avoid setting too high)
sort_buffer_size = 2M
join_buffer_size = 2M
read_buffer_size = 1M

# Temp tables
tmp_table_size = 64M
max_heap_table_size = 64M

# Timeouts
wait_timeout = 600
interactive_timeout = 600
innodb_lock_wait_timeout = 50

# Slow query
slow_query_log = ON
long_query_time = 1
log_queries_not_using_indexes = ON
```

---

### 20.2 Connection Pooling

- MySQL creates a thread per connection — expensive at scale
- Connection pooling: reuse connections from a pool
- **Application-side pools:**
  - HikariCP (Java/Spring Boot) — fastest
  - C3P0, DBCP — legacy Java
- **Proxy-side pools:**
  - **ProxySQL** — advanced, query routing, read/write split, connection pooling
  - **MySQL Router** — basic routing
- Connection pool sizing: `connections = (CPU cores * 2) + effective_spindle_count`
- **HikariCP config:**
```yaml
spring.datasource.hikari.maximum-pool-size: 20
spring.datasource.hikari.minimum-idle: 5
spring.datasource.hikari.connection-timeout: 30000
spring.datasource.hikari.idle-timeout: 600000
spring.datasource.hikari.max-lifetime: 1800000
```

---

### 20.3 Monitoring

```sql
-- Real-time queries
SELECT * FROM information_schema.processlist WHERE time > 5 ORDER BY time DESC;
SHOW FULL PROCESSLIST;

-- InnoDB metrics
SELECT * FROM information_schema.innodb_metrics WHERE status = 'enabled';

-- Table sizes
SELECT
    table_name,
    ROUND((data_length + index_length) / 1024 / 1024, 2) AS size_mb,
    table_rows
FROM information_schema.tables
WHERE table_schema = 'myapp'
ORDER BY size_mb DESC;

-- Index usage
SELECT * FROM sys.schema_index_statistics ORDER BY rows_selected DESC;

-- Redundant indexes
SELECT * FROM sys.schema_redundant_indexes;

-- Full table scans
SELECT * FROM sys.schema_tables_with_full_table_scans;

-- Wait analysis
SELECT * FROM sys.wait_classes_global_by_avg_latency;
```

---

### 20.4 Schema Migration Best Practices

- **pt-online-schema-change** (Percona) — alter large tables without locking
- **gh-ost** (GitHub) — online schema change tool
- **Liquibase** / **Flyway** — versioned schema migrations in code
- Never run ALTER TABLE on large production tables without online tools
- Test migrations on replica first
- Always have rollback plan (reverse migration script)

---

## Phase 21 — MySQL with Java / Spring Boot

---

### 21.1 JDBC (Foundation)

```java
// Low-level — understand before using JPA
Class.forName("com.mysql.cj.jdbc.Driver");
Connection conn = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/myapp?useSSL=false&serverTimezone=UTC&characterEncoding=utf8mb4",
    "user", "password"
);

// Prepared statement — always use this, never concatenate
PreparedStatement stmt = conn.prepareStatement(
    "SELECT id, username FROM users WHERE email = ? AND status = ?"
);
stmt.setString(1, email);
stmt.setString(2, "active");
ResultSet rs = stmt.executeQuery();
while (rs.next()) {
    long id = rs.getLong("id");
    String username = rs.getString("username");
}
rs.close(); stmt.close(); conn.close();  // or use try-with-resources
```

---

### 21.2 MySQL JDBC Connection URL Parameters

```
jdbc:mysql://host:3306/dbname
    ?useSSL=false
    &serverTimezone=UTC
    &characterEncoding=utf8mb4
    &useUnicode=true
    &allowPublicKeyRetrieval=true     # needed for caching_sha2_password
    &rewriteBatchedStatements=true    # batch INSERT performance
    &cachePrepStmts=true
    &prepStmtCacheSize=250
    &prepStmtCacheSqlLimit=2048
    &useServerPrepStmts=true          # server-side prepared statements
    &autoReconnect=true               # reconnect on failure (avoid with HikariCP)
    &connectTimeout=5000
    &socketTimeout=30000
```

---

### 21.3 Spring Boot + JPA / Hibernate

#### 21.3.1 Configuration

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/myapp?serverTimezone=UTC&characterEncoding=utf8mb4
    username: ${DB_USER}
    password: ${DB_PASS}
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-test-query: SELECT 1   # health check query

  jpa:
    hibernate:
      ddl-auto: validate               # production: never use create/create-drop
    show-sql: true                     # development only
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true
        use_sql_comments: true
        default_batch_fetch_size: 50   # N+1 prevention
        jdbc:
          batch_size: 50               # batch inserts/updates
          order_inserts: true
          order_updates: true
        generate_statistics: false     # set true for debugging performance
```

#### 21.3.2 Entity Design for MySQL

```java
@Entity
@Table(
    name = "users",
    indexes = {
        @Index(name = "idx_users_email", columnList = "email"),
        @Index(name = "idx_users_status_created", columnList = "status,created_at")
    },
    uniqueConstraints = {
        @UniqueConstraint(name = "uq_users_email", columnNames = "email")
    }
)
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // AUTO_INCREMENT
    private Long id;

    @Column(name = "username", nullable = false, length = 50)
    private String username;

    @Enumerated(EnumType.STRING)   // store as VARCHAR, not INT
    @Column(name = "status", nullable = false)
    private UserStatus status;

    @Column(name = "created_at", nullable = false, updatable = false)
    @CreationTimestamp
    private LocalDateTime createdAt;

    @Column(name = "updated_at", nullable = false)
    @UpdateTimestamp
    private LocalDateTime updatedAt;

    @Version    // optimistic locking
    private Integer version;
}
```

#### 21.3.3 Spring Data JPA — Query Patterns

```java
// Derived queries
List<User> findByStatusAndDeletedAtIsNull(UserStatus status);
Optional<User> findByEmail(String email);
Page<User> findByCountryOrderByCreatedAtDesc(String country, Pageable pageable);

// @Query — JPQL
@Query("SELECT u FROM User u WHERE u.email = :email AND u.deletedAt IS NULL")
Optional<User> findActiveByEmail(@Param("email") String email);

// @Query — native SQL (when JPQL isn't enough)
@Query(value = """
    SELECT u.* FROM users u
    JOIN orders o ON o.user_id = u.id
    WHERE o.total > :minTotal
    GROUP BY u.id
    HAVING COUNT(o.id) > :minOrders
    """, nativeQuery = true)
List<User> findHighValueUsers(@Param("minTotal") BigDecimal minTotal,
                              @Param("minOrders") int minOrders);

// Pagination
Page<User> findAll(Pageable pageable);
// Usage: PageRequest.of(0, 20, Sort.by("createdAt").descending())

// Projections — fetch only needed columns
public interface UserSummary {
    Long getId();
    String getUsername();
    String getEmail();
}
List<UserSummary> findByStatus(UserStatus status);

// @Modifying — for UPDATE/DELETE
@Modifying
@Transactional
@Query("UPDATE User u SET u.status = :status WHERE u.id IN :ids")
int updateStatus(@Param("ids") List<Long> ids, @Param("status") UserStatus status);
```

#### 21.3.4 N+1 Problem in JPA

```java
// BAD: each user.getOrders() fires a separate SELECT
List<User> users = userRepo.findAll();
users.forEach(u -> u.getOrders().size()); // N+1

// FIX 1: FETCH JOIN
@Query("SELECT u FROM User u LEFT JOIN FETCH u.orders WHERE u.status = 'ACTIVE'")
List<User> findActiveWithOrders();

// FIX 2: @EntityGraph
@EntityGraph(attributePaths = {"orders", "orders.items"})
List<User> findByStatus(UserStatus status);

// FIX 3: Batch fetching (best for collection associations)
// In application.yaml: default_batch_fetch_size: 50
// Hibernate batches sub-SELECT: WHERE user_id IN (1,2,3,...50)

// FIX 4: Use projections and native query joining what you need
```

#### 21.3.5 Transactions in Spring

```java
@Service
@Transactional(readOnly = true)   // default read-only for service
public class OrderService {

    @Transactional                // overrides class-level for writes
    public Order createOrder(OrderRequest request) {
        User user = userRepo.findById(request.getUserId())
            .orElseThrow(() -> new UserNotFoundException(request.getUserId()));
        // ... create order
    }

    @Transactional(
        isolation = Isolation.READ_COMMITTED,
        propagation = Propagation.REQUIRES_NEW,
        timeout = 30,
        rollbackFor = BusinessException.class
    )
    public void processPayment(Long orderId) { ... }
}
```

#### 21.3.6 Flyway Schema Migrations

```sql
-- V1__create_users_table.sql
CREATE TABLE users (
    id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    username    VARCHAR(50) NOT NULL,
    email       VARCHAR(255) NOT NULL,
    UNIQUE KEY uq_email (email)
) ENGINE=InnoDB;

-- V2__add_status_to_users.sql
ALTER TABLE users
    ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'active',
    ADD INDEX idx_status (status);
```

```yaml
spring.flyway.enabled: true
spring.flyway.locations: classpath:db/migration
spring.flyway.baseline-on-migrate: true
```

---

### 21.2 MyBatis (Alternative to JPA)

```java
// Mapper interface
@Mapper
public interface UserMapper {
    @Select("SELECT * FROM users WHERE id = #{id}")
    User findById(Long id);

    @Insert("INSERT INTO users (username, email) VALUES (#{username}, #{email})")
    @Options(useGeneratedKeys = true, keyProperty = "id")
    void insert(User user);

    // Complex queries: XML mapper
}
```

---

## Phase 22 — Building Tools on Top of MySQL

---

### 22.1 Build a Query Builder Library

> This is the engineer goal — write code that generates SQL.

**Architecture: `SqlBuilder<T>`**

```
Step 1: Select builder
  - select(columns)
  - from(table)
  - where(condition)
  - and(condition) / or(condition)
  - orderBy(column, direction)
  - limit(n) / offset(n)
  - build() → returns (sql, params[])

Step 2: Parameterized conditions
  - Condition.eq("email", value)       → "email = ?"
  - Condition.like("name", pattern)    → "name LIKE ?"
  - Condition.between("age", 18, 65)   → "age BETWEEN ? AND ?"
  - Condition.in("id", ids)            → "id IN (?,?,?)"
  - Condition.isNull("deleted_at")     → "deleted_at IS NULL"
  - Condition.and(c1, c2)             → "(c1 AND c2)"
  - Condition.or(c1, c2)              → "(c1 OR c2)"

Step 3: INSERT builder
  - insert(table).values(map) → "INSERT INTO t (k1,k2) VALUES (?,?)"

Step 4: UPDATE builder
  - update(table).set("col", val).where(condition) → "UPDATE t SET col=? WHERE ..."

Step 5: DELETE builder
  - deleteFrom(table).where(condition) → "DELETE FROM t WHERE ..."

Step 6: JOIN support
  - join(table, condition)
  - leftJoin(table, condition)

Step 7: CTE support
  - withCte("name", subSelect)

Step 8: Execute via JDBC
  - .execute(connection) → ResultSet
  - .executeForList(connection, rowMapper) → List<T>
  - .executeForOne(connection, rowMapper) → Optional<T>

Step 9: Test with real MySQL
Step 10: Publish as library
```

---

### 22.2 Build a Schema Migration Tool (Mini Flyway)

```
Step 1: Schema versioning table
  CREATE TABLE _schema_migrations (
      version     VARCHAR(50) PRIMARY KEY,
      name        VARCHAR(200),
      applied_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
      checksum    VARCHAR(64)
  )

Step 2: Migration file format
  V1__create_users.sql
  V2__add_indexes.sql
  VN__name.sql

Step 3: Migration runner
  - Scan classpath for migration files
  - Parse version number from filename
  - Check which versions are already applied
  - Apply missing migrations in version order
  - Record applied version + checksum

Step 4: Rollback scripts
  U1__undo_create_users.sql (undo for V1)

Step 5: Validation
  - Checksum verification (detect if applied migration changed)
  - Throw if already-applied migration's SQL changed

Step 6: Command-line interface
  migrate, validate, info, repair, baseline

Step 7: Test suite
Step 8: Publish
```

---

### 22.3 Build a Database Auditing Library

```
Step 1: @Auditable annotation for entity classes
Step 2: AOP interceptor (Spring AOP) around repository saves
Step 3: Before/after comparison using Java reflection
Step 4: Serialize diff as JSON
Step 5: Write to audit_log table
Step 6: Thread-local current user context
Step 7: Queryable audit history API:
  - getHistory(entity, id) → List<AuditEntry>
  - getChanges(entry) → Map<field, {before, after}>
Step 8: Restore from audit (roll back to any point)
```

---

### 22.4 Build a Connection Pool (Understand HikariCP)

```
Step 1: Pool implementation
  - PooledConnection wrapper around JDBC Connection
  - BlockingQueue<PooledConnection> — available connections
  - AtomicInteger activeCount

Step 2: getConnection()
  - Poll from queue (with timeout)
  - If queue empty and under max: create new connection
  - If at max: block until timeout

Step 3: returnConnection(conn)
  - Validate (test with SELECT 1)
  - If valid: return to queue
  - If invalid: close, decrement count (new will be created on next borrow)

Step 4: Connection validation
  - isValid(timeout) on Connection
  - Configurable test query

Step 5: Connection lifecycle
  - maxLifetime — force retire old connections
  - idleTimeout — retire idle connections
  - keepaliveTime — send keepalive to server

Step 6: Statistics
  - totalConnections, idleConnections, activeConnections, waitingThreads

Step 7: Test under concurrency
Step 8: Compare performance to HikariCP
```

---

## Phase 23 — MySQL Internals: Build Your Own Mini Driver

> The deepest level. Understand the MySQL wire protocol.

---

### 23.1 MySQL Wire Protocol (Protocol Version 10)

- MySQL communicates over TCP (default port 3306)
- Every message is a **packet**: 3-byte length + 1-byte sequence + payload
- Connection phase → Command phase

#### 23.1.1 Connection Handshake

```
Server → Client: Handshake v10
  - Protocol version (0x0a = 10)
  - Server version string
  - Connection ID
  - Auth plugin data (challenge bytes)
  - Capability flags
  - Character set
  - Auth plugin name

Client → Server: HandshakeResponse
  - Capability flags
  - Max packet size
  - Character set
  - Username
  - Auth response (password hash)
  - Database name

Server → Client: OK_Packet or ERR_Packet
```

#### 23.1.2 Command Phase

- `COM_QUERY` (0x03) — text protocol query
- `COM_PREPARE` (0x16) — prepare a statement
- `COM_EXECUTE` (0x17) — execute prepared statement
- `COM_CLOSE_STMT` (0x19) — close prepared statement
- `COM_PING` (0x0e) — check connection
- `COM_QUIT` (0x01) — close connection

#### 23.1.3 Query Response

```
Client → Server: COM_QUERY + "SELECT id, name FROM users"

Server → Client:
  - Column count packet
  - For each column: ColumnDefinition packet (name, type, flags)
  - EOF packet (or OK if CLIENT_DEPRECATE_EOF)
  - For each row: ResultSetRow packet (text or binary)
  - EOF packet (end of resultset)
```

---

### 23.2 Implement a Minimal MySQL Driver (Java)

```java
// Step 1: TCP connection
Socket socket = new Socket("localhost", 3306);
InputStream in = socket.getInputStream();
OutputStream out = socket.getOutputStream();

// Step 2: Read server handshake
byte[] packet = readPacket(in);
ServerHandshake handshake = parseHandshake(packet);

// Step 3: Send auth response
byte[] authResponse = computeAuthResponse(password, handshake.challenge);
sendHandshakeResponse(out, username, authResponse, database);

// Step 4: Read OK or ERR
Packet response = readPacket(in);
if (response.isErr()) throw new AuthException(response.errorMessage);

// Step 5: Send query
sendQuery(out, "SELECT id, username FROM users WHERE id = 42");

// Step 6: Read column definitions
int columnCount = readColumnCount(in);
List<ColumnDef> columns = new ArrayList<>();
for (int i = 0; i < columnCount; i++) {
    columns.add(readColumnDef(in));
}
readEof(in);

// Step 7: Read rows
List<Map<String, String>> rows = new ArrayList<>();
Packet rowPacket;
while (!(rowPacket = readPacket(in)).isEof()) {
    rows.add(parseRow(rowPacket, columns));
}
// rows now contains your query result

// Step 8: Add prepared statement support (binary protocol)
// Step 9: Add SSL/TLS support
// Step 10: Add connection state tracking
```

- Read the MySQL Protocol specification: `dev.mysql.com/doc/internals/en/`
- Study existing driver source: `github.com/mysql/mysql-connector-j`
- Study MariaDB Connector/J source (more readable)

---

## Month-by-Month Timeline

| Month | Focus | Phases |
|---|---|---|
| 1 | Setup + SQL basics + DDL + Data Types + DML + SELECT | Phase 1, 2, 3, 4, 5.1–5.3 |
| 2 | Joins + Subqueries + CTEs + Aggregations + Window Functions | Phase 5.4, 6, 7, 8 |
| 3 | Indexes (complete) + Constraints + Views + Stored Procs + Transactions | Phase 9, 10, 11, 12 |
| 4 | MySQL Internals + EXPLAIN + Schema Design + Normalization | Phase 13, 14, 15 |
| 5 | Advanced Features + Partitioning + Replication + Security + Spring Boot | Phase 16, 17, 18, 19, 20, 21 |
| Ongoing | Build tools + Driver internals + Open source contributions | Phase 22, 23 |

---

## Projects to Build at Each Level

### Beginner (Month 1)
- Design schema for a blog (users, posts, categories, tags, comments)
- Implement CRUD operations via CLI
- Query: top 10 posts by comment count per category

### Intermediate (Month 2-3)
- **CoRide MySQL schema:** users, vehicles, ride_templates, ride_occurrences, bookings
- Geospatial queries: find rides within 2km of pickup point
- Reporting query: monthly active rides, average occupancy rate
- Write window functions: rank drivers by rating per city

### Advanced (Month 3-4)
- Analyze a slow query using EXPLAIN ANALYZE, fix it
- Design a schema that goes from 1NF to BCNF
- Implement an audit trail with triggers
- Build a recursive CTE for org chart traversal
- Set up a master-replica replication locally with Docker

### Engineer Level (Month 5)
- Set up full CI/CD with Flyway migrations
- Tune InnoDB buffer pool on a real workload
- Implement connection pooling layer in Spring Boot
- Build a read/write splitting proxy using ProxySQL
- Profile a Java application's SQL using p6spy or datasource-proxy

### Tool Builder Level (Ongoing)
- Publish `SqlBuilder` — a Java query builder library
- Build `mini-flyway` — a zero-dependency migration tool
- Write a `db-auditor` Spring Boot starter
- Implement a 100-line MySQL driver that can execute SELECT queries
- Contribute to JDBC driver or Flyway/Liquibase open source

---

## Resources

### Official
- [MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/)
- [MySQL Internal Manual](https://dev.mysql.com/doc/internals/en/)
- [MySQL Performance Blog](https://www.percona.com/blog/)
- [MySQL Server Team Blog](https://dev.mysql.com/blog-archive/)

### Books
- *High Performance MySQL* — Baron Schwartz, Vadim Tkachenko (essential)
- *Learning MySQL* — Seyed Tahaghoghi
- *MySQL Cookbook* — Paul DuBois
- *Database Internals* — Alex Petrov (storage engine internals)
- *Designing Data-Intensive Applications* — Martin Kleppmann (distributed systems + DB)

### Tools
- Percona Toolkit: `pt-query-digest`, `pt-online-schema-change`
- gh-ost — GitHub online schema change
- Vitess — MySQL sharding
- ProxySQL — advanced MySQL proxy
- SysBench — MySQL benchmarking
- Percona Monitoring and Management (PMM)

### Community
- [Percona Community Forums](https://forums.percona.com)
- [Planet MySQL](https://planet.mysql.com)
- Stack Overflow: `[mysql]` tag
- [r/mysql](https://reddit.com/r/mysql)

---

*Last updated: 2026*
*Engineer principle: every query you write, ask — "what is MySQL doing to execute this?" Then verify with EXPLAIN.*
