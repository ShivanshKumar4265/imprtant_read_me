
<a name="section-5"></a>
# SECTION 5 — CONNECTION MANAGEMENT

---

## 5.1 The Connection Object — What It Really Is

A `java.sql.Connection` is not just a Java object. It represents a live, stateful, bidirectional network session between your JVM and the database server.

**What exists on both ends when a Connection is open:**

```
JVM Side:                               Database Server Side:
──────────────────────────────────────────────────────────────
- TCP Socket (client port, e.g., 52341) ←→ TCP Socket (port 3306)
- Input/Output streams                      Client session object
- JDBC Connection object                    Session variables (charset, timezone)
- Driver-internal state                     Transaction state
- Prepared statement cache                  Temporary tables (if any)
- Current transaction state                 Lock state
```

**Cost of a connection:** Opening a new connection to MySQL typically takes 50-150ms because it involves:
1. TCP three-way handshake (SYN, SYN-ACK, ACK)
2. TLS handshake (if SSL enabled) — additional 100ms+
3. MySQL authentication handshake
4. Session initialization (charset, timezone, autocommit settings)

For a web application handling 1000 requests/second, creating a new connection per request = 50-150 seconds of overhead per second. Impossible. **This is why connection pooling is mandatory in production.**

---

## 5.2 DriverManager.getConnection() — Detailed Signatures

```java
// Signature 1: URL only (embed credentials in URL — NOT recommended for production)
Connection conn = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/company?user=root&password=pass"
);

// Signature 2: URL + username + password (standard)
Connection conn = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/company",
    "root",
    "password"
);

// Signature 3: URL + Properties (most flexible)
Properties props = new Properties();
props.setProperty("user", "root");
props.setProperty("password", "password");
props.setProperty("useSSL", "true");
props.setProperty("requireSSL", "true");
props.setProperty("verifyServerCertificate", "false");
props.setProperty("characterEncoding", "UTF-8");
props.setProperty("connectTimeout", "5000");    // 5 second timeout
props.setProperty("socketTimeout", "30000");    // 30 second timeout

Connection conn = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/company",
    props
);
```

---

## 5.3 Connection Properties — Important Configuration

```java
// MySQL-specific important properties
String url = "jdbc:mysql://localhost:3306/company" +
    "?useSSL=false" +                    // Disable SSL (dev only)
    "&serverTimezone=Asia/Kolkata" +      // Set your timezone
    "&allowPublicKeyRetrieval=true" +     // Required for MySQL 8 auth
    "&useUnicode=true" +                  // Enable Unicode
    "&characterEncoding=UTF-8" +          // Character set
    "&autoReconnect=false" +              // Don't auto-reconnect (use pool instead)
    "&connectTimeout=10000" +             // Connection timeout: 10 seconds
    "&socketTimeout=60000" +              // Socket/query timeout: 60 seconds
    "&useServerPrepStmts=true" +          // Use server-side prepared statements
    "&cachePrepStmts=true" +              // Cache prepared statements
    "&prepStmtCacheSize=250" +            // Cache size
    "&prepStmtCacheSqlLimit=2048" +       // Max SQL length to cache
    "&rewriteBatchedStatements=true";     // Optimize batch inserts
```

---

## 5.4 Connection Lifecycle — Complete

```
[CREATION]
  conn = DriverManager.getConnection(url, user, pass)
  ↓
  TCP socket opened
  Authentication performed
  Session initialized
  autocommit = true (by default)
  
[ACTIVE USE]
  conn.createStatement()
  conn.prepareStatement()
  conn.setAutoCommit(false)
  conn.commit() / conn.rollback()
  conn.setSavepoint()
  conn.setTransactionIsolation()
  
[VALIDATION]
  conn.isValid(5)      // ping DB with 5 second timeout → true/false
  conn.isClosed()      // has close() been called?
  
[CLOSE]
  conn.close()
  ↓
  Any uncommitted transactions are rolled back
  PreparedStatement cache cleared
  TCP socket closed
  Database session freed
  Server-side resources released
```

---

## 5.5 Resource Leaks — The Most Dangerous JDBC Bug

**What is a resource leak?**

If you forget to close a `Connection`, `Statement`, or `ResultSet`, that resource stays open indefinitely.

- An unclosed `Connection` keeps a TCP socket open and holds a database session
- After many unclosed connections: "Too many connections" error from database
- After many unclosed `ResultSet`s: cursor leak → database runs out of cursors

**Classic buggy code:**

```java
// BUG: What if executeQuery() throws? Connection and Statement never closed!
public List<Employee> findAll() throws SQLException {
    Connection conn = DriverManager.getConnection(URL, USER, PASS);
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery("SELECT * FROM employees");
    
    List<Employee> list = new ArrayList<>();
    while (rs.next()) {
        list.add(mapRow(rs));
    }
    
    // What if an exception occurs before here?
    rs.close();
    stmt.close();
    conn.close();
    
    return list;
}
```

**Fixed with try-finally (Java pre-7):**

```java
public List<Employee> findAll() throws SQLException {
    Connection conn = null;
    Statement  stmt = null;
    ResultSet  rs   = null;
    
    try {
        conn = DriverManager.getConnection(URL, USER, PASS);
        stmt = conn.createStatement();
        rs   = stmt.executeQuery("SELECT * FROM employees");
        
        List<Employee> list = new ArrayList<>();
        while (rs.next()) {
            list.add(mapRow(rs));
        }
        return list;
        
    } finally {
        // Close in reverse order — each in its own try-catch
        if (rs   != null) try { rs.close();   } catch (SQLException ignored) {}
        if (stmt != null) try { stmt.close(); } catch (SQLException ignored) {}
        if (conn != null) try { conn.close(); } catch (SQLException ignored) {}
    }
}
```

**Modern — try-with-resources (Java 7+, JDBC 4.1+):**

```java
public List<Employee> findAll() throws SQLException {
    List<Employee> list = new ArrayList<>();
    
    // AutoCloseable resources are closed automatically in REVERSE order
    try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
         Statement  stmt = conn.createStatement();
         ResultSet  rs   = stmt.executeQuery("SELECT * FROM employees")) {
        
        while (rs.next()) {
            list.add(mapRow(rs));
        }
    }
    // rs.close(), stmt.close(), conn.close() called automatically
    return list;
}
```

**Why `Connection`, `Statement`, `ResultSet` work with try-with-resources:**

They all implement `java.lang.AutoCloseable`, which has one method: `void close() throws Exception`. The `try-with-resources` syntax calls `close()` automatically when the try block exits, whether normally or via exception.

---

## 5.6 Connection Pooling — Essential for Production

### Why Pooling Exists

Without pooling, every operation creates a new connection:

