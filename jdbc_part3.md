
<a name="section-9"></a>
# SECTION 9 — BATCH PROCESSING

---

## 9.1 Why Batch Processing?

**Problem:** You need to insert 100,000 employee records.

**Without batching:**
```
Request 1: INSERT (network round-trip: 5ms) → DB processes → response
Request 2: INSERT (network round-trip: 5ms) → DB processes → response
...
100,000 requests × 5ms = 500 seconds = 8+ minutes!
```

**With batching:**
```
100,000 INSERTs grouped into 1,000 batches of 100 rows each
1,000 round-trips × 5ms = 5 seconds!
100× faster!
```

Batching reduces network round-trips by sending multiple SQL statements in one network packet.

---

## 9.2 Statement Batch Processing

```java
try (Connection conn = ConnectionPool.getConnection();
     Statement stmt = conn.createStatement()) {
    
    conn.setAutoCommit(false); // Batch + transaction = more control
    
    // Add multiple SQL statements to batch
    stmt.addBatch("INSERT INTO departments VALUES (10, 'Engineering', 'Mumbai')");
    stmt.addBatch("INSERT INTO departments VALUES (20, 'Marketing', 'Delhi')");
    stmt.addBatch("INSERT INTO departments VALUES (30, 'HR', 'Pune')");
    stmt.addBatch("UPDATE employees SET active = 0 WHERE hire_date < '2015-01-01'");
    
    // Execute all at once
    int[] results = stmt.executeBatch();
    // results[0] = rows affected by statement 0
    // results[1] = rows affected by statement 1
    // ...
    
    conn.commit();
    System.out.println("Batch executed: " + results.length + " statements");
}
```

---

## 9.3 PreparedStatement Batch — Industry Standard

```java
public static void bulkInsertEmployees(List<Employee> employees) throws SQLException {
    String sql = "INSERT INTO employees (name, department, salary, hire_date, email) VALUES (?, ?, ?, ?, ?)";
    
    try (Connection conn = ConnectionPool.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {
        
        conn.setAutoCommit(false);
        
        int batchSize = 500; // Optimal batch size (tune based on row size and network)
        int count = 0;
        
        for (Employee emp : employees) {
            ps.setString(1, emp.getName());
            ps.setString(2, emp.getDepartment());
            ps.setDouble(3, emp.getSalary());
            ps.setDate(4, java.sql.Date.valueOf(emp.getHireDate()));
            ps.setString(5, emp.getEmail());
            
            ps.addBatch(); // Add to batch
            count++;
            
            if (count % batchSize == 0) {
                // Execute batch every 500 rows
                int[] results = ps.executeBatch();
                conn.commit();
                System.out.println("Batch committed: " + count + " records");
                ps.clearBatch(); // Clear the batch
            }
        }
        
        // Execute remaining rows
        if (count % batchSize != 0) {
            ps.executeBatch();
            conn.commit();
            System.out.println("Final batch committed");
        }
        
        System.out.println("Total inserted: " + count + " employees");
    }
}
```

---

## 9.4 Batch Return Values and Exception Handling

```java
int[] results = stmt.executeBatch();

// Return value meanings:
// n >= 0: Statement executed successfully, n rows affected
// Statement.SUCCESS_NO_INFO (-2): Executed successfully, rows unknown
// Statement.EXECUTE_FAILED (-3): This statement in the batch failed

for (int i = 0; i < results.length; i++) {
    if (results[i] == Statement.EXECUTE_FAILED) {
        System.err.println("Statement " + i + " failed in batch");
    }
}
```

### BatchUpdateException — Partial Failures:

```java
try {
    int[] results = ps.executeBatch();
    
} catch (BatchUpdateException bue) {
    System.err.println("Batch partially failed!");
    
    int[] updateCounts = bue.getUpdateCounts();
    for (int i = 0; i < updateCounts.length; i++) {
        if (updateCounts[i] == Statement.EXECUTE_FAILED) {
            System.err.println("Statement " + i + " failed");
        } else {
            System.out.println("Statement " + i + " affected " + updateCounts[i] + " rows");
        }
    }
    
    // The remaining statements AFTER failure may not have been executed
    // Behavior depends on driver: some continue, some stop
    
    conn.rollback(); // Roll back the batch
}
```

### MySQL-Specific Batch Optimization:

```java
// Add this to your MySQL URL for 10× faster batch inserts:
// rewriteBatchedStatements=true

// Without this flag: MySQL sends individual INSERT statements (just without round-trips)
// With this flag: MySQL rewrites as: INSERT INTO t VALUES (row1), (row2), (row3), ...
// Multi-row INSERT is 10-20× faster than individual INSERTs

String url = "jdbc:mysql://localhost:3306/company?rewriteBatchedStatements=true";
```

---

## 9.5 Batch Size Tuning

```
Batch size too small (10):      Many network round-trips, minimal benefit
Batch size optimal (100-1000):  Balanced network efficiency and memory
Batch size too large (100,000): High memory usage, long transaction hold time

Rule of thumb:
- Row with few columns (3-5 small columns): batch size = 1000-5000
- Row with many columns or large strings: batch size = 100-500
- LOB (BLOB/CLOB) data: batch size = 10-100 (large individual rows)

Test with your data and measure:
- Rows per second throughput
- Memory usage
- Database lock hold time
```

---

<a name="section-10"></a>
# SECTION 10 — ADVANCED JDBC APIs

---

## 10.1 RowSet — Disconnected ResultSet

A `RowSet` extends `ResultSet` but can work **disconnected** from the database (like a JavaBean).

