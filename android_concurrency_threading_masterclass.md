# Android Concurrency, Threading & ExecutorService — Masterclass
### Interview-ready. Basic → Senior. Chronological — each tool exists because the previous one failed at something specific.

> Read this top to bottom once, then use Chapter 12 as your final-hour flash review before Monday.

---

## Table of Contents
1. Why Android Cares So Much About Threads (the Main Thread problem)
2. What a Thread Actually Is (OS-level, then Java)
3. `Thread` + `Runnable` — the raw primitive
4. Why Raw Threads Fail in Real Apps
5. `Handler` / `Looper` / `MessageQueue` — how Android threads *talk*
6. `HandlerThread`
7. `AsyncTask` — why it existed, why it's dead (still asked in interviews)
8. `ExecutorService` — the real fix
9. `ThreadPoolExecutor` internals (this is where senior interviews live)
10. Synchronization: race conditions, `synchronized`, `volatile`, deadlocks, Atomics
11. Kotlin Coroutines — the modern layer on top of everything above
12. `WorkManager` — deferred/guaranteed background work
13. Real-World App: putting it all together (image upload + caching app)
14. Decision Tree — which tool, when
15. Rapid-Fire Interview Q&A

---

## Chapter 1 — Why Android Cares So Much About Threads

### What it is
Every Android app starts with exactly **one thread** created for you: the **Main Thread**, also called the **UI Thread**. Every touch event, every animation frame, every `View.draw()` call runs on it — and *only* it. This is a deliberate, hard-enforced constraint, not a suggestion.

### Why this design exists
UI toolkits are **not thread-safe** almost universally (Android, iOS, Swing, Win32 — same story everywhere). If two threads could touch a `View` at once, you'd need locks around every single UI operation, which would be catastrophically slow (locks on every pixel draw) and still riddled with subtle bugs (partial redraws, torn state). The industry-wide solution: **ban concurrent UI access entirely** — one thread owns the UI, full stop. Simpler, faster, and impossible to race.

### What happens if you violate it
```java
// on a background thread
myTextView.setText("done"); // CalledFromWrongThreadException, crashes immediately
```
Android's `ViewRootImpl` explicitly checks `Thread.currentThread() != mThread` before most UI mutations and throws. This isn't a performance recommendation — it's enforced at runtime.

### The other failure mode: the ANR (Application Not Responding)
If you do heavy work **on** the Main Thread — a network call, a big DB query, decoding a large image — the Main Thread can't process the next touch/draw event until that work finishes. Android's `ActivityManager` watches for this: if the Main Thread doesn't respond to input within **5 seconds** (or a `BroadcastReceiver` within 10s), the system shows the user an **ANR dialog** ("App isn't responding") and may kill the process.

```mermaid
flowchart TD
    A[User taps button] --> B[Touch event queued to Main Thread]
    B --> C{Is Main Thread free?}
    C -->|Yes| D[Event processed instantly, UI updates]
    C -->|No - blocked by network/DB call on Main Thread| E[Event sits in queue]
    E --> F{Blocked > 5 seconds?}
    F -->|No| D
    F -->|Yes| G[System shows ANR dialog]
    G --> H[User force-closes app]
```

**This single diagram is the reason every tool in this document exists.** Every mechanism from here on is answering one question: *"how do I do slow work without blocking the Main Thread, and safely get the result back onto it when done?"*

---

## Chapter 2 — What a Thread Actually Is

### What it is
At the OS level, a **process** is a running program with its own memory space. A **thread** is an independent path of execution *within* that process — threads in the same process **share the same heap memory** (objects, static fields) but each has its own **stack** (local variables, call frames) and its own **program counter**.

### Why this matters for Android specifically
Because threads share heap memory, two threads can both hold a reference to the same `ArrayList` or the same `Bitmap` — which is exactly what makes multi-threading *useful* (a background thread can prepare data the Main Thread will display) and exactly what makes it *dangerous* (both can mutate that same object at the same time → race condition, Chapter 10).