```
Request 1: open conn (100ms) → query (5ms) → close conn
Request 2: open conn (100ms) → query (5ms) → close conn  
Request 3: open conn (100ms) → query (5ms) → close conn
```

Total time for 3 requests: 315ms. 95% of time wasted on connection overhead.

With pooling:

```
Application start: open 10 connections (once, 1000ms total)

Request 1: get from pool (1ms) → query (5ms) → return to pool
Request 2: get from pool (1ms) → query (5ms) → return to pool
Request 3: get from pool (1ms) → query (5ms) → return to pool
```

Total for 3 requests: 18ms. 

### How Connection Pooling Works Internally

```
Pool Initialization:
┌─────────────────────────────────────────────────────┐
│  Pool (size = 5)                                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│  │ Conn #1  │ │ Conn #2  │ │ Conn #3  │ ...        │
│  │ IDLE     │ │ IDLE     │ │ IDLE     │            │
│  └──────────┘ └──────────┘ └──────────┘            │
└─────────────────────────────────────────────────────┘

Thread 1 requests connection:
┌─────────────────────────────────────────────────────┐
│  Pool                                                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│  │ Conn #1  │ │ Conn #2  │ │ Conn #3  │            │
│  │ IN USE   │ │ IDLE     │ │ IDLE     │            │
│  │ (Thd 1)  │ │          │ │          │            │
│  └──────────┘ └──────────┘ └──────────┘            │
└─────────────────────────────────────────────────────┘

Thread 1 "closes" connection (actually returns to pool):
┌─────────────────────────────────────────────────────┐
│  Pool                                                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│  │ Conn #1  │ │ Conn #2  │ │ Conn #3  │            │
│  │ IDLE     │ │ IDLE     │ │ IDLE     │            │  ← Conn #1 reset and returned
│  │          │ │          │ │          │            │
│  └──────────┘ └──────────┘ └──────────┘            │
└─────────────────────────────────────────────────────┘
```

The "pooled connection" is a **proxy** around the real connection. When you call `conn.close()` on a pooled connection, it doesn't actually close — it resets the connection state and returns it to the pool.

---

## 5.7 HikariCP — The Best Connection Pool

HikariCP is the fastest and most popular Java connection pool. Spring Boot uses it by default.

### Why HikariCP is Fastest

- Uses `ConcurrentBag` — a highly optimized concurrent data structure
- Minimizes lock contention
- Uses direct bytecode manipulation (byte-buddy) to eliminate reflection overhead
- Connection acquisition is lock-free in the happy path
- Benchmarks: 10x faster than DBCP, 3x faster than C3P0

### Complete HikariCP Setup:

```java
package com.jdbc.config;

import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import javax.sql.DataSource;

public class ConnectionPool {
    
    private static HikariDataSource dataSource;
    
    static {
        HikariConfig config = new HikariConfig();
        
        // Essential connection settings
        config.setJdbcUrl("jdbc:mysql://localhost:3306/company?useSSL=false&serverTimezone=UTC&rewriteBatchedStatements=true&cachePrepStmts=true&prepStmtCacheSize=250&prepStmtCacheSqlLimit=2048");
        config.setUsername("app_user");
        config.setPassword("SecurePassword123!");
        config.setDriverClassName("com.mysql.cj.jdbc.Driver"); // Optional in JDBC 4+
        
        // Pool sizing — CRITICAL to get right
        // Rule of thumb: pool size = ((core_count * 2) + effective_spindle_count)
        // For a typical 4-core server with SSD: pool size = 9-10
        config.setMaximumPoolSize(10);    // Max connections in pool
        config.setMinimumIdle(2);         // Min idle connections maintained
        
        // Timeout settings
        config.setConnectionTimeout(30_000);   // Max time to wait for connection from pool: 30s
        config.setIdleTimeout(600_000);        // How long idle connection stays in pool: 10min
        config.setMaxLifetime(1800_000);       // Max connection lifetime: 30min (< DB timeout)
        config.setKeepaliveTime(300_000);      // Send keepalive every 5min
        
        // Connection validation
        config.setConnectionTestQuery("SELECT 1"); // For drivers that don't support isValid()
        config.setValidationTimeout(5000);         // Validation timeout: 5s
        
        // Pool name (useful for monitoring)
        config.setPoolName("CompanyDB-Pool");
        
        // Auto commit setting
        config.setAutoCommit(true);
        
        // Performance: Transaction isolation
        config.setTransactionIsolation("TRANSACTION_READ_COMMITTED");
        
        // Leak detection (logs warning if connection held > 2 minutes)
        config.setLeakDetectionThreshold(120_000);
        
        dataSource = new HikariDataSource(config);
    }
    
    public static DataSource getDataSource() {
        return dataSource;
    }
    
    public static Connection getConnection() throws SQLException {
        return dataSource.getConnection();
    }
    
    public static void shutdown() {
        if (dataSource != null && !dataSource.isClosed()) {
            dataSource.close();
        }
    }
    
    private ConnectionPool() {} // utility class
}
```

### Using the Pool:

```java
// Getting connection from pool — fast! (microseconds vs milliseconds for new connection)
try (Connection conn = ConnectionPool.getConnection()) {
    // use connection
    // calling conn.close() returns it to the pool!
}

// The real connection is NOT closed — it's returned to the pool
// Pool resets: auto-commit, transaction isolation, etc.
```

### Pool Sizing — The Science

Many developers set pool size to 100 "to be safe." This is **wrong** and **harmful.**

**Why large pools HURT performance:**

1. Each connection consumes ~5MB RAM on both client and server
2. Database has finite resources (CPU, memory, connections)
3. Too many concurrent queries → database context switching → slower for everyone
4. HikariCP's documentation: "A smaller pool can be faster than a larger one"

**The HikariCP formula:**
```
pool_size = (core_count × 2) + effective_spindle_count

For 4 CPU cores, 1 disk (SSD counts as 1): 4×2 + 1 = 9
```

For most applications, **10-20 connections** is sufficient. Large web apps with 1000 concurrent users need maybe 20-50 connections (connections are reused rapidly).

### Monitoring HikariCP:

```java
HikariDataSource hikariDS = (HikariDataSource) dataSource;
HikariPoolMXBean poolMXBean = hikariDS.getHikariPoolMXBean();

System.out.println("Active connections: " + poolMXBean.getActiveConnections());
System.out.println("Idle connections: " + poolMXBean.getIdleConnections());
System.out.println("Total connections: " + poolMXBean.getTotalConnections());
System.out.println("Threads awaiting: " + poolMXBean.getThreadsAwaitingConnection());
```

---

## 5.8 Connection Validation and Health Checks

