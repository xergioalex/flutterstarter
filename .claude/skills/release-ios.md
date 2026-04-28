---
name: release-ios
description: Archive and upload an iOS release via Xcode or the flutter build ipa CLI
---

# Skill: `/release-ios`

Build a release-signed iOS archive and ship it to TestFlight / App Store Connect. iOS releases require a paid Apple Developer account and a Mac with Xcode.

## When to use

The user asks to "build an iOS release", "ship to TestFlight", "submit to App Store", or "make the IPA".

## Inputs to confirm with the user

- **Apple Developer account** — paid account exists ($99/yr); confirm the team is set in Xcode
- **App ID + Bundle ID registered** — `com.xergioalex.helloWorldFlutter` (or the forked equivalent) is already created in App Store Connect
- **Provisioning profile** — automatic signing (Xcode-managed) or manual? Default: automatic.
- **Version bump** — has `pubspec.yaml`'s `version:` been incremented?
- **Distribution channel** — TestFlight (internal/external), App Store (public), or Ad-hoc (specific UDIDs)

## Procedure

### 1. Bump the version

Edit `pubspec.yaml`:

```yaml
version: 1.0.1+2     # build number after +
```

Flutter wires `version:` into iOS automatically:

- `CFBundleShortVersionString` → `1.0.1`
- `CFBundleVersion` → `2`

Both must increase across uploads or App Store Connect rejects the build.

### 2. Open Xcode and confirm signing

```bash
open ios/Runner.xcworkspace        # ALWAYS use .xcworkspace, not .xcodeproj
```

In Xcode:

1. Select the `Runner` project → `Runner` target → **Signing & Capabilities**.
2. **Automatically manage signing** — checked.
3. **Team** — select your developer team.
4. Confirm **Bundle Identifier** matches what's registered in App Store Connect.

If "Failed to register bundle identifier" appears, the bundle id is taken — pick a unique one and register it in App Store Connect first.

### 3. Refresh CocoaPods

```bash
cd ios
pod repo update
pod install
cd ..
```

Skip if you didn't change `pubspec.yaml` since the last build.

### 4. Build via CLI (preferred for CI)

```bash
flutter build ipa --release
```

Output: `build/ios/ipa/<app-name>.ipa`

If signing isn't yet configured, the build fails with a clear message — go back to step 2.

For an unsigned build (smoke-test only):

```bash
flutter build ios --release --no-codesign
```

### 5. Build via Xcode (preferred for first-time releases)

```bash
open ios/Runner.xcworkspace
```

In Xcode:

1. Select **Any iOS Device (arm64)** as the run destination (top-left dropdown).
2. **Product → Archive**. Wait for the archive build (slower than `flutter build`).
3. The Organizer window opens — select the archive.
4. **Distribute App** → choose **App Store Connect** for TestFlight/Production, or **Ad Hoc** for limited testing.
5. Follow the prompts: re-sign, validate, upload.

### 6. Upload (CLI alternative)

If you built via `flutter build ipa`, upload with:

```bash
xcrun altool --upload-app -f build/ios/ipa/<app-name>.ipa \
  --type ios -u "<apple-id-email>" -p "<app-specific-password>"
```

App-specific passwords are generated at `https://appleid.apple.com` → **Sign-In and Security** → **App-Specific Passwords**. Don't use your main Apple ID password.

Or use `xcrun notarytool` for notarization on macOS releases (different skill — see `release-desktop.md`).

### 7. Wait for processing in App Store Connect

Apple's pipeline takes 5-30 minutes to process the upload. Refresh `https://appstoreconnect.apple.com` → your app → TestFlight tab. The build appears with **Processing** → then **Ready to Submit** (or fails with email + reasons).

If the build fails processing, the email lists exactly which entitlement / asset is missing.

### 8. Distribute

- **TestFlight (internal)** — assign to internal testers; available within minutes.
- **TestFlight (external)** — submit for Beta App Review (24-48h review).
- **App Store** — submit for App Review (24-72h review).

### 9. Tag the release

```bash
git tag -a v1.0.1 -m "Release 1.0.1"
git push --tags
```

## Common errors

- **"No signing certificate found"** — open Xcode, sign in to your account in **Settings → Accounts**, click **Manage Certificates** → **+** → **Apple Distribution**.
- **"Provisioning profile doesn't include the App Group entitlement"** — register the entitlement in the App ID at `developer.apple.com`, then refresh in Xcode.
- **"Invalid bundle — entitlement com.apple.developer.X not in profile"** — same root cause as above; the App ID is missing the capability you enabled in Xcode.
- **"The app icon set 'AppIcon' is missing the icon for ..."** — fill in every required size in `Assets.xcassets/AppIcon.appiconset/`.
- **CFBundleVersion / CFBundleShortVersionString must be greater** — bump `version:` in `pubspec.yaml` (see step 1).

## Don't

- Commit your developer certificate or provisioning profile
- Use your main Apple ID password for `altool` — generate an app-specific password
- Skip TestFlight before submitting to App Store — it surfaces entitlement and crash issues earlier
- Submit a build with debug symbols stripped — Apple needs them for crash report symbolication
- Open `ios/Runner.xcodeproj` directly — always use `Runner.xcworkspace` (CocoaPods links via the workspace)

## Do

- Use automatic signing for first-time releases; switch to manual only when you understand the trade-off
- Bump `version:` in `pubspec.yaml` for every upload
- Validate the archive in Xcode (**Distribute App → Validate App**) before uploading
- Test on a real device with a Release scheme before submitting (Product → Scheme → Edit Scheme → Run → Build Configuration: Release)
- Tag the release commit
