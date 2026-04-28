# AGENTS.md - Documentation for AI Agents

**Purpose:** Single source of truth for all AI coding assistants (Claude Code, Cursor AI, OpenAI Codex, Google Gemini, GitHub Copilot, and others). Ensures all agents work with consistent guidelines and patterns.

> `CLAUDE.md` in the repo root is a symlink to this file. Update **only** `AGENTS.md`.

## Detailed Documentation

**Comprehensive guides for specific tasks:**

| Category | Guide | Purpose |
|----------|-------|---------|
| Architecture | [Architecture](docs/ARCHITECTURE.md) | Widget tree, lib/ layout, platform channels, app entry points |
| Technologies | [Technologies](docs/TECHNOLOGIES.md) | Stack overview with versions and roles |
| Standards | [Standards](docs/STANDARDS.md) | Dart/Flutter conventions, naming, import order, widget rules |
| Commands | [Development Commands](docs/DEVELOPMENT_COMMANDS.md) | `flutter run`, `flutter test`, `dart fix`, single-test runs |
| Testing | [Testing](docs/TESTING_GUIDE.md) | `flutter_test` setup, widget vs unit tests, conventions |
| Platforms | [Platforms](docs/PLATFORMS.md) | Per-platform notes: Android, iOS, macOS, Linux, Windows, Web |
| Build & Deploy | [Build & Deploy](docs/BUILD_DEPLOY.md) | APK/AAB, IPA via Xcode, native installers, web bundle |
| i18n | [I18N Guide](docs/I18N_GUIDE.md) | `flutter_localizations` + `intl`, ARB files, adding languages |
| Performance | [Performance](docs/PERFORMANCE.md) | `const`, rebuild scope, lists, image caching, web bundle size |
| Accessibility | [Accessibility](docs/ACCESSIBILITY.md) | `Semantics`, contrast, touch targets, TalkBack/VoiceOver |
| Security | [Security](docs/SECURITY.md) | Secrets, network TLS, secure storage, dependency hygiene |
| Documentation | [Documentation Guide](docs/DOCUMENTATION_GUIDE.md) | When and how to update docs |
| AI Agents | [Agent Onboarding](docs/AI_AGENT_ONBOARDING.md), [Agent Collaboration](docs/AI_AGENT_COLLAB.md) | Setup, handoff, coordination |
| Forking | [Fork Customization](docs/FORK_CUSTOMIZATION.md) | Step-by-step rebrand of the starter into a new product |
| Skills/Agents | [.claude/README.md](.claude/README.md) | Available Claude Code skills and agents for this repo |

## Project Overview

**flutter_starter** — Flutter **starter template**. The single `lib/` package produces apps for **Android, iOS, macOS, Linux, Windows, and Web** from one Dart codebase using Flutter's widget toolkit and Material 3 design.

The repository is intentionally minimal (the default `flutter create` counter sample) so it can be **forked and adapted to any product**. See [Fork Customization](docs/FORK_CUSTOMIZATION.md) for the rebrand checklist.

> **Forking this?** Every renameable identifier (Dart package name, Android `applicationId` and `namespace`, iOS bundle id, macOS bundle id, app display name, web title, window title) needs to be updated. Walk [Fork Customization](docs/FORK_CUSTOMIZATION.md) before merging product code.

**Technology Stack** (full list with versions: [Technologies](docs/TECHNOLOGIES.md))

- **Dart 3.11.5+** — Language and runtime
- **Flutter 3.18+** — UI toolkit (stable channel)
- **Material 3** — Design system (`useMaterial3` is the default; theme via `ColorScheme.fromSeed`)
- **Cupertino Icons 1.0.8+** — iOS-style icon font
- **flutter_test** — Widget + unit test framework (bundled with Flutter SDK)
- **flutter_lints 6.0.0+** — Recommended lint rules (`package:flutter_lints/flutter.yaml`)
- **AGP / Gradle Wrapper** — Android build (`./android/gradlew`)
- **Java/Kotlin 17** — Android source/target compatibility
- **Xcode** — iOS / macOS build (`ios/Runner.xcworkspace`, `macos/Runner.xcworkspace`)
- **CMake** — Linux + Windows desktop runners

