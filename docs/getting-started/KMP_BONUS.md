# KMP Bonus — Mapping Flutter Concepts to Kotlin Multiplatform

Optional reading for developers who also work on a Kotlin Multiplatform / Compose Multiplatform (KMP) codebase. This file maps the patterns you'd find in a KMP project to their Flutter equivalents, so you can move between the two without re-learning everything from scratch.

The starter's documentation philosophy mirrors the conventions used in a sibling KMP starter — `AGENTS.md` + `docs/` + `.claude/skills` + `.claude/agents` — so the file organization will feel familiar.

## High-level

| Concept | KMP / Compose Multiplatform | Flutter |
|---|---|---|
| Language | Kotlin | Dart |
| UI framework | Compose Multiplatform | Flutter widgets |
| Design system | Material 3 (compose-material3) | Material 3 (built into Flutter) |
| Build system | Gradle (`build.gradle.kts`) | `pubspec.yaml` + `flutter` CLI |
| Version catalog | `gradle/libs.versions.toml` | `pubspec.yaml` (single file) |
| Package manager | Gradle (resolves Maven Central) | `pub` (resolves pub.dev) |
| Test framework | `kotlin.test` | `flutter_test` |
| Hot reload | Compose Hot Reload (Desktop only) | Flutter (every target, every device) |

## Source layout

