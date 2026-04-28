# Build & Deploy

How to produce shippable artifacts for each platform this starter targets — Android, iOS, macOS, Linux, Windows, and Web — and the path from a built artifact to a customer install. This file complements [DEVELOPMENT_COMMANDS.md](DEVELOPMENT_COMMANDS.md), which covers the dev-time `flutter run` and `flutter test` flows.

For per-target step-by-step procedures, the procedural recipes live in `.claude/skills/release-*.md` files.

## Versioning model

`pubspec.yaml`:

```yaml
version: 1.0.1+2
```

| Field | Maps to (Android) | Maps to (iOS / macOS) | Rule |
|---|---|---|---|
| `1.0.1` (before `+`) | `versionName` | `CFBundleShortVersionString` | Visible to users |
| `2` (after `+`) | `versionCode` | `CFBundleVersion` | Monotonically increases — stores reject duplicates |

Bump the integer build code on **every** store upload, even if the visible version is unchanged.

## Android

### APK vs AAB

- **APK** — single-file install. Use for sideloading, internal QA distribution, or non-Play Store hosts.
- **AAB (Android App Bundle)** — Play Store's preferred format. Smaller per-device installs (Play Store re-signs and slices per ABI/density).

```bash
flutter build apk --release                 # build/app/outputs/flutter-apk/app-release.apk
flutter build apk --split-per-abi --release # one APK per ABI (smaller files)
flutter build appbundle --release           # build/app/outputs/bundle/release/app-release.aab
```

### Signing

The starter ships with `signingConfig = signingConfigs.getByName("debug")` for the release build type — this is **not acceptable for a Play Store upload**. Replace with a real signing config:

1. Generate an upload keystore (one-time, store outside the repo):

   ```bash
   keytool -genkey -v -keystore ~/keystores/upload.jks \
     -keyalg RSA -keysize 2048 -validity 10000 -alias upload
   ```

2. Create `android/key.properties` (git-ignored — confirm so first):

   ```
   storePassword=<your-password>
   keyPassword=<your-password>
   keyAlias=upload
   storeFile=/Users/<you>/keystores/upload.jks
   ```

3. Wire into `android/app/build.gradle.kts`:

   ```kotlin
   import java.util.Properties
   import java.io.FileInputStream

   val keystoreProperties = Properties().apply {
       val file = rootProject.file("key.properties")
       if (file.exists()) load(FileInputStream(file))
   }

   android {
       signingConfigs {
           create("release") {
               keyAlias = keystoreProperties["keyAlias"] as String?
               keyPassword = keystoreProperties["keyPassword"] as String?
               storeFile = keystoreProperties["storeFile"]?.let { file(it as String) }
               storePassword = keystoreProperties["storePassword"] as String?
           }
       }
       buildTypes {
           release {
               signingConfig = signingConfigs.getByName("release")
               isMinifyEnabled = true
               isShrinkResources = true
               proguardFiles(
                   getDefaultProguardFile("proguard-android-optimize.txt"),
                   "proguard-rules.pro"
               )
           }
       }
   }
   ```

### R8 / ProGuard

Default state is `isMinifyEnabled = false`. Flip on for production. Plugins that use reflection (Gson, some Flutter plugins) need explicit `-keep` rules in `android/app/proguard-rules.pro`. The build will succeed but the runtime will crash, so **smoke-test the release build on a real device** before uploading.

### Upload

Play Console → your app → **Internal testing** → upload AAB → promote to Production after smoke testing. Always use Internal testing first.

Full step-by-step: [.claude/skills/release-android.md](../.claude/skills/release-android.md).

## iOS

iOS releases require a paid Apple Developer account ($99/yr) and a Mac with Xcode.

```bash
flutter build ipa --release                 # build/ios/ipa/<app>.ipa  (CI-friendly)
flutter build ios --release --no-codesign   # smoke-build only, no signing
```

For first releases, prefer Xcode:

```bash
open ios/Runner.xcworkspace                 # NOT .xcodeproj — workspace links CocoaPods
```

In Xcode:

1. Select **Any iOS Device (arm64)** as the run destination.
2. **Product → Archive**.
3. Organizer opens — select archive → **Distribute App** → **App Store Connect** (or Ad Hoc).
4. Validate, then upload.

Apple's pipeline takes 5-30 minutes to process. The build appears in App Store Connect → TestFlight tab as **Processing** → **Ready to Submit**.

### Signing

- **Automatic signing** (Xcode-managed) — easiest for first releases. Xcode → `Runner` → **Signing & Capabilities** → check **Automatically manage signing** → pick your team.
- **Manual signing** — required for unattended CI. Use App Store Connect API keys with `xcrun altool` or `fastlane`.

### Distribution channels

- **TestFlight Internal** — minutes; up to 100 internal testers.
- **TestFlight External** — 24-48h Beta App Review; up to 10 000 testers.
- **App Store** — 24-72h App Review.

Full step-by-step: [.claude/skills/release-ios.md](../.claude/skills/release-ios.md).

## macOS

```bash
flutter build macos --release               # build/macos/Build/Products/Release/<app>.app
```

### Signing & notarization (Developer ID, direct download)