## Project Structure

> Full tree and rationale: **[Architecture Guide](docs/ARCHITECTURE.md#project-structure)**

```
lib/
└── main.dart                   # App entry — runApp(MyApp()); MaterialApp lives here

test/
└── widget_test.dart            # flutter_test widget + unit tests

android/                        # Android Gradle project
├── app/build.gradle.kts        # applicationId, signing, minSdk/targetSdk
├── app/src/main/AndroidManifest.xml
└── app/src/main/kotlin/...     # MainActivity (FlutterActivity)

ios/                            # Xcode project (Runner.xcworkspace)
├── Runner/Info.plist           # CFBundleIdentifier, display name, capabilities
├── Runner/AppDelegate.swift
└── Runner.xcodeproj/project.pbxproj

macos/                          # macOS Xcode project (Runner.xcworkspace)
linux/                          # CMake desktop runner
windows/                        # CMake desktop runner
web/                            # index.html, manifest.json, favicons, icons

pubspec.yaml                    # Single source of truth for deps + Flutter assets
pubspec.lock                    # Resolved package graph (commit this)
analysis_options.yaml           # Lint rules (extends package:flutter_lints/flutter.yaml)
.metadata                       # Flutter SDK template revision (do not hand-edit)
docs/                           # Project documentation
.claude/                        # Claude Code skills, agents, and command reference
tmp/                            # Scratch workspace (git-ignored, see below)
```

## Temporary Workspace (`tmp/`)

The `tmp/` directory at the project root is a **git-ignored scratch space** for agents and developers.

**Use it for:**
- Temporary prompts, outputs, or drafts
- One-off analysis results, debug logs, build artifacts copied for inspection
- Throw-away `.dart` snippets you want to run/test outside of `lib/`

**Rules:**
- Everything inside `tmp/` is ignored by git (except `.gitkeep`)
- Do NOT store anything permanent or important here — it can be deleted at any time
- When a user asks for a temporary file, prompt output, or scratch artifact, **use `tmp/`**. Subdirectories are fine (e.g., `tmp/prompts/`, `tmp/analysis/`).

## CRITICAL: Mandatory Requirements

### 1. Language Standards

**ALL code, comments, identifiers, commit messages, and documentation MUST be in English.** User-facing strings can be localized via `flutter_localizations` + `intl` ARB files (see [I18N Guide](docs/I18N_GUIDE.md)). Always update documentation after important changes.

### 2. Single Codebase First (MANDATORY)

When adding a feature, **default to writing it in `lib/`** using pure Flutter/Dart APIs. Drop into a platform-channel or platform-specific path **only** when:

- You need a native API not covered by a Flutter plugin (Bluetooth specifics, sensor APIs, native UI integration)
- You need to wrap an existing native SDK
- You need behavior that genuinely differs by platform (and even then, prefer `Platform.isXxx` branches inside `lib/` over duplicated code)

If you find yourself reaching for `dart:io`'s `Platform` checks repeatedly, isolate them behind a single abstraction in `lib/` (a `PlatformService` interface or a top-level helper) so screens stay platform-agnostic.

### 3. Widget Discipline (MANDATORY)

```dart
// lib/features/counter/counter_screen.dart
import 'package:flutter/material.dart';

class CounterScreen extends StatelessWidget {
  const CounterScreen({super.key, required this.title});

  final String title;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(title)),
      body: const Center(child: Text('Hello')),
    );
  }
}
```

**Rules:**

1. Every constructor that takes only-final fields **must** be `const` — enables compile-time widget instantiation and skipped rebuilds
2. Every widget gets a `Key? key` (use `super.key` syntax). Public widgets always; private `_FooState` only when needed
3. Mark fields `final` — widgets are configuration objects, not state holders. State lives in a `State<T>` class
4. Prefer `StatelessWidget` until you can't — promote to `StatefulWidget` only when a `setState`-based local state is needed; for non-trivial state, use a state-management package
5. Compose, don't inherit — never extend a Material widget; wrap it

Full rules: **[Standards Guide](docs/STANDARDS.md#widgets)**.

### 4. Import Order Convention (MANDATORY)

Dart imports follow `dart format` + the lint rules in `flutter_lints` — **alphabetical within groups, separated by a blank line**:

```dart
// 1. dart:* imports
import 'dart:async';
import 'dart:io';

// 2. package:* imports (Flutter, third-party)
import 'package:flutter/material.dart';
import 'package:hello_world_flutter/features/counter/counter_screen.dart';

// 3. relative imports (./, ../)
import '../widgets/app_button.dart';
```

**Always** prefer `package:hello_world_flutter/...` absolute imports for cross-feature code over `../../../` relatives. Let the IDE / `dart format` fix order — never hand-edit.

### 5. Code Quality (MANDATORY)

This starter ships with `flutter_lints` (the recommended Flutter lint set):

```bash
flutter analyze                  # Static analysis (lints + type errors)
dart format --set-exit-if-changed .   # Verify formatting (CI)
dart fix --apply                 # Auto-apply lint fixes where safe
```

If you add **`very_good_analysis`** or stricter rules, document the change in [Development Commands](docs/DEVELOPMENT_COMMANDS.md) and add the check to the Pre-Commit Checklist.

### 6. Testing

```bash
flutter test                     # All tests in test/
flutter test test/widget_test.dart   # A single file
flutter test --name "Counter increments"   # By test name
flutter test --coverage          # With coverage (writes coverage/lcov.info)
```

Tests live in `test/`. Conventions: **[Testing Guide](docs/TESTING_GUIDE.md)**.

### 7. Assets & Localization (MANDATORY)

Use the Flutter asset pipeline + `flutter_localizations` — **not** per-platform asset folders — for any image/string/font that should be shared.

- Drop image assets in `assets/images/` and declare them under `flutter.assets:` in `pubspec.yaml`
- Access via `Image.asset('assets/images/logo.png')` or generated constants if you adopt `flutter_gen`
- Localized strings live in `lib/l10n/app_<locale>.arb`; access via `AppLocalizations.of(context)!.appName`

**Never** hardcode user-visible strings in widgets — wrap them in `AppLocalizations.of(context)!.<key>`. Full workflow: **[I18N Guide](docs/I18N_GUIDE.md)**.

### 8. Performance-First Mindset (MANDATORY)

1. **`const` everywhere it compiles** — `const` widgets skip rebuilds and reduce GC pressure. The `prefer_const_constructors` lint enforces this
2. **Smallest rebuild scope** — split widgets so `setState` rebuilds the *leaf* that owns the state, not the whole screen
3. **Lists use `ListView.builder` / `SliverList`** — never `Column` over an unbounded list
4. **`AnimatedBuilder` / `ValueListenableBuilder`** — for animations, isolate the rebuild to the listener subtree
5. **Image caching** — use `cacheWidth` / `cacheHeight` for large bitmaps; precache hero images with `precacheImage`
6. **Release builds are different** — never benchmark in debug. Use `flutter run --profile` to measure
7. **Web bundle size** — strip unused locales, prefer `--web-renderer canvaskit` for desktop-class performance and `html` for size; verify with `flutter build web --analyze-size`

See **[Performance Guide](docs/PERFORMANCE.md)**.

### 9. Accessibility Standards (MANDATORY)

1. **Material 3 contrast tokens** — use `Theme.of(context).colorScheme.*` instead of hardcoded `Color(0xFFAABBCC)` so dark/light themes inherit a11y-vetted contrast
2. **Touch targets** — minimum 48dp / 48pt; Material components default to this — don't shrink with `VisualDensity` past `standard`
3. **`Semantics` widget** — every meaningful interactive element needs a `Semantics(label: ..., button: true, ...)` wrapper or an `IconButton`/`TextButton`/`InkWell` that already supplies it
4. **`Image` `semanticLabel`** — every `Image`/`Icon` representing meaningful content needs `semanticLabel`. Decorative images use `excludeFromSemantics: true`
5. **Click targets are buttons** — use `GestureDetector` only when the role is non-button; otherwise use `TextButton`/`IconButton`/`InkWell` so screen readers announce the role correctly
6. **RTL support** — Flutter handles RTL automatically when `Directionality` is in scope; prefer `EdgeInsetsDirectional.only(start: ...)` over `EdgeInsets.only(left: ...)`

See **[Accessibility Guide](docs/ACCESSIBILITY.md)**.

### 10. Hot Reload Workflow

Flutter ships hot reload + hot restart out of the box. To iterate quickly:

```bash
flutter run                      # Default device; press r for hot reload, R for hot restart
flutter run -d chrome            # Web in Chrome
flutter run -d macos             # macOS desktop
```

Edit any widget in `lib/` — pressing `r` in the running terminal picks up the change in milliseconds without losing app state. Use this as your default inner-loop for UI work.

## Shared Agent Coordination

Multiple AI agents collaborate on this codebase. When updating agent guidance, mirror changes across all relevant files. See **[AI Agent Collaboration](docs/AI_AGENT_COLLAB.md)**.

## Quick Commands

```bash
# Run / develop
flutter run                                    # Default device with hot reload
flutter run -d chrome                          # Web (Chrome)
flutter run -d macos                           # macOS desktop
flutter run -d linux                           # Linux desktop
flutter run -d windows                         # Windows desktop
flutter run --release                          # Release build for measurement

# Test
flutter test                                   # All tests
flutter test --coverage                        # With coverage
flutter test --name "smoke test"               # Filter by name

# Analyze / format
flutter analyze                                # Static analysis
dart format .                                  # Format the entire repo
dart fix --apply                               # Auto-apply lint fixes

# Build / package
flutter build apk --release                    # Android APK (universal)
flutter build appbundle --release              # Android AAB (Play Store)
flutter build ios --release --no-codesign      # iOS (then archive in Xcode)
flutter build ipa --release                    # iOS IPA (CI-friendly)
flutter build macos --release                  # macOS .app
flutter build linux --release                  # Linux bundle
flutter build windows --release                # Windows bundle
flutter build web --release                    # Web bundle (build/web/)

# Maintenance
flutter clean                                  # Clean all build outputs
flutter pub get                                # Install/refresh dependencies
flutter pub upgrade --major-versions           # Bump deps respecting major upgrades
flutter pub outdated                           # See pending updates
flutter doctor -v                              # Diagnose toolchain
```

iOS release archives run from Xcode (`ios/Runner.xcworkspace` → Product → Archive). Full reference: **[Development Commands](docs/DEVELOPMENT_COMMANDS.md)**.

## Architecture Patterns

> Full patterns with code examples: **[Architecture Guide](docs/ARCHITECTURE.md)**

### 1. Single Shared App Root

Every platform mounts the same `MyApp` from `lib/main.dart`:

- **Android** — `MainActivity : FlutterActivity` (no manual entry, Flutter engine handles it)
- **iOS** — `AppDelegate` + `Runner` storyboard mount the Flutter view (no manual entry)
- **macOS / Linux / Windows** — `runner/main.cc` (or `main.cpp`) bootstraps the Flutter engine
- **Web** — `web/index.html` loads `flutter_bootstrap.js` which mounts the engine

Add new screens **inside** the Dart code (`lib/`), not by introducing a new platform-side entry point.

### 2. Feature-First Folder Layout

```
lib/
├── main.dart
├── app/                # MyApp, MaterialApp wiring, theme, router
├── core/               # Cross-feature: errors, logging, base classes
├── features/
│   ├── counter/
│   │   ├── counter_screen.dart
│   │   ├── counter_controller.dart
│   │   └── counter_state.dart
│   └── settings/
└── widgets/            # Shared, reusable widgets (buttons, cards, dialogs)
```

Sub-package by **feature**, not layer. Pattern: **[Architecture → Feature-first layout](docs/ARCHITECTURE.md#feature-first-layout)**.

### 3. `pubspec.yaml` Single Source of Truth

All dependency versions live in `pubspec.yaml`. The resolved graph is in `pubspec.lock` (commit it). When upgrading, edit `pubspec.yaml`, run `flutter pub get`, and commit both files.

### 4. State Management — Pick One, Stick To It

This starter uses only `setState`. Before adopting a state-management package (Provider, Riverpod, Bloc, Redux), document the decision in `docs/ARCHITECTURE.md` and apply it consistently across the codebase. Don't mix.

### 5. Asset Pipeline

Assets declared in `pubspec.yaml` under `flutter.assets:` are bundled into every platform target automatically. Reference them via `Image.asset('assets/images/foo.png')` and `rootBundle.loadString('assets/text/foo.json')`.

### 6. Platform Channels (When Needed)

When a feature requires native code beyond what Flutter provides, use a `MethodChannel` (or `EventChannel`) bridge. Define the channel in `lib/`, implement on each platform you target, and document the contract in `docs/PLATFORMS.md`.

## Documentation Standards

Update docs after: adding a state-management library, changing target platforms, bumping major dependency versions, adding scripts, establishing patterns, adding platform channels, adding new platform-specific resources. See **[Documentation Guide](docs/DOCUMENTATION_GUIDE.md)**.

## Common Mistakes to Avoid

### DON'T:

1. Hardcode user-visible strings (use `AppLocalizations.of(context)!.<key>`)
2. Skip `const` on stateless widgets — the `prefer_const_constructors` lint exists for a reason
3. Use `Column` to render long lists (use `ListView.builder` / `SliverList`)
4. Inline a version string in `pubspec.yaml` without also running `flutter pub get` and committing `pubspec.lock`
5. Reach for `dart:io`'s `Platform.isAndroid` inside a screen widget — wrap it behind a service class in `lib/core/`
6. Hardcode colors with `Color(0xFF...)` (use `Theme.of(context).colorScheme.*`)
7. Use `GestureDetector` on what is conceptually a button (use `TextButton` / `IconButton` / `InkWell` so a11y semantics are correct)
8. Commit `.dart_tool/`, `build/`, `.flutter-plugins-dependencies`, `*.iml`, `xcuserdata/` (already in `.gitignore`)
9. Mix state-management packages (e.g. Provider in one screen and Riverpod in another) — pick one
10. Skip running `flutter analyze` — the linter catches real bugs
11. Update `CLAUDE.md` directly — it is a symlink to `AGENTS.md`. Edit `AGENTS.md`.
12. Add a plugin (`url_launcher`, `shared_preferences`, etc.) without checking it supports every platform you target — many plugins are mobile-only
13. Benchmark or profile in debug mode — always use `flutter run --profile` for measurement
14. Commit `pubspec.lock` changes alongside unrelated feature work — separate dependency bumps into their own commit

### DO:

1. Write new code in `lib/` first; reach for platform channels only when forced
2. Use `const` constructors anywhere the analyzer allows
3. Bump versions only in `pubspec.yaml`, then commit `pubspec.lock` together
4. Wrap user-visible strings in `AppLocalizations.of(context)!.<key>` — even if you only support one language today
5. Keep widgets stateless when possible; promote to `StatefulWidget` only when a real `setState` is needed
6. Run `flutter test` as the inner loop for non-UI logic — it's the fastest target
7. Use `flutter run` (default device, hot reload) as the inner loop for UI work
8. Use `Theme.of(context).colorScheme` and `Theme.of(context).textTheme` so dark mode and theming are automatic
9. Add tests in `test/` whenever the logic lives in `lib/`
10. Use `ListView.builder` for any list of more than ~10 items, even if today there are 3

## Pre-Commit Checklist

- [ ] All code, comments, and identifiers in English
- [ ] `flutter analyze` passes with no warnings
- [ ] `dart format --set-exit-if-changed .` passes
- [ ] `flutter test` passes
- [ ] If you added a dependency, `pubspec.yaml` AND `pubspec.lock` are both staged
- [ ] User-visible strings go through `AppLocalizations.of(context)!.<key>` (or are flagged as TODO if i18n is not yet wired)
- [ ] No hardcoded colors — uses `Theme.of(context).colorScheme.*`
- [ ] No `.dart_tool/`, `build/`, `*.iml`, `.idea/`, `xcuserdata/` staged
- [ ] Documentation updated for any architectural change (new feature folder, new platform channel, new state-management library, new target platform)
- [ ] Commit message in English (conventional format)

## Skills & Agents (Claude Code)

This repository ships with a `.claude/` directory containing slash-command skills and specialized agents tuned for Flutter work. Full catalog: **[.claude/README.md](.claude/README.md)**.

**Skills (slash commands):**

- `/add-screen` — Add a new shared screen widget wired into the app, with state and a basic test
- `/add-widget` — Add a reusable shared widget under `lib/widgets/`
- `/add-platform-channel` — Create a `MethodChannel` plus per-platform native handlers
- `/add-resource` — Add a string / image / font / locale to the asset pipeline
- `/write-tests` — Author widget / unit / golden tests for the current change
- `/fix-build` — Diagnose and repair a failing Flutter / Gradle / Xcode build
- `/bump-deps` — Update `pubspec.yaml` safely (changelog + verification)
- `/fork-rebrand` — Walk a fresh fork through Dart name, applicationId, namespace, bundle id, app name
- `/release-android`, `/release-ios`, `/release-desktop`, `/release-web` — Per-target release procedures

**Agents:**

- `flutter-architect` — Decides where new code lives (`lib/` vs platform), reviews state-management and folder layout
- `widget-designer` — Builds and refactors widgets, enforces `const` / rebuild-scope rules
- `platform-bridge` — Implements platform channels for Android / iOS / macOS / Linux / Windows / Web
- `test-author` — Writes unit / widget / golden tests with `flutter_test`
- `dependency-auditor` — Reviews `pubspec.yaml` updates and multi-platform compatibility
- `release-engineer` — Owns build-time concerns (signing, ProGuard, distribution)
- `doc-writer` — Keeps `AGENTS.md` and `docs/` in sync with code

### How to Invoke Commands

| Agent | Prefix | Example |
|-------|--------|---------|
| **Claude Code** | `/` (native) | `/add-screen` |
| **OpenAI Codex** | `#` | `#add-screen` |
| **Cursor AI** | `#` | `#add-screen` |
| **Gemini / others** | `#` | `#add-screen` |

> **Why `#` for non-Claude agents?** Most AI CLIs (Codex, Cursor) intercept `/` as their own system commands. Using `#` avoids interception. You can also write the command name in plain text: "run add-screen".

When a command is invoked (via `/`, `#`, or by name), the agent MUST:

1. **Look up** the command in **[.claude/README.md](.claude/README.md)** to find its skill file
2. **READ** the linked skill file completely
3. **FOLLOW** its step-by-step instructions exactly
4. **DO NOT** improvise or skip steps — the skill file IS the spec

## Conventional Commits

**Format:** `<type>: <description>`

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`, `build`

Examples:
- `feat: add task list screen with shared state`
- `fix: align iOS safe area in counter_screen.dart`
- `chore: bump flutter_lints to 6.1.0`
- `build: enable r8 for android release`
- `docs: document hot reload workflow`