---

## Chapter 3 — `Thread` + `Runnable`: the raw primitive

### What it is
```java
// Runnable = "a unit of work", no return value
Runnable work = () -> {
    String result = downloadFile(); // slow, network I/O
    runOnUiThread(() -> textView.setText(result)); // hop back to Main Thread
};

// Thread = an actual OS thread that will execute that work
Thread t = new Thread(work);
t.start(); // NOT t.run() — .run() would execute on the CURRENT thread, defeating the point
```

### Why `Runnable` and `Thread` are separate interfaces
`Runnable` is just "a task" — a functional interface with one method, `run()`. It says nothing about *how* or *where* it executes. `Thread` is the execution vehicle. This separation matters immensely later: `ExecutorService.submit(Runnable)` reuses the exact same `Runnable` concept, just handing it to a *managed pool* instead of a brand-new raw `Thread`. Understanding this now is why ExecutorService will feel natural in Chapter 8, not like a new paradigm.

### The critical gotcha: `runOnUiThread` / hopping back
A background thread **cannot safely touch views**. `Activity.runOnUiThread(Runnable)` posts that runnable to be executed *by the Main Thread* at its next opportunity. This is your first taste of the "post work to another thread's queue" pattern that becomes formalized in Chapter 5.

---

## Chapter 4 — Why Raw Threads Fail in Real Apps

Spawning `new Thread()` per task feels fine for a toy example. Here's what actually goes wrong at app scale:

| Problem | What happens | Real symptom |
|---|---|---|
| **No pooling** | Every `new Thread()` costs real OS resources (default ~1MB stack each). Spawn 50 in a RecyclerView with images and you can OOM or drastically slow the device. | App becomes sluggish/crashes when scrolling a list that spawns threads per row |
| **No lifecycle awareness** | A raw Thread doesn't know if the Activity was destroyed. It keeps running, then tries to update a dead Activity's views. | `Activity has leaked window` errors, memory leaks, crashes on rotation |
| **No cancellation** | You can't cleanly tell a running `Thread` "stop, the user left the screen" — `Thread.stop()` is deprecated/dangerous (can leave shared objects half-mutated). | Wasted battery/network doing work nobody needs anymore |
| **No back-pressure control** | Nothing stops you from spawning 200 threads if 200 events fire quickly. | Device-wide slowdown, thread starvation |
| **No priority/queueing model** | All raw threads compete equally for CPU; you can't say "this is more urgent." | Unpredictable ordering, jank |

**This table is literally the spec for what `ExecutorService` was built to solve.** Every column above maps to a feature in Chapter 8-9.

---

## Chapter 5 — `Handler` / `Looper` / `MessageQueue`

### What it is
This is the actual low-level machinery that lets any thread — most importantly, the Main Thread — receive work from other threads, safely, in order.

- **`Looper`**: an infinite loop tied to one specific thread, continuously pulling messages off a queue and dispatching them. The Main Thread has one automatically (`Looper.getMainLooper()`), created by the system before your `Application`/`Activity` code ever runs.
- **`MessageQueue`**: the actual queue of pending `Message`/`Runnable` objects waiting to run on that Looper's thread.
- **`Handler`**: your API to **post** work onto a specific Looper's queue, from *any* thread.

```mermaid
flowchart LR

    subgraph BG["Background Thread"]
        B1["Do slow work"] --> B2["handler.post(Runnable)"]
    end

    subgraph MAIN["Main Thread"]
        M1["Looper.loop() - Infinite Loop"]
        MQ["MessageQueue"]
        M1 -->|"Gets next message"| MQ
        MQ -->|"Dispatches Runnable"| M2["Runnable.run() executes on Main Thread"]
    end

    B2 -->|"Enqueue"| MQ
```

### Code
```java
Handler mainHandler = new Handler(Looper.getMainLooper());

new Thread(() -> {
    String data = fetchFromNetwork(); // background work
    mainHandler.post(() -> textView.setText(data)); // safely hops to Main Thread
}).start();
```

