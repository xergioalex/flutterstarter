# flutter_starter

A clean, fully-documented **Flutter starter template** — a single Dart codebase under `lib/` shipping to **Android, iOS, macOS, Linux, Windows, and Web** with Material 3 theming, sensible lints, and a documentation system designed for both humans and AI coding assistants.

## Preview

The default counter sample running on macOS desktop:

![Counter app running on macOS desktop](assets/hello_world_demo.png)

The dev experience in Android Studio with hot reload and an Android emulator:

![Android Studio with main.dart open and an Android emulator running the app](assets/editor.png)

> **Forking this?** Walk [docs/FORK_CUSTOMIZATION.md](docs/FORK_CUSTOMIZATION.md) before merging product code — it lists every renameable identifier (Dart package name, applicationId, bundle ids, app display names, web title) in one place.

## Getting started (new to Flutter?)

If this is your first Flutter project on this machine, follow these in order:

1. [Environment setup](docs/getting-started/ENVIRONMENT_SETUP.md) — install Flutter SDK, Android Studio, Xcode, and verify `flutter doctor`
2. [Running the app](docs/getting-started/RUNNING_THE_APP.md) — step-by-step to run on each platform (Android, iOS, desktop, web)
3. [Troubleshooting](docs/getting-started/TROUBLESHOOTING.md) — fixes for the most common first-run errors
4. [KMP bonus](docs/getting-started/KMP_BONUS.md) — optional comparison if you also work with Kotlin Multiplatform

Already set up? Skip to the quick start below.

## Quick start

```bash
flutter pub get                  # Install dependencies
flutter run                      # Run on the default device (with hot reload)
flutter test                     # Run the test suite
flutter analyze                  # Static analysis (lints + type errors)
```

iOS builds require a Mac with Xcode installed. Open `ios/Runner.xcworkspace` (not `.xcodeproj`) for native iOS work.

## What's inside

- **`lib/`** — the Dart source (one file today: the counter sample)
- **`test/`** — `flutter_test` widget + unit tests
- **`android/`, `ios/`, `macos/`, `linux/`, `windows/`, `web/`** — per-platform host projects
- **`docs/`** — comprehensive documentation organized by topic
- **`.claude/`** — Claude Code skills and agents tuned for this repo
- **`AGENTS.md` / `CLAUDE.md`** — single source of truth for AI assistants (CLAUDE.md is a symlink)

## Documentation

| Topic | File |
|---|---|
| Architecture, layout, patterns | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Stack and versions | [docs/TECHNOLOGIES.md](docs/TECHNOLOGIES.md) |
| Dart/Flutter conventions | [docs/STANDARDS.md](docs/STANDARDS.md) |
| Commands cheat sheet | [docs/DEVELOPMENT_COMMANDS.md](docs/DEVELOPMENT_COMMANDS.md) |
| Testing | [docs/TESTING_GUIDE.md](docs/TESTING_GUIDE.md) |
| Per-platform notes | [docs/PLATFORMS.md](docs/PLATFORMS.md) |
| Build & release | [docs/BUILD_DEPLOY.md](docs/BUILD_DEPLOY.md) |
| Localization | [docs/I18N_GUIDE.md](docs/I18N_GUIDE.md) |
| Performance | [docs/PERFORMANCE.md](docs/PERFORMANCE.md) |
| Accessibility | [docs/ACCESSIBILITY.md](docs/ACCESSIBILITY.md) |
| Security | [docs/SECURITY.md](docs/SECURITY.md) |
| Fork customization | [docs/FORK_CUSTOMIZATION.md](docs/FORK_CUSTOMIZATION.md) |
| AI agents (master) | [AGENTS.md](AGENTS.md) |
| Skills & agents catalog | [.claude/README.md](.claude/README.md) |

## License

MIT — see project license file (or replace with your own when forking).

## Credits

Bootstrapped from `flutter create`. Documentation system inspired by the conventions used in KMPStarter and adapted to Flutter's idioms.
