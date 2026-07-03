# MySQL Date and Time Functions Cheat Sheet

## Date and Time Data Types

| Type | Stores |
|------|---------|
| DATE | Date only |
| TIME | Time only |
| DATETIME | Date and Time |
| TIMESTAMP | Date and Time (timestamp-based) |
| YEAR | Year only |

Examples:

```sql
DATE       -> 2026-06-16
TIME       -> 14:30:45
DATETIME   -> 2026-06-16 14:30:45
TIMESTAMP  -> 2026-06-16 14:30:45
```

---

# Current Date and Time

## NOW()

```sql
SELECT NOW();
```

Returns current date and time.

## CURRENT_TIMESTAMP()

```sql
SELECT CURRENT_TIMESTAMP();
```

Same as NOW().

## CURDATE()

```sql
SELECT CURDATE();
```

Returns current date only.

## CURTIME()

```sql
SELECT CURTIME();
```

Returns current time only.

## SYSDATE()

```sql
SELECT SYSDATE();
```

Returns execution time of the function.

---

# Extracting Parts from DATETIME

Assume:

```sql
2026-06-16 14:25:50
```

```sql
SELECT DATE(tdate);
SELECT TIME(tdate);
SELECT YEAR(tdate);
SELECT MONTH(tdate);
SELECT MONTHNAME(tdate);
SELECT DAY(tdate);
SELECT DAYNAME(tdate);
SELECT HOUR(tdate);
SELECT MINUTE(tdate);
SELECT SECOND(tdate);
```

---

# Formatting Dates

## DATE_FORMAT()

```sql
SELECT DATE_FORMAT(tdate,'%d-%m-%Y');
```

Common Format Specifiers:

| Symbol | Meaning |
|----------|----------|
| %Y | 4-digit year |
| %y | 2-digit year |
| %m | Month number |
| %M | Month name |
| %d | Day |
| %H | Hour (24-hour) |
| %h | Hour (12-hour) |
| %i | Minute |
| %s | Second |
| %W | Weekday name |

Example:

```sql
SELECT DATE_FORMAT(
    tdate,
    '%W %d %M %Y %H:%i:%s'
);
```

---

# Adding Dates

## DATE_ADD()

```sql
SELECT DATE_ADD('2026-06-16', INTERVAL 5 DAY);
SELECT DATE_ADD('2026-06-16', INTERVAL 2 MONTH);
SELECT DATE_ADD('2026-06-16', INTERVAL 1 YEAR);
```

---

# Subtracting Dates

## DATE_SUB()

```sql
SELECT DATE_SUB('2026-06-16', INTERVAL 10 DAY);
```

---

# Date Difference

## DATEDIFF()

```sql
SELECT DATEDIFF(
    '2026-06-20',
    '2026-06-16'
);
```

## TIMESTAMPDIFF()

```sql
SELECT TIMESTAMPDIFF(
    HOUR,
    '2026-06-16 10:00:00',
    '2026-06-16 15:00:00'
);
```

---

# Creating Dates and Times

## MAKEDATE()

```sql
SELECT MAKEDATE(2026,167);
```

## MAKETIME()

```sql
SELECT MAKETIME(14,25,50);
```

---

# String to Date Conversion

## STR_TO_DATE()

```sql
SELECT STR_TO_DATE(
    '16-06-2026',
    '%d-%m-%Y'
);
```

---

# Unix Timestamps

## UNIX_TIMESTAMP()

```sql
SELECT UNIX_TIMESTAMP();
```

```sql
SELECT UNIX_TIMESTAMP(
    '2026-06-16 14:25:50'
);
```

## FROM_UNIXTIME()

```sql
SELECT FROM_UNIXTIME(1781600000);
```

---

# Month and Quarter Functions

## LAST_DAY()

```sql
SELECT LAST_DAY('2026-06-16');
```

## QUARTER()

```sql
SELECT QUARTER('2026-06-16');
```

---

# Week Functions

```sql
SELECT WEEK('2026-06-16');
SELECT YEARWEEK('2026-06-16');
```

---

# TIMESTAMP Construction

```sql
SELECT TIMESTAMP(
    '2026-06-16',
    '14:25:50'
);
```

---

# Common Type Conversions

DATETIME -> DATE

```sql
SELECT DATE(tdate);
```

DATETIME -> TIME

```sql
SELECT TIME(tdate);
```

DATE -> STRING

```sql
SELECT DATE_FORMAT(tdate,'%d/%m/%Y');
```

STRING -> DATE

```sql
SELECT STR_TO_DATE(
    '16/06/2026',
    '%d/%m/%Y'
);
```

---

# Most Important Functions

```sql
NOW()
CURRENT_TIMESTAMP()
CURDATE()
CURTIME()
DATE()
TIME()
YEAR()
MONTH()
DAY()
DATE_FORMAT()
STR_TO_DATE()
DATE_ADD()
DATE_SUB()
DATEDIFF()
TIMESTAMPDIFF()
UNIX_TIMESTAMP()
FROM_UNIXTIME()
LAST_DAY()
```
