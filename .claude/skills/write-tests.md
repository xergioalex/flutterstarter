---
name: write-tests
description: Author unit, widget, or golden tests with flutter_test for the current change
---

# Skill: `/write-tests`

Author tests for the change in front of you using `flutter_test` (bundled with the Flutter SDK). Three flavors live here: unit, widget, and golden — pick the matching sub-flow.

## When to use

The user asks to "add tests", "write tests for X", or has just changed code in `lib/` without a test. Default position: **every public class/function in `lib/` has at least one test in `test/`**.

## Inputs to confirm with the user

- **What's being tested** — file path under `lib/`
- **Test type** — unit (pure Dart), widget (renders + interacts), or golden (pixel-perfect snapshot)
- **Edge cases to cover** — happy path is always required; ask which edge cases matter

## Procedure

### 1. Pick the test file location

`test/` mirrors `lib/`:

```
lib/features/task_list/task_list_screen.dart
test/features/task_list/task_list_screen_test.dart

lib/widgets/app_button.dart
test/widgets/app_button_test.dart

lib/core/platform/battery_service.dart
test/core/platform/battery_service_test.dart
```

File name convention: `<source_basename>_test.dart`.

---

## Sub-flow A: Unit test (pure Dart)

Use this when the code under test does not render any widget — controllers, services, parsers, validators.

```dart
// test/core/parsers/duration_parser_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:hello_world_flutter/core/parsers/duration_parser.dart';

void main() {
  group('parseDurationSeconds', () {
    test('parses an integer-second string', () {
      expect(parseDurationSeconds('30'), const Duration(seconds: 30));
    });

    test('throws FormatException on garbage input', () {
      expect(() => parseDurationSeconds('thirty'), throwsFormatException);
    });
  });
}
```

Rules:

- Group related cases with `group(...)`
- One behavior per `test(...)` — if you assert two unrelated things, split
- Use specific matchers (`isA<Foo>()`, `throwsFormatException`) over generic `throwsException`

---

## Sub-flow B: Widget test

Use this when the code under test renders a widget — screens, reusable widgets, form interactions.

```dart
// test/widgets/app_button_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:hello_world_flutter/widgets/app_button.dart';

void main() {
  testWidgets('AppButton invokes onPressed when tapped', (tester) async {
    var pressedCount = 0;

    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: AppButton(label: 'Save', onPressed: () => pressedCount++),
        ),
      ),
    );

    await tester.tap(find.text('Save'));
    await tester.pump();

    expect(pressedCount, 1);
  });

  testWidgets('AppButton is disabled when onPressed is null', (tester) async {
    await tester.pumpWidget(
      const MaterialApp(
        home: Scaffold(
          body: AppButton(label: 'Save', onPressed: null),
        ),
      ),
    );

    final button = tester.widget<FilledButton>(find.byType(FilledButton));
    expect(button.onPressed, isNull);
  });
}
```

Rules:

- Always wrap the widget under test in `MaterialApp` (provides `Directionality`, theme, localizations)
- Use `tester.pumpWidget(...)` to mount, `tester.pump()` to advance one frame, `tester.pumpAndSettle()` to drain animations
- Find by text (`find.text`), icon (`find.byIcon`), type (`find.byType`), or key (`find.byKey`) — in that order of preference
- Match the structure of the existing `test/widget_test.dart` (the canonical "Counter increments smoke test")

---

## Sub-flow C: Golden test (pixel snapshot)

Use this when the visual itself is the contract — design-system widgets, charts, custom-painted widgets.

```dart
// test/widgets/app_button_golden_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:hello_world_flutter/widgets/app_button.dart';

void main() {
  testWidgets('AppButton matches golden — enabled', (tester) async {
    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: Center(child: AppButton(label: 'Save', onPressed: () {})),
        ),
      ),
    );

    await expectLater(
      find.byType(AppButton),
      matchesGoldenFile('goldens/app_button_enabled.png'),
    );
  });
}
```

First run:

```bash
flutter test --update-goldens test/widgets/app_button_golden_test.dart
```

This writes the reference PNG. Subsequent runs of `flutter test` will fail if the rendered output diverges. **Commit the golden PNGs** alongside the test.

Goldens are sensitive to the host platform's text rendering — if you run them on different machines, generate them in CI and gate on that.

---

### Run a single test

```bash
flutter test test/widgets/app_button_test.dart                       # Whole file
flutter test --name "AppButton invokes onPressed"                    # By name
flutter test --name "AppButton" --plain-name                         # Substring
```

### Run with coverage

```bash
flutter test --coverage                                              # Writes coverage/lcov.info
genhtml coverage/lcov.info -o coverage/html                          # Optional, requires lcov
```

### Verify

```bash
flutter analyze                  # No new lint warnings from the test file
flutter test                     # All tests pass
```

## Don't

- Test private methods directly — test the public surface and assert observable behavior
- Pump widgets without wrapping in `MaterialApp` — many widgets crash without `Directionality`
- Use `pumpAndSettle()` when you have an infinite animation — it will hang
- Commit golden PNGs without running the test on the same platform/CI image you'll gate on
- Skip the test "because it's trivial" — the trivial test is the cheapest regression net you have

## Do

- Mirror `lib/` structure under `test/`
- One assertion per `test(...)`; group related cases
- Use `setUp` / `tearDown` for shared fixtures, especially channel mocks
- Prefer `find.text` over `find.byKey` unless the text is dynamic
- Run `flutter test --coverage` before declaring a feature done