### Why this exists (vs. just calling `runOnUiThread`)
`runOnUiThread` is actually just a convenience wrapper **around** exactly this Handler/Looper mechanism internally. Understanding the real mechanism matters because:
1. You can create a `Handler` for *any* thread that has a `Looper` (not just Main) — this is the basis of `HandlerThread` (Chapter 6).
2. Every "post work back to Main Thread" API in Android — `AsyncTask`, `View.post()`, Coroutines' `Dispatchers.Main` — is built on this same Looper/MessageQueue primitive under the hood. This is the one piece of foundational knowledge that makes every "higher level" tool in this doc feel like a variation on one theme, not ten unrelated APIs.

### What breaks if you don't understand this
You'll be able to *use* Coroutines' `Dispatchers.Main` but won't be able to explain **why** it's safe or **how** it actually gets back to the Main Thread in an interview — which is exactly the kind of question that separates mid from senior candidates.

---

## Chapter 6 — `HandlerThread`

### What it is
A `Thread` subclass that comes with its own `Looper` already set up — i.e., a background thread that can *itself* receive a queue of posted work, one at a time, in order.

```java
HandlerThread handlerThread = new HandlerThread("DBWriterThread");
handlerThread.start();
Handler bgHandler = new Handler(handlerThread.getLooper());

bgHandler.post(() -> {
    database.insert(record); // runs sequentially on DBWriterThread, off Main
});
```

### Why it exists
Sometimes you want a **dedicated, long-lived background thread** that processes a stream of tasks *in strict order* (e.g., all DB writes must happen sequentially to avoid corruption) — but you don't want to spin up a brand-new `Thread` per task (Chapter 4's problem). `HandlerThread` gives you one persistent thread with a queue, reused for every task you post to it.

### What breaks if you don't use it correctly
Forgetting `handlerThread.quitSafely()` when you're done (e.g., in `onDestroy()`) leaks the thread — it keeps its Looper spinning forever, waiting for messages that will never come. Always pair start with a matching quit.

---

## Chapter 7 — `AsyncTask` (deprecated, but still interview-relevant)

### What it was
A class that bundled "do work in background, then get result on Main Thread" into one object, using the exact Handler/Looper machinery from Chapter 5 under the hood:

```java
// LEGACY — do not use in new code, but you WILL be asked about it
class DownloadTask extends AsyncTask<String, Integer, String> {
    @Override
    protected String doInBackground(String... urls) {
        return downloadFile(urls[0]); // background thread
    }
    @Override
    protected void onPostExecute(String result) {
        textView.setText(result); // automatically Main Thread
    }
}
new DownloadTask().execute(url);
```

### Why it was deprecated (API 30, and this is a real interview question)
1. **Lifecycle-unaware** — same problem as Chapter 4: if the Activity was destroyed mid-task, `onPostExecute` still ran and could crash touching a dead view, or leak the Activity by holding an implicit reference to it.
2. **Serial by default, confusing when parallel** — `AsyncTask.execute()` ran tasks on a *single* shared background thread by default across your whole app unless you explicitly used `executeOnExecutor(THREAD_POOL_EXECUTOR)`. Most developers didn't realize this and were surprised their "parallel" downloads ran one at a time.
3. **No good cancellation semantics** — `cancel()` didn't actually interrupt `doInBackground` unless you manually checked `isCancelled()` yourself.
4. **Configuration change handling was manual and error-prone.**

### What replaced it, and why that's better
`ExecutorService` (explicit thread pool control) + Coroutines/`ViewModel` (lifecycle-aware cancellation via `viewModelScope`) — splitting "where does this run" from "who owns its lifecycle" into two composable, explicit concerns rather than one magic class trying to do both.

**Interview soundbite:** *"AsyncTask conflated thread management and lifecycle management into one class with implicit defaults developers routinely misunderstood — leading to leaks and unexpected serialization. It was replaced by explicit tools: ExecutorService for thread pool control, and coroutine scopes tied to lifecycle owners for cancellation."*