```java
// Check if connection is still valid
// Sends a lightweight ping to database with timeout in seconds
boolean isValid = conn.isValid(5); // 5 second timeout

// Check if connection object is closed
boolean isClosed = conn.isClosed();

// HikariCP does automatic validation:
// - Tests connections before handing them out (isValid or test query)
// - Evicts connections that fail validation
// - Replaces evicted connections with new ones
```

---

## 5.9 SSL/TLS Database Connection

For production, always use encrypted connections.

```java
// MySQL with SSL
String url = "jdbc:mysql://db.production.com:3306/company" +
    "?useSSL=true" +
    "&requireSSL=true" +
    "&trustCertificateKeyStoreUrl=file:path/to/truststore.jks" +
    "&trustCertificateKeyStorePassword=truststorepass" +
    "&clientCertificateKeyStoreUrl=file:path/to/keystore.jks" +
    "&clientCertificateKeyStorePassword=keystorepass";

// Or with Amazon RDS SSL (trusts RDS CA):
String rdsUrl = "jdbc:mysql://mydb.xxxxx.us-east-1.rds.amazonaws.com:3306/company" +
    "?useSSL=true" +
    "&trustServerCertificate=false" +
    "&sslMode=REQUIRED";
```

---

<a name="section-6"></a>
# SECTION 6 — STATEMENTS — DEEP DIVE

---

## 6.1 The Three Types of Statements

JDBC provides three statement interfaces:

| Interface | Purpose | When to Use |
|---|---|---|
| `Statement` | Execute static SQL (no parameters) | DDL, one-time queries, dynamic queries you build in code |
| `PreparedStatement` | Precompiled SQL with parameters | **Default choice** — use for all DML with user input |
| `CallableStatement` | Execute stored procedures | When calling DB stored procedures/functions |

---

## 6.2 Statement — The Basic Statement

### What it is:
A `Statement` executes a complete SQL string as-is. No parameters, no precompilation.

### How it works internally:

```
Every time you call stmt.executeQuery(sql):
1. The full SQL string is sent to the database server
2. Database parses the SQL (syntax check)
3. Database compiles the SQL (query plan generation)
4. Database executes the query
5. Results are sent back
```

The key: **every call = parse + compile + execute.** No caching.

### Code Example:

```java
try (Connection conn = ConnectionPool.getConnection();
     Statement stmt = conn.createStatement()) {
    
    // executeQuery — for SELECT
    ResultSet rs = stmt.executeQuery("SELECT * FROM employees ORDER BY name");
    
    // executeUpdate — for INSERT, UPDATE, DELETE, DDL
    int rowsAffected = stmt.executeUpdate(
        "UPDATE employees SET salary = salary * 1.10 WHERE department = 'Engineering'"
    );
    System.out.println("Rows updated: " + rowsAffected);
    
    // execute — for when you don't know if it returns a ResultSet
    boolean hasResultSet = stmt.execute("SELECT * FROM employees");
    if (hasResultSet) {
        ResultSet results = stmt.getResultSet();
    } else {
        int count = stmt.getUpdateCount();
    }
    
    // DDL
    stmt.executeUpdate("CREATE TABLE temp_data (id INT, value VARCHAR(100))");
}
```

### Statement Configuration:

```java
Statement stmt = conn.createStatement();

// Query timeout: if query takes longer than 30 seconds, throw SQLException
stmt.setQueryTimeout(30);

// Fetch size: how many rows to fetch per network round trip
stmt.setFetchSize(100);

// Max rows: stop after 1000 rows even if more exist
stmt.setMaxRows(1000);

// Max field size: limit returned data per column (for large strings/blobs)
stmt.setMaxFieldSize(10000); // 10KB max per field
```

### When to Use Statement:

1. DDL operations (CREATE, ALTER, DROP) — no parameters needed
2. One-time queries with no user input (admin scripts, migrations)
3. Dynamic queries where the full SQL is built programmatically (with caution)

### When NOT to Use Statement:

1. **NEVER** for queries with user input — SQL injection risk
2. Not for repeated queries (performance: no precompilation caching)

---

## 6.3 PreparedStatement — The Industry Standard

### Why PreparedStatement Exists

Consider this code:

```java
// DANGER: SQL Injection vulnerability!
String name = request.getParameter("name"); // Could be: "'; DROP TABLE employees; --"
String sql = "SELECT * FROM employees WHERE name = '" + name + "'";
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery(sql);

// If name = "'; DROP TABLE employees; --"
// SQL becomes: SELECT * FROM employees WHERE name = ''; DROP TABLE employees; --'
// Database executes BOTH statements! Table destroyed!
```

PreparedStatement solves this with **parameterized queries.**

### How PreparedStatement Works Internally

```
// You write:
PreparedStatement ps = conn.prepareStatement("SELECT * FROM employees WHERE name = ?");

// Step 1: PREPARE phase (happens at prepareStatement() call)
// SQL sent to database: "SELECT * FROM employees WHERE name = ?"
// Database parses and compiles this query template
// Database assigns a statement handle (e.g., stmt_id = 42)
// Query plan is cached on the database server

// Step 2: BIND phase (happens at ps.setString(1, "Ravi Kumar"))
// Parameter value sent to database: param_1 = "Ravi Kumar"
// Parameters are sent separately from SQL — they CANNOT break the SQL structure

// Step 3: EXECUTE phase (happens at ps.executeQuery())
// Database combines cached plan with bound parameters
// Executes and returns results

// Step 4: REUSE (on subsequent calls)
// SQL is NOT re-parsed (uses cached plan)
// Only parameter binding and execution happen
// 50-70% faster than Statement for repeated queries
```

**The Critical Security Insight:** Because parameters are sent separately from the SQL text, they are treated as DATA, not as SQL code. Even if a user enters `'; DROP TABLE employees; --`, it's passed as the VALUE of the `name` parameter — the database searches for an employee literally named `'; DROP TABLE employees; --`. The injection attack is impossible.

### Complete PreparedStatement Example:

```java
public class PreparedStatementDemo {
    
