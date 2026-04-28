---
name: add-widget
description: Add a reusable widget under lib/widgets/ with a const constructor, theme-aware styling, and a widget test
---

# Skill: `/add-widget`

Add a reusable widget under `lib/widgets/` (e.g., a button, card, dialog) with a `const` constructor, `super.key`, theme-aware styling, and a widget test.

## When to use

The user asks to "add a widget", "create a reusable button/card/dialog", or "extract this widget so other screens can use it". Use this when the widget will be shared across two or more screens, or when it represents a reusable design-system primitive.

## Inputs to confirm with the user

- **Widget name** (e.g., `AppButton`, `EmptyStateCard`) — file becomes `app_button.dart`, class `AppButton`
- **What it renders** — short description of inputs and visual
- **Required vs optional parameters** — what every caller must provide
- **Theming** — pulled from `Theme.of(context)` or accepts overrides (default: pull from theme)

## Procedure

### 1. Pick the location

Shared widgets live in `lib/widgets/` (flat) or `lib/widgets/<category>/` if you have many:

```
lib/
└── widgets/
    ├── app_button.dart
    ├── empty_state.dart
    └── dialogs/
        └── confirm_dialog.dart
```

Don't put a widget here unless it's reusable. Single-screen widgets stay inside `lib/features/<feature>/`.

### 2. Create the widget

```dart
// lib/widgets/app_button.dart
import 'package:flutter/material.dart';

/// Primary action button used across the app.
class AppButton extends StatelessWidget {
  const AppButton({
    super.key,
    required this.label,
    required this.onPressed,
    this.icon,
  });

  final String label;
  final VoidCallback? onPressed;
  final IconData? icon;

  @override
  Widget build(BuildContext context) {
    final colors = Theme.of(context).colorScheme;

    return FilledButton.icon(
      onPressed: onPressed,
      icon: icon == null ? const SizedBox.shrink() : Icon(icon),
      label: Text(label),
      style: FilledButton.styleFrom(
        backgroundColor: colors.primary,
        foregroundColor: colors.onPrimary,
      ),
    );
  }
}
```

Rules:

- `const` constructor — required so callers can write `const AppButton(...)` and skip rebuilds
- `super.key` — every public widget gets one
- `final` fields — widgets are configuration objects
- Theme via `Theme.of(context).colorScheme.*` — never hardcoded colors
- `onPressed: null` is the canonical "disabled" state — Material widgets handle the disabled styling
- One public widget per file. Private helpers can live in the same file as `class _Foo extends ...`.

### 3. Document with a single doc comment

A one-line `///` doc comment explaining what the widget is for. Don't repeat what the constructor parameters say (they're self-documenting).

### 4. Add a widget test

```dart
// test/widgets/app_button_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:hello_world_flutter/widgets/app_button.dart';

void main() {
  testWidgets('AppButton renders the label', (tester) async {
    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: AppButton(label: 'Save', onPressed: () {}),
        ),
      ),
    );

    expect(find.text('Save'), findsOneWidget);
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

### 5. Use it from a screen

```dart
import 'package:hello_world_flutter/widgets/app_button.dart';

AppButton(
  label: 'Save',
  icon: Icons.check,
  onPressed: () => _save(),
);
```

### 6. Verify

```bash
flutter analyze
flutter test test/widgets/app_button_test.dart
```

## Don't

- Skip `const` on the constructor — the lint `prefer_const_constructors` will flag callers
- Hardcode colors or sizes — use `Theme.of(context).colorScheme.*` and `Theme.of(context).textTheme.*`
- Inherit from a Material widget — wrap it instead
- Mix multiple public widgets in one file — one widget per file
- Add an unrelated parameter "just in case" — keep the API minimal

## Do

- Use `final` fields and a `const` constructor
- Default optional parameters sensibly (`null` for callbacks → disabled)
- Pull colors and typography from `Theme.of(context)`
- Add a `Semantics` wrapper if the widget represents a non-obvious role (most Material widgets supply semantics already)
- Write at least one widget test; two if the widget has both enabled and disabled states
