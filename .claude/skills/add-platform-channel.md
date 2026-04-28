---
name: add-platform-channel
description: Create a MethodChannel bridge from Dart to native code, with handlers on every active platform and a fake-channel test
---

# Skill: `/add-platform-channel`

Create a `MethodChannel` (or `EventChannel`) bridge between Dart and native code. Place the Dart wrapper in `lib/core/platform/`, implement on every platform you target, and document the contract in `docs/PLATFORMS.md`.

## When to use

The user asks to "add a platform channel", "call native code from Dart", or needs an API that no Flutter plugin covers (sensor specifics, native UI integration, an SDK without a Flutter wrapper).

Before creating a channel, confirm there is no existing `pub.dev` plugin that already does this. The standard plugins (`url_launcher`, `shared_preferences`, `path_provider`, `flutter_secure_storage`, etc.) cover most needs.

## Inputs to confirm with the user

- **Channel name** — convention `com.xergioalex.hello_world_flutter/<feature>` (e.g., `com.xergioalex.hello_world_flutter/battery`)
- **Method name(s)** and their argument/return types — keep them JSON-serializable (String, int, double, bool, List, Map)
- **Which platforms must implement it** — Android, iOS, macOS, Linux, Windows, Web (any subset)
- **Behavior on unsupported platforms** — throw `UnimplementedError` or return a stub value

## Procedure

### 1. Create the Dart wrapper

```dart
// lib/core/platform/battery_service.dart
import 'package:flutter/services.dart';

class BatteryService {
  static const MethodChannel _channel =
      MethodChannel('com.xergioalex.hello_world_flutter/battery');

  /// Returns the current battery level as an integer 0-100.
  Future<int> getBatteryLevel() async {
    final level = await _channel.invokeMethod<int>('getBatteryLevel');
    if (level == null) {
      throw StateError('Native side returned null for getBatteryLevel');
    }
    return level;
  }
}
```

Rules:

- One service class per channel — don't reuse a channel across unrelated features
- Channel name is a `static const` and namespaced under your applicationId
- Wrap each method with a typed Dart API; never expose `MethodChannel` directly
- Throw a typed exception or `StateError` rather than returning `null`

### 2. Implement on Android (Kotlin)

Edit `android/app/src/main/kotlin/com/xergioalex/hello_world_flutter/MainActivity.kt`:

```kotlin
package com.xergioalex.hello_world_flutter

import android.content.Context
import android.os.BatteryManager
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel

class MainActivity : FlutterActivity() {
    private val channelName = "com.xergioalex.hello_world_flutter/battery"

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, channelName)
            .setMethodCallHandler { call, result ->
                when (call.method) {
                    "getBatteryLevel" -> {
                        val bm = getSystemService(Context.BATTERY_SERVICE) as BatteryManager
                        val level = bm.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
                        if (level >= 0) result.success(level) else result.error("UNAVAILABLE", "Battery level unavailable", null)
                    }
                    else -> result.notImplemented()
                }
            }
    }
}
```

### 3. Implement on iOS (Swift)

Edit `ios/Runner/AppDelegate.swift`:

```swift
import UIKit
import Flutter

@main
@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    let controller = window?.rootViewController as! FlutterViewController
    let batteryChannel = FlutterMethodChannel(
      name: "com.xergioalex.hello_world_flutter/battery",
      binaryMessenger: controller.binaryMessenger
    )

    batteryChannel.setMethodCallHandler { (call, result) in
      guard call.method == "getBatteryLevel" else {
        result(FlutterMethodNotImplemented)
        return
      }
      UIDevice.current.isBatteryMonitoringEnabled = true
      let level = UIDevice.current.batteryLevel
      if level < 0 {
        result(FlutterError(code: "UNAVAILABLE", message: "Battery level unavailable", details: nil))
      } else {
        result(Int(level * 100))
      }
    }

    GeneratedPluginRegistrant.register(with: self)
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
}
```

### 4. Implement on macOS / Linux / Windows (if targeted)

- **macOS** — `macos/Runner/AppDelegate.swift`, similar pattern to iOS
- **Linux** — `linux/my_application.cc`, register the channel via `fl_method_channel_new`
- **Windows** — `windows/runner/flutter_window.cpp`, register via `flutter::MethodChannel`

If you don't target one of these, skip it. If you do target it but the native API doesn't exist there, throw a clear error from the handler.

### 5. Web fallback

Web cannot use platform channels in the same way. For web targets, either:

- Provide a Dart-only fallback inside `BatteryService` using `dart:html` / `js_interop`, or
- Make `BatteryService.getBatteryLevel` throw `UnimplementedError('Battery is not supported on the web')` for unsupported platforms

Decide explicitly — don't leave it crashing without a message.

### 6. Test the Dart side

Use `TestDefaultBinaryMessengerBinding` to fake the channel:

```dart
// test/core/platform/battery_service_test.dart
import 'package:flutter/services.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:hello_world_flutter/core/platform/battery_service.dart';

void main() {
  TestWidgetsFlutterBinding.ensureInitialized();

  const channel = MethodChannel('com.xergioalex.hello_world_flutter/battery');

  setUp(() {
    TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger
        .setMockMethodCallHandler(channel, (call) async {
      if (call.method == 'getBatteryLevel') return 73;
      return null;
    });
  });

  tearDown(() {
    TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger
        .setMockMethodCallHandler(channel, null);
  });

  test('returns the level reported by the native side', () async {
    final service = BatteryService();
    expect(await service.getBatteryLevel(), 73);
  });
}
```

### 7. Document the contract

Add a section to [docs/PLATFORMS.md](../../docs/PLATFORMS.md) recording:

- The channel name
- Each method, its arguments, return type, and error codes
- Which platforms implement it (and which intentionally don't)
- Any caveats (permission requirements, simulator limitations, etc.)

### 8. Verify

```bash
flutter analyze
flutter test test/core/platform/battery_service_test.dart
flutter run -d <device>          # Smoke-test on each platform you implemented
```

## Don't

- Reuse a channel across unrelated features — one channel per feature
- Pass non-JSON-serializable types over the channel
- Skip the unsupported-platform case — every platform you ship to must either implement or explicitly throw
- Forget to namespace the channel name (`com.xergioalex.hello_world_flutter/...`)
- Leave the Dart API as raw `invokeMethod` calls in screen code — wrap it in a typed service

## Do

- Wrap the channel in a typed Dart service in `lib/core/platform/`
- Use `result.error(...)` on the native side with a stable error code so Dart can pattern-match
- Test the Dart side with a fake handler — covers parsing, error mapping, and unsupported-platform behavior
- Document the contract in `docs/PLATFORMS.md` so the next agent understands the surface
- Confirm there is no `pub.dev` plugin that already does this before writing native code