    // SELECT with parameters
    public static Employee findById(Connection conn, int id) throws SQLException {
        String sql = "SELECT id, name, department, salary, hire_date FROM employees WHERE id = ?";
        
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);           // Bind parameter 1 (? positions are 1-indexed)
            
            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    return new Employee(
                        rs.getInt("id"),
                        rs.getString("name"),
                        rs.getString("department"),
                        rs.getDouble("salary"),
                        rs.getDate("hire_date")
                    );
                }
                return null; // Not found
            }
        }
    }
    
    // INSERT with return of generated key
    public static int insertEmployee(Connection conn, Employee emp) throws SQLException {
        String sql = "INSERT INTO employees (name, department, salary, hire_date, email) VALUES (?, ?, ?, ?, ?)";
        
        try (PreparedStatement ps = conn.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            ps.setString(1, emp.getName());
            ps.setString(2, emp.getDepartment());
            ps.setDouble(3, emp.getSalary());
            ps.setDate(4, new java.sql.Date(emp.getHireDate().getTime()));
            ps.setString(5, emp.getEmail());
            
            int rowsInserted = ps.executeUpdate();
            if (rowsInserted == 0) throw new SQLException("Insert failed, no rows affected");
            
            try (ResultSet generatedKeys = ps.getGeneratedKeys()) {
                if (generatedKeys.next()) {
                    return generatedKeys.getInt(1); // Return generated ID
                }
                throw new SQLException("Insert failed, no ID obtained");
            }
        }
    }
    
    // UPDATE
    public static int updateSalary(Connection conn, int id, double newSalary) throws SQLException {
        String sql = "UPDATE employees SET salary = ? WHERE id = ?";
        
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setDouble(1, newSalary);
            ps.setInt(2, id);
            return ps.executeUpdate(); // Returns rows affected
        }
    }
    
    // DELETE
    public static int deleteEmployee(Connection conn, int id) throws SQLException {
        try (PreparedStatement ps = conn.prepareStatement(
                "DELETE FROM employees WHERE id = ?")) {
            ps.setInt(1, id);
            return ps.executeUpdate();
        }
    }
}
```

### All setXxx() Methods:

```java
PreparedStatement ps = conn.prepareStatement(sql);

// Numeric types
ps.setInt(1, 42);
ps.setLong(2, 1234567890L);
ps.setDouble(3, 3.14159);
ps.setFloat(4, 2.71f);
ps.setShort(5, (short)100);
ps.setByte(6, (byte)10);
ps.setBigDecimal(7, new BigDecimal("9999.99"));

// String types
ps.setString(1, "Hello");
ps.setNString(2, "Héllo");  // For NVARCHAR (Unicode)

// Date/Time types
ps.setDate(1, java.sql.Date.valueOf("2024-01-15"));
ps.setTime(2, java.sql.Time.valueOf("09:30:00"));
ps.setTimestamp(3, java.sql.Timestamp.valueOf("2024-01-15 09:30:00"));

// Java 8 date/time (JDBC 4.2+)
ps.setObject(1, LocalDate.of(2024, 1, 15));
ps.setObject(2, LocalDateTime.now());

// Boolean
ps.setBoolean(1, true);

// NULL values
ps.setNull(1, Types.INTEGER);
ps.setNull(2, Types.VARCHAR);

// Object (JDBC figures out the type)
ps.setObject(1, someObject);

// Binary
ps.setBytes(1, byteArray);
ps.setBinaryStream(2, inputStream, fileSize);
ps.setBlob(3, blobObject);

// Character/text
ps.setCharacterStream(1, reader, textLength);
ps.setClob(2, clobObject);
```

### Reusing PreparedStatement — Performance Pattern:

```java
// WRONG: Creating new PreparedStatement in every iteration (wastes precompilation benefit)
for (Employee emp : employees) {
    PreparedStatement ps = conn.prepareStatement("INSERT INTO employees ... VALUES (?,?,?)");
    ps.setString(1, emp.getName());
    // ...
    ps.executeUpdate();
    ps.close(); // Creates new PS each time!
}

// RIGHT: Create once, reuse
try (PreparedStatement ps = conn.prepareStatement("INSERT INTO employees ... VALUES (?,?,?)")) {
    for (Employee emp : employees) {
        ps.setString(1, emp.getName());
        ps.setString(2, emp.getDepartment());
        ps.setDouble(3, emp.getSalary());
        ps.executeUpdate();
        ps.clearParameters(); // Clear for next iteration
    }
}
```

---

## 6.4 CallableStatement — Stored Procedures

### When and Why

Stored procedures are pre-written SQL programs stored in the database. `CallableStatement` calls them.

**Use stored procedures when:**
- Complex business logic needs to run close to data (performance)
- Multiple operations need to be atomic at the database level
- Legacy systems have business logic in stored procedures
- Reducing network round-trips for complex multi-step operations

### Syntax: `{call procedure_name(?, ?, ?)}` — JDBC escape syntax

```java
// Create stored procedures first in MySQL:
```

```sql
-- Procedure 1: IN parameter only
CREATE PROCEDURE GetEmployeesByDepartment(IN dept VARCHAR(100))
BEGIN
    SELECT id, name, salary FROM employees WHERE department = dept ORDER BY salary DESC;
END;

-- Procedure 2: OUT parameter
CREATE PROCEDURE GetDepartmentStats(
    IN  dept_name  VARCHAR(100),
    OUT emp_count  INT,
    OUT avg_salary DECIMAL(10,2),
    OUT max_salary DECIMAL(10,2)
)
BEGIN
    SELECT COUNT(*), AVG(salary), MAX(salary)
    INTO emp_count, avg_salary, max_salary
    FROM employees
    WHERE department = dept_name;
END;

-- Procedure 3: INOUT parameter
CREATE PROCEDURE ApplyRaise(
    IN     dept_name  VARCHAR(100),
    INOUT  raise_pct  DECIMAL(5,2)  -- input: requested %; output: actual % applied
)
BEGIN
    -- Business rule: max raise is 15%
    IF raise_pct > 15.0 THEN
        SET raise_pct = 15.0;
    END IF;
    
    UPDATE employees SET salary = salary * (1 + raise_pct/100)
    WHERE department = dept_name;
END;
```

```java
// Java CallableStatement code:

// Example 1: IN parameter only
public static void getByDepartment(Connection conn, String dept) throws SQLException {
    try (CallableStatement cs = conn.prepareCall("{call GetEmployeesByDepartment(?)}")) {
        cs.setString(1, dept);  // IN parameter
        
        try (ResultSet rs = cs.executeQuery()) {
            while (rs.next()) {
                System.out.printf("%-5d %-20s %10.2f%n",
                    rs.getInt("id"), rs.getString("name"), rs.getDouble("salary"));
            }
        }
    }
}

// Example 2: OUT parameters
public static void getDeptStats(Connection conn, String dept) throws SQLException {
    try (CallableStatement cs = conn.prepareCall("{call GetDepartmentStats(?, ?, ?, ?)}")) {
        // Set IN parameter
        cs.setString(1, dept);
        
        // Register OUT parameters — must specify SQL type
        cs.registerOutParameter(2, Types.INTEGER);         // emp_count
        cs.registerOutParameter(3, Types.DECIMAL);         // avg_salary
        cs.registerOutParameter(4, Types.DECIMAL);         // max_salary
        
        cs.execute(); // Execute the procedure
        
        // Retrieve OUT parameter values
        int count    = cs.getInt(2);
        double avg   = cs.getDouble(3);
        double max   = cs.getDouble(4);
        
        System.out.printf("Department: %s%n", dept);
        System.out.printf("  Employees: %d%n", count);
        System.out.printf("  Avg Salary: %.2f%n", avg);
        System.out.printf("  Max Salary: %.2f%n", max);
    }
}

