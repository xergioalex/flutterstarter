# Technologies

This document is the inventory of every tool, package, and runtime version that `hello_world_flutter` relies on. Use it when bumping a dependency, debugging a toolchain mismatch, or preparing a fork. The single sources of truth are `pubspec.yaml`, `pubspec.lock`, `android/app/build.gradle.kts`, and `.metadata`; this table just makes them scannable.

## Runtime + SDK

| Item | Version / Constraint | Role | Where pinned |
|------|----------------------|------|--------------|
| Dart SDK | `^3.11.5` | Language + runtime | `pubspec.yaml` (`environment.sdk`) |
| Flutter SDK | `>=3.18.0-18.0.pre.54` (stable) | UI toolkit, build tool | Developer machine (`fvm` or system install) |
| Material 3 | bundled with Flutter | Design system (`useMaterial3: true` is the default) | `lib/main.dart` `ThemeData` |

## Direct Dependencies

| Package | Version | Role | Where pinned |
|---------|---------|------|--------------|
| `flutter` | from SDK | Widget toolkit, framework APIs | `pubspec.yaml` (`dependencies.flutter.sdk`) |
| `cupertino_icons` | `^1.0.8` | iOS-style icon font (used via `CupertinoIcons.*`) | `pubspec.yaml` |

## Direct Dev Dependencies

| Package | Version | Role | Where pinned |
|---------|---------|------|--------------|
| `flutter_test` | from SDK | Widget + unit test framework | `pubspec.yaml` (`dev_dependencies.flutter_test.sdk`) |
| `flutter_lints` | `^6.0.0` | Recommended Flutter lint set (consumed via `package:flutter_lints/flutter.yaml`) | `pubspec.yaml`, `analysis_options.yaml` |

The lockfile (`pubspec.lock`) holds the resolved transitive versions. Commit it.

## Android Toolchain

| Item | Version | Role | Where pinned |
|------|---------|------|--------------|
| Gradle Wrapper | repo-managed | Build orchestrator | `android/gradle/wrapper/gradle-wrapper.properties` |
| Android Gradle Plugin (AGP) | repo-managed | Android build plugin | `android/settings.gradle.kts` (`plugins`) |
| Kotlin (Android) | repo-managed | JVM language for the host | `android/settings.gradle.kts` |
| Java compatibility | `17` (`VERSION_17`) | `sourceCompatibility` / `targetCompatibility` / `jvmTarget` | `android/app/build.gradle.kts` |
| `compileSdk` | `flutter.compileSdkVersion` | Compile target | `android/app/build.gradle.kts` |
| `minSdk` | `flutter.minSdkVersion` | Minimum supported Android | `android/app/build.gradle.kts` |
| `targetSdk` | `flutter.targetSdkVersion` | Behavior target | `android/app/build.gradle.kts` |
| `applicationId` | `com.xergioalex.hello_world_flutter` | App identity on Play Store | `android/app/build.gradle.kts` |
| `namespace` | `com.xergioalex.hello_world_flutter` | R-class namespace | `android/app/build.gradle.kts` |
| Application label | `hello_world_flutter` | Launcher name | `android/app/src/main/AndroidManifest.xml` |

> The `flutter.*` values are pulled in by the Flutter Gradle plugin from your installed Flutter SDK. Bump the SDK and they bump too.

## iOS / macOS Toolchain

| Item | Version | Role | Where pinned |
|------|---------|------|--------------|
| Xcode | latest stable supported by current Flutter | Build, sign, archive | Developer machine |
| CocoaPods | bundled with Xcode tooling | Native dependency manager | `ios/Podfile`, `macos/Podfile` |
| iOS bundle id | `com.xergioalex.helloWorldFlutter` | App identity on App Store | `ios/Runner.xcodeproj/project.pbxproj` (`PRODUCT_BUNDLE_IDENTIFIER`) |
| iOS display name | `Hello World Flutter` | Springboard name | `ios/Runner/Info.plist` (`CFBundleDisplayName`) |
| iOS bundle name | `hello_world_flutter` | Internal | `ios/Runner/Info.plist` (`CFBundleName`) |
| Deployment target | from Flutter SDK default | Min iOS / macOS | `ios/Podfile`, `macos/Podfile` |

## Desktop Toolchain

| Item | Version | Role | Where pinned |
|------|---------|------|--------------|
| CMake | 3.13+ | Linux + Windows build system | Developer machine |
| Visual Studio Build Tools (Windows) | 2019 or later, "Desktop development with C++" | Windows compile + link | Developer machine |
| GTK 3 dev headers (Linux) | distro package | Linux UI integration | Developer machine |

## Web Toolchain

| Item | Version | Role | Where pinned |
|------|---------|------|--------------|
| Chrome (or Chromium) | recent stable | `flutter run -d chrome` debug target | Developer machine |
| Web title | `hello_world_flutter` | Browser tab + PWA name | `web/index.html`, `web/manifest.json` |
| Web manifest icons | 192 / 512 + maskable | PWA install icons | `web/manifest.json`, `web/icons/` |
| Web renderer | `auto` (default) — choose `canvaskit` or `html` per build | Rendering pipeline | `flutter build web --web-renderer ...` |

## Linting + Formatting

| Tool | Source | Role |
|------|--------|------|
| Dart analyzer | bundled with Flutter SDK | Type errors + lint engine |
| `flutter_lints` rule set | `package:flutter_lints/flutter.yaml` | Recommended lint rules |
| `dart format` | bundled with Dart SDK | Canonical formatter |
| `dart fix --apply` | bundled with Dart SDK | Auto-applies safe lint fixes |

Configuration lives in `analysis_options.yaml`.

## Bumping Versions

1. Edit `pubspec.yaml` (or the relevant Gradle / Pod / CMake file)
2. Run `flutter pub get`
3. Run `flutter analyze` and `flutter test`
4. Commit `pubspec.yaml` AND `pubspec.lock` together
5. Update the row in this table if a major version moves
6. See [DEVELOPMENT_COMMANDS.md](DEVELOPMENT_COMMANDS.md#maintenance) for the full command list

## Cross-References

- Rules: [STANDARDS.md](STANDARDS.md)
- Per-platform identifiers: [PLATFORMS.md](PLATFORMS.md)
- Rebrand checklist: [FORK_CUSTOMIZATION.md](FORK_CUSTOMIZATION.md)
