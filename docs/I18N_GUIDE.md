# Internationalization (i18n)

How to localize user-visible strings in this Flutter starter using `flutter_localizations` + `intl` and ARB files. The starter does **not** ship with i18n wired — this guide covers both bootstrapping the system on a fresh fork and the day-to-day workflow of adding strings.

## Status today

```yaml
# pubspec.yaml — current state
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
```

No `flutter_localizations` or `intl` yet. The default counter sample hardcodes its strings:

```dart
// lib/main.dart — current
home: const MyHomePage(title: 'Flutter Demo Home Page'),
```

This is acceptable for the starter (single-language demo), but **any product code shipping to users must wire i18n first**. Bootstrap once, then every new string follows the workflow below.

## Bootstrapping (one-time)

### 1. Add the dependencies

```yaml
# pubspec.yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_localizations:
    sdk: flutter
  intl: any                        # version selected by Flutter SDK

flutter:
  generate: true                   # turns on the gen-l10n pipeline
```

Run `flutter pub get`.

### 2. Configure `l10n.yaml`

Create `l10n.yaml` at the repo root:

```yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
synthetic-package: false
output-dir: lib/l10n
```

`synthetic-package: false` puts the generated file inside `lib/l10n/` so you can import it via `package:hello_world_flutter/l10n/app_localizations.dart`. The synthetic-package alternative imports via `package:flutter_gen/...` — pick one and stick with it.

### 3. Create the source ARB

```json
// lib/l10n/app_en.arb
{
  "@@locale": "en",
  "appTitle": "Flutter Demo",
  "@appTitle": {
    "description": "App title shown in the device launcher and the AppBar"
  },
  "counterMessage": "You have pushed the button this many times:",
  "@counterMessage": {
    "description": "Explanatory line above the counter value"
  }
}
```

ARB keys are camelCase. Each key has a sibling `@<key>` entry with at least a `description` (helps translators and grep-ability).

### 4. Generate

```bash
flutter gen-l10n                   # produces lib/l10n/app_localizations.dart
```

Most setups also regenerate on save via the IDE.

### 5. Wire into `MaterialApp`

```dart
// lib/main.dart
import 'package:flutter/material.dart';
import 'package:flutter_localizations/flutter_localizations.dart';
import 'package:hello_world_flutter/l10n/app_localizations.dart';

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      onGenerateTitle: (context) => AppLocalizations.of(context)!.appTitle,
      localizationsDelegates: const [
        AppLocalizations.delegate,
        GlobalMaterialLocalizations.delegate,
        GlobalWidgetsLocalizations.delegate,
        GlobalCupertinoLocalizations.delegate,
      ],
      supportedLocales: const [Locale('en')],
      theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple)),
      home: const MyHomePage(),
    );
  }
}
```

### 6. Use it from a widget

```dart
import 'package:hello_world_flutter/l10n/app_localizations.dart';

Text(AppLocalizations.of(context)!.counterMessage)
```

## Day-to-day workflow

### Adding a new string

1. **Add the key to `lib/l10n/app_en.arb`** (the source of truth):

   ```json
   "saveButton": "Save",
   "@saveButton": { "description": "Label for the primary save action" }
   ```

2. **Add the same key to every other locale ARB** (`app_es.arb`, `app_fr.arb`, etc.). If you don't have a translation yet, copy the English value as a placeholder and mark with `// TODO(i18n):` in the consuming code. Do **not** omit the key — that breaks the type-safe accessor on that locale.

3. **Regenerate** (or rely on auto-gen):

   ```bash
   flutter gen-l10n
   ```

4. **Use it**:

   ```dart
   FilledButton(onPressed: _save, child: Text(AppLocalizations.of(context)!.saveButton))
   ```

### Adding a new locale

1. **Create the ARB** for the new locale, e.g. `lib/l10n/app_es.arb`:

   ```json
   {
     "@@locale": "es",
     "appTitle": "Flutter Demo",
     "counterMessage": "Has pulsado el botón este número de veces:"
   }
   ```

   Every key from `app_en.arb` must appear here.

2. **Register the locale** in `MaterialApp`:

   ```dart
   supportedLocales: const [
     Locale('en'),
     Locale('es'),
   ],
   ```

3. **Regenerate**:

   ```bash
   flutter gen-l10n
   ```

4. **Test on a device** with the new locale set (Settings → Language).

### Plurals and interpolation

ARB supports ICU MessageFormat for plurals and placeholders:

```json
"taskCount": "{count, plural, =0{No tasks} =1{1 task} other{{count} tasks}}",
"@taskCount": {
  "description": "Number of tasks in the list",
  "placeholders": {
    "count": { "type": "int" }
  }
}
```

Usage:

```dart
Text(AppLocalizations.of(context)!.taskCount(_tasks.length))
```

Named placeholders:

```json
"welcomeUser": "Welcome, {name}!",
"@welcomeUser": {
  "placeholders": { "name": { "type": "String" } }
}
```

```dart
Text(AppLocalizations.of(context)!.welcomeUser(user.firstName))
```

### Date / number formatting

For dates, currencies, and numbers, use `intl`'s formatters tied to the current locale:

```dart
import 'package:intl/intl.dart';

final locale = Localizations.localeOf(context).toString();
final formatter = DateFormat.yMMMd(locale);
Text(formatter.format(DateTime.now()))
```

Don't hardcode date format patterns — let `intl` pick the locale-correct one.

## Conventions

- ARB keys are **camelCase** (`saveButton`, not `save_button`)
- Every key has a `@<key>` sibling with a `description` for translators
- `app_en.arb` is the **source of truth** — every other locale mirrors its keys
- Never hardcode user-visible strings in widgets. If l10n isn't wired yet, mark hardcoded strings with `// TODO(i18n):` so they're grep-able
- One key per concept — don't reuse a generic `cancel` key for "Cancel order" and "Cancel reservation"
- Prefer ICU plural / select syntax over manual `if/else` in Dart

## Verifying

```bash
flutter analyze                    # Catches missing keys in any locale
flutter test                       # Runs widget tests under the default locale
flutter run -d <device>            # Switch device language to test
```

For testing other locales in widget tests, override `Localizations` in `pumpWidget`:

```dart
await tester.pumpWidget(
  MaterialApp(
    locale: const Locale('es'),
    localizationsDelegates: const [AppLocalizations.delegate],
    supportedLocales: const [Locale('en'), Locale('es')],
    home: const MyApp(),
  ),
);
```

## Common pitfalls

- **Adding a key to one ARB only** — `flutter analyze` will complain on the missing locales. Always mirror keys across all ARBs.
- **Forgetting `flutter gen-l10n`** after adding a key — IDE often regenerates on save, but CI doesn't. Run it explicitly before committing.
- **Hardcoding a date format string** — breaks RTL locales and locale-specific separators. Use `DateFormat.yMMMd(locale)` instead.
- **Concatenating strings** to compose a sentence (`'Welcome, ' + name + '!'`) — breaks word-order languages. Use ICU placeholders.

## See also

- [STANDARDS.md](STANDARDS.md) — strings & i18n rules
- [.claude/skills/add-resource.md](../.claude/skills/add-resource.md) — sub-flow C covers adding a localized string
- Flutter docs: `https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization`
