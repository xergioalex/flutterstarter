# Environment Setup

A step-by-step guide to setting up your machine to develop, run, and ship this Flutter starter — starting from zero. By the end, `flutter doctor -v` will print no warnings for the platforms you target, and you'll be ready to follow [RUNNING_THE_APP.md](RUNNING_THE_APP.md).

## What you need

Per platform you intend to target:

| Target | Tools |
|---|---|
| Android | Flutter SDK + Android Studio + Android SDK + an emulator or device |
| iOS | Flutter SDK + Xcode + CocoaPods + an iOS simulator or device (macOS only) |
| macOS | Flutter SDK + Xcode + CocoaPods (macOS only) |
| Linux | Flutter SDK + clang + cmake + ninja-build + GTK3 dev libs |
| Windows | Flutter SDK + Visual Studio 2022 (Desktop development with C++ workload) |
| Web | Flutter SDK + Chrome (or any modern browser for testing) |

You don't need every tool to start — pick the platform you're targeting first and add the rest as needed.

## Step 1 — Install the Flutter SDK

### Option A — `fvm` (recommended for teams)

`fvm` (Flutter Version Management) lets you pin a specific Flutter version per project. The starter declares its Flutter version constraint in `pubspec.yaml`.

```bash
# macOS / Linux via Homebrew
brew tap leoafarias/fvm
brew install fvm

# Windows via Chocolatey
choco install fvm

# Inside the repo
fvm install stable
fvm use stable
fvm flutter --version
```

After `fvm use stable`, prepend `fvm` to every flutter command (e.g., `fvm flutter run`), or alias `flutter` to `fvm flutter` in your shell.

### Option B — Direct install

Download from `https://docs.flutter.dev/get-started/install` for your OS. Unpack to a stable location, add `<flutter>/bin` to your `PATH`, and restart your terminal.

```bash
flutter --version          # confirms install
```

The starter requires Dart `^3.11.5` and Flutter `>=3.18.0` (stable channel). Older versions won't resolve the dependency graph.

## Step 2 — Verify the toolchain

```bash
flutter doctor -v
```

`flutter doctor` enumerates every supported platform and lists what's missing. Anything with `[!]` or `[X]` is an issue to address. The remaining steps target each platform in turn.

## Step 3 — Android

### 3a. Install Android Studio

Download from `https://developer.android.com/studio`. Install with default options. On first launch, the SDK Manager wizard installs the Android SDK + platform-tools.

### 3b. Install required SDK components

In Android Studio: **Settings → Languages & Frameworks → Android SDK**:

- **SDK Platforms** tab — install at least Android API 34 (or whatever `flutter doctor` requests)
- **SDK Tools** tab — install:
  - Android SDK Build-Tools
  - Android SDK Command-line Tools (latest)
  - Android SDK Platform-Tools
  - Android Emulator

### 3c. Install the Flutter & Dart plugins

In Android Studio: **Settings → Plugins** → search for "Flutter" → install (it pulls Dart with it). Restart the IDE.

### 3d. Accept Android licenses

```bash
flutter doctor --android-licenses
```

Press `y` for each.

### 3e. Create an emulator (or connect a device)

In Android Studio: **Device Manager → Create Device** → pick a Pixel-class device → choose a system image (matching the API you installed) → Finish.

Or plug in a real Android device with USB debugging enabled (Settings → About phone → tap Build number 7 times, then Settings → Developer options → USB debugging).

### 3f. Java version

The starter targets Java 17. If `flutter doctor` complains about Java version, set `JAVA_HOME` to a JDK ≥ 17:

```bash
# macOS
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
# Linux
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
# Windows (PowerShell)
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
```

Add the export to your `~/.zshrc` / `~/.bashrc` / Windows env vars so it persists.

## Step 4 — iOS / macOS (macOS host only)

### 4a. Install Xcode

From the Mac App Store. Size: ~7 GB. Wait for it to finish, then launch once to accept the license:

```bash
sudo xcodebuild -license accept
```

Set the active developer directory:

```bash
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
```

### 4b. Install Xcode command-line tools

```bash
xcode-select --install         # if not already installed
```

### 4c. Install CocoaPods

```bash
sudo gem install cocoapods
pod --version                  # confirm install
```

If you're on Apple Silicon and `gem install cocoapods` complains about permissions, try:

```bash
brew install cocoapods
```

### 4d. iOS Simulator

Xcode → **Settings → Platforms** → install at least one iOS Simulator runtime. Launch with:

```bash
open -a Simulator
```

### 4e. Apple Developer account (for device builds + releases)

You can build to the simulator without an account. To build to a real device or ship to TestFlight, you need a paid Apple Developer account ($99/yr) and to set the Team in Xcode → `Runner` → **Signing & Capabilities**.

## Step 5 — Linux desktop

```bash
sudo apt-get update
sudo apt-get install \
  clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev \
  libstdc++-12-dev
```

Distro-specific package names may vary (`libgtk-3-devel` on Fedora, etc.).

After installing, re-run `flutter doctor -v` and confirm the Linux toolchain check passes.

## Step 6 — Windows desktop

Install **Visual Studio 2022** (Community edition is free). When prompted to choose workloads, select:

- **Desktop development with C++**

This bundles `cl.exe`, the Windows SDK, and `cmake`. The Build Tools edition (without the IDE) also works — pick the same workload.

After install, `flutter doctor -v` should show the Windows toolchain as ready.

## Step 7 — Web

The Web target works out of the box once you have Chrome (or any Chromium-based browser) installed and on your PATH. No extra config needed.

```bash
flutter run -d chrome          # uses Chrome by default
```

If you want to test in Firefox / Safari, point a separate browser at the dev server URL printed by `flutter run`.

## Step 8 — IDE setup

Two main options:

- **Android Studio / IntelliJ IDEA** — install the Flutter + Dart plugins. Best for Android-heavy work.
- **VS Code** — install the **Flutter** extension (it pulls in **Dart**). Best for cross-platform, lightweight.

Both surface debugging, hot reload, breakpoints, formatting, and lint warnings.

For VS Code, also install **Error Lens** (inline errors) and **Awesome Flutter Snippets** (helpful boilerplate).

## Step 9 — Clone and bootstrap the repo

```bash
git clone <your-fork-url>
cd flutter_starter
flutter pub get
flutter doctor -v              # final check
```

If `flutter doctor -v` is clean for the platforms you target, you're ready. Move on to [RUNNING_THE_APP.md](RUNNING_THE_APP.md).

## Common setup issues

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for fixes to the most common errors. Quick pointers:

- **"Android licenses not accepted"** → `flutter doctor --android-licenses`
- **"CocoaPods not installed"** → `sudo gem install cocoapods` (or `brew install cocoapods`)
- **"Unable to find Xcode"** → `sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer`
- **"Unable to find bundled Java version"** → set `JAVA_HOME` to JDK 17
- **"Visual Studio not installed"** → install Community edition with the C++ workload

## See also

- [RUNNING_THE_APP.md](RUNNING_THE_APP.md) — the next step
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — when something fails
- [DEVELOPMENT_COMMANDS.md](../DEVELOPMENT_COMMANDS.md) — the full command reference
