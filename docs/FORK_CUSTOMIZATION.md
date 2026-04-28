# Fork Customization

Step-by-step rebrand checklist for turning a fresh fork of `flutter_starter` into your own product. Touches every file that carries the starter's identifiers — Dart package name, Android `applicationId` / namespace, iOS / macOS bundle ids, app display names, web title / manifest, desktop window titles, and platform icons.

For the procedural recipe an AI agent executes, see [.claude/skills/fork-rebrand.md](../.claude/skills/fork-rebrand.md). This document is the deeper rationale + per-file walkthrough.

## Identifiers in the starter

| Concept | Value | Where |
|---|---|---|
| Dart package name | `hello_world_flutter` | `pubspec.yaml` `name:`, all `package:hello_world_flutter/...` imports |
| Project description | `A new Flutter project.` | `pubspec.yaml` `description:` |
| Android `applicationId` / `namespace` | `com.xergioalex.hello_world_flutter` | `android/app/build.gradle.kts` |
| Android `android:label` | `hello_world_flutter` | `android/app/src/main/AndroidManifest.xml` |
| Android Kotlin package | `com.xergioalex.hello_world_flutter` | `android/app/src/main/kotlin/com/xergioalex/hello_world_flutter/MainActivity.kt` |
| iOS bundle id | `com.xergioalex.helloWorldFlutter` | `ios/Runner.xcodeproj/project.pbxproj` (`PRODUCT_BUNDLE_IDENTIFIER`) |
| iOS `CFBundleName` | `hello_world_flutter` | `ios/Runner/Info.plist` |
| iOS `CFBundleDisplayName` | `Hello World Flutter` | `ios/Runner/Info.plist` |
| macOS bundle id | (similar pattern) | `macos/Runner.xcodeproj/project.pbxproj` |
| Web `<title>` and meta | `hello_world_flutter` | `web/index.html` |
| Web manifest `name` / `short_name` | `hello_world_flutter` | `web/manifest.json` |
| Linux binary name | (uses project name) | `linux/CMakeLists.txt` |
| Windows binary name | (uses project name) | `windows/CMakeLists.txt` + `windows/runner/main.cpp` |

Choose your replacement values up front:

| Concept | Your value (example) |
|---|---|
| Dart package name (snake_case) | `acme_planner` |
| Description | `Acme planner application.` |
| Android applicationId / namespace (reverse-DNS) | `com.acme.planner` |
| iOS / macOS bundle id | `com.acme.planner` |
| Display name | `Acme Planner` |

## Step 1 — `pubspec.yaml`

```yaml
# pubspec.yaml
name: acme_planner                         # was hello_world_flutter
description: "Acme planner application."   # was "A new Flutter project."
```

Don't change the SDK constraints unless you have a reason.

## Step 2 — Rewrite Dart imports

Every file that imports `package:hello_world_flutter/...` must switch to your new name. From the repo root:

```bash
# macOS
grep -rl --include='*.dart' 'package:hello_world_flutter/' . \
  | xargs sed -i '' 's|package:hello_world_flutter/|package:acme_planner/|g'

# Linux (drop the empty '' after sed -i)
grep -rl --include='*.dart' 'package:hello_world_flutter/' . \
  | xargs sed -i 's|package:hello_world_flutter/|package:acme_planner/|g'
```

Verify nothing remains:

```bash
grep -rn --include='*.dart' 'package:hello_world_flutter/' .   # should print nothing
flutter pub get
flutter analyze
```

## Step 3 — Android

### 3a. `android/app/build.gradle.kts`

```kotlin
android {
    namespace = "com.acme.planner"            // was com.xergioalex.hello_world_flutter

    defaultConfig {
        applicationId = "com.acme.planner"    // same value as namespace
    }
}
```

### 3b. `android/app/src/main/AndroidManifest.xml`

```xml
<application
    android:label="Acme Planner"              <!-- was "hello_world_flutter" -->
    android:name="${applicationName}"
    android:icon="@mipmap/ic_launcher">
```

### 3c. Move the Kotlin `MainActivity` to the new package

The starter's `MainActivity.kt` lives at:

```
android/app/src/main/kotlin/com/xergioalex/hello_world_flutter/MainActivity.kt
```

Move it to match the new package:

```bash
mkdir -p android/app/src/main/kotlin/com/acme/planner
mv android/app/src/main/kotlin/com/xergioalex/hello_world_flutter/MainActivity.kt \
   android/app/src/main/kotlin/com/acme/planner/MainActivity.kt

# Update the package declaration inside the file
sed -i '' 's|package com.xergioalex.hello_world_flutter|package com.acme.planner|' \
  android/app/src/main/kotlin/com/acme/planner/MainActivity.kt

# Remove the old empty package directories
rm -rf android/app/src/main/kotlin/com/xergioalex
```

Verify the build:

```bash
flutter build apk --debug
```

## Step 4 — iOS

The safe path is via Xcode. Open the workspace (not the project):

```bash
open ios/Runner.xcworkspace
```

In Xcode → `Runner` project → `Runner` target → **General** tab:

- **Bundle Identifier** — set to `com.acme.planner`
- **Display Name** — set to `Acme Planner`

Or edit by hand:

- `ios/Runner.xcodeproj/project.pbxproj` — find `PRODUCT_BUNDLE_IDENTIFIER` (3 occurrences for Debug / Release / Profile) and replace with the new bundle id
- `ios/Runner/Info.plist`:
  ```xml
  <key>CFBundleName</key>
  <string>acme_planner</string>                <!-- was hello_world_flutter -->
  <key>CFBundleDisplayName</key>
  <string>Acme Planner</string>                <!-- was Hello World Flutter -->
  ```