```java
import javax.sql.rowset.*;

// CachedRowSet — the most commonly used RowSet
CachedRowSet crs = RowSetProvider.newFactory().createCachedRowSet();
crs.setUrl("jdbc:mysql://localhost:3306/company");
crs.setUsername("root");
crs.setPassword("password");
crs.setCommand("SELECT * FROM employees WHERE department = ?");
crs.setString(1, "Engineering");

crs.execute(); // Fetches data AND disconnects from DB

// Now completely disconnected — can be passed around, serialized, etc.
while (crs.next()) {
    System.out.println(crs.getString("name") + " - " + crs.getDouble("salary"));
}

// Can update rows in memory
crs.first();
crs.updateDouble("salary", 95000.0);
crs.updateRow();

// Reconnect and sync changes back to database
crs.acceptChanges(); // Reconnects, applies all changes, disconnects again
```

**Use cases:**
- Mobile/desktop applications that work offline
- Pass data between application tiers (serializable)
- Reduce connection hold time for data that needs extended processing

### Other RowSet Types:

| RowSet Type | Description |
|---|---|
| `CachedRowSet` | Disconnected; holds data in memory |
| `WebRowSet` | CachedRowSet that can be serialized to XML |
| `JoinRowSet` | Perform joins on disconnected RowSets |
| `FilteredRowSet` | Apply filters on CachedRowSet without query |
| `JdbcRowSet` | Always connected; adds JavaBean features to ResultSet |

---

## 10.2 BLOB and CLOB Handling

### BLOB (Binary Large Object) — for images, files, PDFs

```java
// Store a file as BLOB
public static void storeEmployeePhoto(int empId, File photoFile) throws SQLException, IOException {
    String sql = "UPDATE employees SET photo = ? WHERE id = ?";
    
    try (Connection conn = ConnectionPool.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql);
         FileInputStream fis = new FileInputStream(photoFile)) {
        
        // Method 1: setBinaryStream (recommended for large files — streams, not loaded into memory)
        ps.setBinaryStream(1, fis, (int) photoFile.length());
        ps.setInt(2, empId);
        ps.executeUpdate();
        
        System.out.println("Photo stored for employee: " + empId);
    }
}

// Method 2: setBlob (also fine for moderate sizes)
public static void storePhotoBlob(int empId, byte[] photoData) throws SQLException {
    try (Connection conn = ConnectionPool.getConnection();
         PreparedStatement ps = conn.prepareStatement("UPDATE employees SET photo = ? WHERE id = ?")) {
        
        Blob blob = conn.createBlob();
        blob.setBytes(1, photoData);
        ps.setBlob(1, blob);
        ps.setInt(2, empId);
        ps.executeUpdate();
    }
}

// Retrieve a BLOB
public static byte[] getEmployeePhoto(int empId) throws SQLException, IOException {
    try (Connection conn = ConnectionPool.getConnection();
         PreparedStatement ps = conn.prepareStatement("SELECT photo FROM employees WHERE id = ?")) {
        
        ps.setInt(1, empId);
        try (ResultSet rs = ps.executeQuery()) {
            if (rs.next()) {
                // Method 1: getBlob
                Blob blob = rs.getBlob("photo");
                if (blob == null) return null;
                byte[] data = blob.getBytes(1, (int) blob.length());
                blob.free(); // Release server-side resources!
                return data;
                
                // Method 2: getBinaryStream (better for large BLOBs)
                // InputStream is = rs.getBinaryStream("photo");
                // return is.readAllBytes();
            }
            return null;
        }
    }
}
```

### CLOB (Character Large Object) — for large text

```java
// Store large text as CLOB
public static void storeEmployeeBio(int empId, String bio) throws SQLException {
    try (Connection conn = ConnectionPool.getConnection();
         PreparedStatement ps = conn.prepareStatement("UPDATE employees SET bio = ? WHERE id = ?")) {
        
        // Method 1: setString (fine for text < 4KB typically)
        ps.setString(1, bio);
        
        // Method 2: setCharacterStream (better for very large text)
        // Reader reader = new StringReader(bio);
        // ps.setCharacterStream(1, reader, bio.length());
        
        ps.setInt(2, empId);
        ps.executeUpdate();
    }
}

// Retrieve CLOB
public static String getEmployeeBio(int empId) throws SQLException, IOException {
    try (Connection conn = ConnectionPool.getConnection();
         PreparedStatement ps = conn.prepareStatement("SELECT bio FROM employees WHERE id = ?")) {
        
        ps.setInt(1, empId);
        try (ResultSet rs = ps.executeQuery()) {
            if (rs.next()) {
                Clob clob = rs.getClob("bio");
                if (clob == null) return null;
                String bio = clob.getSubString(1, (int) clob.length());
                clob.free();
                return bio;
            }
            return null;
        }
    }
}
```

---

## 10.3 SQLXML — XML Data Type

```java
// Store XML
SQLXML sqlXml = conn.createSQLXML();
sqlXml.setString("<employee><name>Ravi</name><dept>Engineering</dept></employee>");
ps.setSQLXML(1, sqlXml);

// Retrieve XML
SQLXML xml = rs.getSQLXML("employee_data");
String xmlString = xml.getString();
// Or get as Source for XML parsing:
Source xmlSource = xml.getSource(SAXSource.class);
```

---

<a name="section-11"></a>
# SECTION 11 — PERFORMANCE OPTIMIZATION

---

## 11.1 JDBC Performance Hierarchy

```
Fastest                                    Slowest
  │                                             │
  ▼                                             ▼
Batch INSERT    > Single PreparedStatement > Statement
Connection Pool > New Connection              per request
Server-side PS  > Client-side PS
Proper indexes  > No indexes
setFetchSize    > Default (all rows at once)
```

---

## 11.2 Prepared Statement Caching

