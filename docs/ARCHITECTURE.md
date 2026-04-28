# Architecture

This document describes how `hello_world_flutter` is structured: how Flutter mounts on each host platform, how `lib/` is organized, and which architectural decisions are still open. It is the canonical reference for "where does this code go?" and complements [AGENTS.md](../AGENTS.md), which states the rules; this guide explains the shapes.

## Overview

`hello_world_flutter` is a single Dart package that produces native binaries for **Android, iOS, macOS, Linux, Windows, and Web**. One `lib/main.dart` entry point feeds every target. Each platform has a thin host project under `android/`, `ios/`, `macos/`, `linux/`, `windows/`, `web/` that boots the Flutter engine and hands control to your Dart code.

```
                   +-------------------------+
                   |     lib/main.dart       |
                   |     runApp(MyApp())     |
                   +-----------+-------------+
                               |
        +----------+-----------+-----------+----------+----------+
        |          |           |           |          |          |
   FlutterActivity AppDelegate FlutterView main.cc   main.cpp index.html
   (Android)      (iOS)       (macOS)     (Linux)   (Windows) (Web)
```

You **do not** add new entry points per platform. You add Dart code to `lib/`. The host projects exist only to start the engine and receive platform-channel calls when Flutter cannot cover a feature natively.

## Project Structure

The repository follows the standard `flutter create` layout, augmented with `docs/` and `tmp/`:

```
flutter_starter/
├── lib/
│   └── main.dart                   # App entry: runApp(const MyApp())
├── test/
│   └── widget_test.dart            # flutter_test widget + unit tests
├── android/                        # Android Gradle project (host)
│   ├── app/build.gradle.kts
│   ├── app/src/main/AndroidManifest.xml
│   └── app/src/main/kotlin/...     # MainActivity : FlutterActivity
├── ios/                            # iOS Xcode project (host)
│   ├── Runner/Info.plist
│   ├── Runner/AppDelegate.swift
│   └── Runner.xcodeproj/project.pbxproj
├── macos/                          # macOS Xcode project (host)
├── linux/                          # CMake desktop runner
├── windows/                        # CMake desktop runner
├── web/
│   ├── index.html
│   ├── manifest.json
│   └── icons/
├── pubspec.yaml                    # Single source of truth for deps + assets
├── pubspec.lock                    # Resolved package graph (commit)
├── analysis_options.yaml           # extends package:flutter_lints/flutter.yaml
├── .metadata                       # Flutter SDK template revision (do not edit)
├── docs/                           # This guide and friends
├── .claude/                        # Claude Code skills + agents
└── tmp/                            # Git-ignored scratch
```