## Step 5 — macOS

Open the workspace:

```bash
open macos/Runner.xcworkspace
```

Same pattern as iOS. Or edit:

- `macos/Runner.xcodeproj/project.pbxproj` — `PRODUCT_BUNDLE_IDENTIFIER`
- `macos/Runner/Configs/AppInfo.xcconfig` — `PRODUCT_NAME`, `PRODUCT_COPYRIGHT`

## Step 6 — Linux

`linux/CMakeLists.txt`:

```cmake
set(BINARY_NAME "acme_planner")              # was hello_world_flutter
set(APPLICATION_ID "com.acme.planner")
```

`linux/my_application.cc` — search for hardcoded title / app name strings (the starter sets `gtk_header_bar_set_title` to the project name) and update.

## Step 7 — Windows

`windows/CMakeLists.txt`:

```cmake
set(BINARY_NAME "acme_planner")
```

`windows/runner/main.cpp`:

```cpp
if (!window.Create(L"Acme Planner", origin, size)) {
  return EXIT_FAILURE;
}
```

`windows/runner/Runner.rc` — product / file metadata strings (relevant when shipping installers).

## Step 8 — Web

`web/index.html`:

```html
<meta name="apple-mobile-web-app-title" content="Acme Planner">
<title>Acme Planner</title>
<meta name="description" content="Acme planner application.">
```

`web/manifest.json`:

```json
{
  "name": "Acme Planner",
  "short_name": "Acme Planner",
  "description": "Acme planner application.",
  "start_url": ".",
  ...
}
```

## Step 9 — Repo metadata

### README.md

Replace `hello_world_flutter`, `flutter_starter`, and the project description with your fork's identity. Keep the structure (Getting started + Quick start + What's inside + Documentation + License).

### AGENTS.md

Update the "Project Overview", "Project Structure" tree, and any DON'T / DO entries that reference `hello_world_flutter` or `com.xergioalex.hello_world_flutter`.

`CLAUDE.md` is a symlink — don't edit it.

### docs/

Run a final grep across docs:

```bash
grep -rn --exclude-dir=.dart_tool --exclude-dir=build --exclude-dir=.git \
  -e 'hello_world_flutter' \
  -e 'com\.xergioalex\.hello_world_flutter' \
  -e 'Hello World Flutter' \
  .
```

Update each match to the new identity. Keep the structural conventions — only the strings change.

### `.metadata`

Leave alone. Flutter manages this file based on its template revisions.

## Step 10 — App icons & splash

The starter ships with the default Flutter blue launcher icons. Replace per platform:

- **Android** — `android/app/src/main/res/mipmap-*/ic_launcher.png` (5 densities)
- **iOS** — `ios/Runner/Assets.xcassets/AppIcon.appiconset/` (use Xcode's Asset Catalog editor)
- **macOS** — `macos/Runner/Assets.xcassets/AppIcon.appiconset/`
- **Web** — `web/icons/Icon-{192,512,maskable-192,maskable-512}.png` and `web/favicon.png`
- **Linux** — typically a `.desktop` file with an icon path (see your packaging tool)
- **Windows** — `windows/runner/resources/app_icon.ico`

The [`flutter_launcher_icons`](https://pub.dev/packages/flutter_launcher_icons) package automates this from a single source PNG:

```yaml
dev_dependencies:
  flutter_launcher_icons: ^<current-version>

flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/branding/icon.png"
  min_sdk_android: 21
  web:
    generate: true
    image_path: "assets/branding/icon.png"
  windows:
    generate: true
    image_path: "assets/branding/icon.png"
  macos:
    generate: true
    image_path: "assets/branding/icon.png"
```

```bash
flutter pub run flutter_launcher_icons
```

For splash screens, use [`flutter_native_splash`](https://pub.dev/packages/flutter_native_splash) similarly.

## Step 11 — Reset git history (optional)

If you want a clean history in your fork:

```bash
rm -rf .git
git init
git add .
git commit -m "chore: bootstrap acme_planner from flutter_starter"
```

This is **destructive** of the upstream attribution. Confirm with the team before doing it. An alternative is to keep history and add a `chore:` commit on top with the rebrand.

## Step 12 — Verify end-to-end

```bash
flutter clean
flutter pub get
flutter analyze
flutter test
flutter build apk --debug
flutter build ios --debug --no-codesign        # only if shipping iOS
flutter build macos --debug                    # only if shipping macOS
flutter build linux --debug                    # only if shipping Linux
flutter build windows --debug                  # only if shipping Windows
flutter build web                              # only if shipping web
```

If any target fails, the rebrand missed a place — re-run the grep in Step 9.

## Common pitfalls

- **Forgot to move `MainActivity.kt`** — Gradle builds with the old path; the app crashes on launch with `ClassNotFoundException`
- **Updated `pubspec.yaml` `name:` but not the imports** — `flutter pub get` fails with "package not found"
- **Same import rewritten twice** — using `sed` without `-i ''` on macOS leaves backup files; use the version above
- **Bundle id collision** — picking a bundle id that's already registered in another team's App Store Connect; chose a unique one and register it before signing
- **App icons forgotten** — the most obvious sign of a fresh fork on a store listing

## See also

- [.claude/skills/fork-rebrand.md](../.claude/skills/fork-rebrand.md) — the procedural recipe an AI agent executes
- [PLATFORMS.md](PLATFORMS.md) — per-platform identifier reference
- [BUILD_DEPLOY.md](BUILD_DEPLOY.md) — once renamed, build a release artifact