```java
// Server-side prepared statement caching (MySQL)
// Add to URL:
// ?useServerPrepStmts=true&cachePrepStmts=true&prepStmtCacheSize=250&prepStmtCacheSqlLimit=2048

// useServerPrepStmts=true:
//   PreparedStatement is compiled ONCE on the server, reused on subsequent executions
//   MySQL stores: statement_id → execution_plan
//   Subsequent executions: send statement_id + parameters (not full SQL)

// cachePrepStmts=true:
//   Driver caches statement handles (doesn't re-prepare if PS already prepared)
//   Without this: PS is re-prepared on every connection checkout from pool

// prepStmtCacheSize=250:
//   Number of statements to cache per connection

// prepStmtCacheSqlLimit=2048:
//   Max SQL length to cache (very long SQL might be unique per call — not worth caching)
```

---

## 11.3 Connection Pool Tuning

```java
// HikariCP performance tuning:
config.setMaximumPoolSize(10);      // Don't go too high! See Section 5
config.setMinimumIdle(5);           // Keep 5 connections warm
config.setConnectionTimeout(5000);  // Fail fast if pool exhausted (5s, not 30s)

// The biggest gain: proper pool size
// Most apps waste performance with pool too large (context switching overhead)
```

---

## 11.4 Query Optimization Checklist

```java
// 1. Select only needed columns (NEVER use SELECT * in production)
// BAD:
rs = stmt.executeQuery("SELECT * FROM employees"); // Fetches 20 columns, use 3

// GOOD:
rs = stmt.executeQuery("SELECT id, name, salary FROM employees");

// 2. Use WHERE clauses — filter at database, not Java
// BAD:
rs = stmt.executeQuery("SELECT * FROM employees");
while (rs.next()) {
    if (rs.getString("department").equals("Engineering")) { // Filtering in Java!
        // process
    }
}

// GOOD:
ps = conn.prepareStatement("SELECT id, name, salary FROM employees WHERE department = ?");
ps.setString(1, "Engineering"); // Database filters — sends only matching rows

// 3. Use LIMIT/pagination for large datasets
ps = conn.prepareStatement(
    "SELECT id, name, salary FROM employees ORDER BY id LIMIT ? OFFSET ?"
);
ps.setInt(1, 20);   // Page size
ps.setInt(2, 40);   // Skip first 40 (page 3)

// 4. Use indexes (verify with EXPLAIN)
// 5. Avoid N+1 queries — use JOINs
// 6. Set appropriate fetch size
stmt.setFetchSize(100);
```

---

## 11.5 The N+1 Query Problem

A classic performance anti-pattern.

```java
// BAD: N+1 queries
List<Department> departments = getAllDepartments(); // 1 query → 10 departments

for (Department dept : departments) {
    // N queries — one per department!
    dept.setEmployees(getEmployeesByDept(dept.getId())); // 10 more queries
}
// Total: 11 queries. For 100 departments: 101 queries. Scales terribly.

// GOOD: 1 query with JOIN
String sql = """
    SELECT d.id, d.name, e.id as emp_id, e.name as emp_name, e.salary
    FROM departments d
    LEFT JOIN employees e ON e.department_id = d.id
    ORDER BY d.id
    """;
// 1 query, assemble in Java
Map<Integer, Department> deptMap = new LinkedHashMap<>();
try (ResultSet rs = stmt.executeQuery(sql)) {
    while (rs.next()) {
        int deptId = rs.getInt("d.id");
        Department dept = deptMap.computeIfAbsent(deptId, 
            id -> new Department(id, rs.getString("d.name")));
        
        int empId = rs.getInt("emp_id");
        if (!rs.wasNull()) {
            dept.addEmployee(new Employee(empId, rs.getString("emp_name"), rs.getDouble("salary")));
        }
    }
}
```

---

## 11.6 JVM Memory Implications

```java
// Large ResultSet memory issue
ResultSet rs = stmt.executeQuery("SELECT * FROM employees"); 
// MySQL JDBC: loads ALL rows into memory before returning!
// 1 million rows × 200 bytes/row = 200MB heap usage!

// Fix: streaming
stmt.setFetchSize(Integer.MIN_VALUE); // MySQL streaming flag
// OR: process in batches
String sql = "SELECT * FROM employees WHERE id BETWEEN ? AND ?";
for (int start = 1; start <= maxId; start += 1000) {
    ps.setInt(1, start);
    ps.setInt(2, start + 999);
    try (ResultSet rs2 = ps.executeQuery()) {
        while (rs2.next()) processRow(rs2);
    }
}

// GC implications:
// - Each row mapped to Java object = GC pressure
// - For high-throughput processing, reuse objects instead of creating new ones
// - Consider object pooling for very high volume processing
```

---

<a name="section-12"></a>
# SECTION 12 — JDBC INTERNALS

---

## 12.1 The Complete JDBC Call Flow

When your Java code executes `ps.executeQuery()`, here is EXACTLY what happens:

```
1. Java Thread calls ps.executeQuery()
   │
2. MySQL Driver (PreparedStatementImpl.executeQuery())
   │  - Checks if statement is closed
   │  - Checks if connection is alive
   │
3. Packet Construction
   │  MySQL Protocol: COM_EXECUTE packet
   │  Packet structure:
   │  [4 bytes: packet length]
   │  [1 byte: packet sequence]
   │  [1 byte: COM_EXECUTE = 0x17]
   │  [4 bytes: statement_id]
   │  [1 byte: flags]
   │  [4 bytes: iteration count = 1]
   │  [n bytes: null bitmap for parameters]
   │  [1 byte: new_params_bound flag]
   │  [parameter type and value data]
   │
4. Network Transmission
   │  Driver calls socket.getOutputStream().write(packet)
   │  OS TCP stack: segments packet, sends SYN-ACK sequence
   │  Travels across network (loopback for localhost: ~0.1ms)
   │  Arrives at MySQL server's TCP buffer
   │
5. MySQL Server Processing
   │  a. Network thread reads packet from socket
   │  b. Parses COM_EXECUTE command
   │  c. Looks up statement_id → finds cached execution plan
   │  d. Binds parameter values to plan
   │  e. Query Execution Engine runs the plan:
   │     - Storage Engine (InnoDB) accesses B-Tree index or full scan
   │     - Row filtering (WHERE clause evaluation)
   │     - Column projection (SELECT column list)
   │     - Sorting (ORDER BY — may need temp table)
   │     - Aggregation (GROUP BY, HAVING)
   │  f. Builds result rows
   │  g. Serializes rows into MySQL protocol packets
   │
6. Response Transmission
   │  MySQL sends: OK packet (success) + result set packets
   │  [column definition packets × n columns]
   │  [EOF packet]
   │  [row data packets × n rows]
   │  [EOF packet]
   │
7. Driver Receives Response
   │  Driver reads from socket.getInputStream()
   │  Parses column definition packets → builds ResultSetMetaData
   │  Reads row data packets → stores in memory buffer (for non-streaming)
   │  Creates ResultSetImpl object wrapping the buffered data
   │
8. ResultSet returned to calling Java code
   │
9. Java code: rs.next() → moves internal cursor
   rs.getString("name") → reads from memory buffer
```

---

## 12.2 Socket-Level Understanding

```java
// Conceptually, what the driver is doing:
Socket socket = new Socket("localhost", 3306);
OutputStream out = socket.getOutputStream();
InputStream in = socket.getInputStream();

// Authentication:
byte[] serverHandshake = in.readNBytes(n); // Server sends first
byte[] clientResponse = buildAuthPacket(username, password, serverHandshake);
out.write(clientResponse);

// Execute query:
byte[] queryPacket = buildComExecutePacket(statementId, parameters);
out.write(queryPacket);

// Read result:
byte[] responsePacket = in.readNBytes(m);
ResultSet rs = parseResultPacket(responsePacket);
```

The `Connection` object IS the wrapper around this socket. Closing the `Connection` closes the socket.

---

## 12.3 SPI Mechanism — Driver Auto-Loading

```
Your application JAR:
├── com/myapp/Main.class
└── META-INF/...

MySQL Connector/J JAR (on classpath):
├── com/mysql/cj/jdbc/Driver.class
└── META-INF/services/java.sql.Driver  ← Contains: "com.mysql.cj.jdbc.Driver"

On JVM startup:
  java.util.ServiceLoader scans all JARs for META-INF/services/java.sql.Driver
  Finds: com.mysql.cj.jdbc.Driver
  Calls: Class.forName("com.mysql.cj.jdbc.Driver")
  Static initializer registers driver with DriverManager
  
DriverManager.getConnection("jdbc:mysql://...")
  → Iterates registered drivers
  → MySQL driver's acceptsURL("jdbc:mysql://...") returns true
  → MySQL driver connects and returns Connection
```

---

<a name="section-13"></a>
# SECTION 13 — MULTITHREADING & CONCURRENCY

---

## 13.1 JDBC Thread Safety Rules

This is critical and often asked in interviews.

| Object | Thread-Safe? | Notes |
|---|---|---|
| `DriverManager` | YES | Static synchronized methods |
| `Connection` | NO | One thread per connection |
| `Statement` | NO | Use per-thread or synchronized |
| `PreparedStatement` | NO | Use per-thread or synchronized |
| `ResultSet` | NO | Never share across threads |
| `DataSource` | YES | Safe to share |
| `HikariDataSource` | YES | Safe to share |

**The golden rule: One connection per thread (or use connection pooling).**

```java
// WRONG: Sharing connection across threads
Connection sharedConn = DriverManager.getConnection(URL, USER, PASS);

Thread t1 = new Thread(() -> {
    Statement stmt = sharedConn.createStatement(); // RACE CONDITION!
    stmt.executeQuery("SELECT ...");
});
Thread t2 = new Thread(() -> {
    Statement stmt = sharedConn.createStatement(); // RACE CONDITION!
    stmt.executeQuery("SELECT ...");
});

// RIGHT: Each thread gets its own connection from pool
Thread t1 = new Thread(() -> {
    try (Connection conn = pool.getConnection();
         Statement stmt = conn.createStatement();
         ResultSet rs = stmt.executeQuery("SELECT ...")) {
        // process rs
    }
});
```

---

## 13.2 Thread Pool + Connection Pool

In a typical Spring Boot web app:

```
Tomcat thread pool (e.g., 200 threads)
        ↓
HikariCP connection pool (e.g., 10 connections)

Each HTTP request:
  1. Tomcat assigns a thread
  2. Thread requests connection from HikariCP pool
  3. If all 10 connections busy: thread waits (up to connectionTimeout)
  4. Gets connection → executes query → returns connection
  5. Response sent

200 threads can share 10 connections because:
  - Most request time is spent computing, not querying
  - Actual DB query time is milliseconds
  - Connection is held for milliseconds, not the full request duration
```

---

## 13.3 Connection Pool Under Concurrent Load

```java
// Simulate concurrent DB access
ExecutorService executor = Executors.newFixedThreadPool(50); // 50 threads
CountDownLatch latch = new CountDownLatch(1000); // 1000 tasks

for (int i = 0; i < 1000; i++) {
    final int taskId = i;
    executor.submit(() -> {
        try {
            // HikariCP pool of 10 handles 1000 concurrent requests
            try (Connection conn = pool.getConnection(); // May wait briefly
                 PreparedStatement ps = conn.prepareStatement(
                     "INSERT INTO log (task_id, ts) VALUES (?, ?)")) {
                
                ps.setInt(1, taskId);
                ps.setTimestamp(2, new Timestamp(System.currentTimeMillis()));
                ps.executeUpdate();
            }
            // connection returned to pool immediately
        } catch (SQLException e) {
            System.err.println("Error: " + e.getMessage());
        } finally {
            latch.countDown();
        }
    });
}

latch.await();
executor.shutdown();
```

