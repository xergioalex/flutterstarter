---
name: add-resource
description: Add an asset (image, font, locale string) to the Flutter asset pipeline so it ships to every platform
---

# Skill: `/add-resource`

Add a resource — image, font, or localized string — to the Flutter asset pipeline. Resources declared here ship to **every** target (Android, iOS, macOS, Linux, Windows, Web) automatically.

## When to use

The user asks to "add an image", "bundle a font", "add a string", or "add a translation". Three flavors live here; pick the matching sub-flow.

## Inputs to confirm with the user

- **Resource type** — image, font, or localized string
- **File name(s)** for images/fonts, **key + locale(s)** for strings
- **Target locales** for strings — minimum English; if more, list them

---

## Sub-flow A: Add an image

### 1. Place the file

```
assets/
└── images/
    └── logo.png             # 1x
    └── 2.0x/logo.png        # 2x — optional, for higher density
    └── 3.0x/logo.png        # 3x — optional
```

Flutter automatically picks the matching density at runtime. Use square dimensions where possible (icons especially).

### 2. Declare it in `pubspec.yaml`

Edit the `flutter:` block. If `assets:` doesn't exist yet, add it:

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/images/logo.png
```

You can declare a directory to bundle every file inside it (no recursion):

```yaml
  assets:
    - assets/images/
```

### 3. Reference from Dart

```dart
Image.asset(
  'assets/images/logo.png',
  semanticLabel: 'Company logo',
  cacheWidth: 256,
)
```

For decorative images, use `excludeFromSemantics: true`. For meaningful ones, always set `semanticLabel`.

### 4. Verify

```bash
flutter pub get                  # Re-resolve assets
flutter run                      # Visually confirm the image renders
```

---

## Sub-flow B: Add a font

### 1. Place the font files

```
assets/
└── fonts/
    └── Inter-Regular.ttf
    └── Inter-Bold.ttf
```

Use `.ttf` or `.otf`. Confirm the license permits redistribution.

### 2. Declare it in `pubspec.yaml`

```yaml
flutter:
  uses-material-design: true
  fonts:
    - family: Inter
      fonts:
        - asset: assets/fonts/Inter-Regular.ttf
        - asset: assets/fonts/Inter-Bold.ttf
          weight: 700
```

### 3. Reference from `ThemeData`

Wire the font into the theme so every widget inherits it:

```dart
// lib/main.dart
theme: ThemeData(
  colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
  textTheme: const TextTheme(),  // Inherits Inter via fontFamily below
  fontFamily: 'Inter',
),
```

For a single widget, use `style: TextStyle(fontFamily: 'Inter')` — but prefer the theme.

### 4. Verify

```bash
flutter pub get
flutter run
```

Restart (capital `R`) the running app — fonts are loaded at startup.

---

## Sub-flow C: Add a localized string

This sub-flow assumes `flutter_localizations` + `intl` are wired. If they aren't yet, follow [docs/I18N_GUIDE.md](../../docs/I18N_GUIDE.md) first to bootstrap, then return here.

### 1. Add the key to the source ARB

Edit `lib/l10n/app_en.arb` (the source of truth for English):

```json
{
  "appTitle": "Hello World Flutter",
  "@appTitle": {
    "description": "App title shown in the AppBar"
  },
  "taskListTitle": "Tasks",
  "@taskListTitle": {
    "description": "AppBar title for the task list screen"
  }
}
```

Each key has a sibling `@<key>` entry with a `description` (helps translators and grep).

### 2. Add the same key to every other locale ARB

For each locale file (`app_es.arb`, `app_fr.arb`, etc.), add the **same key** with the translated value:

```json
// lib/l10n/app_es.arb
{
  "taskListTitle": "Tareas"
}
```

If you don't have a translation yet, copy the English value as a placeholder and mark it with a `// TODO(i18n):` in the code that uses it. Do **not** omit the key — that breaks the type-safe accessor on that locale.

### 3. Regenerate

```bash
flutter gen-l10n
```

This produces / updates `lib/l10n/app_localizations.dart` and per-locale companion files. Most setups also regenerate on save via the IDE.

### 4. Use it from Dart

```dart
import 'package:flutter_gen/gen_l10n/app_localizations.dart';

Text(AppLocalizations.of(context)!.taskListTitle);
```

### 5. Verify

```bash
flutter analyze                  # Catches missing keys in any locale
flutter test                     # Runs widget tests under the default locale
flutter run -d <device>          # Switch device language to test other locales
```

---

## Don't

- Inline a path in many places — declare it once in `pubspec.yaml` and reference by string, ideally a constant
- Forget to add the asset to `pubspec.yaml` — Dart code referencing it will crash at runtime
- Add 2x/3x variants without a 1x base — the base is required
- Add a string to one ARB and forget the others — translations rot fast
- Use a font without confirming the license

## Do

- Group images by feature when they get numerous (`assets/images/onboarding/`, `assets/images/avatars/`)
- Use SVGs (via `flutter_svg`) when the image is iconography
- Set `cacheWidth` / `cacheHeight` on large bitmaps to reduce memory
- Always include `semanticLabel` on meaningful images, `excludeFromSemantics: true` on decorative ones
- Keep `lib/l10n/app_en.arb` as the source of truth — every other locale mirrors its keys
