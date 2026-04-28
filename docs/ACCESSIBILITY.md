# Accessibility

How to build screens that work with screen readers (TalkBack on Android, VoiceOver on iOS / macOS, Narrator on Windows, Orca on Linux), respect system text-scaling settings, meet contrast requirements, and support RTL languages. Accessibility (a11y) is a **MUST**, not a nice-to-have — see [AGENTS.md](../AGENTS.md#9-accessibility-standards-mandatory) for the rules.

## The four pillars

1. **Semantics** — every interactive element announces itself to screen readers
2. **Contrast** — text and icons remain readable in light + dark theme
3. **Touch targets** — minimum 48dp / 48pt
4. **RTL support** — layout mirrors automatically in right-to-left locales

## Use Material widgets — they carry semantics for free

Every Material component already wires up the right semantics: `Button` is announced as "button", `Switch` as "toggle on/off", `Slider` with min/max values, `TextField` with edit hints. Reach for `GestureDetector` only when the role is non-button.

```dart
// Bad — screen readers announce nothing meaningful
GestureDetector(
  onTap: _save,
  child: Container(padding: const EdgeInsets.all(16), child: const Text('Save')),
)

// Good — TalkBack/VoiceOver announce: "Save, button. Double-tap to activate."
FilledButton(onPressed: _save, child: const Text('Save'))
```

If you genuinely need a custom interactive widget, wrap the inner part in `Semantics`:

```dart
Semantics(
  button: true,
  label: 'Save changes',
  onTap: _save,
  child: GestureDetector(onTap: _save, child: _customVisual),
)
```

## Images and icons

```dart
// Meaningful image — announced by name
Image.asset('assets/images/logo.png', semanticLabel: 'Acme logo')

// Decorative image — skipped by screen readers
Image.asset('assets/images/divider.png', excludeFromSemantics: true)
```

Same rule for `Icon`:

```dart
Icon(Icons.check, semanticLabel: 'Completed')         // meaningful
Icon(Icons.star, semanticLabel: null)                 // decorative
```

When an icon is inside an `IconButton`, the button's label takes precedence:

```dart
IconButton(
  onPressed: _favorite,
  icon: const Icon(Icons.favorite),
  tooltip: 'Add to favorites',                        // becomes the semantic label
)
```

## Material 3 contrast tokens

Hardcoded colors are an accessibility bug. Material 3's `colorScheme` is contrast-vetted in light and dark variants:

```dart
// Bad
Container(color: const Color(0xFFFFFFFF), child: const Text('Hello', style: TextStyle(color: Color(0xFF000000))))

// Good — auto-adapts to dark mode
Container(
  color: Theme.of(context).colorScheme.surface,
  child: Text('Hello', style: TextStyle(color: Theme.of(context).colorScheme.onSurface)),
)
```

The `on*` colors are paired with their backgrounds — `onPrimary` on `primary`, `onSurface` on `surface`, etc. Always use the matching pair so contrast stays correct.

For one-off custom colors, use a [theme extension](https://api.flutter.dev/flutter/material/ThemeExtension-class.html) so dark/light variants are explicit.

## Touch targets

Minimum 48dp on Android, 48pt on iOS — Material widgets default to this. Don't shrink past `VisualDensity.standard`:

```dart
// Bad — 24dp tap target on a dense visual density
IconButton(
  onPressed: _delete,
  visualDensity: VisualDensity.compact,                // squeezes well below 48dp
  icon: const Icon(Icons.delete),
)

// Good
IconButton(onPressed: _delete, icon: const Icon(Icons.delete))
```

For custom widgets with their own tap region, wrap with `MaterialTapTargetSize.padded` (the default) or pad the `InkWell` so the hit area is at least 48dp:

```dart
InkWell(
  onTap: _action,
  child: const SizedBox(width: 48, height: 48, child: Center(child: Icon(Icons.add))),
)
```

## Text scaling

Users may scale system text up to 200% or more. Layouts must accommodate:

- Use `Theme.of(context).textTheme.*` so every text widget participates in scaling
- Don't fix heights of text-bearing widgets (`SizedBox(height: 32, child: Text(...))`)
- Test with `MediaQuery.of(context).textScaler.scale(...)` cranked up:
  ```dart
  await tester.pumpWidget(
    MaterialApp(
      builder: (context, child) => MediaQuery(
        data: const MediaQueryData(textScaler: TextScaler.linear(2.0)),
        child: child!,
      ),
      home: const Screen(),
    ),
  );
  ```

If the layout overflows at 1.5×, the layout is not accessible — refactor to use `Flexible` / `Expanded` / `FittedBox`.

## RTL (right-to-left) support

Flutter handles RTL automatically when `Directionality` is in scope (every `MaterialApp` provides it based on the device locale). Use **directional** padding so margins flip correctly:

```dart
// Bad — left and right are LTR-only concepts
Padding(padding: const EdgeInsets.only(left: 16), child: ...)

// Good — start = left in LTR, right in RTL
Padding(padding: const EdgeInsetsDirectional.only(start: 16), child: ...)
```

Same for `Alignment`:

```dart
Align(alignment: AlignmentDirectional.centerStart, child: ...)
```

Test with an RTL locale (Arabic, Hebrew):

```dart
testWidgets('Layout mirrors in RTL', (tester) async {
  await tester.pumpWidget(
    const MaterialApp(
      locale: Locale('ar'),
      home: Directionality(textDirection: TextDirection.rtl, child: Screen()),
    ),
  );
  // Assert mirrored layout
});
```

## Focus order

For keyboard navigation (web + desktop) and switch-control users, the focus order matters:

- The visual reading order should match the focus traversal order
- Use `FocusTraversalGroup` to override traversal where needed
- Test with **Tab** on web/desktop to confirm focus moves logically

Skip-navigation interactive elements (decorative icons, etc.) shouldn't grab focus:

```dart
ExcludeFocus(child: const _DecorativeWidget())
```

## Group related semantics

When several visual elements form one logical thing, `MergeSemantics` collapses them so the screen reader announces them together:

```dart
MergeSemantics(
  child: Row(
    children: const [
      Icon(Icons.warning),
      SizedBox(width: 8),
      Text('Battery low'),
    ],
  ),
)
```

Without `MergeSemantics`, the screen reader announces "warning" and "battery low" as two separate items.

## Live regions for async updates

When content updates without user interaction (a toast, a count badge), wrap in `Semantics(liveRegion: true)` so screen readers announce the change:

```dart
Semantics(
  liveRegion: true,
  child: Text('${_unreadCount} unread'),
)
```

## Testing accessibility

### Per-platform manual tests

Turn on the platform's screen reader and walk through the main flows:

| Platform | Screen reader | How to enable |
|---|---|---|
| Android | TalkBack | Settings → Accessibility → TalkBack |
| iOS | VoiceOver | Settings → Accessibility → VoiceOver, or triple-press the side button if shortcut is set |
| macOS | VoiceOver | System Settings → Accessibility → VoiceOver, or ⌘F5 |
| Windows | Narrator | Win + Ctrl + Enter |
| Linux | Orca | Most distros bundle it; launch via `orca` |
| Web | NVDA (free, Windows) / VoiceOver | Browser-dependent |

### Flutter's accessibility scanner

Wrap a widget tree in `SemanticsDebugger` during dev to see the semantics tree visually:

```dart
MaterialApp(
  home: const SemanticsDebugger(child: MyApp()),
)
```

### Automated checks in tests

```dart
testWidgets('AppBar title has accessible label', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: MyApp()));

  final SemanticsNode node = tester.getSemantics(find.byType(AppBar));
  expect(node.label, isNotEmpty);
});
```

The `flutter_test` matchers `meetsGuideline(textContrastGuideline)`, `meetsGuideline(androidTapTargetGuideline)`, and `meetsGuideline(iOSTapTargetGuideline)` automate common audits:

```dart
testWidgets('Screen meets contrast guidelines', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: MyApp()));
  await expectLater(tester, meetsGuideline(textContrastGuideline));
});
```

## Common pitfalls

- **`Icon(Icons.x)` with no semantic label or `null` semanticLabel** — the screen reader announces "image", which is useless. Decide: meaningful (set the label) or decorative (`semanticLabel: null` is acceptable, but explicit `excludeFromSemantics: true` on `Image` is clearer).
- **Custom buttons via `GestureDetector`** — strip the screen reader of role information. Use `InkWell` / `TextButton` / `IconButton` or wrap with `Semantics(button: true, ...)`.
- **Hardcoded `Color(0xFF...)`** — fails dark mode, fails contrast guidelines under accessibility settings.
- **`EdgeInsets.only(left: ...)`** — breaks RTL layouts. Use `EdgeInsetsDirectional`.
- **Tappable areas under 48dp** — `IconButton(visualDensity: VisualDensity.compact)` and similar density tweaks shrink touch targets.
- **`textScaler` not tested** — layouts that overflow at 1.5× system text scale.

## See also

- [AGENTS.md](../AGENTS.md#9-accessibility-standards-mandatory) — the rules
- [STANDARDS.md](STANDARDS.md) — widget conventions
- Flutter docs: `https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility`
