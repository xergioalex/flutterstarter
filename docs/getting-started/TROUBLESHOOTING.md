# Troubleshooting

Common errors when setting up, running, building, or releasing this Flutter starter — and how to fix them. Organized by symptom. For the structured triage tree an AI agent walks, see [.claude/skills/fix-build.md](../../.claude/skills/fix-build.md).

## Table of contents

- [`flutter doctor`](#flutter-doctor)
- [`flutter pub get`](#flutter-pub-get)
- [`flutter analyze`](#flutter-analyze)
- [Hot reload](#hot-reload)
- [Android](#android)
- [iOS / macOS](#ios--macos)
- [Linux](#linux)
- [Windows](#windows)
- [Web](#web)
- [Tests](#tests)

---

## `flutter doctor`

### "Android licenses not accepted"

```bash
flutter doctor --android-licenses
```

Press `y` for each. Required once per machine.

### "Unable to find bundled Java version"

The Android Gradle plugin needs JDK 17. Set `JAVA_HOME`:

```bash
# macOS
export JAVA_HOME=$(/usr/libexec/java_home -v 17)

# Linux
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64

# Windows (PowerShell)
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
```

Add to your shell profile so it persists across sessions.

### "Xcode installation is incomplete"

Open Xcode once to accept the license, then:

```bash
sudo xcodebuild -license accept
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
```

### "CocoaPods not installed"

```bash
sudo gem install cocoapods
# or
brew install cocoapods
```

### "Visual Studio not installed" (Windows)

Install Visual Studio 2022 Community with the "Desktop development with C++" workload.

---

## `flutter pub get`

### "Version solving failed"

A dependency conflict — two packages depend on incompatible versions of a third. Read the error message; it names the conflicting packages.

```bash
flutter pub outdated                           # see the resolution graph
flutter pub upgrade --major-versions           # try to resolve to newer majors
```

If still stuck:

```bash
rm pubspec.lock
flutter pub get
```

As a last resort, pin a transitive via `dependency_overrides` in `pubspec.yaml` (treat as a temporary workaround, not a fix).

### "Could not find a file named pubspec.yaml"

You're not in the repo root. `cd` into it.

### "Failed to host network"

Network / pub.dev outage. Retry; check `https://status.pub.dev`.

---

## `flutter analyze`

### Lint warnings after a dependency bump

The package's API changed. Read its CHANGELOG for migration notes. Auto-fixes:

```bash
dart fix --apply
dart format .
```

If `flutter analyze` complains about `app_localizations.dart`, regenerate:

```bash
flutter gen-l10n
```

### "Target of URI doesn't exist: 'package:hello_world_flutter/...'"

The `pubspec.yaml` `name:` and the import don't match. Either:

- Run `flutter pub get` (if the import was already correct)
- Fix the import (e.g., after a fork rebrand — see [FORK_CUSTOMIZATION.md](../FORK_CUSTOMIZATION.md))

---

## Hot reload

### `r` doesn't pick up my change

Hot reload can't apply:

- Changes to `main()`
- Changes to `initState` or `dispose`
- Changes to global / static variables
- Asset additions
- Native code (Android / iOS) changes

Press `R` (capital, hot **restart**) instead. If that doesn't pick it up, stop with `q` and re-run `flutter run`.

### "Hot reload was rejected"

You introduced a compile error. Read the terminal — Flutter prints the file + line.

### Animations are paused after hot reload

Hot reload restarts widget trees but preserves controller state. If an `AnimationController` is in a weird state, hot restart with `R` resets it.

---

## Android

### "Could not determine the dependencies of task..."

Gradle daemon problem:

```bash
cd android && ./gradlew --stop && cd ..
flutter clean
flutter pub get
flutter run
```

### "compileSdk version 34 is required by..."

A plugin needs a newer compileSdk than `flutter.compileSdkVersion` provides. Bump it explicitly in `android/app/build.gradle.kts`:

```kotlin
android {
    compileSdk = 34          // override flutter.compileSdkVersion
}
```

### "Execution failed for task ':app:processDebugResources'"

Resource conflict between Flutter / a plugin / your app. Clean and retry:

```bash
flutter clean
flutter pub get
flutter run
```

### "Minimum supported Gradle version is X.Y"

Bump the wrapper version in `android/gradle/wrapper/gradle-wrapper.properties`:

```
distributionUrl=https\://services.gradle.org/distributions/gradle-X.Y-all.zip
```

### "Plugin requires a higher minSdkVersion"

A plugin needs a higher `minSdk` than the project's. The starter inherits from `flutter.minSdkVersion`. Override in `android/app/build.gradle.kts`:

```kotlin
defaultConfig {
    minSdk = 24                          // for example
}
```

This drops support for older Android versions — confirm the trade-off.

### Device "unauthorized" in `adb devices`

On the phone, re-accept the "Allow USB debugging" prompt. If the prompt doesn't appear:

```bash
adb kill-server
adb start-server
adb devices
```

---

## iOS / macOS

### "No signing certificate" / "No provisioning profile"

Open Xcode:

```bash
open ios/Runner.xcworkspace
```

`Runner` → **Signing & Capabilities** → check **Automatically manage signing** → pick a Team. Sign in to your Apple ID at **Settings → Accounts** if needed.

### "Failed to register bundle identifier"

Two possibilities:

1. The bundle id is already taken in another team's account. Pick a unique one.
2. The id isn't registered in App Store Connect yet — register it at `https://developer.apple.com/account/resources/identifiers`.

### "Unable to find a specification for ..." (CocoaPods)

```bash
cd ios
rm Podfile.lock
pod repo update
pod install
cd ..
```

### "Pods sandbox is out of date" (Xcode build)

```bash
cd ios && pod install && cd ..
flutter run
```

### Build hangs at "Running pod install"

CocoaPods specs repo is huge. First-time fetch can take 10+ minutes. Subsequent runs are fast. If it really hangs:

```bash
cd ios && rm -rf ~/.cocoapods/repos/trunk && pod repo update && cd ..
```

### "[CP-User] [Hermes] failed"

Stale pods + dart_tool. Full reset:

```bash
flutter clean
cd ios && rm -rf Pods Podfile.lock && pod install && cd ..
flutter run
```

### iOS Simulator doesn't appear in `flutter devices`

```bash
open -a Simulator                # launch it first
```

Then re-run `flutter devices`. Sometimes Xcode needs to download the iOS runtime — Xcode → **Settings → Platforms** → install.

---

## Linux

### "Required package 'libgtk-3-dev' not installed"

```bash
sudo apt-get install libgtk-3-dev
```

### "ninja: not found"

```bash
sudo apt-get install ninja-build
```

### Build succeeds but window is blank

GPU driver issue — fall back to software rendering:

```bash
LIBGL_ALWAYS_SOFTWARE=1 ./build/linux/x64/debug/bundle/<app>
```

If that works, your GL drivers need updating.

---

## Windows

### "Visual Studio not detected" but it's installed

`flutter doctor` looks for the **C++ workload**. Open Visual Studio Installer → **Modify** → check **Desktop development with C++**.

### "MSBuild error MSB8020"

Update Visual Studio to the latest 2022 release.

### Long path errors

Windows has a 260-char path limit by default. Enable long paths:

- Run `regedit` as administrator
- Navigate to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem`
- Set `LongPathsEnabled` to `1`
- Reboot

---

## Web

### "Failed to compile application"

Usually a Dart error masked by the JS pipeline. Run:

```bash
flutter analyze
```

Fix Dart errors first, then retry the web build.

### Blank page after deploy

The base href is wrong for the deploy path. Rebuild:

```bash
flutter build web --release --base-href "/your/sub/path/"
```

Or for root deploys: `--base-href "/"`.

### "404 Not Found" on a sub-route after refresh

The hosting target doesn't have an SPA fallback. Configure it (see [BUILD_DEPLOY.md](../BUILD_DEPLOY.md) → Web → Hosting targets).

### Plugin "doesn't support web"

Check the plugin's `pubspec.yaml` for the `web` platform. If absent, you can't use it on web — find an alternative or write a Dart-only fallback.

### "DartCompilerException: Hot restart not supported in release mode"

You're running `--release`; hot reload only works in debug mode. Use `flutter run` (no `--release` flag) for development.

---

## Tests

### "ProviderNotFoundException" / "No MaterialLocalizations found"

The widget under test isn't wrapped in `MaterialApp`. Wrap it:

```dart
await tester.pumpWidget(
  MaterialApp(home: Scaffold(body: <widget under test>)),
);
```

### "Test timed out" / `pumpAndSettle` hangs

The widget has an infinite animation. Replace `pumpAndSettle()` with a fixed `pump(Duration(...))`.

### Golden tests fail on a new machine

Goldens are sensitive to host text rendering. Either:

- Regenerate locally: `flutter test --update-goldens`, then commit (only if intentional)
- Gate goldens on CI only — generate them in CI, compare against the CI-generated reference

---

## When nothing on this list matches

Last-resort full reset:

```bash
flutter clean
rm -rf .dart_tool/ pubspec.lock ios/Pods ios/Podfile.lock build/
flutter pub get
cd ios && pod install && cd ..       # if targeting iOS / macOS
flutter doctor -v                    # confirm clean
flutter run
```

If this works, the failure was stale state. If it still fails, capture the full stack trace and:

- Check the Flutter issue tracker: `https://github.com/flutter/flutter/issues`
- Run [.claude/skills/fix-build.md](../../.claude/skills/fix-build.md) top-to-bottom for a structured triage
- File a focused bug report with the reproduction steps

## See also

- [.claude/skills/fix-build.md](../../.claude/skills/fix-build.md) — structured triage tree
- [ENVIRONMENT_SETUP.md](ENVIRONMENT_SETUP.md) — initial setup
- [DEVELOPMENT_COMMANDS.md](../DEVELOPMENT_COMMANDS.md) — command reference
