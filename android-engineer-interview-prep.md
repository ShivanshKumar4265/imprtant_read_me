# Android Engineer Interview Prep — Basic to Advanced (Scenario-Based)

> Use this the night before / morning of. Skim the **Fundamentals** section first (5 min), then read every question + hint once, out loud if you can. Don't memorize answers — memorize the *diagnostic path* (what tool you'd open, what class/API you'd reach for). That's what "engineer" answers sound like vs "developer" answers.

---

## 0. Developer vs Engineer — the mindset shift interviewers are testing for

A **developer** answer names the API: *"I'd use LiveData."*
An **engineer** answer explains the *system*: *"LiveData is lifecycle-aware so it won't leak the Activity or update a dead View, but it's not great for one-time events like navigation because it replays the last value on re-subscribe — so for that I'd use a Channel/SharedFlow with replay=0 instead."*

In every scenario question below, structure your spoken answer like this (takes 30–60 seconds, shows seniority):
1. **Restate the symptom** in your own words (shows you listened).
2. **Name the root cause category** — main thread blocking, lifecycle mismatch, memory leak, wrong threading, wrong data structure/API for the job.
3. **Name the tool you'd use to confirm it** — Profiler, LeakCanary, Layout Inspector, Perfetto/systrace, ANR trace, logcat, StrictMode.
4. **Give the fix**, and one trade-off of that fix.
5. If asked "how would you prevent this class of bug in future" — mention code review checklist / lint rule / architecture guardrail (e.g. "ban Context in ViewModel via lint," "enforce Result-wrapped repository calls").

This 5-step shape is your safety net for almost every question in this doc.

---

## 1. Fundamentals Quick Reference (skim, don't skip)

**Activity lifecycle (order matters):**
`onCreate → onStart → onResume` (visible+interactive) → `onPause` (partially obscured) → `onStop` (not visible) → `onDestroy`. `onRestart` fires between `onStop` and `onStart` when coming back. Config change (rotation, locale, etc.) = full destroy+recreate by default unless you handle it in the manifest (`android:configChanges`) — generally you should *not* do that; let the system recreate and survive it with ViewModel + SavedStateHandle instead.

**Fragment lifecycle (superset, trickier):**
`onAttach → onCreate → onCreateView → onViewCreated → onStart → onResume → onPause → onStop → onDestroyView → onDestroy → onDetach`. Key trap: the Fragment object can outlive its View (`onDestroyView` happens on back-stack, but Fragment isn't destroyed). Always use `viewLifecycleOwner` for LiveData/Flow collection inside a Fragment, never the Fragment itself, or you'll leak/crash.

**View draw pipeline:** `onMeasure → onLayout → onDraw`. Anything allocating objects here (new Paint, new Rect, autoboxing) causes GC churn during scroll → jank.

**Four app components:** Activity (UI screen), Service (background work, no UI), BroadcastReceiver (system/app-wide events), ContentProvider (structured data sharing across process boundary).

**Process priority (who gets killed first when memory is low):** Foreground (visible+active) > Visible > Service (started) > Cached/Background. Background processes are killed with **no callback guarantee** — don't rely on `onDestroy` for critical cleanup; use it for best-effort only.

**Task & back stack:** `standard` (default, new instance every time) → `singleTop` (reuse if on top, calls `onNewIntent`) → `singleTask` (reuse anywhere in task, clears above it) → `singleInstance` (own separate task). Most "why did my Activity launch twice / lose state" bugs trace back to launch mode misconfig.

---

## 2. Scenario Questions — Category A: Activity & Fragment Lifecycle

1. **User rotates the screen while a network call is in flight; the success callback later crashes with a NullPointerException or updates a stale screen.**
   *Hint:* Rotation destroys+recreates the Activity by default; the old Activity/View is gone but the callback closure still references it → leak or crash. Fix: move the call into a `ViewModel` (survives config change) using `viewModelScope`; expose result via `StateFlow`/`LiveData`; UI just observes, doesn't own the call.

2. **Why is `setRetainInstance(true)` considered legacy, and what replaced it?**
   *Hint:* ViewModel + ViewModelProvider does the same "survive config change" job but is lifecycle-scoped properly and works with SavedStateHandle for process-death recovery; retained fragments had messy interactions with the fragment back stack.

3. **User backs out of FragmentB to FragmentA and the scroll position/form input is gone.**
   *Hint:* Check whether FragmentA's View was destroyed (it was — `onDestroyView` runs when not on top depending on backstack impl) vs whether state was hoisted. Fix: hold state in a ViewModel scoped appropriately (`by viewModels()` vs `by activityViewModels()` vs nav-graph-scoped), not in the View itself; for scroll position specifically, `onSaveInstanceState`/`LayoutManager.onSaveInstanceState()` or ViewModel-held index.

4. **Crash log: "Fragment X not attached to a context" or "ViewLifecycleOwner ... is destroyed" after an async callback returns.**
   *Hint:* A coroutine/callback launched before `onDestroyView` completed after the View was torn down. Fix: use `viewLifecycleOwner.lifecycleScope` (not `lifecycleScope` off the Fragment) so the coroutine is cancelled automatically at `onDestroyView`; or guard with `isAdded`/`view != null` checks.

5. **`TransactionTooLargeException` crash on some devices when returning to the app.**
   *Hint:* `onSaveInstanceState` Bundle exceeded the Binder transaction size limit (~1MB) — usually from stuffing large lists/bitmaps into the Bundle. Fix: don't persist large objects in instance state; use ViewModel for in-memory large data, only persist small identifiers/keys in the Bundle.

6. **Activity appears to call `onCreate` twice unexpectedly when launched from a notification.**
   *Hint:* Likely wrong `launchMode`/missing `singleTop` + not handling `onNewIntent`, or PendingIntent flags creating a new task stack. Check manifest launch mode and whether `FLAG_ACTIVITY_SINGLE_TOP`/`onNewIntent` is implemented.

7. **QA reports the Activity restarts on every rotation and loses unsaved typed text in an EditText.**
   *Hint:* Default behavior is correct (destroy/recreate) — the bug is state not being restored, not the restart itself. EditText inside a layout with a stable `android:id` auto-restores via View's own `onSaveInstanceState` — check for duplicate IDs or dynamically-added views without IDs (those don't auto-restore).

8. **LeakCanary flags an Activity leak with a static field or Handler in the reference chain.**
   *Hint:* Static fields, singletons, or anonymous inner classes (Handler, Runnable, Listener) implicitly hold an outer-class reference to the Activity. Fix: use `applicationContext` in singletons, `WeakReference` for callbacks, remove Handler callbacks in `onDestroy`/`onDestroyView`.