---

<a name="section-14"></a>
# SECTION 14 — SECURITY

---

## 14.1 SQL Injection — Comprehensive Prevention

SQL injection is OWASP #1 web security risk. Here's everything about prevention:

```java
// RULE 1: ALWAYS use PreparedStatement for user input
// No exceptions. Ever.

// RULE 2: If you must build dynamic SQL (dynamic column names, etc.):
// Whitelist approach — only allow specific values

// DANGEROUS: Dynamic column name
String column = request.getParameter("sortBy"); // Could be: "1; DROP TABLE--"
String sql = "SELECT * FROM employees ORDER BY " + column; // SQL INJECTION!

// SAFE: Whitelist validation
String sortBy = request.getParameter("sortBy");
String safeColumn;
switch (sortBy) {
    case "name": safeColumn = "name"; break;
    case "salary": safeColumn = "salary"; break;
    case "hire_date": safeColumn = "hire_date"; break;
    default: safeColumn = "id"; // Default safe value
}
String sql = "SELECT * FROM employees ORDER BY " + safeColumn;
// Column name comes from OUR code, not user input

// RULE 3: For dynamic IN clauses:
// BAD:
String ids = "1,2,3"; // User input
String sql = "SELECT * FROM employees WHERE id IN (" + ids + ")"; // Injection!

// GOOD:
List<Integer> ids = Arrays.asList(1, 2, 3);
String placeholders = String.join(",", Collections.nCopies(ids.size(), "?"));
String sql = "SELECT * FROM employees WHERE id IN (" + placeholders + ")";
PreparedStatement ps = conn.prepareStatement(sql);
for (int i = 0; i < ids.size(); i++) {
    ps.setInt(i + 1, ids.get(i));
}
```

---

## 14.2 Credential Management

```java
// WRONG: Hardcoded credentials
String pass = "SuperSecret123"; // Committed to Git → stolen!

// BETTER: Environment variables
String pass = System.getenv("DB_PASSWORD");

// BEST: Secrets Manager (AWS Secrets Manager, HashiCorp Vault, etc.)
// Use AWS SDK to fetch secret at startup:
SecretsManagerClient client = SecretsManagerClient.create();
GetSecretValueResponse secret = client.getSecretValue(
    GetSecretValueRequest.builder().secretId("prod/company/db").build()
);
JsonObject creds = Json.parse(secret.secretString()).asObject();
String password = creds.getString("password", "");

// Also: Rotate credentials regularly
// HikariCP can re-authenticate when credentials change with custom DataSource
```

---

## 14.3 SSL Database Connections

```java
// Production MySQL with SSL
String url = "jdbc:mysql://db.prod.internal:3306/company" +
    "?useSSL=true" +
    "&requireSSL=true" +
    "&verifyServerCertificate=true" +
    "&trustCertificateKeyStoreUrl=classpath:ssl/truststore.jks" +
    "&trustCertificateKeyStorePassword=" + System.getenv("TRUSTSTORE_PASS");

// For cloud databases (RDS, Cloud SQL), use their root certificate:
// AWS RDS: download rds-combined-ca-bundle.pem
// Import to truststore:
// keytool -import -file rds-ca.pem -alias rds-ca -keystore truststore.jks
```

---

## 14.4 Principle of Least Privilege

```sql
-- Create separate user for application with minimal permissions
CREATE USER 'app_user'@'%' IDENTIFIED BY 'StrongPassword!';

-- Grant ONLY what the app needs
GRANT SELECT, INSERT, UPDATE, DELETE ON company.employees TO 'app_user'@'%';
GRANT SELECT ON company.departments TO 'app_user'@'%';
GRANT EXECUTE ON PROCEDURE company.GetEmployeesByDept TO 'app_user'@'%';

-- NEVER grant:
-- GRANT ALL PRIVILEGES -- Way too broad
-- GRANT DROP, CREATE   -- App shouldn't be able to alter schema
-- GRANT GRANT OPTION   -- App shouldn't give permissions to others

FLUSH PRIVILEGES;
```

---

<a name="section-15"></a>
# SECTION 15 — JDBC WITH FRAMEWORKS

---

## 15.1 JDBC vs Spring JdbcTemplate

Spring's `JdbcTemplate` wraps raw JDBC and eliminates boilerplate.

**Raw JDBC (without Spring):**

```java
public List<Employee> findAll() throws SQLException {
    List<Employee> employees = new ArrayList<>();
    String sql = "SELECT id, name, department, salary FROM employees";
    
    try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
         Statement stmt = conn.createStatement();
         ResultSet rs = stmt.executeQuery(sql)) {
        
        while (rs.next()) {
            employees.add(new Employee(
                rs.getInt("id"),
                rs.getString("name"),
                rs.getString("department"),
                rs.getDouble("salary")
            ));
        }
    }
    return employees;
}
```

**Spring JdbcTemplate (same operation):**

```java
@Repository
public class EmployeeRepository {
    
    private final JdbcTemplate jdbcTemplate;
    
    public EmployeeRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
    
    public List<Employee> findAll() {
        return jdbcTemplate.query(
            "SELECT id, name, department, salary FROM employees",
            (rs, rowNum) -> new Employee(
                rs.getInt("id"),
                rs.getString("name"),
                rs.getString("department"),
                rs.getDouble("salary")
            )
        );
    }
    // No try-catch! JdbcTemplate converts SQLExceptions to DataAccessExceptions
    // No connection management! JdbcTemplate handles open/close
}
```

