# Android Zero → Engineer: The Complete Roadmap
> **Tailored to:** Android SDK · Java · Room · REST APIs · UI Design · Threading · Performance · Sensors · FCM · CI/CD
>
> **Goal:** Not someone who copies code from Stack Overflow — someone who understands the Android platform deeply enough to build high-performance, production-ready applications and make architectural decisions that scale.

---

## Table of Contents

1. [Engineer vs Developer Mindset](#0-engineer-vs-developer-mindset)
2. [Phase 1 — Java for Android (Complete Mastery)](#phase-1--java-for-android-complete-mastery)
3. [Phase 2 — Android Foundations](#phase-2--android-foundations)
4. [Phase 3 — Android SDK Deep Dive](#phase-3--android-sdk-deep-dive)
5. [Phase 4 — Android UI Development](#phase-4--android-ui-development)
6. [Phase 5 — Multi-Screen & Responsive Design](#phase-5--multi-screen--responsive-design)
7. [Phase 6 — Material Design (Google's Design System)](#phase-6--material-design)
8. [Phase 7 — Data Layer: SQLite, Room & Offline Storage](#phase-7--data-layer-sqlite-room--offline-storage)
9. [Phase 8 — Networking & REST APIs](#phase-8--networking--rest-apis)
10. [Phase 9 — Threading & Concurrency](#phase-9--threading--concurrency)
11. [Phase 10 — Performance Engineering](#phase-10--performance-engineering)
12. [Phase 11 — Sensors & Hardware](#phase-11--sensors--hardware)
13. [Phase 12 — Push Notifications & Cloud Messaging](#phase-12--push-notifications--cloud-messaging)
14. [Phase 13 — Architecture Patterns](#phase-13--architecture-patterns)
15. [Phase 14 — Dependency Injection](#phase-14--dependency-injection)
16. [Phase 15 — Testing & Quality Engineering](#phase-15--testing--quality-engineering)
17. [Phase 16 — CI/CD & Deployment](#phase-16--cicd--deployment)
18. [Phase 17 — Open-Source Ecosystem](#phase-17--open-source-ecosystem)
19. [Phase 18 — Android Internals & Build System](#phase-18--android-internals--build-system)
20. [Phase 19 — Build Your Own Android Libraries](#phase-19--build-your-own-android-libraries)
21. [Month-by-Month Timeline](#month-by-month-timeline)
22. [Projects to Build at Each Level](#projects-to-build-at-each-level)

---

## 0. Engineer vs Developer Mindset

| Dimension | Android Developer | Android Engineer |
|---|---|---|
| **Java** | Uses Java to write features | Understands JVM, memory model, GC, concurrency |
| **UI** | Copies XML layouts | Understands View measurement, drawing, touch system |
| **Performance** | "App is slow" | "Overdraw on frame 3, UI thread blocked 24ms, fix: move DB call to worker thread" |
| **Threading** | Uses AsyncTask (deprecated) | Understands Looper/Handler/HandlerThread, ExecutorService, LiveData |
| **Architecture** | Puts everything in Activity | Designs MVVM + Repository + clean separation |
| **Room** | Defines DAOs | Understands Room's generated code, query optimization, migration strategies |
| **Crash** | Reads Crashlytics | Reads stack trace, understands ANR, knows which thread threw |
| **Build** | Clicks Run | Understands Gradle, build variants, ProGuard/R8, manifest merge |
| **Code quality** | Makes it work | Makes it testable, readable, maintainable, and documented |
| **JD skill** | "Translate wireframes to code" | Builds reusable component system, identifies and fixes bottlenecks proactively |

> **Engineer rule:** Every time something works without you understanding why, that is a gap. Close it.

---

## Phase 1 — Java for Android (Complete Mastery)

> Android's primary language for decades. The JD explicitly requires Java. Master it before writing a single Activity.

---

### 1.1 Java Basics (Do Not Skip)

#### 1.1.1 Variables & Primitives
- Primitive types: `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`
- Wrapper classes: `Integer`, `Long`, `Double`, `Boolean`, `Character`
- Autoboxing and unboxing — implicit conversion
  - `Integer x = 5;` → autoboxing
  - `int y = x;` → unboxing
  - Performance cost: avoid in tight loops on Android
- Integer cache: `Integer.valueOf(127) == Integer.valueOf(127)` is true; `valueOf(200)` is not
- `int` overflow — silent, no exception
- `long` literals: `long x = 3_000_000_000L;` — needs `L` suffix
- `float` literals: `float f = 3.14f;` — needs `f` suffix
- String: not a primitive — reference type, immutable
- `null` — default for reference types; cannot assign to primitive
- Variable scope: local, instance, class (static)

#### 1.1.2 Operators
- Arithmetic: `+`, `-`, `*`, `/`, `%`
- Integer division truncates: `7 / 2 = 3`, not 3.5
- `++`, `--` prefix and postfix — difference matters in expressions
- Bitwise: `&`, `|`, `^`, `~`, `<<`, `>>`, `>>>`
  - `>>>` — unsigned right shift (fills with 0, not sign bit)
  - Use in Android for: color packing, flags, bitmasks
- Ternary: `condition ? a : b`
- Short-circuit: `&&`, `||` — right side not evaluated if left decides result
- `instanceof` — type check before cast
- String concatenation with `+` — creates new objects (use StringBuilder in loops)

#### 1.1.3 Control Flow
- `if`/`else if`/`else`
- `switch` statement (traditional) — `case` falls through without `break`
- `switch` expression (Java 14+, available in newer Android)
- `for`, `while`, `do-while`
- Enhanced for-each: `for (String s : list)`
- `break`, `continue`, labeled breaks
- `return` — early return from method

#### 1.1.4 Methods
- Method signature: return type, name, parameters
- Method overloading — same name, different parameters
- Varargs: `void log(String... messages)` — last param only
- Recursion — and stack overflow risk on Android (limited stack size)
- Pass by value — Java always passes by value (reference copies for objects)
- Static methods — belong to class, not instance

---

### 1.2 Java OOP

#### 1.2.1 Classes & Objects
- Class definition, instantiation with `new`
- Constructors — default, parameterized, constructor chaining (`this()`)
- `this` keyword — refers to current instance
- `static` — class-level (shared across all instances)
- `final` — field: constant; method: cannot override; class: cannot extend
- Access modifiers:
  - `public` — accessible everywhere
  - `protected` — same package + subclasses
  - `package-private` (default) — same package only
  - `private` — same class only
- Getters and setters — encapsulation
- `equals()` and `hashCode()` — always override together
  - Contract: if `a.equals(b)` then `a.hashCode() == b.hashCode()`
  - Used by HashMap, HashSet — critical to understand
- `toString()` — string representation, useful for debugging
- `instanceof` check before `(Type)` cast to avoid ClassCastException

#### 1.2.2 Inheritance
- `extends` — single inheritance only in Java
- `super()` — call parent constructor
- `super.method()` — call parent method
- `@Override` annotation — verify you're actually overriding
- Method hiding (static) vs method overriding (instance)
- Polymorphism — runtime dispatch to the actual object's method
- `Object` class — parent of all Java classes
  - `equals()`, `hashCode()`, `toString()`, `getClass()`, `clone()`, `wait()`, `notify()`, `notifyAll()`

#### 1.2.3 Abstract Classes & Interfaces
- Abstract class:
  - Cannot be instantiated
  - Can have abstract methods (no body) and concrete methods
  - Can have fields, constructors
  - Use when: sharing code + enforcing contract
- Interface:
  - All methods implicitly public
  - No instance fields (only constants)
  - Default methods (Java 8+): `default void log() { ... }`
  - Static methods in interfaces (Java 8+)
  - `implements` — a class can implement multiple interfaces
  - Use when: defining a contract, multiple inheritance of type

#### 1.2.4 Generics
- Generic classes: `class Box<T> { T value; }`
- Generic methods: `<T> T first(List<T> list)`
- Bounded: `<T extends Comparable<T>>`
- Wildcards: `List<?>`, `List<? extends Number>`, `List<? super Integer>`
- Type erasure — generics are compile-time only; at runtime `List<String>` is just `List`
- Cannot use primitives in generics: `List<int>` is invalid, use `List<Integer>`

#### 1.2.5 Nested Classes
- Static nested class — no implicit reference to outer class
- Inner class — holds reference to outer class (memory leak risk!)
- Anonymous class — one-time implementation: `new Runnable() { public void run() {...} }`
  - Common in Android pre-lambda: click listeners, callbacks
- Local class — defined inside a method

---

### 1.3 Java Collections Framework

#### 1.3.1 Interfaces
- `Collection<E>` — root interface
- `List<E>` — ordered, indexed, duplicates allowed
- `Set<E>` — no duplicates
- `Queue<E>` — FIFO
- `Deque<E>` — double-ended queue
- `Map<K,V>` — key-value pairs, keys unique

#### 1.3.2 Implementations
- `ArrayList<E>`:
  - Backed by array, O(1) random access
  - O(n) insertion/deletion in middle
  - Dynamic resizing (1.5x growth) — amortized O(1) add
  - Not thread-safe
- `LinkedList<E>`:
  - Doubly linked, O(1) add/remove at head/tail
  - O(n) random access
  - Higher memory (node overhead)
  - Implements both List and Deque
- `HashMap<K,V>`:
  - Hash table, O(1) average get/put
  - No ordering guarantee
  - Key must implement `equals()` and `hashCode()` correctly
  - Initial capacity (16) and load factor (0.75) — resizes when 75% full
  - Java 8: buckets become TreeMap when 8+ entries (prevents hash collision attack)
  - Not thread-safe
- `LinkedHashMap<K,V>`:
  - HashMap + doubly-linked list = insertion-order iteration
  - Use for LRU cache (override `removeEldestEntry()`)
- `TreeMap<K,V>`:
  - Red-black tree, O(log n) all operations
  - Natural or Comparator ordering
  - Use for sorted key iteration
- `HashSet<E>` — backed by HashMap, O(1) operations
- `LinkedHashSet<E>` — insertion-order iteration
- `TreeSet<E>` — sorted, O(log n)
- `ArrayDeque<E>` — resizable array deque (prefer over Stack and LinkedList as queue)
- `PriorityQueue<E>` — min-heap, O(log n) add/poll

#### 1.3.3 Collections Utility Class
- `Collections.sort(list)` — TimSort, O(n log n)
- `Collections.sort(list, comparator)`
- `Collections.unmodifiableList(list)`
- `Collections.synchronizedList(list)`
- `Collections.emptyList()`, `emptyMap()`, `emptySet()`
- `Collections.singletonList(item)`
- `Collections.reverse(list)`, `shuffle(list)`, `swap(list, i, j)`
- `Collections.min(list)`, `max(list)`
- `Collections.frequency(list, element)`

#### 1.3.4 Iterators
- `Iterator<E>` — `hasNext()`, `next()`, `remove()`
- `ListIterator<E>` — bidirectional, `hasPrevious()`, `previous()`, `set()`, `add()`
- `ConcurrentModificationException` — modifying collection while iterating (except via iterator.remove())
- For-each loop uses iterator internally

---

### 1.4 Java Functional Programming (Java 8+)

#### 1.4.1 Lambda Expressions
- Syntax: `(params) -> expression` or `(params) -> { statements; return value; }`
- Replace anonymous classes implementing functional interfaces
- Examples:
  - `Runnable r = () -> doSomething();`
  - `Comparator<String> c = (a, b) -> a.compareTo(b);`
  - `View.OnClickListener l = view -> handleClick(view);`
- Capture: lambdas can use effectively final local variables

#### 1.4.2 Functional Interfaces
- `Runnable` — `run()` void, no args
- `Callable<V>` — `call()` returns V, throws Exception
- `Consumer<T>` — `accept(T)` void
- `Supplier<T>` — `get()` returns T
- `Function<T,R>` — `apply(T)` returns R
- `Predicate<T>` — `test(T)` returns boolean
- `BiFunction<T,U,R>`, `BiConsumer<T,U>`, `BiPredicate<T,U>`
- `@FunctionalInterface` — annotation to verify single abstract method

#### 1.4.3 Method References
- Static: `ClassName::staticMethod`
- Instance (specific object): `instance::method`
- Instance (any object): `ClassName::instanceMethod`
- Constructor: `ClassName::new`

#### 1.4.4 Streams API
- `stream()` from any Collection
- Intermediate (lazy): `filter()`, `map()`, `flatMap()`, `distinct()`, `sorted()`, `peek()`, `limit()`, `skip()`
- Terminal (eager): `forEach()`, `collect()`, `count()`, `findFirst()`, `findAny()`, `anyMatch()`, `allMatch()`, `noneMatch()`, `reduce()`, `toArray()`
- `Collectors.toList()`, `toSet()`, `toMap()`, `groupingBy()`, `joining()`, `partitioningBy()`
- `Stream.of()`, `Stream.empty()`, `Stream.generate()`, `Stream.iterate()`
- `IntStream`, `LongStream`, `DoubleStream` — avoid boxing for primitives
- Parallel streams: `parallelStream()` — use with caution on Android
- Note: Streams available on Android API 24+ (or via desugaring for lower)

#### 1.4.5 Optional<T>
- Container for a value that may be null
- `Optional.of(value)`, `Optional.ofNullable(value)`, `Optional.empty()`
- `isPresent()`, `isEmpty()`, `get()`, `orElse()`, `orElseGet()`, `orElseThrow()`
- `map()`, `flatMap()`, `filter()`, `ifPresent()`
- Avoid using as method parameter — use as return type only

---

### 1.5 Java Concurrency

#### 1.5.1 Threads
- `Thread` class — `start()`, `run()`, `join()`, `sleep()`, `interrupt()`, `isInterrupted()`
- `Runnable` interface — task executed by a thread
- Thread states: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED
- `synchronized` keyword — mutual exclusion on an object's monitor
  - Method: `public synchronized void method()` — monitor is `this`
  - Block: `synchronized(lock) { ... }` — monitor is `lock`
- `volatile` — ensures visibility across threads; prevents CPU caching
- `wait()`, `notify()`, `notifyAll()` — on synchronized objects
- Thread-safe vs thread-unsafe — critical on Android (UI thread)

#### 1.5.2 Java Concurrency Utilities (java.util.concurrent)
- `ExecutorService` — thread pool management
  - `Executors.newFixedThreadPool(n)` — fixed n threads
  - `Executors.newCachedThreadPool()` — grows as needed, reuses idle threads
  - `Executors.newSingleThreadExecutor()` — one thread, sequential
  - `Executors.newScheduledThreadPool(n)` — for delayed/periodic tasks
  - `shutdown()`, `shutdownNow()`, `awaitTermination()`
- `Future<T>` — handle for async computation
  - `get()` — blocking wait for result
  - `get(timeout, unit)` — wait with timeout
  - `cancel(interrupt)`, `isDone()`, `isCancelled()`
- `Callable<T>` — task that returns a value and can throw
- `CountDownLatch` — wait for N operations to complete
- `CyclicBarrier` — synchronize N threads at a point
- `Semaphore` — control access to N permits
- `ReentrantLock` — explicit lock with `lock()`, `unlock()`, `tryLock()`
  - `ReentrantReadWriteLock` — multiple readers or one writer
- `AtomicInteger`, `AtomicLong`, `AtomicBoolean`, `AtomicReference<T>` — lock-free atomic operations
  - `getAndIncrement()`, `compareAndSet(expect, update)`, `getAndSet()`
- Thread-safe collections:
  - `ConcurrentHashMap<K,V>` — segmented locking, high-concurrency map
  - `CopyOnWriteArrayList<E>` — writes copy array; reads are free (good for infrequently-written lists)
  - `LinkedBlockingQueue<E>`, `ArrayBlockingQueue<E>` — blocking producer-consumer queues
  - `ConcurrentLinkedQueue<E>` — non-blocking concurrent queue

#### 1.5.3 Java Memory Model
- Happens-before relationship — guarantee of ordering
- `volatile` establishes happens-before
- `synchronized` establishes happens-before
- Thread start/join establishes happens-before
- CPU caches and instruction reordering — why memory model matters

---

### 1.6 Java Exception Handling

- `Throwable` → `Error` (don't catch) / `Exception`
- Checked exceptions — must be declared or caught (compile error)
- Unchecked exceptions (`RuntimeException` subclasses) — optional to catch
- `try`/`catch`/`finally`
- Multi-catch: `catch (IOException | SQLException e)`
- Try-with-resources: `try (InputStream is = ...) { }` — auto-closes
- Custom exceptions: extend `Exception` or `RuntimeException`
- `throw new MyException("message", cause)`
- Don't swallow exceptions silently: `catch (Exception e) { }` is anti-pattern
- Stack trace: `e.printStackTrace()` — log with Timber/Log instead

---

### 1.7 Java Design Patterns (Essential for Android)

#### 1.7.1 Creational
- **Singleton** — one instance: `getInstance()` pattern
  - Thread-safe: double-checked locking with `volatile`
  - Better: `Holder` pattern (lazy, thread-safe, no locks)
  - Android: often replaced by DI framework
- **Factory Method** — create objects without specifying class
- **Builder** — construct complex objects step by step
  - `new AlertDialog.Builder(context).setTitle(...).setMessage(...).show();`
  - Pattern for your own data classes
- **Prototype** — clone existing object

#### 1.7.2 Structural
- **Adapter** — make incompatible interfaces work together
  - `RecyclerView.Adapter` — the canonical Android example
- **Decorator** — add behavior to object without subclassing
- **Facade** — simple interface to complex subsystem
- **Proxy** — placeholder for another object (used in DI, networking)

#### 1.7.3 Behavioral
- **Observer** — notify multiple objects of state change
  - Foundation of LiveData, EventBus, RxJava
- **Strategy** — define family of algorithms, make them interchangeable
- **Command** — encapsulate request as object
- **Template Method** — define skeleton in base class, defer details to subclasses
- **Chain of Responsibility** — pass request along chain until handled

---

## Phase 2 — Android Foundations

---

### 2.1 Android Platform Overview

- Android is a Linux-based OS
- **Android Runtime (ART)** — replaces Dalvik (Android 5.0+)
  - AOT + JIT compilation hybrid
  - DEX bytecode — Dalvik Executable (`.dex` files from Java `.class` files)
  - Profile-guided compilation — frequently used code compiled AOT
- **Binder IPC** — inter-process communication mechanism (Android's core)
- **Zygote** — process that forks to create app processes (pre-initialized)
- Android versions and API levels:
  - API 21 (Android 5.0 Lollipop) — Material Design debut
  - API 23 (Android 6.0 Marshmallow) — Runtime permissions
  - API 26 (Android 8.0 Oreo) — Background execution limits
  - API 29 (Android 10) — Dark theme, Scoped Storage
  - API 30 (Android 11) — Package visibility restrictions
  - API 31 (Android 12) — Material You, SplashScreen API
  - API 33 (Android 13) — Per-app language, media picker
  - API 34 (Android 14) — Photo picker, selected photos access
  - API 35 (Android 15) — Edge-to-edge enforcement, Health Connect

---

### 2.2 Android Project Structure

```
app/
├── manifests/
│   └── AndroidManifest.xml       # App entry points, permissions, components
├── java/
│   └── com.example.myapp/
│       ├── activities/
│       ├── fragments/
│       ├── viewmodels/
│       ├── repositories/
│       ├── database/
│       ├── network/
│       └── utils/
├── res/
│   ├── layout/                   # XML layout files
│   ├── drawable/                 # Images, shape drawables, vectors
│   ├── values/
│   │   ├── strings.xml           # String resources
│   │   ├── colors.xml            # Color resources
│   │   ├── themes.xml            # Theme definitions
│   │   ├── dimens.xml            # Dimension resources
│   │   └── arrays.xml            # Array resources
│   ├── mipmap/                   # Launcher icons (multiple densities)
│   ├── menu/                     # Menu XML files
│   ├── anim/                     # Animation XML
│   ├── animator/                 # ObjectAnimator XML
│   ├── raw/                      # Raw files (audio, video, text)
│   ├── xml/                      # Miscellaneous XML (network security config, etc.)
│   └── font/                     # Font files
└── Gradle Scripts/
    ├── build.gradle (Project)    # Project-wide Gradle config
    ├── build.gradle (App)        # App-level dependencies, versions
    └── gradle.properties         # Gradle properties

build.gradle (app):
plugins, android{compileSdk, defaultConfig{minSdk, targetSdk, versionCode, versionName}, buildTypes, compileOptions}, dependencies
```

---

### 2.3 AndroidManifest.xml

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.myapp">

    <!-- Permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />

    <!-- Hardware features -->
    <uses-feature android:name="android.hardware.camera" android:required="false" />
    <uses-feature android:name="android.hardware.sensor.accelerometer" android:required="true" />

    <application
        android:name=".MyApplication"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.MyApp"
        android:usesCleartextTraffic="false"
        android:networkSecurityConfig="@xml/network_security_config"
        android:allowBackup="true"
        android:supportsRtl="true">

        <activity android:name=".ui.MainActivity"
            android:exported="true"
            android:launchMode="singleTop"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service android:name=".services.MyFcmService"
            android:exported="false">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT"/>
            </intent-filter>
        </service>

        <receiver android:name=".receivers.AlarmReceiver"
            android:exported="false"/>

        <provider android:name=".providers.MyContentProvider"
            android:authorities="com.example.myapp.provider"
            android:exported="false" />

    </application>
</manifest>
```

---

### 2.4 The Four Android Components

#### 2.4.1 Activity
- Single screen with a user interface
- `AppCompatActivity` — base class (extends `FragmentActivity`, supports modern APIs on older Android)
- Lifecycle:
  - `onCreate(savedInstanceState)` — initialize, inflate layout
  - `onStart()` — visible but not foreground
  - `onResume()` — foreground, active
  - `onPause()` — another activity partially covers
  - `onStop()` — not visible
  - `onRestart()` → onStart (if coming back from stopped)
  - `onDestroy()` — final cleanup
- `savedInstanceState` — Bundle for restoring after process death
- `onSaveInstanceState(outState)` — save small UI state
- `ViewModel` — survive configuration changes (see Phase 13)
- `setContentView(R.layout.activity_main)` — set layout
- `Intent` — start another activity
- `startActivity(intent)`, `startActivityForResult()` (deprecated → ActivityResultLauncher)
- `finish()` — close current activity

#### 2.4.2 Fragment
- Reusable UI portion within an Activity
- Lifecycle mirrors Activity but adds:
  - `onAttach(context)` — attached to Activity
  - `onCreateView(inflater, container, savedInstanceState)` — inflate layout
  - `onViewCreated(view, savedInstanceState)` — view is ready
  - `onDestroyView()` — view removed, Fragment still exists
  - `onDetach()` — detached from Activity
- `FragmentManager` — manages Fragment back stack
- `FragmentTransaction` — add, replace, remove fragments
- `getParentFragmentManager()` vs `getChildFragmentManager()`
- Fragment-to-Fragment communication — via shared ViewModel or FragmentResultListener API
- `requireActivity()`, `requireContext()`, `requireView()` — throw if null (safe in onViewCreated)
- Navigation Component (see Phase 13) — modern Fragment navigation

#### 2.4.3 Service
- Background work without UI
- `Service` vs `IntentService` (deprecated)
- Service types:
  - **Started service** — `startService()` / `startForegroundService()`
  - **Bound service** — `bindService()` → `IBinder` interface
  - **Foreground service** — shows a notification, higher priority (required for long tasks Android 8+)
- `JobIntentService` — for older APIs
- `WorkManager` — recommended for deferrable background work (see Phase 9)
- Service lifecycle:
  - `onCreate()`, `onStartCommand()`, `onBind()`, `onUnbind()`, `onDestroy()`
- `onStartCommand()` return values:
  - `START_STICKY` — recreate on kill, null intent
  - `START_NOT_STICKY` — don't recreate on kill
  - `START_REDELIVER_INTENT` — recreate, redeliver last intent

#### 2.4.4 Broadcast Receiver
- Respond to system-wide broadcast announcements
- `BroadcastReceiver.onReceive(context, intent)` — runs on main thread, keep it short
- Types:
  - Static (manifest-registered) — can receive even when app not running (limited in modern Android)
  - Dynamic (code-registered) — `registerReceiver()` / `unregisterReceiver()`
- Common broadcasts: `CONNECTIVITY_CHANGE`, `BOOT_COMPLETED`, `BATTERY_LOW`, `ACTION_POWER_CONNECTED`
- Ordered broadcasts: `sendOrderedBroadcast()` — receivers called in priority order
- Local broadcasts: `LocalBroadcastManager` (deprecated) → use LiveData or event bus

#### 2.4.5 Content Provider
- Share data between apps with structured access
- `query()`, `insert()`, `update()`, `delete()`, `getType()`
- URI: `content://authority/path/id`
- `ContentResolver` — client-side access to providers
- `CursorLoader` — load data from content provider on background thread
- Use case: contacts, media store, file sharing via `FileProvider`

---

### 2.5 Intent

```java
// Explicit intent — specific component
Intent intent = new Intent(this, DetailActivity.class);
intent.putExtra("user_id", 42L);
intent.putExtra("username", "John");
startActivity(intent);

// Receive in destination
long userId = getIntent().getLongExtra("user_id", -1);
String username = getIntent().getStringExtra("username");

// Implicit intent — let system find handler
Intent webIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("https://example.com"));
startActivity(webIntent);

Intent dialIntent = new Intent(Intent.ACTION_DIAL, Uri.parse("tel:+919876543210"));
startActivity(dialIntent);

Intent shareIntent = new Intent(Intent.ACTION_SEND);
shareIntent.setType("text/plain");
shareIntent.putExtra(Intent.EXTRA_TEXT, "Share this!");
startActivity(Intent.createChooser(shareIntent, "Share via"));

// Check if any app can handle intent
if (webIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(webIntent);
}

// PendingIntent — for notifications, alarms (intent executed later by another app/system)
PendingIntent pi = PendingIntent.getActivity(context, requestCode, intent,
    PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);

// Modern Activity Result API
ActivityResultLauncher<Intent> launcher = registerForActivityResult(
    new ActivityResultContracts.StartActivityForResult(),
    result -> {
        if (result.getResultCode() == RESULT_OK) {
            Intent data = result.getData();
            // handle result
        }
    }
);
launcher.launch(intent);
```

---

### 2.6 Application Class

```java
public class MyApplication extends Application {
    private static MyApplication instance;

    @Override
    public void onCreate() {
        super.onCreate();
        instance = this;
        // Initialize: Timber logging, Firebase, DI, crash reporting
        Timber.plant(BuildConfig.DEBUG ? new Timber.DebugTree() : new CrashReportingTree());
        FirebaseApp.initializeApp(this);
    }

    public static MyApplication getInstance() {
        return instance;
    }

    @Override
    public void onLowMemory() {
        super.onLowMemory();
        // Release non-critical resources
    }

    @Override
    public void onTrimMemory(int level) {
        super.onTrimMemory(level);
        // Release resources based on memory pressure level
    }
}
```

---

## Phase 3 — Android SDK Deep Dive

---

### 3.1 Context

- `Context` — access to app resources, system services, start components
- Types:
  - `Application Context` — lives as long as the app
  - `Activity Context` — lives as long as the Activity
  - `Service Context` — lives as long as the Service
- `getApplicationContext()` — get application-scoped context
- When to use which:
  - Application Context: singletons, long-lived objects, system services
  - Activity Context: UI operations (inflating layouts, showing dialogs)
  - NEVER store Activity Context in long-lived objects (memory leak)
- `ContextWrapper` — wraps another context (base of Activity, Service)
- `getResources()` — access resources
- `getSystemService(Context.LOCATION_SERVICE)` — system services
- `getSharedPreferences()`, `openFileInput()`, `getCacheDir()`, `getFilesDir()`
- `getPackageManager()` — query installed apps

---

### 3.2 Runtime Permissions (Android 6.0+)

```java
// Declare in manifest first
// <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>

// Check permission
if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)
        == PackageManager.PERMISSION_GRANTED) {
    // Already granted — proceed
    startLocationUpdates();
} else {
    // Request permission
    ActivityCompat.requestPermissions(this,
        new String[]{Manifest.permission.ACCESS_FINE_LOCATION},
        REQUEST_CODE_LOCATION);
}

// Handle result
@Override
public void onRequestPermissionsResult(int requestCode, String[] permissions, int[] grantResults) {
    super.onRequestPermissionsResult(requestCode, permissions, grantResults);
    if (requestCode == REQUEST_CODE_LOCATION) {
        if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            startLocationUpdates();
        } else {
            // Explain why you need it, or degrade gracefully
            if (ActivityCompat.shouldShowRequestPermissionRationale(this, Manifest.permission.ACCESS_FINE_LOCATION)) {
                showPermissionRationale();
            } else {
                // User denied + "Don't ask again" — direct to settings
                showOpenSettingsDialog();
            }
        }
    }
}

// Modern API with ActivityResultLauncher
private final ActivityResultLauncher<String> requestPermissionLauncher =
    registerForActivityResult(new ActivityResultContracts.RequestPermission(), isGranted -> {
        if (isGranted) startLocationUpdates();
        else handlePermissionDenied();
    });
// Launch: requestPermissionLauncher.launch(Manifest.permission.ACCESS_FINE_LOCATION);

// Multiple permissions
private final ActivityResultLauncher<String[]> multiplePermissionsLauncher =
    registerForActivityResult(new ActivityResultContracts.RequestMultiplePermissions(), results -> {
        boolean locationGranted = Boolean.TRUE.equals(results.get(Manifest.permission.ACCESS_FINE_LOCATION));
        boolean cameraGranted = Boolean.TRUE.equals(results.get(Manifest.permission.CAMERA));
    });
```

- Dangerous permissions require runtime request (location, camera, contacts, storage, mic, phone, calendar, body sensors, SMS)
- Normal permissions auto-granted (internet, vibrate, flashlight, bluetooth)
- Signature permissions — only granted to apps signed with same key
- Android 10+: background location requires `ACCESS_BACKGROUND_LOCATION` (separate request)
- Android 12+: approximate vs precise location
- Android 13+: notification permission (`POST_NOTIFICATIONS`) became dangerous

---

### 3.3 Resources

#### 3.3.1 Accessing Resources in Code
```java
// Strings
String s = getString(R.string.app_name);
String formatted = getString(R.string.welcome, "John");  // with format arg

// Colors
int color = ContextCompat.getColor(context, R.color.primary);

// Dimensions
float dp = getResources().getDimension(R.dimen.margin_standard);

// Drawables
Drawable d = ContextCompat.getDrawable(context, R.drawable.ic_launcher);

// Arrays
String[] items = getResources().getStringArray(R.array.country_codes);

// TypedArray (for custom attributes)
TypedArray a = context.obtainStyledAttributes(attrs, R.styleable.MyView);
int color = a.getColor(R.styleable.MyView_textColor, Color.BLACK);
a.recycle();  // ALWAYS recycle!
```

#### 3.3.2 Resource Qualifiers
- Screen density: `drawable-mdpi`, `drawable-hdpi`, `drawable-xhdpi`, `drawable-xxhdpi`, `drawable-xxxhdpi`
- Screen size: `layout-small`, `layout-normal`, `layout-large`, `layout-xlarge`
- Screen width: `layout-w600dp`, `layout-w900dp`
- Orientation: `layout-land`, `layout-port`
- API version: `values-v21`, `values-v29`
- Locale: `values-hi`, `values-fr`
- Night mode: `values-night`
- These determine which resource is loaded at runtime (qualifier selection algorithm)

#### 3.3.3 Resource Types
- `@string/` — text content
- `@color/` — colors (also state lists)
- `@drawable/` — images, shapes, vectors
- `@layout/` — XML layouts
- `@dimen/` — dimensions (dp, sp, px)
- `@style/` — style definitions
- `@attr/` — custom attributes
- `@id/` — IDs (define with `@+id/`, reference with `@id/`)
- `@menu/` — menu XML
- `@anim/` — tween animations
- `@animator/` — property animations

---

### 3.4 Task & Back Stack

- **Task** — stack of activities, one per app (by default)
- **Back stack** — activities push/pop on task
- `launchMode` attribute:
  - `standard` — default, always creates new instance
  - `singleTop` — reuse if already at top of stack (`onNewIntent()`)
  - `singleTask` — one instance per task, clears above if re-launched (`onNewIntent()`)
  - `singleInstance` — one instance, its own task, no other activities in task
- Intent flags:
  - `FLAG_ACTIVITY_NEW_TASK` — start in new task
  - `FLAG_ACTIVITY_CLEAR_TOP` — clear everything above target
  - `FLAG_ACTIVITY_SINGLE_TOP` — like singleTop for one launch
  - `FLAG_ACTIVITY_NO_HISTORY` — don't add to back stack
- `taskAffinity` — define which task an activity belongs to
- Deep links — navigate directly to any activity from external apps

---

### 3.5 Processes & App Lifecycle

- Each app runs in its own Linux process (sandboxed)
- Process priority (affects when Android kills it):
  1. Foreground process — visible Activity, foreground Service
  2. Visible process — paused but visible (dialog on top)
  3. Service process — running Service
  4. Cached process — background, killable on memory pressure
- `onLowMemory()` in Application class — system is critically low
- `onTrimMemory(level)` — graduated memory pressure response
- Process death: Android can kill your process any time when in background
  - `onSaveInstanceState()` — save UI state before potential death
  - `ViewModel` survives configuration change (rotation) but NOT process death
  - `SavedStateHandle` — survive process death in ViewModel

---

## Phase 4 — Android UI Development

---

### 4.1 Views & ViewGroups

#### 4.1.1 View Class
- Base class for all UI elements
- Lifecycle:
  - Constructor → `onAttachedToWindow()` → `onMeasure()` → `onLayout()` → `onDraw()` → `onDetachedFromWindow()`
- Measurement: `onMeasure(widthMeasureSpec, heightMeasureSpec)` → `setMeasuredDimension(w, h)`
- `MeasureSpec`: mode (`EXACTLY`, `AT_MOST`, `UNSPECIFIED`) + size
- Layout: `onLayout(changed, left, top, right, bottom)`
- Drawing: `onDraw(Canvas canvas)` — override for custom drawing
- Invalidation: `invalidate()` → triggers redraw; `requestLayout()` → triggers re-measure + re-layout
- Key attributes: `id`, `layout_width`, `layout_height`, `visibility`, `alpha`, `elevation`, `padding`, `margin`, `background`, `tag`, `contentDescription`

#### 4.1.2 ViewGroup
- Container for child views
- `addView()`, `removeView()`, `getChildAt()`, `getChildCount()`
- `onMeasure()` — measure all children
- `onLayout()` — position all children
- `dispatchTouchEvent()` → `onInterceptTouchEvent()` → child `dispatchTouchEvent()`

#### 4.1.3 Common Views
```xml
<!-- Text -->
<TextView
    android:id="@+id/tv_title"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/title"
    android:textSize="@dimen/text_lg"
    android:textColor="@color/on_surface"
    android:maxLines="2"
    android:ellipsize="end"
    android:fontFamily="@font/roboto_medium" />

<!-- Input -->
<EditText / TextInputLayout + TextInputEditText (Material) />

<!-- Images -->
<ImageView
    android:src="@drawable/ic_avatar"
    android:scaleType="centerCrop"
    android:contentDescription="@string/profile_picture" />

<!-- Buttons -->
<Button />          <!-- Material filled -->
<MaterialButton />  <!-- Material button with full control -->

<!-- Progress -->
<ProgressBar />
<CircularProgressIndicator />  <!-- Material -->
<LinearProgressIndicator />    <!-- Material -->

<!-- Switches, checkboxes -->
<CheckBox />, <RadioButton />, <RadioGroup />, <Switch />, <MaterialSwitch />

<!-- Others -->
<Spinner />, <SeekBar />, <RatingBar />, <NumberPicker />
<WebView />  <!-- embed web content -->
<SurfaceView /> / <TextureView />  <!-- for video, camera, OpenGL -->
```

---

### 4.2 ViewGroups (Layouts)

#### 4.2.1 LinearLayout
- Stack children horizontally or vertically
- `orientation`: `horizontal` or `vertical`
- `layout_weight` — distribute remaining space proportionally
- `weightSum` — total weight (avoid, fragile)
- Nested LinearLayouts are expensive — prefer ConstraintLayout

#### 4.2.2 ConstraintLayout (Preferred)
- Flat hierarchy — better performance than nested layouts
- Constraints: each view anchored to parent, sibling, or guidelines
- `app:layout_constraintTop_toTopOf`, `layout_constraintStart_toEndOf`, etc.
- `match_constraint` (`0dp`) — fill available constrained space
- Chains: horizontal/vertical chains with spread/packed/spread_inside styles
- Guidelines — virtual, non-drawing reference lines
- Barriers — adapts to children's size
- Groups — show/hide multiple views at once
- `MotionLayout` — extends ConstraintLayout for complex animations

#### 4.2.3 FrameLayout
- Overlapping children (Z-order)
- `layout_gravity` for positioning child
- Common use: simple container in Fragment, overlay effect

#### 4.2.4 RelativeLayout
- Position relative to parent or siblings
- Mostly replaced by ConstraintLayout
- `layout_toRightOf`, `layout_below`, `layout_alignParentBottom`, etc.

#### 4.2.5 CoordinatorLayout
- Advanced interaction between child views
- `app:layout_behavior` — attach behaviors
- Used with: `AppBarLayout` (collapsing toolbar), `FloatingActionButton`, `Snackbar`
- `AppBarLayout.ScrollingViewBehavior` — link scroll view to AppBar

#### 4.2.6 RecyclerView

> The most important list widget. Master it completely.

```java
// Adapter
public class UserAdapter extends RecyclerView.Adapter<UserAdapter.UserViewHolder> {
    private List<User> users = new ArrayList<>();

    // ViewHolder pattern — mandatory in RecyclerView
    static class UserViewHolder extends RecyclerView.ViewHolder {
        TextView tvName;
        ImageView ivAvatar;

        UserViewHolder(View itemView) {
            super(itemView);
            tvName = itemView.findViewById(R.id.tv_name);
            ivAvatar = itemView.findViewById(R.id.iv_avatar);
        }
    }

    @Override
    public UserViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
            .inflate(R.layout.item_user, parent, false);
        return new UserViewHolder(view);
    }

    @Override
    public void onBindViewHolder(UserViewHolder holder, int position) {
        User user = users.get(position);
        holder.tvName.setText(user.getName());
        Glide.with(holder.itemView).load(user.getAvatarUrl()).into(holder.ivAvatar);
    }

    @Override
    public int getItemCount() { return users.size(); }
}
```

- **DiffUtil** — efficient list updates (diff old list vs new, batch update UI)
  - `DiffUtil.Callback` — implement `areItemsTheSame()`, `areContentsTheSame()`
  - `DiffUtil.calculateDiff()` on background thread → `dispatchUpdatesTo(adapter)` on main
  - **AsyncListDiffer** — wraps DiffUtil with automatic background threading
  - **ListAdapter** — RecyclerView.Adapter with built-in AsyncListDiffer
  - Always use `ListAdapter` or `AsyncListDiffer` — never call `notifyDataSetChanged()`

- **LayoutManagers:**
  - `LinearLayoutManager` — vertical or horizontal list
  - `GridLayoutManager(context, spanCount)` — grid
  - `StaggeredGridLayoutManager` — staggered grid (Pinterest style)
  - Custom LayoutManager — extend `RecyclerView.LayoutManager`

- **ItemDecoration** — draw separators, padding between items without changing item layout
  - `DividerItemDecoration` — simple divider
  - Custom: extend `RecyclerView.ItemDecoration`, override `onDraw()` and `getItemOffsets()`

- **ItemAnimator** — animate add/remove/change
  - `DefaultItemAnimator` — default fade + translate
  - Custom: extend `RecyclerView.ItemAnimator`

- **Multiple view types:**
  - `getItemViewType(position)` — return type for position
  - `onCreateViewHolder()` — inflate different layout per type
  - Use cases: headers, footers, ads, different card types

- **Paging:**
  - Detect end of list: `addOnScrollListener()` check `!isScrolling() && !isLastItemDisplayed()`
  - Better: **Paging 3 library** (see Phase 8)

- **RecyclerView optimization:**
  - `setHasFixedSize(true)` — if RecyclerView size doesn't change with adapter
  - `setRecycledViewPool()` — share pool between RecyclerViews
  - `setItemViewCacheSize(n)` — increase off-screen cache
  - Avoid nested RecyclerViews without proper pool sharing
  - Prefetch: `LinearLayoutManager.setInitialPrefetchItemCount()`

---

### 4.3 View Binding & DataBinding

#### 4.3.1 ViewBinding (Recommended)
```java
// Enable in build.gradle: android { buildFeatures { viewBinding true } }

// In Activity
private ActivityMainBinding binding;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    binding = ActivityMainBinding.inflate(getLayoutInflater());
    setContentView(binding.getRoot());
    binding.tvTitle.setText("Hello");
    binding.btnSubmit.setOnClickListener(v -> onSubmitClicked());
}

@Override
protected void onDestroy() {
    super.onDestroy();
    binding = null;  // avoid memory leak
}

// In Fragment
private FragmentUserBinding binding;

@Override
public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
    binding = FragmentUserBinding.inflate(inflater, container, false);
    return binding.getRoot();
}

@Override
public void onDestroyView() {
    super.onDestroyView();
    binding = null;  // CRITICAL: Fragment view lifecycle != Fragment lifecycle
}
```

#### 4.3.2 DataBinding
- Two-way binding: `@=` syntax
- `BindingAdapters` — custom attribute handlers
- Observable fields: `ObservableField<T>`, `ObservableInt`, etc.
- Slower build times; ViewBinding preferred for most use cases
- Use DataBinding when you need two-way binding in XML

---

### 4.4 Dialogs

```java
// AlertDialog
new MaterialAlertDialogBuilder(context)
    .setTitle("Confirm Delete")
    .setMessage("Are you sure? This cannot be undone.")
    .setPositiveButton("Delete", (dialog, which) -> onDeleteConfirmed())
    .setNegativeButton("Cancel", null)
    .show();

// Custom dialog via DialogFragment (survives rotation)
public class ConfirmDialog extends DialogFragment {
    @Override
    public Dialog onCreateDialog(Bundle savedInstanceState) {
        return new MaterialAlertDialogBuilder(requireContext())
            .setTitle("Confirm")
            .setView(R.layout.dialog_confirm)
            .setPositiveButton("OK", (d, w) -> getParentFragmentManager()
                .setFragmentResult("confirm_key", new Bundle()))
            .create();
    }
}
// Show: new ConfirmDialog().show(getSupportFragmentManager(), "confirm");

// BottomSheetDialogFragment
public class OptionsSheet extends BottomSheetDialogFragment { ... }
```

---

### 4.5 Menus

```java
// Options menu (top app bar)
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    getMenuInflater().inflate(R.menu.main_menu, menu);
    return true;
}

@Override
public boolean onOptionsItemSelected(MenuItem item) {
    int id = item.getItemId();
    if (id == R.id.action_search) { /* handle */ return true; }
    if (id == R.id.action_settings) { /* handle */ return true; }
    return super.onOptionsItemSelected(item);
}

// Context menu (long press on view)
registerForContextMenu(recyclerView);

@Override
public void onCreateContextMenu(ContextMenu menu, View v, ContextMenu.ContextMenuInfo menuInfo) {
    getMenuInflater().inflate(R.menu.context_menu, menu);
}

// PopupMenu
PopupMenu popup = new PopupMenu(context, anchorView);
popup.inflate(R.menu.popup_menu);
popup.setOnMenuItemClickListener(item -> { /* handle */ return true; });
popup.show();
```

---

### 4.6 Touch & Gesture System

#### 4.6.1 Touch Event System
- Touch event: `MotionEvent` — `ACTION_DOWN`, `ACTION_MOVE`, `ACTION_UP`, `ACTION_CANCEL`, `ACTION_POINTER_DOWN`/`UP`
- Dispatch: `Activity.dispatchTouchEvent()` → `ViewGroup.dispatchTouchEvent()` → `ViewGroup.onInterceptTouchEvent()` → `View.onTouchEvent()`
- Return `true` from `onTouchEvent()` — consume event (further events in gesture come to you)
- Return `false` — pass event to parent
- `ViewGroup.onInterceptTouchEvent()` — return `true` to steal event from children
  - `requestDisallowInterceptTouchEvent(true)` — child prevents parent from intercepting

#### 4.6.2 Click Listeners
```java
// Click
button.setOnClickListener(view -> handleClick());

// Long click
view.setOnLongClickListener(view -> {
    handleLongClick();
    return true;  // consume event
});

// Touch
view.setOnTouchListener((view, event) -> {
    switch (event.getAction()) {
        case MotionEvent.ACTION_DOWN: /* finger down */ break;
        case MotionEvent.ACTION_MOVE: /* drag */ break;
        case MotionEvent.ACTION_UP:   /* finger up */ break;
    }
    return false;  // let click still fire
});
```

#### 4.6.3 GestureDetector
```java
GestureDetectorCompat gestureDetector = new GestureDetectorCompat(context,
    new GestureDetector.SimpleOnGestureListener() {
        @Override
        public boolean onSingleTapUp(MotionEvent e) { return true; }

        @Override
        public void onLongPress(MotionEvent e) { handleLongPress(); }

        @Override
        public boolean onFling(MotionEvent e1, MotionEvent e2, float velocityX, float velocityY) {
            if (velocityX > 1000) handleSwipeRight();
            return true;
        }

        @Override
        public boolean onScroll(MotionEvent e1, MotionEvent e2, float distanceX, float distanceY) {
            return true;
        }

        @Override
        public boolean onDoubleTap(MotionEvent e) { return true; }
    });

view.setOnTouchListener((v, event) -> gestureDetector.onTouchEvent(event));
```

#### 4.6.4 ScaleGestureDetector (Pinch-to-Zoom)
```java
ScaleGestureDetector scaleDetector = new ScaleGestureDetector(context,
    new ScaleGestureDetector.SimpleOnScaleGestureListener() {
        private float scale = 1.0f;

        @Override
        public boolean onScale(ScaleGestureDetector detector) {
            scale *= detector.getScaleFactor();
            scale = Math.max(0.5f, Math.min(scale, 4.0f));
            view.setScaleX(scale);
            view.setScaleY(scale);
            return true;
        }
    });
```

#### 4.6.5 Dragging & Swipe-to-Dismiss
- `ViewDragHelper` — drag views within ViewGroup
- `ItemTouchHelper` — swipe-to-dismiss, drag-to-reorder in RecyclerView
  - `ItemTouchHelper.Callback` — implement `getMovementFlags()`, `onMove()`, `onSwiped()`

---

### 4.7 Custom Views

```java
public class RatingCircleView extends View {
    private Paint backgroundPaint, progressPaint, textPaint;
    private float rating = 0f;
    private float maxRating = 5f;
    private String label = "";
    private RectF oval = new RectF();

    // Required constructors
    public RatingCircleView(Context context) { super(context); init(null); }
    public RatingCircleView(Context context, AttributeSet attrs) {
        super(context, attrs);
        init(attrs);
    }
    public RatingCircleView(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        init(attrs);
    }

    private void init(AttributeSet attrs) {
        if (attrs != null) {
            TypedArray a = getContext().obtainStyledAttributes(attrs, R.styleable.RatingCircleView);
            rating = a.getFloat(R.styleable.RatingCircleView_rating, 0f);
            label = a.getString(R.styleable.RatingCircleView_label);
            a.recycle();
        }
        backgroundPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
        backgroundPaint.setColor(Color.LTGRAY);
        backgroundPaint.setStyle(Paint.Style.STROKE);
        backgroundPaint.setStrokeWidth(dpToPx(8));

        progressPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
        progressPaint.setColor(Color.parseColor("#6750A4"));
        progressPaint.setStyle(Paint.Style.STROKE);
        progressPaint.setStrokeWidth(dpToPx(8));
        progressPaint.setStrokeCap(Paint.Cap.ROUND);

        textPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
        textPaint.setTextAlign(Paint.Align.CENTER);
        textPaint.setTextSize(dpToPx(20));
    }

    @Override
    protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        int desiredSize = dpToPx(100);
        int width = resolveSize(desiredSize, widthMeasureSpec);
        int height = resolveSize(desiredSize, heightMeasureSpec);
        setMeasuredDimension(width, height);
    }

    @Override
    protected void onSizeChanged(int w, int h, int oldW, int oldH) {
        int padding = dpToPx(8);
        oval.set(padding, padding, w - padding, h - padding);
    }

    @Override
    protected void onDraw(Canvas canvas) {
        // Draw background ring
        canvas.drawOval(oval, backgroundPaint);
        // Draw progress arc
        float sweepAngle = (rating / maxRating) * 360f;
        canvas.drawArc(oval, -90f, sweepAngle, false, progressPaint);
        // Draw text
        float cy = oval.centerY() - (textPaint.descent() + textPaint.ascent()) / 2f;
        canvas.drawText(String.valueOf(rating), oval.centerX(), cy, textPaint);
    }

    public void setRating(float rating) {
        this.rating = rating;
        invalidate();  // trigger redraw
    }

    private int dpToPx(int dp) {
        return (int) (dp * getResources().getDisplayMetrics().density);
    }
}
```

---

## Phase 5 — Multi-Screen & Responsive Design

---

### 5.1 Density Independence

- **px** — physical pixels (device-specific, avoid)
- **dp (dip)** — density-independent pixel: 1dp = 1px at 160dpi (mdpi)
- **sp** — scale-independent pixel for text (respects user font size preferences)
- **Density buckets:**

| Density | dpi | Scale factor | Common devices |
|---|---|---|---|
| ldpi | ~120 | 0.75x | rare |
| mdpi | ~160 | 1.0x | baseline |
| hdpi | ~240 | 1.5x | |
| xhdpi | ~320 | 2.0x | |
| xxhdpi | ~480 | 3.0x | most modern phones |
| xxxhdpi | ~640 | 4.0x | high-end flagships |

- `DisplayMetrics.density` — scale factor at runtime
- dp to px: `px = dp * density`; px to dp: `dp = px / density`
- `TypedValue.applyDimension(TypedValue.COMPLEX_UNIT_DIP, dp, displayMetrics)`

---

### 5.2 Screen Size Categories

- **Small:** below 3.2" (rare today)
- **Normal:** 3.2" to 4.5"
- **Large:** 4.5" to 7" (small tablets)
- **Xlarge:** 7"+ (tablets)
- Prefer width-based qualifiers: `layout-w600dp` (≥600dp wide, e.g. landscape phone or tablet)

---

### 5.3 Adaptive Layouts

```xml
<!-- res/layout/activity_main.xml — phone, single-panel -->
<FrameLayout>
    <fragment android:name="ListFragment" />
</FrameLayout>

<!-- res/layout-w600dp/activity_main.xml — tablet, dual-panel -->
<LinearLayout android:orientation="horizontal">
    <fragment android:name="ListFragment" android:layout_weight="1" />
    <fragment android:name="DetailFragment" android:layout_weight="2" />
</LinearLayout>
```

- Use `ConstraintLayout` with `Guideline` at 50% for two-column layouts
- `SlidingPaneLayout` — master-detail with sliding panel
- `NavigationRail` for tablets, `BottomNavigationView` for phones
- `WindowSizeClass` (Jetpack) — categorize window into Compact/Medium/Expanded

---

### 5.4 Supporting Different Screen Sizes

```java
// Get screen dimensions
DisplayMetrics dm = getResources().getDisplayMetrics();
int screenWidthDp = (int)(dm.widthPixels / dm.density);
int screenHeightDp = (int)(dm.heightPixels / dm.density);

// Check if tablet
boolean isTablet = getResources().getBoolean(R.bool.is_tablet);
// res/values/bools.xml: <bool name="is_tablet">false</bool>
// res/values-w600dp/bools.xml: <bool name="is_tablet">true</bool>

// Configuration
Configuration config = getResources().getConfiguration();
if (config.smallestScreenWidthDp >= 600) {
    // Tablet layout
}
if (config.orientation == Configuration.ORIENTATION_LANDSCAPE) {
    // Landscape
}
```

---

### 5.5 Insets & Edge-to-Edge (Android 15+ enforcement)

```java
// Make app draw behind system bars
WindowCompat.setDecorFitsSystemWindows(getWindow(), false);

// Handle insets in each screen
ViewCompat.setOnApplyWindowInsetsListener(binding.root, (view, insets) -> {
    Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
    view.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
    return WindowInsetsCompat.CONSUMED;
});

// Keyboard insets
Insets imeInsets = insets.getInsets(WindowInsetsCompat.Type.ime());
```

---

### 5.6 Configuration Changes

- Screen rotation triggers Activity recreation by default
- Options:
  - `ViewModel` — survives rotation (preferred for data)
  - `onSaveInstanceState()` — survive process death, small data
  - `android:configChanges="orientation|screenSize"` — handle manually (avoid)
- `onConfigurationChanged(Configuration newConfig)` — if you handle manually

---

## Phase 6 — Material Design

---

### 6.1 Material Design 3 (Material You)

- Google's design system for Android
- Key concepts:
  - **Color system**: primary, secondary, tertiary, error, surface, background + 'on' variants
  - **Typography**: Display, Headline, Title, Body, Label scales
  - **Shape**: Corner radius for components (small/medium/large)
  - **Elevation**: tonal elevation (color) + shadow elevation
  - **Dynamic Color**: generates color scheme from wallpaper (Android 12+)

---

### 6.2 Material Components Library

```groovy
// build.gradle
implementation 'com.google.android.material:material:1.x.x'
// Theme must extend Theme.Material3.DayNight.NoActionBar
```

- `MaterialButton` — filled, outlined, text, elevated, tonal variants
- `MaterialCardView` — elevation, corner radius, stroke
- `TextInputLayout` + `TextInputEditText` — filled, outlined, error, counter, prefix/suffix, end icon
- `AppBarLayout` + `MaterialToolbar` — collapsing toolbar, scroll behavior
- `BottomNavigationView` / `NavigationBarView` — bottom navigation
- `NavigationView` + `DrawerLayout` — navigation drawer
- `TabLayout` + `ViewPager2` — tabbed navigation
- `FloatingActionButton` (FAB), `ExtendedFloatingActionButton` — primary action
- `Snackbar` — transient messages with action
- `ChipGroup` + `Chip` — filter, choice, input chips
- `MaterialSwitch` — toggle
- `Slider`, `RangeSlider` — value selection
- `MaterialDatePicker`, `MaterialTimePicker` — date/time selection
- `BottomSheetBehavior`, `BottomSheetDialogFragment` — bottom sheets
- `SearchBar` + `SearchView` — M3 search
- `Badge` — notification count on icons
- `Divider` — content separator
- `SideSheetBehavior` — side sheet for tablets

---

### 6.3 Themes & Styles

```xml
<!-- res/values/themes.xml -->
<style name="Theme.MyApp" parent="Theme.Material3.DayNight.NoActionBar">
    <!-- Color scheme -->
    <item name="colorPrimary">@color/md_theme_light_primary</item>
    <item name="colorOnPrimary">@color/md_theme_light_onPrimary</item>
    <item name="colorPrimaryContainer">@color/md_theme_light_primaryContainer</item>
    <item name="colorSurface">@color/md_theme_light_surface</item>

    <!-- Typography -->
    <item name="textAppearanceBodyLarge">@style/TextAppearance.MyApp.BodyLarge</item>

    <!-- Shape -->
    <item name="shapeAppearanceSmallComponent">@style/ShapeAppearance.MyApp.SmallComponent</item>

    <!-- Component overrides -->
    <item name="materialButtonStyle">@style/Widget.MyApp.Button</item>
</style>

<!-- Custom style -->
<style name="Widget.MyApp.Button" parent="Widget.Material3.Button">
    <item name="cornerRadius">8dp</item>
    <item name="android:letterSpacing">0.05</item>
</style>
```

---

## Phase 7 — Data Layer: SQLite, Room & Offline Storage

---

### 7.1 SQLite on Android

#### 7.1.1 SQLiteOpenHelper
```java
public class AppDbHelper extends SQLiteOpenHelper {
    private static final String DB_NAME = "myapp.db";
    private static final int DB_VERSION = 1;

    public AppDbHelper(Context context) {
        super(context, DB_NAME, null, DB_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("""
            CREATE TABLE users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                username TEXT NOT NULL UNIQUE,
                email TEXT NOT NULL,
                created_at INTEGER NOT NULL
            )
        """);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        // Run migration scripts based on oldVersion → newVersion
        if (oldVersion < 2) {
            db.execSQL("ALTER TABLE users ADD COLUMN avatar_url TEXT");
        }
    }

    @Override
    public void onConfigure(SQLiteDatabase db) {
        db.setForeignKeyConstraintsEnabled(true);
    }
}
```

#### 7.1.2 Raw SQL with SQLiteDatabase
```java
SQLiteDatabase db = dbHelper.getWritableDatabase();

// Insert
ContentValues values = new ContentValues();
values.put("username", "john");
values.put("email", "john@example.com");
values.put("created_at", System.currentTimeMillis());
long rowId = db.insert("users", null, values);

// Query (parameterized — always use this to prevent SQL injection)
Cursor cursor = db.query("users", new String[]{"id","username","email"},
    "status = ?", new String[]{"active"},
    null, null, "created_at DESC", "20");
if (cursor != null) {
    while (cursor.moveToNext()) {
        long id = cursor.getLong(cursor.getColumnIndexOrThrow("id"));
        String name = cursor.getString(cursor.getColumnIndexOrThrow("username"));
    }
    cursor.close();  // ALWAYS close cursor
}

// Raw query for complex SQL
Cursor cursor2 = db.rawQuery(
    "SELECT u.*, COUNT(o.id) as order_count FROM users u LEFT JOIN orders o ON o.user_id = u.id WHERE u.id = ?",
    new String[]{String.valueOf(userId)}
);

// Update
int rows = db.update("users", values, "id = ?", new String[]{String.valueOf(id)});

// Delete
int deleted = db.delete("users", "status = ?", new String[]{"banned"});

// Transactions
db.beginTransaction();
try {
    db.insert("orders", null, orderValues);
    db.insert("order_items", null, itemValues);
    db.setTransactionSuccessful();
} finally {
    db.endTransaction();  // auto-rollback if not successful
}
```

---

### 7.2 Room Database (Recommended)

> Room is the official Android ORM — a type-safe abstraction over SQLite. Always prefer Room over raw SQLiteDatabase.

#### 7.2.1 Setup
```groovy
// build.gradle
implementation "androidx.room:room-runtime:2.x.x"
annotationProcessor "androidx.room:room-compiler:2.x.x"  // Java
implementation "androidx.room:room-rxjava3:2.x.x"  // if using RxJava
```

#### 7.2.2 Entity
```java
@Entity(
    tableName = "users",
    indices = {
        @Index(value = {"email"}, unique = true),
        @Index(value = {"status", "created_at"})
    },
    foreignKeys = {
        @ForeignKey(
            entity = CityEntity.class,
            parentColumns = "id",
            childColumns = "city_id",
            onDelete = ForeignKey.SET_NULL
        )
    }
)
public class UserEntity {
    @PrimaryKey(autoGenerate = true)
    public long id;

    @ColumnInfo(name = "username")
    @NonNull
    public String username;

    @ColumnInfo(name = "email")
    @NonNull
    public String email;

    @ColumnInfo(name = "status")
    public String status = "active";

    @ColumnInfo(name = "city_id")
    public Long cityId;

    @ColumnInfo(name = "created_at")
    public long createdAt;

    @Ignore  // not stored in DB
    public String tempSessionToken;
}
```

#### 7.2.3 Data Access Object (DAO)
```java
@Dao
public interface UserDao {
    // Basic CRUD
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    long insert(UserEntity user);

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    List<Long> insertAll(List<UserEntity> users);

    @Update
    int update(UserEntity user);

    @Delete
    int delete(UserEntity user);

    // Queries
    @Query("SELECT * FROM users WHERE id = :id")
    UserEntity findById(long id);

    @Query("SELECT * FROM users WHERE email = :email LIMIT 1")
    UserEntity findByEmail(String email);

    @Query("SELECT * FROM users WHERE status = :status ORDER BY created_at DESC")
    List<UserEntity> findByStatus(String status);

    // LiveData — observe changes
    @Query("SELECT * FROM users WHERE status = 'active' ORDER BY created_at DESC")
    LiveData<List<UserEntity>> observeActiveUsers();

    // Partial update
    @Query("UPDATE users SET status = :status WHERE id = :id")
    int updateStatus(long id, String status);

    // Delete with condition
    @Query("DELETE FROM users WHERE status = 'banned' AND created_at < :before")
    int deleteOldBanned(long before);

    // Count
    @Query("SELECT COUNT(*) FROM users WHERE status = :status")
    int countByStatus(String status);

    // Join query with POJO
    @Query("""
        SELECT u.id, u.username, u.email, c.name AS city_name
        FROM users u
        LEFT JOIN cities c ON c.id = u.city_id
        WHERE u.status = 'active'
        """)
    List<UserWithCityDto> findActiveUsersWithCity();

    // Embedded and Relation
    @Transaction
    @Query("SELECT * FROM users WHERE id = :userId")
    UserWithOrders findUserWithOrders(long userId);
}

// POJO for JOIN result (not an entity)
public class UserWithCityDto {
    public long id;
    public String username;
    public String email;
    public String cityName;  // from cities.name
}

// Relation
public class UserWithOrders {
    @Embedded
    public UserEntity user;

    @Relation(parentColumn = "id", entityColumn = "user_id")
    public List<OrderEntity> orders;
}
```

#### 7.2.4 Database
```java
@Database(
    entities = {UserEntity.class, OrderEntity.class, CityEntity.class},
    version = 2,
    exportSchema = true  // export JSON schema for migration testing
)
@TypeConverters(AppTypeConverters.class)
public abstract class AppDatabase extends RoomDatabase {
    private static volatile AppDatabase INSTANCE;

    public abstract UserDao userDao();
    public abstract OrderDao orderDao();

    public static AppDatabase getInstance(Context context) {
        if (INSTANCE == null) {
            synchronized (AppDatabase.class) {
                if (INSTANCE == null) {
                    INSTANCE = Room.databaseBuilder(
                            context.getApplicationContext(),
                            AppDatabase.class,
                            "myapp.db"
                        )
                        .addMigrations(MIGRATION_1_2)
                        .addCallback(new Callback() {
                            @Override
                            public void onCreate(@NonNull SupportSQLiteDatabase db) {
                                // Prepopulate database
                            }
                        })
                        .build();
                }
            }
        }
        return INSTANCE;
    }

    static final Migration MIGRATION_1_2 = new Migration(1, 2) {
        @Override
        public void migrate(@NonNull SupportSQLiteDatabase db) {
            db.execSQL("ALTER TABLE users ADD COLUMN avatar_url TEXT");
            db.execSQL("CREATE INDEX idx_users_status ON users (status)");
        }
    };
}

// TypeConverter for custom types
public class AppTypeConverters {
    @TypeConverter
    public static Date fromTimestamp(Long value) {
        return value == null ? null : new Date(value);
    }

    @TypeConverter
    public static Long toTimestamp(Date date) {
        return date == null ? null : date.getTime();
    }

    @TypeConverter
    public static List<String> fromJson(String json) {
        return new Gson().fromJson(json, new TypeToken<List<String>>(){}.getType());
    }

    @TypeConverter
    public static String toJson(List<String> list) {
        return new Gson().toJson(list);
    }
}
```

#### 7.2.5 Room Best Practices
- Never access Room on the main thread — use background thread or LiveData
- `allowMainThreadQueries()` — only for tests, never production
- Use `LiveData` for reactive queries — auto-updates UI when data changes
- Use `@Transaction` for queries returning `@Relation` data
- Use `SupportSQLiteDatabase` in migrations (not Room's API)
- Test migrations: `MigrationTestHelper` in `androidTest`
- `RoomDatabase.Callback` — prepopulate database on first create

---

### 7.3 SharedPreferences

```java
// Get preferences
SharedPreferences prefs = context.getSharedPreferences("app_prefs", Context.MODE_PRIVATE);
// Or: PreferenceManager.getDefaultSharedPreferences(context) — default file

// Read
String token = prefs.getString("auth_token", null);
boolean onboarded = prefs.getBoolean("onboarding_complete", false);
int launchCount = prefs.getInt("launch_count", 0);

// Write
prefs.edit()
    .putString("auth_token", "Bearer xyz")
    .putBoolean("onboarding_complete", true)
    .putInt("launch_count", launchCount + 1)
    .apply();  // async — prefer over commit()
    // .commit() — synchronous, returns success bool

// Remove
prefs.edit().remove("auth_token").apply();

// Clear all
prefs.edit().clear().apply();

// Listen for changes
SharedPreferences.OnSharedPreferenceChangeListener listener = (prefs, key) -> {
    if ("theme".equals(key)) applyTheme();
};
prefs.registerOnSharedPreferenceChangeListener(listener);
// Unregister to avoid leak!
prefs.unregisterOnSharedPreferenceChangeListener(listener);
```

---

### 7.4 DataStore (Modern SharedPreferences Replacement)

```java
// Preferences DataStore (replaces SharedPreferences)
// build.gradle: implementation "androidx.datastore:datastore-preferences:1.x.x"

// Create
DataStore<Preferences> dataStore = new DataStoreFactory().create(...);
// Easier: use PreferenceDataStoreFactory or Kotlin extension

// Keys
Preferences.Key<String> TOKEN_KEY = PreferencesKeys.stringKey("auth_token");
Preferences.Key<Boolean> ONBOARDED_KEY = PreferencesKeys.booleanKey("onboarded");

// Read (returns Flow/Flowable — async)
// Write: dataStore.updateData(prefs -> prefs.toMutablePreferences().set(TOKEN_KEY, token));

// Proto DataStore — typed, protocol buffer schema
```

---

### 7.5 File Storage

```java
// Internal storage (private to app, auto-deleted on uninstall)
File filesDir = context.getFilesDir();         // permanent files
File cacheDir = context.getCacheDir();          // may be cleared by system

// Write to internal
FileOutputStream fos = context.openFileOutput("data.txt", Context.MODE_PRIVATE);
fos.write(data.getBytes());
fos.close();

// External storage (shared, user-visible)
File externalFilesDir = context.getExternalFilesDir(Environment.DIRECTORY_PICTURES);  // private, no permission needed
File publicDir = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_PICTURES);

// Scoped Storage (Android 10+) — MediaStore API for shared media
// ContentResolver + MediaStore.Images.Media.EXTERNAL_CONTENT_URI

// FileProvider — share files with other apps securely
Uri fileUri = FileProvider.getUriForFile(context, "com.example.app.fileprovider", file);
intent.setDataAndType(fileUri, "image/jpeg");
intent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);
```

---

## Phase 8 — Networking & REST APIs

---

### 8.1 OkHttp

```java
OkHttpClient client = new OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .writeTimeout(30, TimeUnit.SECONDS)
    .addInterceptor(new HttpLoggingInterceptor().setLevel(HttpLoggingInterceptor.Level.BODY))
    .addInterceptor(chain -> {
        // Auth interceptor
        Request original = chain.request();
        Request request = original.newBuilder()
            .header("Authorization", "Bearer " + getToken())
            .header("Accept", "application/json")
            .method(original.method(), original.body())
            .build();
        return chain.proceed(request);
    })
    .addInterceptor(new RetryInterceptor(3))  // custom retry
    .cache(new Cache(cacheDir, 10 * 1024 * 1024))  // 10MB HTTP cache
    .build();

// Raw request
Request request = new Request.Builder()
    .url("https://api.example.com/users")
    .get()
    .build();

Call call = client.newCall(request);
call.enqueue(new Callback() {
    @Override
    public void onResponse(Call call, Response response) throws IOException {
        if (response.isSuccessful()) {
            String body = response.body().string();
        }
    }
    @Override
    public void onFailure(Call call, IOException e) { /* handle */ }
});
```

---

### 8.2 Retrofit (Recommended)

```java
// Interface definition
public interface ApiService {
    @GET("users")
    Call<ApiResponse<List<UserDto>>> getUsers(@Query("status") String status, @Query("page") int page);

    @GET("users/{id}")
    Call<UserDto> getUserById(@Path("id") long id);

    @POST("users")
    Call<UserDto> createUser(@Body CreateUserRequest request);

    @PUT("users/{id}")
    Call<UserDto> updateUser(@Path("id") long id, @Body UpdateUserRequest request);

    @PATCH("users/{id}/status")
    Call<Void> updateStatus(@Path("id") long id, @Body StatusRequest request);

    @DELETE("users/{id}")
    Call<Void> deleteUser(@Path("id") long id);

    @Multipart
    @POST("users/{id}/avatar")
    Call<UploadResponse> uploadAvatar(
        @Path("id") long id,
        @Part MultipartBody.Part avatarFile,
        @Part("description") RequestBody description
    );

    @GET
    Call<ResponseBody> downloadFile(@Url String fileUrl);

    @Headers({"Cache-Control: max-age=600"})
    @GET("categories")
    Call<List<CategoryDto>> getCategories();
}

// Create client
Retrofit retrofit = new Retrofit.Builder()
    .baseUrl("https://api.example.com/v1/")
    .client(okHttpClient)
    .addConverterFactory(GsonConverterFactory.create(gson))
    .build();

ApiService apiService = retrofit.create(ApiService.class);

// Make call
Call<UserDto> call = apiService.getUserById(42);
call.enqueue(new Callback<UserDto>() {
    @Override
    public void onResponse(Call<UserDto> call, Response<UserDto> response) {
        if (response.isSuccessful() && response.body() != null) {
            UserDto user = response.body();
        } else {
            // Parse error body
            ErrorDto error = gson.fromJson(response.errorBody().string(), ErrorDto.class);
        }
    }
    @Override
    public void onFailure(Call<UserDto> call, Throwable t) {
        if (t instanceof IOException) { /* network error */ }
        else { /* conversion error */ }
    }
});

// Cancel call
call.cancel();
```

---

### 8.3 Gson for JSON

```java
Gson gson = new GsonBuilder()
    .setFieldNamingPolicy(FieldNamingPolicy.LOWER_CASE_WITH_UNDERSCORES)
    .serializeNulls()
    .setDateFormat("yyyy-MM-dd'T'HH:mm:ss'Z'")
    .registerTypeAdapter(Date.class, new DateDeserializer())
    .create();

// POJO
public class UserDto {
    @SerializedName("user_id")
    private long id;

    @SerializedName("full_name")
    private String name;

    @Expose(serialize = false)  // include in deserialization only
    private String passwordHash;

    // getters, setters
}

// Serialize
String json = gson.toJson(userDto);

// Deserialize
UserDto user = gson.fromJson(json, UserDto.class);
List<UserDto> users = gson.fromJson(jsonArray, new TypeToken<List<UserDto>>(){}.getType());
```

---

### 8.4 Error Handling Strategy

```java
public class ApiResult<T> {
    public enum Status { SUCCESS, ERROR, LOADING }

    private final Status status;
    private final T data;
    private final String errorMessage;
    private final int errorCode;

    private ApiResult(Status status, T data, String msg, int code) {
        this.status = status; this.data = data; this.errorMessage = msg; this.errorCode = code;
    }

    public static <T> ApiResult<T> success(T data) { return new ApiResult<>(SUCCESS, data, null, 200); }
    public static <T> ApiResult<T> error(String msg, int code) { return new ApiResult<>(ERROR, null, msg, code); }
    public static <T> ApiResult<T> loading() { return new ApiResult<>(LOADING, null, null, -1); }
}
```

---

### 8.5 Network Security

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">example.com</domain>
        <pin-set expiration="2026-01-01">
            <pin digest="SHA-256">base64EncodedPin==</pin>
            <pin digest="SHA-256">backupPin==</pin>
        </pin-set>
    </domain-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="user"/> <!-- trust user certs in debug -->
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

- Never use `HttpURLConnection` with certificate pinning disabled
- Certificate pinning: pin certificate's public key hash
- `CertificatePinner` in OkHttp
- Never send credentials in URL parameters
- Always use HTTPS

---

## Phase 9 — Threading & Concurrency

---

### 9.1 The Main (UI) Thread

- Android's main thread runs the UI event loop (Looper + MessageQueue)
- **Rule:** Never block the main thread — even for 5ms causes dropped frames; 5 seconds causes ANR
- ANR (Application Not Responding) — dialog appears after 5s (Activity) or 10s (BroadcastReceiver)
- All View operations must happen on main thread
- `runOnUiThread(Runnable)` — post to main thread from any thread
- `View.post(Runnable)` — post after view is ready

---

### 9.2 Handler & Looper (Android's Core Threading Mechanism)

```java
// Looper — processes messages from MessageQueue on a thread
// Each thread can have one Looper (main thread already has one)

// Create background thread with Looper
HandlerThread handlerThread = new HandlerThread("MyWorkerThread");
handlerThread.start();
Handler bgHandler = new Handler(handlerThread.getLooper());

// Post work to background
bgHandler.post(() -> {
    // Background work here
    String result = doExpensiveWork();
    // Post result back to main thread
    mainHandler.post(() -> updateUI(result));
});

// Post delayed
bgHandler.postDelayed(() -> doSomething(), 2000);  // 2 second delay

// Main thread handler
Handler mainHandler = new Handler(Looper.getMainLooper());
mainHandler.post(() -> textView.setText("Done!"));

// Remove callbacks
bgHandler.removeCallbacks(myRunnable);
bgHandler.removeCallbacksAndMessages(null);  // remove all

// Clean up
handlerThread.quitSafely();

// Message passing
Message msg = Message.obtain(handler, what, arg1, arg2, obj);
handler.sendMessage(msg);
handler.sendMessageDelayed(msg, delayMs);
// Handle in Handler.handleMessage(Message msg)
```

---

### 9.3 ExecutorService

```java
// Thread pool for background work
ExecutorService executor = Executors.newFixedThreadPool(4);
Handler mainHandler = new Handler(Looper.getMainLooper());

executor.execute(() -> {
    List<User> users = userDao.findAll();  // DB on background thread
    mainHandler.post(() -> adapter.submitList(users));  // UI on main thread
});

// Future for result
Future<List<User>> future = executor.submit(() -> userDao.findAll());
// future.get() — blocking wait (don't do on main thread)

// Scheduled tasks
ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor();
scheduler.scheduleAtFixedRate(() -> syncData(), 0, 15, TimeUnit.MINUTES);

// Shutdown
executor.shutdown();
try {
    if (!executor.awaitTermination(2, TimeUnit.SECONDS)) {
        executor.shutdownNow();
    }
} catch (InterruptedException e) {
    executor.shutdownNow();
}
```

---

### 9.4 LiveData & ViewModel Threading

```java
// ViewModel executes on background, posts to LiveData (main thread)
public class UserViewModel extends ViewModel {
    private final MutableLiveData<List<User>> users = new MutableLiveData<>();
    private final ExecutorService executor = Executors.newFixedThreadPool(2);
    private final UserRepository repository;

    public LiveData<List<User>> getUsers() { return users; }

    public void loadUsers() {
        executor.execute(() -> {
            List<User> result = repository.getUsers();
            users.postValue(result);  // postValue — safe from any thread
            // setValue() — only on main thread
        });
    }
}
```

---

### 9.5 WorkManager (Background Tasks)

```java
// Guaranteed background work — survives app death, device restart
// Replaces: AsyncTask, IntentService, Firebase JobDispatcher, GcmNetworkManager

// Constraints
Constraints constraints = new Constraints.Builder()
    .setRequiredNetworkType(NetworkType.CONNECTED)
    .setRequiresBatteryNotLow(true)
    .setRequiresStorageNotLow(true)
    .build();

// OneTimeWorkRequest
OneTimeWorkRequest syncRequest = new OneTimeWorkRequest.Builder(SyncWorker.class)
    .setConstraints(constraints)
    .setInputData(new Data.Builder().putLong("user_id", 42).build())
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 10, TimeUnit.MINUTES)
    .addTag("sync")
    .build();

// PeriodicWorkRequest (min interval 15 minutes)
PeriodicWorkRequest periodicSync = new PeriodicWorkRequest.Builder(SyncWorker.class, 1, TimeUnit.HOURS)
    .setConstraints(constraints)
    .build();

// Enqueue
WorkManager wm = WorkManager.getInstance(context);
wm.enqueue(syncRequest);
wm.enqueueUniquePeriodicWork("periodic_sync", ExistingPeriodicWorkPolicy.KEEP, periodicSync);

// Observe
wm.getWorkInfoByIdLiveData(syncRequest.getId()).observe(this, workInfo -> {
    if (workInfo != null && workInfo.getState() == WorkInfo.State.SUCCEEDED) {
        String output = workInfo.getOutputData().getString("result");
    }
});

// Worker implementation
public class SyncWorker extends Worker {
    public SyncWorker(@NonNull Context context, @NonNull WorkerParameters params) {
        super(context, params);
    }

    @NonNull
    @Override
    public Result doWork() {
        long userId = getInputData().getLong("user_id", -1);
        try {
            syncUserData(userId);
            return Result.success(new Data.Builder().putString("result", "synced").build());
        } catch (SyncException e) {
            return getRunAttemptCount() < 3 ? Result.retry() : Result.failure();
        }
    }

    // setProgressAsync() — report progress
    // isStopped() — check if cancelled
}

// Chaining work
WorkManager.getInstance(context)
    .beginWith(cleanupRequest)
    .then(syncRequest)
    .then(notifyRequest)
    .enqueue();
```

---

### 9.6 AsyncTask (Deprecated — Know Why)

- Deprecated in API 30 — replaced by ExecutorService + Handler or Kotlin Coroutines
- Issues: Activity leak (holds implicit reference), config change problems, thread starvation (global thread pool), no cancellation propagation
- Know it for legacy codebases:
  - `doInBackground()` — background thread
  - `onPreExecute()`, `onPostExecute()`, `onProgressUpdate()` — main thread
  - `publishProgress()` — from `doInBackground()`

---

## Phase 10 — Performance Engineering

---

### 10.1 Hierarchy Viewer & Layout Inspector

- **Layout Inspector** (Android Studio) — inspect view hierarchy at runtime
- Flat hierarchy beats deep nesting — use ConstraintLayout
- Every extra ViewGroup = extra measure/layout pass
- `merge` tag — eliminate root ViewGroup when inflating into an existing container
- `ViewStub` — inflate expensive views lazily on demand

---

### 10.2 Overdraw

- **Overdraw** — pixel drawn more than once per frame (wasted GPU work)
- Developer Options → "Debug GPU overdraw" — color overlay
- Colors: blue (1x), green (2x), pink (3x), red (4x+)
- Fixes: remove unnecessary backgrounds, clip views, use drawables instead of layered views

---

### 10.3 Systrace & GPU Rendering

- Developer Options → "Profile GPU rendering" — on-screen bars
- Green = 16ms target
- `TraceCompat.beginSection("mySection")` / `TraceCompat.endSection()` — custom trace
- Android Studio Profiler — CPU, Memory, Network, Energy tabs

---

### 10.4 Memory Profiling

```java
// Avoid these memory leak patterns
// 1. Static reference to Activity/Context
static Activity sActivity;  // ❌

// 2. Inner class holding outer Activity reference
class LeakyTask extends AsyncTask { ... }  // ❌ holds Activity ref
// Fix: static inner class + WeakReference<Activity>

// 3. Registered listeners not unregistered
// Fix: unregister in onPause/onStop/onDestroy

// 4. Unclosed resources (Cursor, Stream, MediaPlayer)
// Fix: use try-with-resources or finally block

// 5. Handler posting to message queue after Activity destroyed
// Fix: handler.removeCallbacksAndMessages(null) in onDestroy

// LeakCanary — detect memory leaks automatically
// implementation 'com.squareup.leakcanary:leakcanary-android:2.x.x' (debugImplementation)
```

---

### 10.5 Bitmap Handling

```java
// NEVER load full bitmap into memory for display — it will OOM
// BitmapFactory.Options — sample down large images
BitmapFactory.Options options = new BitmapFactory.Options();
options.inJustDecodeBounds = true;  // decode size only
BitmapFactory.decodeFile(imagePath, options);
int reqWidth = imageView.getWidth();
int reqHeight = imageView.getHeight();
options.inSampleSize = calculateInSampleSize(options, reqWidth, reqHeight);  // 2, 4, 8...
options.inJustDecodeBounds = false;
Bitmap bitmap = BitmapFactory.decodeFile(imagePath, options);

// calculateInSampleSize: power-of-2 that fits target size
// options.inPreferredConfig = Bitmap.Config.RGB_565 — half memory vs ARGB_8888
// options.inBitmap — reuse memory from existing bitmap

// Use Glide or Picasso instead — they handle all of this
Glide.with(context)
    .load(imageUrl)
    .placeholder(R.drawable.placeholder)
    .error(R.drawable.error_image)
    .centerCrop()
    .into(imageView);
```

---

### 10.6 App Startup Performance

- `StartupActivity` → `MainActivity` pattern — show splash while initializing
- `App Startup library` — sequence initialization, shared between libraries
- Lazy initialization — don't do work in `Application.onCreate()` you can defer
- `Cold start` (process starts from scratch) vs `Warm start` (process alive) vs `Hot start` (Activity in back stack)
- Target cold start < 500ms visible UI
- `Baseline Profiles` — AOT compile critical code paths

---

### 10.7 Battery Optimization

- Background execution limits (Android 8+) — cannot run services freely
- **Doze mode** — device idle, batches network/wakelock access
- **App Standby Buckets** — limits background tasks for rarely-used apps
- `WorkManager` — battery-aware task scheduling
- Use `JobScheduler` constraints (network, charging)
- Avoid `WakeLock` — use `WorkManager` instead
- `BatteryManager` — check battery level, charging state

---

## Phase 11 — Sensors & Hardware

---

### 11.1 SensorManager

```java
SensorManager sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);

// Get sensor
Sensor accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
Sensor gyroscope = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);
Sensor magnetometer = sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD);
Sensor lightSensor = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT);
Sensor proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
Sensor linearAccel = sensorManager.getDefaultSensor(Sensor.TYPE_LINEAR_ACCELERATION);
Sensor rotationVector = sensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR);
Sensor gravity = sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY);
Sensor stepCounter = sensorManager.getDefaultSensor(Sensor.TYPE_STEP_COUNTER);
Sensor stepDetector = sensorManager.getDefaultSensor(Sensor.TYPE_STEP_DETECTOR);
Sensor heartRate = sensorManager.getDefaultSensor(Sensor.TYPE_HEART_RATE);

// Check availability
if (accelerometer == null) {
    // Device doesn't have accelerometer — degrade gracefully
}

// Register listener
SensorEventListener sensorListener = new SensorEventListener() {
    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.sensor.getType() == Sensor.TYPE_ACCELEROMETER) {
            float x = event.values[0];  // m/s² on X axis
            float y = event.values[1];  // m/s² on Y axis
            float z = event.values[2];  // m/s² on Z axis
            // Earth's gravity is ~9.81 m/s² on the axis pointing down
            processAccelerometerData(x, y, z);
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // accuracy: SENSOR_STATUS_UNRELIABLE, LOW, MEDIUM, HIGH
    }
};

// Delay options (tradeoff: accuracy vs battery)
sensorManager.registerListener(sensorListener, accelerometer, SensorManager.SENSOR_DELAY_NORMAL);
// SENSOR_DELAY_NORMAL: 200ms, UI: 60ms, GAME: 20ms, FASTEST: as fast as possible

// Unregister — CRITICAL to avoid battery drain and leak
sensorManager.unregisterListener(sensorListener);
// Always unregister in onPause(), re-register in onResume()
```

---

### 11.2 Accelerometer Use Cases

```java
// Detect shake
class ShakeDetector implements SensorEventListener {
    private static final float SHAKE_THRESHOLD_GRAVITY = 2.7F;
    private static final int SHAKE_SLOP_TIME_MS = 500;
    private static final int SHAKE_COUNT_RESET_TIME_MS = 3000;
    private float mGX, mGY, mGZ;  // gravity filtered values
    private long mShakeTimestamp;
    private int mShakeCount;
    private OnShakeListener mListener;

    @Override
    public void onSensorChanged(SensorEvent event) {
        final float alpha = 0.8f;  // low-pass filter constant
        // Remove gravity component using low-pass filter
        mGX = alpha * mGX + (1 - alpha) * event.values[0];
        mGY = alpha * mGY + (1 - alpha) * event.values[1];
        mGZ = alpha * mGZ + (1 - alpha) * event.values[2];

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
            mListener.onShake(mShakeCount);
        }
    }
}
```

---

### 11.3 Gyroscope

```java
// Gyroscope measures angular velocity (rad/s)
// values[0]: rotation rate around X axis
// values[1]: rotation rate around Y axis
// values[2]: rotation rate around Z axis

// Integrate angular velocity to get rotation angle
private float[] gyroMatrix = new float[9];
private float[] gyroOrientation = new float[3];
private float timestamp;

void processGyroscope(float[] values, long timestamp) {
    float dT = (timestamp - this.timestamp) * NS2S;  // NS2S = 1/1_000_000_000
    float axisX = values[0];
    float axisY = values[1];
    float axisZ = values[2];
    float omegaMagnitude = (float) Math.sqrt(axisX*axisX + axisY*axisY + axisZ*axisZ);
    if (omegaMagnitude > EPSILON) {
        axisX /= omegaMagnitude;
        axisY /= omegaMagnitude;
        axisZ /= omegaMagnitude;
    }
    // Rotation matrix computation
}

// Sensor fusion: combine accelerometer (accurate but noisy) + gyroscope (smooth but drifts)
// Use complementary filter or Kalman filter
float fusedAngle = alpha * (fusedAngle + gyroAngle * dT) + (1 - alpha) * accelAngle;
```

---

### 11.4 Location

```java
// Fused Location Provider (Google Play Services)
FusedLocationProviderClient fusedClient = LocationServices.getFusedLocationProviderClient(this);

// One-time current location
fusedClient.getLastLocation().addOnSuccessListener(location -> {
    if (location != null) {
        double lat = location.getLatitude();
        double lng = location.getLongitude();
    }
});

// Continuous updates
LocationRequest locationRequest = new LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, 5000)
    .setMinUpdateIntervalMillis(2000)
    .setMaxUpdateDelayMillis(10000)
    .build();

LocationCallback locationCallback = new LocationCallback() {
    @Override
    public void onLocationResult(@NonNull LocationResult result) {
        for (Location location : result.getLocations()) {
            processLocation(location);
        }
    }
};

// Request (after permission check)
fusedClient.requestLocationUpdates(locationRequest, locationCallback, Looper.getMainLooper());

// Stop
fusedClient.removeLocationUpdates(locationCallback);

// Geocoding (address from lat/lng)
Geocoder geocoder = new Geocoder(context, Locale.getDefault());
List<Address> addresses = geocoder.getFromLocation(lat, lng, 1);
if (!addresses.isEmpty()) {
    String city = addresses.get(0).getLocality();
    String country = addresses.get(0).getCountryName();
}
```

---

### 11.5 Camera

```java
// CameraX (modern, recommended)
// implementation "androidx.camera:camera-camera2:1.x.x"
// implementation "androidx.camera:camera-lifecycle:1.x.x"
// implementation "androidx.camera:camera-view:1.x.x"

// Preview
PreviewView previewView = binding.previewView;
ListenableFuture<ProcessCameraProvider> cameraProviderFuture = ProcessCameraProvider.getInstance(this);

cameraProviderFuture.addListener(() -> {
    ProcessCameraProvider cameraProvider = cameraProviderFuture.get();

    Preview preview = new Preview.Builder().build();
    preview.setSurfaceProvider(previewView.getSurfaceProvider());

    ImageCapture imageCapture = new ImageCapture.Builder()
        .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
        .build();

    CameraSelector cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA;
    cameraProvider.bindToLifecycle(this, cameraSelector, preview, imageCapture);

    // Take photo
    imageCapture.takePicture(outputOptions, ContextCompat.getMainExecutor(this),
        new ImageCapture.OnImageSavedCallback() {
            @Override
            public void onImageSaved(@NonNull ImageCapture.OutputFileResults results) { }
            @Override
            public void onError(@NonNull ImageCaptureException e) { }
        });
}, ContextCompat.getMainExecutor(this));
```

---

## Phase 12 — Push Notifications & Cloud Messaging

---

### 12.1 Firebase Cloud Messaging (FCM)

```java
// build.gradle: implementation 'com.google.firebase:firebase-messaging:23.x.x'
// google-services.json in app/ directory

// FCM Service
public class MyFirebaseMessagingService extends FirebaseMessagingService {

    @Override
    public void onMessageReceived(@NonNull RemoteMessage message) {
        // Called when app is in foreground
        // Also called in background if data-only message

        String from = message.getFrom();          // sender ID
        Map<String, String> data = message.getData();  // custom key-value pairs

        // Notification payload (shown by system if app in background)
        if (message.getNotification() != null) {
            String title = message.getNotification().getTitle();
            String body = message.getNotification().getBody();
            String imageUrl = message.getNotification().getImageUrl() != null
                ? message.getNotification().getImageUrl().toString() : null;
        }

        // Handle data payload
        if (!data.isEmpty()) {
            String type = data.get("type");
            String orderId = data.get("order_id");
            handleDataMessage(type, orderId);
        }

        // Show local notification when app in foreground
        showNotification(message);
    }

    @Override
    public void onNewToken(@NonNull String token) {
        // Called when FCM token is refreshed
        // Send new token to your backend
        sendTokenToServer(token);
    }

    private void showNotification(RemoteMessage message) {
        String channelId = "default_channel";
        NotificationCompat.Builder builder = new NotificationCompat.Builder(this, channelId)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(message.getNotification().getTitle())
            .setContentText(message.getNotification().getBody())
            .setPriority(NotificationCompat.PRIORITY_DEFAULT)
            .setAutoCancel(true)
            .setContentIntent(buildPendingIntent(message.getData()));

        NotificationManagerCompat.from(this).notify(notificationId, builder.build());
    }
}

// Get token
FirebaseMessaging.getInstance().getToken().addOnCompleteListener(task -> {
    if (task.isSuccessful()) {
        String token = task.getResult();
        // Send to your backend
    }
});

// Subscribe to topic
FirebaseMessaging.getInstance().subscribeToTopic("promotions");
FirebaseMessaging.getInstance().unsubscribeFromTopic("promotions");
```

---

### 12.2 Notification Channels (Android 8.0+)

```java
// Must create channel before showing notifications
private void createNotificationChannels() {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        NotificationManager nm = getSystemService(NotificationManager.class);

        // Order notifications
        NotificationChannel orderChannel = new NotificationChannel(
            "orders", "Order Updates", NotificationManager.IMPORTANCE_HIGH);
        orderChannel.setDescription("Notifications about your orders");
        orderChannel.enableVibration(true);
        orderChannel.setVibrationPattern(new long[]{100, 200, 100, 200});
        orderChannel.enableLights(true);
        orderChannel.setLightColor(Color.BLUE);
        orderChannel.setLockscreenVisibility(Notification.VISIBILITY_PUBLIC);
        nm.createNotificationChannel(orderChannel);

        // Promotional notifications
        NotificationChannel promoChannel = new NotificationChannel(
            "promotions", "Promotions", NotificationManager.IMPORTANCE_LOW);
        promoChannel.setDescription("Deals and promotions");
        nm.createNotificationChannel(promoChannel);
    }
}

// Show notification with deep link
Intent deepLinkIntent = new Intent(this, OrderDetailActivity.class);
deepLinkIntent.putExtra("order_id", orderId);
deepLinkIntent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP);

PendingIntent pendingIntent = PendingIntent.getActivity(this, 0, deepLinkIntent,
    PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);

Notification notification = new NotificationCompat.Builder(this, "orders")
    .setSmallIcon(R.drawable.ic_order)
    .setContentTitle("Order Shipped!")
    .setContentText("Your order #1234 is on its way")
    .setStyle(new NotificationCompat.BigTextStyle()
        .bigText("Your order #1234 has been shipped and will arrive by Tuesday, Jan 15"))
    .setLargeIcon(BitmapFactory.decodeResource(getResources(), R.drawable.ic_package))
    .setContentIntent(pendingIntent)
    .setAutoCancel(true)
    .addAction(R.drawable.ic_track, "Track", trackPendingIntent)
    .setCategory(NotificationCompat.CATEGORY_STATUS)
    .setVisibility(NotificationCompat.VISIBILITY_PUBLIC)
    .build();

NotificationManagerCompat.from(this).notify(NOTIFICATION_ID_ORDER, notification);
```

---

### 12.3 Notification Permission (Android 13+)

```java
// POST_NOTIFICATIONS is now a dangerous permission
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    requestPermissionLauncher.launch(Manifest.permission.POST_NOTIFICATIONS);
}
```

---

## Phase 13 — Architecture Patterns

---

### 13.1 Why Architecture Matters

- **No architecture** (God Activity): untestable, impossible to modify, everyone touches everything
- **Good architecture**: each class has one job, everything is testable in isolation

---

### 13.2 MVC (Avoid for Android)

- Model: data classes
- View: XML layouts
- Controller: Activity/Fragment
- Problem: Activity becomes "Massive View Controller" — handles UI, business logic, data access, navigation

---

### 13.3 MVP (Intermediate Step)

- Model: data + business logic
- View: Activity/Fragment implements View interface
- Presenter: pure Java class, no Android dependencies, calls View interface methods
- Testable: Presenter can be unit tested with mocked View

---

### 13.4 MVVM + LiveData + ViewModel (Google Recommended)

```java
// Model — data classes
public class User {
    public final long id;
    public final String username;
    public final String email;
    public User(long id, String username, String email) {
        this.id = id; this.username = username; this.email = email;
    }
}

// Repository — single source of truth
public class UserRepository {
    private final ApiService apiService;
    private final UserDao userDao;

    public LiveData<List<User>> getUsers() {
        // Return from DB while fetching from network
        LiveData<List<UserEntity>> dbSource = userDao.observeActiveUsers();
        // Network sync in background
        refreshUsers();
        return Transformations.map(dbSource, entities -> UserMapper.toDomain(entities));
    }

    private void refreshUsers() {
        ExecutorService executor = Executors.newSingleThreadExecutor();
        executor.execute(() -> {
            Response<List<UserDto>> response = apiService.getUsers("active", 1).execute();
            if (response.isSuccessful()) {
                userDao.insertAll(UserMapper.toEntity(response.body()));
            }
        });
    }
}

// ViewModel
public class UserListViewModel extends ViewModel {
    private final UserRepository repository;
    private final MutableLiveData<String> searchQuery = new MutableLiveData<>("");
    private final LiveData<List<User>> allUsers;
    private final LiveData<List<User>> filteredUsers;

    public UserListViewModel(UserRepository repository) {
        this.repository = repository;
        this.allUsers = repository.getUsers();
        this.filteredUsers = Transformations.switchMap(searchQuery, query ->
            Transformations.map(allUsers, users ->
                users.stream()
                    .filter(u -> u.username.toLowerCase().contains(query.toLowerCase()))
                    .collect(Collectors.toList())
            )
        );
    }

    public LiveData<List<User>> getFilteredUsers() { return filteredUsers; }
    public void setSearchQuery(String query) { searchQuery.setValue(query); }

    @Override
    protected void onCleared() {
        super.onCleared();
        // Cancel ongoing work if any
    }
}

// Activity/Fragment
public class UserListFragment extends Fragment {
    private UserListViewModel viewModel;
    private FragmentUserListBinding binding;
    private UserAdapter adapter;

    @Override
    public void onViewCreated(@NonNull View view, Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);

        viewModel = new ViewModelProvider(this, new UserListViewModelFactory(repository))
            .get(UserListViewModel.class);

        adapter = new UserAdapter(user -> navigateToDetail(user.id));
        binding.recyclerView.setAdapter(adapter);

        viewModel.getFilteredUsers().observe(getViewLifecycleOwner(), users -> {
            adapter.submitList(users);
            binding.emptyView.setVisibility(users.isEmpty() ? View.VISIBLE : View.GONE);
        });

        binding.searchView.addTextChangedListener(new TextWatcher() {
            @Override
            public void afterTextChanged(Editable s) {
                viewModel.setSearchQuery(s.toString());
            }
            // ... other overrides
        });
    }
}
```

---

### 13.5 Navigation Component (Jetpack)

```xml
<!-- res/navigation/nav_graph.xml -->
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    app:startDestination="@id/homeFragment">

    <fragment android:id="@+id/homeFragment" android:name=".ui.HomeFragment">
        <action android:id="@+id/action_home_to_detail"
            app:destination="@id/detailFragment">
            <argument android:name="userId" app:argType="long" />
        </action>
    </fragment>

    <fragment android:id="@+id/detailFragment" android:name=".ui.DetailFragment">
        <argument android:name="userId" app:argType="long" />
    </fragment>
</navigation>
```

```java
// Navigate
NavController navController = NavHostFragment.findNavController(this);
Bundle args = new Bundle();
args.putLong("userId", user.id);
navController.navigate(R.id.action_home_to_detail, args);

// With SafeArgs plugin (type-safe)
// ActionHomeFragmentToDetailFragment action =
//     HomeFragmentDirections.actionHomeToDetail(user.id);
// navController.navigate(action);

// Back
navController.popBackStack();
navController.popBackStack(R.id.homeFragment, false);

// Deep link
navController.navigate(R.id.deepLinkAction, deepLinkArgs);
```

---

### 13.6 Paging 3 (Jetpack)

```java
// For large datasets — loads data in pages
public class UserPagingSource extends PagingSource<Integer, User> {
    private final ApiService apiService;

    @Override
    public Single<LoadResult<Integer, User>> loadSingle(LoadParams<Integer> params) {
        int page = params.getKey() != null ? params.getKey() : 1;
        return apiService.getUsers(page, params.getLoadSize())
            .subscribeOn(Schedulers.io())
            .map(response -> new LoadResult.Page<>(
                UserMapper.toDomain(response.data),
                page == 1 ? null : page - 1,  // prev key
                response.hasNextPage ? page + 1 : null  // next key
            ));
    }

    @Override
    public Integer getRefreshKey(PagingState<Integer, User> state) {
        return state.getAnchorPosition() != null ? state.getAnchorPosition() / 20 + 1 : 1;
    }
}

// ViewModel
Pager<Integer, User> pager = new Pager<>(
    new PagingConfig(20, 5, true),  // pageSize, prefetchDistance, enablePlaceholders
    () -> new UserPagingSource(apiService)
);
LiveData<PagingData<User>> pagingData = PagingLiveData.getLiveData(pager);

// Adapter
PagingDataAdapter<User, UserViewHolder> pagingAdapter = new PagingDataAdapter<>(...);
pagingAdapter.addLoadStateListener(loadStates -> {
    boolean isLoading = loadStates.getRefresh() instanceof LoadState.Loading;
    boolean isError = loadStates.getRefresh() instanceof LoadState.Error;
});
```

---

## Phase 14 — Dependency Injection

---

### 14.1 Why DI?

- Test with mocks: swap real implementations with test doubles
- Single source of truth for object creation
- Automatic lifecycle management
- No global state / singletons scattered everywhere

---

### 14.2 Manual DI (Understand Before Using Framework)

```java
// AppContainer — manual DI container
public class AppContainer {
    private final OkHttpClient okHttpClient;
    private final ApiService apiService;
    public final UserRepository userRepository;

    public AppContainer(Context context) {
        okHttpClient = new OkHttpClient.Builder().build();
        Retrofit retrofit = new Retrofit.Builder()
            .baseUrl("https://api.example.com/")
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build();
        apiService = retrofit.create(ApiService.class);
        AppDatabase db = AppDatabase.getInstance(context);
        userRepository = new UserRepository(apiService, db.userDao());
    }
}

// In Application class
public class MyApp extends Application {
    public AppContainer appContainer;
    @Override
    public void onCreate() {
        super.onCreate();
        appContainer = new AppContainer(this);
    }
}

// In Activity/Fragment
UserRepository repo = ((MyApp) getApplication()).appContainer.userRepository;
```

---

### 14.3 Hilt (Google's DI for Android)

```java
// @HiltAndroidApp on Application
@HiltAndroidApp
public class MyApp extends Application {}

// Provide dependencies
@Module
@InstallIn(SingletonComponent.class)
public abstract class NetworkModule {
    @Provides
    @Singleton
    public static OkHttpClient provideOkHttp() { return new OkHttpClient.Builder().build(); }

    @Provides
    @Singleton
    public static ApiService provideApiService(OkHttpClient client) {
        return new Retrofit.Builder()
            .baseUrl("https://api.example.com/")
            .client(client)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(ApiService.class);
    }

    @Binds
    @Singleton
    public abstract UserRepository bindUserRepository(UserRepositoryImpl impl);
}

@Module
@InstallIn(SingletonComponent.class)
public class DatabaseModule {
    @Provides
    @Singleton
    public static AppDatabase provideDatabase(@ApplicationContext Context context) {
        return Room.databaseBuilder(context, AppDatabase.class, "app.db").build();
    }

    @Provides
    public static UserDao provideUserDao(AppDatabase db) { return db.userDao(); }
}

// Inject in Activity/Fragment
@AndroidEntryPoint
public class UserListFragment extends Fragment {
    @Inject
    UserRepository repository;  // injected automatically

    // Hilt ViewModelFactory is automatic — no need for factory
    private UserListViewModel viewModel;
    // viewModel = new ViewModelProvider(this).get(UserListViewModel.class);
}

// ViewModel with Hilt
@HiltViewModel
public class UserListViewModel extends ViewModel {
    @Inject
    public UserListViewModel(UserRepository repository) {
        this.repository = repository;
    }
}
```

---

## Phase 15 — Testing & Quality Engineering

---

### 15.1 Unit Testing

```java
// JUnit 4 + Mockito
@RunWith(MockitoJUnitRunner.class)
public class UserRepositoryTest {
    @Mock ApiService mockApiService;
    @Mock UserDao mockUserDao;
    @InjectMocks UserRepositoryImpl repository;

    @Test
    public void getUser_returnsUser_whenApiSucceeds() throws IOException {
        // Arrange
        UserDto expectedUser = new UserDto(1L, "john", "john@example.com");
        Response<UserDto> response = Response.success(expectedUser);
        when(mockApiService.getUserById(1L)).thenReturn(mockCall(response));

        // Act
        User result = repository.getUser(1L);

        // Assert
        assertNotNull(result);
        assertEquals("john", result.getUsername());
        verify(mockApiService).getUserById(1L);
    }

    @Test(expected = NetworkException.class)
    public void getUser_throwsNetworkException_whenApiFails() throws IOException {
        when(mockApiService.getUserById(anyLong())).thenReturn(mockFailingCall());
        repository.getUser(1L);
    }
}

// ViewModel test
public class UserListViewModelTest {
    @Rule
    public InstantTaskExecutorRule instantTaskExecutorRule = new InstantTaskExecutorRule();

    @Mock UserRepository mockRepository;
    private UserListViewModel viewModel;

    @Before
    public void setUp() {
        MockitoAnnotations.openMocks(this);
        MutableLiveData<List<User>> users = new MutableLiveData<>(List.of(new User(1, "john", "j@j.com")));
        when(mockRepository.getUsers()).thenReturn(users);
        viewModel = new UserListViewModel(mockRepository);
    }

    @Test
    public void filteredUsers_returnsAll_whenQueryEmpty() {
        viewModel.setSearchQuery("");
        List<User> result = LiveDataTestUtil.getValue(viewModel.getFilteredUsers());
        assertEquals(1, result.size());
    }
}
```

---

### 15.2 Instrumented Tests (androidTest)

```java
@RunWith(AndroidJUnit4.class)
public class UserDaoTest {
    private AppDatabase db;
    private UserDao userDao;

    @Before
    public void createDb() {
        Context context = ApplicationProvider.getApplicationContext();
        db = Room.inMemoryDatabaseBuilder(context, AppDatabase.class)
            .allowMainThreadQueries()
            .build();
        userDao = db.userDao();
    }

    @After
    public void closeDb() { db.close(); }

    @Test
    public void insertUser_andRetrieve() {
        UserEntity user = new UserEntity();
        user.username = "john";
        user.email = "john@example.com";
        long id = userDao.insert(user);
        UserEntity retrieved = userDao.findById(id);
        assertEquals("john", retrieved.username);
    }
}
```

---

### 15.3 Espresso (UI Tests)

```java
@RunWith(AndroidJUnit4.class)
@LargeTest
public class LoginActivityTest {
    @Rule
    public ActivityScenarioRule<LoginActivity> activityRule =
        new ActivityScenarioRule<>(LoginActivity.class);

    @Test
    public void successfulLogin_navigatesToHome() {
        // Type credentials
        onView(withId(R.id.et_email)).perform(typeText("john@example.com"), closeSoftKeyboard());
        onView(withId(R.id.et_password)).perform(typeText("password123"), closeSoftKeyboard());

        // Click login
        onView(withId(R.id.btn_login)).perform(click());

        // Verify navigation to home
        onView(withId(R.id.home_container)).check(matches(isDisplayed()));
    }

    @Test
    public void emptyEmail_showsError() {
        onView(withId(R.id.btn_login)).perform(click());
        onView(withId(R.id.et_email)).check(matches(hasErrorText("Email is required")));
    }
}
```

---

### 15.4 Code Analysis

- **Lint** — `./gradlew lint` — static analysis built into Android
  - `@SuppressLint("...")` — suppress specific warnings
  - `lint.xml` — configure rules
- **SpotBugs / FindBugs** — detect common Java bugs
- **Checkstyle** — enforce code style rules
- ProGuard/R8 rules: `@Keep` annotation, `-keep` rules in `proguard-rules.pro`

---

## Phase 16 — CI/CD & Deployment

---

### 16.1 Gradle

```groovy
// app/build.gradle
android {
    compileSdk 35
    defaultConfig {
        applicationId "com.example.myapp"
        minSdk 23
        targetSdk 35
        versionCode 42
        versionName "1.5.0"
        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
        buildConfigField "String", "API_URL", '"https://api.example.com/"'
        resValue "string", "app_name_dynamic", "My App"
    }

    buildTypes {
        debug {
            applicationIdSuffix ".debug"
            debuggable true
            minifyEnabled false
        }
        release {
            minifyEnabled true                           // enable R8
            shrinkResources true                        // remove unused resources
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            signingConfig signingConfigs.release
        }
    }

    productFlavors {
        flavorDimensions "environment"
        dev {
            dimension "environment"
            applicationIdSuffix ".dev"
            buildConfigField "String", "API_URL", '"https://dev.api.example.com/"'
        }
        prod {
            dimension "environment"
            buildConfigField "String", "API_URL", '"https://api.example.com/"'
        }
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
        coreLibraryDesugaringEnabled true  // Java 8+ APIs on older Android
    }

    buildFeatures {
        viewBinding true
        buildConfig true
    }
}
```

---

### 16.2 Signing

```groovy
// Store keystore info in local.properties (gitignored)
def keystoreProperties = new Properties()
keystoreProperties.load(new FileInputStream(rootProject.file("keystore.properties")))

signingConfigs {
    release {
        storeFile file(keystoreProperties['storeFile'])
        storePassword keystoreProperties['storePassword']
        keyAlias keystoreProperties['keyAlias']
        keyPassword keystoreProperties['keyPassword']
    }
}

// Generate keystore
keytool -genkey -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-key-alias
```

---

### 16.3 GitHub Actions

```yaml
name: Android CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - uses: gradle/gradle-build-action@v2

      - name: Run lint
        run: ./gradlew lint

      - name: Run unit tests
        run: ./gradlew testDebugUnitTest

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: app/build/reports/tests/

  build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: '17', distribution: 'temurin' }

      - name: Decode keystore
        run: echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 -d > app/keystore.jks

      - name: Build release APK
        run: ./gradlew assembleProdRelease
        env:
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: release-apk
          path: app/build/outputs/apk/prod/release/*.apk

  deploy:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Upload to Firebase App Distribution
        uses: wzieba/Firebase-Distribution-Github-Action@v1
        with:
          appId: ${{ secrets.FIREBASE_APP_ID }}
          serviceCredentialsFileContent: ${{ secrets.CREDENTIAL_FILE_CONTENT }}
          groups: testers
          file: app/build/outputs/apk/prod/release/app-prod-release.apk
```

---

### 16.4 Firebase App Distribution

- Internal testing before Play Store
- SDK for testers to get in-app updates
- Invite testers by email or group
- Integrate with Fastlane or GitHub Actions

---

### 16.5 Play Store Deployment

```bash
# Build App Bundle (preferred over APK)
./gradlew bundleProdRelease

# Output: app/build/outputs/bundle/prodRelease/app-prod-release.aab

# Upload via Play Console:
# Internal testing → Closed testing → Open testing → Production

# Fastlane supply
supply --aab app-release.aab --track internal --json_key play_store_key.json
```

---

## Phase 17 — Open-Source Ecosystem

---

### 17.1 Image Loading
- **Glide** (Google) — fast, lifecycle-aware, configurable, most popular
- **Picasso** (Square) — simpler API, smaller
- **Coil** — Kotlin-first, coroutines, smaller than Glide

### 17.2 Networking
- **Retrofit** (Square) — REST client
- **OkHttp** (Square) — HTTP client with interceptors
- **Volley** (Google) — simpler, older, integrated into Android

### 17.3 DI
- **Hilt** (Google) — Dagger built for Android
- **Dagger 2** — compile-time DI, steep learning curve
- **Koin** — Kotlin DSL, runtime DI

### 17.4 Reactive
- **RxJava 3** — reactive streams, powerful operators
- **RxAndroid** — Android scheduler support for RxJava
- LiveData — simpler, lifecycle-aware, for UI

### 17.5 JSON
- **Gson** (Google) — simple, reflection-based
- **Moshi** (Square) — faster, null-safe, Kotlin support
- **Jackson** — most powerful, most complex

### 17.6 Database
- **Room** (Google, Jetpack) — ORM over SQLite
- **Realm** — object database, cross-platform
- **SQLCipher** — encrypted SQLite

### 17.7 Logging
- **Timber** — flexible logging, build-variant-aware tags
- Use: `Timber.plant(new Timber.DebugTree())` in debug, `CrashReportingTree` in release

### 17.8 Crash Reporting
- **Firebase Crashlytics** — real-time crash reports, Google integration
- **Sentry** — advanced error tracking, performance monitoring

### 17.9 Analytics
- **Firebase Analytics** — events, user properties, funnels
- **Mixpanel** — product analytics, retention analysis

### 17.10 Utilities
- **Lottie** (Airbnb) — After Effects animations in Android
- **PhotoView** — pinch-to-zoom ImageView
- **MPAndroidChart** — charts and graphs
- **Shimmer** (Facebook) — loading skeleton effect
- **Dexter** (Karumi) — runtime permission handling
- **EventBus** (GreenRobot) — event bus for decoupled communication
- **ThreeTenABP** — Java 8 time API backport for older Android

---

## Phase 18 — Android Internals & Build System

---

### 18.1 ART & DEX

- Java source `.java` → Java bytecode `.class` → DEX bytecode `.dex`
- `dx` (old) / `d8` (new) / `r8` (with shrinking + minification)
- DEX method reference limit: 65,536 (64K methods) → **Multidex** for larger apps
  - `multiDexEnabled true` in `defaultConfig`
  - `MultiDex.install(this)` in `Application.attachBaseContext()`
  - API 21+ doesn't need manual setup (native multidex)
- ART AOT: compiles DEX to native `.oat` at install time
- Profile-Guided Optimization: after running, JIT profiles → AOT compile hot code

---

### 18.2 R8 / ProGuard

```proguard
# Keep model classes for Gson
-keep class com.example.myapp.data.dto.** { *; }
-keepclassmembers class com.example.myapp.data.dto.** { *; }

# Keep Retrofit interfaces
-keep interface com.example.myapp.network.** { *; }

# Keep custom views
-keep public class * extends android.view.View { *; }

# Keep Parcelable
-keep class * implements android.os.Parcelable {
    public static final android.os.Parcelable$Creator *;
}

# Retrofit
-dontwarn retrofit2.**
-keep class retrofit2.** { *; }

# OkHttp
-dontwarn okhttp3.**
-dontwarn okio.**
```

---

### 18.3 Binder IPC

- All inter-process communication in Android goes through Binder
- `Binder` — base class for IPC objects
- `IBinder` interface — remote callable
- `AIDL` (Android Interface Definition Language) — define IPC interfaces
- Activity starts, service binds, content provider queries — all use Binder internally
- `Binder` transaction has 1MB limit — can cause `TransactionTooLargeException`

---

### 18.4 Looper / MessageQueue / Handler (Deep)

```
Main Thread:
  Looper (infinite loop)
    ↓
  MessageQueue (FIFO)
    ↓
  Message { what, arg1, arg2, obj, target=Handler, callback=Runnable }
    ↓
  Handler.handleMessage(msg) or msg.callback.run()
```

- `Looper.prepare()` — create looper for current thread
- `Looper.loop()` — start processing (blocks forever)
- `Looper.myLooper()` — current thread's looper
- `Looper.getMainLooper()` — main thread's looper
- `Handler(looper)` — send messages to a looper's queue
- Message pool: `Message.obtain()` — reuse from pool (avoid `new Message()`)
- Barriers: `MessageQueue.postSyncBarrier()` — block synchronous messages (used by Choreographer for frame callbacks)

---

## Phase 19 — Build Your Own Android Libraries

---

### 19.1 Android Library Module

```
my-library/
├── src/
│   ├── main/
│   │   ├── java/com/example/library/
│   │   │   ├── MyLibrary.java          # Public API entry point
│   │   │   ├── internal/               # Package-private internals
│   │   │   └── model/
│   │   └── res/
│   │       └── values/
│   │           └── attrs.xml           # Custom XML attributes
│   └── test/
└── build.gradle:
    apply plugin: 'com.android.library'
    android { ... }
```

---

### 19.2 Build a Network Status Library

```
Step 1: NetworkObserver class
  - ConnectivityManager + NetworkCallback
  - LiveData<NetworkStatus>
  - NetworkStatus enum: CONNECTED, DISCONNECTED, METERED

Step 2: Lifecycle-aware
  - Implement LifecycleObserver
  - Register on ON_START, unregister on ON_STOP

Step 3: Handle Android API differences
  - API 21+: ConnectivityManager.registerNetworkCallback()
  - Check capabilities: NET_CAPABILITY_INTERNET, NET_CAPABILITY_VALIDATED

Step 4: Expose public API
  - NetworkObserver.observe(lifecycle, observer)
  - NetworkObserver.isConnected()

Step 5: Tests (JUnit + Mockito)
Step 6: Publish to Maven / JitPack
```

---

### 19.3 Build a RecyclerView Adapter Library

```
Step 1: GenericAdapter<T>
  - DiffCallback via generic
  - Automatic ViewHolder generation via ViewBinding

Step 2: MultiTypeAdapter
  - Register type → ViewHolder mapping
  - Automatic dispatch

Step 3: SwipeActionHelper
  - Wraps ItemTouchHelper
  - Swipe-to-delete, swipe-to-archive
  - Undo snackbar

Step 4: StickyHeaderDecoration
  - Draw headers that stick to top
  - Efficient: reuse between items with same header

Step 5: EmptyStateView
  - Show empty, loading, error states via StateAdapter

Step 6: Publish to GitHub Packages
```

---

### 19.4 Build a Form Validation Library

```
Step 1: Validator<T> interface
  - validate(T value) → ValidationResult

Step 2: Built-in validators
  - Required, MinLength, MaxLength
  - Email, Phone, URL
  - Regex, Range, Custom

Step 3: ValidationChain
  - Compose multiple validators
  - Fail-fast or collect-all-errors mode

Step 4: TextInputLayout binding
  - Extension method: textInputLayout.validate(validators)
  - Auto-shows error on text change (debounced)

Step 5: Form-level validation
  - FormValidator: validate all fields at once
  - Returns Map<FieldId, ValidationResult>

Step 6: Annotations (optional)
  - @Required, @Email on data class fields
  - Reflection-based validator

Step 7: Tests and publish
```

---

## Month-by-Month Timeline

| Month | Focus | Phases |
|---|---|---|
| 1 | Java mastery + Android foundations + SDK deep dive | Phase 1, 2, 3 |
| 2 | UI development + Material Design + Multi-screen | Phase 4, 5, 6 |
| 3 | Room + SQLite + Networking + Architecture (MVVM) | Phase 7, 8, 13 |
| 4 | Threading + Performance + Navigation + Hilt | Phase 9, 10, 14 |
| 5 | Sensors + FCM + Testing + CI/CD | Phase 11, 12, 15, 16 |
| Ongoing | Ecosystem + Internals + Build libraries | Phase 17, 18, 19 |

---

## Projects to Build at Each Level

### Beginner (Month 1-2)
- Calculator app — custom View, touch events
- Weather app — REST API (OpenWeatherMap) + Retrofit + RecyclerView
- Notes app — Room DB + CRUD operations

### Intermediate (Month 2-3)
- **Task Manager** — MVVM + Room + RecyclerView with DiffUtil + swipe-to-delete
- News Reader — Paging 3 + Retrofit + Glide + offline caching
- QR Scanner — CameraX + MLKit

### Advanced (Month 3-4)
- **Ride-sharing app (like CoRide)** — MVVM + Hilt + Room + Retrofit + Google Maps + Sensor-based device orientation
- Step Counter — Sensor API + Room + RecyclerView weekly stats
- Chat app — FCM + RecyclerView + multiple view types + background sync

### Engineer Level (Month 5)
- Full CI/CD pipeline with GitHub Actions (lint + unit test + build + deploy to Firebase)
- Performance audit on your best app (Layout Inspector + Profiler + LeakCanary)
- Write and publish a library to JitPack

### Library Creator Level (Ongoing)
- Publish a RecyclerView utility library with 50+ GitHub stars
- Write a Retrofit interceptor for automatic token refresh
- Build a sensor fusion library (accelerometer + gyroscope → stable orientation)
- Contribute to a popular open-source Android library (Glide, Retrofit, Room)

---

## JD Skills Checklist

| JD Requirement | Covered In |
|---|---|
| Translate wireframes to high quality code | Phase 4, 5, 6 |
| High performance, reusable, reliable Java | Phase 1, 10, 18 |
| Performance, quality, responsiveness | Phase 10, 15 |
| Identify and fix bottlenecks | Phase 10, 14 |
| Code quality and automatization | Phase 15, 16 |
| Android SDK, different versions, screen sizes | Phase 3, 5 |
| SQL and Room database | Phase 7 |
| RESTful APIs | Phase 8 |
| Android UI design principles | Phase 4, 5, 6 |
| Offline storage, threading, performance tuning | Phase 7, 9, 10 |
| Natural user interfaces (touch) | Phase 4.6 |
| Gyroscopes and accelerometers | Phase 11 |
| Open-source Android ecosystem | Phase 17 |
| Business → technical requirements | Phase 13 |
| Cloud message APIs, push notifications | Phase 12 |
| Benchmarking and optimization | Phase 10 |
| Google's Android design principles | Phase 6 |
| Git | Phase 16 |
| Continuous integration | Phase 16 |

---

## Resources

### Official
- [Android Developers Documentation](https://developer.android.com/docs)
- [Android API Reference](https://developer.android.com/reference)
- [Material Design 3](https://m3.material.io)
- [Android Architecture Guides](https://developer.android.com/topic/architecture)
- [Google Codelabs](https://codelabs.developers.google.com/?cat=Android)

### Books
- *Android Programming: The Big Nerd Ranch Guide* — Bill Phillips, Chris Stewart
- *Efficient Android Threading* — Anders Göransson
- *Android Security Cookbook* — Keith Makan

### Courses
- Google's Android Basics (free, developer.android.com)
- Udacity Android Developer Nanodegree
- Ray Wenderlich Android tutorials

### Community
- [r/androiddev](https://reddit.com/r/androiddev)
- Android Weekly newsletter
- Stack Overflow `[android]` tag
- Google I/O talks (YouTube)
- Android Developers YouTube channel

---

*Last updated: 2026*
*Engineer principle: read the Android source code at cs.android.com — every answer is there.*
