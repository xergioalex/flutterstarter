# Testing Guide

This document defines the test conventions for `hello_world_flutter`: where tests live, what the file naming is, when to use widget tests vs unit tests vs golden tests, and how to mock dependencies. The reference test in this repo is `test/widget_test.dart` — a smoke test for the counter sample.

## Test Stack

| Tool | Source | Role |
|------|--------|------|
| `flutter_test` | bundled with Flutter SDK | Widget + unit testing |
| `test` (transitive) | bundled | Pure-Dart `test()` and `group()` |
| `mocktail` (recommended, not added) | pub.dev | Mock collaborators without code-gen |
| `flutter_test`'s golden API | bundled | Pixel-diff golden tests |

`mocktail` is recommended over `mockito` for new projects because it requires no code generation and works seamlessly with sound null safety. To add it:

```yaml
dev_dependencies:
  mocktail: ^1.0.0
```

## Directory Layout

Tests mirror `lib/`:

```
lib/                              test/
├── main.dart                     ├── widget_test.dart
├── app/                          ├── app/
│   └── theme.dart                │   └── theme_test.dart
├── features/                     ├── features/
│   └── counter/                  │   └── counter/
│       ├── counter_screen.dart   │       ├── counter_screen_test.dart
│       └── counter_state.dart    │       └── counter_state_test.dart
├── widgets/                      ├── widgets/
│   └── app_button.dart           │   └── app_button_test.dart
└── core/                         └── core/
```

**Rules:**

- Test file is `<source>_test.dart`
- One test file per source file
- Shared test helpers live in `test/_support/` (note the leading underscore so they sort to the top)

## Widget Tests vs Unit Tests

| Use a widget test (`testWidgets`) when | Use a unit test (`test`) when |
|----------------------------------------|-------------------------------|
| Verifying widget rendering or interaction | Testing pure Dart logic |
| Tapping, scrolling, entering text | Reducer / state class transitions |
| Asserting on Material/Cupertino composition | Validation, parsers, formatters |
| Ensuring `Semantics` are correct | Anything not requiring a `BuildContext` |

## Reference Widget Test

This is the existing `test/widget_test.dart` — keep it green:

```dart
// This is a basic Flutter widget test.
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

import 'package:hello_world_flutter/main.dart';

void main() {
  testWidgets('Counter increments smoke test', (WidgetTester tester) async {
    await tester.pumpWidget(const MyApp());

    expect(find.text('0'), findsOneWidget);
    expect(find.text('1'), findsNothing);

    await tester.tap(find.byIcon(Icons.add));
    await tester.pump();

    expect(find.text('0'), findsNothing);
    expect(find.text('1'), findsOneWidget);
  });
}
```

Notes:

- `tester.pumpWidget` mounts the widget tree.
- `tester.pump()` schedules a single frame; use `tester.pumpAndSettle()` to flush all animations.
- Always import the source under test with `package:hello_world_flutter/...` — never relative.

## Unit Test Pattern

```dart
// test/features/counter/counter_state_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:hello_world_flutter/features/counter/counter_state.dart';

void main() {
  group('CounterState', () {
    test('starts at zero', () {
      const state = CounterState();
      expect(state.value, 0);
    });

    test('increment adds one', () {
      const state = CounterState();
      expect(state.increment().value, 1);
    });
  });
}
```

## Golden Tests

Golden tests pixel-compare a widget render to a stored PNG. Useful for component libraries and design-system widgets. They run on the Linux `flutter test` host by default — golden output can vary across OS, so commit goldens generated on the same OS your CI uses (Linux).

```dart
// test/widgets/app_button_golden_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:hello_world_flutter/widgets/app_button.dart';

void main() {
  testWidgets('AppButton matches golden', (tester) async {
    await tester.pumpWidget(const MaterialApp(
      home: Scaffold(body: Center(child: AppButton(label: 'Hello'))),
    ));

    await expectLater(
      find.byType(AppButton),
      matchesGoldenFile('goldens/app_button.png'),
    );
  });
}
```

Update goldens after intentional UI changes:

```bash
flutter test --update-goldens
```

Goldens live next to their tests under `test/.../goldens/`.

## Mocking with mocktail

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';

class _MockApi extends Mock implements Api {}

void main() {
  late _MockApi api;

  setUp(() {
    api = _MockApi();
  });

  test('loadCount returns api value', () async {
    when(() => api.fetchCount()).thenAnswer((_) async => 42);

    final controller = CounterController(api: api);
    await controller.load();

    expect(controller.value, 42);
    verify(() => api.fetchCount()).called(1);
  });
}
```

## Coverage

```bash
flutter test --coverage
# Writes coverage/lcov.info

# Optional HTML report
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```

Recommended thresholds (enforce in CI when you add it):

- Widgets: 70% lines minimum
- Pure Dart in `lib/core/` and state classes: 90%+

## Pumping Async Work

| Helper | When |
|--------|------|
| `await tester.pump()` | Schedule one frame |
| `await tester.pump(Duration(milliseconds: 16))` | Advance time |
| `await tester.pumpAndSettle()` | Flush all animations until idle |
| `await tester.runAsync(() async { ... })` | Run real `Future.delayed` etc. (avoid in most tests) |

## Anti-Patterns

- **DON'T** use `Future.delayed` inside a test to "wait" for state — use `pumpAndSettle`.
- **DON'T** test private members; expose what you need or test via the public widget.
- **DON'T** hit real networks — every test runs offline. Use `mocktail` or fakes.
- **DON'T** import `dart:io` in widget tests targeting web.
- **DON'T** commit golden updates without reviewing the diff.

## Cross-References

- Commands: [DEVELOPMENT_COMMANDS.md - Test](DEVELOPMENT_COMMANDS.md#test)
- Coverage in CI: [BUILD_DEPLOY.md](BUILD_DEPLOY.md)
- Test-author skill: [.claude/README.md](../.claude/README.md)
