# Platforms

This document covers the per-platform host projects under `android/`, `ios/`, `macos/`, `linux/`, `windows/`, `web/`. Each section lists where the host code lives, the key configuration files, common gotchas, signing/identifier locations, and plugin compatibility notes. The Dart code in `lib/` is platform-agnostic; this document is exclusively about the native shells.

The actual identifiers used by this starter:

- **Dart package name:** `hello_world_flutter`
- **Android applicationId / namespace:** `com.xergioalex.hello_world_flutter`
- **iOS bundle id:** `com.xergioalex.helloWorldFlutter`
- **iOS display name:** `Hello World Flutter`
- **Web title / manifest name:** `hello_world_flutter`

When forking, every one of these MUST change. See [FORK_CUSTOMIZATION.md](FORK_CUSTOMIZATION.md).

## Android

**Host project:** `android/`

| File | Role |
|------|------|
| `android/app/build.gradle.kts` | `applicationId`, `namespace`, SDK levels, build types, signing |
| `android/app/src/main/AndroidManifest.xml` | `android:label`, activities, intents, queries |
| `android/app/src/main/kotlin/com/xergioalex/hello_world_flutter/MainActivity.kt` | `MainActivity : FlutterActivity` |
| `android/build.gradle.kts` (root) | Repos, top-level Gradle config |
| `android/settings.gradle.kts` | AGP, Kotlin, Flutter plugin versions |
| `android/gradle/wrapper/gradle-wrapper.properties` | Gradle version |
| `android/key.properties` (gitignored) | Release signing keys |

**Identifiers (this starter):**

- `applicationId = "com.xergioalex.hello_world_flutter"`
- `namespace = "com.xergioalex.hello_world_flutter"`
- `android:label="hello_world_flutter"`
- `compileSdk` / `minSdk` / `targetSdk` come from the Flutter SDK (`flutter.compileSdkVersion`, etc.)

**Java / Kotlin compatibility:** `JavaVersion.VERSION_17` (`sourceCompatibility`, `targetCompatibility`, `kotlinOptions.jvmTarget`).

**Signing (default = debug):**

```kotlin
buildTypes {
    release {
        // TODO: Add your own signing config for the release build.
        signingConfig = signingConfigs.getByName("debug")
    }
}
```

