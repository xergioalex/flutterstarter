# Performance

How to keep this Flutter app fast across all six target platforms — Android, iOS, macOS, Linux, Windows, and Web. Performance in Flutter is mostly about **rebuild scope** (what gets rebuilt when state changes) and **work per frame** (what runs on the UI isolate).

The non-negotiable rules live in [AGENTS.md](../AGENTS.md#8-performance-first-mindset-mandatory). This file expands each one with rationale and patterns.

## Measure first

Never benchmark in debug. Debug builds skip AOT compilation, ship larger code, and run with assertions on. For meaningful numbers:

```bash
flutter run --profile               # AOT, asserts on, DevTools-friendly
flutter run --release               # AOT, asserts off, what users get
```

`--profile` is the right default for measurement: it has the same code generation as release plus enough metadata for DevTools to attribute frames.

### Flutter DevTools

```bash
flutter pub global activate devtools
flutter run --profile               # then open the DevTools URL it prints
```

DevTools panels:

- **Performance** — frame timings, jank ("UI thread janked frames"), shader compilation
- **CPU profiler** — sampling profiler for the UI isolate
- **Memory** — heap snapshots, leak detection
- **Network** — `dart:io` HTTP traffic
- **Logging** — `print` and `dart:developer`'s `log()`

## `const` everywhere it compiles

A `const` widget is constructed at compile time. The framework can compare two `const` instances by reference equality, so a parent rebuild that produces the same `const` child skips the child's rebuild entirely.

```dart
// Bad — new SizedBox instance every frame
@override
Widget build(BuildContext context) {
  return Column(
    children: [Text('hello'), SizedBox(height: 8)],
  );
}

// Good — both children are const, both skip on rebuild
@override
Widget build(BuildContext context) {
  return const Column(
    children: [Text('hello'), SizedBox(height: 8)],
  );
}
```

The `prefer_const_constructors` lint flags this. Don't disable it.

## Smallest rebuild scope

`setState` rebuilds the calling `State` and all descendants. Split widgets so the `setState` is on a leaf:

```dart
// Bad — incrementing the counter rebuilds the entire screen
class _ScreenState extends State<Screen> {
  int _count = 0;
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Heavy AppBar')),  // rebuilt every tap
      body: Column(
        children: [
          const ExpensiveChart(),                          // rebuilt every tap
          Text('$_count'),
          ElevatedButton(onPressed: () => setState(() => _count++), child: const Text('+')),
        ],
      ),
    );
  }
}

// Good — the counter widget owns its own state
class _ScreenState extends State<Screen> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Heavy AppBar')),
      body: Column(
        children: const [
          ExpensiveChart(),
          _Counter(),
        ],
      ),
    );
  }
}

class _Counter extends StatefulWidget { /* ... */ }
class _CounterState extends State<_Counter> {
  int _count = 0;
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('$_count'),
        ElevatedButton(onPressed: () => setState(() => _count++), child: const Text('+')),
      ],
    );
  }
}
```

Tools for scoping rebuilds:

- `ValueListenableBuilder<T>` — rebuilds only when the value changes
- `AnimatedBuilder` — rebuilds only the listener subtree per animation tick
- `StreamBuilder<T>` — same, for streams
- `ChangeNotifier` + `Provider.select` — rebuilds only when a slice of state changes

## Lists must use `ListView.builder` / `SliverList`

`Column` lays out every child eagerly. For an unbounded list, that means O(n) widgets in memory and on every rebuild.

```dart
// Bad — 10 000 ListTile widgets in memory
Column(children: items.map((i) => ListTile(title: Text(i.name))).toList())

// Good — only the visible tiles exist in the widget tree
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ListTile(title: Text(items[index].name)),
)
```

Builders provide:

- **Lazy construction** — only visible items are built
- **Recycling** — scrolled-off items are torn down

For a heterogeneous list (header + items + footer), use `CustomScrollView` with `SliverList`, `SliverToBoxAdapter`, etc.

For grids, use `GridView.builder`, never `GridView.count` for large grids.

## Animation isolation

Animations rebuild on every tick — typically 60-120 fps. Scope the rebuilding subtree to just the animated part:

```dart
// Bad — entire build method runs 60 times per second
class _State extends State<W> with SingleTickerProviderStateMixin {
  late final _controller = AnimationController(vsync: this, duration: const Duration(seconds: 1))..repeat();
  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _controller,
      builder: (context, _) => Transform.rotate(angle: _controller.value * 6.28, child: const _ExpensiveSubtree()),
    );
  }
}

// Good — _ExpensiveSubtree is built once via the child param
class _State extends State<W> with SingleTickerProviderStateMixin {
  late final _controller = AnimationController(vsync: this, duration: const Duration(seconds: 1))..repeat();
  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _controller,
      child: const _ExpensiveSubtree(),
      builder: (context, child) => Transform.rotate(angle: _controller.value * 6.28, child: child),
    );
  }
}
```

The `child` parameter on `AnimatedBuilder` (and `ValueListenableBuilder`, etc.) is the standard escape hatch for "build once, animate many".

## Image performance

- **`cacheWidth` / `cacheHeight`** — when displaying a 2000×2000 bitmap at 200×200, set `cacheWidth: 200` so Flutter decodes at the display resolution. Default is full resolution → wastes memory and decode time.
  ```dart
  Image.asset('assets/images/large.jpg', cacheWidth: 200)
  ```
- **`precacheImage`** — preload images that you know will appear (hero images, splash). Avoids a frame of "blank" while decoding.
- **SVG vs PNG** — for icons, use SVG (via `flutter_svg`) — smaller, scales cleanly. For photographic content, use PNG/JPEG.
- **`RepaintBoundary`** — wrap widgets that repaint independently of their parent (e.g., a chart inside a scrolling list) to scope the repaint area.

## Web bundle size

```bash
flutter build web --release --analyze-size
```

The report flags large assets and dart-side bundle weight. Common wins:

- **`--web-renderer html`** — 2 MB lighter than `canvaskit`, missing some Skia features
- **Strip unused locales** — `flutter_localizations` bundles every supported locale by default
- **Defer heavy features** with `deferred as` imports (Dart's lazy-loading mechanism)
- **SVG over PNG** for vector iconography
- **Cache aggressively** — `main.dart.js` is content-hashed and can be cached forever

## Android release builds

The starter ships with `isMinifyEnabled = false`. Production builds should enable R8 + resource shrinking:

```kotlin
buildTypes {
    release {
        signingConfig = signingConfigs.getByName("release")
        isMinifyEnabled = true
        isShrinkResources = true
        proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
    }
}
```

R8 strips unused code and resources, shrinking the APK significantly. Plugins using reflection need explicit `-keep` rules.

## iOS / macOS

iOS releases are AOT-compiled by default — no extra config needed. The starter does not configure `deferred-components`, which is a per-platform optimization for splitting the binary.

## Common anti-patterns

- **Building heavy widgets inside list builders** — every scroll rebuilds the visible items. Hoist anything you can outside the builder.
- **Allocating in `build`** — `final list = items.map(...).toList()` allocates every frame. Compute outside `build` or memoize with `useMemoized` (if you adopt `flutter_hooks`).
- **Synchronous I/O on the UI thread** — file reads, network calls. Use `async`/`await` and `compute()` for CPU work.
- **`pumpAndSettle` in tests** with infinite animations — hangs the test. Use `pump(Duration(...))`.
- **Profiling in debug** — debug builds are 5-10× slower than release. Always `--profile` or `--release`.

## When to reach for an isolate

Heavy CPU work blocks the UI isolate and causes jank. Move it to a background isolate via `compute()` or `Isolate.spawn()`:

```dart
final result = await compute(_parseLargeJson, jsonString);

// Top-level or static — required for compute()
String _parseLargeJson(String input) { ... }
```

Don't use isolates for IO-bound work — `async`/`await` already handles it.

## Verifying

```bash
flutter run --profile               # measure with DevTools
flutter test --coverage             # spot dead code (uncovered = candidate for deletion)
flutter build web --release --analyze-size   # web bundle report
```

A "good enough" baseline: 60 fps on a mid-range Android phone (Pixel 6a / equivalent) for the main flows. Benchmark on the lowest-end device you ship to.

## See also

- [AGENTS.md](../AGENTS.md#8-performance-first-mindset-mandatory) — the rules
- [STANDARDS.md](STANDARDS.md) — `const` correctness, widget rules
- Flutter docs: `https://docs.flutter.dev/perf`
