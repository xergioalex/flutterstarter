# Standards

This document defines the Dart/Flutter coding standards every contributor (human or AI) MUST follow in `hello_world_flutter`. The rules below are derived from `flutter_lints` plus the project conventions stated in [AGENTS.md](../AGENTS.md). When a rule here conflicts with AGENTS.md, AGENTS.md wins.

## Language

- **All** code, comments, identifiers, commit messages, and docs MUST be in English.
- User-visible strings MUST be localized via `flutter_localizations` + ARB files. See [I18N_GUIDE.md](I18N_GUIDE.md).
- Use Dart's null-safe sound types. Avoid `dynamic` unless interoperating with untyped JSON, and even then re-type immediately.

## Naming

| Element | Convention | Example |
|---------|------------|---------|
| Class, enum, typedef, extension, mixin | `UpperCamelCase` | `CounterScreen`, `AppButton` |
| Variable, function, parameter, named-arg | `lowerCamelCase` | `incrementCounter`, `seedColor` |
| Constant (compile-time) | `lowerCamelCase` | `defaultPadding` |
| Private member | leading `_` | `_counter`, `_MyHomePageState` |
| File name | `snake_case.dart` | `counter_screen.dart`, `app_button.dart` |
| Directory | `snake_case` | `lib/features/counter/` |
| Asset path | `snake_case` | `assets/images/logo_dark.png` |
| Test file | `<thing_under_test>_test.dart` | `counter_screen_test.dart` |

The `flutter_lints` set enforces most of these via `camel_case_types`, `non_constant_identifier_names`, and `file_names`.

## File Layout

- One **public** widget per file. Private helper widgets (`_FooHeader`) can share the file.
- File name MUST match the public widget snake-cased: `class CounterScreen` lives in `counter_screen.dart`.
- A file's first non-comment line is its directive (`library`, `import`, `part`).
- Avoid files over ~400 lines; split into private widgets in sibling files.

## Imports

Import order — alphabetical within groups, **blank line between groups**:

```dart
// 1. dart:* imports
import 'dart:async';
import 'dart:io';

// 2. package:* imports (Flutter, third-party, then this package)
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:hello_world_flutter/features/counter/counter_screen.dart';

// 3. relative imports (./ ../)
import '../widgets/app_button.dart';
```

**DO** prefer `package:hello_world_flutter/...` over `../../../...` for cross-feature imports — relative imports break when files move.

`dart format` will sort within a group; let it. Don't hand-edit order.

## Widgets

```dart
// lib/features/counter/counter_screen.dart
import 'package:flutter/material.dart';

class CounterScreen extends StatelessWidget {
  const CounterScreen({super.key, required this.title});

  final String title;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(title)),
      body: const Center(child: Text('Hello')),
    );
  }
}
```

**Rules:**

1. Public widgets get `Key? key` via `super.key`. Private state classes get one only when needed.
2. Every widget with only-final fields MUST have a `const` constructor.
3. All instance fields are `final`. State lives in `State<T>`, never in the widget itself.
4. Default to `StatelessWidget`. Promote to `StatefulWidget` only when local mutable state is unavoidable.
5. Compose, never extend a Material or Cupertino widget. Wrap.

## State

- Local UI state (toggles, counters, form fields): `setState` inside a `State<T>`.
- Cross-screen state: pick the project's chosen state-management package (see [ARCHITECTURE.md - State Management](ARCHITECTURE.md#state-management-decision-pending)).
- Don't reach into `BuildContext` for global services without a wrapper — define a service in `lib/core/` and inject it.
- Mutating widget fields is impossible (they're `final`). If you feel the need, you actually want `State<T>`.

## Theming

- Use `Theme.of(context).colorScheme.*` for colors and `Theme.of(context).textTheme.*` for text styles.
- Configure once in `lib/app/theme.dart` (or directly in `MyApp` while small) via `ColorScheme.fromSeed(seedColor: ...)`.
- Hardcoded `Color(0xFF...)` is forbidden in feature widgets — only `theme.dart` may name colors.
- For dark mode, supply `darkTheme` and use `ThemeMode.system` in `MaterialApp`.

## Strings & i18n

- User-visible strings MUST go through `AppLocalizations.of(context)!.<key>`.
- Even when only one locale is shipped, wrap strings — it makes adding locales cheap.
- Dev-only strings (debug logs, asserts) can be inline.
- See [I18N_GUIDE.md](I18N_GUIDE.md).

## Asset References

- Declare every asset in `pubspec.yaml` under `flutter.assets:`.
- Reference via `Image.asset('assets/images/foo.png')`. Do NOT use raw paths from native folders.
- For typed access, adopt `flutter_gen` and document it in [TECHNOLOGIES.md](TECHNOLOGIES.md).

## Tests

- One test file per source file: `lib/features/counter/counter_screen.dart` ↔ `test/features/counter/counter_screen_test.dart`.
- `testWidgets` for widget tests, `test` for pure Dart units.
- Never call `runApp` in a test; use `tester.pumpWidget`.
- See [TESTING_GUIDE.md](TESTING_GUIDE.md).

## Anti-patterns

- **DON'T** use `Column` over a long list — use `ListView.builder`.
- **DON'T** wrap a tap target in `GestureDetector` when `InkWell` / `TextButton` / `IconButton` exists; you lose semantics.
- **DON'T** scatter `Platform.isAndroid` / `Platform.isIOS` checks across screens; isolate them in `lib/core/platform/`.
- **DON'T** create a `StatefulWidget` purely to read `MediaQuery` or `Theme.of` — those work in `StatelessWidget.build` already.
- **DON'T** mix state-management packages.
- **DON'T** hand-edit `pubspec.lock` or `.metadata`.

## DO / DON'T

**DO**

- Mark widget constructors `const` whenever the analyzer allows
- Use `Theme.of(context).colorScheme.*` for color
- Use `EdgeInsetsDirectional` so RTL works for free
- Localize every user-visible string from day one
- Run `flutter analyze` and `dart format .` before every commit
- Pin new dependencies with caret ranges (`^1.2.3`) in `pubspec.yaml`

**DON'T**

- Leave `print(...)` calls in production code (`avoid_print` lints them)
- Mix tabs and spaces — Dart is 2-space indent only
- Inline `Color(0xFF...)` in a widget body
- Use `// ignore: ...` without explaining why above the line
- Add a dependency without checking it supports every target platform listed in [TECHNOLOGIES.md](TECHNOLOGIES.md)

## Cross-References

- Master rules: [AGENTS.md](../AGENTS.md)
- Folder layout: [ARCHITECTURE.md](ARCHITECTURE.md)
- Lint enforcement: [DEVELOPMENT_COMMANDS.md](DEVELOPMENT_COMMANDS.md#analyze--format)