| KMP | Flutter |
|---|---|
| `composeApp/src/commonMain/kotlin/...` | `lib/...` |
| `composeApp/src/androidMain/kotlin/...` | `android/app/src/main/kotlin/...` (host project) |
| `composeApp/src/iosMain/kotlin/...` | `ios/Runner/...` (host project, Swift/Obj-C) |
| `composeApp/src/jvmMain/kotlin/...` | `macos/Runner/...`, `linux/runner/...`, `windows/runner/...` |
| `composeApp/src/jsMain/kotlin/...` | `web/...` |
| `composeApp/src/wasmJsMain/kotlin/...` | (Flutter doesn't have a Wasm target today; web is JS) |

In KMP, every platform shares **Kotlin source** in `commonMain`. In Flutter, every platform shares **Dart source** in `lib/`. The key difference: Flutter's host projects (`android/`, `ios/`, etc.) are mostly bootstrap code — your real code lives in `lib/` and runs on the Flutter engine, not the platform's native UI runtime.

## Sharing code across platforms

| KMP | Flutter |
|---|---|
| `expect` / `actual` declarations | Platform channels (`MethodChannel`) — only when needed |
| Multiplatform libraries (Ktor, SQLDelight) | `pub.dev` plugins (most things have one) |
| Single shared `App()` composable | Single shared `MyApp` widget |

In KMP, the language enforces "common first": if a platform API is needed, you write `expect` in `commonMain` and `actual` in each platform source set. In Flutter, the engine itself is cross-platform — `lib/` runs the same on every target. You only reach for platform code when the Flutter engine + plugins can't cover it (sensor specifics, native UI integration, etc.). For those cases, see [PLATFORMS.md](../PLATFORMS.md) and [.claude/skills/add-platform-channel.md](../../.claude/skills/add-platform-channel.md).

## Composables vs widgets

| Compose | Flutter |
|---|---|
| `@Composable fun Greeting()` | `class Greeting extends StatelessWidget` |
| `var count by remember { mutableStateOf(0) }` | `int _count = 0;` inside a `StatefulWidget`'s `State` |
| `Modifier.padding(16.dp)` | `Padding(padding: const EdgeInsets.all(16))` |
| `Column { Text("...") }` | `Column(children: [const Text('...')])` |
| `LazyColumn { items(list) { ... } }` | `ListView.builder(itemBuilder: ...)` |
| `MaterialTheme.colorScheme.primary` | `Theme.of(context).colorScheme.primary` |

Compose's "modifiers" map to Flutter's wrapping widgets (`Padding`, `Container`, `SizedBox`, `Align`). Where Compose chains `.padding(16.dp).clickable { }`, Flutter wraps `InkWell(child: Padding(child: ...))`.

## State

| Compose | Flutter |
|---|---|
| `MutableStateFlow<T>` + `StateFlow<T>` | `ChangeNotifier` + `ValueListenable<T>` (or a state-management lib) |
| `viewModel<TViewModel>()` | `Provider.of<T>(context)` (Provider) or `ref.watch(provider)` (Riverpod) |
| `collectAsStateWithLifecycle()` | `Consumer<T>` widget or `ValueListenableBuilder` |
| `androidx.lifecycle.ViewModel` (multiplatform) | `ChangeNotifier` (built-in), or a Cubit / Bloc, or a Riverpod provider |

Out of the box, Flutter's `setState` is similar to Compose's `mutableStateOf`. For non-trivial state, Flutter teams typically adopt **one** of: `provider`, `riverpod`, `flutter_bloc`. The starter doesn't ship with any — pick one when the time comes (see [ARCHITECTURE.md](../ARCHITECTURE.md) → State Management).

## Dependency declaration

KMP:

```kotlin
// gradle/libs.versions.toml
[versions]
ktor = "2.3.7"

[libraries]
ktor-client-core = { module = "io.ktor:ktor-client-core", version.ref = "ktor" }

// composeApp/build.gradle.kts
commonMain.dependencies {
    implementation(libs.ktor.client.core)
}
```

Flutter:

```yaml
# pubspec.yaml
dependencies:
  http: ^1.2.0                   # equivalent to ktor for cross-platform HTTP
```

Single file, single line per dep. No Gradle, no platform branches. Run `flutter pub get` to resolve.

## Build commands

| KMP | Flutter |
|---|---|
| `./gradlew :composeApp:run` (Desktop) | `flutter run -d macos` (or linux / windows) |
| `./gradlew :composeApp:assembleDebug` | `flutter build apk --debug` |
| `./gradlew :composeApp:assembleRelease` | `flutter build apk --release` |
| `./gradlew :composeApp:wasmJsBrowserDevelopmentRun` | `flutter run -d chrome` |
| `./gradlew :composeApp:wasmJsBrowserDistribution` | `flutter build web --release` |
| `./gradlew :composeApp:allTests` | `flutter test` |
| `./gradlew :composeApp:jvmTest` | `flutter test` (no per-target split — all run on Dart VM) |

## Testing

| KMP | Flutter |
|---|---|
| `kotlin.test.Test`, `assertEquals`, `assertTrue` | `package:test` (`test`, `expect`, `equals`) |
| Compose UI tests in `commonTest` | `flutter_test` (`testWidgets`, `tester.pumpWidget`) |
| `runTest { }` for coroutine tests | `async`/`await` directly in tests |

Flutter's `flutter_test` is comparable to Compose's `composable.runTest` UI tests — `tester.pumpWidget` mounts a widget tree, `tester.tap` / `tester.enterText` simulate input, `find.text` queries the rendered output.

## Hot reload

- **Compose Multiplatform** has hot reload only on **Desktop JVM** via the Compose Hot Reload Gradle plugin
- **Flutter** has hot reload on **every target** (Android, iOS, macOS, Linux, Windows, Web), out of the box. Press `r` in the running terminal

This is one of the most concrete UX differences between the two stacks.

## Where things diverge most

- **Native UI integration.** Flutter renders its own UI via Skia/Impeller — a Flutter app on iOS does NOT use UIKit components. KMP's Compose Multiplatform also renders its own UI on iOS (similar approach). For both, native components must be embedded explicitly (UIView wrapping in iOS, Android `View` wrapping).
- **Web rendering.** Flutter Web uses CanvasKit (WebGL/Skia in Wasm) by default — high fidelity, larger bundle. Compose Multiplatform Web uses similar patterns (Wasm preferred). Bundle size is a concern in both.
- **Multiplatform libraries vs single-codebase.** KMP's idiom is "use a multiplatform Kotlin library." Flutter's idiom is "use a Flutter plugin from pub.dev." Both work; the ecosystems differ in size and maturity per domain.
- **Build complexity.** Gradle is more powerful and more complex than `pub`. Flutter's `pubspec.yaml` covers 95% of needs in one file; KMP's Gradle scripts let you do almost anything but require more upfront learning.

## When to pick which

Both stacks ship to the same platforms (mobile + desktop + web) from one codebase. Key decision factors:

- **Team strengths.** Mostly Kotlin / Android background → KMP. Mostly Dart / no platform preference → Flutter.
- **Native interop.** If you need deep platform integration (especially on iOS), KMP's expect/actual gives you direct access to Kotlin/Native bindings. Flutter's platform channels are more boilerplate per call.
- **UI fidelity.** Both render their own UI. Flutter's widget set is larger and more battle-tested; Compose Multiplatform is younger but rapidly catching up.
- **Web.** Flutter Web is mature; KMP Web (especially Wasm) is newer.

## Documentation philosophy

This Flutter starter mirrors a KMP starter's documentation conventions:

- `AGENTS.md` is the master AI reference; `CLAUDE.md` is a symlink to it
- `docs/` contains topic-specific deep-dives (architecture, standards, performance, etc.)
- `.claude/skills/` are step-by-step procedures; `.claude/agents/` are persona-based decision frameworks
- All English; no emojis; cross-link rather than duplicate

If you've worked in a KMP repo with this convention, the file naming and structure here will feel familiar. The content is adapted to Flutter idioms — `expect`/`actual` becomes "platform channels", `commonMain` becomes `lib/`, etc.

## See also

- [ARCHITECTURE.md](../ARCHITECTURE.md) — Flutter's high-level model
- [STANDARDS.md](../STANDARDS.md) — Flutter conventions
- [PLATFORMS.md](../PLATFORMS.md) — per-platform notes