---

## Chapter 8 — `ExecutorService`: the real fix

### What it is
A managed **pool** of reusable threads that you submit tasks to, instead of creating a `Thread` per task. It directly solves every row of Chapter 4's table.

```java
ExecutorService executor = Executors.newFixedThreadPool(4);

executor.execute(() -> {
    String data = downloadFile();
    mainHandler.post(() -> textView.setText(data)); // still need Handler to hop back!
});
```

**Important interview point:** `ExecutorService` only manages *where background work runs*. It does **not** automatically get you back to the Main Thread — you still combine it with a `Handler` (Chapter 5) or, in modern code, a Coroutine dispatcher (Chapter 11) for that hop.

### The `Executors` factory methods
```java
Executors.newFixedThreadPool(4);      // fixed N threads, queues excess tasks — predictable resource usage
Executors.newCachedThreadPool();      // grows unbounded, reuses idle threads, kills idle ones after 60s — bursty workloads
Executors.newSingleThreadExecutor();  // exactly 1 thread — guarantees strict task ordering (like HandlerThread, but for pure background work)
Executors.newScheduledThreadPool(2);  // supports delayed/periodic execution
```

### Why each variant exists (map back to Chapter 4)
- `newFixedThreadPool(n)` directly solves "no pooling" / "no back-pressure" — you decide the ceiling.
- `newCachedThreadPool()` solves bursty, short-lived tasks efficiently but **reintroduces** the unbounded-thread risk if misused (senior interviewers love asking "when would cachedThreadPool hurt you?" — answer: sudden burst of thousands of tasks = thousands of threads, OOM).
- `newSingleThreadExecutor()` solves ordering guarantees without a whole `HandlerThread` setup.

### `Future`, `Callable`, and getting results back
```java
ExecutorService executor = Executors.newFixedThreadPool(2);

Callable<Integer> task = () -> {
    Thread.sleep(1000);
    return 42;
};

Future<Integer> future = executor.submit(task); // submit() returns Future, execute() does NOT
Integer result = future.get(); // BLOCKS current thread until done — never call on Main Thread!
```

`Runnable.run()` returns `void`. `Callable<V>.call()` returns a value and can throw checked exceptions — use `Callable` whenever you need a result back. `execute(Runnable)` is fire-and-forget; `submit(...)` gives you a `Future` you can check, cancel, or block on.

### Shutting down (a real interview gotcha)
```java
executor.shutdown();        // stop accepting new tasks, finish queued ones
executor.shutdownNow();     // attempt to stop everything immediately, interrupt running tasks
```
Forgetting to shut down an Executor tied to an Activity/Fragment leaks threads exactly like a forgotten `HandlerThread`. Always tie shutdown to a lifecycle callback (`onDestroy`).

---

## Chapter 9 — `ThreadPoolExecutor` Internals (senior-level territory)

`Executors.newFixedThreadPool()` etc. are just convenience factories over the real class underneath: `ThreadPoolExecutor`. Interviewers ask about this constructor specifically because it reveals whether you actually understand pooling or just memorized factory method names.

```java
new ThreadPoolExecutor(
    corePoolSize,      // threads kept alive even when idle
    maximumPoolSize,   // hard ceiling on concurrent threads
    keepAliveTime,     // how long extra (non-core) idle threads survive before being killed
    TimeUnit unit,
    workQueue,         // where tasks wait if all core threads are busy
    threadFactory,     // (optional) customize thread naming/priority
    rejectionHandler   // (optional) what to do if the queue is ALSO full
);
```

```mermaid
flowchart TD
    T[New task submitted] --> C{Fewer than corePoolSize threads running?}
    C -->|Yes| N1[Spawn new core thread, run task immediately]
    C -->|No| Q{Is workQueue full?}
    Q -->|No, has space| N2[Task waits in queue]
    Q -->|Yes, queue full| M{Fewer than maximumPoolSize threads?}
    M -->|Yes| N3[Spawn extra non-core thread, run task immediately]
    M -->|No, at max| R[RejectedExecutionHandler invoked - default: throws RejectedExecutionException]
```