```bash
codesign --deep --force --verify --verbose \
  --sign "Developer ID Application: <Your Name> (<TeamID>)" \
  --options runtime \
  build/macos/Build/Products/Release/<app>.app

ditto -c -k --keepParent \
  build/macos/Build/Products/Release/<app>.app \
  build/macos/release.zip

xcrun notarytool submit build/macos/release.zip \
  --apple-id "<email>" --team-id "<TeamID>" --password "<app-specific-password>" \
  --wait

xcrun stapler staple build/macos/Build/Products/Release/<app>.app
```

Without notarization, Gatekeeper blocks the app on first launch.

### Packaging

- **DMG** — `brew install create-dmg`, then:
  ```bash
  create-dmg --volname "App" "build/macos/<app>.dmg" \
    "build/macos/Build/Products/Release/<app>.app"
  ```
- **Mac App Store** — archive via Xcode (different signing profile).

Full step-by-step: [.claude/skills/release-desktop.md](../.claude/skills/release-desktop.md).

## Linux

```bash
flutter build linux --release               # build/linux/x64/release/bundle/
```

The output is a directory containing the executable + native dependencies. Flutter doesn't bundle a native package format — pick one:

| Format | Tool |
|---|---|
| `.deb` (Debian / Ubuntu) | `flutter_distributor`, `dpkg-deb` |
| `.rpm` (Fedora / RHEL) | `flutter_distributor`, `rpmbuild` |
| AppImage (portable) | `flutter_distributor`, `appimagetool` |
| Snap | `snapcraft` (via `snapcraft.yaml`) |
| Flatpak | `flatpak-builder` (via `<id>.yaml` manifest) |

`flutter_distributor` covers the first three:

```bash
dart pub global activate flutter_distributor
flutter_distributor package --platform=linux --targets=deb
```

## Windows

```bash
flutter build windows --release             # build\windows\x64\runner\Release\<app>.exe + DLLs
```

### Packaging

- **MSIX** (recommended for Windows 10/11):
  ```yaml
  # pubspec.yaml
  dev_dependencies:
    msix: ^3.16.0
  msix_config:
    display_name: Hello World Flutter
    publisher_display_name: <Publisher>
    identity_name: com.xergioalex.hello_world_flutter
    publisher: CN=<your-cert-CN>
    msix_version: 1.0.1.0
    logo_path: ./assets/icons/windows.png
    capabilities: internetClient
  ```
  ```bash
  flutter pub run msix:create
  ```
- **NSIS / Inno Setup** — legacy, but still common for direct downloads.

### Signing

Direct downloads should be signed with an Authenticode certificate — without it, Windows SmartScreen flags the installer:

```cmd
signtool sign /fd SHA256 /a /tr http://timestamp.digicert.com /td SHA256 ^
  build\windows\<app>.msix
```

## Web

```bash
flutter build web --release                                 # default --web-renderer auto
flutter build web --release --web-renderer canvaskit        # consistent rendering, +2 MB
flutter build web --release --web-renderer html             # smallest bundle
flutter build web --release --base-href "/app/"             # for sub-path deploys
flutter build web --release --analyze-size                  # bundle size report
```

Output: `build/web/` — a static directory.

### Hosting targets

| Host | SPA fallback mechanism |
|---|---|
| Firebase Hosting | `rewrites: [{ source: '**', destination: '/index.html' }]` in `firebase.json` |
| Netlify | `_redirects` file with `/* /index.html 200` |
| Cloudflare Pages | `_redirects` (same as Netlify) |
| GitHub Pages | `404.html` → `/index.html` redirect, or use HashLocationStrategy |
| nginx | `try_files $uri /index.html;` |
| Apache | `.htaccess` with `FallbackResource /index.html` |

Without an SPA fallback, refreshing on a sub-route returns 404.

### Caching headers

`main.dart.js` is content-hashed — cache forever. `index.html` must NOT be cached (or set `must-revalidate`) so users get the latest bundle.

Full step-by-step: [.claude/skills/release-web.md](../.claude/skills/release-web.md).

## CI considerations

For CI to produce signed artifacts unattended:

- **Android** — keystore + `key.properties` content stored as CI secrets, decoded at build time.
- **iOS / macOS** — App Store Connect API key (P8 file + key id + issuer id) stored as CI secrets; use `fastlane match` to fetch certificates and provisioning profiles.
- **Windows** — Authenticode cert + password stored as CI secrets.
- Store the resulting artifacts in CI artifact storage so you can re-download a specific version without rebuilding.

## Tagging releases

Tag every release commit. Suggested format:

```bash
git tag -a v1.0.1 -m "Release 1.0.1"
git tag -a v1.0.1-web -m "Web release 1.0.1"
git tag -a v1.0.1-desktop -m "Desktop release 1.0.1"
git push --tags
```

This makes reproducibility trivial — a future bug report tied to a tag can be checked out and rebuilt.

## See also

- [PLATFORMS.md](PLATFORMS.md) — per-platform config, identifiers, gotchas
- [SECURITY.md](SECURITY.md) — secrets handling, signing key storage
- [.claude/agents/release-engineer.md](../.claude/agents/release-engineer.md) — the persona for release work