// Example 3: INOUT parameter
public static double applyRaise(Connection conn, String dept, double requestedPct) throws SQLException {
    try (CallableStatement cs = conn.prepareCall("{call ApplyRaise(?, ?)}")) {
        cs.setString(1, dept);
        cs.setDouble(2, requestedPct);             // INOUT: set input value
        cs.registerOutParameter(2, Types.DECIMAL); // INOUT: also register as OUT
        
        cs.execute();
        
        return cs.getDouble(2); // Get output value (actual percentage applied)
    }
}
```

### Named Parameters (JDBC 3.0+):

```java
// Alternative: use parameter names instead of positions
try (CallableStatement cs = conn.prepareCall("{call GetDepartmentStats(:dept, :count, :avg, :max)}")) {
    cs.setString("dept", "Engineering");
    cs.registerOutParameter("count", Types.INTEGER);
    cs.registerOutParameter("avg", Types.DECIMAL);
    cs.registerOutParameter("max", Types.DECIMAL);
    cs.execute();
    System.out.println("Count: " + cs.getInt("count"));
}
```

---

## 6.5 Execute Methods — Detailed Comparison

### executeQuery() — for SELECT

```java
ResultSet rs = stmt.executeQuery("SELECT * FROM employees");
// Returns: ResultSet (never null, even if no rows)
// Throws: SQLException if the query is not a SELECT
```

### executeUpdate() — for DML and DDL

```java
int rowsAffected = stmt.executeUpdate("UPDATE employees SET salary = 90000 WHERE id = 1");
// Returns: int — number of rows affected
// For DDL (CREATE, DROP, ALTER): returns 0
// Throws: SQLException if used with SELECT
```

### execute() — for unknown return type

```java
boolean hasResultSet = stmt.execute("SELECT * FROM employees");
// Returns: true if result is a ResultSet, false if it's an update count or nothing

if (hasResultSet) {
    ResultSet rs = stmt.getResultSet();
    // process rs...
} else {
    int updateCount = stmt.getUpdateCount();
    // -1 means no more results
}

// For stored procedures that return multiple result sets:
boolean hasMore = stmt.execute("{call GetAllReports()}");
while (hasMore) {
    ResultSet rs = stmt.getResultSet();
    // process this result set...
    hasMore = stmt.getMoreResults();
}
```

### executeBatch() — for batch operations

```java
// Covered in detail in Section 9
int[] counts = stmt.executeBatch();
// Returns array of update counts, one per batch entry
```

---

## 6.6 SQL Injection — Detailed Understanding

### What is SQL Injection?

SQL injection occurs when user-provided data is interpolated directly into SQL strings, allowing attackers to modify the SQL structure.

### Attack Scenarios:

**Scenario 1: Authentication Bypass**

```java
// Vulnerable login
String sql = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'";

// Attacker enters:
// username: admin' --
// password: anything

// SQL becomes:
// SELECT * FROM users WHERE username = 'admin' --' AND password = 'anything'
// The -- comments out the password check!
// Returns admin user without knowing the password!
```

**Scenario 2: Data Extraction**

```java
// Vulnerable product search
String sql = "SELECT * FROM products WHERE category = '" + category + "'";

// Attacker enters:
// category: toys' UNION SELECT id, username, password, email FROM users --

// SQL becomes:
// SELECT * FROM products WHERE category = 'toys' 
// UNION SELECT id, username, password, email FROM users --'
// Returns ALL user data!
```

**Scenario 3: Destructive Attack**

```java
// Vulnerable search
String sql = "SELECT * FROM employees WHERE name = '" + name + "'";

// Attacker enters:
// name: '; DROP TABLE employees; --

// SQL becomes:
// SELECT * FROM employees WHERE name = ''; DROP TABLE employees; --'
// Deletes the entire employees table!
```

### Prevention with PreparedStatement:

```java
// Safe version
PreparedStatement ps = conn.prepareStatement(
    "SELECT * FROM users WHERE username = ? AND password = ?"
);
ps.setString(1, username);    // Treated as DATA, not SQL
ps.setString(2, password);    // No matter what the user enters, it's just a string value

// Even if attacker enters: admin' --
// The query becomes: WHERE username = 'admin'' --' AND password = '...'
// (The single quote is escaped)
// No rows match → login fails → attack prevented
```

### Other SQL Injection Prevention Techniques:

```java
// 1. Input validation (defense in depth, not primary defense)
if (!name.matches("[a-zA-Z ]+")) {
    throw new IllegalArgumentException("Invalid name");
}

// 2. Stored procedures with proper parameterization
CallableStatement cs = conn.prepareCall("{call FindEmployee(?)}");
cs.setString(1, name); // Still needs parameterization!

// 3. Principle of least privilege
// App user has SELECT only → even if SQL injection occurs, attacker can't DROP tables

// 4. Web Application Firewall (WAF) — additional layer

// NEVER: blacklisting characters like ' ; -- 
// Attackers can encode around blacklists (URL encoding, hex encoding, etc.)
```

---

<a name="section-7"></a>
# SECTION 7 — RESULTSET — DEEP DIVE

---

## 7.1 What is ResultSet?

A `ResultSet` is a Java object that represents the result of a database query. It maintains a **cursor** that points to rows in the result.

### The Cursor Concept:

```
Initial state: cursor is BEFORE the first row
  ↓ rs.next() 
Row 1: id=1, name="Ravi Kumar", salary=85000
  ↓ rs.next()
Row 2: id=2, name="Priya Sharma", salary=65000
  ↓ rs.next()
Row 3: id=3, name="Amit Patel", salary=90000
  ↓ rs.next() returns false