### Why this exact order (core → queue → extra threads → reject) matters
This ordering is deliberate: prefer reusing a small stable pool (`corePoolSize`) first, absorb bursts into a queue second (cheaper than spawning threads), only spawn **extra** threads as a last resort before rejecting outright. This is the standard "graceful degradation" pattern for bounded resource pools — you'll see the same shape in connection pools, thread pools in any language, and rate limiters.

**Classic senior interview question:** *"If corePoolSize=2, maximumPoolSize=4, and you submit 10 tasks with an unbounded queue, how many threads actually run?"* Answer: **2**. An unbounded queue (like the default in `newFixedThreadPool`, which uses a `LinkedBlockingQueue`) means the queue "is full" condition in the diagram above is *never true*, so extra threads (up to maximumPoolSize) are **never spawned** — everything queues behind the 2 core threads. This is exactly why `newFixedThreadPool(n)` behaves as "exactly n threads, unbounded backlog," not "up to n, unbounded threads."

---

## Chapter 10 — Synchronization: Races, Locks, Atomics

### What a race condition is
Two threads read-modify-write shared state without coordination:
```java
int counter = 0;
Runnable inc = () -> counter++; // NOT atomic: read, +1, write = 3 separate steps
// Two threads doing this "simultaneously" can both read counter=5,
// both write counter=6 — one increment is silently lost.
```

### `synchronized` — the classic fix
```java
synchronized (lockObject) {
    counter++; // only one thread can be inside this block at a time
}
```
Guarantees **mutual exclusion** (one thread at a time) and **visibility** (changes are flushed to main memory so other threads see them) for the guarded block.

### `volatile` — visibility without exclusion
```java
volatile boolean isRunning = true;
```
Guarantees that reads/writes to this field are always visible across threads immediately (no thread caches a stale copy in a CPU register) — but does **not** make compound operations (`isRunning = !isRunning`) atomic. Use `volatile` for simple flags; use `synchronized`/Atomics for anything read-modify-write.

### `AtomicInteger` / Atomic classes — lock-free thread safety
```java
AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet(); // atomic, no explicit lock needed, generally faster than synchronized for simple counters
```

### Deadlock — the classic failure mode of locking
```java
// Thread A: synchronized(lockA) { synchronized(lockB) { ... } }
// Thread B: synchronized(lockB) { synchronized(lockA) { ... } }
// If both acquire their first lock simultaneously, each waits forever for the other's lock.
```
**Fix pattern:** always acquire multiple locks in a **consistent global order** across your whole codebase.

### Why this all matters even if you "just use ExecutorService"
`ExecutorService` solves *where code runs*, not *whether shared data is touched safely by multiple threads at once*. If two submitted tasks both mutate the same `HashMap` (not thread-safe) concurrently, you'll get a `ConcurrentModificationException` or silent corruption regardless of how nicely your thread pool is configured. This is a very common trap: developers think "I used ExecutorService, my code is thread-safe now" — pooling and synchronization are **orthogonal concerns**.

---

## Chapter 11 — Kotlin Coroutines: the modern layer

### What it is
A higher-level concurrency model built **on top of** everything above (still ultimately using threads/thread pools under the hood — Dispatchers wrap Executors), adding **structured concurrency**: tasks are tied to a `CoroutineScope`, which is tied to a lifecycle, so cancellation is automatic and leaks become far harder.

```kotlin
viewModelScope.launch(Dispatchers.IO) {           // background work, IO-optimized thread pool
    val data = repository.fetchFromNetwork()      // suspend function — doesn't block the thread
    withContext(Dispatchers.Main) {               // hop back to Main Thread
        _uiState.value = data
    }
}
```

