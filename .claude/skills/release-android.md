---
name: release-android
description: Produce a signed Android release (APK or AAB) ready for Play Store upload
---

# Skill: `/release-android`

Build a signed Android release artifact — APK for sideloading, AAB for Play Store. The starter ships with `signingConfig = signingConfigs.getByName("debug")` for the release build type, which is **only acceptable for local testing**. This skill replaces that with a real signing config.

## When to use

The user asks to "build a release", "ship to Play Store", "make the AAB", or "sign the Android app".

## Inputs to confirm with the user

- **Keystore status** — does one already exist? If yes, where? If no, generate one now.
- **Artifact type** — APK (single-file install, sideload) or AAB (Play Store bundle, smaller per-device)
- **Version bump** — has `pubspec.yaml`'s `version:` been incremented? (e.g., `1.0.1+2`)
- **ProGuard / R8** — current state is `isMinifyEnabled = false`. Decide whether to enable for this release.

## Procedure

### 1. Bump the version

Edit `pubspec.yaml`:

```yaml
version: 1.0.1+2     # was 1.0.0+1
```

Format is `<versionName>+<versionCode>`. The `versionCode` (after `+`) is the integer Play Store sees — it must increase monotonically across releases.

### 2. Generate a keystore (first release only)

If a keystore doesn't exist:

```bash
keytool -genkey -v -keystore ~/keystores/acme-upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

Store the keystore **outside** the repo. Treat the keystore + its password as a secret — losing them means you cannot push updates to the same listing on Play Store.

### 3. Wire the keystore into the build

Create `android/key.properties` (this file is git-ignored — confirm so before adding secrets):

```
storePassword=<your-password>
keyPassword=<your-key-password>
keyAlias=upload
storeFile=/Users/<you>/keystores/acme-upload-keystore.jks
```

Confirm `.gitignore` excludes it:

```bash
grep -q '^android/key.properties$' .gitignore || echo 'android/key.properties' >> .gitignore
```

Edit `android/app/build.gradle.kts` to load the properties and use them in the release signing config:

```kotlin
import java.util.Properties
import java.io.FileInputStream

val keystoreProperties = Properties().apply {
    val file = rootProject.file("key.properties")
    if (file.exists()) load(FileInputStream(file))
}

android {
    namespace = "com.xergioalex.hello_world_flutter"
    // ... existing config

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
            isMinifyEnabled = true                 // R8 on
            isShrinkResources = true               // Strips unused res/ (only when minify is on)
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

Create `android/app/proguard-rules.pro` if it doesn't exist:

```proguard
# Flutter wrapper
-keep class io.flutter.app.** { *; }
-keep class io.flutter.plugin.**  { *; }
-keep class io.flutter.util.**  { *; }
-keep class io.flutter.view.**  { *; }
-keep class io.flutter.**  { *; }
-keep class io.flutter.plugins.**  { *; }
```

Each plugin you depend on may need additional `-keep` rules — check the plugin's README.

### 4. Build the artifact

For Play Store (recommended):

```bash
flutter build appbundle --release
```

Output: `build/app/outputs/bundle/release/app-release.aab`

For sideloading / direct install:

```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`

For per-ABI APKs (smaller files):

```bash
flutter build apk --split-per-abi --release
```

### 5. Verify the artifact is signed correctly

```bash
$ANDROID_HOME/build-tools/<version>/apksigner verify --print-certs \
  build/app/outputs/flutter-apk/app-release.apk
```

For an AAB, install `bundletool` and:

```bash
bundletool dump manifest --bundle=build/app/outputs/bundle/release/app-release.aab
```

### 6. Smoke-test the release build

Install the release APK on a real device:

```bash
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

R8 / ProGuard can strip code that's only reflected at runtime. Exercise the main flows of the app on a device — not an emulator, not in debug mode. If something behaves differently than in debug, check ProGuard rules.

### 7. Upload

- **Play Store** — log into the Play Console, select your app, upload the AAB to the Internal testing track first. Promote to Production after smoke testing.
- **Direct distribution** — upload the APK to your hosting / S3 / Firebase App Distribution.

### 8. Tag the release

```bash
git tag -a v1.0.1 -m "Release 1.0.1"
git push --tags
```

## Don't

- Commit `key.properties` or the keystore file
- Reuse the debug keystore for production — Play Store rejects updates signed with a different cert
- Disable R8 "to make it work" without writing the missing `-keep` rules — performance regression and larger APK
- Forget to bump the `versionCode` (the integer after `+`) — Play Store rejects duplicate codes
- Ship without smoke-testing the release build on a real device

## Do

- Store the keystore outside the repo, backed up to multiple secure locations
- Bump `versionCode` monotonically for every Play Store upload
- Enable R8 + add ProGuard rules incrementally for smaller, faster releases
- Smoke-test the release variant on a real device before uploading
- Tag the release commit so you can reproduce the artifact later
