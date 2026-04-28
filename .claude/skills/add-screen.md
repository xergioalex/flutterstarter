---
name: add-screen
description: Add a new shared screen widget under lib/features/<feature>/ wired into MyApp, with state, strings, and a basic widget test
---

# Skill: `/add-screen`

Add a new screen as a `Widget` (Stateless or Stateful) under `lib/features/<feature>/`, wire it into `MyApp`'s `home:`, route any user-visible strings, and stub a widget test.

## When to use

The user asks to "add a screen", "add a page", or "create a new feature view". This is the canonical path for any new screen in the app.

## Inputs to confirm with the user

- **Screen name** (e.g., `TaskList`, `Settings`) — used to derive the file name (`task_list_screen.dart`) and class name (`TaskListScreen`)
- **What it shows** — a sentence or two of intent
- **Local state needed?** Default: yes if any user input or async data; promote to `StatefulWidget`. If pure layout, keep `StatelessWidget`.
- **How is it reached** — replaces `MyHomePage` as the new `home:`, or sibling navigated to from another screen

## Procedure

### 1. Pick the package

The Dart package is `hello_world_flutter`. Sub-package by **feature**, not layer:

```
lib/
└── features/
    └── <feature>/
        ├── <feature>_screen.dart          # The screen widget
        ├── <feature>_controller.dart      # Optional, if state is non-trivial
        └── <feature>_state.dart           # Optional, only when state has shape
```

For a `TaskList` screen → folder `lib/features/task_list/`, file `lib/features/task_list/task_list_screen.dart`.

### 2. Create the screen widget

Stateless (preferred when there's no local state):

```dart
// lib/features/task_list/task_list_screen.dart
import 'package:flutter/material.dart';

class TaskListScreen extends StatelessWidget {
  const TaskListScreen({super.key, required this.title});

  final String title;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
        title: Text(title),
      ),
      body: const Center(child: Text('No tasks yet')),
    );
  }
}
```

Stateful (when local `setState` is needed):

```dart
// lib/features/task_list/task_list_screen.dart
import 'package:flutter/material.dart';

class TaskListScreen extends StatefulWidget {
  const TaskListScreen({super.key, required this.title});

  final String title;

  @override
  State<TaskListScreen> createState() => _TaskListScreenState();
}

class _TaskListScreenState extends State<TaskListScreen> {
  final List<String> _tasks = <String>[];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(widget.title)),
      body: ListView.builder(
        itemCount: _tasks.length,
        itemBuilder: (context, index) => ListTile(title: Text(_tasks[index])),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => setState(() => _tasks.add('Task ${_tasks.length + 1}')),
        tooltip: 'Add task',
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

Rules:

- `const` constructor with `super.key` and `final` fields
- All user-visible strings come from a localizations source (see step 3)
- Lists use `ListView.builder`, never `Column` for unbounded content
- Material 3 theming via `Theme.of(context).colorScheme.*` — never hardcoded colors

### 3. Add the strings

If `flutter_localizations` is **already wired** (see [docs/I18N_GUIDE.md](../../docs/I18N_GUIDE.md)):

1. Edit `lib/l10n/app_en.arb` (and any other locales) to add the new key:
   ```json
   "taskListTitle": "Tasks",
   "@taskListTitle": { "description": "AppBar title for the task list screen" }
   ```
2. Run `flutter gen-l10n` (or rely on the auto-gen on save).
3. Reference via `AppLocalizations.of(context)!.taskListTitle`.

If l10n is **not yet wired**, hardcode the string with a `// TODO(i18n):` marker so it's grep-able:

```dart
// TODO(i18n): wire flutter_localizations and replace with AppLocalizations.of(context)!.taskListTitle
title: 'Tasks',
```

### 4. Wire into `MyApp`

Edit `lib/main.dart` to make the new screen the `home:`, or route to it from another screen:

```dart
// lib/main.dart
import 'package:flutter/material.dart';
import 'package:hello_world_flutter/features/task_list/task_list_screen.dart';

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple)),
      home: const TaskListScreen(title: 'Tasks'),
    );
  }
}
```

If a router has been adopted (e.g., `go_router`), register the route there instead — do not introduce a new `MaterialApp.home`.

### 5. Add a widget test

```dart
// test/features/task_list/task_list_screen_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:hello_world_flutter/features/task_list/task_list_screen.dart';

void main() {
  testWidgets('TaskListScreen shows the AppBar title', (tester) async {
    await tester.pumpWidget(
      const MaterialApp(home: TaskListScreen(title: 'Tasks')),
    );

    expect(find.text('Tasks'), findsOneWidget);
  });
}
```

### 6. Verify

```bash
flutter analyze                  # No warnings
flutter test                     # All tests pass
flutter run                      # Smoke-test on the default device with hot reload
```

If you target multiple platforms, also smoke-test on at least one mobile and one desktop/web target.

### 7. Documentation

If the screen introduces a new pattern (state-management library, navigation library, dependency injection, etc.), update [docs/ARCHITECTURE.md](../../docs/ARCHITECTURE.md) and [AGENTS.md](../../AGENTS.md).

## Don't

- Hardcode user-visible strings without a `// TODO(i18n):` marker
- Use `Column` for any list that could grow beyond ~10 items
- Hardcode colors with `Color(0xFF...)` — always use `Theme.of(context).colorScheme.*`
- Skip the widget test — even one assertion catches regressions
- Add a platform-specific screen — screens live in `lib/`, never in `android/` or `ios/`
- Leave `MyHomePage` (the counter sample) wired in alongside a new home screen — pick one root

## Do

- Keep the widget `StatelessWidget` until you genuinely need `setState`
- Use `const` everywhere the analyzer allows
- Theme via `Theme.of(context)` so dark mode and theming flow automatically
- Use `ListView.builder` for any list — even a list of 3 items today
- Wrap meaningful interactive elements in `Semantics` or use existing material widgets that already provide it