No more rows — cursor is AFTER the last row
```

### Important: ResultSet is NOT a collection in memory (by default)

By default, MySQL's JDBC driver fetches all rows into memory when `executeQuery()` returns. But for large result sets, you can use **streaming** (discussed later).

---

## 7.2 ResultSet Types

When creating a Statement, you can specify ResultSet type and concurrency:

```java
Statement stmt = conn.createStatement(
    ResultSet.TYPE_SCROLL_INSENSITIVE,    // ResultSet type
    ResultSet.CONCUR_READ_ONLY            // Concurrency
);
```

### ResultSet Types:

| Type | Description | Performance |
|---|---|---|
| `TYPE_FORWARD_ONLY` | Can only move forward with `next()` | Fastest (default) |
| `TYPE_SCROLL_INSENSITIVE` | Can scroll in any direction; doesn't reflect DB changes | Moderate |
| `TYPE_SCROLL_SENSITIVE` | Can scroll; reflects live DB changes | Slowest |

### Concurrency Modes:

| Mode | Description |
|---|---|
| `CONCUR_READ_ONLY` | Cannot update rows through ResultSet (default) |
| `CONCUR_UPDATABLE` | Can update rows directly through ResultSet |

---

## 7.3 Navigation Methods

```java
// Forward-only methods (TYPE_FORWARD_ONLY)
boolean hasNext = rs.next();     // Move to next row; returns false when no more rows

// Scrollable methods (TYPE_SCROLL_INSENSITIVE or SENSITIVE)
boolean hasPrev  = rs.previous();          // Move to previous row
boolean toFirst  = rs.first();             // Move to first row
boolean toLast   = rs.last();              // Move to last row
rs.beforeFirst();                          // Move before first row (reset position)
rs.afterLast();                            // Move after last row

boolean moved    = rs.absolute(3);         // Move to row 3 (absolute position)
boolean moved2   = rs.absolute(-1);        // Move to last row (negative = from end)
boolean moved3   = rs.relative(2);         // Move 2 rows forward from current
boolean moved4   = rs.relative(-1);        // Move 1 row backward

int rowNum       = rs.getRow();            // Get current row number (1-based, 0 = before first)
boolean atFirst  = rs.isFirst();
boolean atLast   = rs.isLast();
boolean before   = rs.isBeforeFirst();
boolean after    = rs.isAfterFirst();
```

---

## 7.4 Data Retrieval Methods — All Variants

```java
while (rs.next()) {
    // By column NAME (recommended — more readable, less fragile)
    int    id         = rs.getInt("id");
    String name       = rs.getString("name");
    double salary     = rs.getDouble("salary");
    boolean active    = rs.getBoolean("active");
    
    // By column INDEX (1-based, faster but fragile if column order changes)
    int    id2        = rs.getInt(1);
    String name2      = rs.getString(2);
    
    // Date and Time
    java.sql.Date    hireDate  = rs.getDate("hire_date");
    java.sql.Time    startTime = rs.getTime("start_time");
    java.sql.Timestamp created = rs.getTimestamp("created_at");
    
    // Convert to Java 8 date/time (recommended)
    LocalDate   localDate = hireDate.toLocalDate();
    LocalDateTime localDT = created.toLocalDateTime();
    
    // Null handling — CRITICAL
    double salary2 = rs.getDouble("salary");
    if (rs.wasNull()) {
        // salary column was NULL in database — getDouble returned 0.0
        System.out.println("Salary is NULL");
    }
    
    // For nullable primitives, use getObject
    Object salaryObj = rs.getObject("salary");
    if (salaryObj == null) {
        System.out.println("Salary is NULL");
    }
    
    // Large objects
    Blob   photo     = rs.getBlob("photo");
    Clob   bio       = rs.getClob("bio");
    byte[] photoBytes = rs.getBytes("photo");
    
    // Any type as Object
    Object obj = rs.getObject("some_column");
}
```

### The Null Trap — Most Common Bug:

```java
// BUG: rs.getInt() returns 0 for NULL, NOT a Java null
int salary = rs.getInt("salary"); // Returns 0 if salary is NULL in DB
// You have no way to distinguish "salary is 0" from "salary is NULL"!

// CORRECT for nullable primitive columns:
int salary = rs.getInt("salary");
boolean wasNull = rs.wasNull(); // Call IMMEDIATELY after getInt()

// OR use getObject and cast:
Integer salaryObj = (Integer) rs.getObject("salary");
if (salaryObj == null) {
    // Actually NULL in database
}

// For JPA-like mapping, always use wrapper types for nullable columns:
// Integer instead of int, Double instead of double, etc.
```

---

## 7.5 ResultSetMetaData — Dynamic Column Information

```java
ResultSet rs = stmt.executeQuery("SELECT * FROM employees");
ResultSetMetaData meta = rs.getMetaData();

int columnCount = meta.getColumnCount();
System.out.println("Number of columns: " + columnCount);

for (int i = 1; i <= columnCount; i++) {
    System.out.println("Column " + i + ":");
    System.out.println("  Name: "          + meta.getColumnName(i));
    System.out.println("  Label: "         + meta.getColumnLabel(i));  // Alias if AS is used
    System.out.println("  Type: "          + meta.getColumnTypeName(i));
    System.out.println("  Java Type: "     + meta.getColumnClassName(i));
    System.out.println("  Nullable: "      + meta.isNullable(i)); // 0=NO, 1=YES, 2=UNKNOWN
    System.out.println("  Display Size: "  + meta.getColumnDisplaySize(i));
    System.out.println("  Precision: "     + meta.getPrecision(i));
    System.out.println("  Scale: "         + meta.getScale(i));
    System.out.println("  Auto Increment: "+ meta.isAutoIncrement(i));
    System.out.println("  Searchable: "    + meta.isSearchable(i));
}
```

**Use case:** Building dynamic result mappers, generic CSV exporters, or query tools.

```java
// Generic result set to List<Map<String, Object>> converter
public static List<Map<String, Object>> resultSetToList(ResultSet rs) throws SQLException {
    ResultSetMetaData meta = rs.getMetaData();
    int cols = meta.getColumnCount();
    List<String> columnNames = new ArrayList<>();
    
    for (int i = 1; i <= cols; i++) {
        columnNames.add(meta.getColumnLabel(i));
    }
    
    List<Map<String, Object>> rows = new ArrayList<>();
    while (rs.next()) {
        Map<String, Object> row = new LinkedHashMap<>();
        for (int i = 1; i <= cols; i++) {
            row.put(columnNames.get(i-1), rs.getObject(i));
        }
        rows.add(row);
    }
    return rows;
}
```

---

## 7.6 DatabaseMetaData — Database Introspection

```java
DatabaseMetaData dbMeta = conn.getMetaData();

// Database information
System.out.println("DB: "     + dbMeta.getDatabaseProductName());
System.out.println("Version: "+ dbMeta.getDatabaseProductVersion());
System.out.println("Driver: " + dbMeta.getDriverName());
System.out.println("URL: "    + dbMeta.getURL());
System.out.println("User: "   + dbMeta.getUserName());

// Capability checks
System.out.println("Batch updates supported: " + dbMeta.supportsBatchUpdates());
System.out.println("Stored procedures: "       + dbMeta.supportsStoredProcedures());
System.out.println("Transactions: "            + dbMeta.supportsTransactions());
System.out.println("Savepoints: "              + dbMeta.supportsSavepoints());

