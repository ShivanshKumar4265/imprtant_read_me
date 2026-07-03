# SmartSchool — Offline-First School Management System
## Project BRD + Full Code Reference (Java · MVVM · Android Engineer Level)

> **JD Coverage:** Room DB (all features) · Offline-first · MVVM · Handler/Looper/HandlerThread · Service · BroadcastReceiver · ContentProvider · Activity · Fragment · FCM Push Notifications · WorkManager · RecyclerView with DiffUtil · Performance Tuning · Sensors · Git + CI Ready

---

## Why This Project Wins the Interview

| JD Requirement | How SmartSchool Covers It |
|---|---|
| High-performance, reusable Java code | MVVM + Repository + ExecutorService + HandlerThread |
| Room DB + SQL mastery | 8 entities, relations, FTS, Views, migrations, transactions |
| Offline storage + threading | Offline-first sync queue, HandlerThread, WorkManager |
| Performance tuning + benchmarking | Index strategy, DiffUtil, Paging3, bitmap cache, Systrace |
| RESTful API integration | Retrofit + OkHttp + Sync strategy |
| All Android SDK components | Activity, Fragment, Service, BroadcastReceiver, ContentProvider |
| Touch + natural UI | GestureDetector, swipe-to-mark, drag-to-reorder timetable |
| Sensors (gyroscope, accelerometer) | Shake-to-refresh attendance list |
| Push notifications + FCM | Attendance alerts, fee reminders, announcements |
| CI/CD | GitHub Actions workflow included |

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Feature List (BRD)](#3-feature-list-brd)
4. [Database Schema — All Room Features](#4-database-schema)
5. [Room Entities — Full Code](#5-room-entities)
6. [TypeConverters](#6-typeconverters)
7. [DAOs — Complex Queries](#7-daos)
8. [Database Class + Migrations](#8-database-class--migrations)
9. [Repository Layer](#9-repository-layer)
10. [Threading — Handler, Looper, HandlerThread, ExecutorService](#10-threading)
11. [MVVM — ViewModels](#11-mvvm-viewmodels)
12. [Activities](#12-activities)
13. [Fragments](#13-fragments)
14. [Service — SyncService (Foreground)](#14-service)
15. [BroadcastReceivers](#15-broadcastreceivers)
16. [ContentProvider](#16-contentprovider)
17. [FCM Push Notifications](#17-fcm-push-notifications)
18. [WorkManager — Periodic Sync](#18-workmanager)
19. [Sensors — Shake to Refresh](#19-sensors)
20. [RecyclerView + DiffUtil + Multiple ViewTypes](#20-recyclerview)
21. [Performance Engineering](#21-performance-engineering)
22. [AndroidManifest.xml](#22-androidmanifest)
23. [Gradle + Dependencies](#23-gradle--dependencies)
24. [GitHub Actions CI/CD](#24-github-actions-cicd)
25. [Interview Talking Points (Memorize These)](#25-interview-talking-points)

---

## 1. Project Overview

**App Name:** SmartSchool
**Role:** School Administrator / Teacher App
**Problem:** Schools lose critical data when internet is down. Teachers can't mark attendance offline, admins can't see reports.

**Solution:** 100% offline-first. Every operation works offline. When network returns, data syncs automatically in the background via a queue system.

### Core Modules
```
SmartSchool
├── Students        → CRUD, search (FTS), photo, guardian info
├── Attendance      → Mark per class per day, offline queue, real-time stats
├── Marks/Grades    → Subject-wise marks, grade calculation, reports
├── Timetable       → Drag-to-reorder, weekly view
├── Notifications   → FCM + local notifications, unread badge
├── Sync Engine     → Background sync, conflict resolution, retry queue
└── Dashboard       → Live stats, charts, quick actions
```

---

## 2. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         UI LAYER                             │
│  Activities ─ Fragments ─ ViewBinding ─ RecyclerView        │
└──────────────────────┬──────────────────────────────────────┘
                       │  observe LiveData
┌──────────────────────▼──────────────────────────────────────┐
│                    VIEWMODEL LAYER                            │
│  StudentViewModel  AttendanceViewModel  SyncViewModel        │
└──────────────────────┬──────────────────────────────────────┘
                       │  calls
┌──────────────────────▼──────────────────────────────────────┐
│                   REPOSITORY LAYER                            │
│  StudentRepository  AttendanceRepository  SyncRepository     │
└───────┬───────────────────────────────────┬─────────────────┘
        │                                   │
┌───────▼────────┐                 ┌────────▼────────┐
│   Room DB      │                 │   Retrofit API  │
│  (local truth) │                 │  (remote sync)  │
│  8 Tables      │                 │  OkHttp+Gson    │
└────────────────┘                 └─────────────────┘

Other components:
  SyncService (Foreground)  ─── writes to Room ──► Repository
  WorkManager (Periodic)    ─── triggers sync
  BroadcastReceiver         ─── triggers sync on NETWORK_AVAILABLE
  ContentProvider           ─── exposes student data to other apps
  FCM Service               ─── receives push → local notification
  HandlerThread             ─── attendance processing pipeline
```

---

## 3. Feature List (BRD)

### F1 — Student Management
- [x] Add/Edit/Delete students (soft delete)
- [x] Student photo from camera or gallery (CameraX)
- [x] FTS search by name, roll number, guardian
- [x] Filter by class, section, status
- [x] Import/Export student list (ContentProvider)
- [x] Offline-first: works without internet

### F2 — Attendance
- [x] Mark attendance per class per date
- [x] Status: PRESENT / ABSENT / LATE / HALF_DAY
- [x] Swipe right = PRESENT, swipe left = ABSENT (GestureDetector)
- [x] Bulk mark (select all present)
- [x] Attendance stored in sync queue when offline
- [x] HandlerThread processes the queue when syncing
- [x] Monthly attendance report per student
- [x] Push notification if student absent 3+ consecutive days

### F3 — Marks & Grades
- [x] Multiple exam types: Unit Test, Mid-Term, Final
- [x] Grade auto-calculated (Room @DatabaseView)
- [x] Subject-wise performance chart
- [x] Rank calculation within class

### F4 — Timetable
- [x] Weekly view with drag-to-reorder
- [x] Clash detection (Room transaction check)
- [x] Teacher availability check

### F5 — Sync Engine
- [x] SyncQueue table: records every offline operation
- [x] SyncService (Foreground) processes queue in order
- [x] Retry with exponential backoff
- [x] WorkManager triggers periodic sync every 30 min
- [x] NetworkChangeReceiver triggers immediate sync on WiFi connect

### F6 — Notifications
- [x] FCM push notifications (announcements, fee alerts)
- [x] Local notification: attendance marked, sync complete
- [x] NotificationChannel per category
- [x] In-app notification center (Room table)
- [x] Unread badge count (LiveData<Integer>)

### F7 — Sensors
- [x] Accelerometer: shake to refresh attendance list
- [x] Device orientation: landscape = full timetable table view

### F8 — Performance
- [x] Paging 3 for student list (100+ students)
- [x] RecyclerView + DiffUtil (no notifyDataSetChanged)
- [x] Bitmap downsampling + LRU cache for photos
- [x] Room WAL mode
- [x] Indexed columns for all FK and WHERE columns
- [x] Background thread via HandlerThread for all DB writes

---

## 4. Database Schema

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│   classrooms │     │   teachers   │     │     subjects     │
│──────────────│     │──────────────│     │──────────────────│
│ id (PK)      │     │ id (PK)      │     │ id (PK)          │
│ name         │◄────┤ class_id(FK) │     │ name             │
│ section      │     │ name         │     │ class_id (FK)    │
│ teacher_id   │     │ phone        │     │ teacher_id (FK)  │
│ student_count│     │ email        │     └──────────────────┘
└──────┬───────┘     └──────────────┘               │
       │                                             │
       │       ┌─────────────────┐                  │
       └──────►│    students     │         ┌─────────▼──────┐
               │─────────────────│         │     marks      │
               │ id (PK)         │         │────────────────│
               │ name            │◄────────┤ student_id(FK) │
               │ roll_number     │         │ subject_id(FK) │
               │ class_id (FK)   │         │ exam_type      │
               │ guardian_name   │         │ marks          │
               │ photo_path      │         │ max_marks      │
               │ address (embed) │         │ grade          │
               │ deleted_at      │         └────────────────┘
               │ synced_at       │
               └────────┬────────┘
                        │
           ┌────────────┴─────────────┐
           │                          │
  ┌────────▼───────┐      ┌───────────▼──────┐
  │   attendance   │      │   sync_queue     │
  │────────────────│      │──────────────────│
  │ id (PK)        │      │ id (PK)          │
  │ student_id(FK) │      │ table_name       │
  │ class_id (FK)  │      │ record_id        │
  │ date           │      │ operation        │
  │ status (ENUM)  │      │ payload (JSON)   │
  │ synced_at      │      │ retry_count      │
  │ marked_by      │      │ status           │
  └────────────────┘      │ created_at       │
                          └──────────────────┘

  ┌──────────────────┐    ┌───────────────────────┐
  │  notifications   │    │ attendance_summary_view│
  │──────────────────│    │ (DatabaseView)         │
  │ id (PK)          │    │───────────────────────│
  │ title            │    │ student_id            │
  │ message          │    │ student_name          │
  │ type (ENUM)      │    │ total_days            │
  │ is_read          │    │ present_days          │
  │ created_at       │    │ attendance_pct        │
  └──────────────────┘    └───────────────────────┘
```

---

## 5. Room Entities

### 5.1 Address (Embedded)

```java
// Not an entity — embedded in Student
public class Address {
    @ColumnInfo(name = "street")
    public String street;

    @ColumnInfo(name = "city")
    public String city;

    @ColumnInfo(name = "state")
    public String state;

    @ColumnInfo(name = "pincode")
    public String pincode;
}
```

### 5.2 Student Entity

```java
@Entity(
    tableName = "students",
    indices = {
        @Index(value = {"roll_number", "class_id"}, unique = true),
        @Index(value = {"class_id"}),
        @Index(value = {"status"}),
        @Index(value = {"synced_at"})
    },
    foreignKeys = {
        @ForeignKey(
            entity = ClassRoomEntity.class,
            parentColumns = "id",
            childColumns = "class_id",
            onDelete = ForeignKey.SET_NULL
        )
    }
)
public class StudentEntity {

    @PrimaryKey
    @ColumnInfo(name = "id")
    @NonNull
    public String id;                       // UUID — safe for offline creation

    @ColumnInfo(name = "name")
    @NonNull
    public String name;

    @ColumnInfo(name = "roll_number")
    @NonNull
    public String rollNumber;

    @ColumnInfo(name = "class_id")
    public String classId;

    @ColumnInfo(name = "guardian_name")
    public String guardianName;

    @ColumnInfo(name = "guardian_phone")
    public String guardianPhone;

    @ColumnInfo(name = "photo_path")
    public String photoPath;

    @ColumnInfo(name = "date_of_birth")
    public long dateOfBirth;               // Unix ms — TypeConverter → Date

    @ColumnInfo(name = "status")
    @NonNull
    public String status = "ACTIVE";       // TypeConverter → StudentStatus enum

    @Embedded
    public Address address;               // 4 columns embedded in this table

    @ColumnInfo(name = "tags")
    public List<String> tags;             // TypeConverter → JSON string

    @ColumnInfo(name = "created_at")
    public long createdAt;

    @ColumnInfo(name = "updated_at")
    public long updatedAt;

    @ColumnInfo(name = "synced_at")
    public Long syncedAt;                 // null = not synced yet

    @ColumnInfo(name = "deleted_at")
    public Long deletedAt;               // soft delete

    @Ignore
    public boolean isSelected;           // UI only — checkbox state
}
```

### 5.3 ClassRoom Entity

```java
@Entity(
    tableName = "classrooms",
    indices = {
        @Index(value = {"teacher_id"}),
        @Index(value = {"name", "section"}, unique = true)
    },
    foreignKeys = {
        @ForeignKey(
            entity = TeacherEntity.class,
            parentColumns = "id",
            childColumns = "teacher_id",
            onDelete = ForeignKey.SET_NULL
        )
    }
)
public class ClassRoomEntity {
    @PrimaryKey
    @NonNull
    public String id;

    @NonNull
    @ColumnInfo(name = "name")
    public String name;         // "Grade 5"

    @NonNull
    @ColumnInfo(name = "section")
    public String section;      // "A"

    @ColumnInfo(name = "teacher_id")
    public String teacherId;

    @ColumnInfo(name = "student_count", defaultValue = "0")
    public int studentCount;

    @ColumnInfo(name = "academic_year")
    public String academicYear; // "2024-25"
}
```

### 5.4 Attendance Entity

```java
@Entity(
    tableName = "attendance",
    indices = {
        @Index(value = {"student_id", "date"}, unique = true),  // one record per student per day
        @Index(value = {"class_id", "date"}),
        @Index(value = {"synced_at"})
    },
    foreignKeys = {
        @ForeignKey(
            entity = StudentEntity.class,
            parentColumns = "id",
            childColumns = "student_id",
            onDelete = ForeignKey.CASCADE
        ),
        @ForeignKey(
            entity = ClassRoomEntity.class,
            parentColumns = "id",
            childColumns = "class_id",
            onDelete = ForeignKey.CASCADE
        )
    }
)
public class AttendanceEntity {

    @PrimaryKey
    @NonNull
    public String id;                   // UUID

    @ColumnInfo(name = "student_id")
    @NonNull
    public String studentId;

    @ColumnInfo(name = "class_id")
    @NonNull
    public String classId;

    @ColumnInfo(name = "date")
    public long date;                   // Unix ms — store as date-only (midnight)

    @ColumnInfo(name = "status")
    @NonNull
    public String status;               // TypeConverter → AttendanceStatus

    @ColumnInfo(name = "marked_by")
    public String markedBy;             // teacher ID

    @ColumnInfo(name = "remarks")
    public String remarks;

    @ColumnInfo(name = "created_at")
    public long createdAt;

    @ColumnInfo(name = "synced_at")
    public Long syncedAt;

    // AttendanceStatus enum
    public enum Status {
        PRESENT, ABSENT, LATE, HALF_DAY, HOLIDAY
    }
}
```

### 5.5 SyncQueue Entity (The Core of Offline-First)

```java
@Entity(
    tableName = "sync_queue",
    indices = {
        @Index(value = {"status", "created_at"}),
        @Index(value = {"table_name", "record_id"})
    }
)
public class SyncQueueEntity {

    @PrimaryKey(autoGenerate = true)
    public long id;

    @ColumnInfo(name = "table_name")
    @NonNull
    public String tableName;             // "students", "attendance", etc.

    @ColumnInfo(name = "record_id")
    @NonNull
    public String recordId;             // UUID of the record

    @ColumnInfo(name = "operation")
    @NonNull
    public String operation;            // "INSERT", "UPDATE", "DELETE"

    @ColumnInfo(name = "payload")
    public String payload;              // JSON of the full record

    @ColumnInfo(name = "retry_count", defaultValue = "0")
    public int retryCount;

    @ColumnInfo(name = "last_error")
    public String lastError;

    @ColumnInfo(name = "status")
    @NonNull
    public String status = "PENDING";   // PENDING, IN_PROGRESS, DONE, FAILED

    @ColumnInfo(name = "created_at")
    public long createdAt;

    @ColumnInfo(name = "next_retry_at")
    public long nextRetryAt;
}
```

### 5.6 Marks Entity

```java
@Entity(
    tableName = "marks",
    indices = {
        @Index(value = {"student_id", "subject_id", "exam_type"}, unique = true),
        @Index(value = {"subject_id"}),
        @Index(value = {"student_id"})
    },
    foreignKeys = {
        @ForeignKey(entity = StudentEntity.class,
            parentColumns = "id", childColumns = "student_id",
            onDelete = ForeignKey.CASCADE),
        @ForeignKey(entity = SubjectEntity.class,
            parentColumns = "id", childColumns = "subject_id",
            onDelete = ForeignKey.CASCADE)
    }
)
public class MarksEntity {
    @PrimaryKey @NonNull public String id;
    @ColumnInfo(name = "student_id") @NonNull public String studentId;
    @ColumnInfo(name = "subject_id") @NonNull public String subjectId;
    @ColumnInfo(name = "exam_type") @NonNull public String examType; // UNIT_TEST, MID_TERM, FINAL
    @ColumnInfo(name = "marks_obtained") public float marksObtained;
    @ColumnInfo(name = "max_marks") public float maxMarks;
    @ColumnInfo(name = "grade") public String grade;           // auto-calculated via Room query
    @ColumnInfo(name = "remarks") public String remarks;
    @ColumnInfo(name = "exam_date") public long examDate;
    @ColumnInfo(name = "synced_at") public Long syncedAt;
}
```

### 5.7 Notification Entity

```java
@Entity(tableName = "notifications",
    indices = {
        @Index(value = {"is_read"}),
        @Index(value = {"type"}),
        @Index(value = {"created_at"})
    }
)
public class NotificationEntity {
    @PrimaryKey @NonNull public String id;
    @NonNull @ColumnInfo(name = "title") public String title;
    @NonNull @ColumnInfo(name = "message") public String message;
    @ColumnInfo(name = "type") public String type;       // ATTENDANCE, MARKS, ANNOUNCEMENT, SYNC
    @ColumnInfo(name = "is_read") public boolean isRead = false;
    @ColumnInfo(name = "deep_link") public String deepLink; // which screen to open
    @ColumnInfo(name = "created_at") public long createdAt;
    @ColumnInfo(name = "fcm_message_id") public String fcmMessageId;
}
```

### 5.8 FTS Entity (Full-Text Search on Students)

```java
// Virtual FTS4 table — links to students table
@Entity(tableName = "students_fts")
@Fts4(contentEntity = StudentEntity.class)
public class StudentFtsEntity {
    @PrimaryKey @ColumnInfo(name = "rowid") public int rowId;
    public String name;
    @ColumnInfo(name = "roll_number") public String rollNumber;
    @ColumnInfo(name = "guardian_name") public String guardianName;
}
```

---

## 6. TypeConverters

```java
public class AppTypeConverters {

    private static final Gson gson = new Gson();

    // ── Date / Timestamp ──────────────────────────────────────
    @TypeConverter public static Date fromTimestamp(Long v) {
        return v == null ? null : new Date(v);
    }
    @TypeConverter public static Long toTimestamp(Date d) {
        return d == null ? null : d.getTime();
    }

    // ── AttendanceStatus enum ─────────────────────────────────
    @TypeConverter public static AttendanceEntity.Status toAttendanceStatus(String v) {
        return v == null ? null : AttendanceEntity.Status.valueOf(v);
    }
    @TypeConverter public static String fromAttendanceStatus(AttendanceEntity.Status s) {
        return s == null ? null : s.name();
    }

    // ── List<String> → JSON ───────────────────────────────────
    @TypeConverter public static List<String> toStringList(String value) {
        if (value == null) return Collections.emptyList();
        return gson.fromJson(value, new TypeToken<List<String>>() {}.getType());
    }
    @TypeConverter public static String fromStringList(List<String> list) {
        return list == null ? null : gson.toJson(list);
    }

    // ── Map<String, Object> → JSON (for sync payload) ─────────
    @TypeConverter public static Map<String, Object> toMap(String value) {
        if (value == null) return new HashMap<>();
        return gson.fromJson(value, new TypeToken<Map<String, Object>>() {}.getType());
    }
    @TypeConverter public static String fromMap(Map<String, Object> map) {
        return map == null ? null : gson.toJson(map);
    }
}
```

---

## 7. DAOs

### 7.1 StudentDao — All Features

```java
@Dao
public interface StudentDao {

    // ── INSERT ──────────────────────────────────────────────────
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    void insertStudent(StudentEntity student);

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    void insertStudents(List<StudentEntity> students);

    // ── UPDATE ──────────────────────────────────────────────────
    @Update
    int updateStudent(StudentEntity student);

    @Query("UPDATE students SET synced_at = :syncedAt WHERE id = :id")
    void markSynced(String id, long syncedAt);

    @Query("UPDATE students SET synced_at = :syncedAt WHERE id IN (:ids)")
    void markAllSynced(List<String> ids, long syncedAt);

    // ── SOFT DELETE ─────────────────────────────────────────────
    @Query("UPDATE students SET deleted_at = :deletedAt, updated_at = :deletedAt WHERE id = :id")
    int softDelete(String id, long deletedAt);

    // ── QUERIES ─────────────────────────────────────────────────

    @Query("SELECT * FROM students WHERE deleted_at IS NULL ORDER BY name ASC")
    LiveData<List<StudentEntity>> observeAll();

    @Query("SELECT * FROM students WHERE class_id = :classId AND deleted_at IS NULL ORDER BY roll_number ASC")
    LiveData<List<StudentEntity>> observeByClass(String classId);

    @Query("SELECT * FROM students WHERE id = :id AND deleted_at IS NULL")
    LiveData<StudentEntity> observeById(String id);

    @Query("SELECT * FROM students WHERE id = :id")
    StudentEntity getById(String id);  // synchronous — use on background thread

    // ── FTS SEARCH ───────────────────────────────────────────────
    @Query("""
        SELECT students.* FROM students
        JOIN students_fts ON students_fts.rowid = students.rowid
        WHERE students_fts MATCH :query
        AND students.deleted_at IS NULL
        ORDER BY students.name ASC
        """)
    List<StudentEntity> searchStudents(String query);

    // ── PAGINATION (for Paging 3) ───────────────────────────────
    @Query("SELECT * FROM students WHERE class_id = :classId AND deleted_at IS NULL ORDER BY roll_number ASC")
    PagingSource<Integer, StudentEntity> getStudentsPaged(String classId);

    // ── UNSYNCED — for sync engine ───────────────────────────────
    @Query("SELECT * FROM students WHERE synced_at IS NULL AND deleted_at IS NULL")
    List<StudentEntity> getUnsynced();

    // ── COUNT ───────────────────────────────────────────────────
    @Query("SELECT COUNT(*) FROM students WHERE class_id = :classId AND deleted_at IS NULL")
    LiveData<Integer> observeCountByClass(String classId);

    @Query("SELECT COUNT(*) FROM students WHERE status = 'ACTIVE' AND deleted_at IS NULL")
    int getTotalActiveStudents();

    // ── COMPLEX JOIN QUERY ──────────────────────────────────────
    @Query("""
        SELECT s.id, s.name, s.roll_number,
               c.name AS class_name, c.section,
               COUNT(a.id) AS total_days,
               SUM(CASE WHEN a.status = 'PRESENT' THEN 1 ELSE 0 END) AS present_days
        FROM students s
        LEFT JOIN classrooms c ON c.id = s.class_id
        LEFT JOIN attendance a ON a.student_id = s.id
        WHERE s.class_id = :classId AND s.deleted_at IS NULL
        GROUP BY s.id, s.name, s.roll_number, c.name, c.section
        ORDER BY s.roll_number ASC
        """)
    List<StudentAttendanceSummaryDto> getStudentAttendanceSummaries(String classId);

    // ── RELATION: Student with all attendance ────────────────────
    @Transaction
    @Query("SELECT * FROM students WHERE id = :studentId")
    StudentWithAttendance getStudentWithAttendance(String studentId);

    // ── RELATION: Student with marks ─────────────────────────────
    @Transaction
    @Query("SELECT * FROM students WHERE class_id = :classId AND deleted_at IS NULL")
    List<StudentWithMarks> getStudentsWithMarks(String classId);
}
```

### 7.2 AttendanceDao

```java
@Dao
public abstract class AttendanceDao {   // abstract class for @Transaction methods

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    public abstract void insertAttendance(AttendanceEntity attendance);

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    public abstract void insertBatch(List<AttendanceEntity> list);

    @Query("SELECT * FROM attendance WHERE class_id = :classId AND date = :date ORDER BY student_id")
    public abstract LiveData<List<AttendanceEntity>> observeByClassAndDate(String classId, long date);

    @Query("SELECT * FROM attendance WHERE student_id = :studentId ORDER BY date DESC")
    public abstract LiveData<List<AttendanceEntity>> observeByStudent(String studentId);

    // Monthly attendance per student
    @Query("""
        SELECT student_id,
               COUNT(*) AS total_days,
               SUM(CASE WHEN status = 'PRESENT' THEN 1 ELSE 0 END) AS present_days,
               SUM(CASE WHEN status = 'ABSENT'  THEN 1 ELSE 0 END) AS absent_days,
               SUM(CASE WHEN status = 'LATE'    THEN 1 ELSE 0 END) AS late_days,
               ROUND(SUM(CASE WHEN status = 'PRESENT' THEN 1.0 ELSE 0 END) * 100.0 / COUNT(*), 1) AS percentage
        FROM attendance
        WHERE class_id = :classId
          AND date BETWEEN :fromDate AND :toDate
        GROUP BY student_id
        """)
    public abstract List<MonthlyAttendanceDto> getMonthlyAttendance(String classId, long fromDate, long toDate);

    // Consecutive absences — students absent 3+ days in a row
    @Query("""
        SELECT student_id, COUNT(*) AS consecutive_absent
        FROM attendance
        WHERE status = 'ABSENT'
          AND date > :since
        GROUP BY student_id
        HAVING consecutive_absent >= :threshold
        """)
    public abstract List<ConsecutiveAbsentDto> getStudentsConsecutivelyAbsent(long since, int threshold);

    // Unsynced attendance for sync engine
    @Query("SELECT * FROM attendance WHERE synced_at IS NULL ORDER BY created_at ASC")
    public abstract List<AttendanceEntity> getUnsynced();

    @Query("UPDATE attendance SET synced_at = :ts WHERE id IN (:ids)")
    public abstract void markSynced(List<String> ids, long ts);

    // TRANSACTION: mark attendance for entire class
    @Transaction
    public void markClassAttendance(List<AttendanceEntity> attendanceList, String classId, long date) {
        // Delete existing for that day first (handle re-submission)
        deleteByClassAndDate(classId, date);
        // Insert new batch
        insertBatch(attendanceList);
        // Queue all for sync
        // (SyncQueueDao is injected via the abstract class trick below)
    }

    @Query("DELETE FROM attendance WHERE class_id = :classId AND date = :date")
    public abstract void deleteByClassAndDate(String classId, long date);
}
```

### 7.3 SyncQueueDao

```java
@Dao
public interface SyncQueueDao {

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    long enqueue(SyncQueueEntity item);

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    void enqueueAll(List<SyncQueueEntity> items);

    // Get pending items in order, skip those not yet ready for retry
    @Query("""
        SELECT * FROM sync_queue
        WHERE status = 'PENDING' AND next_retry_at <= :now
        ORDER BY created_at ASC
        LIMIT :limit
        """)
    List<SyncQueueEntity> getPendingItems(long now, int limit);

    @Query("UPDATE sync_queue SET status = 'IN_PROGRESS' WHERE id = :id")
    void markInProgress(long id);

    @Query("UPDATE sync_queue SET status = 'DONE' WHERE id = :id")
    void markDone(long id);

    @Query("""
        UPDATE sync_queue
        SET status = 'PENDING', retry_count = retry_count + 1,
            last_error = :error,
            next_retry_at = :nextRetry
        WHERE id = :id
        """)
    void markRetry(long id, String error, long nextRetry);

    @Query("UPDATE sync_queue SET status = 'FAILED', last_error = :error WHERE id = :id")
    void markFailed(long id, String error);

    @Query("SELECT COUNT(*) FROM sync_queue WHERE status = 'PENDING'")
    LiveData<Integer> observePendingCount();

    @Query("DELETE FROM sync_queue WHERE status = 'DONE'")
    int clearCompleted();
}
```

### 7.4 NotificationDao

```java
@Dao
public interface NotificationDao {

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    void insert(NotificationEntity notification);

    @Query("SELECT * FROM notifications ORDER BY created_at DESC")
    LiveData<List<NotificationEntity>> observeAll();

    @Query("SELECT COUNT(*) FROM notifications WHERE is_read = 0")
    LiveData<Integer> observeUnreadCount();

    @Query("UPDATE notifications SET is_read = 1 WHERE id = :id")
    void markRead(String id);

    @Query("UPDATE notifications SET is_read = 1")
    void markAllRead();

    @Query("DELETE FROM notifications WHERE created_at < :before")
    int deleteOlderThan(long before);
}
```

### 7.5 POJOs for DAO Results

```java
// Student with all its attendance records
public class StudentWithAttendance {
    @Embedded
    public StudentEntity student;

    @Relation(parentColumn = "id", entityColumn = "student_id")
    public List<AttendanceEntity> attendanceList;
}

// Student with all its marks
public class StudentWithMarks {
    @Embedded
    public StudentEntity student;

    @Relation(
        entity = MarksEntity.class,
        parentColumn = "id",
        entityColumn = "student_id"
    )
    public List<MarksEntity> marks;
}

// Attendance summary from JOIN
public class StudentAttendanceSummaryDto {
    public String id;
    public String name;
    @ColumnInfo(name = "roll_number") public String rollNumber;
    @ColumnInfo(name = "class_name") public String className;
    public String section;
    @ColumnInfo(name = "total_days") public int totalDays;
    @ColumnInfo(name = "present_days") public int presentDays;

    public float getPercentage() {
        return totalDays == 0 ? 0 : (presentDays * 100f / totalDays);
    }
}

public class MonthlyAttendanceDto {
    @ColumnInfo(name = "student_id") public String studentId;
    @ColumnInfo(name = "total_days") public int totalDays;
    @ColumnInfo(name = "present_days") public int presentDays;
    @ColumnInfo(name = "absent_days") public int absentDays;
    @ColumnInfo(name = "late_days") public int lateDays;
    public float percentage;
}
```

---

## 8. Database Class + Migrations

### 8.1 DatabaseView — Attendance Summary

```java
@DatabaseView(
    value = """
        SELECT
            s.id AS student_id,
            s.name AS student_name,
            s.roll_number,
            s.class_id,
            COUNT(a.id) AS total_days,
            SUM(CASE WHEN a.status = 'PRESENT' THEN 1 ELSE 0 END) AS present_days,
            SUM(CASE WHEN a.status = 'ABSENT' THEN 1 ELSE 0 END) AS absent_days,
            ROUND(SUM(CASE WHEN a.status='PRESENT' THEN 1.0 ELSE 0 END) * 100.0 / NULLIF(COUNT(a.id), 0), 1) AS attendance_pct
        FROM students s
        LEFT JOIN attendance a ON a.student_id = s.id
        WHERE s.deleted_at IS NULL
        GROUP BY s.id, s.name, s.roll_number, s.class_id
        """,
    viewName = "attendance_summary_view"
)
public class AttendanceSummaryView {
    @ColumnInfo(name = "student_id") public String studentId;
    @ColumnInfo(name = "student_name") public String studentName;
    @ColumnInfo(name = "roll_number") public String rollNumber;
    @ColumnInfo(name = "class_id") public String classId;
    @ColumnInfo(name = "total_days") public int totalDays;
    @ColumnInfo(name = "present_days") public int presentDays;
    @ColumnInfo(name = "absent_days") public int absentDays;
    @ColumnInfo(name = "attendance_pct") public float attendancePct;
}
```

### 8.2 AppDatabase

```java
@Database(
    entities = {
        StudentEntity.class,
        ClassRoomEntity.class,
        TeacherEntity.class,
        SubjectEntity.class,
        AttendanceEntity.class,
        MarksEntity.class,
        NotificationEntity.class,
        SyncQueueEntity.class,
        StudentFtsEntity.class
    },
    views = {AttendanceSummaryView.class},
    version = 3,
    exportSchema = true
)
@TypeConverters(AppTypeConverters.class)
public abstract class AppDatabase extends RoomDatabase {

    private static volatile AppDatabase INSTANCE;

    // DAOs
    public abstract StudentDao studentDao();
    public abstract AttendanceDao attendanceDao();
    public abstract SyncQueueDao syncQueueDao();
    public abstract NotificationDao notificationDao();
    public abstract AttendanceSummaryViewDao attendanceSummaryViewDao();

    public static AppDatabase getInstance(Context context) {
        if (INSTANCE == null) {
            synchronized (AppDatabase.class) {
                if (INSTANCE == null) {
                    INSTANCE = Room.databaseBuilder(
                            context.getApplicationContext(),
                            AppDatabase.class,
                            "smartschool.db"
                        )
                        .setJournalMode(JournalMode.WRITE_AHEAD_LOGGING)  // parallel reads
                        .addMigrations(MIGRATION_1_2, MIGRATION_2_3)
                        .addCallback(SEED_CALLBACK)
                        .build();
                }
            }
        }
        return INSTANCE;
    }

    // ── Migration 1→2: add tags column to students ─────────────
    static final Migration MIGRATION_1_2 = new Migration(1, 2) {
        @Override
        public void migrate(@NonNull SupportSQLiteDatabase db) {
            db.execSQL("ALTER TABLE students ADD COLUMN tags TEXT DEFAULT NULL");
        }
    };

    // ── Migration 2→3: create sync_queue table ─────────────────
    static final Migration MIGRATION_2_3 = new Migration(2, 3) {
        @Override
        public void migrate(@NonNull SupportSQLiteDatabase db) {
            db.execSQL(
                "CREATE TABLE IF NOT EXISTS sync_queue (" +
                "id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL," +
                "table_name TEXT NOT NULL," +
                "record_id TEXT NOT NULL," +
                "operation TEXT NOT NULL," +
                "payload TEXT," +
                "retry_count INTEGER NOT NULL DEFAULT 0," +
                "last_error TEXT," +
                "status TEXT NOT NULL DEFAULT 'PENDING'," +
                "created_at INTEGER NOT NULL," +
                "next_retry_at INTEGER NOT NULL DEFAULT 0)"
            );
            db.execSQL("CREATE INDEX idx_sync_status_created ON sync_queue (status, created_at)");
        }
    };

    // ── Seed callback — pre-populate on first install ───────────
    private static final Callback SEED_CALLBACK = new Callback() {
        @Override
        public void onCreate(@NonNull SupportSQLiteDatabase db) {
            Executors.newSingleThreadExecutor().execute(() -> {
                AppDatabase database = INSTANCE;
                // Insert default classes
                String[] grades = {"Grade 1", "Grade 2", "Grade 3", "Grade 4", "Grade 5"};
                String[] sections = {"A", "B"};
                for (String grade : grades) {
                    for (String section : sections) {
                        ClassRoomEntity room = new ClassRoomEntity();
                        room.id = UUID.randomUUID().toString();
                        room.name = grade;
                        room.section = section;
                        room.academicYear = "2024-25";
                        database.classRoomDao().insert(room);
                    }
                }
            });
        }
    };

    // ── Expose SupportSQLiteDatabase for benchmarking ───────────
    public SupportSQLiteDatabase getOpenDb() {
        return getOpenHelper().getWritableDatabase();
    }
}
```

---

## 9. Repository Layer

```java
public class AttendanceRepository {

    private final AttendanceDao attendanceDao;
    private final SyncQueueDao syncQueueDao;
    private final ApiService apiService;
    private final ExecutorService ioExecutor;
    private final Gson gson;

    public AttendanceRepository(AppDatabase db, ApiService apiService) {
        this.attendanceDao = db.attendanceDao();
        this.syncQueueDao = db.syncQueueDao();
        this.apiService = apiService;
        this.ioExecutor = Executors.newFixedThreadPool(3);
        this.gson = new Gson();
    }

    // ── MARK ATTENDANCE ──────────────────────────────────────────
    // Write to DB immediately (offline-first), then enqueue for sync
    public void markAttendance(List<AttendanceEntity> list, Callback<Void> callback) {
        ioExecutor.execute(() -> {
            try {
                // 1. Write to local DB first — instant feedback
                attendanceDao.insertBatch(list);

                // 2. Enqueue each record for sync
                List<SyncQueueEntity> syncItems = new ArrayList<>();
                for (AttendanceEntity a : list) {
                    SyncQueueEntity item = new SyncQueueEntity();
                    item.tableName = "attendance";
                    item.recordId = a.id;
                    item.operation = "INSERT";
                    item.payload = gson.toJson(a);
                    item.createdAt = System.currentTimeMillis();
                    item.nextRetryAt = 0;
                    syncItems.add(item);
                }
                syncQueueDao.enqueueAll(syncItems);

                callback.onSuccess(null);
            } catch (Exception e) {
                callback.onError(e.getMessage());
            }
        });
    }

    // ── OBSERVE ─────────────────────────────────────────────────
    public LiveData<List<AttendanceEntity>> observeByClassAndDate(String classId, long date) {
        return attendanceDao.observeByClassAndDate(classId, date);
    }

    public LiveData<Integer> observePendingSyncCount() {
        return syncQueueDao.observePendingCount();
    }

    // ── SYNC TO SERVER ─────────────────────────────────────────
    public void syncPendingAttendance() {
        ioExecutor.execute(() -> {
            List<SyncQueueEntity> pending = syncQueueDao.getPendingItems(
                System.currentTimeMillis(), 50
            );
            for (SyncQueueEntity item : pending) {
                syncQueueDao.markInProgress(item.id);
                try {
                    // Push to server
                    AttendanceEntity attendance = gson.fromJson(item.payload, AttendanceEntity.class);
                    Response<Void> response = apiService.syncAttendance(attendance).execute();

                    if (response.isSuccessful()) {
                        syncQueueDao.markDone(item.id);
                        attendanceDao.markSynced(
                            Collections.singletonList(attendance.id),
                            System.currentTimeMillis()
                        );
                    } else {
                        scheduleRetry(item, "HTTP " + response.code());
                    }
                } catch (IOException e) {
                    scheduleRetry(item, e.getMessage());
                }
            }
        });
    }

    // Exponential backoff: 1min, 2min, 4min, 8min, 16min...
    private void scheduleRetry(SyncQueueEntity item, String error) {
        int retryCount = item.retryCount + 1;
        if (retryCount > 5) {
            syncQueueDao.markFailed(item.id, error);
        } else {
            long backoffMs = (long) Math.pow(2, retryCount) * 60_000L;
            syncQueueDao.markRetry(item.id, error, System.currentTimeMillis() + backoffMs);
        }
    }

    // Generic callback interface
    public interface Callback<T> {
        void onSuccess(T result);
        void onError(String message);
    }
}
```

---

## 10. Threading

### 10.1 AttendanceHandlerThread — The Core Concurrency Pattern

```java
/**
 * HandlerThread for processing attendance operations sequentially.
 * Unlike ExecutorService (pool of threads), HandlerThread = ONE thread
 * with a MessageQueue. Perfect for ordered operations with no race conditions.
 */
public class AttendanceProcessor {

    private static final String TAG = "AttendanceProcessor";

    // Custom message types
    private static final int MSG_MARK_ATTENDANCE = 1;
    private static final int MSG_SYNC_BATCH      = 2;
    private static final int MSG_GENERATE_REPORT = 3;

    private final HandlerThread processorThread;
    private final Handler processorHandler;   // posts to background thread
    private final Handler mainHandler;        // posts back to main thread
    private final AttendanceRepository repository;

    public AttendanceProcessor(AttendanceRepository repository) {
        this.repository = repository;
        this.mainHandler = new Handler(Looper.getMainLooper());

        // Create named thread with BACKGROUND priority
        processorThread = new HandlerThread("AttendanceProcessor",
            Process.THREAD_PRIORITY_BACKGROUND);
        processorThread.start();

        // Handler tied to this thread's Looper
        processorHandler = new Handler(processorThread.getLooper()) {
            @Override
            public void handleMessage(@NonNull Message msg) {
                switch (msg.what) {
                    case MSG_MARK_ATTENDANCE:
                        handleMarkAttendance((MarkAttendancePayload) msg.obj);
                        break;
                    case MSG_SYNC_BATCH:
                        handleSyncBatch();
                        break;
                    case MSG_GENERATE_REPORT:
                        handleGenerateReport((String) msg.obj);
                        break;
                }
            }
        };
    }

    // ── Public API ───────────────────────────────────────────────

    public void markAttendance(List<AttendanceEntity> list, String classId, ProcessCallback callback) {
        Message msg = processorHandler.obtainMessage(MSG_MARK_ATTENDANCE);
        msg.obj = new MarkAttendancePayload(list, classId, callback);
        processorHandler.sendMessage(msg);
    }

    public void scheduleSyncBatch() {
        // Avoid duplicate sync messages — remove pending before posting
        processorHandler.removeMessages(MSG_SYNC_BATCH);
        processorHandler.sendEmptyMessageDelayed(MSG_SYNC_BATCH, 500); // debounce 500ms
    }

    public void generateMonthlyReport(String classId) {
        Message msg = processorHandler.obtainMessage(MSG_GENERATE_REPORT, classId);
        processorHandler.sendMessage(msg);
    }

    // ── Private handlers — all run on background thread ──────────

    private void handleMarkAttendance(MarkAttendancePayload payload) {
        try {
            // Runs on AttendanceProcessor thread — safe to do DB work
            repository.markAttendance(payload.attendanceList, new AttendanceRepository.Callback<Void>() {
                @Override public void onSuccess(Void result) {
                    mainHandler.post(() -> payload.callback.onSuccess());
                    // Schedule sync after marking
                    scheduleSyncBatch();
                }
                @Override public void onError(String message) {
                    mainHandler.post(() -> payload.callback.onError(message));
                }
            });
        } catch (Exception e) {
            mainHandler.post(() -> payload.callback.onError(e.getMessage()));
        }
    }

    private void handleSyncBatch() {
        Log.d(TAG, "Syncing attendance batch on thread: " + Thread.currentThread().getName());
        repository.syncPendingAttendance();
    }

    private void handleGenerateReport(String classId) {
        // Heavy computation on background thread
        List<MonthlyAttendanceDto> report = repository.generateMonthlyReport(classId);
        mainHandler.post(() -> {
            // Deliver to anyone observing this
        });
    }

    // ── Lifecycle ─────────────────────────────────────────────────

    public void destroy() {
        processorHandler.removeCallbacksAndMessages(null);
        processorThread.quitSafely();
    }

    // ── Inner classes ─────────────────────────────────────────────

    static class MarkAttendancePayload {
        List<AttendanceEntity> attendanceList;
        String classId;
        ProcessCallback callback;
        MarkAttendancePayload(List<AttendanceEntity> list, String id, ProcessCallback cb) {
            this.attendanceList = list; this.classId = id; this.callback = cb;
        }
    }

    public interface ProcessCallback {
        void onSuccess();
        void onError(String message);
    }
}
```

### 10.2 Handler for UI Progress Updates

```java
// In AttendanceFragment — show progress per student being marked
public class AttendanceMarkingCoordinator {

    private static final int MSG_UPDATE_PROGRESS = 100;
    private static final int MSG_MARK_COMPLETE = 101;
    private static final int MSG_MARK_ERROR = 102;

    private final Handler uiHandler;
    private ProgressCallback callback;

    public AttendanceMarkingCoordinator(ProgressCallback callback) {
        this.callback = callback;

        uiHandler = new Handler(Looper.getMainLooper()) {
            @Override
            public void handleMessage(@NonNull Message msg) {
                switch (msg.what) {
                    case MSG_UPDATE_PROGRESS:
                        callback.onProgress(msg.arg1, msg.arg2, (String) msg.obj);
                        break;
                    case MSG_MARK_COMPLETE:
                        callback.onComplete((Integer) msg.obj);
                        break;
                    case MSG_MARK_ERROR:
                        callback.onError((String) msg.obj);
                        break;
                }
            }
        };
    }

    public void markBulkAttendance(List<StudentEntity> students, String status, ExecutorService executor) {
        executor.execute(() -> {
            int total = students.size();
            int processed = 0;
            List<AttendanceEntity> batch = new ArrayList<>();

            for (StudentEntity student : students) {
                // Build attendance record
                AttendanceEntity a = new AttendanceEntity();
                a.id = UUID.randomUUID().toString();
                a.studentId = student.id;
                a.status = status;
                a.date = getDateOnly(System.currentTimeMillis());
                batch.add(a);
                processed++;

                // Post progress update to UI thread
                Message progressMsg = uiHandler.obtainMessage(MSG_UPDATE_PROGRESS);
                progressMsg.arg1 = processed;
                progressMsg.arg2 = total;
                progressMsg.obj = student.name;
                uiHandler.sendMessage(progressMsg);

                // Small delay to show smooth progress (remove in production)
                try { Thread.sleep(10); } catch (InterruptedException ignored) {}
            }

            // All done — notify UI
            uiHandler.obtainMessage(MSG_MARK_COMPLETE, processed).sendToTarget();
        });
    }

    private long getDateOnly(long timestamp) {
        Calendar cal = Calendar.getInstance();
        cal.setTimeInMillis(timestamp);
        cal.set(Calendar.HOUR_OF_DAY, 0);
        cal.set(Calendar.MINUTE, 0);
        cal.set(Calendar.SECOND, 0);
        cal.set(Calendar.MILLISECOND, 0);
        return cal.getTimeInMillis();
    }

    public interface ProgressCallback {
        void onProgress(int current, int total, String studentName);
        void onComplete(int totalMarked);
        void onError(String message);
    }
}
```

---

## 11. MVVM — ViewModels

### 11.1 AttendanceViewModel

```java
@HiltViewModel
public class AttendanceViewModel extends ViewModel {

    private final AttendanceRepository attendanceRepository;
    private final StudentRepository studentRepository;
    private final AttendanceProcessor attendanceProcessor;

    // Selected class and date
    private final MutableLiveData<String> selectedClassId = new MutableLiveData<>();
    private final MutableLiveData<Long> selectedDate = new MutableLiveData<>(getToday());

    // Students for selected class (drives attendance list)
    public final LiveData<List<StudentEntity>> students;

    // Attendance for selected class + date
    public final LiveData<List<AttendanceEntity>> attendance;

    // Pending sync count for badge
    public final LiveData<Integer> pendingSyncCount;

    // UI state
    private final MutableLiveData<UiState> uiState = new MutableLiveData<>(UiState.IDLE);
    private final MutableLiveData<String> errorMessage = new MutableLiveData<>();
    private final MutableLiveData<String> successMessage = new MutableLiveData<>();

    // Attendance map: studentId → status (for quick lookup)
    private final MutableLiveData<Map<String, String>> attendanceMap = new MutableLiveData<>(new HashMap<>());

    @Inject
    public AttendanceViewModel(AttendanceRepository attendanceRepository,
                               StudentRepository studentRepository) {
        this.attendanceRepository = attendanceRepository;
        this.studentRepository = studentRepository;
        this.attendanceProcessor = new AttendanceProcessor(attendanceRepository);

        // React to class selection change
        students = Transformations.switchMap(selectedClassId,
            classId -> classId != null
                ? studentRepository.observeByClass(classId)
                : new MutableLiveData<>(Collections.emptyList())
        );

        // React to both class and date change
        attendance = Transformations.switchMap(selectedClassId, classId -> {
            if (classId == null) return new MutableLiveData<>(Collections.emptyList());
            return Transformations.switchMap(selectedDate, date ->
                attendanceRepository.observeByClassAndDate(classId, date != null ? date : getToday())
            );
        });

        // Build attendance map from list
        attendance.observeForever(list -> {
            Map<String, String> map = new HashMap<>();
            if (list != null) {
                for (AttendanceEntity a : list) map.put(a.studentId, a.status);
            }
            attendanceMap.setValue(map);
        });

        pendingSyncCount = attendanceRepository.observePendingSyncCount();
    }

    // ── Public actions ─────────────────────────────────────────

    public void selectClass(String classId) { selectedClassId.setValue(classId); }
    public void selectDate(long date) { selectedDate.setValue(date); }

    public void markSingleAttendance(String studentId, AttendanceEntity.Status status) {
        String classId = selectedClassId.getValue();
        Long date = selectedDate.getValue();
        if (classId == null || date == null) return;

        AttendanceEntity entity = new AttendanceEntity();
        entity.id = UUID.randomUUID().toString();
        entity.studentId = studentId;
        entity.classId = classId;
        entity.date = date;
        entity.status = status.name();
        entity.createdAt = System.currentTimeMillis();

        attendanceProcessor.markAttendance(
            Collections.singletonList(entity),
            classId,
            new AttendanceProcessor.ProcessCallback() {
                @Override public void onSuccess() {
                    successMessage.postValue("Attendance marked");
                }
                @Override public void onError(String message) {
                    errorMessage.postValue("Failed: " + message);
                }
            }
        );
    }

    public void markAllPresent() {
        List<StudentEntity> studentList = students.getValue();
        if (studentList == null || studentList.isEmpty()) return;

        uiState.setValue(UiState.LOADING);
        String classId = selectedClassId.getValue();
        Long date = selectedDate.getValue();

        List<AttendanceEntity> batch = new ArrayList<>();
        for (StudentEntity s : studentList) {
            AttendanceEntity a = new AttendanceEntity();
            a.id = UUID.randomUUID().toString();
            a.studentId = s.id;
            a.classId = classId;
            a.date = date != null ? date : getToday();
            a.status = AttendanceEntity.Status.PRESENT.name();
            a.createdAt = System.currentTimeMillis();
            batch.add(a);
        }

        attendanceProcessor.markAttendance(batch, classId, new AttendanceProcessor.ProcessCallback() {
            @Override public void onSuccess() {
                uiState.postValue(UiState.IDLE);
                successMessage.postValue("All students marked present");
            }
            @Override public void onError(String message) {
                uiState.postValue(UiState.ERROR);
                errorMessage.postValue(message);
            }
        });
    }

    // ── Getters ────────────────────────────────────────────────
    public LiveData<UiState> getUiState() { return uiState; }
    public LiveData<String> getErrorMessage() { return errorMessage; }
    public LiveData<String> getSuccessMessage() { return successMessage; }
    public LiveData<Map<String, String>> getAttendanceMap() { return attendanceMap; }

    @Override
    protected void onCleared() {
        super.onCleared();
        attendanceProcessor.destroy();  // stop HandlerThread
    }

    private long getToday() {
        Calendar cal = Calendar.getInstance();
        cal.set(Calendar.HOUR_OF_DAY, 0);
        cal.set(Calendar.MINUTE, 0);
        cal.set(Calendar.SECOND, 0);
        cal.set(Calendar.MILLISECOND, 0);
        return cal.getTimeInMillis();
    }

    public enum UiState { IDLE, LOADING, ERROR, SUCCESS }
}
```

---

## 12. Activities

### 12.1 MainActivity

```java
@AndroidEntryPoint
public class MainActivity extends AppCompatActivity {

    private ActivityMainBinding binding;
    private NavController navController;
    private SharedViewModel sharedViewModel;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Edge-to-edge
        WindowCompat.setDecorFitsSystemWindows(getWindow(), false);

        binding = ActivityMainBinding.inflate(getLayoutInflater());
        setContentView(binding.getRoot());

        sharedViewModel = new ViewModelProvider(this).get(SharedViewModel.class);

        // Navigation setup
        NavHostFragment navHostFragment = (NavHostFragment) getSupportFragmentManager()
            .findFragmentById(R.id.nav_host_fragment);
        navController = navHostFragment.getNavController();

        // Bottom navigation
        NavigationUI.setupWithNavController(binding.bottomNav, navController);

        // Unread badge on notifications tab
        sharedViewModel.getUnreadNotificationCount().observe(this, count -> {
            BadgeDrawable badge = binding.bottomNav.getOrCreateBadge(R.id.nav_notifications);
            if (count != null && count > 0) {
                badge.setVisible(true);
                badge.setNumber(count);
            } else {
                badge.setVisible(false);
            }
        });

        // Pending sync indicator
        sharedViewModel.getPendingSyncCount().observe(this, count -> {
            binding.syncIndicator.setVisibility(
                count != null && count > 0 ? View.VISIBLE : View.GONE
            );
            if (count != null && count > 0) {
                binding.syncCount.setText(String.valueOf(count));
            }
        });

        // Handle FCM deep link intent
        handleIntent(getIntent());
    }

    @Override
    protected void onNewIntent(Intent intent) {
        super.onNewIntent(intent);
        handleIntent(intent);
    }

    private void handleIntent(Intent intent) {
        if (intent == null) return;
        String deepLink = intent.getStringExtra("deep_link");
        if ("attendance".equals(deepLink)) {
            navController.navigate(R.id.nav_attendance);
        } else if ("notifications".equals(deepLink)) {
            navController.navigate(R.id.nav_notifications);
        }
    }

    @Override
    protected void onResume() {
        super.onResume();
        // Register network receiver dynamically
        IntentFilter filter = new IntentFilter(ConnectivityManager.CONNECTIVITY_ACTION);
        registerReceiver(networkReceiver, filter);
    }

    @Override
    protected void onPause() {
        super.onPause();
        unregisterReceiver(networkReceiver);
    }

    private final BroadcastReceiver networkReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            if (isNetworkAvailable(context)) {
                sharedViewModel.triggerSync();
            }
        }
    };

    private boolean isNetworkAvailable(Context context) {
        ConnectivityManager cm = (ConnectivityManager) context
            .getSystemService(Context.CONNECTIVITY_SERVICE);
        if (cm == null) return false;
        NetworkCapabilities cap = cm.getNetworkCapabilities(cm.getActiveNetwork());
        return cap != null && cap.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET);
    }
}
```

### 12.2 AttendanceDetailActivity

```java
@AndroidEntryPoint
public class AttendanceDetailActivity extends AppCompatActivity {

    private ActivityAttendanceDetailBinding binding;
    private AttendanceMarkingCoordinator coordinator;
    private ExecutorService executor = Executors.newFixedThreadPool(2);

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        binding = ActivityAttendanceDetailBinding.inflate(getLayoutInflater());
        setContentView(binding.getRoot());

        coordinator = new AttendanceMarkingCoordinator(new AttendanceMarkingCoordinator.ProgressCallback() {
            @Override
            public void onProgress(int current, int total, String studentName) {
                // Called on main thread via Handler
                binding.progressBar.setMax(total);
                binding.progressBar.setProgress(current);
                binding.tvProgress.setText("Marking " + studentName + " (" + current + "/" + total + ")");
            }

            @Override
            public void onComplete(int totalMarked) {
                binding.progressBar.setVisibility(View.GONE);
                binding.tvProgress.setText("Done! Marked " + totalMarked + " students");
                Snackbar.make(binding.getRoot(), "Attendance saved", Snackbar.LENGTH_SHORT).show();
            }

            @Override
            public void onError(String message) {
                Snackbar.make(binding.getRoot(), "Error: " + message, Snackbar.LENGTH_LONG).show();
            }
        });

        binding.btnMarkAllPresent.setOnClickListener(v -> {
            binding.progressBar.setVisibility(View.VISIBLE);
            coordinator.markBulkAttendance(getCurrentStudents(), "PRESENT", executor);
        });
    }

    private List<StudentEntity> getCurrentStudents() {
        // return current student list
        return new ArrayList<>();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        executor.shutdown();
    }
}
```

---

## 13. Fragments

### 13.1 AttendanceFragment with Swipe Gesture + Sensor

```java
@AndroidEntryPoint
public class AttendanceFragment extends Fragment {

    private FragmentAttendanceBinding binding;
    private AttendanceViewModel viewModel;
    private AttendanceAdapter adapter;

    // Shake detector
    private SensorManager sensorManager;
    private Sensor accelerometer;
    private ShakeDetector shakeDetector;

    @Override
    public void onViewCreated(@NonNull View view, Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);

        viewModel = new ViewModelProvider(this).get(AttendanceViewModel.class);

        setupRecyclerView();
        setupSensors();
        setupDatePicker();
        observeViewModel();
    }

    private void setupRecyclerView() {
        adapter = new AttendanceAdapter(
            // Swipe right → PRESENT (handled via ItemTouchHelper)
            studentId -> viewModel.markSingleAttendance(studentId, AttendanceEntity.Status.PRESENT),
            // Swipe left → ABSENT
            studentId -> viewModel.markSingleAttendance(studentId, AttendanceEntity.Status.ABSENT),
            // Click to cycle status
            (studentId, currentStatus) -> {
                AttendanceEntity.Status next = cycleStatus(currentStatus);
                viewModel.markSingleAttendance(studentId, next);
            }
        );
        binding.recyclerView.setAdapter(adapter);
        binding.recyclerView.setHasFixedSize(true);

        // Swipe-to-mark using ItemTouchHelper
        ItemTouchHelper.SimpleCallback swipeCallback = new ItemTouchHelper.SimpleCallback(
            0, ItemTouchHelper.LEFT | ItemTouchHelper.RIGHT
        ) {
            @Override
            public boolean onMove(@NonNull RecyclerView rv,
                                  @NonNull RecyclerView.ViewHolder v,
                                  @NonNull RecyclerView.ViewHolder target) { return false; }

            @Override
            public void onSwiped(@NonNull RecyclerView.ViewHolder holder, int direction) {
                int position = holder.getAdapterPosition();
                String studentId = adapter.getStudentIdAt(position);
                if (direction == ItemTouchHelper.RIGHT) {
                    viewModel.markSingleAttendance(studentId, AttendanceEntity.Status.PRESENT);
                } else {
                    viewModel.markSingleAttendance(studentId, AttendanceEntity.Status.ABSENT);
                }
                adapter.notifyItemChanged(position); // reset swipe animation
            }

            @Override
            public void onChildDraw(@NonNull Canvas c, @NonNull RecyclerView rv,
                                    @NonNull RecyclerView.ViewHolder vh, float dX, float dY,
                                    int actionState, boolean isActive) {
                // Draw green/red background while swiping
                View itemView = vh.itemView;
                Paint paint = new Paint();
                if (dX > 0) { // swiping right → PRESENT (green)
                    paint.setColor(Color.parseColor("#4CAF50"));
                    c.drawRect(itemView.getLeft(), itemView.getTop(),
                        itemView.getLeft() + dX, itemView.getBottom(), paint);
                } else { // swiping left → ABSENT (red)
                    paint.setColor(Color.parseColor("#F44336"));
                    c.drawRect(itemView.getRight() + dX, itemView.getTop(),
                        itemView.getRight(), itemView.getBottom(), paint);
                }
                super.onChildDraw(c, rv, vh, dX, dY, actionState, isActive);
            }
        };
        new ItemTouchHelper(swipeCallback).attachToRecyclerView(binding.recyclerView);
    }

    private void setupSensors() {
        sensorManager = (SensorManager) requireContext().getSystemService(Context.SENSOR_SERVICE);
        accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);

        shakeDetector = new ShakeDetector(() -> {
            // Shake = refresh attendance list
            Snackbar.make(binding.getRoot(), "Refreshing...", Snackbar.LENGTH_SHORT).show();
            viewModel.refreshAttendance();
        });
    }

    private void observeViewModel() {
        // Combine students + attendance map into one UI update
        viewModel.getStudents().observe(getViewLifecycleOwner(), students -> {
            Map<String, String> map = viewModel.getAttendanceMap().getValue();
            adapter.submitList(students, map != null ? map : new HashMap<>());
        });

        viewModel.getAttendanceMap().observe(getViewLifecycleOwner(), map -> {
            List<StudentEntity> students = viewModel.getStudents().getValue();
            if (students != null) adapter.submitList(students, map);
        });

        viewModel.getPendingSyncCount().observe(getViewLifecycleOwner(), count -> {
            binding.syncBadge.setVisibility(count != null && count > 0 ? View.VISIBLE : View.GONE);
            binding.syncCount.setText(String.valueOf(count != null ? count : 0));
        });

        viewModel.getUiState().observe(getViewLifecycleOwner(), state -> {
            binding.progressBar.setVisibility(
                state == AttendanceViewModel.UiState.LOADING ? View.VISIBLE : View.GONE
            );
        });

        viewModel.getSuccessMessage().observe(getViewLifecycleOwner(), msg -> {
            if (msg != null) Snackbar.make(binding.getRoot(), msg, Snackbar.LENGTH_SHORT).show();
        });
    }

    @Override
    public void onResume() {
        super.onResume();
        if (accelerometer != null) {
            sensorManager.registerListener(shakeDetector, accelerometer, SensorManager.SENSOR_DELAY_UI);
        }
    }

    @Override
    public void onPause() {
        super.onPause();
        sensorManager.unregisterListener(shakeDetector);
    }

    @Override
    public void onDestroyView() {
        super.onDestroyView();
        binding = null;
    }

    private AttendanceEntity.Status cycleStatus(String current) {
        AttendanceEntity.Status[] statuses = AttendanceEntity.Status.values();
        int idx = 0;
        for (int i = 0; i < statuses.length; i++) {
            if (statuses[i].name().equals(current)) { idx = i; break; }
        }
        return statuses[(idx + 1) % statuses.length];
    }
}
```

---

## 14. Service

### 14.1 SyncService — Foreground Service

```java
public class SyncService extends Service {

    public static final String ACTION_START_SYNC = "com.smartschool.START_SYNC";
    public static final String ACTION_STOP_SYNC  = "com.smartschool.STOP_SYNC";

    private static final int NOTIFICATION_ID = 1001;
    private static final String CHANNEL_ID = "sync_channel";

    private AttendanceRepository attendanceRepository;
    private StudentRepository studentRepository;
    private HandlerThread syncThread;
    private Handler syncHandler;
    private boolean isRunning = false;

    @Override
    public void onCreate() {
        super.onCreate();
        createNotificationChannel();
        attendanceRepository = new AttendanceRepository(
            AppDatabase.getInstance(this),
            RetrofitClient.getInstance().getApiService()
        );
        studentRepository = new StudentRepository(AppDatabase.getInstance(this), null);

        // Dedicated thread for sync work
        syncThread = new HandlerThread("SyncThread", Process.THREAD_PRIORITY_BACKGROUND);
        syncThread.start();
        syncHandler = new Handler(syncThread.getLooper());
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        if (intent != null && ACTION_STOP_SYNC.equals(intent.getAction())) {
            stopSelf();
            return START_NOT_STICKY;
        }

        // Promote to foreground — prevents being killed
        startForeground(NOTIFICATION_ID, buildSyncNotification("Syncing data..."));
        isRunning = true;

        syncHandler.post(this::performSync);
        return START_STICKY;  // restart if killed
    }

    private void performSync() {
        try {
            // 1. Sync students
            updateNotification("Syncing students...");
            studentRepository.syncUnsynced();

            // 2. Sync attendance (most critical)
            updateNotification("Syncing attendance...");
            attendanceRepository.syncPendingAttendance();

            // 3. Fetch new notifications from server
            updateNotification("Fetching updates...");
            fetchServerNotifications();

            // Sync complete
            sendLocalNotification("Sync complete", "All data is up to date");

        } catch (Exception e) {
            Log.e("SyncService", "Sync failed", e);
            sendLocalNotification("Sync failed", e.getMessage());
        } finally {
            // Stop foreground after sync
            stopForeground(true);
            stopSelf();
        }
    }

    private void updateNotification(String message) {
        NotificationManager nm = getSystemService(NotificationManager.class);
        nm.notify(NOTIFICATION_ID, buildSyncNotification(message));
    }

    private Notification buildSyncNotification(String message) {
        Intent stopIntent = new Intent(this, SyncService.class);
        stopIntent.setAction(ACTION_STOP_SYNC);
        PendingIntent stopPi = PendingIntent.getService(this, 0, stopIntent,
            PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);

        return new NotificationCompat.Builder(this, CHANNEL_ID)
            .setContentTitle("SmartSchool Sync")
            .setContentText(message)
            .setSmallIcon(R.drawable.ic_sync)
            .setOngoing(true)
            .addAction(R.drawable.ic_stop, "Stop", stopPi)
            .build();
    }

    private void sendLocalNotification(String title, String message) {
        // Show result notification in separate channel
        NotificationCompat.Builder builder = new NotificationCompat.Builder(this, "general_channel")
            .setContentTitle(title)
            .setContentText(message)
            .setSmallIcon(R.drawable.ic_school)
            .setAutoCancel(true);

        NotificationManagerCompat.from(this).notify(1002, builder.build());
    }

    private void fetchServerNotifications() { /* Retrofit call to /api/notifications */ }

    private void createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            NotificationChannel channel = new NotificationChannel(
                CHANNEL_ID, "Background Sync", NotificationManager.IMPORTANCE_LOW
            );
            channel.setDescription("Shows sync progress");
            getSystemService(NotificationManager.class).createNotificationChannel(channel);
        }
    }

    @Override
    public void onDestroy() {
        isRunning = false;
        syncHandler.removeCallbacksAndMessages(null);
        syncThread.quitSafely();
        super.onDestroy();
    }

    @Nullable
    @Override
    public IBinder onBind(Intent intent) { return null; }

    // ── Static helper to start/stop ─────────────────────────────
    public static void start(Context context) {
        Intent intent = new Intent(context, SyncService.class);
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            context.startForegroundService(intent);
        } else {
            context.startService(intent);
        }
    }

    public static void stop(Context context) {
        Intent intent = new Intent(context, SyncService.class);
        intent.setAction(ACTION_STOP_SYNC);
        context.startService(intent);
    }
}
```

---

## 15. BroadcastReceivers

### 15.1 NetworkChangeReceiver

```java
public class NetworkChangeReceiver extends BroadcastReceiver {

    @Override
    public void onReceive(Context context, Intent intent) {
        if (!isNetworkAvailable(context)) return;

        // Network came back → trigger sync
        Log.d("NetworkReceiver", "Network available — starting sync");

        // Use WorkManager for reliable scheduling
        OneTimeWorkRequest syncWork = new OneTimeWorkRequest.Builder(SyncWorker.class)
            .setConstraints(new Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .build())
            .build();
        WorkManager.getInstance(context)
            .enqueueUniqueWork("immediate_sync",
                ExistingWorkPolicy.REPLACE,
                syncWork);
    }

    private boolean isNetworkAvailable(Context context) {
        ConnectivityManager cm = (ConnectivityManager) context
            .getSystemService(Context.CONNECTIVITY_SERVICE);
        if (cm == null) return false;
        NetworkCapabilities cap = cm.getNetworkCapabilities(cm.getActiveNetwork());
        return cap != null &&
            cap.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET) &&
            cap.hasCapability(NetworkCapabilities.NET_CAPABILITY_VALIDATED);
    }
}
```

### 15.2 BootReceiver — Restart Scheduled Sync on Boot

```java
public class BootReceiver extends BroadcastReceiver {

    @Override
    public void onReceive(Context context, Intent intent) {
        if (!Intent.ACTION_BOOT_COMPLETED.equals(intent.getAction()) &&
            !Intent.ACTION_MY_PACKAGE_REPLACED.equals(intent.getAction())) return;

        Log.d("BootReceiver", "Device booted — scheduling periodic sync");

        // Re-schedule WorkManager periodic sync (WorkManager survives reboot itself,
        // but this ensures our configuration is applied)
        PeriodicWorkRequest periodicSync = new PeriodicWorkRequest.Builder(
            SyncWorker.class, 30, TimeUnit.MINUTES
        )
        .setConstraints(new Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED)
            .build())
        .build();

        WorkManager.getInstance(context).enqueueUniquePeriodicWork(
            "periodic_sync",
            ExistingPeriodicWorkPolicy.KEEP,
            periodicSync
        );
    }
}
```

### 15.3 FCM Sync Trigger Receiver (Custom)

```java
public class SyncTriggerReceiver extends BroadcastReceiver {
    public static final String ACTION_SYNC = "com.smartschool.SYNC_NOW";

    @Override
    public void onReceive(Context context, Intent intent) {
        if (ACTION_SYNC.equals(intent.getAction())) {
            SyncService.start(context);
        }
    }
}
```

---

## 16. ContentProvider

```java
// Exposes student data to other apps (e.g., parent portal, admin tool)
public class StudentContentProvider extends ContentProvider {

    private static final String AUTHORITY = "com.smartschool.provider";
    private static final int STUDENTS_ALL  = 1;
    private static final int STUDENT_BY_ID = 2;

    private static final UriMatcher URI_MATCHER = new UriMatcher(UriMatcher.NO_MATCH);
    static {
        URI_MATCHER.addURI(AUTHORITY, "students",    STUDENTS_ALL);
        URI_MATCHER.addURI(AUTHORITY, "students/#",  STUDENT_BY_ID);  // # = number wildcard
    }

    public static final Uri STUDENTS_URI = Uri.parse("content://" + AUTHORITY + "/students");

    private AppDatabase db;

    @Override
    public boolean onCreate() {
        db = AppDatabase.getInstance(getContext());
        return true;
    }

    @Override
    public Cursor query(@NonNull Uri uri, String[] projection, String selection,
                        String[] selectionArgs, String sortOrder) {
        SupportSQLiteDatabase sqLiteDb = db.getOpenDb();
        switch (URI_MATCHER.match(uri)) {
            case STUDENTS_ALL:
                return sqLiteDb.query(
                    "SELECT id, name, roll_number, class_id FROM students WHERE deleted_at IS NULL ORDER BY name"
                );
            case STUDENT_BY_ID:
                String id = uri.getLastPathSegment();
                return sqLiteDb.query(
                    new SimpleSQLiteQuery(
                        "SELECT id, name, roll_number, class_id FROM students WHERE id = ?",
                        new Object[]{id}
                    )
                );
            default:
                throw new IllegalArgumentException("Unknown URI: " + uri);
        }
    }

    @Override
    public Uri insert(@NonNull Uri uri, ContentValues values) {
        // Other apps can add students via ContentProvider
        if (URI_MATCHER.match(uri) != STUDENTS_ALL) throw new IllegalArgumentException("Cannot insert");

        StudentEntity student = new StudentEntity();
        student.id = UUID.randomUUID().toString();
        student.name = values.getAsString("name");
        student.rollNumber = values.getAsString("roll_number");
        student.classId = values.getAsString("class_id");
        student.createdAt = System.currentTimeMillis();
        student.updatedAt = System.currentTimeMillis();

        db.studentDao().insertStudent(student);
        getContext().getContentResolver().notifyChange(uri, null);  // notify observers

        return Uri.withAppendedPath(STUDENTS_URI, student.id);
    }

    @Override
    public int update(@NonNull Uri uri, ContentValues values, String selection, String[] selectionArgs) {
        // Implement if needed
        return 0;
    }

    @Override
    public int delete(@NonNull Uri uri, String selection, String[] selectionArgs) {
        if (URI_MATCHER.match(uri) == STUDENT_BY_ID) {
            String id = uri.getLastPathSegment();
            return db.studentDao().softDelete(id, System.currentTimeMillis());
        }
        return 0;
    }

    @Override
    public String getType(@NonNull Uri uri) {
        switch (URI_MATCHER.match(uri)) {
            case STUDENTS_ALL:  return "vnd.android.cursor.dir/vnd.smartschool.student";
            case STUDENT_BY_ID: return "vnd.android.cursor.item/vnd.smartschool.student";
            default: return null;
        }
    }
}
```

---

## 17. FCM Push Notifications

### 17.1 SmartSchoolFCMService

```java
public class SmartSchoolFCMService extends FirebaseMessagingService {

    private static final String TAG = "FCMService";

    // Notification channels
    public static final String CHANNEL_ATTENDANCE    = "attendance";
    public static final String CHANNEL_ANNOUNCEMENTS = "announcements";
    public static final String CHANNEL_SYNC          = "sync";

    @Override
    public void onNewToken(@NonNull String token) {
        Log.d(TAG, "New FCM token: " + token);
        // Upload to your backend on background thread
        Executors.newSingleThreadExecutor().execute(() -> {
            // ApiClient.uploadFCMToken(token);
            // Also save locally for reference
            SharedPreferences prefs = getSharedPreferences("fcm_prefs", MODE_PRIVATE);
            prefs.edit().putString("fcm_token", token).apply();
        });
    }

    @Override
    public void onMessageReceived(@NonNull RemoteMessage message) {
        Log.d(TAG, "FCM message from: " + message.getFrom());

        Map<String, String> data = message.getData();
        String type = data.get("type");

        if (type == null) {
            // Show basic notification
            showBasicNotification(message);
            return;
        }

        switch (type) {
            case "ATTENDANCE_ALERT":
                handleAttendanceAlert(data);
                break;
            case "ANNOUNCEMENT":
                handleAnnouncement(data);
                break;
            case "SYNC_TRIGGER":
                handleSyncTrigger();
                break;
            case "MARKS_PUBLISHED":
                handleMarksPublished(data);
                break;
        }

        // Save to local DB regardless of type
        saveNotificationToDb(message, type);
    }

    private void handleAttendanceAlert(Map<String, String> data) {
        String studentName = data.get("student_name");
        String daysAbsent  = data.get("days_absent");
        String classId     = data.get("class_id");

        Intent intent = new Intent(this, MainActivity.class);
        intent.putExtra("deep_link", "attendance");
        intent.putExtra("class_id", classId);

        PendingIntent pi = PendingIntent.getActivity(this, 0, intent,
            PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);

        Notification notification = new NotificationCompat.Builder(this, CHANNEL_ATTENDANCE)
            .setSmallIcon(R.drawable.ic_person_off)
            .setContentTitle("Attendance Alert!")
            .setContentText(studentName + " has been absent for " + daysAbsent + " consecutive days")
            .setStyle(new NotificationCompat.BigTextStyle()
                .bigText("Please contact the guardian of " + studentName +
                    ". They have been absent for " + daysAbsent + " days."))
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .setCategory(NotificationCompat.CATEGORY_ALARM)
            .setContentIntent(pi)
            .setAutoCancel(true)
            .addAction(R.drawable.ic_call, "Call Guardian", buildCallPendingIntent(data.get("guardian_phone")))
            .build();

        NotificationManagerCompat.from(this).notify(generateNotifId(), notification);
    }

    private void handleAnnouncement(Map<String, String> data) {
        String title   = data.get("title");
        String message = data.get("message");
        String deepLink = data.getOrDefault("deep_link", "notifications");

        Intent intent = new Intent(this, MainActivity.class);
        intent.putExtra("deep_link", deepLink);
        PendingIntent pi = PendingIntent.getActivity(this, 0, intent,
            PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);

        Notification notification = new NotificationCompat.Builder(this, CHANNEL_ANNOUNCEMENTS)
            .setSmallIcon(R.drawable.ic_announcement)
            .setContentTitle(title)
            .setContentText(message)
            .setStyle(new NotificationCompat.BigTextStyle().bigText(message))
            .setPriority(NotificationCompat.PRIORITY_DEFAULT)
            .setContentIntent(pi)
            .setAutoCancel(true)
            .build();

        NotificationManagerCompat.from(this).notify(generateNotifId(), notification);
    }

    private void handleSyncTrigger() {
        // Silent notification — trigger sync without showing UI notification
        SyncService.start(this);
    }

    private void handleMarksPublished(Map<String, String> data) {
        String subject = data.get("subject");
        String examType = data.get("exam_type");

        Notification notification = new NotificationCompat.Builder(this, CHANNEL_ANNOUNCEMENTS)
            .setSmallIcon(R.drawable.ic_grade)
            .setContentTitle("Marks Published")
            .setContentText(examType + " marks for " + subject + " are now available")
            .setPriority(NotificationCompat.PRIORITY_DEFAULT)
            .setAutoCancel(true)
            .build();

        NotificationManagerCompat.from(this).notify(generateNotifId(), notification);
    }

    private void saveNotificationToDb(RemoteMessage message, String type) {
        Executors.newSingleThreadExecutor().execute(() -> {
            NotificationEntity entity = new NotificationEntity();
            entity.id = UUID.randomUUID().toString();
            entity.title = message.getNotification() != null
                ? message.getNotification().getTitle() : message.getData().get("title");
            entity.message = message.getNotification() != null
                ? message.getNotification().getBody() : message.getData().get("message");
            entity.type = type;
            entity.isRead = false;
            entity.createdAt = System.currentTimeMillis();
            entity.fcmMessageId = message.getMessageId();
            AppDatabase.getInstance(this).notificationDao().insert(entity);
        });
    }

    private void showBasicNotification(RemoteMessage message) {
        if (message.getNotification() == null) return;
        Notification notification = new NotificationCompat.Builder(this, CHANNEL_ANNOUNCEMENTS)
            .setContentTitle(message.getNotification().getTitle())
            .setContentText(message.getNotification().getBody())
            .setSmallIcon(R.drawable.ic_school)
            .setAutoCancel(true)
            .build();
        NotificationManagerCompat.from(this).notify(generateNotifId(), notification);
    }

    private PendingIntent buildCallPendingIntent(String phone) {
        Intent callIntent = new Intent(Intent.ACTION_DIAL, Uri.parse("tel:" + phone));
        return PendingIntent.getActivity(this, 1, callIntent,
            PendingIntent.FLAG_IMMUTABLE);
    }

    private int generateNotifId() {
        return (int) (System.currentTimeMillis() % 10000);
    }

    // ── Channel Setup — call from Application.onCreate() ─────────
    public static void createNotificationChannels(Context context) {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.O) return;
        NotificationManager nm = context.getSystemService(NotificationManager.class);

        NotificationChannel attendance = new NotificationChannel(
            CHANNEL_ATTENDANCE, "Attendance Alerts", NotificationManager.IMPORTANCE_HIGH);
        attendance.setDescription("Alerts for student absences");
        attendance.enableVibration(true);
        attendance.setLightColor(Color.RED);

        NotificationChannel announcements = new NotificationChannel(
            CHANNEL_ANNOUNCEMENTS, "Announcements", NotificationManager.IMPORTANCE_DEFAULT);
        announcements.setDescription("School announcements and updates");

        NotificationChannel sync = new NotificationChannel(
            CHANNEL_SYNC, "Sync", NotificationManager.IMPORTANCE_LOW);
        sync.setDescription("Background sync progress");
        sync.setShowBadge(false);

        nm.createNotificationChannels(Arrays.asList(attendance, announcements, sync));
    }
}
```

---

## 18. WorkManager

```java
public class SyncWorker extends Worker {

    private static final String TAG = "SyncWorker";

    public SyncWorker(@NonNull Context context, @NonNull WorkerParameters params) {
        super(context, params);
    }

    @NonNull
    @Override
    public Result doWork() {
        Log.d(TAG, "SyncWorker running on thread: " + Thread.currentThread().getName());

        try {
            AppDatabase db = AppDatabase.getInstance(getApplicationContext());
            AttendanceRepository repo = new AttendanceRepository(db,
                RetrofitClient.getInstance().getApiService());

            // Report progress
            setProgressAsync(new Data.Builder().putString("status", "Syncing attendance...").build());
            repo.syncPendingAttendance();

            setProgressAsync(new Data.Builder().putString("status", "Syncing students...").build());
            // studentRepository.syncUnsynced();

            // Output result
            Data outputData = new Data.Builder()
                .putString("result", "Sync successful")
                .putLong("synced_at", System.currentTimeMillis())
                .build();

            return Result.success(outputData);

        } catch (Exception e) {
            Log.e(TAG, "Sync failed: " + e.getMessage());

            if (getRunAttemptCount() < 3) {
                return Result.retry();      // exponential backoff
            } else {
                return Result.failure(new Data.Builder()
                    .putString("error", e.getMessage()).build());
            }
        }
    }

    // ── Schedule periodic sync ───────────────────────────────────
    public static void schedulePeriodicSync(Context context) {
        Constraints constraints = new Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED)
            .setRequiresBatteryNotLow(true)
            .build();

        PeriodicWorkRequest periodicSync = new PeriodicWorkRequest.Builder(
            SyncWorker.class, 30, TimeUnit.MINUTES
        )
        .setConstraints(constraints)
        .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 10, TimeUnit.MINUTES)
        .addTag("sync")
        .build();

        WorkManager.getInstance(context).enqueueUniquePeriodicWork(
            "smart_school_sync",
            ExistingPeriodicWorkPolicy.KEEP,  // don't replace if already scheduled
            periodicSync
        );
    }

    // ── Observe sync state ───────────────────────────────────────
    // In ViewModel or Activity:
    // WorkManager.getInstance(context)
    //   .getWorkInfosForUniqueWorkLiveData("smart_school_sync")
    //   .observe(this, infos -> { ... })
}
```

---

## 19. Sensors

### 19.1 ShakeDetector

```java
public class ShakeDetector implements SensorEventListener {

    private static final float SHAKE_THRESHOLD_GRAVITY = 2.7f;
    private static final int SHAKE_SLOP_TIME_MS        = 500;
    private static final int SHAKE_COUNT_RESET_TIME_MS = 3000;

    public interface OnShakeListener { void onShake(); }

    private final OnShakeListener listener;
    private float mGX, mGY, mGZ;
    private long mShakeTimestamp;
    private int mShakeCount;

    public ShakeDetector(OnShakeListener listener) {
        this.listener = listener;
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        // Low-pass filter to isolate gravity component
        final float alpha = 0.8f;
        mGX = alpha * mGX + (1 - alpha) * event.values[0];
        mGY = alpha * mGY + (1 - alpha) * event.values[1];
        mGZ = alpha * mGZ + (1 - alpha) * event.values[2];

        // High-pass filter to get user-induced motion
        float x = event.values[0] - mGX;
        float y = event.values[1] - mGY;
        float z = event.values[2] - mGZ;

        float gForce = (float) Math.sqrt(x*x + y*y + z*z) / SensorManager.GRAVITY_EARTH;

        if (gForce > SHAKE_THRESHOLD_GRAVITY) {
            long now = System.currentTimeMillis();
            if (mShakeTimestamp + SHAKE_SLOP_TIME_MS > now) return;
            if (mShakeTimestamp + SHAKE_COUNT_RESET_TIME_MS < now) mShakeCount = 0;
            mShakeTimestamp = now;
            mShakeCount++;
            if (mShakeCount >= 2) {  // 2 shakes = trigger
                mShakeCount = 0;
                listener.onShake();
            }
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {}
}
```

---

## 20. RecyclerView

### 20.1 AttendanceAdapter with DiffUtil + Multiple ViewTypes

```java
public class AttendanceAdapter extends RecyclerView.Adapter<RecyclerView.ViewHolder> {

    private static final int TYPE_STUDENT   = 0;
    private static final int TYPE_SEPARATOR = 1;

    private List<Object> items = new ArrayList<>(); // StudentEntity or SeparatorItem
    private Map<String, String> attendanceMap = new HashMap<>();

    private final AttendanceClickListener clickListener;
    private final AttendanceSwipeListener swipeListener;

    // DiffUtil callback
    private static final DiffUtil.ItemCallback<Object> DIFF_CALLBACK =
        new DiffUtil.ItemCallback<Object>() {
            @Override
            public boolean areItemsTheSame(@NonNull Object old, @NonNull Object neu) {
                if (old instanceof StudentEntity && neu instanceof StudentEntity) {
                    return ((StudentEntity) old).id.equals(((StudentEntity) neu).id);
                }
                return old.equals(neu);
            }

            @Override
            public boolean areContentsTheSame(@NonNull Object old, @NonNull Object neu) {
                if (old instanceof StudentEntity && neu instanceof StudentEntity) {
                    StudentEntity o = (StudentEntity) old;
                    StudentEntity n = (StudentEntity) neu;
                    return o.name.equals(n.name) && o.rollNumber.equals(n.rollNumber);
                }
                return old.equals(neu);
            }
        };

    private final AsyncListDiffer<Object> differ = new AsyncListDiffer<>(this, DIFF_CALLBACK);

    // ── ViewHolders ──────────────────────────────────────────────

    static class StudentViewHolder extends RecyclerView.ViewHolder {
        ItemAttendanceStudentBinding binding;

        StudentViewHolder(ItemAttendanceStudentBinding binding) {
            super(binding.getRoot());
            this.binding = binding;
        }

        void bind(StudentEntity student, String attendanceStatus,
                  AttendanceClickListener clickListener) {
            binding.tvName.setText(student.name);
            binding.tvRoll.setText("Roll: " + student.rollNumber);

            // Status chip
            AttendanceEntity.Status status = attendanceStatus != null
                ? AttendanceEntity.Status.valueOf(attendanceStatus)
                : null;

            binding.chipStatus.setText(status != null ? status.name() : "NOT MARKED");
            int chipColor = getChipColor(status);
            binding.chipStatus.setChipBackgroundColorResource(chipColor);

            // Student photo with LRU cache (via Glide)
            if (student.photoPath != null) {
                Glide.with(binding.getRoot())
                    .load(student.photoPath)
                    .placeholder(R.drawable.ic_person)
                    .circleCrop()
                    .into(binding.ivPhoto);
            } else {
                binding.ivPhoto.setImageResource(R.drawable.ic_person);
            }

            // Click to cycle status
            binding.getRoot().setOnClickListener(v ->
                clickListener.onStudentClick(student.id, attendanceStatus));

            // Present button
            binding.btnPresent.setOnClickListener(v ->
                clickListener.onMarkPresent(student.id));

            // Absent button
            binding.btnAbsent.setOnClickListener(v ->
                clickListener.onMarkAbsent(student.id));
        }

        private int getChipColor(AttendanceEntity.Status status) {
            if (status == null) return R.color.chip_not_marked;
            switch (status) {
                case PRESENT:  return R.color.chip_present;
                case ABSENT:   return R.color.chip_absent;
                case LATE:     return R.color.chip_late;
                default:       return R.color.chip_not_marked;
            }
        }
    }

    static class SeparatorViewHolder extends RecyclerView.ViewHolder {
        ItemSeparatorBinding binding;
        SeparatorViewHolder(ItemSeparatorBinding b) { super(b.getRoot()); this.binding = b; }
        void bind(String label) { binding.tvSeparator.setText(label); }
    }

    // ── Adapter methods ──────────────────────────────────────────

    public void submitList(List<StudentEntity> students, Map<String, String> attendanceMap) {
        this.attendanceMap = attendanceMap;

        // Build list with separators (A, B, C... grouping)
        List<Object> newItems = new ArrayList<>();
        String currentInitial = null;
        for (StudentEntity student : students) {
            String initial = student.name.substring(0, 1).toUpperCase();
            if (!initial.equals(currentInitial)) {
                newItems.add(new SeparatorItem(initial));
                currentInitial = initial;
            }
            newItems.add(student);
        }
        differ.submitList(newItems);
    }

    @Override
    public int getItemViewType(int position) {
        return differ.getCurrentList().get(position) instanceof SeparatorItem
            ? TYPE_SEPARATOR : TYPE_STUDENT;
    }

    @NonNull
    @Override
    public RecyclerView.ViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        LayoutInflater inflater = LayoutInflater.from(parent.getContext());
        if (viewType == TYPE_SEPARATOR) {
            return new SeparatorViewHolder(ItemSeparatorBinding.inflate(inflater, parent, false));
        }
        return new StudentViewHolder(ItemAttendanceStudentBinding.inflate(inflater, parent, false));
    }

    @Override
    public void onBindViewHolder(@NonNull RecyclerView.ViewHolder holder, int position) {
        Object item = differ.getCurrentList().get(position);
        if (holder instanceof StudentViewHolder && item instanceof StudentEntity) {
            StudentEntity student = (StudentEntity) item;
            ((StudentViewHolder) holder).bind(student, attendanceMap.get(student.id), clickListener);
        } else if (holder instanceof SeparatorViewHolder && item instanceof SeparatorItem) {
            ((SeparatorViewHolder) holder).bind(((SeparatorItem) item).label);
        }
    }

    @Override
    public int getItemCount() { return differ.getCurrentList().size(); }

    public String getStudentIdAt(int position) {
        Object item = differ.getCurrentList().get(position);
        return item instanceof StudentEntity ? ((StudentEntity) item).id : null;
    }

    // Inner classes
    static class SeparatorItem {
        String label;
        SeparatorItem(String label) { this.label = label; }
    }

    interface AttendanceClickListener {
        void onStudentClick(String studentId, String currentStatus);
        void onMarkPresent(String studentId);
        void onMarkAbsent(String studentId);
    }

    interface AttendanceSwipeListener {
        void onSwipeRight(String studentId);
        void onSwipeLeft(String studentId);
    }
}
```

---

## 21. Performance Engineering

### 21.1 Benchmark Test (for Interview: "knack for benchmarking")

```java
/**
 * Interview point: "I benchmark my Room queries to ensure they
 * complete within 16ms so they don't block the UI thread."
 */
public class DatabaseBenchmark {

    private final AppDatabase db;
    private static final String TAG = "Benchmark";

    public DatabaseBenchmark(AppDatabase db) { this.db = db; }

    // Run on background thread via HandlerThread
    public void runAllBenchmarks(Handler resultHandler) {
        HandlerThread benchmarkThread = new HandlerThread("BenchmarkThread");
        benchmarkThread.start();
        new Handler(benchmarkThread.getLooper()).post(() -> {
            Map<String, Long> results = new LinkedHashMap<>();
            results.put("insertStudent", benchmarkInsert());
            results.put("queryAllStudents", benchmarkQueryAll());
            results.put("joinQuery", benchmarkJoinQuery());
            results.put("ftsSearch", benchmarkFtsSearch());
            resultHandler.post(() -> logResults(results));
            benchmarkThread.quitSafely();
        });
    }

    private long benchmarkInsert() {
        long start = System.currentTimeMillis();
        StudentEntity s = new StudentEntity();
        s.id = UUID.randomUUID().toString();
        s.name = "Benchmark Student";
        s.rollNumber = "BM001";
        s.createdAt = s.updatedAt = System.currentTimeMillis();
        db.studentDao().insertStudent(s);
        long elapsed = System.currentTimeMillis() - start;
        Log.d(TAG, "Insert: " + elapsed + "ms");
        return elapsed;
    }

    private long benchmarkQueryAll() {
        long start = System.currentTimeMillis();
        // Remove observer — synchronous version for benchmark
        int count = db.studentDao().getTotalActiveStudents();
        long elapsed = System.currentTimeMillis() - start;
        Log.d(TAG, "QueryAll (" + count + " rows): " + elapsed + "ms");
        return elapsed;
    }

    private long benchmarkJoinQuery() {
        long start = System.currentTimeMillis();
        db.studentDao().getStudentAttendanceSummaries("class_id_test");
        long elapsed = System.currentTimeMillis() - start;
        Log.d(TAG, "JOIN query: " + elapsed + "ms");
        return elapsed;
    }

    private long benchmarkFtsSearch() {
        long start = System.currentTimeMillis();
        db.studentDao().searchStudents("john*");
        long elapsed = System.currentTimeMillis() - start;
        Log.d(TAG, "FTS search: " + elapsed + "ms");
        return elapsed;
    }

    private void logResults(Map<String, Long> results) {
        StringBuilder sb = new StringBuilder("=== BENCHMARK RESULTS ===\n");
        for (Map.Entry<String, Long> entry : results.entrySet()) {
            sb.append(String.format("%-25s: %dms %s\n",
                entry.getKey(), entry.getValue(),
                entry.getValue() > 16 ? "⚠️ SLOW" : "✅"
            ));
        }
        Log.d(TAG, sb.toString());
    }
}
```

### 21.2 Memory Optimization — Student Photos

```java
public class PhotoManager {

    // LRU cache for decoded bitmaps — 1/8th of available heap
    private final LruCache<String, Bitmap> memoryCache;

    public PhotoManager() {
        int maxMemory = (int) (Runtime.getRuntime().maxMemory() / 1024);
        int cacheSize = maxMemory / 8;
        memoryCache = new LruCache<String, Bitmap>(cacheSize) {
            @Override
            protected int sizeOf(String key, Bitmap bitmap) {
                return bitmap.getByteCount() / 1024; // KB
            }
        };
    }

    // Decode large image efficiently — never load full resolution
    public Bitmap decodeSampledBitmap(String filePath, int reqWidth, int reqHeight) {
        // First pass — decode size only
        BitmapFactory.Options options = new BitmapFactory.Options();
        options.inJustDecodeBounds = true;
        BitmapFactory.decodeFile(filePath, options);

        // Calculate inSampleSize
        options.inSampleSize = calculateInSampleSize(options, reqWidth, reqHeight);
        options.inJustDecodeBounds = false;
        options.inPreferredConfig = Bitmap.Config.RGB_565;  // 16-bit = half memory of ARGB_8888

        return BitmapFactory.decodeFile(filePath, options);
    }

    private int calculateInSampleSize(BitmapFactory.Options options, int reqW, int reqH) {
        int height = options.outHeight;
        int width = options.outWidth;
        int inSampleSize = 1;

        if (height > reqH || width > reqW) {
            int halfHeight = height / 2;
            int halfWidth = width / 2;
            while ((halfHeight / inSampleSize) >= reqH && (halfWidth / inSampleSize) >= reqW) {
                inSampleSize *= 2;
            }
        }
        return inSampleSize;
    }

    public Bitmap getBitmapFromCache(String key) { return memoryCache.get(key); }
    public void putBitmapToCache(String key, Bitmap bm) { memoryCache.put(key, bm); }
}
```

### 21.3 RecyclerView Performance Flags

```java
// In AttendanceFragment.setupRecyclerView():
RecyclerView rv = binding.recyclerView;
rv.setHasFixedSize(true);          // Don't re-measure RV when adapter changes
rv.setItemViewCacheSize(20);        // Keep 20 off-screen views cached
rv.setDrawingCacheEnabled(true);
rv.setDrawingCacheQuality(View.DRAWING_CACHE_QUALITY_HIGH);

// Use LinearLayoutManager with initial prefetch
LinearLayoutManager lm = new LinearLayoutManager(requireContext());
lm.setInitialPrefetchItemCount(8); // prefetch 8 items during fast scroll
rv.setLayoutManager(lm);

// Optimize Glide for RecyclerView
@Override
public void onViewRecycled(@NonNull StudentViewHolder holder) {
    Glide.with(holder.binding.ivPhoto).clear(holder.binding.ivPhoto);
}
```

---

## 22. AndroidManifest.xml

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.smartschool">

    <!-- Network -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />

    <!-- Storage / Camera -->
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />

    <!-- Sensors -->
    <uses-feature android:name="android.hardware.sensor.accelerometer" android:required="false" />
    <uses-feature android:name="android.hardware.sensor.gyroscope" android:required="false" />

    <!-- Boot + Notifications -->
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />

    <application
        android:name=".SmartSchoolApp"
        android:label="@string/app_name"
        android:icon="@mipmap/ic_launcher"
        android:theme="@style/Theme.SmartSchool"
        android:networkSecurityConfig="@xml/network_security_config"
        android:usesCleartextTraffic="false">

        <!-- Activities -->
        <activity android:name=".ui.MainActivity"
            android:exported="true"
            android:launchMode="singleTop"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity android:name=".ui.AttendanceDetailActivity"
            android:exported="false"
            android:parentActivityName=".ui.MainActivity" />

        <!-- Services -->
        <service android:name=".service.SyncService"
            android:exported="false"
            android:foregroundServiceType="dataSync" />

        <service android:name=".fcm.SmartSchoolFCMService"
            android:exported="false">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT"/>
            </intent-filter>
        </service>

        <!-- Broadcast Receivers -->
        <receiver android:name=".receiver.BootReceiver"
            android:exported="false"
            android:enabled="true">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
                <action android:name="android.intent.action.MY_PACKAGE_REPLACED" />
            </intent-filter>
        </receiver>

        <receiver android:name=".receiver.SyncTriggerReceiver"
            android:exported="false">
            <intent-filter>
                <action android:name="com.smartschool.SYNC_NOW" />
            </intent-filter>
        </receiver>

        <!-- ContentProvider -->
        <provider
            android:name=".provider.StudentContentProvider"
            android:authorities="com.smartschool.provider"
            android:exported="false"
            android:grantUriPermissions="true" />

        <!-- FileProvider for sharing student data / reports -->
        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="com.smartschool.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_provider_paths" />
        </provider>

    </application>
</manifest>
```

---

## 23. Gradle + Dependencies

```groovy
// app/build.gradle
plugins {
    id 'com.android.application'
    id 'com.google.gms.google-services'
    id 'com.google.dagger.hilt.android'
    id 'androidx.navigation.safeargs'
    id 'com.google.firebase.crashlytics'
    annotationProcessor 'com.google.dagger:hilt-compiler:2.x'
}

android {
    compileSdk 35
    defaultConfig {
        applicationId "com.smartschool"
        minSdk 23
        targetSdk 35
        versionCode 1
        versionName "1.0.0"

        // Export Room schema for migration testing
        javaCompileOptions {
            annotationProcessorOptions {
                arguments += ["room.schemaLocation": "$projectDir/schemas",
                              "room.incremental": "true"]
            }
        }
    }

    buildTypes {
        debug {
            applicationIdSuffix ".debug"
            buildConfigField "String", "API_URL", '"https://dev.smartschool.com/api/v1/"'
        }
        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            buildConfigField "String", "API_URL", '"https://api.smartschool.com/v1/"'
        }
    }

    buildFeatures { viewBinding true; buildConfig true }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
}

dependencies {
    // Room
    def room_version = "2.6.1"
    implementation "androidx.room:room-runtime:$room_version"
    implementation "androidx.room:room-rxjava3:$room_version"
    implementation "androidx.room:room-paging:$room_version"
    annotationProcessor "androidx.room:room-compiler:$room_version"
    testImplementation "androidx.room:room-testing:$room_version"

    // Jetpack
    implementation "androidx.lifecycle:lifecycle-viewmodel:2.8.0"
    implementation "androidx.lifecycle:lifecycle-livedata:2.8.0"
    implementation "androidx.navigation:navigation-fragment:2.7.7"
    implementation "androidx.navigation:navigation-ui:2.7.7"
    implementation "androidx.paging:paging-runtime:3.3.0"
    implementation "androidx.work:work-runtime:2.9.0"

    // Hilt DI
    implementation "com.google.dagger:hilt-android:2.51"
    implementation "androidx.hilt:hilt-work:1.2.0"
    annotationProcessor "com.google.dagger:hilt-compiler:2.51"
    annotationProcessor "androidx.hilt:hilt-compiler:1.2.0"

    // Networking
    implementation "com.squareup.retrofit2:retrofit:2.11.0"
    implementation "com.squareup.retrofit2:converter-gson:2.11.0"
    implementation "com.squareup.okhttp3:okhttp:4.12.0"
    implementation "com.squareup.okhttp3:logging-interceptor:4.12.0"

    // Firebase
    implementation platform("com.google.firebase:firebase-bom:33.0.0")
    implementation "com.google.firebase:firebase-messaging"
    implementation "com.google.firebase:firebase-crashlytics"
    implementation "com.google.firebase:firebase-analytics"

    // Image loading
    implementation "com.github.bumptech.glide:glide:4.16.0"
    annotationProcessor "com.github.bumptech.glide:compiler:4.16.0"

    // CameraX
    implementation "androidx.camera:camera-camera2:1.3.3"
    implementation "androidx.camera:camera-lifecycle:1.3.3"
    implementation "androidx.camera:camera-view:1.3.3"

    // Material Design 3
    implementation "com.google.android.material:material:1.12.0"

    // Utilities
    implementation "com.google.code.gson:gson:2.10.1"
    implementation "com.jakewharton.timber:timber:5.0.1"

    // RxJava
    implementation "io.reactivex.rxjava3:rxjava:3.1.8"
    implementation "io.reactivex.rxjava3:rxandroid:3.0.2"

    // Testing
    testImplementation "junit:junit:4.13.2"
    testImplementation "org.mockito:mockito-core:5.8.0"
    testImplementation "androidx.arch.core:core-testing:2.2.0"
    androidTestImplementation "androidx.test.ext:junit:1.1.5"
    androidTestImplementation "androidx.test.espresso:espresso-core:3.5.1"
    androidTestImplementation "androidx.test:rules:1.5.0"
    debugImplementation "com.squareup.leakcanary:leakcanary-android:2.13"
}
```

---

## 24. GitHub Actions CI/CD

```yaml
# .github/workflows/android.yml
name: SmartSchool Android CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: gradle-${{ hashFiles('**/*.gradle*') }}

      - name: Make gradlew executable
        run: chmod +x ./gradlew

      - name: Run Lint
        run: ./gradlew lintDebug

      - name: Run Unit Tests
        run: ./gradlew testDebugUnitTest

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: app/build/reports/

  build-apk:
    runs-on: ubuntu-latest
    needs: lint-and-test
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: '17', distribution: 'temurin' }

      - name: Decode Keystore
        run: echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 -d > app/keystore.jks

      - name: Build Release APK
        run: ./gradlew assembleRelease
        env:
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}

      - name: Upload to Firebase App Distribution
        uses: wzieba/Firebase-Distribution-Github-Action@v1
        with:
          appId: ${{ secrets.FIREBASE_APP_ID }}
          serviceCredentialsFileContent: ${{ secrets.CREDENTIAL_FILE }}
          groups: testers
          releaseNotes: "Auto build from ${{ github.sha }}"
          file: app/build/outputs/apk/release/app-release.apk
```

---

## 25. Interview Talking Points (Memorize These)

### On Architecture (MVVM)
> *"I chose MVVM because it provides the cleanest separation between UI and business logic. ViewModel survives configuration changes, so when the user rotates the device, no data is lost and no API calls are re-made. LiveData is lifecycle-aware, so I never get NPE crashes from updating a destroyed Fragment."*

### On Offline-First + SyncQueue
> *"The core of SmartSchool is the SyncQueue table. Every write operation — whether there's internet or not — first writes to the local Room DB, then inserts a record into sync_queue with the full JSON payload. When network is available, the SyncService picks items from the queue in order and pushes them to the server. This means teachers can mark 300 students' attendance offline on a school trip, and everything syncs perfectly when they return."*

### On Handler/Looper/HandlerThread
> *"I use HandlerThread for the attendance processing pipeline. Unlike ExecutorService which uses a thread pool, HandlerThread gives me a single background thread with its own Looper and MessageQueue. This means attendance marking operations are always processed in order — no race conditions. I send Messages with different `what` codes: 1 for marking, 2 for syncing, 3 for report generation. The mainHandler bridges back to the UI thread for progress updates."*

### On Room Performance
> *"I index every foreign key column, every WHERE column, and every ORDER BY column. Room's WAL mode allows concurrent reads with writes — critical when the sync service is writing while the UI is reading. I benchmark all queries — a JOIN across attendance and students should complete in under 5ms for 500 students. I use FTS4 for the student search so it stays fast even with 1000+ students. DiffUtil in RecyclerView means the list updates animate per-item instead of full refresh."*

### On Why Room over SQLite
> *"Room catches SQL errors at compile time — I had a case where I misspelled a column name in a query. With raw SQLite it would have been a runtime crash in production. Room caught it during build. Also, Room's generated code handles cursor cleanup, threading checks, and transaction wrapping. Every DAO method that returns List will throw an exception if called on the main thread — this enforces good threading discipline."*

### On FCM + Notifications
> *"I implemented three notification channels: high-importance for attendance alerts (vibration, lights), default for announcements, and low-importance with no badge for sync progress. When FCM arrives, I first save it to the notifications Room table so it appears in the in-app notification center even after the user dismisses the system notification. For consecutive absence detection, a WorkManager job runs nightly checking the attendance table for students absent 3+ consecutive days and triggers an FCM to the relevant teacher via the backend."*

### On All Android Components
> *"SmartSchool uses all four: Activity (MainActivity, AttendanceDetailActivity), Fragment (Dashboard, Students, Attendance, Marks, Timetable, Notifications), Service (SyncService as a foreground service with dataSync type), BroadcastReceiver (BootReceiver to reschedule WorkManager after reboot, NetworkChangeReceiver to trigger sync when WiFi connects, FCM notification receiver), and ContentProvider to expose student data to a parent portal companion app securely via content:// URIs."*

### On Sensors
> *"I implemented shake-to-refresh in AttendanceFragment using the accelerometer. I apply a low-pass filter to isolate gravity from the raw sensor values, then a high-pass filter to detect user-induced motion. If the g-force exceeds 2.7G twice within 500ms, it's classified as a shake. I unregister the listener in onPause() — always critical for battery life and preventing leaks."*

### On ContentProvider
> *"I exposed student data via a ContentProvider so the parent portal Android app can query it securely without requiring root or direct DB access. The ContentProvider uses a UriMatcher to route content://com.smartschool.provider/students to a Room query. I only expose safe columns (id, name, roll, class) — sensitive data like phone numbers requires a permission check."*

---

## Project Folder Structure

```
app/src/main/java/com/smartschool/
├── SmartSchoolApp.java           ← Application class, DI init, NotificationChannels
├── data/
│   ├── db/
│   │   ├── AppDatabase.java      ← Room DB + Migrations
│   │   ├── entity/               ← All @Entity classes
│   │   ├── dao/                  ← All @Dao interfaces
│   │   ├── view/                 ← @DatabaseView classes
│   │   └── dto/                  ← POJOs for JOIN results
│   ├── repository/               ← Repository classes
│   ├── network/
│   │   ├── ApiService.java       ← Retrofit interface
│   │   └── RetrofitClient.java   ← OkHttp + Retrofit setup
│   └── converters/
│       └── AppTypeConverters.java
├── di/
│   ├── DatabaseModule.java       ← Hilt database/DAO providers
│   └── NetworkModule.java        ← Hilt Retrofit/OkHttp providers
├── ui/
│   ├── MainActivity.java
│   ├── attendance/
│   │   ├── AttendanceFragment.java
│   │   ├── AttendanceViewModel.java
│   │   └── AttendanceAdapter.java
│   ├── students/
│   │   ├── StudentsFragment.java
│   │   ├── StudentViewModel.java
│   │   └── StudentAdapter.java
│   ├── dashboard/
│   │   └── DashboardFragment.java
│   └── notifications/
│       └── NotificationsFragment.java
├── service/
│   └── SyncService.java          ← Foreground service
├── worker/
│   └── SyncWorker.java           ← WorkManager worker
├── receiver/
│   ├── BootReceiver.java
│   ├── NetworkChangeReceiver.java
│   └── SyncTriggerReceiver.java
├── provider/
│   └── StudentContentProvider.java
├── fcm/
│   └── SmartSchoolFCMService.java
├── processor/
│   └── AttendanceProcessor.java  ← HandlerThread
├── sensor/
│   └── ShakeDetector.java
└── util/
    ├── PhotoManager.java
    ├── DatabaseBenchmark.java
    └── NetworkUtils.java
```

---

*Last updated: 2026*

**The 3-line answer for "tell me about your project":**
> *"SmartSchool is an offline-first school attendance and grades management system. Every operation works without internet — data is stored in Room DB first, queued for sync, and uploaded when connectivity returns via a foreground service. It uses MVVM, all four Android components, HandlerThread for concurrent attendance processing, FCM for real-time alerts, and shake-to-refresh via accelerometer."*

*That one answer alone covers every bullet point in the JD.*