9. **Two fragments appear stacked/overlapping in the same container after rapid navigation taps.**
   *Hint:* Fragment transactions not guarded against double-commit (user double-tapped before the first transaction completed) or `addToBackStack` mismanagement. Fix: debounce navigation clicks, use Navigation Component (handles this), or check `isStateSaved()`/single-click guards.

10. **App shows ANR dialog right at launch.**
    *Hint:* Heavy synchronous work in `Application.onCreate()` or `Activity.onCreate()` — DB init, disk reads, reflection-heavy DI setup. Confirm via the ANR trace file (main thread stack at time of freeze) or Perfetto. Fix: defer non-critical init with `App Startup` library / lazy singletons, move I/O off main thread, consider `SplashScreen` API to mask remaining latency.

---

## 3. Category B: Views, Custom Views, RecyclerView & Layouts

11. **RecyclerView scrolling is janky in a feed full of images.**
    *Hint:* Diagnose with GPU Rendering Profiler / Perfetto to see which phase (measure/layout/draw) exceeds 16ms. Common causes: no `ViewHolder` reuse pattern misuse, image lib re-decoding full-res bitmaps instead of downsampling to target `ImageView` size, no placeholder causing layout jumps, overdraw from nested backgrounds. Fix: `Glide`/`Coil` with proper `override()`/size targeting, `setHasFixedSize(true)` when applicable, flatten view hierarchy, enable "Debug GPU Overdraw."

12. **After `notifyDataSetChanged()`, checkboxes/selection state show on the wrong rows during fast scroll.**
    *Hint:* Classic ViewHolder-recycling bug — `onBindViewHolder` isn't resetting every field, so recycled views carry stale state. Fix: bind ALL relevant fields unconditionally (including "off" states), use stable IDs (`setHasStableIds` + override `getItemId`), and prefer `DiffUtil` over blanket `notifyDataSetChanged()`.

13. **Custom View causes dropped frames only on certain screens.**
    *Hint:* Profile with Perfetto/systrace — look for allocations inside `onDraw` (new Paint/Path/Rect per frame → GC pressure). Fix: pre-allocate Paint/Path objects in constructor or `onSizeChanged`, avoid `Canvas.clipPath` on older API levels (slow), consider `View.setLayerType(LAYER_TYPE_HARDWARE)` for static complex content.

14. **Deeply nested ConstraintLayout/LinearLayout combo causes slow layout pass on a settings screen.**
    *Hint:* Use Layout Inspector to view the hierarchy depth; each nested `wrap_content`+`LinearLayout weight` pass can trigger double-measure. Fix: flatten with a single `ConstraintLayout` using chains/barriers instead of nested LinearLayouts; check `layout_weight` usage (0dp+weight is fine, but wrap_content+weight is expensive).

15. **A RecyclerView item briefly shows the previous item's image before the new one loads during fast scroll.**
    *Hint:* Image loader is async but the ViewHolder isn't cleared for the row's new bind. Fix: call `.clear(imageView)` / set a placeholder before triggering the new load, tag requests with a "request id" matching current position to ignore stale callbacks.

16. **ANR/jank traced to `onBindViewHolder` doing file or DB reads.**
    *Hint:* `onBindViewHolder` must be cheap and synchronous-safe — no I/O. Fix: pre-fetch/cache data in the adapter's backing list (Paging3 + Room Flow), or do async load keyed by position with cancellation on rebind.

17. **Two sibling views overlap unexpectedly on smaller screens only.**
    *Hint:* `wrap_content` combined with fixed `dp` margins doesn't scale; check density buckets and use `ConstraintLayout` guidelines/percentage dimensions instead of hardcoded margins, verify with multiple `Layout Inspector`/preview configs.

18. **App needs to support phones, foldables and tablets with one layout system.**
    *Hint:* Use `ConstraintLayout` with guideline percentages, resource qualifiers (`sw600dp`), `WindowSizeClass` API for responsive breakpoints instead of raw screen width checks.

19. **Design a RecyclerView adapter that mixes headers, items, and ads in one list.**
    *Hint:* Single adapter with `getItemViewType()` returning different types (or sealed class of UI models), separate ViewHolder per type; alternative: `ConcatAdapter` to compose independent adapters (headers/items/footer) cleanly.

20. **Implement swipe-to-delete with an "Undo" Snackbar, without permanently losing data on a mis-swipe.**
    *Hint:* `ItemTouchHelper.SimpleCallback` for the swipe gesture; on swipe, remove from the adapter list optimistically + show Snackbar with an action to restore; only commit the delete to the DB/repo after the Snackbar times out (`addCallback`/`dismiss` listener), not immediately.

21. **A RecyclerView inside a NestedScrollView/another RecyclerView causes scroll conflicts and janky nested scrolling.**
    *Hint:* Nested scrolling containers fight over touch events. Fix: prefer a single scrolling container — use one RecyclerView with multiple view types instead of nesting scrollables; if unavoidable, correctly implement `NestedScrollingChild`/`Parent` and disable nested scroll on inner list (`setNestedScrollingEnabled(false)`) with caution.

22. **Collapsing Toolbar with a large header image causes jank while scrolling.**
    *Hint:* Check if the header image is oversized/undownsampled and the parallax redraw is happening on every scroll pixel. Fix: preload correctly sized bitmap, cache the scaled bitmap, use `CoordinatorLayout` behaviors correctly rather than manual scroll listeners doing heavy work per pixel.

23. **How do you detect and fix GPU overdraw in a screen with many overlapping backgrounds?**
    *Hint:* Enable "Debug GPU Overdraw" in Developer Options — red areas = 4x+ overdraw. Fix: remove redundant `background` attributes on parent+child views that fully overlap, flatten hierarchy, use `clipRect`/`quickReject` in custom drawing.

24. **Keyboard opening pushes the layout awkwardly / content jumps behind the IME.**
    *Hint:* Set `android:windowSoftInputMode="adjustResize"` (or handle with `WindowInsets`/`ime()` insets in newer edge-to-edge APIs) at the Activity level; for Compose, use `imePadding()`.

25. **Implement a shimmer/skeleton loading list without hurting scroll performance.**
    *Hint:* Avoid re-triggering shimmer animation invalidations per-row independently (each doing its own `invalidate()` loop); use a single shared animator/ValueAnimator driving all skeleton views, or a lightweight shimmer library that batches redraws, and swap to real content via DiffUtil once loaded rather than replacing adapters.

---

## 4. Category C: Jetpack Compose

26. **A Compose search screen recomposes the entire list on every keystroke, causing lag.**
    *Hint:* Likely the whole screen is one composable reading the text state directly, so any state change recomposes everything below it. Fix: hoist state narrowly, use `derivedStateOf` for computed values, split into smaller composables so only the text field's composable recomposes, use `remember` to avoid recreating lambdas/objects.