### Why each Dispatcher exists (and maps to Chapter 8's thread pools)
- `Dispatchers.Main` → posts to the Main Looper — literally Chapter 5's Handler mechanism, wrapped.
- `Dispatchers.IO` → backed by a large, elastic thread pool (up to 64 threads) tuned for blocking I/O calls (network, disk, DB) — conceptually similar to `newCachedThreadPool()`.
- `Dispatchers.Default` → backed by a pool sized to CPU core count, for CPU-intensive work (sorting, parsing, image processing) — you don't want I/O-style unbounded threads competing for actual CPU cores.

### Why coroutines solve AsyncTask's exact problems (Chapter 7)
- **Lifecycle-aware**: `viewModelScope` auto-cancels all its coroutines when the ViewModel is cleared — no more "task finishes, tries to update dead view" crashes.
- **Cancellation that actually works**: cooperative cancellation checks (`isActive`, or automatic at suspension points) actually stop work, unlike AsyncTask's manual `isCancelled()` checking.
- **No implicit serial-by-default surprise**: you explicitly choose the dispatcher every time.

### `suspend` — why it's not "just async"
A `suspend fun` can **pause** without blocking the underlying thread — the thread is freed to do other work while waiting, and resumes the coroutine later (often on a different thread from the pool). This is fundamentally different from a blocking call sitting on a thread doing nothing but waiting.

---

## Chapter 12 — `WorkManager`: guaranteed deferred work

### What it is and why it exists
Everything above assumes the app process is alive. But what about "sync this data even if the app is killed, device reboots, or there's no network right now — but do it eventually, exactly once, respecting battery/network constraints"? That's not a threading problem, it's a **guaranteed execution** problem — `ExecutorService`/Coroutines don't survive process death; `WorkManager` persists the request to disk and the OS (`JobScheduler`/`AlarmManager` under the hood, depending on API level) resurrects it later.

```kotlin
val uploadRequest = OneTimeWorkRequestBuilder<UploadWorker>()
    .setConstraints(Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build())
    .build()
WorkManager.getInstance(context).enqueue(uploadRequest)
```

**Use it for**: "upload analytics eventually," "sync when back online," "compress this file overnight." **Don't use it for**: anything that needs to happen right now while the user is watching (use Coroutines/ExecutorService instead — WorkManager has scheduling latency by design).

---

## Chapter 13 — Real-World App: Photo Upload + Cache

Putting every chapter together in one realistic flow — a screen where the user picks a photo, the app resizes it, uploads it, and caches the result:

```kotlin
class UploadViewModel(private val repo: PhotoRepository) : ViewModel() {

    fun uploadPhoto(uri: Uri) {
        viewModelScope.launch(Dispatchers.Default) {         // Ch.11: CPU work → Default dispatcher
            val resized = resizeBitmap(uri)                  // CPU-heavy, off Main Thread

            withContext(Dispatchers.IO) {                     // Ch.11: I/O work → IO dispatcher
                repo.saveToLocalCache(resized)                // disk write
                val response = repo.uploadToServer(resized)   // network call

                withContext(Dispatchers.Main) {                // Ch.5: hop back to Main
                    _uploadState.value = UploadState.Success(response.url)
                }
            }
        }
    }
}

// Meanwhile, a legacy module still uses ExecutorService directly (Ch.8) for a
// dedicated sequential DB-write queue shared across the whole app:
object DbWriteQueue {
    private val executor = Executors.newSingleThreadExecutor()  // Ch.8: strict ordering
    fun enqueueWrite(record: Record) = executor.execute {
        synchronized(DbLock) { database.insert(record) }        // Ch.10: guard shared DB handle
    }
}

// And a background sync that must survive process death is scheduled separately:
WorkManager.getInstance(context).enqueue(                        // Ch.12: survives app death
    OneTimeWorkRequestBuilder<BackgroundSyncWorker>().build()
)
```

