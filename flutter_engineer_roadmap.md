# Flutter Zero → Engineer: The Complete Roadmap
> **Goal:** Not just someone who uses Flutter — someone who *understands* it deeply enough to build frameworks, libraries, and tools *for other Flutter developers.*

---

## Table of Contents

1. [Engineer vs Developer Mindset](#0-engineer-vs-developer-mindset)
2. [Phase 1 — Dart: Absolute Beginner to Expert](#phase-1--dart-absolute-beginner-to-expert)
3. [Phase 2 — Flutter Foundations](#phase-2--flutter-foundations)
4. [Phase 3 — Flutter Internals (How Flutter Actually Works)](#phase-3--flutter-internals)
5. [Phase 4 — State Management: Use → Understand → Build Your Own](#phase-4--state-management)
6. [Phase 5 — Architecture Patterns](#phase-5--architecture-patterns)
7. [Phase 6 — Advanced UI & Custom Rendering](#phase-6--advanced-ui--custom-rendering)
8. [Phase 7 — Animations (Complete)](#phase-7--animations)
9. [Phase 8 — Performance Engineering](#phase-8--performance-engineering)
10. [Phase 9 — Platform Integration & Native Plugins](#phase-9--platform-integration--native-plugins)
11. [Phase 10 — Testing & Quality Engineering](#phase-10--testing--quality-engineering)
12. [Phase 11 — DevOps, CI/CD & Deployment](#phase-11--devops-cicd--deployment)
13. [Phase 12 — Package & Library Engineering (Build for Others)](#phase-12--package--library-engineering)
14. [Phase 13 — Flutter Framework Internals & Contribution](#phase-13--flutter-framework-internals--contribution)
15. [Phase 14 — Engineering Culture & Career](#phase-14--engineering-culture--career)
16. [Month-by-Month Timeline](#month-by-month-timeline)
17. [Projects to Build at Each Level](#projects-to-build-at-each-level)

---

## 0. Engineer vs Developer Mindset

Before writing a single line of code, understand what separates these two roles:

| Dimension | Developer | Engineer |
|---|---|---|
| **Thinking** | "How do I use this?" | "How does this work? Why does it work this way?" |
| **Output** | Features | Systems |
| **Debugging** | Trial and error | Hypothesis → trace → verify |
| **Architecture** | Follows a pattern | Chooses/designs the right pattern |
| **Libraries** | Consumes them | Can build them |
| **Performance** | "It works" | "Why is it janking? Which thread? Which widget rebuild?" |
| **Testing** | Optional | Non-negotiable |
| **Documentation** | Writes code | Writes code + explains decisions |
| **Scope** | My feature | The whole product + team productivity |

> **Engineer rule:** Every time you use a library, ask — *"how would I build this myself?"*. You don't have to. But knowing the answer is what makes you an engineer.

---

## Phase 1 — Dart: Absolute Beginner to Expert

> Dart is your foundation. Flutter is built on Dart. Your libraries will be written in Dart. Master it fully.

---

### 1.1 Dart Basics

#### 1.1.1 Setup & Tooling
- Install Dart SDK
- DartPad (browser REPL for quick experiments)
- VS Code / IntelliJ setup with Dart plugin
- `dart` CLI: `dart run`, `dart compile`, `dart analyze`, `dart format`
- Understanding `pubspec.yaml` structure
- `pub get`, `pub upgrade`, `pub outdated`

#### 1.1.2 Variables & Types
- `var`, `final`, `const` — know the exact difference
  - `var`: type inferred at compile time, mutable
  - `final`: single assignment, value set at runtime
  - `const`: compile-time constant, deeply immutable
- Explicit type annotations: `int x = 5;`
- Built-in types:
  - `int` — 64-bit integer
  - `double` — 64-bit float
  - `num` — parent of int and double
  - `String` — UTF-16 encoded, immutable
  - `bool` — true/false only (no truthy/falsy)
  - `List<T>` — ordered, indexed
  - `Set<T>` — unordered, unique
  - `Map<K, V>` — key-value pairs
  - `Null` — the type of `null`
  - `dynamic` — opt out of type checking (avoid)
  - `Object` — root of all Dart types
  - `void` — no meaningful return value
  - `Never` — function never returns (always throws)
- Type inference: when to annotate vs let Dart infer
- `Object?` vs `dynamic` — critical difference
- Late variables: `late String name;` — deferred initialization
- `late final` — initialize once, lazily

#### 1.1.3 Operators
- Arithmetic: `+`, `-`, `*`, `/`, `~/` (integer division), `%`
- Equality: `==`, `!=` (structural, not reference)
- Comparison: `<`, `>`, `<=`, `>=`
- Type test: `is`, `is!`, `as`
- Assignment: `=`, `+=`, `-=`, `*=`, `/=`, `~/=`, `%=`
- Null-aware: `??` (if null), `??=` (assign if null), `?.` (null-safe access), `!` (null assertion)
- Cascade: `..` and `?..` — method chaining on same object
- Spread: `...list`, `...?nullableList`
- Ternary: `condition ? a : b`

#### 1.1.4 Strings
- String literals: single quote, double quote (both valid)
- String interpolation: `'Hello $name'`, `'Result: ${a + b}'`
- Multi-line: triple quotes `'''...'''`
- Raw strings: `r'no \n escaping here'`
- String methods: `length`, `isEmpty`, `contains()`, `startsWith()`, `endsWith()`, `indexOf()`, `substring()`, `split()`, `trim()`, `toLowerCase()`, `toUpperCase()`, `replaceAll()`, `replaceFirst()`
- StringBuffer — efficient string building in loops
- String comparison: `==` works correctly, `compareTo()` for ordering

#### 1.1.5 Control Flow
- `if`/`else if`/`else`
- `switch`/`case`/`default`
- `for` loop — classic
- `for-in` loop — iterating collections
- `while` loop
- `do-while` loop
- `break`, `continue`, labeled loops
- `assert(condition, message)` — debug-mode assertions

#### 1.1.6 Functions
- Named parameters: `void greet({required String name, int age = 0})`
- Positional parameters: `void greet(String name, [int age = 0])`
- Arrow functions: `int square(int x) => x * x;`
- First-class functions: assigning functions to variables
- Higher-order functions: passing functions as arguments
- Anonymous functions / lambdas: `(x) => x * 2`
- Closures: function that captures surrounding scope
- `Function` type annotation
- `typedef` for named function types: `typedef Predicate<T> = bool Function(T);`
- Optional return types
- `void` vs returning `null`
- Recursive functions and tail recursion awareness

#### 1.1.7 Collections In Depth
- `List<T>`:
  - `add()`, `addAll()`, `insert()`, `insertAll()`
  - `remove()`, `removeAt()`, `removeWhere()`
  - `indexOf()`, `contains()`
  - `sort()`, `reversed`
  - `map()`, `where()`, `reduce()`, `fold()`, `every()`, `any()`
  - `expand()` (flatMap equivalent)
  - `take()`, `skip()`
  - `toList()`, `toSet()`
  - List literals with spread: `[...list1, ...list2]`
  - List with collection if: `[if (show) item]`
  - List with collection for: `[for (var i in items) buildItem(i)]`
  - Fixed-length lists: `List.filled(5, 0)`
  - Unmodifiable: `List.unmodifiable(list)`
- `Set<T>`:
  - `add()`, `remove()`, `contains()`
  - Set operations: `union()`, `intersection()`, `difference()`
  - LinkedHashSet (insertion order), SplayTreeSet (sorted)
- `Map<K, V>`:
  - `map['key']`, `map['key'] = value`
  - `putIfAbsent()`, `update()`, `updateAll()`
  - `forEach()`, `map()`, `where()`
  - `keys`, `values`, `entries` (MapEntry)
  - `containsKey()`, `containsValue()`
  - `remove()`
  - `LinkedHashMap` (insertion order), `SplayTreeMap` (sorted)
- `Iterable<T>`:
  - Lazy evaluation — elements computed on demand
  - `Iterable.generate()`
  - Custom Iterable with `Iterator`
  - `sync*` generators (see 1.4)

---

### 1.2 Dart Object-Oriented Programming

#### 1.2.1 Classes
- Defining a class: fields, constructors, methods
- Default constructor
- Named constructors: `ClassName.named(params)`
- Redirecting constructors: `ClassName() : this.named();`
- Factory constructors: `factory ClassName() => _instance;`
  - For singletons, caching, returning subclasses
- `const` constructors — compile-time constant instances
  - All fields must be `final`
  - Constructor must be `const`
- Initializer lists: `: field = value, assert(...)`
- `this` keyword — disambiguation and constructor shorthand
- Instance methods vs static methods
- Getters and setters
- `@override`, `@deprecated`, `@required` annotations
- `toString()`, `==` override, `hashCode` override
- `copyWith()` pattern — immutable updates
- Operator overloading: `+`, `-`, `==`, `[]`, `[]=`, `<`, `>`

#### 1.2.2 Inheritance
- `extends` — single inheritance
- `super()` constructor calls
- `@override` methods
- Calling `super.method()`
- Abstract classes — cannot be instantiated, define contracts
- `abstract` methods — no body, must be implemented
- The Liskov Substitution Principle (LSP) — why it matters in Dart
- Covariant return types
- `covariant` keyword for parameter types

#### 1.2.3 Interfaces (Implicit)
- Every class in Dart is an implicit interface
- `implements` — take the interface, write your own implementation
  - Must implement all methods and getters
  - No `super` access
- `implements` vs `extends` — key difference
- Implementing multiple interfaces: `class A implements B, C`
- Using interfaces for dependency inversion

#### 1.2.4 Mixins
- `mixin MyMixin { ... }` — reusable behavior chunks
- `with` keyword: `class A extends B with C, D`
- `on` constraint: `mixin M on SomeClass` — restrict which classes can use it
- Mixin linearization — order matters
- When to use mixin vs abstract class vs extension
- Practical patterns: `Logging mixin`, `Serializable mixin`
- `mixin class` (Dart 3) — can be used as both mixin and class

#### 1.2.5 Generics
- Generic classes: `class Box<T> { T value; }`
- Generic methods: `T first<T>(List<T> list) => list[0];`
- Bounded generics: `class SortedList<T extends Comparable<T>>`
- Generic constraints with `extends`
- Covariance and contravariance in Dart
- `List<dynamic>` vs `List<Object>` vs `List<Object?>`
- Reified generics — Dart keeps type info at runtime
- `Type` class and `runtimeType`
- `is` checks with generics
- Generic typedef: `typedef Mapper<T, R> = R Function(T);`

#### 1.2.6 Extension Methods
- Adding methods to existing classes: `extension on String { ... }`
- Named extensions: `extension StringUtils on String`
- Extensions on generic types: `extension on List<T>`
- Extension on nullable types: `extension on int?`
- Extension getters and setters
- Extension operators
- When extensions fail (dynamic dispatch doesn't use them)
- Extension types (Dart 3.3) — zero-cost wrapper types

#### 1.2.7 Enums
- Basic enum: `enum Status { active, inactive }`
- Enhanced enums (Dart 2.17+):
  - Fields, constructors, methods
  - Implementing interfaces
- `.values`, `.name`, `.index`
- `switch` exhaustiveness with enums (Dart 3)
- Serialization/deserialization patterns

---

### 1.3 Dart Functional Programming

#### 1.3.1 First-Class Functions
- Functions as values
- Storing functions in variables, lists, maps
- Passing functions as arguments
- Returning functions from functions

#### 1.3.2 Higher-Order Functions
- `map()` — transform each element
- `where()` — filter elements
- `reduce()` — combine to single value
- `fold()` — reduce with initial value
- `forEach()` — side effects
- `any()`, `every()` — boolean checks
- `expand()` — flatMap
- `sort()` with custom comparator
- Chaining: `list.where(...).map(...).toList()`

#### 1.3.3 Closures
- Lexical scoping
- Captured variables
- Closure pitfalls in loops
- Memoization with closures

#### 1.3.4 Immutability Patterns
- `const` for compile-time constants
- `final` for runtime constants
- Immutable value objects
- `freeze` pattern (manual vs freezed package)
- Deep immutability

#### 1.3.5 Function Composition
- Composing functions manually
- Partial application
- Currying in Dart
- Pipeline pattern

---

### 1.4 Dart Async Programming (Complete Mastery)

> This is critical. Flutter's entire I/O system, animations, streams, and reactive state all depend on this.

#### 1.4.1 Event Loop
- Dart is single-threaded — one thread, one isolate by default
- Event loop architecture:
  - Microtask queue (higher priority)
  - Event queue (I/O, timers, user events)
- `scheduleMicrotask()` — runs before next event
- `Future.microtask()` — same
- Why the event loop matters for UI: never block it

#### 1.4.2 Future
- `Future<T>` — a value that will be available later
- Creating futures:
  - `Future(() => computeSomething())`
  - `Future.value(42)` — already completed
  - `Future.delayed(Duration(...), () => value)`
  - `Future.error(Exception())` — already failed
- `Future.then()` — callback on success
- `Future.catchError()` — callback on error
- `Future.whenComplete()` — always runs
- `Future.timeout()` — fail after duration
- `Future.wait(List<Future>)` — run in parallel, wait for all
- `Future.any(List<Future>)` — first to complete wins
- `Future.forEach()` — sequential iteration
- Chaining futures
- `Completer<T>` — manually complete a future
  - `completer.future` — the Future
  - `completer.complete(value)` — resolve
  - `completer.completeError(e)` — reject

#### 1.4.3 async/await
- `async` marks a function as asynchronous
- `await` pauses execution until Future completes
- `async` always returns a `Future`
- `try`/`catch` with async/await
- `await` in loops — sequential vs parallel
  - Sequential: `for (var item in items) { await process(item); }`
  - Parallel: `await Future.wait(items.map(process))`
- `async*` and `await for` (see streams)

#### 1.4.4 Streams
- `Stream<T>` — a sequence of values over time
- Single-subscription streams — can only listen once (default)
- Broadcast streams — multiple listeners allowed
- Creating streams:
  - `Stream.value(x)` — single value
  - `Stream.fromIterable([1,2,3])` — from list
  - `Stream.periodic(Duration(...))` — timer-based
  - `Stream.fromFuture(future)` — wraps a Future
  - `async*` generator functions
- Listening: `stream.listen(onData, onError: ..., onDone: ...)`
- `StreamSubscription<T>`:
  - `cancel()`, `pause()`, `resume()`
  - `isPaused`
- Stream transformations:
  - `map()` — transform events
  - `where()` — filter events
  - `expand()` — one event to many
  - `take()`, `skip()` — limit events
  - `distinct()` — deduplicate consecutive
  - `debounce()` — wait for pause (rxdart)
  - `throttle()` — rate limit
  - `switchMap()` — cancel previous, use latest
  - `exhaustMap()` — ignore new until current completes
  - `mergeWith()` — combine multiple streams
  - `bufferTime()` — batch events
  - `timeout()` — error if no event within duration
- `await for` loop over a stream
- `StreamController<T>`:
  - `add(event)`, `addError(error)`, `close()`
  - `stream` getter
  - `sink` getter (StreamSink)
  - `isClosed`, `hasListener`
  - Broadcast controller: `StreamController.broadcast()`
  - `onListen`, `onCancel` callbacks
- `StreamTransformer<S, T>` — custom transformation logic
- `StreamSink<T>` — write-only view of a stream
- `StreamConsumer<T>` — reads from a stream
- `StreamIterator<T>` — manual iteration
- `Pipe` pattern: source → transformer → sink

#### 1.4.5 Isolates
- What is an isolate? — separate memory heap, no sharing
- Main isolate vs spawned isolates
- `Isolate.spawn(entrypoint, message)` — low-level API
- `SendPort` / `ReceivePort` — message passing
  - Only send: primitives, collections of primitives, SendPort, TransferableTypedData
  - Cannot send: arbitrary objects, Futures, Streams
- `compute()` function (Flutter) — high-level spawn
- `Isolate.run()` (Dart 2.19+) — simplest API
- Worker isolate pattern — reuse an isolate for many jobs
- `Isolate.exit()` — terminate with a final result
- `IsolateNameServer` — lookup isolates by name
- When to use isolates:
  - JSON parsing of large responses
  - Image processing
  - Cryptography
  - Heavy computation
- Platform channels still run on main isolate
- Background isolates (Flutter 3.7+) — access platform channels from isolates

#### 1.4.6 Generators
- `sync*` — synchronous generator, returns `Iterable`
  - Uses `yield` and `yield*`
  - Lazy — computes values on demand
- `async*` — asynchronous generator, returns `Stream`
  - Uses `yield` and `yield*`
  - Each `yield` emits an event on the stream
- Practical use: creating custom streams, lazy sequences

---

### 1.5 Dart Advanced

#### 1.5.1 Null Safety (Sound Null Safety)
- Non-nullable by default: `String` cannot be null
- Nullable types: `String?` can be null
- Null-aware operators: `?.`, `??`, `??=`, `!`
- `late` keyword — non-nullable, initialized later
- `late final` — lazy initialization, assigned once
- Flow analysis — Dart narrows types based on conditions
  - After `if (x != null)`, x is non-nullable in that scope
- Required named parameters vs optional
- Null safety in generics: `List<String>` vs `List<String?>`
- The `!` operator — null assertion (throws if null)
- Migration strategy for legacy code

#### 1.5.2 Type System Deep Dive
- Type hierarchy:
  - `Object` — base of all non-nullable types
  - `Object?` — base of all types
  - `Null` — type of null
  - `Never` — bottom type, subtype of everything
- Structural vs nominal typing
- `is` vs `as` — type test vs cast
- `whereType<T>()` — filter and cast in one
- Generic type relationships
- Covariance: `List<String>` is assignable to `List<Object>`? (no in Dart, but read-only covariance)
- `covariant` keyword
- Type aliases with `typedef`
- Type aliases (Dart 2.13): `typedef Json = Map<String, dynamic>;`

#### 1.5.3 Metaprogramming & Reflection
- `dart:mirrors` — runtime reflection (deprecated in Flutter)
- `dart:developer` — debugging tools
- Code generation:
  - `build_runner` — runs code generators
  - `source_gen` — library for writing generators
  - Annotation-driven generation
  - Writing a custom code generator (see Phase 12)
- `@pragma` annotations — compiler hints
- `@visibleForTesting` — engineering annotations
- `@immutable` — const-style class contracts
- Macros (Dart 3.x, experimental) — compile-time code generation

#### 1.5.4 Records (Dart 3)
- `(int, String)` — positional record
- `({int age, String name})` — named record
- Mixed: `(int, {String name})`
- Destructuring: `var (age, name) = person;`
- Pattern matching with records
- Records for returning multiple values (no more helper classes)
- Records are value types — equality is structural

#### 1.5.5 Patterns & Pattern Matching (Dart 3)
- Constant patterns: `case 42:`
- Variable patterns: `case var x:`
- Wildcard pattern: `case _:`
- List patterns: `case [first, ...rest]:`
- Map patterns: `case {'key': var value}:`
- Record patterns: `case (int x, int y):`
- Object patterns: `case Person(:var name, :var age):`
- Guard clauses: `case x when x > 0:`
- `switch` expression: `var y = switch(x) { ... };`
- `if-case` statement
- Exhaustiveness checking — compiler verifies all cases covered
- Sealed classes — define a closed type hierarchy

#### 1.5.6 Sealed Classes (Dart 3)
- `sealed class Shape {}` — all subclasses in same library
- Compiler enforces exhaustiveness in switch
- Use for discriminated unions / algebraic data types
- Pattern: `Result<T>` with `Success<T>` and `Failure`

---

### 1.6 Dart Expert — Internals

#### 1.6.1 Dart Compilation
- AOT (Ahead of Time) — production: compiled to native machine code
- JIT (Just in Time) — development: interpreted for hot reload
- Kernel IR (Intermediate Representation)
- Dart VM architecture
- Tree shaking — dead code elimination
- `dart compile exe` — standalone executables
- `dart compile js` — JavaScript (dart2js)
- Deferred loading — `import ... deferred as lib`

#### 1.6.2 Memory Model
- Heap structure in Dart VM
- Garbage collection — generational GC
  - Young generation (new space)
  - Old generation (old space)
  - Scavenger (minor GC) vs Mark-Sweep-Compact (major GC)
- Object lifecycle
- Weak references: `WeakReference<T>`, `Expando<T>`
- `Finalizer` — callback when object is GC'd
- `NativeFinalizer` — for native resources

#### 1.6.3 The dart:core Library (Deep)
- `Comparable<T>` — for sorting
- `Pattern` — for matching (RegExp, String)
- `RegExp` — regular expressions
- `Stopwatch` — high-resolution timing
- `DateTime` — date/time (immutable)
- `Duration` — time span
- `Uri` — URL parsing and building
- `BigInt` — arbitrary precision integers
- `Runes` — Unicode code points of a string
- `Symbol` — compile-time constant identifiers

#### 1.6.4 The dart:async Library (Deep)
- `Timer` — schedule one-shot or recurring callbacks
- `Zone` — execution context
  - `Zone.current`
  - `runGuarded()`, `runUnaryGuarded()`
  - `runBinary()`, `runBinaryGuarded()`
  - Forking zones: `Zone.fork(specification)`
  - Error handling in zones
  - Zone values (like context/local storage)
  - `Zone.root` — the default zone
  - Flutter uses zones for error catching
- `FutureOr<T>` — either a `T` or a `Future<T>`
- `StreamQueue` — pull-based stream consumption

#### 1.6.5 The dart:collection Library
- `LinkedList<E>` — doubly-linked list
- `Queue<E>` — efficient front/back operations
- `DoubleLinkedQueue`, `ListQueue`
- `HashMap<K, V>` — no ordering guarantee, fastest lookup
- `LinkedHashMap<K, V>` — insertion order
- `SplayTreeMap<K, V>` — self-balancing BST, sorted
- `HashSet<T>`, `LinkedHashSet<T>`, `SplayTreeSet<T>`
- `UnmodifiableListView`, `UnmodifiableMapView`, `UnmodifiableSetView`
- `MapBase`, `ListBase`, `SetBase`, `IterableMixin` — for custom collection implementations

#### 1.6.6 dart:ffi (Foreign Function Interface)
- Calling C/C++ code from Dart
- `ffi` package
- Native types: `Int32`, `Float`, `Pointer`, `Struct`, `Union`
- Loading native libraries: `DynamicLibrary.open()`
- Calling native functions
- Memory management in FFI
- Passing structs
- Callback functions from C to Dart
- Use cases: SQLite, OpenCV, game engines

---

## Phase 2 — Flutter Foundations

> Learn how to build Flutter apps. Every concept here connects to Phase 3 internals.

---

### 2.1 Setup & Tooling

#### 2.1.1 Environment Setup
- Flutter SDK installation
- `flutter doctor` — diagnose setup
- Android SDK, Android Studio
- Xcode (for iOS/macOS)
- Physical device setup (developer mode)
- Emulator / Simulator setup
- VS Code with Flutter + Dart extension
- IntelliJ / Android Studio Flutter plugin

#### 2.1.2 Flutter CLI
- `flutter create <name>` — new project
  - `--org com.example` — package name prefix
  - `--platforms` — target platforms
  - `--template app/plugin/package` — project type
- `flutter run` — run app
  - `-d <device_id>` — specific device
  - `--release`, `--profile`, `--debug` — build modes
  - `--dart-define=KEY=VALUE` — compile-time constants
- `flutter build apk`, `appbundle`, `ios`, `macos`, `web`, `linux`, `windows`
- `flutter test` — run tests
- `flutter analyze` — static analysis
- `flutter format` — format code
- `flutter pub get/upgrade/outdated`
- `flutter clean` — clean build artifacts
- `flutter devices` — list connected devices
- `flutter logs` — stream device logs
- `flutter screenshot`
- `flutter upgrade` — upgrade Flutter SDK
- `flutter channel` — stable/beta/master

#### 2.1.3 Project Structure
```
my_app/
├── android/          # Android native project
├── ios/              # iOS native project
├── lib/              # Dart source code
│   └── main.dart     # Entry point
├── test/             # Unit & widget tests
├── integration_test/ # Integration tests
├── assets/           # Images, fonts, JSON
├── pubspec.yaml      # Dependencies & assets
├── analysis_options.yaml  # Lint rules
└── .dart_tool/       # Build tool metadata
```

#### 2.1.4 pubspec.yaml Mastery
- `name`, `description`, `version`
- `environment: sdk: ">=3.0.0 <4.0.0"`
- `dependencies` vs `dev_dependencies`
- Version constraints: `^1.2.3`, `>=1.2.3 <2.0.0`, `any`
- `dependency_overrides`
- `flutter.assets` — registering assets
- `flutter.fonts` — custom fonts
- `flutter.generate: true` — enable codegen

---

### 2.2 Flutter App Entry Point

#### 2.2.1 main.dart
- `void main() { runApp(MyApp()); }`
- `WidgetsFlutterBinding.ensureInitialized()` — when to call it
- `runApp()` — inflates the widget tree
- `MaterialApp` vs `CupertinoApp` vs `WidgetsApp`
- `Directionality` — required by lowest-level widgets

#### 2.2.2 MaterialApp Configuration
- `theme`, `darkTheme`, `themeMode`
- `home` — default route
- `routes` — named route table
- `onGenerateRoute` — dynamic routing
- `navigatorKey` — global navigator access
- `scaffoldMessengerKey` — global SnackBar access
- `locale`, `localizationsDelegates`, `supportedLocales`
- `debugShowCheckedModeBanner`
- `builder` — wrap every route

---

### 2.3 Widget Fundamentals

#### 2.3.1 StatelessWidget
- `build(BuildContext context)` — return widget tree
- Immutable — no mutable state
- Rebuilt when parent rebuilds
- Performance: cheap to create, Flutter optimizes rebuilds
- When to use: pure display, depends only on external data

#### 2.3.2 StatefulWidget
- Split into two classes: `StatefulWidget` + `State<T>`
- `createState()` — called once
- State lifecycle:
  - `initState()` — called once on creation
  - `didChangeDependencies()` — when InheritedWidget dependency changes
  - `build()` — called on every rebuild
  - `didUpdateWidget(oldWidget)` — parent provides new widget
  - `setState(() {...})` — trigger rebuild
  - `deactivate()` — removed from tree (temporarily)
  - `dispose()` — permanent removal, cleanup here
- `mounted` property — check before calling setState after async
- Widget vs State — understand why they're separate

#### 2.3.3 Common Widgets (Master Every One)
**Layout:**
- `Container` — box model: padding, margin, color, decoration, width/height
- `SizedBox` — fixed size, spacer
- `Padding` — adds padding
- `Center` — centers child
- `Align` — positions child using Alignment
- `FractionallySizedBox` — percentage of parent
- `AspectRatio` — fixed aspect ratio
- `FittedBox` — scale/position child to fit
- `ConstrainedBox` — add constraints
- `IntrinsicHeight`, `IntrinsicWidth` — size to child (expensive)
- `Baseline` — align to text baseline
- `OverflowBox` — allow child to overflow
- `UnconstrainedBox` — remove constraints

**Flex:**
- `Row` — horizontal flex
- `Column` — vertical flex
- `Flex` — direction as parameter
- `Expanded` — take remaining space
- `Flexible` — take portion of space
- `Spacer` — weighted empty space
- `MainAxisAlignment`, `CrossAxisAlignment`, `MainAxisSize`

**Stack:**
- `Stack` — overlay children
- `Positioned` — absolute position in Stack
- `Positioned.fill` — fill the stack
- `IndexedStack` — show one child at a time (all mounted)

**Scrolling:**
- `SingleChildScrollView` — simple scrollable
- `ListView` — vertical scrollable list
  - `ListView.builder` — lazy
  - `ListView.separated` — with separators
  - `ListView.custom` — CustomChildDelegate
- `GridView` — grid layout
  - `GridView.count`, `GridView.extent`, `GridView.builder`
  - `SliverGridDelegate`
- `PageView` — swipeable pages
- `CustomScrollView` — compose slivers
- `ScrollController` — programmatic scroll control

**Text:**
- `Text` — basic text
- `RichText` — mixed styles
- `TextSpan`, `WidgetSpan`
- `SelectableText` — text that can be selected
- `DefaultTextStyle` — inherited text style

**Images:**
- `Image.asset`, `Image.network`, `Image.file`, `Image.memory`
- `FadeInImage` — loading placeholder
- `CachedNetworkImage` (package) — cached images
- `ImageProvider`, `AssetImage`, `NetworkImage`

**Input:**
- `TextField` — text input
- `TextEditingController` — programmatic control
- `FocusNode` — focus management
- `Form`, `FormField`, `TextFormField`, `GlobalKey<FormState>`
- `Checkbox`, `Radio`, `Switch`, `Slider`, `DropdownButton`
- `GestureDetector` — all gestures
- `InkWell` — ripple effect
- `IconButton`, `ElevatedButton`, `TextButton`, `OutlinedButton`

**Material:**
- `Scaffold` — app skeleton
- `AppBar` — top navigation
- `BottomNavigationBar` / `NavigationBar`
- `Drawer` / `NavigationDrawer`
- `BottomSheet` / `showBottomSheet()` / `showModalBottomSheet()`
- `Dialog` / `showDialog()` / `AlertDialog` / `SimpleDialog`
- `SnackBar` / `ScaffoldMessenger.of(context).showSnackBar()`
- `Tooltip`
- `Chip`, `FilterChip`, `ChoiceChip`, `ActionChip`
- `Card`
- `ListTile` / `CheckboxListTile` / `SwitchListTile`
- `Divider`, `VerticalDivider`
- `CircularProgressIndicator`, `LinearProgressIndicator`
- `TabBar`, `TabBarView`, `DefaultTabController`
- `ExpansionPanel`, `ExpansionTile`

#### 2.3.4 BuildContext
- Context is a handle to a widget's location in the tree
- `Theme.of(context)` — finds nearest Theme ancestor
- `MediaQuery.of(context)` — finds nearest MediaQuery
- `Navigator.of(context)` — finds nearest Navigator
- `Scaffold.of(context)` — finds nearest Scaffold
- Context scoping — why calling `.of()` above the widget fails
- `context.size` — size of the widget (after layout)
- `context.findRenderObject()` — access the RenderObject

---

### 2.4 Layout System (Deep)

#### 2.4.1 Constraints Model
- Flutter layout rule: **"Constraints go down, sizes go up, parent sets position"**
- `BoxConstraints`: `minWidth`, `maxWidth`, `minHeight`, `maxHeight`
- Tight constraints: `minWidth == maxWidth`
- Loose constraints: `minWidth == 0`
- Unbounded constraints: `maxWidth == double.infinity`
- Constraint exceptions: when `RenderBox` gets infinite constraints

#### 2.4.2 Layout Algorithm
1. Parent passes constraints to child
2. Child determines its own size (within constraints)
3. Child reports its size to parent
4. Parent positions child
- Two-pass layout: dry layout (no side effects) for size, then actual layout

#### 2.4.3 Custom Layout
- `CustomMultiChildLayout` + `MultiChildLayoutDelegate`
- `Flow` widget for custom positioning
- `RenderBox.performLayout()` — how to position children manually

#### 2.4.4 Responsive Layout
- `MediaQuery` — screen size, orientation, devicePixelRatio
- `LayoutBuilder` — build based on available constraints
- `OrientationBuilder`
- Adaptive layout patterns
- Breakpoints for phone/tablet/desktop

---

### 2.5 Navigation & Routing

#### 2.5.1 Navigator 1.0 (Imperative)
- `Navigator.push()`, `Navigator.pop()`
- `MaterialPageRoute`, `CupertinoPageRoute`
- `Navigator.pushNamed()`, `Navigator.popAndPushNamed()`
- `Navigator.pushReplacement()`, `Navigator.pushAndRemoveUntil()`
- Passing data to routes (constructor arguments)
- Returning data from routes (`await Navigator.push()`)
- `Navigator.maybePop()` — check if can pop
- `WillPopScope` — intercept back button

#### 2.5.2 Navigator 2.0 (Declarative)
- `Router`, `RouterDelegate`, `RouteInformationParser`
- `RouteInformationProvider`
- Page-based navigation: `MaterialPage`, `CupertinoPage`
- Building a custom `RouterDelegate`
- Deep linking support with Navigator 2.0

#### 2.5.3 GoRouter (Recommended)
- `GoRouter` configuration
- `GoRoute` — define routes
- `ShellRoute` — nested navigation with persistent bottom nav
- `go()` vs `push()` vs `replace()` vs `pushReplacement()`
- Path parameters: `/user/:id`
- Query parameters: `/search?q=flutter`
- Deep linking: app links (Android), universal links (iOS)
- Route guards: `redirect`
- Error routes: `errorBuilder`
- `GoRouterState` — current route info
- `StatefulShellRoute` — bottom nav with state preservation

---

### 2.6 Theming

#### 2.6.1 ThemeData
- `ColorScheme` — Material 3 color system
- `ThemeData.from(colorScheme: ...)` — Material 3
- Typography: `TextTheme`, individual `TextStyle`
- Component themes: `AppBarTheme`, `ButtonTheme`, `CardTheme`, etc.
- `ThemeExtension<T>` — custom theme values
- `Theme.of(context)` — access theme

#### 2.6.2 Dark Mode
- `ThemeMode.system`, `.light`, `.dark`
- `darkTheme` in `MaterialApp`
- `MediaQuery.platformBrightnessOf(context)`

#### 2.6.3 Material 3
- Dynamic color
- Color roles: primary, secondary, tertiary, error, surface, background
- Tonal palettes
- `ColorScheme.fromSeed()`

---

### 2.7 Networking

#### 2.7.1 HTTP Basics
- `http` package — basic requests
- `dio` package — interceptors, retry, progress
- REST API consumption
- JSON parsing:
  - `dart:convert` — `jsonDecode()`, `jsonEncode()`
  - Manual `fromJson()`/`toJson()`
  - Code generation: `json_serializable`, `freezed`
- Error handling: HTTP status codes, network exceptions
- `Interceptors` in Dio — add auth headers, logging, retry

#### 2.7.2 WebSockets
- `WebSocket` class (`dart:io`)
- `web_socket_channel` package
- Establishing connections
- Listening to events (Stream-based)
- Sending messages
- Reconnection strategies
- Ping/pong

#### 2.7.3 GraphQL
- `graphql_flutter` package
- Queries and mutations
- Subscriptions over WebSocket

---

### 2.8 Local Storage

- `SharedPreferences` — key-value, primitives only
- `flutter_secure_storage` — encrypted key-value
- `sqflite` — SQLite for Flutter
- `drift` (moor) — type-safe SQLite ORM
- `hive` — NoSQL box-based, very fast
- `isar` — full-featured NoSQL, indexed queries
- File system: `path_provider`, `dart:io`
- Offline-first architecture patterns

---

## Phase 3 — Flutter Internals

> This is where developers become engineers. You must be able to explain Flutter's rendering pipeline without a diagram.

---

### 3.1 The Three Trees

Flutter maintains three synchronized trees:

#### 3.1.1 Widget Tree
- Immutable blueprints
- Created and thrown away cheaply
- Describe what to render, not how
- `StatelessWidget.build()` creates new widget objects on every call
- Widget equality: Flutter uses `==` to check if widget changed
- `Key` role: identify stable elements across rebuilds
- Widget is a configuration, not an actual UI element

#### 3.1.2 Element Tree
- Mutable, long-lived
- One element per widget in the tree
- `Element` types:
  - `ComponentElement` — for widgets that delegate to another widget (StatelessElement, StatefulElement)
  - `RenderObjectElement` — for widgets that own a RenderObject
- Element lifecycle:
  - `mount()` — element enters tree
  - `update(newWidget)` — widget config changed
  - `deactivate()` — removed but might come back
  - `unmount()` — permanent removal
- `createElement()` — Widget creates its own Element type
- Element holds reference to both Widget and RenderObject
- Element is what BuildContext actually is
- `StatefulElement` holds the `State` object

#### 3.1.3 RenderObject Tree
- Actually does layout and painting
- `RenderObject` subclasses:
  - `RenderBox` — 2D box model
  - `RenderSliver` — for scrollable content
  - `RenderView` — root of render tree
- Methods:
  - `performLayout()` — compute size, position children
  - `paint(PaintingContext, Offset)` — draw on canvas
  - `hitTest(HitTestResult, {Offset position})` — handle touch
- `markNeedsLayout()` — schedule layout pass
- `markNeedsPaint()` — schedule paint pass (cheaper than layout)
- `markNeedsSemantics()` — schedule semantics update
- `RenderObject` vs `RenderBox` — RenderBox adds 2D constraints

#### 3.1.4 How the Three Trees Sync
1. Flutter calls `Widget.build()` to get new widget tree
2. For each new widget, Flutter finds corresponding element
3. If element exists and widget type matches: call `element.update(newWidget)`
4. If no element: `element = widget.createElement(); element.mount()`
5. If widget type changed: unmount old, mount new
6. Element tells its RenderObject to update

---

### 3.2 The Rendering Pipeline

Flutter's frame pipeline runs every 16ms (60fps) or 8ms (120fps):

#### 3.2.1 Phases in Order
1. **Animate** — `Ticker` → `AnimationController` → `setState()`
2. **Build** — `Element.rebuild()` → `Widget.build()` for dirty elements
3. **Layout** — RenderObject `performLayout()` — top-down constraints
4. **Compositing Bits** — update `needsCompositing` flags
5. **Paint** — RenderObject `paint()` — bottom-up
6. **Semantics** — accessibility tree update
7. **Composite** — `Layer` tree → Skia/Impeller → GPU

#### 3.2.2 Dirty Marking
- `setState()` calls `element.markNeedsBuild()`
- Scheduled on `WidgetsBinding.scheduleBuildFor()`
- All dirty elements rebuilt in one pass (efficient)
- `BuildOwner` — manages the set of dirty elements

#### 3.2.3 The Layer Tree
- Paint creates a `Layer` tree (separate from widget/render trees)
- `ContainerLayer`, `OffsetLayer`, `ClipRectLayer`, `OpacityLayer`, etc.
- `RepaintBoundary` creates an `OffsetLayer` — isolated repaint island
- Layer tree is sent to the Raster thread
- Raster thread converts to GPU commands (Skia or Impeller)

#### 3.2.4 Impeller (New Renderer)
- Flutter's new rendering engine replacing Skia
- Pre-compiles shaders at build time — eliminates shader jank
- Multi-threaded rendering
- Metal (iOS), Vulkan (Android), OpenGL ES (fallback)

---

### 3.3 The Binding System

#### 3.3.1 What is a Binding?
- Bindings connect Flutter to the platform
- `WidgetsFlutterBinding.ensureInitialized()` initializes all bindings
- Each binding is a mixin on `BindingBase`

#### 3.3.2 The Bindings
- `WidgetsBinding` — widget lifecycle, app lifecycle, SchedulerBinding bridge
- `SchedulerBinding` — frame scheduling, timers
- `RendererBinding` — render tree owner, pipeline owner
- `PaintingBinding` — image cache, shader warmup
- `ServicesBinding` — platform channels, keyboard
- `GesturesBinding` — gesture recognition
- `SemanticsBinding` — accessibility
- `TestWidgetsFlutterBinding` — for widget tests

#### 3.3.3 SchedulerBinding
- `scheduleFrame()` — request a frame from the OS
- `addPersistentFrameCallback()` — runs every frame
- `addPostFrameCallback()` — runs once after current frame
- `scheduleTask()` — schedule work with priority
- `currentFrameTimeStamp` — when current frame started

---

### 3.4 Keys Deep Dive

#### 3.4.1 Why Keys Exist
- Flutter identifies elements by position + type by default
- When items move (reorder), Flutter might match wrong element to wrong widget
- Keys provide stable identity

#### 3.4.2 Key Types
- `ValueKey<T>` — identity by value: `ValueKey('user_42')`
- `ObjectKey` — identity by object reference
- `UniqueKey()` — always different, creates new element every time
- `PageStorageKey` — stores scroll position in storage
- `GlobalKey<T>` — cross-tree access to State or RenderObject
  - `GlobalKey<FormState>` — `.currentState!.validate()`
  - `GlobalKey<NavigatorState>` — navigate without context
  - Heavy — avoid unless necessary

#### 3.4.3 Local vs Global Keys
- Local keys (`ValueKey`, `ObjectKey`, `UniqueKey`) — only compared within same parent
- Global keys — unique across entire app, can move widget anywhere
- `GlobalObjectKey` — identity by object reference, globally

---

### 3.5 InheritedWidget Deep Dive

#### 3.5.1 How InheritedWidget Works
- `InheritedWidget` stores data that descendants can access
- `BuildContext.dependOnInheritedWidgetOfExactType<T>()` — subscribe
- `BuildContext.getInheritedWidgetOfExactType<T>()` — read without subscribing
- When InheritedWidget notifies, subscribed elements mark themselves dirty
- `updateShouldNotify(old)` — return true to trigger rebuild of dependents

#### 3.5.2 Building Custom InheritedWidget
```dart
class MyData extends InheritedWidget {
  final int count;
  const MyData({required this.count, required super.child});
  
  static MyData of(BuildContext context) =>
    context.dependOnInheritedWidgetOfExactType<MyData>()!;
  
  @override
  bool updateShouldNotify(MyData old) => count != old.count;
}
```

#### 3.5.3 InheritedNotifier
- Combines `InheritedWidget` with `Listenable` (ChangeNotifier)
- Rebuilds dependents when the `Listenable` notifies

#### 3.5.4 InheritedModel
- More granular than InheritedWidget
- Dependents only rebuild if their specific aspect changed
- `InheritedModel.inheritFrom(context, aspect: 'color')`

---

## Phase 4 — State Management

> Go from "using" state management to "understanding and building" it.

---

### 4.1 What is State?

- **Ephemeral state** — belongs to one widget: form input, animation progress
  - Use `setState()`
- **App state** — shared across widgets: user session, cart, theme
  - Use a state management solution
- **Rule:** choose the simplest solution that solves the problem

---

### 4.2 setState — The Foundation

- `setState(() { myVar = newValue; })`
- Only rebuilds the widget that called `setState()`
- `BuildOwner.scheduleBuildFor(element)` is the actual mechanism
- `setState()` in `dispose()` throws — always check `mounted`
- Batched: multiple setState calls in same frame are merged
- Limitations: doesn't share state across widget tree

---

### 4.3 InheritedWidget (Manual State Management)

- See Phase 3.5 — InheritedWidget is how all state management works underneath
- `ChangeNotifier` + `InheritedNotifier` = poor man's Provider

---

### 4.4 Provider

- Wraps InheritedWidget with a cleaner API
- `ChangeNotifierProvider`, `Provider`, `FutureProvider`, `StreamProvider`
- `Provider.of<T>(context)` — read + subscribe
- `context.watch<T>()` — subscribe (rebuild on change)
- `context.read<T>()` — read once (no subscribe)
- `context.select<T, R>((T t) => t.property)` — granular subscription
- `MultiProvider` — multiple providers
- `ProxyProvider` — one provider depends on another
- `Consumer<T>` / `Consumer2<T, R>` — explicit subscription
- `Selector<T, R>` — granular Consumer
- Provider under the hood: `InheritedProvider<T>` → `InheritedWidget`

---

### 4.5 Riverpod (Advanced)

- No `BuildContext` needed for providers
- Compile-time safe — no `ProviderNotFoundException`
- Providers:
  - `Provider<T>` — synchronous, immutable value
  - `StateProvider<T>` — simple mutable value
  - `NotifierProvider<N, T>` — complex logic in Notifier class
  - `AsyncNotifierProvider<N, T>` — async data
  - `FutureProvider<T>` — wraps a Future
  - `StreamProvider<T>` — wraps a Stream
  - `StateNotifierProvider<SN, T>` — (v1 API, use NotifierProvider in v2)
- `ref.watch(provider)` — subscribe in widget/provider
- `ref.read(provider)` — one-time read
- `ref.listen(provider, callback)` — side effects
- `ref.invalidate(provider)` — reset provider
- Provider families: `provider.family<T, Param>`
- `autoDispose` — dispose when no listeners
- Provider overrides for testing
- Code generation with `@riverpod` annotation
- Combining providers: watch another provider inside a provider

---

### 4.6 BLoC / Cubit (Production Grade)

#### 4.6.1 Cubit
- `Cubit<State>` — simple event-less state machine
- `emit(newState)` — emit new state
- `state` getter — current state
- `stream` getter — state as stream
- `close()` — dispose, called in `dispose()`
- `onChange(change)` — hook for every state change
- `onError(error, stackTrace)` — hook for errors

#### 4.6.2 BLoC
- `Bloc<Event, State>` extends `Cubit`
- Events: classes representing user actions / external triggers
- `on<MyEvent>((event, emit) { ... })` — event handler registration
- Concurrent vs sequential event handling:
  - Default: concurrent (multiple handlers run simultaneously)
  - `transformer:` parameter on `on<E>()`:
    - `sequential()` — queue events
    - `droppable()` — drop if busy
    - `restartable()` — cancel previous, start new
- `EventTransformer` — custom stream transformer for events
- `blocTest()` — test BLoCs without full app

#### 4.6.3 BLoC Ecosystem
- `flutter_bloc` package
- `BlocProvider` — provide a BLoC
- `BlocBuilder<B, S>` — rebuild on state change
  - `buildWhen:` — granular rebuild control
- `BlocListener<B, S>` — side effects (navigation, dialogs)
  - `listenWhen:` — granular listen control
- `BlocConsumer<B, S>` — Builder + Listener
- `MultiBlocProvider`, `MultiBlocListener`
- `RepositoryProvider` — provide non-BLoC dependencies
- `HydratedBloc` — persist and restore state
- `ReplayBloc` / `ReplayCubit` — undo/redo

#### 4.6.4 BLoC Best Practices
- One BLoC per feature, not per screen
- BLoCs should not depend on other BLoCs directly (use events)
- States should be immutable
- Use sealed classes for states: Loading, Success, Error
- Use `freezed` for state classes

---

### 4.7 Redux (Unidirectional Data Flow)

- `flutter_redux` package
- Store — single source of truth
- Action — describes what happened
- Reducer — pure function: `(State, Action) => State`
- Middleware — side effects (async operations)
- `StoreProvider` — provide store
- `StoreConnector<S, VM>` — connect widget to store
- `StoreBuilder` — rebuild on every state change
- Redux DevTools for time-travel debugging
- When to use: very large teams, strict unidirectionality needed

---

### 4.8 MobX

- Observable state with automatic tracking
- `@observable`, `@computed`, `@action` annotations
- `Observer` widget — auto-subscribes to observables used in build
- Reactions: `autorun`, `reaction`, `when`
- Code generation: `build_runner`
- Fine-grained reactivity — only rebuilds what uses the changed observable

---

### 4.9 GetX (Know the Trade-offs)

- `GetxController`, `Obx()`, `Get.to()`, `Get.find()`
- Combines state management + DI + navigation
- No BuildContext for navigation
- Criticisms: magic, tight coupling, hard to test
- When to avoid: large teams, testability is priority

---

### 4.10 Build Your Own State Manager

> **This is the engineer goal.** If you can build this, you understand all of the above.

#### 4.10.1 Minimal ChangeNotifier State Manager
```
Step 1: ChangeNotifier + InheritedNotifier
Step 2: Generic Provider widget
Step 3: context.watch() / context.read() extensions
Step 4: Multi-provider support
Step 5: Selector (granular subscriptions)
```

#### 4.10.2 Signal-Based State Manager (Modern Approach)
- Reactive cells / signals: `Signal<T>`
- `Computed<T>` — derived signal
- Auto-tracking: which widgets read which signals
- Efficient: only widgets that read a signal rebuild when it changes
- Implement:
  - `Signal<T>` class with `_listeners`
  - `Computed<T>` — lazy evaluation, dependency tracking
  - `Effect` — run side effects on signal change
  - `SignalBuilder` widget — subscribes automatically

#### 4.10.3 Stream-Based State Manager
- Pure Dart streams as state
- No dependencies
- `StateStream<T>` — broadcast stream + current value
- `StreamBuilder` integration
- Implement:
  - `StateStream<T>` with `StreamController.broadcast()`
  - `StateProvider` InheritedWidget
  - Auto-dispose on widget removal

#### 4.10.4 What to Read
- Flutter source: `ChangeNotifier`, `ValueNotifier`, `InheritedWidget`
- Provider source code on pub.dev
- Riverpod source code (advanced)

---

## Phase 5 — Architecture Patterns

---

### 5.1 Why Architecture Matters
- Maintainability — easy to change later
- Testability — code that can be tested in isolation
- Scalability — multiple developers, many features
- Separation of concerns — each class has one job

---

### 5.2 MVC (Model-View-Controller)
- Model: data and business logic
- View: Flutter widgets
- Controller: handles input, updates model
- Problem: controller grows large (Massive View Controller)

---

### 5.3 MVP (Model-View-Presenter)
- Presenter has no Flutter dependency — pure Dart
- View is passive — just displays what presenter says
- Presenter calls view interface methods
- More testable than MVC

---

### 5.4 MVVM (Model-View-ViewModel)
- ViewModel: holds state, exposes streams/notifiers
- View binds to ViewModel
- No direct dependency: View → ViewModel → Model
- Natural fit with Flutter + BLoC/Riverpod

---

### 5.5 Clean Architecture

#### 5.5.1 Layers
```
Presentation Layer
  └─ Widgets, Pages, BLoC/Cubit/Notifiers
     (depends on Domain only)

Domain Layer
  ├─ Entities — pure business objects
  ├─ Use Cases — one use case per operation
  └─ Repository Interfaces — abstract contracts
     (no Flutter dependencies, pure Dart)

Data Layer
  ├─ Repository Implementations
  ├─ Data Sources (Remote API, Local DB)
  └─ Data Models (JSON serialization)
     (implements Domain interfaces)
```

#### 5.5.2 Dependency Rule
- Inner layers don't know about outer layers
- `Domain` has zero dependencies on Flutter or packages
- `Data` depends on `Domain` (implements interfaces)
- `Presentation` depends on `Domain` (uses use cases)

#### 5.5.3 Use Cases
- One class, one `call()` method
- `class GetUserUseCase { Future<User> call(String id) {...} }`
- Testable in isolation
- Composes repository calls with business logic

#### 5.5.4 Repository Pattern
- Interface in Domain: `abstract class UserRepository { ... }`
- Implementation in Data: `class UserRepositoryImpl implements UserRepository`
- Swap implementations (remote → cached → mock) without touching Domain/Presentation

#### 5.5.5 Dependency Injection
- `get_it` — service locator
- `injectable` — code generation for get_it
- `@injectable`, `@lazySingleton`, `@singleton`, `@factoryMethod`
- Module setup: `@module abstract class AppModule { ... }`
- Environment-specific injection: `@dev`, `@prod`

---

### 5.6 Feature-Driven Development

#### 5.6.1 Folder Structure
```
lib/
├── core/
│   ├── error/
│   ├── network/
│   ├── theme/
│   └── utils/
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   ├── models/
│   │   │   └── repositories/
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   ├── repositories/
│   │   │   └── usecases/
│   │   └── presentation/
│   │       ├── bloc/
│   │       ├── pages/
│   │       └── widgets/
│   └── home/
│       └── ...
└── injection_container.dart
```

---

### 5.7 Domain-Driven Design (DDD)

- Ubiquitous language — domain experts and developers use same terms
- Bounded contexts — separate models for different domains
- Aggregates — cluster of domain objects treated as one unit
- Value objects — immutable, identity by value
- Entities — identity by ID, mutable state
- Domain events — things that happened in the domain
- Application layer — orchestrates domain objects, no business logic
- Infrastructure layer — database, API, file system

---

## Phase 6 — Advanced UI & Custom Rendering

---

### 6.1 CustomPainter

#### 6.1.1 Basics
- `CustomPainter` — override `paint(Canvas, Size)` and `shouldRepaint()`
- `CustomPaint` widget — wraps a CustomPainter
- `Canvas` API:
  - `drawLine()`, `drawRect()`, `drawRRect()`, `drawCircle()`, `drawOval()`
  - `drawPath()` — draw complex shapes
  - `drawImage()`, `drawImageRect()`, `drawImageNine()`
  - `drawText()` — via `TextPainter`
  - `drawPicture()` — pre-recorded drawing commands
  - `drawPoints()`, `drawRawPoints()`
  - `drawVertices()` — mesh drawing
  - `drawAtlas()` — efficient sprite drawing
- `Paint` object:
  - `color`, `strokeWidth`, `strokeCap`, `strokeJoin`
  - `style`: `fill` vs `stroke`
  - `isAntiAlias`
  - `shader` — gradient or image shader
  - `blendMode`
  - `maskFilter` — blur
  - `filterQuality`

#### 6.1.2 Path
- `Path` — complex shapes
- `moveTo()`, `lineTo()`, `cubicTo()`, `quadraticBezierTo()`, `arcTo()`, `conicTo()`
- `close()` — close the path
- `addOval()`, `addRect()`, `addRRect()`, `addArc()`
- `Path.combine()` — union, intersection, difference, xor
- `PathMetrics` — measure path length, extract tangent

#### 6.1.3 Clipping
- `canvas.clipRect()`, `canvas.clipRRect()`, `canvas.clipPath()`
- Save/restore stack: `canvas.save()`, `canvas.restore()`
- `canvas.saveLayer()` — isolated drawing layer (for compositing)

#### 6.1.4 Transforms
- `canvas.translate()`, `canvas.rotate()`, `canvas.scale()`, `canvas.skew()`
- `canvas.transform(Matrix4)` — general transform

#### 6.1.5 Advanced CustomPainter
- `TextPainter` — draw text on canvas
- `shouldRepaint(old)` — optimization: return false if nothing changed
- `shouldRebuildSemantics(old)` — accessibility
- `hitTest(Offset)` — custom touch area
- Repaint child: `painter` vs `foregroundPainter`
- Using `RepaintBoundary` to isolate expensive painters
- Recording with `PictureRecorder` — cache complex drawings

---

### 6.2 CustomMultiChildLayout

- `CustomMultiChildLayout` + `MultiChildLayoutDelegate`
- `layoutChild(id, constraints)` — measure child
- `positionChild(id, offset)` — place child
- `getSize(constraints)` — report own size
- Use case: complex layouts that flex/row can't express

---

### 6.3 Writing a Custom RenderObject

> This is what library authors do. Every Flutter widget is backed by a RenderObject.

#### 6.3.1 RenderBox (2D Layout)
- Extend `RenderBox`
- Override `performLayout()`:
  - Set `size = constraints.constrain(Size(w, h))`
  - For each child: `child.layout(childConstraints, parentUsesSize: true)`
  - Position child: `(child.parentData as BoxParentData).offset = Offset(x, y)`
- Override `paint(PaintingContext, Offset)`:
  - Call `context.paintChild(child, offset + childOffset)`
- Override `hitTestChildren(result, position)` — input handling
- `parentData` — data stored by parent on each child
  - Create with `setupParentData(child)` → `child.parentData = BoxParentData()`
- `RenderProxyBox` — delegates everything to child
- `RenderShiftedBox` — shifts child by some offset

#### 6.3.2 ParentData
- `BoxParentData` — stores offset
- `ContainerBoxParentData<ChildType>` — linked list of children
- Custom ParentData for your layout algorithm

#### 6.3.3 Creating a Full Custom Widget (Widget → Element → RenderObject)
```
1. Create RenderObject: class MyRender extends RenderBox
2. Create Widget: class MyWidget extends LeafRenderObjectWidget/SingleChildRenderObjectWidget/MultiChildRenderObjectWidget
3. Widget.createRenderObject() → return MyRender(...)
4. Widget.updateRenderObject() → update properties on existing render
5. Element is created automatically by the widget superclass
```

---

### 6.4 Slivers

#### 6.4.1 Sliver Protocol
- `SliverConstraints` — includes `scrollOffset`, `crossAxisExtent`, `viewportMainAxisExtent`
- `SliverGeometry` — describes how much the sliver paints and scrolls
- `paintExtent` — how much to paint
- `scrollExtent` — how much total scroll space
- `hitTestExtent` — touch area
- `RenderSliver` — base class for all slivers
- `RenderSliverToBoxAdapter` — wraps RenderBox in sliver protocol

#### 6.4.2 Built-in Slivers
- `SliverAppBar` — collapsing app bar
- `SliverList` — lazy list
- `SliverGrid` — lazy grid
- `SliverFixedExtentList` — optimized for fixed item height
- `SliverPrototypeExtentList` — use first item as prototype
- `SliverFillViewport` — each item fills the viewport
- `SliverFillRemaining` — fill remaining space
- `SliverPadding` — padding around a sliver
- `SliverToBoxAdapter` — put a single box widget in a CustomScrollView
- `SliverPersistentHeader` — sticky headers
- `SliverOverlapAbsorber`/`SliverOverlapInjector` — nested scroll views

#### 6.4.3 Custom Slivers
- `RenderSliverSingleBoxAdapter` — one child
- `RenderSliverList` internals
- Building a `SliverWaterfallFlow` from scratch

---

### 6.5 Fragment Shaders

- GLSL shaders in Flutter (Flutter 3.7+)
- `FragmentShader` — run on GPU
- `.frag` file → `FragmentProgram.fromAsset()`
- Setting uniforms: `shader.setFloat()`, `shader.setImageSampler()`
- Using shader in `Paint.shader`
- Use cases: blur, color effects, noise, gradients
- Shader toy animations

---

### 6.6 Accessibility (a11y)

- `Semantics` widget — add semantic information
- `MergeSemantics`, `ExcludeSemantics`, `BlockSemantics`
- `SemanticsProperties`: label, hint, value, button, header, image
- `onTap`, `onLongPress` semantics actions
- Screen reader testing: TalkBack (Android), VoiceOver (iOS)
- `MediaQuery.boldTextOf(context)` — user prefers bold text
- `MediaQuery.disableAnimationsOf(context)` — reduce motion
- `MediaQuery.accessibleNavigationOf(context)` — assistive tech active
- Color contrast — WCAG AA (4.5:1) / AAA (7:1)
- Focus management: `FocusNode`, `FocusTrap`, `Focus`

---

## Phase 7 — Animations

---

### 7.1 Animation Concepts

- `AnimationController` — drives animation, produces values 0.0 to 1.0
  - `vsync: this` — requires `TickerProviderStateMixin`
  - `duration`, `reverseDuration`
  - `forward()`, `reverse()`, `repeat()`, `reset()`
  - `value` getter, `status` getter
  - `addListener()`, `addStatusListener()`
- `Animation<T>` — abstract, produces typed values
- `Tween<T>` — maps 0.0-1.0 to a range of values
  - `Tween(begin: 0.0, end: 1.0).animate(controller)`
  - `ColorTween`, `SizeTween`, `RectTween`, `AlignmentTween`, `BorderRadiusTween`
- `CurvedAnimation` — applies easing
  - `Curves.easeIn`, `.easeOut`, `.easeInOut`, `.bounceOut`, `.elasticIn`
  - Custom curve: `extends Curve, override transformInternal()`
- `AnimationStatus`: `dismissed`, `forward`, `reverse`, `completed`

---

### 7.2 Implicit Animations

- `AnimatedContainer` — animate any Container property
- `AnimatedOpacity`, `AnimatedAlign`, `AnimatedPadding`, `AnimatedPositioned`
- `AnimatedDefaultTextStyle`, `AnimatedPhysicalModel`
- `AnimatedSwitcher` — animate between two widgets
  - `transitionBuilder` — custom transition
  - Key trick for forcing animation when same widget type
- `AnimatedCrossFade` — fade between two fixed widgets
- `TweenAnimationBuilder<T>` — general tween, no controller needed
- `AnimatedSize` — animate size changes of child
- How implicit animations work:
  - `ImplicitlyAnimatedWidget` base class
  - `_ImplicitlyAnimatedWidgetState` manages AnimationController internally
  - `lerp()` method on types

---

### 7.3 Explicit Animations

- `AnimatedBuilder` — rebuild subtree on animation tick
- `AnimatedWidget` base class — simpler than AnimatedBuilder
- `RotationTransition`, `ScaleTransition`, `SlideTransition`, `FadeTransition`, `SizeTransition`
- `Flow` widget + `FlowDelegate` — complex multi-child animations
- `Hero` animations — shared element transitions
  - `Hero` widget with matching `tag`
  - `HeroFlightDirection`
  - Custom `flightShuttleBuilder`
  - Custom `placeholderBuilder`
  - `CreateRectTween` — control flight path

---

### 7.4 Staggered Animations

- `Interval` — constrain animation to portion of controller duration
- `Tween.animate(CurvedAnimation(parent: ctrl, curve: Interval(0.0, 0.5)))`
- Stagger by offsetting intervals
- `staggered_animations` package

---

### 7.5 Physics-Based Animations

- `SpringSimulation` — bouncy, natural motion
- `FrictionSimulation` — decelerates to zero
- `GravitySimulation` — constant acceleration
- `AnimationController.animateWith(simulation)` — drive with simulation
- `ScrollPhysics` — custom scroll feel
  - `BouncingScrollPhysics`, `ClampingScrollPhysics`
  - Custom: `extends ScrollPhysics`, override `applyPhysicsToUserOffset()`, `applyBoundaryConditions()`
- `DraggableScrollableSheet` + physics

---

### 7.6 Advanced Animation Topics

- `TickerProvider` and `TickerProviderStateMixin` — one controller, one ticker
- `SingleTickerProviderStateMixin` vs `TickerProviderStateMixin`
- `Ticker` — calls callback every frame
- `PageRouteBuilder` — custom page transitions
  - `transitionsBuilder(context, animation, secondaryAnimation, child)`
  - `PageRoute.barrierColor`, `opaque`, `maintainState`
- Custom `NavigatorObserver` — hook into page transitions
- `AnimationStyle` (Flutter 3.x) — configure animation in theme
- Lottie integration:
  - `lottie_flutter` package
  - `Lottie.asset()`, `.network()`, `.memory()`
  - `LottieBuilder` with `AnimationController`
  - Control playback programmatically
- Rive integration:
  - `rive` package
  - State machines in Rive editor
  - `SMIBool`, `SMINumber`, `SMITrigger` — inputs
  - `RiveAnimation.asset()` with controller
  - Procedural animations from code
- Custom Tween: `extends Tween<T>`, override `lerp()`
- Building your own animation library (see Phase 12)

---

## Phase 8 — Performance Engineering

---

### 8.1 Flutter DevTools

- Open: `flutter run`, then visit DevTools URL
- **Performance view:**
  - Frame chart — UI thread (top) and Raster thread (bottom)
  - Red frames = jank (>16ms)
  - Flame chart — call stack per frame
  - Track widget rebuilds
- **Widget Inspector:**
  - Widget tree visualization
  - Select widget → see layout, size, semantics
  - Highlight rebuilds (slow mode)
  - Layout explorer
- **Memory view:**
  - Heap snapshot
  - Allocation timeline
  - Detect memory leaks
- **CPU Profiler:**
  - Method-level profiling
  - Allocation profiling
- **Network view:**
  - HTTP request/response timing
- **Logging view:**
  - `debugPrint()`, `print()`, structured logs

---

### 8.2 Identifying Jank

- **UI thread jank** (top chart) — too much work in build/layout/paint
  - Causes: expensive builds, large widget trees, synchronous I/O
  - Fix: move work to isolate, cache widgets, `const`, `RepaintBoundary`
- **Raster thread jank** (bottom chart) — too much for GPU
  - Causes: `saveLayer()` (opacity, blur), large textures, shader compilation
  - Fix: `RepaintBoundary`, pre-cache images, avoid `Opacity` widget (use `FadeTransition`)
- Shader compilation jank (now largely solved by Impeller)

---

### 8.3 Widget Rebuild Optimization

- `const` constructors — widget not rebuilt if config unchanged
- `const` widgets are identical objects (pointer equality)
- `RepaintBoundary` — isolate subtree repaints
- `ListView.builder` vs `ListView` — don't create all widgets upfront
- `AutomaticKeepAliveClientMixin` — keep widget alive in scroll view
- `IndexedStack` — keep all children alive, show one
- `Selector` (Provider) / `buildWhen` (BLoC) — granular rebuilds
- Avoid rebuilding expensive subtrees with extracted widgets
- `ValueListenableBuilder<T>` — subscribe to single `ValueNotifier`
- Cache computed values in `State`, not in `build()`
- Move constants out of `build()` method

---

### 8.4 Memory Management

- Dispose controllers: `AnimationController`, `TextEditingController`, `ScrollController`, `FocusNode`
- Cancel stream subscriptions in `dispose()`
- Close `StreamController` in `dispose()`
- `WeakReference` for optional references
- Image cache: `PaintingBinding.instance.imageCache`
  - `imageCache.maximumSize`, `imageCache.maximumSizeBytes`
  - `imageCache.clear()`
- Avoid holding large objects in State
- `Uint8List` vs `List<int>` — typed data for memory efficiency
- Detect leaks: DevTools memory → heap snapshot before/after

---

### 8.5 Rendering Performance

- Avoid `Opacity` widget for animations — use `FadeTransition` (raster cheaper than repaint)
- Avoid `ClipRect`, `ClipRRect` where possible — use `Container.decoration` instead
- `ImageFilter.blur()` — expensive, use `BackdropFilter` sparingly
- `saveLayer()` — forces all children to draw to offscreen buffer
- `ShaderMask` — expensive, layer-based
- Prefer `DecoratedBox` over `Container` when only decoration needed
- Use `RepaintBoundary` around scroll views and animations
- Keep widget count reasonable — Flutter is fast, but not infinite
- Profile in profile mode, not debug mode

---

### 8.6 Startup Performance

- AOT compilation (release builds) — already fast
- Deferred loading: `import 'heavy_screen.dart' deferred as heavy;`
  - `await heavy.loadLibrary();`
- Splash screen: reduce perceived startup time
- Lazy initialization — don't do work at startup you can defer
- `dart:ui` `PlatformDispatcher.onError` — catch errors early
- App size: `flutter build apk --analyze-size`

---

### 8.7 Network Performance

- HTTP caching — `Cache-Control` headers
- `dio_cache_interceptor` — client-side caching
- Pagination — don't load all data at once
- `compute()` for JSON parsing in isolate
- Compress payloads — gzip
- GraphQL with persisted queries
- Image optimization — WebP format, CDN

---

## Phase 9 — Platform Integration & Native Plugins

---

### 9.1 Platform Channels Overview

- Flutter → Platform: `MethodChannel`
- Platform → Flutter: `EventChannel`
- Binary messenger: underlying communication layer
- Message codec: `StandardMessageCodec`, `JSONMessageCodec`, `BinaryCodec`, `StringCodec`
- Channels are identified by name strings (must match exactly)

---

### 9.2 MethodChannel

#### 9.2.1 Dart Side
```dart
const channel = MethodChannel('com.example/my_channel');
final result = await channel.invokeMethod<String>('getDeviceId');
channel.setMethodCallHandler((call) async {
  // Handle calls from native
});
```

#### 9.2.2 Android Side (Kotlin)
```kotlin
val channel = MethodChannel(flutterEngine.dartExecutor.binaryMessenger, "com.example/my_channel")
channel.setMethodCallHandler { call, result ->
  when (call.method) {
    "getDeviceId" -> result.success(Settings.Secure.ANDROID_ID)
    else -> result.notImplemented()
  }
}
```

#### 9.2.3 iOS Side (Swift)
```swift
let channel = FlutterMethodChannel(name: "com.example/my_channel", binaryMessenger: controller.binaryMessenger)
channel.setMethodCallHandler { call, result in
  if call.method == "getDeviceId" {
    result(UIDevice.current.identifierForVendor?.uuidString)
  } else {
    result(FlutterMethodNotImplemented)
  }
}
```

---

### 9.3 EventChannel

#### 9.3.1 Use Case
- Continuous data from native: sensor data, location updates, network status

#### 9.3.2 Dart Side
```dart
const channel = EventChannel('com.example/events');
channel.receiveBroadcastStream().listen((event) { ... });
```

#### 9.3.3 Android Side
```kotlin
EventChannel(messenger, "com.example/events").setStreamHandler(
  object : EventChannel.StreamHandler {
    override fun onListen(arguments: Any?, events: EventChannel.EventSink) { ... }
    override fun onCancel(arguments: Any?) { ... }
  }
)
```

---

### 9.4 Pigeon (Type-Safe Channels)

- Code generation tool for type-safe platform channels
- Define API in Dart `@HostApi` / `@FlutterApi`
- Generate Kotlin/Swift/Obj-C code automatically
- No more stringly-typed method names
- Version the API like any interface

---

### 9.5 Writing a Flutter Plugin

#### 9.5.1 Plugin Project Structure
```
my_plugin/
├── lib/               # Dart API
│   └── my_plugin.dart
├── android/           # Android implementation
│   └── src/main/kotlin/.../MyPlugin.kt
├── ios/               # iOS implementation
│   └── Classes/MyPlugin.swift
├── test/              # Tests
├── example/           # Example app
└── pubspec.yaml
```

#### 9.5.2 Federated Plugins
- `my_plugin` — app-facing API (Dart only)
- `my_plugin_platform_interface` — abstract interface
- `my_plugin_android` — Android implementation
- `my_plugin_ios` — iOS implementation
- Allows different teams to maintain different platforms
- `PlatformInterface` base class for interface enforcement

#### 9.5.3 Background Execution
- `WorkManager` (Android) — deferred background work
- Background Fetch / BGTaskScheduler (iOS)
- `flutter_background_service` package
- Headless Flutter engine for background Dart code

---

### 9.6 Dart FFI

- Load native library: `DynamicLibrary.open('libmylib.so')`
- Define function signature:
```dart
typedef NativeSumFunc = Int32 Function(Int32, Int32);
typedef DartSumFunc = int Function(int, int);
final sum = lib.lookupFunction<NativeSumFunc, DartSumFunc>('sum');
```
- Passing structs, pointers, strings
- Memory: `malloc.allocate<T>()`, `malloc.free(pointer)`
- `Pointer.fromAddress()`, `.address`
- Callback from C to Dart: `NativeCallable`
- `ffi` package for type definitions

---

## Phase 10 — Testing & Quality Engineering

---

### 10.1 Testing Philosophy

- Test pyramid: many unit tests, fewer widget tests, few integration tests
- TDD (Test Driven Development): Red → Green → Refactor
- BDD (Behavior Driven Development): Given/When/Then
- Test your domain logic, not Flutter's code
- Arrange → Act → Assert structure

---

### 10.2 Unit Testing

- `flutter_test` package (includes `package:test`)
- `test('description', () { ... })`
- `group('group name', () { ... })`
- `setUp()`, `tearDown()`, `setUpAll()`, `tearDownAll()`
- Matchers: `expect(actual, matcher)`
  - `equals()`, `isNull`, `isNotNull`, `isTrue`, `isFalse`
  - `throws`, `throwsA(isA<MyException>())`
  - `completion()`, `emits()`, `neverEmits()`
  - `containsAllInOrder()`, `hasLength()`
- Testing Futures: `await expectLater(future, completion(...))`
- Testing Streams: `expectLater(stream, emitsInOrder([...]))`
- `mocktail` package:
  - `Mock()`, `when(() => mock.method()).thenReturn(value)`
  - `verify(() => mock.method()).called(1)`
  - `any()`, `captureAny()`
  - `registerFallbackValue()` for custom types
- `mockito` with `@GenerateMocks` annotation
- Testing BLoC/Cubit with `bloc_test`:
  - `blocTest<MyBloc, MyState>('description', build: ..., act: ..., expect: ...)`
- Test coverage: `flutter test --coverage`

---

### 10.3 Widget Testing

- `WidgetTester` — interact with widget tree
- `tester.pumpWidget(widget)` — inflate widget
- `tester.pump()` — advance frame
- `tester.pumpAndSettle()` — pump until no more frames needed
- Finding widgets:
  - `find.text('Hello')`, `find.byType(ElevatedButton)`, `find.byKey(Key('btn'))`
  - `find.byIcon()`, `find.byWidget()`, `find.byTooltip()`
  - `find.descendant()`, `find.ancestor()`
- Interacting:
  - `tester.tap(finder)`, `tester.longPress(finder)`, `tester.drag(finder, offset)`
  - `tester.enterText(finder, 'text')`, `tester.showKeyboard(finder)`
  - `tester.scroll(finder, offset)`
- Assertions:
  - `expect(find.text('Hello'), findsOneWidget)`
  - `expect(find.byType(Button), findsNWidgets(2))`
  - `expect(find.text('Error'), findsNothing)`
- `WidgetTester.binding` — access binding
- Providing dependencies: `ProviderScope`, `BlocProvider` in test widget
- `MockNavigatorObserver` — verify navigation

---

### 10.4 Integration Tests

- `integration_test` package
- Real device / emulator
- `IntegrationTestWidgetsFlutterBinding.ensureInitialized()`
- Full app startup
- `patrol` package — more powerful integration testing
  - Native UI interaction (dialogs, notifications)
  - `$(selector).tap()` — PatrolFinder
  - Test on real devices via Patrol cloud

---

### 10.5 Golden Tests

- Screenshot regression tests
- `matchesGoldenFile('golden/my_widget.png')`
- Update goldens: `flutter test --update-goldens`
- `golden_toolkit` package:
  - `testGoldens()` — golden-aware test runner
  - `loadAppFonts()` — load real fonts for goldens
  - `GoldenBuilder` — multiple scenarios in one golden
  - Device configurations
- Useful for UI component libraries

---

### 10.6 Test Coverage & Quality

- `flutter test --coverage` — generates `lcov.info`
- `genhtml lcov.info -o coverage/` — HTML report
- Aim for >80% in domain layer, >60% overall
- `analysis_options.yaml` — lint rules
  - `flutter_lints` — official Flutter lints
  - `very_good_analysis` — stricter rules
- `dart fix --apply` — auto-fix lint issues
- CI: fail if coverage drops

---

## Phase 11 — DevOps, CI/CD & Deployment

---

### 11.1 Build Modes

- Debug: JIT, assertions enabled, DevTools connected, slow
- Profile: AOT, no assertions, DevTools connected, near-production speed
- Release: AOT, no assertions, no DevTools, production

---

### 11.2 App Flavors

- Different configs per environment: dev, staging, production
- `--dart-define=ENV=dev` — compile-time constants
- `--dart-define-from-file=config.json` — from file
- Android: `productFlavors` in `build.gradle`
- iOS: schemes + configurations in Xcode
- Different app names, bundle IDs, icons per flavor
- `firebase_options` — different Firebase per flavor

---

### 11.3 GitHub Actions

```yaml
name: Flutter CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.x.x' }
      - run: flutter pub get
      - run: flutter analyze
      - run: flutter test --coverage
      - run: flutter build apk --release
```

- Matrix builds — test on multiple Flutter versions
- Cache: `actions/cache` for pub cache
- Secrets: `secrets.KEYSTORE_PASSWORD`
- Artifact upload: APK, IPA for testing
- Integration with Codecov for coverage reporting

---

### 11.4 Fastlane

- `Fastfile` — define lanes
- `flutter` + `fastlane` combination
- `match` — code signing management
- `deliver` — upload to App Store
- `supply` — upload to Play Store
- `gym` — build iOS IPA
- `gradle` — build Android APK/AAB
- Automated screenshots

---

### 11.5 Codemagic

- Managed CI/CD for Flutter
- `codemagic.yaml` configuration
- Automatic signing
- Build on iOS without a Mac
- Firebase App Distribution, TestFlight, Play Store integration

---

### 11.6 Code Signing

- Android:
  - Keystore file generation: `keytool -genkeypair`
  - `key.properties` — signing config (gitignored)
  - `build.gradle` — signing config reference
  - Google Play App Signing
- iOS:
  - Development vs Distribution certificates
  - Provisioning profiles
  - Automatic signing with Xcode
  - Manual signing for CI/CD

---

### 11.7 App Store Distribution

- **Google Play:**
  - `flutter build appbundle` — AAB format (preferred)
  - Play Console upload
  - Internal track → Closed testing → Open testing → Production
  - `fastlane supply` — automated upload
- **Apple App Store:**
  - `flutter build ios` → Xcode archive → Upload
  - TestFlight for beta
  - App Review guidelines
  - `fastlane deliver` — automated upload

---

## Phase 12 — Package & Library Engineering

> **This is the goal.** Everything above leads here.

---

### 12.1 Dart Package Anatomy

```
my_package/
├── lib/
│   ├── my_package.dart        # Main export file (barrel file)
│   └── src/                   # Implementation (not directly exported)
│       ├── feature_a.dart
│       └── feature_b.dart
├── test/
├── example/
│   └── lib/main.dart
├── pubspec.yaml
├── README.md
├── CHANGELOG.md
├── LICENSE
└── analysis_options.yaml
```

---

### 12.2 Package Types

- **Dart package** — pure Dart, no platform code
- **Flutter package** — Dart + Flutter dependency
- **Plugin package** — Dart + native platform code
- **FFI plugin** — Dart + C/C++ via FFI

---

### 12.3 pubspec.yaml for Packages

```yaml
name: my_package
description: A Flutter package that does X.
version: 1.0.0
homepage: https://github.com/yourname/my_package

environment:
  sdk: ">=3.0.0 <4.0.0"
  flutter: ">=3.10.0"

dependencies:
  flutter:
    sdk: flutter

dev_dependencies:
  flutter_test:
    sdk: flutter
  very_good_analysis: ^5.0.0
```

---

### 12.4 Dart Documentation (dartdoc)

```dart
/// A widget that animates its child on appearance.
///
/// Provide a [duration] and optional [curve] to customize the animation.
/// The child is faded and slid in from [direction].
///
/// Example:
/// ```dart
/// AppearAnimation(
///   duration: Duration(milliseconds: 300),
///   child: Text('Hello'),
/// )
/// ```
///
/// See also:
/// - [FadeTransition], which only fades.
/// - [SlideTransition], which only slides.
class AppearAnimation extends StatefulWidget { ... }
```

- `///` — doc comment
- `[ClassName]`, `[method()]` — cross-references
- Code blocks in docs
- `{@macro name}` — reuse documentation sections
- `dart doc` — generate HTML docs
- `dart doc --output docs/` — output directory
- Upload to docs.page, pub.dev auto-generates

---

### 12.5 Semantic Versioning

- `MAJOR.MINOR.PATCH`
- PATCH: `1.0.0 → 1.0.1` — bug fix, no API change
- MINOR: `1.0.0 → 1.1.0` — new features, backward compatible
- MAJOR: `1.0.0 → 2.0.0` — breaking API change
- Pre-release: `1.0.0-beta.1`, `1.0.0-rc.1`
- `pub publish --dry-run` — validate before publish
- `dart pub publish` — publish to pub.dev
- `CHANGELOG.md` — required, document every version

---

### 12.6 API Design Principles for Libraries

- **Minimize surface area** — expose only what's necessary (`src/` is private)
- **Immutable by default** — users can't accidentally mutate your internals
- **Prefer composition over inheritance** — don't make everything extendable
- **Fail fast** — validate inputs and throw descriptive errors early
- **Don't leak dependencies** — if you use `dio` internally, don't force users to import `dio`
- **Be opinionated sparingly** — provide good defaults, allow overrides
- **Zero runtime cost when not used** — tree-shakeable exports
- **Null safety correctness** — proper nullability in public API
- **Consistent naming** — follow Dart/Flutter conventions
- **Provide a migration guide** for breaking changes

---

### 12.7 Writing a UI Component Library

#### Plan: Custom Design System Package

**Step 1: Token system**
```dart
class AppColors {
  static const primary = Color(0xFF6750A4);
  static const surface = Color(0xFFFEF7FF);
  // ...
}

class AppSpacing {
  static const xs = 4.0;
  static const sm = 8.0;
  // ...
}
```

**Step 2: Theme extension**
```dart
class AppTheme extends ThemeExtension<AppTheme> {
  final Color brandColor;
  // copyWith, lerp overrides required
}
```

**Step 3: Component widgets**
- `AppButton` — multiple variants, loading state
- `AppTextField` — with validation, labels
- `AppCard` — elevation, border, padding variants
- `AppDialog` — consistent dialog styling

**Step 4: Golden tests for every component**

**Step 5: Storybook-style example app**
- Each component in multiple states
- Dark/light mode toggle

---

### 12.8 Writing a State Management Library

> Build your own minimal BLoC-like library from scratch.

#### Architecture: `nano_bloc`

**Core concepts:**
1. `Store<S>` — holds state, exposes stream
2. `Action` — describes what happened
3. `Reducer<S>` — pure function: `(S, Action) → S`
4. `Middleware` — async side effects
5. `StoreProvider` — InheritedWidget for context access
6. `StoreConnector<S, VM>` — ViewModel pattern

**Implementation steps:**
```
Step 1: Store<S> with StreamController.broadcast()
  - state getter
  - stream getter
  - dispatch(action) method
  - _reduce(state, action) → new state
  - close()

Step 2: Reducer composition
  - combineReducers(reducers) → single reducer

Step 3: Middleware
  - Middleware = (Store, Action, NextDispatcher) → void
  - Chain middleware in dispatch()

Step 4: StoreProvider (InheritedWidget)
  - static Store<S> of<S>(context)

Step 5: StoreConnector<S, VM>
  - converter: (Store<S>) → VM
  - StreamBuilder inside

Step 6: StoreBuilder<S>
  - Simpler: rebuild on every state change

Step 7: Add DevTools integration
  - Print every action + state diff

Step 8: Persistence middleware
  - Hydrate from SharedPreferences
  - Save on every dispatch

Step 9: Testing utilities
  - TestStore, mock dispatching

Step 10: Publish to pub.dev
```

---

### 12.9 Writing a Networking Library

#### Architecture: `easy_fetch`

```
Step 1: Core client
  - BaseUrl, headers, timeout configuration
  - get(), post(), put(), delete(), patch()
  - Returns Result<T, NetworkError>

Step 2: Interceptors
  - RequestInterceptor interface
  - ResponseInterceptor interface
  - AuthInterceptor (add Bearer token)
  - LoggingInterceptor
  - RetryInterceptor (exponential backoff)

Step 3: Response parsing
  - Generic response: ResponseParser<T>
  - JSON to model via fromJson
  - Error model parsing

Step 4: Caching
  - CachePolicy enum: noCache, cacheFirst, cacheAndUpdate
  - Memory cache (LRU)
  - Disk cache (Hive/File)

Step 5: Request queue
  - Priority queue for requests
  - Pause/resume all requests
  - Token refresh + queue drain

Step 6: Multipart uploads
  - File upload with progress stream

Step 7: WebSocket support
  - Connect/disconnect lifecycle
  - Auto-reconnect

Step 8: Mock client for tests
  - MockHttpClient with configurable responses
```

---

### 12.10 Writing an Animation Library

#### Architecture: `spring_kit`

```
Step 1: Declarative animation API
  - SpringAnimation widget — no controller needed
  - Properties: opacity, scale, offset, rotation

Step 2: Animation presets
  - FadeIn, SlideUp, BounceIn, ElasticScale
  - Each as a widget + as a Tween extension

Step 3: Sequenced animations
  - AnimationSequence — play animations in order or parallel
  - AnimationGroup — synchronize multiple

Step 4: Spring physics
  - SpringSpec: mass, stiffness, damping
  - Presets: gentle, snappy, bouncy

Step 5: Gesture-driven animations
  - DraggableAnimation — follows finger
  - VelocityTracker integration for fling physics

Step 6: Stagger
  - StaggeredGroup — offset each child animation by delay

Step 7: Rive/Lottie bridge
  - Unified API for all animation types

Step 8: Publish + dartdoc
```

---

### 12.11 Code Generation (Build Your Own Generator)

- `build` package — build system
- `source_gen` package — simplifies generators
- `build_runner` — runs generators

**Write a generator:**
```dart
class MyGenerator extends GeneratorForAnnotation<MyAnnotation> {
  @override
  String generateForAnnotatedElement(Element element, ConstantReader annotation, BuildStep buildStep) {
    // element = the annotated class/method
    // Return generated Dart code as String
  }
}
```

**Steps:**
1. Define annotation class: `class MyAnnotation { const MyAnnotation(); }`
2. Create generator: extends `GeneratorForAnnotation<MyAnnotation>`
3. Create builder: `Builder myBuilder(BuilderOptions options) => ...`
4. `build.yaml` — configure builder
5. Users add `dev_dependencies: my_generator`, run `dart run build_runner build`

**Examples of generators to build:**
- JSON serialization generator
- Routing generator (extract routes from annotations)
- Mock generator (like mockito)
- Freezed-style immutable data class generator

---

### 12.12 Publishing to pub.dev

1. Create pub.dev account (Google sign-in)
2. `dart pub publish --dry-run` — validate
   - Check: README, CHANGELOG, LICENSE, docs
   - Score: pub points (130 max)
     - Follow Dart file conventions
     - Provide documentation
     - Support multiple platforms
     - Pass static analysis
     - Have up-to-date dependencies
3. `dart pub publish` — live publish
4. Verify on pub.dev
5. Set up automated publishing via GitHub Actions + trusted publishers
6. Monitor issues on GitHub

---

## Phase 13 — Flutter Framework Internals & Contribution

---

### 13.1 Reading Flutter Source Code

- Flutter source: `$FLUTTER_HOME/packages/flutter/lib/src/`
- Most important source files:
  - `widgets/framework.dart` — Widget, Element, BuildOwner
  - `rendering/object.dart` — RenderObject
  - `rendering/box.dart` — RenderBox
  - `material/app.dart` — MaterialApp
  - `animation/animation_controller.dart`
  - `gestures/recognizer.dart`
- VS Code: cmd+click any Flutter class → jumps to source
- GitHub: `github.com/flutter/flutter`
- `flutter/engine` repo — C++ engine, embedder API

---

### 13.2 Flutter Contribution Process

1. **Find an issue:**
   - `github.com/flutter/flutter/issues`
   - Label: `good first contribution`, `P2`, `framework`
2. **Set up environment:**
   - Fork the repo
   - `git clone` your fork
   - `./flutter/bin/flutter` — use local Flutter
   - Run tests: `flutter test` in packages/flutter
3. **Make the change:**
   - One logical change per PR
   - Follow `analysis_options.yaml` rules
   - Write tests for your change
   - Update documentation
4. **Submit PR:**
   - `flutter-cop` bot runs CI
   - Code review from Flutter team
   - Typical review: 1-4 weeks
   - `Reviewed by: @flutter_member` → merge
5. **Types of contributions:**
   - Bug fixes (easiest to start)
   - Documentation
   - New widget (hard — must follow all conventions)
   - Performance improvements
   - Test improvements

---

### 13.3 Flutter Framework Architecture (Source Level)

- `dart:ui` — lowest level, C++ bridge
  - `Canvas`, `Paint`, `Path`, `Image`, `Window`, `PlatformDispatcher`
- `flutter/rendering` — RenderObject tree, layout, painting
- `flutter/widgets` — Element tree, BuildContext, widget framework
- `flutter/material` + `flutter/cupertino` — component libraries
- `flutter/services` — platform channels, keyboard, clipboard
- `flutter/gestures` — gesture recognition
- `flutter/animation` — animation framework
- `flutter/painting` — image loading, text, decorations
- `flutter/semantics` — accessibility tree

---

### 13.4 Writing RFC-Quality Documentation

- Document the "why" not just the "what"
- Code examples that actually compile and run
- Edge cases and known limitations
- Comparison with alternatives
- Migration guides for breaking changes
- `@since` tags for version tracking

---

## Phase 14 — Engineering Culture & Career

---

### 14.1 Code Review Excellence

**As reviewer:**
- Read the PR description first — understand intent
- Look for: correctness, performance, security, readability, testability
- Distinguish: blocker vs suggestion vs nit
- Be specific: "line 42 — this will NPE if user is null"
- Offer solutions, not just problems
- Praise good patterns
- Don't block on style if linter handles it

**As author:**
- Small PRs (<300 lines) — easier to review thoroughly
- PR description: what + why + how + testing done
- Self-review before requesting review
- Respond to all comments
- Mark discussions as resolved

---

### 14.2 Technical Writing for Engineers

- **ADR (Architecture Decision Record):**
  - Context: what situation are we in?
  - Decision: what did we decide?
  - Rationale: why?
  - Consequences: what are the trade-offs?
- **RFC (Request for Comments):**
  - Problem statement
  - Proposed solution
  - Alternatives considered
  - Open questions
- **Postmortem:**
  - What happened?
  - Timeline of events
  - Root cause
  - Action items (not blame)
- **Design doc:**
  - Goals and non-goals
  - Design overview
  - Detailed design
  - Security considerations
  - Testing plan

---

### 14.3 System Design for Mobile Engineers

- Mobile-specific system design questions:
  - "Design Instagram/Twitter feed"
  - "Design offline-first notes app"
  - "Design a real-time chat"
- Key considerations:
  - Local state vs server state
  - Optimistic updates
  - Conflict resolution (offline sync)
  - Pagination strategies: cursor vs offset vs keyset
  - Push notifications architecture
  - Background sync
  - Battery efficiency
  - Data transfer efficiency (bandwidth)
- For each: data model → API design → client architecture → state management → sync strategy

---

### 14.4 Flutter Technical Interview Topics

- Explain the 3-tree architecture
- Widget lifecycle vs State lifecycle
- Keys — when and why?
- `const` widgets — what exactly happens?
- `InheritedWidget` — mechanism and use cases
- `Future` vs `Stream` — when each?
- Isolates — how does message passing work?
- BLoC vs Riverpod — trade-offs
- How would you reduce jank in a fast-scrolling list?
- How do you test a BLoC that makes API calls?
- What is a `GlobalKey`? When should you avoid it?
- Explain `RepaintBoundary`
- How does `Hero` animation work?
- What is `Semantics` widget for?
- Design a state management solution from scratch

---

### 14.5 Building Your Engineer Reputation

- **GitHub:** consistent contributions, open source
- **pub.dev:** packages with good scores, used by others
- **Blog:** write about things you learned
  - Medium, dev.to, your own site
  - Title formula: "How [X] works in Flutter" / "Building [Y] from scratch"
- **Talks:** local meetups → conferences (Flutter Forward, FlutterCon)
- **Community:** Flutter Discord, r/FlutterDev, X/Twitter Flutter community
- **YouTube:** record what you build — huge reach for Flutter content
- **CoRide as portfolio:** ship it, write a blog about your architecture decisions

---

## Month-by-Month Timeline

| Month | Focus | Phases |
|---|---|---|
| 1 | Dart basics → intermediate → async | Phase 1.1 → 1.4 |
| 2 | Dart advanced + Flutter foundations + internals | Phase 1.5, 1.6, 2.1-2.8, 3.1-3.5 |
| 3 | State management (use→understand) + Architecture | Phase 4.1-4.9, Phase 5 |
| 4 | Advanced UI + Animations + Performance | Phase 6, 7, 8 |
| 5 | Native integration + Testing + CI/CD + Library Engineering | Phase 9, 10, 11, 12.1-12.6 |
| Ongoing | Build your own libraries + Open source + Career | Phase 12.7-12.12, 13, 14 |

---

## Projects to Build at Each Level

### Beginner (Months 1-2)
- Counter app using all widget types
- Todo app with local storage (Hive)
- Weather app (REST API + Riverpod)
- Notes app with SQLite

### Intermediate (Months 2-3)
- **CoRide Flutter client** in Clean Architecture + BLoC
- Real-time chat with WebSocket + BLoC
- E-commerce catalog with pagination + search
- Custom calendar widget (CustomPainter)

### Advanced (Months 3-4)
- Animation showcase app (every animation type)
- Custom scroll physics experiment
- `FragmentShader` visual effects app
- Performance-optimized infinite feed (prove 60fps)

### Engineer Level (Months 4-5)
- **Publish: `nano_bloc`** — your own BLoC implementation
- **Publish: `spring_kit`** — animation library
- Contribute one PR to `flutter/flutter` repository
- Write a code generator for your project
- Full CI/CD pipeline for CoRide

### Library Creator Level (Ongoing)
- Build a state management library used by >100 developers
- Write a custom RenderObject-backed widget (like a chart library)
- Write a dev tool / Flutter DevTools extension
- Maintain a popular pub.dev package with full test coverage and docs

---

## Resources

### Official
- [Flutter Documentation](https://docs.flutter.dev)
- [Dart Documentation](https://dart.dev/guides)
- [Flutter API Reference](https://api.flutter.dev)
- [Flutter GitHub](https://github.com/flutter/flutter)
- [Flutter YouTube Channel](https://youtube.com/flutterdev)

### Books
- *Flutter in Action* — Eric Windmill
- *Programming Flutter* — Carmine Zaccagnino
- *Dart in Action* — Chris Buckett

### Courses
- Flutter & Dart — The Complete Guide (Udemy/Academind)
- Very Good Ventures blog — advanced patterns
- Reso Coder YouTube — architecture and BLoC

### Community
- [r/FlutterDev](https://reddit.com/r/FlutterDev)
- Flutter Discord
- FlutterCommunity GitHub
- pub.dev — read source of top packages

### Advanced Reading
- Flutter rendering source: `packages/flutter/lib/src/rendering/`
- `flutter/engine` — C++ rendering engine
- "Flutter's Rendering Pipeline" — Flutter team blog posts
- Skia documentation — understand the GPU layer

---

*Last updated: 2026*
*Track your progress: check off each sub-topic as you complete it.*
*Engineer principle: you don't move on until you can explain the concept without notes.*