27. **`LazyColumn` scrolling is janky in Compose with complex item composables.**
    *Hint:* Provide a stable `key` per item in `items(items, key = { it.id })` so Compose can diff correctly instead of rebuilding; keep item composables light (avoid heavy Modifier chains/allocations per item); check with Layout Inspector's recomposition counts or Compose Compiler metrics report.

28. **Design state hoisting for a multi-field form with cross-field validation.**
    *Hint:* Single source of truth (a data class in a ViewModel or `remember { mutableStateOf(FormState()) }` for local-only), each field composable is "dumb" (value + onValueChange lambda), validation logic lives above/in ViewModel and produces error states passed down — avoids each field owning its own untracked state.

29. **A network call is triggered directly inside a composable's body and fires repeatedly on every recomposition.**
    *Hint:* Side effects don't belong in the composable body — it can run many times. Fix: wrap in `LaunchedEffect(key)` so it only re-runs when the key changes; for cleanup, use `DisposableEffect`.

30. **Need to embed a Compose screen inside an existing View-based Fragment (and vice versa) during a gradual migration.**
    *Hint:* `ComposeView` inside a Fragment's layout for Compose-in-View; `AndroidView` composable to embed a legacy View/ViewGroup inside Compose. Watch for lifecycle/ViewModel scoping mismatches and theming (must wrap `ComposeView` content in your app's `MaterialTheme`).

31. **Passing a lambda into a child composable causes it to recompose even when nothing visibly changed.**
    *Hint:* A new lambda instance is created every parent recomposition unless it's a stable reference; wrap with `remember { }` or hoist the lambda to a stable object/class, or use method references. Also check that data classes passed as params are truly `@Stable`/`@Immutable`.

32. **How do you actually measure and prove a recomposition problem instead of guessing?**
    *Hint:* Layout Inspector's "recomposition counts" overlay in Android Studio; enable Compose Compiler reports (`metrics`/`reports` Gradle flags) to see which composables are skippable/restartable and which aren't; add `Modifier.composed { ... }` debug logging as a last resort.

33. **A deeply nested composable reads an unexpected theme/value because of `CompositionLocal` misuse.**
    *Hint:* `CompositionLocalProvider` values are scoped to the composition subtree — if a value was overridden higher up (e.g. in a preview or a nested provider) it silently propagates down. Fix: trace `CompositionLocal.current` usages, prefer explicit parameter passing for anything business-logic-related; reserve CompositionLocal for truly cross-cutting concerns (theme, layout direction).

---

## 5. Category D: Services, Broadcasts, ContentProvider, WorkManager

34. **A music playback Service gets killed when the app is backgrounded.**
    *Hint:* Regular (background) Services are killable by the system and heavily restricted on Android 8+. Fix: run as a **foreground service** with a persistent notification (`startForeground()`), request the `FOREGROUND_SERVICE`/media-type permission as required by target SDK.

35. **Design periodic background sync that respects Doze mode / App Standby and doesn't drain battery.**
    *Hint:* Use `WorkManager` with `PeriodicWorkRequest` + `Constraints` (network type, battery not low, charging); it internally handles Doze-compliant scheduling (JobScheduler/AlarmManager under the hood) so you don't fight the OS.

36. **A `BroadcastReceiver` registered for `CONNECTIVITY_ACTION` in the manifest stops firing on Android 7+.**
    *Hint:* Most implicit broadcasts were restricted starting Android 7/8 for battery reasons. Fix: register the receiver dynamically at runtime (`registerReceiver` in a running component) instead of the manifest, or better, use `ConnectivityManager.NetworkCallback` for connectivity specifically.

37. **A large file upload needs to survive the user leaving the app or the process dying.**
    *Hint:* `WorkManager` with `OneTimeWorkRequest`, mark as `setExpedited()` for near-immediate execution with a fallback, guaranteed to persist and retry across process death/reboot (`ExistingWorkPolicy` + `BackoffPolicy` for retries).

38. **Two separate apps need to securely share structured data (e.g. contacts-like data).**
    *Hint:* `ContentProvider` with defined URI authority, `permission`/`grantUriPermissions` for controlled access; for simple file sharing (not structured data), `FileProvider` is the lighter-weight standard tool.

39. **Design a bound Service architecture for a music player controlled by both the app's Activity and a home-screen widget.**
    *Hint:* `Service` with a `Binder` interface for in-process Activity binding (`bindService`); for the widget (different process/no persistent connection), communicate via `PendingIntent`s/broadcasts or a `MediaSessionCompat` (the standard pattern for media apps — also gives you lock-screen controls, Bluetooth media buttons, Assistant integration for free).

40. **`IntentService` is deprecated — what do you replace it with, and how do you choose?**
    *Hint:* For deferrable background work → `WorkManager`. For work that must run now while app is in foreground → a coroutine in `viewModelScope`/`lifecycleScope`. For continuous foreground work (media, location, fitness tracking) → a foreground `Service`.

41. **An exact-time reminder alarm doesn't fire reliably on Android 12+.**
    *Hint:* Exact alarms now require the `SCHEDULE_EXACT_ALARM` permission (or `USE_EXACT_ALARM` for qualifying apps) and users can revoke it; use `AlarmManager.setExactAndAllowWhileIdle()` and check `canScheduleExactAlarms()`, with a graceful inexact fallback (`WorkManager`) if denied.

42. **A push notification's data payload needs to trigger background processing even when the app is fully closed.**
    *Hint:* Use an FCM **data message** (not just a notification message) so `onMessageReceived()` in your `FirebaseMessagingService` always runs; keep the handling fast (schedule `WorkManager` for anything heavy) since FCM delivery in the background has limited execution time.

43. **Continuous GPS location tracking for a fitness app is draining battery fast.**
    *Hint:* Use the Fused Location Provider with an appropriately coarse `Priority` and `setMinUpdateIntervalMillis`/batching (`setMaxUpdateDelayMillis`) instead of high-frequency raw GPS polling; move periodic non-realtime location sync to `WorkManager` with battery/charging constraints; stop updates immediately when not needed (`removeLocationUpdates` in `onPause`/`onStop`).

---

## 6. Category E: Threading, Coroutines & Concurrency

44. **`NetworkOnMainThreadException` crash.**
    *Hint:* Blocking network/disk call executed directly on the main thread. Fix: wrap in `withContext(Dispatchers.IO) { ... }` inside a coroutine, or use Retrofit's built-in `suspend fun` support which is already main-safe.

