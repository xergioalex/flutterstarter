---
name: fix-build
description: Diagnose and repair a failing Flutter, Gradle, CocoaPods, or Xcode build with a triage tree
---

# Skill: `/fix-build`

A failing build is rarely one root cause — it's usually a known-bad combination of toolchain versions, lock files, or platform-specific config. Walk this triage tree top-down.

## When to use

The user reports "build is broken", "won't compile", "pub get fails", "Android won't build", "iOS won't build", or pastes an error. Always start here before making any change.

## Inputs to confirm with the user

- **Which command failed** — `flutter pub get`, `flutter analyze`, `flutter build apk`, `flutter build ios`, `flutter run`, etc.
- **Error message** (verbatim, including the line that says "FAILURE" or "Exception")
- **Last working state** — did this just regress on a branch, or has it never worked on this machine?

## Procedure

### 0. Always start with `flutter doctor`

```bash
flutter doctor -v
```

If `flutter doctor` already flags issues (missing Android SDK component, Xcode license not accepted, missing CocoaPods), fix those first. Most "won't build" reports are doctor failures in disguise.

### 1. `flutter pub get` is failing

```bash
flutter pub get
```

Common causes:

- **Version conflict** — error mentions "version solving failed". Check `pubspec.yaml` constraints. Try `flutter pub upgrade --major-versions` (read-only) and `flutter pub outdated` to see the resolution graph.
- **Stale `pubspec.lock`** — delete and regenerate:
  ```bash
  rm pubspec.lock
  flutter pub get
  ```
- **Stale `.dart_tool/`** — `flutter clean && flutter pub get`
- **Network / pub.dev outage** — retry; check `https://status.pub.dev`

### 2. `flutter analyze` is failing

```bash
flutter analyze
```

This is type errors + lints. Read each error top-to-bottom; fixing the first usually resolves cascades.

- **Lint complaints** — apply auto-fixes:
  ```bash
  dart fix --apply
  dart format .
  ```
- **Generated file out of date** (e.g., `app_localizations.dart`):
  ```bash
  flutter gen-l10n
  ```
- **Type errors after a dependency bump** — read the changelog of the bumped package; the API may have changed.

### 3. `flutter build apk` / `flutter build appbundle` is failing

#### Gradle / Java / Kotlin issues

- **"Could not determine the dependencies of task ..."** — usually a Gradle daemon problem:
  ```bash
  cd android && ./gradlew --stop && cd ..
  flutter clean
  flutter pub get
  flutter build apk
  ```
- **"Java version" / "Kotlin version" mismatch** — `android/app/build.gradle.kts` pins `JavaVersion.VERSION_17`. Confirm `flutter doctor -v` reports a JDK ≥ 17. Set `JAVA_HOME` if needed.
- **"Minimum supported Gradle version is X"** — bump `android/gradle/wrapper/gradle-wrapper.properties` to that version.
- **"compileSdk version X is required by ..."** — a plugin requires a newer compileSdk. Check the plugin's `android/build.gradle` requirements and bump `compileSdk` in `android/app/build.gradle.kts` (it currently uses `flutter.compileSdkVersion`).
- **R8 errors** — disable temporarily by setting `isMinifyEnabled = false` in the release build type, confirm the build works, then add the missing ProGuard rules incrementally.

#### Manifest / resource issues

- **Missing `applicationId`** — confirm `android/app/build.gradle.kts` has both `namespace` and `applicationId` set to `com.xergioalex.hello_world_flutter` (or the forked equivalent).
- **Resource conflicts** — clean and retry: `flutter clean && flutter build apk`.

### 4. `flutter build ios` / `flutter build ipa` is failing

#### CocoaPods

- **"Could not find a `CocoaPods.specs` matching ..."**:
  ```bash
  cd ios && pod repo update && pod install && cd ..
  ```
- **"Unable to find a specification for ..."** — the plugin's pod is missing. Try:
  ```bash
  cd ios && rm Podfile.lock && pod install && cd ..
  ```

#### Xcode signing

- **"No signing certificate" / "No provisioning profile"** — open `ios/Runner.xcworkspace` in Xcode, select the `Runner` target, go to **Signing & Capabilities**, and select a team + automatic signing. CLI builds need this set first.

#### Build phases

- **"`[CP-User] [Hermes]` failed"** — try `flutter clean && cd ios && rm -rf Pods Podfile.lock && pod install && cd ..` then rebuild.

### 5. `flutter build macos` / `linux` / `windows` is failing

- **macOS** — same CocoaPods / Xcode triage as iOS, applied to `macos/Runner.xcworkspace`.
- **Linux** — confirm `clang`, `cmake`, `ninja-build`, `pkg-config`, and `libgtk-3-dev` are installed. `flutter doctor -v` lists what's missing.
- **Windows** — confirm Visual Studio 2022 with the "Desktop development with C++" workload is installed. `flutter doctor -v` flags it.

### 6. `flutter build web` is failing

- **"Failed to compile application"** — usually a Dart error masked by the JS pipeline. Run `flutter analyze` first.
- **Blank page in browser after deploy** — base href problem; rebuild with `--base-href "/your/sub/path/"`.
- **Plugin not supported on web** — check the plugin's `pubspec.yaml` for `web:` platform; if absent, you can't use it on web.

### 7. Hot reload isn't working

- Capital `R` for hot **restart** (resets state). Lowercase `r` for hot reload.
- If neither works, the change probably broke compilation — read the terminal for the actual error.
- Restart `flutter run` from scratch; some changes (adding assets, changing native code) require a full restart.

### 8. Nothing on the list matches

Last resort — full reset:

```bash
flutter clean
rm -rf .dart_tool/ pubspec.lock ios/Pods ios/Podfile.lock build/
flutter pub get
cd ios && pod install && cd ..       # If targeting iOS/macOS
flutter run
```

If this works, the failure was stale state. If it still fails, capture the full stack trace and file a focused bug report.

## Don't

- Pass `--no-verify` to bypass commit hooks "to make CI green" — fix the underlying issue
- Edit generated files (`pubspec.lock`, `ios/Podfile.lock`, `app_localizations.dart`) — regenerate them
- Bump the Flutter SDK channel (`flutter channel master`) to escape an error — that introduces a flood of new errors
- Delete `.dart_tool/` and `pubspec.lock` together unless you've tried less destructive steps first

## Do

- Read the error from the **first** "FAILURE" line down — earlier errors cause later ones
- Run `flutter doctor -v` before any other diagnostic
- Capture the failing command verbatim before you start changing things
- Try `flutter clean` early, but not first — it's destructive of build cache
- Keep the fix minimal — patch the root cause, don't refactor surrounding code