**What JdbcTemplate does internally (still pure JDBC!):**
1. Gets connection from `DataSource` (which is backed by HikariCP)
2. Creates `PreparedStatement`
3. Executes query
4. Iterates `ResultSet`, calls your `RowMapper` for each row
5. Handles all exceptions, converts `SQLException` to Spring's `DataAccessException` hierarchy
6. Closes `ResultSet`, `Statement`, `Connection`

---

## 15.2 How Hibernate Uses JDBC Internally

```java
// You write (Hibernate):
Employee emp = session.find(Employee.class, 1);

// Hibernate internally:
// 1. Checks first-level cache (session cache)
// 2. If not found, generates SQL:
String sql = "select employee0_.id, employee0_.name, employee0_.department, employee0_.salary " +
             "from employees employee0_ " +
             "where employee0_.id=?";

// 3. Gets Connection from pool (JDBC)
Connection conn = dataSource.getConnection();

// 4. Creates PreparedStatement (JDBC)
PreparedStatement ps = conn.prepareStatement(sql);
ps.setInt(1, 1); // JDBC parameter binding

// 5. Executes (JDBC)
ResultSet rs = ps.executeQuery();

// 6. Maps to object (Hibernate's reflection magic)
Employee emp = new Employee();
emp.setId(rs.getInt("id"));
emp.setName(rs.getString("name"));
// ... etc.

// 7. Puts in first-level cache
// 8. Closes rs, ps
// 9. Returns emp
```

**This is why JDBC knowledge is essential even for Hibernate developers:**
- When Hibernate is slow, you debug its generated SQL (using Hibernate logging: `show_sql = true`)
- You understand connection pool settings because Hibernate uses the pool
- You understand transactions because Hibernate's sessions use JDBC transactions
- You can drop to raw JDBC when Hibernate's generated SQL is inadequate

---

## 15.3 When to Use Raw JDBC vs ORM

| Situation | Use Raw JDBC | Use Hibernate/JPA |
|---|---|---|
| Bulk loading 10M+ rows | ✓ (batch JDBC, full control) | ✗ (ORM overhead kills performance) |
| Complex analytics with 15 JOINs | ✓ (write optimal SQL directly) | ✗ (ORM generates poor SQL for complex queries) |
| CRUD for standard entities | ✗ | ✓ (ORM shines here) |
| Legacy stored procedure-heavy system | ✓ (CallableStatement) | ✗ (ORM mapping awkward) |
| Rapid application development | ✗ | ✓ (less boilerplate) |
| Microservice with 3 table operations | Either works | Either works |
| Financial calculations (critical accuracy) | ✓ | Either (with care) |
| Reporting database queries | ✓ (named queries, result mapping) | ✗ (JPQL has limitations) |

---

<a name="section-16"></a>
# SECTION 16 — DESIGN PATTERNS & ARCHITECTURE

---

## 16.1 DAO Pattern — Industry Standard

DAO (Data Access Object) separates business logic from data access logic.

**Complete DAO implementation:**