45. **A coroutine started in an Activity for a network call keeps running (and eventually crashes) after the Activity is destroyed.**
    *Hint:* Wrong scope was used (e.g. `GlobalScope` or a custom un-cancelled scope). Fix: use `lifecycleScope`/`viewModelScope` — structured concurrency means the coroutine is auto-cancelled when the scope's owner is destroyed.

46. **Two coroutines update the same `StateFlow`/`LiveData` concurrently, causing inconsistent/flickering UI state.**
    *Hint:* Classic race condition on shared mutable state. Fix: funnel updates through a single sequential source (e.g. a `Mutex` around the critical section, or restructure so state updates happen via a single reducer/`MutableStateFlow.update { }` which is atomic, rather than multiple writers).

47. **App hangs/deadlocks after calling `runBlocking` inside a function that's already called from the main thread.**
    *Hint:* `runBlocking` blocks the calling thread until completion — nesting it on the main thread while something inside needs the main thread too = deadlock. Fix: never use `runBlocking` in production Android code paths that touch main thread; use proper `suspend` functions and structured scopes instead.

48. **Need to call three independent APIs in parallel and combine their results before updating the UI.**
    *Hint:* Launch each with `async { }` inside a `coroutineScope { }`, then `awaitAll()` or destructure the three `Deferred` results — this runs them concurrently rather than sequentially awaiting one after another.

49. **An exception thrown inside a coroutine crashes the whole app instead of being handled gracefully.**
    *Hint:* Uncaught exceptions in a coroutine propagate up and can cancel the parent scope / crash the app. Fix: wrap risky work in `try/catch` inside the coroutine, or install a `CoroutineExceptionHandler` on the scope; use `supervisorScope` when one child's failure shouldn't cancel siblings.

50. **When would you choose `Flow` over `LiveData`, and vice versa?**
    *Hint:* `LiveData` is simpler, lifecycle-aware out of the box, great for UI-facing "current state." `Flow`/`StateFlow` is more powerful (operators like `map`/`debounce`/`combine`, testable without Android framework, works outside Android). Modern recommendation: `Flow`/`StateFlow` in ViewModel/domain layer, expose as `LiveData` only if the View layer specifically needs it (or just collect Flow with `repeatOnLifecycle`).

51. **Search-as-you-type is firing an API call on every keystroke, overwhelming the backend.**
    *Hint:* Convert the text input into a `Flow`, apply `.debounce(300)` and `.distinctUntilChanged()` before mapping to the network call (`flatMapLatest` so a new keystroke cancels the in-flight previous search).

52. **When do you use `SharedFlow` vs `StateFlow` vs a plain `Channel`?**
    *Hint:* `StateFlow` = always has a current value, conflates (only latest matters) — good for UI state. `SharedFlow` (replay=0) = good for one-time events like navigation/toasts that shouldn't replay. `Channel` = single-consumer, FIFO, good for a work queue between producer/consumer coroutines.

53. **Heavy bitmap resizing/image processing on `Dispatchers.IO` is causing thread pool starvation for actual network/disk calls.**
    *Hint:* `Dispatchers.IO` is meant for blocking I/O (large, elastic thread pool), not CPU-bound work. Fix: use `Dispatchers.Default` (sized to CPU cores) for CPU-heavy work like image processing/parsing/sorting.

54. **ANR traced to a Room DB query called directly (blocking) on the main thread.**
    *Hint:* Fix at the DAO level — make DAO functions `suspend fun` (Room dispatches off main automatically) or return `Flow`/`LiveData` for reactive queries; also enable `allowMainThreadQueries()` = false (default) so this fails fast in debug builds instead of silently janking in release.

55. **A long-running coroutine (e.g. a big file processing loop) needs to be cancellable, and cleanup must still run on cancellation.**
    *Hint:* Cancellation is cooperative — check `isActive`/call `ensureActive()` periodically inside CPU-bound loops so cancellation actually takes effect. For cleanup that must run even during cancellation (closing a file handle), wrap it in `withContext(NonCancellable) { }` inside a `finally` block.

---

## 7. Category F: Memory Management & Performance

56. **App crashes with `OutOfMemoryError` after the user browses a large image gallery for a while.**
    *Hint:* Full-resolution bitmaps decoded at device-screen size (or larger) without downsampling, plus no bitmap pooling/recycling. Fix: let an image library (Glide/Coil) manage decode-size-to-target-view and memory/disk caching (they handle `inBitmap` reuse and `RGB_565` where alpha isn't needed); never manually `BitmapFactory.decodeFile` at full res into a small ImageView.

57. **Walk through how you'd actually use LeakCanary to find and fix a leak.**
    *Hint:* LeakCanary auto-detects retained objects after GC, dumps the heap, and shows the **reference chain** (path from GC Root to the leaked object) — read that chain to find which object is holding on (static field / anonymous listener / Handler). Fix at the root of the chain, not the leaked object itself.

58. **Cold start time is 3+ seconds on a mid-range device.**
    *Hint:* Profile with Android Studio's "App Startup" trace or Perfetto. Common causes: heavy `Application.onCreate()` (multiple SDK inits, DI graph building via reflection), synchronous disk reads. Fix: `App Startup` library to sequence/parallelize initializers, defer non-critical SDK init, adopt **Baseline Profiles** (precompile hot-path bytecode with AOT instead of JIT-warming on every user's first runs), use the official `SplashScreen` API.

59. **APK size needs to shrink significantly before a release.**
    *Hint:* Enable R8 (code shrinking/obfuscation) + resource shrinking in `build.gradle`; ship as an **Android App Bundle** (Play delivers only the device-specific resources/ABI, not a universal APK); convert PNGs to WebP; audit for duplicate/unused libraries; use vector drawables instead of multiple density PNGs.

60. **Perfetto/systrace shows a 40ms main-thread frame during a specific screen transition.**
    *Hint:* Anything over ~16ms (60fps budget) on the main thread causes a dropped frame. Drill into the trace to see which method dominates that slice — often inflate/measure/layout of a heavy view, or a synchronous disk read (SharedPreferences.commit, DB call) hiding in an unexpected place.

