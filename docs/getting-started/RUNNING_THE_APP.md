# Running the App

How to run this Flutter starter on each platform after the environment is set up. If `flutter doctor -v` doesn't run clean for your target, finish [ENVIRONMENT_SETUP.md](ENVIRONMENT_SETUP.md) first.

The default app is the classic counter sample — tap the floating + button, the counter increments. The fastest sanity check that everything works.

## The universal command

```bash
flutter run
```

Picks the **default device** (first connected emulator/simulator/physical device). Hot reload is enabled — press `r` in the same terminal to apply code changes without losing app state, `R` for full restart, `q` to quit.

For a specific device, list and pick:

```bash
flutter devices               # lists everything connected
flutter run -d <device-id>    # by ID
flutter run -d chrome         # by name (works for chrome / macos / linux / windows)
```

## Android

### Run on an emulator

1. Open Android Studio → **Device Manager** → start an emulator (the Pixel image you created during setup).
2. From the repo root:
   ```bash
   flutter run -d emulator-5554        # the device ID is shown by `flutter devices`
   ```

### Run on a physical device

1. Connect via USB. On the phone, accept the "Trust this computer" dialog.
2. Verify it's recognized:
   ```bash
   flutter devices                     # the phone should appear with its model name
   ```
3. Run:
   ```bash
   flutter run                         # uses the phone if no emulator is running
   ```

If the phone doesn't show up:

- Confirm USB debugging is enabled (Settings → Developer options)
- Try a different USB cable (some are charge-only)
- Run `adb devices` — if it lists "unauthorized", re-accept the trust dialog

### Build a debug APK without running

```bash
flutter build apk --debug
adb install -r build/app/outputs/flutter-apk/app-debug.apk
```

## iOS (macOS host required)

### Run on the simulator

```bash
open -a Simulator                     # if not already running
flutter run -d "iPhone 15"            # or whichever simulator name is listed
```

The simulator does not require a paid Apple Developer account.

### Run on a physical device

You need:

- An iPhone connected via USB (or wirelessly paired in Xcode)
- An Apple Developer account (free works for device debugging; paid for distribution) signed into Xcode → **Settings → Accounts**
- A signing team selected in Xcode → `Runner` → **Signing & Capabilities**

```bash
flutter devices                       # confirm the iPhone is listed
flutter run -d <iphone-id>
```

First-time runs require trusting the developer profile on the device:

- iPhone → **Settings → General → VPN & Device Management** → tap your developer cert → **Trust**

## macOS

```bash
flutter run -d macos
```

A native macOS window opens. Hot reload still works (`r` in the terminal).

For a release build:

```bash
flutter build macos --release
open build/macos/Build/Products/Release/<app>.app
```

## Linux

```bash
flutter run -d linux
```

Opens a GTK window. If `flutter run -d linux` fails to compile, your toolchain is missing a dep — run `flutter doctor -v` and follow the missing-package hint.

For a release build:

```bash
flutter build linux --release
./build/linux/x64/release/bundle/<app-name>
```

## Windows

```bash
flutter run -d windows
```

Opens a native Win32 window. Visual Studio's C++ toolchain compiles the runner; the first build takes longer than subsequent ones.

For a release build:

```bash
flutter build windows --release
build\windows\x64\runner\Release\<app-name>.exe
```

## Web

```bash
flutter run -d chrome
```

A Chrome window opens at `http://localhost:<port>`. Hot reload works via the websocket connection. The first compile takes longer — Dart-to-JS is non-trivial.

Other browsers:

```bash
flutter run -d web-server             # prints a URL; open it in any browser
```

For a release build:

```bash
flutter build web --release
cd build/web && python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Hot reload vs hot restart

- **Hot reload (`r`)** — applies code changes by injecting them into the running Dart VM. State is preserved (the counter keeps its value). Fast, but cannot pick up: changes to `main()`, changes to `initState`, changes to global variables, native code changes, asset additions.
- **Hot restart (`R`)** — re-runs `main()`. State is reset. Slower than reload, faster than a full rebuild. Picks up most code changes that reload misses.
- **Stop and re-run (`q` then `flutter run`)** — required for asset changes, native code changes, and `pubspec.yaml` changes.

If hot reload "isn't working", you've likely changed something it can't pick up. Try hot restart first.

## Profile mode

`flutter run` uses **debug mode** by default — slower than release, with assertions and the debug overlay. For performance work:

```bash
flutter run --profile -d <device>
```

Profile mode is AOT-compiled like release but with enough metadata for DevTools to attribute frames. Don't use debug mode for performance numbers — they're misleading.

```bash
flutter pub global activate devtools
flutter run --profile                 # then open the DevTools URL it prints
```

## Release mode

Closest to what users get:

```bash
flutter run --release -d <device>
```

This is mostly useful as a final smoke test — debug overlays disappear, R8/AOT optimizations are applied, performance is realistic. Hot reload doesn't work in release mode (the code is AOT-compiled).

## When something fails

- See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common errors and fixes
- See [.claude/skills/fix-build.md](../../.claude/skills/fix-build.md) for the structured triage tree

## See also

- [DEVELOPMENT_COMMANDS.md](../DEVELOPMENT_COMMANDS.md) — full command reference
- [PLATFORMS.md](../PLATFORMS.md) — per-platform notes and gotchas
- [ENVIRONMENT_SETUP.md](ENVIRONMENT_SETUP.md) — the prerequisite step