```java
// 1. Model (POJO)
public class Employee {
    private int id;
    private String name;
    private String department;
    private double salary;
    private LocalDate hireDate;
    private String email;
    private boolean active;
    
    // Constructors, getters, setters, toString, equals, hashCode
    public Employee() {}
    
    public Employee(int id, String name, String department, double salary,
                    LocalDate hireDate, String email) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
        this.hireDate = hireDate;
        this.email = email;
        this.active = true;
    }
    
    // Getters and setters...
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    // ... etc.
}

// 2. DAO Interface — defines the contract
public interface EmployeeDAO {
    Employee findById(int id) throws DAOException;
    List<Employee> findAll() throws DAOException;
    List<Employee> findByDepartment(String department) throws DAOException;
    List<Employee> findBySalaryRange(double min, double max) throws DAOException;
    int insert(Employee employee) throws DAOException;
    boolean update(Employee employee) throws DAOException;
    boolean delete(int id) throws DAOException;
    int countByDepartment(String department) throws DAOException;
    double averageSalary() throws DAOException;
}

// 3. Custom Exception
public class DAOException extends Exception {
    private final int errorCode;
    private final String sqlState;
    
    public DAOException(String message, SQLException cause) {
        super(message, cause);
        this.errorCode = cause.getErrorCode();
        this.sqlState = cause.getSQLState();
    }
    
    public DAOException(String message, Throwable cause) {
        super(message, cause);
        this.errorCode = -1;
        this.sqlState = null;
    }
    
    public int getErrorCode() { return errorCode; }
    public String getSqlState() { return sqlState; }
}

// 4. DAO Implementation
public class EmployeeDAOImpl implements EmployeeDAO {
    
    private final DataSource dataSource;
    
    // SQL constants
    private static final String SQL_FIND_BY_ID = 
        "SELECT id, name, department, salary, hire_date, email, active FROM employees WHERE id = ?";
    private static final String SQL_FIND_ALL = 
        "SELECT id, name, department, salary, hire_date, email, active FROM employees ORDER BY id";
    private static final String SQL_FIND_BY_DEPT = 
        "SELECT id, name, department, salary, hire_date, email, active FROM employees WHERE department = ? ORDER BY salary DESC";
    private static final String SQL_INSERT = 
        "INSERT INTO employees (name, department, salary, hire_date, email) VALUES (?, ?, ?, ?, ?)";
    private static final String SQL_UPDATE = 
        "UPDATE employees SET name = ?, department = ?, salary = ?, email = ? WHERE id = ?";
    private static final String SQL_DELETE = 
        "UPDATE employees SET active = 0 WHERE id = ?"; // Soft delete
    private static final String SQL_COUNT_BY_DEPT = 
        "SELECT COUNT(*) FROM employees WHERE department = ? AND active = 1";
    private static final String SQL_AVG_SALARY = 
        "SELECT AVG(salary) FROM employees WHERE active = 1";
    
    public EmployeeDAOImpl(DataSource dataSource) {
        this.dataSource = dataSource;
    }
    
    @Override
    public Employee findById(int id) throws DAOException {
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(SQL_FIND_BY_ID)) {
            
            ps.setInt(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? mapRow(rs) : null;
            }
        } catch (SQLException e) {
            throw new DAOException("Error finding employee by id: " + id, e);
        }
    }
    
    @Override
    public List<Employee> findAll() throws DAOException {
        List<Employee> employees = new ArrayList<>();
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(SQL_FIND_ALL);
             ResultSet rs = ps.executeQuery()) {
            
            while (rs.next()) {
                employees.add(mapRow(rs));
            }
        } catch (SQLException e) {
            throw new DAOException("Error finding all employees", e);
        }
        return employees;
    }
    
    @Override
    public List<Employee> findByDepartment(String department) throws DAOException {
        List<Employee> employees = new ArrayList<>();
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(SQL_FIND_BY_DEPT)) {
            
            ps.setString(1, department);
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    employees.add(mapRow(rs));
                }
            }
        } catch (SQLException e) {
            throw new DAOException("Error finding employees by department: " + department, e);
        }
        return employees;
    }
    
    @Override
    public int insert(Employee emp) throws DAOException {
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(SQL_INSERT, Statement.RETURN_GENERATED_KEYS)) {
            
            ps.setString(1, emp.getName());
            ps.setString(2, emp.getDepartment());
            ps.setDouble(3, emp.getSalary());
            ps.setDate(4, java.sql.Date.valueOf(emp.getHireDate()));
            ps.setString(5, emp.getEmail());
            
            int affectedRows = ps.executeUpdate();
            if (affectedRows == 0) throw new DAOException("Insert failed, no rows affected", new SQLException());
            
            try (ResultSet keys = ps.getGeneratedKeys()) {
                if (keys.next()) return keys.getInt(1);
                throw new DAOException("Insert failed, no key generated", new SQLException());
            }
        } catch (SQLException e) {
            // Check for duplicate email (MySQL error code 1062)
            if (e.getErrorCode() == 1062) {
                throw new DAOException("Employee with email " + emp.getEmail() + " already exists", e);
            }
            throw new DAOException("Error inserting employee", e);
        }
    }
    
    @Override
    public boolean update(Employee emp) throws DAOException {
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(SQL_UPDATE)) {
            
            ps.setString(1, emp.getName());
            ps.setString(2, emp.getDepartment());
            ps.setDouble(3, emp.getSalary());
            ps.setString(4, emp.getEmail());
            ps.setInt(5, emp.getId());
            
            return ps.executeUpdate() > 0;
        } catch (SQLException e) {
            throw new DAOException("Error updating employee: " + emp.getId(), e);
        }
    }
    
    @Override
    public boolean delete(int id) throws DAOException {
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(SQL_DELETE)) {
            
            ps.setInt(1, id);
            return ps.executeUpdate() > 0;
        } catch (SQLException e) {
            throw new DAOException("Error deleting employee: " + id, e);
        }
    }
    
    @Override
    public int countByDepartment(String department) throws DAOException {
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(SQL_COUNT_BY_DEPT)) {
            
            ps.setString(1, department);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? rs.getInt(1) : 0;
            }
        } catch (SQLException e) {
            throw new DAOException("Error counting employees in department: " + department, e);
        }
    }
    
    @Override
    public double averageSalary() throws DAOException {
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(SQL_AVG_SALARY);
             ResultSet rs = ps.executeQuery()) {
            
            if (rs.next()) {
                double avg = rs.getDouble(1);
                return rs.wasNull() ? 0.0 : avg;
            }
            return 0.0;
        } catch (SQLException e) {
            throw new DAOException("Error calculating average salary", e);
        }
    }
    
    // Private helper: maps a ResultSet row to an Employee object
    private Employee mapRow(ResultSet rs) throws SQLException {
        Employee emp = new Employee();
        emp.setId(rs.getInt("id"));
        emp.setName(rs.getString("name"));
        emp.setDepartment(rs.getString("department"));
        emp.setSalary(rs.getDouble("salary"));
        
        java.sql.Date hireDate = rs.getDate("hire_date");
        if (!rs.wasNull()) emp.setHireDate(hireDate.toLocalDate());
        
        emp.setEmail(rs.getString("email"));
        emp.setActive(rs.getBoolean("active"));
        return emp;
    }
}

// 5. Service Layer — business logic
public class EmployeeService {
    
    private final EmployeeDAO employeeDAO;
    
    public EmployeeService(EmployeeDAO employeeDAO) {
        this.employeeDAO = employeeDAO;
    }
    
    public Employee getEmployee(int id) throws DAOException {
        Employee emp = employeeDAO.findById(id);
        if (emp == null) throw new IllegalArgumentException("Employee not found: " + id);
        return emp;
    }
    
    public void giveRaise(int id, double percentage) throws DAOException {
        if (percentage <= 0 || percentage > 50) {
            throw new IllegalArgumentException("Raise must be between 0% and 50%");
        }
        Employee emp = getEmployee(id);
        double newSalary = emp.getSalary() * (1 + percentage / 100);
        emp.setSalary(newSalary);
        employeeDAO.update(emp);
    }
    
    public Map<String, Double> getDepartmentAverages() throws DAOException {
        List<Employee> all = employeeDAO.findAll();
        return all.stream()
            .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.averagingDouble(Employee::getSalary)
            ));
    }
}

// 6. Main / Application Entry
public class Application {
    public static void main(String[] args) throws DAOException {
        DataSource ds = ConnectionPool.getDataSource();
        EmployeeDAO dao = new EmployeeDAOImpl(ds);
        EmployeeService service = new EmployeeService(dao);
        
        // Find all
        List<Employee> all = dao.findAll();
        all.forEach(e -> System.out.println(e.getName() + ": " + e.getSalary()));
        
        // Insert
        Employee newEmp = new Employee(0, "Kavya Reddy", "Engineering",
            80000, LocalDate.now(), "kavya@company.com");
        int newId = dao.insert(newEmp);
        System.out.println("Inserted with ID: " + newId);
        
        // Apply raise
        service.giveRaise(newId, 10.0);
        System.out.println("Raise applied!");
        
        // Delete
        dao.delete(newId);
    }
}
```