Notice how **none of these tools compete** — they solve different layers of the same problem: Coroutines for in-process async work tied to UI lifecycle, ExecutorService for a raw dedicated pool where you want manual control, `synchronized` for the shared resource inside that pool, WorkManager for anything that must outlive the process.

---

## Chapter 14 — Decision Tree

```mermaid
flowchart TD
    Start{What kind of work?} 
    Start -->|Must survive process death / run later, guaranteed| WM[WorkManager]
    Start -->|Needed now, tied to a screen's lifecycle| CO{Kotlin project?}
    CO -->|Yes| Coroutine[Coroutine + viewModelScope + correct Dispatcher]
    CO -->|No / Java legacy code| EX[ExecutorService]
    Start -->|Need strict sequential ordering of tasks, no lifecycle tie| SEQ{Need a Looper/queue semantics specifically?}
    SEQ -->|Yes| HT[HandlerThread]
    SEQ -->|No| SE[Executors.newSingleThreadExecutor]
    Start -->|One-off raw thread, no framework available at all| RT[Thread + Runnable - rare in real apps]
```

---

## Chapter 15 — Rapid-Fire Interview Q&A

**Q: Why can't you update UI from a background thread?**
A: Android's UI toolkit isn't thread-safe; `ViewRootImpl` explicitly checks the calling thread and throws `CalledFromWrongThreadException` to prevent races on view state.

**Q: What's an ANR and what causes it?**
A: "Application Not Responding" — the Main Thread is blocked (usually by I/O or heavy computation) for 5+ seconds and can't process input; the system offers to kill the app.

**Q: Difference between `Handler.post()` and `AsyncTask`?**
A: `Handler.post()` is the low-level primitive for enqueuing work onto a specific thread's Looper. `AsyncTask` was a higher-level (now deprecated) wrapper combining background execution + automatic Main-Thread callback, built on the same Handler/Looper mechanism, but with lifecycle and threading-model footguns.

**Q: `execute()` vs `submit()` on ExecutorService?**
A: `execute(Runnable)` is fire-and-forget, no return value. `submit(Runnable|Callable)` returns a `Future` you can use to get a result, check completion, or cancel.

**Q: corePoolSize vs maximumPoolSize?**
A: Core threads are kept alive even when idle and are the first ones used. Extra (non-core) threads up to `maximumPoolSize` are only spawned once the work queue is **full** — with an unbounded queue, `maximumPoolSize` is effectively never reached.

**Q: What's the danger of `newCachedThreadPool()`?**
A: Unbounded thread growth under sudden load — no ceiling means a burst of tasks can spawn thousands of threads and OOM the process.

**Q: `synchronized` vs `volatile`?**
A: `synchronized` gives mutual exclusion + visibility for a block of code (compound operations safe). `volatile` gives visibility only, for single reads/writes of one variable — not safe for read-modify-write sequences like `x++`.

**Q: What is structured concurrency (coroutines)?**
A: Every coroutine belongs to a `CoroutineScope` tied to a lifecycle owner; when that scope is cancelled (e.g. ViewModel cleared), all its child coroutines are automatically cancelled too — preventing leaks and dangling callbacks.

**Q: Dispatchers.IO vs Dispatchers.Default — why two?**
A: IO is a large, elastic pool meant for blocking calls (network/disk) that spend most time waiting, not computing. Default is sized to CPU core count, for CPU-bound work — mixing them would let blocking I/O tasks starve CPU-bound work of actual cores.

**Q: Why does WorkManager exist when we already have Coroutines/ExecutorService?**
A: Those don't survive process death or device reboot. WorkManager persists the work request and lets the OS resurrect and run it later, respecting constraints (network, charging, etc.) — for genuinely deferrable, guaranteed background work, not immediate in-session tasks.

**Q: Is a thread pool enough to make my code thread-safe?**
A: No — pooling controls *where* code runs; it says nothing about whether two tasks safely touch the same mutable object. You still need `synchronized`/Atomics/thread-safe collections for shared state, regardless of pooling.
