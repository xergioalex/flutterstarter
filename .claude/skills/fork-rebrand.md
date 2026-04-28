---
name: fork-rebrand
description: Walk a fresh fork through Dart name, applicationId, namespace, bundle id, app display name across every platform
---

# Skill: `/fork-rebrand`

Rename every identifier in a fresh fork of `flutter_starter` so the product is yours: Dart package name, all imports, Android `applicationId` / `namespace`, iOS bundle id, macOS bundle id, app display names, and per-platform window titles.

This skill **executes** the changes. The deeper rationale and per-file walkthrough lives in [docs/FORK_CUSTOMIZATION.md](../../docs/FORK_CUSTOMIZATION.md).

## When to use

The user has just forked the starter and asks to "rebrand", "rename the app", "change the package name", or "set up a new product".

## Inputs to confirm with the user

- **New Dart package name** (snake_case, lowercase) — e.g., `acme_planner`
- **New Android applicationId / namespace** (reverse-DNS) — e.g., `com.acme.planner`
- **New iOS bundle id** — e.g., `com.acme.planner` (CamelCase suffix is fine but lowercase reads cleaner)
- **New display name** — e.g., `Acme Planner` (used on home screen, App Store, web tab)
- **New macOS bundle id** — usually the same as iOS

## Procedure

The starter currently uses these identifiers — replace them everywhere:

| Concept | Current value |
|---|---|
| Dart package name | `hello_world_flutter` |
| Android `applicationId` / `namespace` | `com.xergioalex.hello_world_flutter` |
| Android `android:label` | `hello_world_flutter` |
| iOS `CFBundleName` | `hello_world_flutter` |
| iOS `CFBundleDisplayName` | `Hello World Flutter` |
| iOS bundle id (in pbxproj `PRODUCT_BUNDLE_IDENTIFIER`) | `com.xergioalex.helloWorldFlutter` |
| macOS bundle id | (set in `macos/Runner.xcodeproj/project.pbxproj`) |
| Web `<title>` and `manifest.json` `name` | `hello_world_flutter` |
| Window title (Linux / Windows runners) | uses the project name |

### 1. Update `pubspec.yaml`

```yaml
# pubspec.yaml
name: acme_planner                       # was: hello_world_flutter
description: "Acme planner application." # was: "A new Flutter project."
```

### 2. Rewrite all Dart imports

```bash
# from repo root
grep -rl --include='*.dart' 'package:hello_world_flutter/' . \
  | xargs sed -i '' 's|package:hello_world_flutter/|package:acme_planner/|g'   # macOS
# Linux: drop the empty '' after sed -i
```

Verify:

```bash
grep -rn --include='*.dart' 'package:hello_world_flutter/' .   # Should print nothing
flutter pub get
flutter analyze
```

### 3. Update Android

Edit `android/app/build.gradle.kts`:

```kotlin
android {
    namespace = "com.acme.planner"                  // was "com.xergioalex.hello_world_flutter"

    defaultConfig {
        applicationId = "com.acme.planner"          // same value
    }
}
```

Edit `android/app/src/main/AndroidManifest.xml`:

```xml
<application
    android:label="Acme Planner"                    <!-- was "hello_world_flutter" -->
    ...>
```

Move the `MainActivity.kt` to the new package directory. The starter's `MainActivity` lives at `android/app/src/main/kotlin/com/xergioalex/hello_world_flutter/MainActivity.kt`. Recreate the folder structure under the new package and update its `package` declaration:

```bash
mkdir -p android/app/src/main/kotlin/com/acme/planner
mv android/app/src/main/kotlin/com/xergioalex/hello_world_flutter/MainActivity.kt \
   android/app/src/main/kotlin/com/acme/planner/MainActivity.kt
# Edit the file: change `package com.xergioalex.hello_world_flutter` to `package com.acme.planner`
# Then remove the empty old directory tree
rm -rf android/app/src/main/kotlin/com/xergioalex
```

### 4. Update iOS

Open `ios/Runner.xcworkspace` in Xcode (recommended way to avoid breaking the pbxproj):

1. Select the `Runner` project → `Runner` target → **General** tab.
2. **Bundle Identifier** — set to `com.acme.planner`.
3. **Display Name** — set to `Acme Planner`.

Or edit by hand:

- `ios/Runner.xcodeproj/project.pbxproj` — find `PRODUCT_BUNDLE_IDENTIFIER` (3 occurrences: Debug, Release, Profile) and replace.
- `ios/Runner/Info.plist` — change `CFBundleName` (`hello_world_flutter`) and `CFBundleDisplayName` (`Hello World Flutter`).

### 5. Update macOS

Open `macos/Runner.xcworkspace` in Xcode and set the same Bundle Identifier + Display Name. Or edit:

- `macos/Runner.xcodeproj/project.pbxproj` — `PRODUCT_BUNDLE_IDENTIFIER`
- `macos/Runner/Configs/AppInfo.xcconfig` — `PRODUCT_NAME` and `PRODUCT_COPYRIGHT`

### 6. Update Linux

Edit `linux/CMakeLists.txt`:

```cmake
set(BINARY_NAME "acme_planner")          # was "hello_world_flutter"
set(APPLICATION_ID "com.acme.planner")
```

Edit `linux/my_application.cc` if the window title is hardcoded there:

```cpp
gtk_header_bar_set_title(header_bar, "Acme Planner");
```

### 7. Update Windows

Edit `windows/CMakeLists.txt`:

```cmake
set(BINARY_NAME "acme_planner")
```

Edit `windows/runner/main.cpp`:

```cpp
if (!window.Create(L"Acme Planner", origin, size)) { ... }
```

Edit `windows/runner/Runner.rc` for product/file metadata strings if you ship installers.

### 8. Update Web

Edit `web/index.html`:

```html
<meta name="apple-mobile-web-app-title" content="Acme Planner">
<title>Acme Planner</title>
```

Edit `web/manifest.json`:

```json
{
  "name": "Acme Planner",
  "short_name": "Acme Planner",
  "description": "Acme planner application."
}
```

### 9. Update repo metadata

- **README.md** — replace `hello_world_flutter` and the project description.
- **AGENTS.md** — replace identifier mentions in the "Project Overview", "Project Structure", and DON'T/DO sections that reference `hello_world_flutter`.
- **docs/** — grep for `hello_world_flutter` and `com.xergioalex.hello_world_flutter` and replace.
- **`.metadata`** — leave alone; it's managed by Flutter.

```bash
grep -rn 'hello_world_flutter\|com\.xergioalex\.hello_world_flutter\|Hello World Flutter' \
  --exclude-dir=.dart_tool --exclude-dir=build --exclude-dir=.git .
```

### 10. Replace app icons + splash

The starter ships with the default Flutter blue icons. Replace them:

- **Android** — `android/app/src/main/res/mipmap-*/ic_launcher.png` (5 densities)
- **iOS** — `ios/Runner/Assets.xcassets/AppIcon.appiconset/` (use Xcode's icon set editor)
- **macOS** — `macos/Runner/Assets.xcassets/AppIcon.appiconset/`
- **Web** — `web/icons/Icon-{192,512,maskable-192,maskable-512}.png` and `web/favicon.png`
- **Linux** — typically distributed as a `.desktop` file with an icon path
- **Windows** — `windows/runner/resources/app_icon.ico`

Consider the `flutter_launcher_icons` package to automate this from a single source PNG.

### 11. Reset git history (optional)

If this is a fresh fork and you want a clean history:

```bash
rm -rf .git
git init
git add .
git commit -m "chore: bootstrap acme_planner from flutter_starter"
```

Confirm with the user before doing this — it's destructive of attribution.

### 12. Verify end-to-end

```bash
flutter clean
flutter pub get
flutter analyze
flutter test
flutter build apk --debug
flutter build ios --debug --no-codesign
flutter build web
```

If any target you ship to fails, the rebrand missed a place — re-run the grep in step 9.

## Don't

- Skip the import rewrite (step 2) — Dart code referencing `package:hello_world_flutter/...` won't compile after the rename
- Edit `pbxproj` files blindly — open Xcode if you're not certain
- Leave the old MainActivity package directory — empty package paths confuse Gradle
- Run `flutter pub get` before fixing imports — the package name in `pubspec.yaml` must match the imports
- Forget the icons — the default Flutter blue icon is an obvious giveaway in the App Store / Play Store

## Do

- Use the same bundle id for iOS and macOS unless you have a reason not to
- Keep `applicationId` and `namespace` identical on Android (current convention)
- Run `flutter clean && flutter pub get` once after the rename to flush stale caches
- Update [README.md](../../README.md) and [AGENTS.md](../../AGENTS.md) — first impressions for the next fork
- Confirm with `git status` that no `lib/` files were inadvertently moved