See [AGENTS.md](../AGENTS.md#project-structure) for the canonical short version.

## Single Shared App Root

Every platform mounts `MyApp` from `lib/main.dart`:

| Platform | Host file | Mounts via |
|----------|-----------|------------|
| Android | `android/app/src/main/kotlin/.../MainActivity.kt` | `MainActivity : FlutterActivity` |
| iOS | `ios/Runner/AppDelegate.swift` + `Main.storyboard` | `FlutterViewController` |
| macOS | `macos/Runner/AppDelegate.swift` + `MainFlutterWindow.swift` | `FlutterViewController` |
| Linux | `linux/runner/main.cc` | `fl_engine_*` C API |
| Windows | `windows/runner/main.cpp` | `flutter::FlutterViewController` |
| Web | `web/index.html` + `web/flutter_bootstrap.js` | DOM mount |

**Rule:** new screens go in `lib/`. Adding a new platform-side entry point is almost always wrong. See [AGENTS.md - Single Codebase First](../AGENTS.md#2-single-codebase-first-mandatory).

## Feature-First Layout

The starter ships with a single `lib/main.dart`. As soon as you add a second screen, refactor to feature-first. Group by **what the user sees**, not by **what the layer is**.

```
lib/
├── main.dart               # runApp(const MyApp())
├── app/
│   ├── app.dart            # MyApp, MaterialApp, theme wiring
│   ├── theme.dart          # ColorScheme.fromSeed, TextTheme overrides
│   └── router.dart         # Routes (when you adopt go_router/auto_route)
├── core/
│   ├── errors/
│   ├── logging/
│   └── platform/           # PlatformService, MethodChannel wrappers
├── features/
│   ├── counter/
│   │   ├── counter_screen.dart
│   │   ├── counter_controller.dart
│   │   └── counter_state.dart
│   └── settings/
│       └── settings_screen.dart
├── widgets/                # Cross-feature reusable widgets
│   ├── app_button.dart
│   └── app_card.dart
└── l10n/                   # ARB files (when i18n is wired)
    ├── app_en.arb
    └── app_es.arb
```

**Rules:**

- **DO** put feature-specific widgets, controllers, and state inside that feature's folder
- **DO** lift truly-shared widgets to `lib/widgets/`
- **DO** isolate platform-channel code in `lib/core/platform/`
- **DON'T** create `lib/screens/`, `lib/models/`, `lib/repositories/` — that is layer-first and creates churn

## State Management (Decision Pending)

The starter uses only `setState` in `_MyHomePageState`. This is sufficient for the counter sample. Before introducing any state-management package, choose one and document it here.

| Option | Strengths | Tradeoffs |
|--------|-----------|-----------|
| `setState` only | Zero deps, simple | No cross-widget sharing, no testability seams |
| Provider | Official, low ceremony | Limited DI, manual scoping |
| Riverpod | Compile-safe DI, testable | Steeper learning curve |
| Bloc | Strong patterns, devtools | Verbose for small features |
| GetX | All-in-one (state + nav) | Opinionated, less Flutter-native |

**Rule from [AGENTS.md](../AGENTS.md#4-state-management--pick-one-stick-to-it):** pick exactly one and apply it everywhere. Mixing packages is forbidden.

## Routing

`MaterialApp.home` is the current route mechanism — a single home page. For a multi-screen app, choose a router on fork:

- `Navigator 1.0` (`Navigator.push`) — fine for 2-3 screens, no deep linking
- `go_router` — recommended for most apps, declarative, deep-link friendly
- `auto_route` — code-gen, type-safe arguments

When adopting one, update `lib/app/router.dart` and document it here.

## Asset Pipeline

Assets are declared in `pubspec.yaml` under `flutter.assets:` and bundled into every platform target. The starter currently ships **no custom assets** — only `uses-material-design: true` (Material Icons font).

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/images/
    - assets/text/config.json
```

Access patterns:

```dart
// Image
Image.asset('assets/images/logo.png')

// Raw bytes / strings
final json = await rootBundle.loadString('assets/text/config.json');
```

For typed access, adopt `flutter_gen` and document it in [TECHNOLOGIES.md](TECHNOLOGIES.md).

## Platform Channels (When Needed)

When a feature requires native code, define a `MethodChannel` in `lib/core/platform/` and implement handlers per target.

```dart
// lib/core/platform/battery_service.dart
import 'package:flutter/services.dart';

class BatteryService {
  static const _channel = MethodChannel('com.xergioalex.hello_world_flutter/battery');

  Future<int> level() async {
    final value = await _channel.invokeMethod<int>('getBatteryLevel');
    return value ?? -1;
  }
}
```

Implement on Android (`MainActivity.configureFlutterEngine`), iOS (`AppDelegate.application(_:didFinishLaunching...)`) and any other target you ship. See [PLATFORMS.md](PLATFORMS.md) for per-platform recipes.

## Theming

`MaterialApp.theme` consumes a `ColorScheme.fromSeed`. The starter uses `Colors.deepPurple`. Always read colors and typography through `Theme.of(context)`:

```dart
final scheme = Theme.of(context).colorScheme;
final text = Theme.of(context).textTheme;
return Container(
  color: scheme.surface,
  child: Text('Hello', style: text.headlineMedium),
);
```

**Rule:** never hardcode `Color(0xFF...)` in a widget. See [STANDARDS.md - Theming](STANDARDS.md#theming).

## Cross-References

- Rules: [STANDARDS.md](STANDARDS.md)
- Per-platform host details: [PLATFORMS.md](PLATFORMS.md)
- Tooling versions: [TECHNOLOGIES.md](TECHNOLOGIES.md)
- Master rules: [AGENTS.md](../AGENTS.md)