// Schema exploration
ResultSet tables = dbMeta.getTables("company", null, "%", new String[]{"TABLE"});
while (tables.next()) {
    System.out.println("Table: " + tables.getString("TABLE_NAME"));
}

// Column information for a specific table
ResultSet columns = dbMeta.getColumns("company", null, "employees", "%");
while (columns.next()) {
    System.out.printf("%-20s %-15s %-5s%n",
        columns.getString("COLUMN_NAME"),
        columns.getString("TYPE_NAME"),
        columns.getString("NULLABLE").equals("1") ? "NULL" : "NOT NULL"
    );
}

// Primary key information
ResultSet pks = dbMeta.getPrimaryKeys("company", null, "employees");
while (pks.next()) {
    System.out.println("PK: " + pks.getString("COLUMN_NAME"));
}

// Foreign keys
ResultSet fks = dbMeta.getImportedKeys("company", null, "employees");
while (fks.next()) {
    System.out.printf("FK: %s → %s.%s%n",
        fks.getString("FKCOLUMN_NAME"),
        fks.getString("PKTABLE_NAME"),
        fks.getString("PKCOLUMN_NAME")
    );
}
```

**Use cases:** Schema validation tools, ORM tools, migration scripts, database documentation generators.

---

## 7.7 Streaming Large ResultSets — Memory Management

By default, MySQL JDBC fetches ALL rows into memory before returning the ResultSet.

**Problem:** SELECT of 10 million rows → all 10 million loaded into JVM heap → OutOfMemoryError.

**Solution: Streaming ResultSet**

```java
// FOR MYSQL: Use this specific combination to enable streaming
Statement stmt = conn.createStatement(
    ResultSet.TYPE_FORWARD_ONLY,     // Must be forward-only
    ResultSet.CONCUR_READ_ONLY       // Must be read-only
);
stmt.setFetchSize(Integer.MIN_VALUE); // Magic value that enables MySQL streaming
// MySQL Connector/J uses MIN_VALUE as a special flag, not an actual fetch size

ResultSet rs = stmt.executeQuery("SELECT * FROM large_table"); // Returns immediately
while (rs.next()) {
    // Rows are fetched one at a time from the network
    // Memory usage: constant regardless of table size
    processRow(rs);
}
// WARNING: While streaming, you CANNOT use the same Connection for other queries
// The connection is "locked" to this streaming ResultSet until it's closed

// FOR POSTGRESQL: Use proper fetch size
conn.setAutoCommit(false); // Required for PostgreSQL cursor-based streaming
stmt.setFetchSize(1000);   // Fetch 1000 rows per round-trip
ResultSet rs2 = stmt.executeQuery("SELECT * FROM large_table");
// PostgreSQL uses server-side cursors internally
```

### Fetch Size Tuning:

```java
// setFetchSize controls how many rows are fetched per network round-trip

stmt.setFetchSize(10);    // 10 rows/trip: many trips, low memory
stmt.setFetchSize(100);   // 100 rows/trip: balanced (often optimal)
stmt.setFetchSize(1000);  // 1000 rows/trip: fewer trips, more memory
stmt.setFetchSize(0);     // Default: driver decides (often all rows)

// Rule of thumb: fetchSize = 100-500 for typical processing
// Smaller for memory-constrained environments
// Larger for fast processing with ample memory
```

---

## 7.8 Updatable ResultSet

You can update database rows directly through a ResultSet (less common, but useful):

```java
Statement stmt = conn.createStatement(
    ResultSet.TYPE_SCROLL_SENSITIVE,
    ResultSet.CONCUR_UPDATABLE      // Enable updates
);

ResultSet rs = stmt.executeQuery("SELECT id, name, salary FROM employees");

while (rs.next()) {
    if ("Engineering".equals(rs.getString("department"))) {
        rs.updateDouble("salary", rs.getDouble("salary") * 1.10); // 10% raise
        rs.updateRow(); // Commits this row's update to database
    }
}

// Insert a new row via ResultSet
rs.moveToInsertRow();    // Move cursor to special "insert row"
rs.updateString("name", "New Employee");
rs.updateString("department", "Engineering");
rs.updateDouble("salary", 75000.0);
rs.insertRow();          // Insert into database
rs.moveToCurrentRow();   // Return to previous cursor position
```

**Caution:** Updatable ResultSets are rarely used. Prefer PreparedStatement for updates.

---

<a name="section-8"></a>
# SECTION 8 — TRANSACTIONS

---

## 8.1 What is a Transaction?

A **transaction** is a sequence of one or more database operations that are treated as a single unit of work. Either all operations succeed (commit) or all fail (rollback).

### The Bank Transfer Example:

```
TRANSFER ₹50,000 from Account A to Account B

Operation 1: UPDATE accounts SET balance = balance - 50000 WHERE id = 'A'
Operation 2: UPDATE accounts SET balance = balance + 50000 WHERE id = 'B'

If Operation 1 succeeds but Operation 2 fails (server crash, network error):
- Without transactions: Money disappears! A is debited, B is not credited.
- With transactions: Rollback undoes Operation 1. No money lost.
```

---

## 8.2 Auto-Commit — The Default Trap

By default, JDBC has **auto-commit = true**.

This means **every SQL statement is its own transaction** — automatically committed after execution.

```java
// Default behavior — auto-commit ON
conn.setAutoCommit(true); // default

stmt.executeUpdate("UPDATE accounts SET balance = balance - 50000 WHERE id = 'A'");
// AUTO COMMITTED immediately!

stmt.executeUpdate("UPDATE accounts SET balance = balance + 50000 WHERE id = 'B'");
// AUTO COMMITTED immediately!

// If the second fails, the first is already committed. Money gone!
```

**Fix: Disable auto-commit for multi-statement transactions:**

```java
conn.setAutoCommit(false); // Begin transaction management

try {
    stmt.executeUpdate("UPDATE accounts SET balance = balance - 50000 WHERE id = 'A'");
    stmt.executeUpdate("UPDATE accounts SET balance = balance + 50000 WHERE id = 'B'");
    conn.commit(); // Both succeed → commit both
    
} catch (SQLException e) {
    conn.rollback(); // Either failed → undo everything
    throw e;
}
```

---

## 8.3 Complete Transaction Pattern — Production Ready

```java
public class TransactionDemo {
    