For Play Store, switch to a release `signingConfig` populated from `android/key.properties`. See [BUILD_DEPLOY.md - Android](BUILD_DEPLOY.md#android).

**Common gotchas:**

- Java mismatch: install JDK 17 and verify `flutter doctor -v` reports it
- Gradle Wrapper bumps require a `flutter clean`
- Adding native plugins may force `minSdk` upward — check the plugin's README
- ProGuard / R8 is enabled implicitly in release; add keep rules in `android/app/proguard-rules.pro`

## iOS

**Host project:** `ios/`

| File | Role |
|------|------|
| `ios/Runner.xcworkspace` | Open this in Xcode (NOT `.xcodeproj`) |
| `ios/Runner/Info.plist` | `CFBundleDisplayName`, `CFBundleName`, capabilities |
| `ios/Runner.xcodeproj/project.pbxproj` | `PRODUCT_BUNDLE_IDENTIFIER`, build configs |
| `ios/Runner/AppDelegate.swift` | App lifecycle hooks, plugin registration |
| `ios/Podfile` | CocoaPods deps + iOS deployment target |
| `ios/Runner.xcodeproj/project.pbxproj` (signing fields) | Team, provisioning profile |

**Identifiers (this starter):**

- `CFBundleDisplayName = Hello World Flutter`
- `CFBundleName = hello_world_flutter`
- `PRODUCT_BUNDLE_IDENTIFIER = com.xergioalex.helloWorldFlutter`

**Signing:** in Xcode → Runner → Signing & Capabilities → set Team. CI signs via fastlane Match or App Store Connect API key — see [BUILD_DEPLOY.md - iOS](BUILD_DEPLOY.md#ios).

**Common gotchas:**

- After `flutter pub get`, run `cd ios && pod install` if a plugin was added
- Xcode caches aggressively — when build errors look impossible, Product → Clean Build Folder
- `FLUTTER_BUILD_NAME` and `FLUTTER_BUILD_NUMBER` come from `pubspec.yaml`'s `version: 1.0.0+1` — never hand-edit `Info.plist` for these
- iOS sim does not support `--profile`; use a real device
- `LSRequiresIPhoneOS` is `true` — this starter is iPhone/iPad only, not Apple TV / Watch

## macOS

**Host project:** `macos/`

| File | Role |
|------|------|
| `macos/Runner.xcworkspace` | Open in Xcode |
| `macos/Runner/Configs/AppInfo.xcconfig` | Bundle id, copyright, version |
| `macos/Runner/MainFlutterWindow.swift` | Window class, default size |
| `macos/Runner/AppDelegate.swift` | NSApplicationDelegate hooks |
| `macos/Runner/DebugProfile.entitlements` | Sandbox + capabilities (debug/profile) |
| `macos/Runner/Release.entitlements` | Sandbox + capabilities (release) |
| `macos/Podfile` | CocoaPods deps, deployment target |

**Identifiers:** edit `macos/Runner/Configs/AppInfo.xcconfig`:

```
PRODUCT_NAME = hello_world_flutter
PRODUCT_BUNDLE_IDENTIFIER = com.xergioalex.helloWorldFlutter
PRODUCT_COPYRIGHT = Copyright (c) 2026 You.
```

**Common gotchas:**

- macOS apps are sandboxed by default — network access requires `com.apple.security.network.client` in entitlements
- Notarization is mandatory for distribution outside the App Store. See [BUILD_DEPLOY.md - macOS](BUILD_DEPLOY.md#macos)
- Window size defaults are in `MainFlutterWindow.swift` — change there, not in Dart

## Linux

**Host project:** `linux/`

| File | Role |
|------|------|
| `linux/CMakeLists.txt` | Top-level CMake; sets `BINARY_NAME` |
| `linux/runner/CMakeLists.txt` | Runner build config |
| `linux/runner/main.cc` | Bootstraps the Flutter engine |
| `linux/runner/my_application.cc` | GTK window class, default geometry, title |
| `linux/flutter/generated_plugin_registrant.cc` | Auto-generated; do not edit |

**Identifiers:** edit `BINARY_NAME` in `linux/CMakeLists.txt` and the `gtk_header_bar_set_title` call in `linux/runner/my_application.cc` to set the window title.

**Common gotchas:**

- Need `libgtk-3-dev`, `libblkid-dev`, `liblzma-dev`, `cmake`, `ninja-build`, `pkg-config`, `clang` — see [getting-started/ENVIRONMENT_SETUP.md](getting-started/ENVIRONMENT_SETUP.md)
- Many pub.dev plugins are mobile-only; check `platforms:` in their pubspec
- File-system access is unrestricted (no sandbox) but be respectful of XDG dirs

## Windows

**Host project:** `windows/`

| File | Role |
|------|------|
| `windows/CMakeLists.txt` | Top-level CMake; sets `BINARY_NAME` |
| `windows/runner/CMakeLists.txt` | Runner build config |
| `windows/runner/main.cpp` | Bootstraps the Flutter engine |
| `windows/runner/flutter_window.cpp` | Native window class |
| `windows/runner/Runner.rc` | Version info, icon |
| `windows/runner/runner.exe.manifest` | Per-monitor DPI, etc. |

**Identifiers:** `BINARY_NAME` in `windows/CMakeLists.txt`, version metadata in `windows/runner/Runner.rc`, window title in `windows/runner/main.cpp`'s `CreateAndShow` call.

**Common gotchas:**

- Requires Visual Studio 2019+ with the "Desktop development with C++" workload
- Long path support: enable Windows long paths if your project lives deep
- For MSIX packaging see [BUILD_DEPLOY.md - Windows](BUILD_DEPLOY.md#windows)

## Web

**Host project:** `web/`

| File | Role |
|------|------|
| `web/index.html` | Page shell, `<base href>`, meta tags, bootstrap script |
| `web/manifest.json` | PWA manifest (name, icons, theme color) |
| `web/icons/Icon-*.png` | PWA icons (192/512 + maskable variants) |
| `web/favicon.png` | Browser tab icon |
| `web/flutter_bootstrap.js` | Generated at build; loads engine |

**Identifiers (this starter):**

- `<title>hello_world_flutter</title>` in `web/index.html`
- `apple-mobile-web-app-title = hello_world_flutter`
- `manifest.json` `name` / `short_name` = `hello_world_flutter`
- `manifest.json` theme/background color = `#0175C2`

**Renderers:**

| Renderer | When |
|----------|------|
| `auto` (default) | Mobile browsers get HTML, desktop gets CanvasKit |
| `canvaskit` | Desktop-class fidelity (Skia in WASM); ~2 MB extra |
| `html` | Smallest bundle, slightly lower fidelity |

Set via `flutter run --web-renderer ...` or `flutter build web --web-renderer ...`.

**Common gotchas:**

- `<base href="$FLUTTER_BASE_HREF">` is replaced at build time — don't hand-edit
- Subpath hosting: `flutter build web --base-href /myapp/`
- CORS issues are server-side, not Flutter — configure your host
- `dart:io` is unavailable on web; gate with `kIsWeb` from `package:flutter/foundation.dart`
- Service worker caches aggressively — bump `serviceWorkerVersion` in `index.html` after deploys

## Plugin Compatibility Caveats

When you add a `package:foo` dependency, check its `platforms:` declaration on pub.dev. Many community plugins only declare `android` and `ios`. If you target macOS / Linux / Windows / Web, the plugin must declare those — otherwise you must:

1. Conditional-import a stub (`dart:io` `Platform.isXxx` + a fallback class), or
2. Write the missing platform implementation, or
3. Drop the plugin

Document any plugin with reduced platform coverage in the relevant feature folder's README and in [TECHNOLOGIES.md](TECHNOLOGIES.md).

## Cross-References

- Setup per platform: [getting-started/ENVIRONMENT_SETUP.md](getting-started/ENVIRONMENT_SETUP.md)
- Release per platform: [BUILD_DEPLOY.md](BUILD_DEPLOY.md)
- Rebrand walkthrough: [FORK_CUSTOMIZATION.md](FORK_CUSTOMIZATION.md)
- Master rules: [AGENTS.md](../AGENTS.md)
