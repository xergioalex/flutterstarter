# Development Commands

This document is a comprehensive reference for every command an agent or developer runs against `hello_world_flutter` during day-to-day work. It complements [AGENTS.md - Quick Commands](../AGENTS.md#quick-commands), which is the abbreviated form. Anything missing here that lives in `flutter --help` is intentional — only commands in active rotation are listed.

## Run (Hot Reload)

| Command | Purpose |
|---------|---------|
| `flutter run` | Launch on the default attached device with hot reload |
| `flutter run -d chrome` | Run as a web app in Chrome |
| `flutter run -d macos` | Run on macOS desktop |
| `flutter run -d linux` | Run on Linux desktop |
| `flutter run -d windows` | Run on Windows desktop |
| `flutter run -d <id>` | Run on a specific device id from `flutter devices` |
| `flutter run --flavor dev` | Run a specific Android product flavor |
| `flutter run --dart-define=API_BASE=...` | Inject a build-time constant |
| `flutter run --profile` | Profile mode — JIT off, asserts off, observatory on |
| `flutter run --release` | Release mode — production-equivalent build |
| `flutter run --web-renderer canvaskit` | Force CanvasKit on web (default is auto) |
| `flutter run --web-renderer html` | Force HTML renderer on web (smaller bundle) |

While running, the terminal accepts:

| Key | Action |
|-----|--------|
| `r` | Hot reload (preserves state) |
| `R` | Hot restart (resets state) |
| `p` | Toggle debug paint (widget bounds) |
| `o` | Toggle platform (Android ↔ iOS for Material/Cupertino preview) |
| `q` | Quit |
| `h` | Show all hot-keys |

## Test

| Command | Purpose |
|---------|---------|
| `flutter test` | Run every test under `test/` |
| `flutter test test/widget_test.dart` | Run a single file |
| `flutter test test/features/counter/` | Run a directory |
| `flutter test --name "Counter increments"` | Run by test name (substring) |
| `flutter test --plain-name "smoke"` | Run by test name (literal) |
| `flutter test --coverage` | Generate `coverage/lcov.info` |
| `flutter test --update-goldens` | Refresh golden files (run after intentional UI changes) |
| `flutter test --concurrency=4` | Cap parallel test isolates |

For coverage HTML reports:

```bash
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html   # macOS; xdg-open on Linux
```

See [TESTING_GUIDE.md](TESTING_GUIDE.md).

## Analyze + Format

| Command | Purpose |
|---------|---------|
| `flutter analyze` | Static analysis (lints + type errors) |
| `flutter analyze --no-fatal-infos` | Treat info-level lints as non-fatal |
| `dart format .` | Format every Dart file in the repo |
| `dart format --set-exit-if-changed .` | CI-friendly: exit 1 if any file changed |
| `dart format -o show .` | Print what would change without writing |
| `dart fix --dry-run` | Preview safe lint auto-fixes |
| `dart fix --apply` | Apply safe lint auto-fixes |

`flutter_lints` is the active lint set (see `analysis_options.yaml`). Adding `very_good_analysis` or stricter rules MUST be documented here and added to the [Pre-Commit Checklist in AGENTS.md](../AGENTS.md#pre-commit-checklist).

## Build (Per Platform)

| Target | Command | Output |
|--------|---------|--------|
| Android APK (universal) | `flutter build apk --release` | `build/app/outputs/flutter-apk/app-release.apk` |
| Android APK (split per ABI) | `flutter build apk --release --split-per-abi` | `build/app/outputs/flutter-apk/*.apk` |
| Android AAB (Play Store) | `flutter build appbundle --release` | `build/app/outputs/bundle/release/app-release.aab` |
| iOS (no codesign) | `flutter build ios --release --no-codesign` | `build/ios/iphoneos/Runner.app` |
| iOS IPA | `flutter build ipa --release` | `build/ios/ipa/*.ipa` |
| macOS | `flutter build macos --release` | `build/macos/Build/Products/Release/*.app` |
| Linux | `flutter build linux --release` | `build/linux/x64/release/bundle/` |
| Windows | `flutter build windows --release` | `build/windows/x64/runner/Release/` |
| Web | `flutter build web --release` | `build/web/` |
| Web (CanvasKit) | `flutter build web --release --web-renderer canvaskit` | `build/web/` |
| Web (size analysis) | `flutter build web --analyze-size` | size report on stdout |

See [BUILD_DEPLOY.md](BUILD_DEPLOY.md) for signing, packaging, and distribution.

## Maintenance

| Command | Purpose |
|---------|---------|
| `flutter clean` | Delete `build/` and `.dart_tool/` |
| `flutter pub get` | Resolve dependencies, refresh `pubspec.lock` |
| `flutter pub upgrade` | Upgrade within `pubspec.yaml` constraints |
| `flutter pub upgrade --major-versions` | Bump constraints to allow major upgrades |
| `flutter pub outdated` | List packages with newer versions |
| `flutter pub deps` | Show full dependency tree |
| `flutter pub cache repair` | Re-download every cached package |
| `flutter doctor` | Diagnose toolchain |
| `flutter doctor -v` | Verbose diagnose (includes detected SDK paths) |
| `flutter devices` | List runnable targets |
| `flutter emulators` | List Android emulators / iOS simulators available |
| `flutter precache --android --ios --macos --linux --windows --web` | Pre-download platform artifacts |
| `flutter upgrade` | Upgrade Flutter SDK (only when not using `fvm`) |
| `flutter channel stable` | Switch to stable channel |

## Useful Flag Cheat Sheet

| Flag | Effect |
|------|--------|
| `--debug` | Default; full hot-reload, asserts on, slow |
| `--profile` | JIT off, asserts off, DevTools on, **never on simulator/web** |
| `--release` | Production build; AOT, asserts off |
| `--dart-define=K=V` | Inject `String.fromEnvironment('K')` |
| `--dart-define-from-file=env.json` | Bulk-inject from a JSON file |
| `--flavor <name>` | Android/iOS product flavor |
| `--target=lib/alt_main.dart` | Use a different entry point |
| `--no-tree-shake-icons` | Keep all icon glyphs (debugging icon issues) |
| `--obfuscate --split-debug-info=symbols/` | AOT obfuscation (release only) |

## Single-Test Invocation Patterns

```bash
# By file
flutter test test/widget_test.dart

# By test name (regex match)
flutter test --name "Counter increments"

# By literal name
flutter test --plain-name "Counter increments smoke test"

# Single file with coverage
flutter test --coverage test/widget_test.dart

# Single file in verbose mode
flutter test test/widget_test.dart --reporter expanded
```

## Cross-References

- Test conventions: [TESTING_GUIDE.md](TESTING_GUIDE.md)
- Release builds: [BUILD_DEPLOY.md](BUILD_DEPLOY.md)
- Toolchain versions: [TECHNOLOGIES.md](TECHNOLOGIES.md)
- Toolchain setup: [getting-started/ENVIRONMENT_SETUP.md](getting-started/ENVIRONMENT_SETUP.md)