    public static void transferMoney(int fromAccountId, int toAccountId, double amount) 
            throws SQLException {
        
        try (Connection conn = ConnectionPool.getConnection()) {
            conn.setAutoCommit(false); // Start transaction
            
            try {
                // Verify source has sufficient balance (with row-level lock)
                double balance = getBalanceForUpdate(conn, fromAccountId);
                if (balance < amount) {
                    throw new InsufficientFundsException(
                        "Balance " + balance + " < required " + amount
                    );
                }
                
                // Debit source
                debitAccount(conn, fromAccountId, amount);
                
                // Credit destination
                creditAccount(conn, toAccountId, amount);
                
                // Record transaction log
                logTransaction(conn, fromAccountId, toAccountId, amount);
                
                conn.commit(); // All succeeded → commit
                System.out.println("Transfer successful");
                
            } catch (SQLException | InsufficientFundsException e) {
                conn.rollback(); // Any failure → undo all
                System.err.println("Transfer failed, rolled back: " + e.getMessage());
                throw e; // Re-throw for caller
            }
        }
        // Connection auto-returned to pool
    }
    
    private static double getBalanceForUpdate(Connection conn, int accountId) throws SQLException {
        // SELECT ... FOR UPDATE: locks the row to prevent concurrent modification
        String sql = "SELECT balance FROM accounts WHERE id = ? FOR UPDATE";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, accountId);
            try (ResultSet rs = ps.executeQuery()) {
                if (!rs.next()) throw new SQLException("Account not found: " + accountId);
                return rs.getDouble("balance");
            }
        }
    }
    
    private static void debitAccount(Connection conn, int accountId, double amount) 
            throws SQLException {
        String sql = "UPDATE accounts SET balance = balance - ? WHERE id = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setDouble(1, amount);
            ps.setInt(2, accountId);
            int rows = ps.executeUpdate();
            if (rows == 0) throw new SQLException("Account not found for debit: " + accountId);
        }
    }
    
    private static void creditAccount(Connection conn, int accountId, double amount) 
            throws SQLException {
        String sql = "UPDATE accounts SET balance = balance + ? WHERE id = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setDouble(1, amount);
            ps.setInt(2, accountId);
            int rows = ps.executeUpdate();
            if (rows == 0) throw new SQLException("Account not found for credit: " + accountId);
        }
    }
}
```

---

## 8.4 Isolation Levels — JDBC Control

```java
// Available constants in java.sql.Connection:
Connection.TRANSACTION_NONE             // No transactions
Connection.TRANSACTION_READ_UNCOMMITTED // Lowest — allows dirty reads
Connection.TRANSACTION_READ_COMMITTED   // Default in most databases
Connection.TRANSACTION_REPEATABLE_READ  // MySQL default
Connection.TRANSACTION_SERIALIZABLE     // Highest — slowest

// Set isolation level (BEFORE starting transaction)
conn.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);

// Get current isolation level
int level = conn.getTransactionIsolation();
```

### Choosing the Right Isolation Level:

| Scenario | Recommended Level | Reason |
|---|---|---|
| Reports, analytics | READ_COMMITTED | Some inconsistency acceptable, performance important |
| E-commerce orders | READ_COMMITTED | Balance between consistency and concurrency |
| Banking, financial | REPEATABLE_READ or SERIALIZABLE | Data accuracy critical |
| Inventory (stock check + update) | SERIALIZABLE | Prevent phantom reads causing overselling |
| Audit log reading | READ_UNCOMMITTED | Performance max, absolute consistency not needed |

---

## 8.5 Savepoints — Partial Rollbacks

Savepoints let you roll back to a specific point in a transaction, not necessarily the beginning.

```java
conn.setAutoCommit(false);
Savepoint sp1 = null;
Savepoint sp2 = null;

try {
    // Step 1: Create order header
    int orderId = createOrder(conn, customerId);
    sp1 = conn.setSavepoint("after_order_header");
    
    // Step 2: Add order items
    addOrderItems(conn, orderId, items);
    sp2 = conn.setSavepoint("after_order_items");
    
    // Step 3: Process payment (may fail)
    try {
        processPayment(conn, orderId, paymentDetails);
        conn.commit(); // Everything succeeded
        
    } catch (PaymentException e) {
        // Payment failed — roll back to after_order_items
        // Keep order and items, but remove payment record
        conn.rollback(sp2);
        // Mark order as "payment_pending"
        markOrderPending(conn, orderId);
        conn.commit(); // Commit with pending status
    }
    
} catch (SQLException e) {
    conn.rollback(); // Roll back everything
    throw e;
}
```

---

## 8.6 Distributed Transactions — XA

XA transactions span multiple databases or resources (DB + message queue + etc.).

```java
// XA requires XADataSource and XAConnection
import javax.sql.XAConnection;
import javax.sql.XADataSource;
import javax.transaction.xa.XAResource;
import javax.transaction.xa.Xid;

// Typical usage with a JTA transaction manager (like Atomikos or Narayana)
// Not usually done manually — frameworks handle this

// Conceptual 2-phase commit:
// Phase 1 — Prepare: Ask all resources "Can you commit?"
// Phase 2 — Commit: If all say yes, tell all to commit

// Used in: microservices with saga pattern alternatives,
// enterprise systems spanning multiple databases,
// JMS + JDBC combined transactions
```

**Interview note:** Raw XA transactions are rarely written manually. Spring's `@Transactional` + JTA transaction manager handles this. Know the concept (2PC) and why it's problematic (distributed locks, coordinator failure).

---

## 8.7 Deadlocks

A deadlock occurs when two transactions each hold a lock the other needs.

```
Transaction 1:                    Transaction 2:
LOCK accounts WHERE id = 1        LOCK accounts WHERE id = 2
(waiting for id = 2...)           (waiting for id = 1...)
          ↓                                ↓
      DEADLOCK — both wait forever
```

**MySQL detects deadlocks** and kills the "lighter" transaction (fewer locks), which gets `SQLException` with error code `1213`.

**JDBC deadlock handling:**

```java
int maxRetries = 3;
int attempt = 0;

while (attempt < maxRetries) {
    try (Connection conn = ConnectionPool.getConnection()) {
        conn.setAutoCommit(false);
        try {
            doTransfer(conn); // May deadlock
            conn.commit();
            break; // Success — exit retry loop
            
        } catch (SQLException e) {
            conn.rollback();
            if (e.getErrorCode() == 1213 && attempt < maxRetries - 1) {
                // Deadlock detected — retry
                attempt++;
                Thread.sleep(100 * attempt); // Exponential backoff
                continue;
            }
            throw e; // Other error or max retries exceeded
        }
    }
}
```

**Prevention strategies:**
1. Always acquire locks in the same order (Account A before Account B, always)
2. Keep transactions short
3. Use appropriate indexes (reduce lock scope)
4. Use `SELECT ... FOR UPDATE` to pre-lock needed rows at transaction start

---