61. **A singleton object holds a static reference to a Context and causes every Activity that touched it to leak.**
    *Hint:* Fix by storing `context.applicationContext` in the singleton instead of the Activity context (Application context lives for the process lifetime so it's safe to hold statically), or better, inject dependencies rather than reaching for a raw static singleton.

62. **Scroll stutter traced to frequent GC pauses rather than a specific slow method.**
    *Hint:* Look for allocation hot paths — autoboxing in tight loops, creating new objects (Paint/Rect/Formatter/DateFormat) inside `onBindViewHolder`/`onDraw` every frame. Fix: hoist allocations out of hot paths (reuse/pre-allocate), use `Profiler`'s "Allocation" tracking to confirm the source.

63. **Users report unusual battery drain specifically from your app in Play Console vitals.**
    *Hint:* Use **Battery Historian** (or `adb shell dumpsys batterystats`) to find wake locks not released, excessive wakeups/alarms, or a background service not properly stopping. Fix: always pair `acquire()`/`release()` (ideally with a timeout as a safety net), migrate polling/alarms to WorkManager with proper constraints.

64. **How do you read an ANR trace to find the actual culprit method?**
    *Hint:* The ANR trace (`traces.txt`, or Play Console's ANR report) shows the main thread's stack at the moment of the freeze — look at the top frames for what the main thread was blocked on (lock wait, Binder call, I/O). Cross-reference with `StrictMode` (enabled in debug builds) which flags disk/network-on-main-thread violations proactively before they become production ANRs.

65. **A `Handler.postDelayed` callback set up in a Fragment keeps a leaked reference after the Fragment is destroyed.**
    *Hint:* The posted `Runnable` holds an implicit reference to the enclosing Fragment/View until it fires or is removed. Fix: call `handler.removeCallbacksAndMessages(null)` in `onDestroyView`, or better, use `viewLifecycleOwner.lifecycleScope.launch { delay(...) ; ... }` which auto-cancels.

---

## 8. Category G: Architecture — MVVM, MVI, DI, Clean Architecture, Modularization

66. **Design an MVVM login screen with field validation and an API call.**
    *Hint:* `View` (Activity/Fragment/Compose) only renders state and forwards user events; `ViewModel` holds `UiState` (loading/success/error), validates input, calls the `Repository` via a coroutine, exposes state as `StateFlow`; `Repository` abstracts the actual network/data source so the ViewModel isn't coupled to Retrofit directly.

67. **When would you pick MVI over MVVM for a complex screen?**
    *Hint:* MVI enforces a single immutable `State` + unidirectional data flow (Intent → Reducer → new State), which makes complex state machines (many interacting flags/loading states) more predictable and easier to test/debug (time-travel-able) than several independent LiveData fields in MVVM — at the cost of more boilerplate for simple screens.

68. **Explain Hilt scoping: why would a dependency be bound at `@Singleton` vs `@ActivityScoped` vs a ViewModel-scoped component.**
    *Hint:* `@Singleton` (SingletonComponent) = lives as long as the app process (e.g. Retrofit client, DB instance — expensive to create, safe to share). `@ActivityScoped`/ViewModel-scoped = tied to a shorter-lived owner, recreated per instance (e.g. something holding UI-specific transient state) — over-scoping to Singleton for things that should be short-lived is a common source of stale-data bugs.

69. **Design a Repository that combines a local Room cache with a remote API and always returns a single consistent source of truth.**
    *Hint:* "Single source of truth" pattern: Repository exposes a `Flow` reading from Room; a background refresh (triggered on demand or periodically) fetches from network and writes results into Room; the UI only ever observes Room's Flow, never the network response directly — this makes offline support and consistency almost free.

70. **Why modularize a large app into `:app`, `:core`, `:feature-x`, `:data` modules instead of one big module?**
    *Hint:* Faster incremental builds (Gradle only rebuilds/tests changed modules and their dependents), enforced dependency direction (feature modules can't accidentally depend on each other, only on `:core`/`:data`), clearer ownership boundaries for large teams, enables dynamic feature delivery.

71. **A one-time event (show a Toast, navigate to another screen) fires again unexpectedly after rotation when using plain LiveData.**
    *Hint:* LiveData replays its last value to new observers (which happens again after recreation on rotation). Fix: use an event wrapper (`SingleLiveEvent`) or better, model one-time events as a `Channel`/`SharedFlow(replay = 0)` collected via `repeatOnLifecycle`, which doesn't replay stale events.

72. **How do you unit test a ViewModel that launches coroutines?**
    *Hint:* Inject a `TestDispatcher` (e.g. `StandardTestDispatcher`) in place of `Dispatchers.Main`/`IO` via a dispatcher-provider abstraction; use `runTest { }` from `kotlinx-coroutines-test` to run coroutines synchronously/virtual-time in the test; use `Turbine` to collect and assert `Flow`/`StateFlow` emissions cleanly.

73. **Why bother with Clean Architecture's domain/data/presentation split for a "simple" app?**
    *Hint:* Domain layer (plain Kotlin use cases/models) has zero Android framework dependency → trivially unit-testable and reusable; data layer isolates the actual source (Retrofit/Room) so it can be swapped without touching business logic; presentation only knows about domain models, not raw API/DB models — reduces blast radius when an API contract changes.

74. **Two sibling Fragments in the same Activity need to share and react to the same state (e.g. a shopping cart).**
    *Hint:* Use `by activityViewModels()` in both Fragments to share one ViewModel instance scoped to the Activity, instead of passing data through `setFragmentResultListener`/arguments repeatedly for ongoing shared state (fragment result APIs are better suited to one-off results, not continuously shared state).

75. **Design an offline-first architecture where users can keep working with no network and changes sync later.**
    *Hint:* Room as the local single source of truth the UI always reads from; local writes happen immediately (optimistic) and are queued (e.g. a "pending sync" flag/table); `WorkManager` with network constraints drains the queue when connectivity returns; need a conflict-resolution strategy (last-write-wins, server-wins, or merge) for concurrent edits.

---

## 9. Category H: Networking, Data Persistence, Room & DataStore

76. **API calls silently fail on flaky mobile networks with no useful error to the user.**
    *Hint:* Configure OkHttp with sane `connectTimeout`/`readTimeout`, add a retry/backoff interceptor for transient failures, surface typed errors (wrap Retrofit calls in a `Result`/sealed `ApiResult` so the UI can distinguish "no network" vs "server error" vs "parse error" and show the right message.

77. **Access tokens expire mid-session; every API call after that returns 401 until the user manually re-logs-in.**
    *Hint:* Implement an OkHttp `Authenticator` (not just an Interceptor) that intercepts the 401, performs a token refresh call, retries the original request transparently, and only forces re-login if the refresh itself fails.

78. **A Room-backed app crashes with `IllegalStateException: Migration didn't properly handle` after an update that changed the schema.**
    *Hint:* A new column/table was added without a corresponding `Migration` object, or `fallbackToDestructiveMigration()` was relied on (which wipes user data — bad in production). Fix: always write explicit `Migration(oldVersion, newVersion)` objects with the exact SQL diff, and test migrations with Room's `MigrationTestHelper`.

79. **A Room query listing thousands of rows is slow and also causes UI list-loading jank.**
    *Hint:* Check for missing `@Index` on frequently filtered/sorted columns; more importantly, don't load thousands of rows into memory at once — use the **Paging 3** library (`PagingSource`/Room's built-in Paging integration) to load data in windows as the user scrolls.

80. **How and why would you implement certificate pinning?**
    *Hint:* `OkHttp`'s `CertificatePinner` pins the expected server certificate's public key hash so the app rejects connections even if a rogue/compromised CA issues a fraudulent cert for your domain (defends against MITM attacks on public wifi) — trade-off: pins must be updated before certs rotate or you lock users out, so plan a pin-rotation strategy.

81. **Design a caching strategy so the app doesn't re-download the same images/API responses repeatedly, without going stale forever.**
    *Hint:* Let OkHttp's HTTP cache honor server `Cache-Control`/`ETag` headers for API responses (conditional GETs save bandwidth even when re-fetching); image libraries (Glide/Coil) already maintain their own memory+disk LRU cache keyed by URL+transformation — just make sure cache keys account for any dynamic query params that shouldn't bust the cache unnecessarily.

82. **Migrating from `SharedPreferences` to `DataStore` — why, and what's the migration path?**
    *Hint:* `SharedPreferences` is synchronous (can jank main thread) and not type-safe/transactional; `DataStore` (Preferences or Proto) is coroutine/Flow-based, async, and handles data consistency better. Jetpack provides a `SharedPreferencesMigration` helper to migrate existing keys automatically on first DataStore access.

83. **Two coroutines write to the same Room table concurrently and the data ends up inconsistent.**
    *Hint:* Wrap the multi-step read-modify-write in a `@Transaction`-annotated DAO method (Room/SQLite ensures atomicity), rather than doing separate DAO calls from different coroutines that can interleave.

84. **Design pagination that needs to merge network results into the local DB.**
    *Hint:* Paging 3's `RemoteMediator` — pages are fetched from network, written into Room, and the UI's `PagingSource` reads purely from Room; this keeps a single source of truth while still supporting network-backed infinite scroll and works offline for already-fetched pages.

85. **A flaky network causes the same POST request (e.g. "place order") to be sent twice, creating a duplicate.**
    *Hint:* Idempotency — generate a unique client-side request/idempotency key per logical action and send it in a header; server dedupes on that key. Client-side, also guard against double-submit by disabling the trigger button/debouncing until the in-flight call resolves.

---

## 10. Category I: Testing, Debugging & Tooling

86. **Unit test a ViewModel that exposes `LiveData` and the test fails with "no Looper" or values never emit.**
    *Hint:* Add `InstantTaskExecutorRule` to force LiveData to execute synchronously in tests instead of relying on the main-thread scheduler that doesn't exist in a plain JVM unit test.

87. **An Espresso UI test is flaky around an async network call finishing.**
    *Hint:* Don't use raw `Thread.sleep`; register an `IdlingResource` (or use `IdlingRegistry` with a countdown/counting idling resource) tied to the actual async operation so Espresso automatically waits for it to finish before proceeding.

88. **A crash only reproduces on a specific OEM device (e.g. certain Samsung models) in production, never in-house.**
    *Hint:* Pull the stack trace/device info from Firebase Crashlytics (OEM, OS version, memory state); OEM skins sometimes patch AOSP behavior differently (background restrictions, notification channels) — check Play Console's Android vitals for device-specific ANR/crash clustering, and if possible get remote access via Firebase Test Lab's physical device farm to reproduce.

89. **How does `StrictMode` help catch bugs before they reach production?**
    *Hint:* Enabled in debug builds, it flags main-thread disk reads/writes, network calls, and leaked `Closeable`s/Activities in real time (logcat warning or crash-on-violation mode) — catches exactly the class of bugs (accidental main-thread I/O) that later show up as ANRs in production.

90. **CI keeps reporting flaky instrumented tests that pass locally.**
    *Hint:* Usually timing/animation-related — disable animations on CI emulators (`adb shell settings put global window_animation_scale 0` etc.), ensure tests use proper `IdlingResource`/`runTest` synchronization instead of sleeps, and isolate test data (don't share mutable state/DB across tests).

91. **Walk through using Android Studio Profiler to diagnose a screen that's slow and memory-hungry.**
    *Hint:* CPU tab — record a trace during the slow interaction, look for the widest/most frequent stack frames (System Trace for main-thread-blocking, Callstack Sample for hot methods); Memory tab — watch for a sawtooth-that-never-drops pattern (leak) vs normal sawtooth (healthy GC), take a heap dump and sort by "retained size" to find the big offenders.

92. **Two views appear visually overlapping but you can't tell why from the XML alone.**
    *Hint:* Use Layout Inspector's live 3D view hierarchy at runtime — it shows actual measured bounds/margins as rendered on the device, which often reveals a margin/padding computed differently than expected (e.g. from a style or theme override).

93. **A bug only appears after the user leaves the app for a while and comes back (process death), never during normal dev testing.**
    *Hint:* Enable "Don't keep activities" in Developer Options to force process death on every background, then reproduce — this simulates real-world low-memory kills that dev testing (where the process usually survives) misses; verify state restoration via `SavedStateHandle`/`onSaveInstanceState`.

---

## 11. Category J: Security & Permissions

94. **Design runtime permission handling for camera access that doesn't annoy or confuse users.**
    *Hint:* Check `shouldShowRequestPermissionRationale()` to show an explanation only when appropriate (not on first-ever ask); handle three outcomes distinctly — granted, denied (can ask again), permanently denied ("don't ask again" — direct user to app settings); use the `ActivityResultContracts.RequestPermission()` API, not the deprecated `onRequestPermissionsResult`.

95. **Where do you store an auth token so it survives app restarts but isn't easily readable if the device is rooted/compromised?**
    *Hint:* `EncryptedSharedPreferences` (Jetpack Security library) backed by the Android **Keystore** — keys never leave secure hardware where supported; avoid plain `SharedPreferences` or hardcoded strings for anything sensitive.

96. **How do you make it harder to reverse-engineer your APK, and what are the real limits of that?**
    *Hint:* R8/ProGuard for code shrinking+obfuscation, resource obfuscation, integrity checks (Play Integrity API) to detect tampering/rooted devices at runtime. Be honest in the interview: none of this is unbreakable against a determined attacker with a decompiler — it raises the cost/deters casual reverse engineering, it's not encryption.

97. **A deep link (`myapp://reset-password?token=...`) can be triggered by any other app on the device — how do you prevent intent hijacking/data leakage?**
    *Hint:* Validate all data extracted from the incoming `Intent` as untrusted input (don't assume it's well-formed), avoid exporting components (`android:exported="false"`) unless they truly need to be reachable externally, and for App Links, use Android's verified **App Links** (HTTPS + `assetlinks.json`) instead of a custom scheme where possible so the OS confirms domain ownership.

98. **The app uses a WebView to show some web content — what security pitfalls do you need to guard against?**
    *Hint:* Avoid `addJavascriptInterface` exposing app internals to untrusted web content (classic RCE-style vector on older APIs); disable `setJavaScriptEnabled` unless truly needed; validate/whitelist URLs before loading; enable Safe Browsing; don't blindly trust `shouldOverrideUrlLoading` without checks.

99. **Targeting Android 10+ (Scoped Storage) broke the app's ability to read/write files the way it used to.**
    *Hint:* Direct file-path access to shared storage is restricted; use the `MediaStore` API for shared media, the Storage Access Framework (`ACTION_OPEN_DOCUMENT`/`ACTION_CREATE_DOCUMENT`) for arbitrary user-selected files, and app-specific directories (`getExternalFilesDir`) for private files that don't need scoped-storage permissions at all.

100. **Add fingerprint/face unlock to protect a sensitive screen (e.g. viewing saved payment cards).**
    *Hint:* Use the `BiometricPrompt` API (not raw `FingerprintManager`, which is deprecated and device-inconsistent) — it handles the system UI, multiple biometric types, and fallback to device credential; for anything tied to encryption (not just a gate), bind it to a `CryptoObject`/Keystore key so the biometric check is cryptographically enforced, not just a UI gate that can be bypassed.

---

## 12. The Big 10 — Senior/Engineer-Level Scenarios (Tuning, Optimization, System Design)

> These are the ones where interviewers are watching *how you think*, not just what you know. Talk through the diagnostic process out loud before jumping to the fix — that's the whole point of these questions.

### 1. A photo-feed app (10k+ images) has janky RecyclerView scrolling. Fix it end-to-end.
- **Confirm & measure first:** GPU Rendering Profile bars / Perfetto trace during scroll — identify whether the bottleneck is measure/layout, draw, or image decode (don't guess).
- **Image pipeline:** ensure the loader (Glide/Coil) downsamples to the actual `ImageView` target size, not full resolution; verify memory + disk cache are both enabled and sized sensibly.
- **View recycling:** confirm `onBindViewHolder` does no I/O and resets all fields; use stable IDs + `DiffUtil` instead of `notifyDataSetChanged()`.
- **Overdraw:** enable "Debug GPU Overdraw," flatten redundant overlapping backgrounds.
- **Prefetching:** `RecyclerView.setItemViewCacheSize`, enable `RecyclerView` prefetch (on by default with `LinearLayoutManager`), or trigger image preloading a few positions ahead.
- **Consider:** `RGB_565` for photos without transparency to halve bitmap memory if visual quality allows.
- **Trade-off to mention:** aggressive caching improves scroll perf but increases memory footprint — balance against `onTrimMemory` handling for low-memory devices.

### 2. Cold start is 3+ seconds on low-end devices. Build the full optimization plan.
- **Measure:** Android Studio's App Startup profiling / Perfetto "Time to Initial Display" and "Time to Full Display" markers.
- **Application.onCreate() audit:** list every SDK/library initialized synchronously; defer anything not needed for first frame using **App Startup library** (sequences initializers, supports lazy/on-demand init).
- **DI graph:** reflection-heavy DI setup (or a huge Dagger/Hilt graph built eagerly) adds real time — check if lazy injection (`Lazy<T>`/`Provider<T>`) is used for non-critical dependencies.
- **Baseline Profiles:** ship AOT-compiled hot-path bytecode so the first-run isn't JIT-interpreted; regenerate profiles as the app changes.
- **SplashScreen API:** mask unavoidable remaining latency properly instead of a janky custom splash Activity.
- **Verify on an actual low-end/low-RAM device or emulator profile** — perf on a flagship dev phone hides these regressions.
- **Trade-off:** deferring init can shift jank later (first use of a feature) instead of removing it — measure both TTID and interaction latency, don't just move the problem.

### 3. Gradual OOM crashes over a long session in a chat app. Root-cause it systematically.
- **Reproduce & capture:** run LeakCanary in a long-session test build; let it flag retained objects automatically with full reference chains.
- **Heap dump analysis:** if LeakCanary isn't conclusive, take a manual heap dump via Profiler, sort by retained size, look for growing collections (message list never trimmed, image cache growing unbounded, listener/observer never unregistered).
- **Common chat-app culprits:** a `Handler`/`Listener` registered per message bubble never removed, an ever-growing in-memory message cache instead of paging, bitmap references held by an adapter that never releases off-screen items, a socket/connection listener list that grows on reconnect instead of replacing.
- **Fix at the reference-chain root**, not by symptom-patching (e.g. don't just call `System.gc()`).
- **Prevention:** add a leak-detection gate in CI (LeakCanary can fail instrumented tests on detected leaks), code review checklist for "every listener add has a matching remove."

### 4. Design an offline-first architecture for a field-service app used with spotty connectivity.
- **Local-first writes:** Room is the single source of truth the UI always reads from (`Flow`-backed queries); every user action writes locally and immediately reflects in UI (optimistic).
- **Sync queue:** a "pending operations" table/flag tracks unsynced changes; `WorkManager` with network constraints drains this queue when connectivity returns, with exponential backoff on failure.
- **Conflict resolution:** define a strategy up front — last-write-wins with timestamps is simplest; for genuinely concurrent edits, consider server-side merge logic or flagging conflicts for manual resolution (depends on the domain — mention you'd clarify business requirements here, that's a senior signal).
- **Idempotency:** each sync operation needs a unique key so a retried request after a timeout doesn't duplicate server-side.
- **Partial connectivity:** use `ConnectivityManager.NetworkCallback` + WorkManager constraints together, not manual polling.
- **Testing:** simulate offline/flaky network in instrumented tests (e.g. via a fake `Interceptor` that drops/delays requests).

### 5. A fitness app using continuous location + BLE is draining battery. Reduce it without breaking core features.
- **Measure first:** Battery Historian / `adb shell dumpsys batterystats` to see wake lock hold time, GPS-on duration, wakeup alarm frequency attributable to the app.
- **Location:** switch to Fused Location Provider with the least-aggressive `Priority` that satisfies the feature, use `setMinUpdateIntervalMillis` + batched updates (`setMaxUpdateDelayMillis`) instead of continuous high-frequency polling; stop updates the instant the relevant screen isn't visible.
- **BLE:** avoid continuous scanning — use `ScanSettings` with balanced/low-power mode and scan filters (matching specific device) instead of unfiltered continuous scan; batch BLE scan results where supported.
- **Wake locks:** audit every `acquire()` has a guaranteed `release()` (try/finally), prefer letting `WorkManager`/JobScheduler manage wake behavior over manual `PowerManager.WakeLock`.
- **Doze compliance:** move any periodic non-realtime sync work to `WorkManager` with battery constraints rather than raw `AlarmManager` loops.
- **Trade-off to state explicitly:** battery savings vs data freshness/accuracy — quantify what precision the feature actually needs (e.g. a step counter doesn't need meter-level GPS).

### 6. Migrate a 500+ screen legacy View-based app to Compose incrementally, without a rewrite freeze.
- **Strategy:** bottom-up or top-down interop — typically start with new features built in Compose (`ComposeView` embedded in existing Fragments) while leaving stable legacy screens as View-based; migrate high-traffic/high-churn screens first where the ROI on maintainability is highest.
- **Interop mechanics:** `ComposeView` for Compose-in-View, `AndroidView` for View-in-Compose; watch for double-theming (must apply `MaterialTheme` inside every `ComposeView`) and lifecycle/ViewModel scoping consistency across the boundary.
- **Risk management:** migrate screen-by-screen behind a feature flag so a regression can be rolled back independently; keep a shared design-system module (Compose) consumable from both old and new screens to avoid visual drift.
- **Performance regression tracking:** benchmark before/after per migrated screen with **Macrobenchmark** (Jetpack) to catch cases where Compose's recomposition overhead regresses a screen that was fine as Views (common with very long complex lists if not using `LazyColumn` correctly).
- **Team readiness:** this is as much a training/ramp-up cost as a technical one — worth mentioning that rollout speed should match team Compose proficiency.

### 7. Design multi-module architecture for a 200+ engineer team to cut build times and clarify ownership.
- **Module types:** `:app` (thin, wires everything together, owns nav graph), `:core-*` (ui-components/design-system, network, database, common utils — no feature knowledge), `:feature-*` (one per product feature, depends only on `:core-*`, never on another `:feature-*` directly), `:data` layer per domain.
- **Dependency direction enforced:** features must not depend on each other — cross-feature communication goes through a shared interface in `:core` or a navigation/event contract, enforced via Gradle module visibility or a lint/architecture-test rule (e.g. ArchUnit-style check in CI).
- **Build performance:** Gradle only recompiles/retests changed modules + dependents; enable configuration cache, build cache (local + remote), and parallel execution; measure with `--profile`/build scans to find the actual bottleneck module before restructuring blindly.
- **Ownership:** each `:feature-*` module maps to a team/CODEOWNERS entry, enabling independent release cadence and clearer PR review routing.
- **Dynamic delivery (optional):** feature modules can become Play Feature Delivery dynamic modules if some features should be downloaded on-demand rather than bundled — reduces initial install size for a huge app.

### 8. Production ANRs cluster specifically on Samsung devices, absent in-house. Investigate methodically.
- **Data first:** Play Console's Android vitals — filter ANR clusters by device model/OS version/OEM to confirm the pattern isn't noise, pull actual ANR traces (main thread stack at freeze time) from Crashlytics/Play Console.
- **OEM-specific causes to check:** Samsung's OneUI patches background-process/broadcast behavior differently than AOSP in some versions; custom battery-optimization ("Sleeping apps"/"Deep sleep" lists) can be more aggressive than stock Doze, killing/freezing components AOSP wouldn't; check if the ANR correlates with a specific OS/OneUI version, not "all Samsung."
- **Reproduce:** use Firebase Test Lab's physical device farm (real hardware, not just emulator) targeting the specific model/OS combination flagged.
- **Fix candidates depend on the trace:** if it's a Binder/IPC call blocking main thread that Samsung's power management delays, move it off main thread regardless (shouldn't be there anyway); if it's a background restriction issue, adjust to request the appropriate battery-optimization exemption UX flow rather than assuming standard AOSP timing.
- **Prevention:** add the specific device/OS combo to the ongoing device-testing matrix, not just a one-off fix.

### 9. Cut app-wide network image data usage by 50% while keeping scroll performance the same.
- **Baseline:** measure current data usage per session (Network Profiler / server-side analytics on image bytes served) so the 50% target is verifiable, not vibes.
- **Right-size requests:** ensure every image request specifies the actual rendered dimensions (server-side resizing endpoint or CDN image transformation params) instead of always fetching the largest master asset.
- **Format:** switch to WebP/AVIF where supported — meaningfully smaller than JPEG/PNG at equivalent visual quality.
- **Caching discipline:** verify disk cache is actually being hit (not bypassed by cache-busting query params or overly short TTLs) — cache-hit-rate is the single biggest lever for repeat data usage.
- **Adaptive quality:** consider serving lower-quality images on metered/slow connections (`ConnectivityManager` to detect metered network) and let the user opt into "high quality" explicitly.
- **Scroll performance guardrail:** confirm the smaller/compressed images don't increase decode CPU cost (some formats trade file size for decode time) — re-profile scroll performance after the change, don't assume smaller-file-size is free.

### 10. Reduce APK size from 150MB to under 50MB across multiple product flavors, same features.
- **Measure composition first:** use the APK Analyzer to see exactly what's contributing size — usually resources (unoptimized images), native libraries (multiple ABIs), or duplicated code across flavors.
- **App Bundle over universal APK:** switch to Android App Bundle so Play serves only the resources/ABI/language for each specific device instead of shipping everything to everyone — often the single biggest win.
- **R8 shrinking:** ensure code shrinking + resource shrinking are both enabled and ProGuard/R8 rules aren't over-broad `-keep`s that defeat shrinking.
- **Assets:** convert raster images to WebP, remove unused density buckets, prefer vector drawables for simple icons.
- **Native libs:** if bundling multiple ABIs unnecessarily, restrict via `abiFilters`/App Bundle's per-ABI splitting.
- **Flavor duplication:** check whether flavor-specific resources/assets are unnecessarily duplicated across flavors that could share a common module instead.
- **Dynamic Feature Modules:** for genuinely optional/rarely-used features, move them to on-demand delivery instead of bundling into the base install.
- **Verify with a real before/after measurement per flavor**, and re-check cold start time too (smaller isn't automatically faster, but a bloated APK often correlates with slower installs/updates on the Play side).

---

## 13. Last-Mile Interview Tips

- If you don't know an exact API name, **describe the mechanism** — interviewers care far more that you understand *why* something happens (main thread blocking, lifecycle mismatch, wrong scope) than that you recall exact method signatures.
- When asked "how would you debug X," always name a **specific tool** (Profiler, LeakCanary, Perfetto, Layout Inspector, StrictMode, ANR trace, Battery Historian) — this alone signals real production experience vs textbook knowledge.
- For every optimization answer, mention **one trade-off**. Free lunches make interviewers suspicious; trade-offs make you sound senior.
- If genuinely unsure, say what you'd do to find out ("I'd profile it first rather than guess") — that's a stronger answer than a confident wrong guess.
- Good luck tomorrow.