---

<a name="section-17"></a>
# SECTION 17 — EXCEPTIONS & ERROR HANDLING

---

## 17.1 SQLException Hierarchy

```
java.lang.Exception
    └── java.sql.SQLException
            ├── java.sql.BatchUpdateException
            ├── java.sql.SQLClientInfoException
            ├── java.sql.SQLNonTransientException
            │       ├── java.sql.SQLDataException           (data conversion errors)
            │       ├── java.sql.SQLFeatureNotSupportedException
            │       ├── java.sql.SQLIntegrityConstraintViolationException
            │       ├── java.sql.SQLInvalidAuthorizationSpecException
            │       └── java.sql.SQLSyntaxErrorException
            ├── java.sql.SQLRecoverableException           (connection reset — can retry)
            ├── java.sql.SQLTransientException
            │       ├── java.sql.SQLTimeoutException
            │       └── java.sql.SQLTransientConnectionException
            └── java.sql.SQLWarning
```

**JDBC 4.0 improved exceptions:** Instead of catching generic `SQLException` and checking error codes, you can now catch specific subclasses:

```java
try {
    employeeDAO.insert(employee);
} catch (SQLIntegrityConstraintViolationException e) {
    // Duplicate key, FK violation, etc.
    System.err.println("Data integrity violation: " + e.getMessage());
} catch (SQLTimeoutException e) {
    // Query took too long
    System.err.println("Query timeout: " + e.getMessage());
} catch (SQLSyntaxErrorException e) {
    // Bad SQL — this is a programming error, shouldn't happen in production
    throw new RuntimeException("SQL syntax error — programming bug!", e);
} catch (SQLRecoverableException e) {
    // Connection lost — retry
    retryOperation();
} catch (SQLException e) {
    // Catch-all for other SQL errors
    System.err.println("SQLState: " + e.getSQLState());
    System.err.println("Error Code: " + e.getErrorCode());
    System.err.println("Message: " + e.getMessage());
}
```

---

## 17.2 SQLState and Error Codes

**SQLState** is a 5-character standard code (defined by SQL standards):

```
First two characters = class (category)
Last three characters = subclass (specific error)

Common SQLState codes:
00000 — Success
01000 — Warning (general)
08000 — Connection exception
08001 — Unable to connect to data source
08003 — Connection not open
08006 — Connection failure during transaction
23000 — Integrity constraint violation (FK/unique/not-null)
42000 — Syntax error or access rule violation
HY000 — General error (driver-specific)
HY001 — Memory allocation error
```

**Error codes are database-specific:**

```java
catch (SQLException e) {
    int code = e.getErrorCode();
    
    // MySQL error codes:
    if (code == 1062) { /* Duplicate entry (UNIQUE constraint violation) */ }
    if (code == 1452) { /* Foreign key constraint violation */ }
    if (code == 1213) { /* Deadlock */ }
    if (code == 1205) { /* Lock wait timeout exceeded */ }
    if (code == 1146) { /* Table doesn't exist */ }
    
    // PostgreSQL error codes are different!
    // PostgreSQL uses SQLState directly: "23505" = unique violation
    
    // Portable: use SQLState
    String state = e.getSQLState();
    if ("23000".equals(state) || "23505".equals(state)) {
        /* Constraint violation — portable across databases */
    }
    if (state != null && state.startsWith("08")) {
        /* Connection error */
    }
}
```

---

## 17.3 Chained Exceptions

`SQLException` supports chaining — multiple errors can be linked:

```java
catch (SQLException e) {
    // Iterate through the chain
    SQLException current = e;
    while (current != null) {
        System.err.println("SQL Error: " + current.getMessage());
        System.err.println("  SQLState: " + current.getSQLState());
        System.err.println("  Error Code: " + current.getErrorCode());
        current = current.getNextException(); // Get next in chain
    }
    
    // Also check standard cause chain
    Throwable cause = e.getCause();
    while (cause != null) {
        System.err.println("Caused by: " + cause.getMessage());
        cause = cause.getCause();
    }
}
```

---

## 17.4 Retry Strategy

```java
public <T> T executeWithRetry(Callable<T> operation, int maxAttempts, long delayMs) 
        throws Exception {
    
    int attempt = 0;
    while (true) {
        try {
            return operation.call();
        } catch (SQLTransientException | SQLRecoverableException e) {
            // These error types are worth retrying
            attempt++;
            if (attempt >= maxAttempts) throw e;
            
            System.out.printf("Retryable error (attempt %d/%d): %s%n", 
                attempt, maxAttempts, e.getMessage());
            
            Thread.sleep(delayMs * attempt); // Exponential backoff
        } catch (SQLException e) {
            // Non-transient errors (syntax error, constraint violation) — don't retry
            throw e;
        }
    }
}

// Usage:
Employee emp = executeWithRetry(
    () -> employeeDAO.findById(42),
    3,       // max 3 attempts
    200      // start with 200ms delay, then 400ms, 600ms
);
```

---
