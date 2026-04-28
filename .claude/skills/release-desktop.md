---
name: release-desktop
description: Build release artifacts for macOS (notarized .app), Linux (deb/rpm/AppImage), and Windows (MSIX/installer)
---

# Skill: `/release-desktop`

Build a release artifact for one of the three desktop targets — macOS (signed/notarized `.app`), Linux (`.deb` / `.rpm` / AppImage), or Windows (MSIX or NSIS installer). Each platform has its own signing/distribution story; pick the matching sub-flow.

## When to use

The user asks to "build a desktop release", "ship the macOS app", "make a Linux package", or "build the Windows installer".

## Inputs to confirm with the user

- **Target platform** — macOS, Linux, or Windows (one at a time)
- **Distribution** — direct download, app store (Mac App Store / Microsoft Store), or auto-update channel
- **Signing** — Apple Developer ID for macOS, code-signing cert for Windows; Linux usually unsigned

---

## Sub-flow A: macOS

### 1. Bump the version

Same `pubspec.yaml` `version:` field used by iOS — `version: 1.0.1+2` becomes `CFBundleShortVersionString` `1.0.1` and `CFBundleVersion` `2`.

### 2. Configure signing in Xcode

```bash
open macos/Runner.xcworkspace
```

In Xcode → `Runner` target → **Signing & Capabilities** → select your Developer ID team. For App Store distribution, use a Mac App Store profile; for direct download, use Developer ID Application.

### 3. Build

```bash
flutter build macos --release
```

Output: `build/macos/Build/Products/Release/<app-name>.app`

### 4. Sign and notarize (Developer ID, direct download)

```bash
codesign --deep --force --verify --verbose \
  --sign "Developer ID Application: <Your Name> (<TeamID>)" \
  --options runtime \
  build/macos/Build/Products/Release/<app-name>.app
```

Submit for notarization:

```bash
ditto -c -k --keepParent \
  build/macos/Build/Products/Release/<app-name>.app \
  build/macos/release.zip

xcrun notarytool submit build/macos/release.zip \
  --apple-id "<apple-id-email>" \
  --team-id "<TeamID>" \
  --password "<app-specific-password>" \
  --wait
```

Once notarization succeeds, staple the ticket so the app launches without internet:

```bash
xcrun stapler staple build/macos/Build/Products/Release/<app-name>.app
```

### 5. Package for distribution

- **DMG** — use `create-dmg` (`brew install create-dmg`):
  ```bash
  create-dmg --volname "<App Name>" --window-size 600 400 \
    "build/macos/<app-name>.dmg" \
    "build/macos/Build/Products/Release/<app-name>.app"
  ```
- **Mac App Store** — archive and submit via Xcode (**Product → Archive → Distribute App**).

---

## Sub-flow B: Linux

### 1. Build

```bash
flutter build linux --release
```

Output: `build/linux/x64/release/bundle/` — a directory containing the executable + native dependencies.

### 2. Choose a packaging format

Flutter doesn't bundle a native package out of the box. Pick one:

#### `.deb` (Debian / Ubuntu)

Use `flutter_distributor` (recommended) or `dpkg-deb`:

```bash
dart pub global activate flutter_distributor
flutter_distributor package --platform=linux --targets=deb
```

#### `.rpm` (Fedora / RHEL)

```bash
flutter_distributor package --platform=linux --targets=rpm
```

#### AppImage (portable, no install)

```bash
flutter_distributor package --platform=linux --targets=appimage
```

#### Snap

`snapcraft.yaml` lives at the repo root (you write this manually or scaffold from `snap init`):

```bash
snapcraft
```

#### Flatpak

`io.acme.Planner.yaml` manifest — see `https://docs.flatpak.org` for the manifest format.

### 3. Test the package

Install from the artifact:

```bash
sudo dpkg -i build/linux/x64/release/bundle/<package>.deb
# or
chmod +x build/linux/x64/release/<app>.AppImage && ./<app>.AppImage
```

Confirm the app launches, has the right icon in your launcher, and quits cleanly.

---

## Sub-flow C: Windows

### 1. Build

```bash
flutter build windows --release
```

Output: `build\build\windows\x64\runner\Release\<app-name>.exe` plus DLL dependencies in the same folder.

### 2. Choose a packaging format

#### MSIX (recommended; installs cleanly on Windows 10/11)

Add `msix` to `dev_dependencies` in `pubspec.yaml`:

```yaml
dev_dependencies:
  msix: ^3.16.0      # check pub.dev for current version
```

Configure under `flutter:` in `pubspec.yaml`:

```yaml
msix_config:
  display_name: Acme Planner
  publisher_display_name: Acme Inc.
  identity_name: com.acme.planner
  publisher: CN=<your-cert-CN>
  msix_version: 1.0.1.0
  logo_path: ./assets/icons/windows.png
  capabilities: internetClient
```

Build:

```bash
flutter pub run msix:create
```

Output: `build/windows/<app-name>.msix`. Sign with your Authenticode cert (the `msix:create` task can sign in-line if you provide cert config).

#### NSIS / Inno Setup installer (legacy)

Use a separate script (`installer.nsi` or `installer.iss`) and pipe in `build/windows/x64/runner/Release/`.

### 3. Sign the installer

For non-store distribution, an Authenticode certificate is highly recommended (otherwise SmartScreen flags the installer).

```cmd
signtool sign /fd SHA256 /a /tr http://timestamp.digicert.com /td SHA256 ^
  build\windows\<app-name>.msix
```

### 4. Test the installer

Install on a clean Windows VM (or a non-developer machine). Confirm the app installs to a sensible path, registers in Add/Remove Programs, and launches.

---

## Verify (any target)

```bash
flutter analyze
flutter test
# Then build + smoke-test the artifact (see sub-flows)
```

## Tag the release

```bash
git tag -a v1.0.1-desktop -m "Desktop release 1.0.1"
git push --tags
```

## Don't

- Skip notarization on macOS — Gatekeeper blocks the app on first launch otherwise
- Ship a Windows installer without an Authenticode signature for direct download
- Forget to bundle native dependencies on Linux — the `bundle/` directory is what users need, not just the binary
- Mix release and debug DLLs on Windows — only ship from `Release/`
- Submit to a store from a debug build — release scheme only

## Do

- Test the artifact on a clean machine of the target OS, not your dev machine
- Update copies of release notes, screenshots, and store descriptions before uploading
- Use `flutter_distributor` or `msix` packages where they exist — they handle a lot of edge cases
- Tag every desktop release so you can reproduce the artifact later
