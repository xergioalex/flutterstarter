---
name: bump-deps
description: Update pubspec.yaml safely with verification (changelog review, analyze, test, build per target)
---

# Skill: `/bump-deps`

Update one or more dependencies in `pubspec.yaml`, regenerate `pubspec.lock`, and verify nothing breaks across the targets you ship to.

## When to use

The user asks to "bump dependencies", "update packages", "upgrade Flutter", or `flutter pub outdated` reports drift you want to fix.

## Inputs to confirm with the user

- **Scope** — single dependency by name, or a sweep of all outdated ones
- **Tolerance** — patch only (safe), minor (mostly safe), or major (breaking)
- **Targets to verify** — at minimum the platforms the project ships to (today: Android + iOS + macOS + Linux + Windows + Web)

## Procedure

### 1. Capture the current state

Before changing anything, snapshot what's there:

```bash
flutter pub outdated
```

This prints three columns: **Current**, **Upgradable** (within constraints), **Resolvable** (with `pub upgrade --major-versions`). Read it before deciding what to change.

```bash
git diff pubspec.yaml pubspec.lock      # Confirm clean
```

### 2. Decide one bump at a time

Major bumps deserve their own commit. For each dep:

1. Visit `https://pub.dev/packages/<name>/changelog` and read the entries between the current and target versions.
2. Note any breaking changes — those are the actual work.
3. If the package is multi-platform, confirm the new version still supports every target you ship to (look at the **Platforms** section on the pub.dev page).

### 3. Edit `pubspec.yaml`

Pick one approach:

**Single dependency by hand** (preferred for major bumps):

```yaml
dependencies:
  cupertino_icons: ^1.0.8        # was ^1.0.6
```

**Sweep upgrade** (preferred for patch / minor bumps):

```bash
flutter pub upgrade                          # Within current constraints
flutter pub upgrade --major-versions         # Will edit pubspec.yaml, allowing majors
```

`--major-versions` rewrites the constraints in `pubspec.yaml` — review the diff before committing.

### 4. Regenerate the lock file

```bash
flutter pub get
```

If the resolution fails, the error message names the conflict — usually two packages depend on incompatible versions of a third. Resolve by:

- Loosening one constraint
- Pinning one transitive via `dependency_overrides` (only as a temporary workaround)
- Picking a different version of the offending package

### 5. Run the static checks

```bash
flutter analyze                              # Type errors + lints
dart format --set-exit-if-changed .          # Formatting (CI-style)
```

If `flutter analyze` reports new errors, the bumped package's API likely changed. Read its CHANGELOG; apply the migration.

### 6. Run the tests

```bash
flutter test
```

Pay attention to widget tests — UI-package bumps (Material, animations) can shift pixel layout and break golden tests. Regenerate goldens only after confirming the new layout is intentional:

```bash
flutter test --update-goldens
```

### 7. Build for each target

This is the gate that catches platform-channel breakages and plugin compatibility issues:

```bash
flutter build apk --debug                    # Fast, sufficient to catch Android compile breakage
flutter build ios --debug --no-codesign      # Catches iOS / CocoaPods issues
flutter build macos --debug
flutter build linux --debug
flutter build windows --debug
flutter build web                            # Web is fast; always run it
```

Don't skip a target you ship to.

### 8. Commit

Stage `pubspec.yaml` AND `pubspec.lock` together:

```bash
git add pubspec.yaml pubspec.lock
git commit -m "chore: bump <package_name> to <version>"
```

For a sweep upgrade:

```bash
git commit -m "chore: bump dependencies (flutter pub upgrade --major-versions)"
```

Keep dep bumps in their own commit — never bundled with feature work.

### 9. If you bumped Flutter or Dart SDK constraints

Edit `environment:` in `pubspec.yaml`:

```yaml
environment:
  sdk: ^3.11.5
  flutter: ">=3.18.0"
```

Run `flutter --version` to confirm the local SDK matches. If the team uses `fvm`, also update `.fvmrc`.

### 10. Update documentation

If the bump changes anything noted in [docs/TECHNOLOGIES.md](../../docs/TECHNOLOGIES.md), update that file in the same commit.

## Don't

- Bump multiple major versions in one commit — review them separately
- Edit `pubspec.lock` by hand — always regenerate via `flutter pub get`
- Use `dependency_overrides` as a permanent fix — it masks real conflicts
- Skip building each target — `flutter test` doesn't catch compile errors in platform code
- Pin without `^` (`cupertino_icons: 1.0.8`) — that prevents minor / patch updates

## Do

- One major bump per commit; one minor sweep per commit
- Read the CHANGELOG between current and target versions for each package
- Verify on every shipped target before committing
- Stage `pubspec.yaml` and `pubspec.lock` together — never apart
- Update [docs/TECHNOLOGIES.md](../../docs/TECHNOLOGIES.md) when major versions move
