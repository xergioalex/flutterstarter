# AI Agent Onboarding

The first-run flow for any AI coding assistant (Claude Code, Cursor, Codex, Gemini, GitHub Copilot, etc.) joining work on this repo. The goal: by the time the agent makes its first edit, it has read the right files and understands the rules it must follow.

## The 90-second onboarding

Every AI agent should do the following before its first edit:

1. **Read [AGENTS.md](../AGENTS.md) end-to-end.** This is the single source of truth — non-negotiable rules, project structure, mandatory conventions. Don't skim.
2. **Skim [README.md](../README.md)** to know what humans expect to find at the surface.
3. **Skim [.claude/README.md](../.claude/README.md)** to know what slash-command skills and specialized agents are available.
4. **Identify the active task** — usually inferrable from the user's prompt or current git state. Decide which `docs/` files are relevant before diving in.

This is the bare minimum. For non-trivial tasks, also read the relevant deep-dive docs (see "Per-task reading list" below).

## Per-task reading list

| Task | Read first |
|---|---|
| Add a screen | [.claude/skills/add-screen.md](../.claude/skills/add-screen.md), [STANDARDS.md](STANDARDS.md), [ARCHITECTURE.md](ARCHITECTURE.md) |
| Add a reusable widget | [.claude/skills/add-widget.md](../.claude/skills/add-widget.md), [STANDARDS.md](STANDARDS.md), [PERFORMANCE.md](PERFORMANCE.md) |
| Add a platform channel | [.claude/skills/add-platform-channel.md](../.claude/skills/add-platform-channel.md), [PLATFORMS.md](PLATFORMS.md), [SECURITY.md](SECURITY.md) |
| Add an asset / locale string | [.claude/skills/add-resource.md](../.claude/skills/add-resource.md), [I18N_GUIDE.md](I18N_GUIDE.md) |
| Write tests | [.claude/skills/write-tests.md](../.claude/skills/write-tests.md), [TESTING_GUIDE.md](TESTING_GUIDE.md) |
| Diagnose a build failure | [.claude/skills/fix-build.md](../.claude/skills/fix-build.md), [DEVELOPMENT_COMMANDS.md](DEVELOPMENT_COMMANDS.md), [PLATFORMS.md](PLATFORMS.md) |
| Bump dependencies | [.claude/skills/bump-deps.md](../.claude/skills/bump-deps.md), [TECHNOLOGIES.md](TECHNOLOGIES.md) |
| Rebrand a fork | [.claude/skills/fork-rebrand.md](../.claude/skills/fork-rebrand.md), [FORK_CUSTOMIZATION.md](FORK_CUSTOMIZATION.md) |
| Build a release | [.claude/skills/release-android.md](../.claude/skills/release-android.md) (or matching), [BUILD_DEPLOY.md](BUILD_DEPLOY.md) |
| Update docs | [DOCUMENTATION_GUIDE.md](DOCUMENTATION_GUIDE.md), [.claude/agents/doc-writer.md](../.claude/agents/doc-writer.md) |

## Slash-command invocation

When the user types a slash command (or `#<name>` on hosts that intercept `/`):

1. **Look up the command** in [.claude/README.md](../.claude/README.md) — the table maps `/<name>` to the skill file
2. **Read the linked skill file end-to-end** before doing anything
3. **Follow its steps exactly** — the file IS the spec, no improvising
4. **Pause if the skill asks for input or confirmation** — don't guess

For non-Claude hosts (Cursor, Codex, Gemini), the user invokes by `#<name>` or by writing the command name in plain text. Same procedure.

## Ground rules (summary)

The full rules live in [AGENTS.md](../AGENTS.md). Highlights every agent must internalize:

1. **English only** — code, comments, identifiers, commit messages, docs
2. **Single codebase first** — write in `lib/` before reaching for platform code
3. **`const` everywhere** — every constructor that can be `const`, is
4. **Material theme tokens** — never hardcoded colors
5. **`ListView.builder`** — never `Column` over an unbounded list
6. **`AppLocalizations.of(context)!.<key>`** — never hardcoded user-visible strings (mark with `// TODO(i18n):` if l10n isn't yet wired)
7. **Tests in `test/`** — every public class/function in `lib/` has at least one test
8. **`flutter analyze` clean** — no new warnings introduced
9. **`pubspec.yaml` + `pubspec.lock` together** — staged in the same commit
10. **`CLAUDE.md` is a symlink** to `AGENTS.md` — edit `AGENTS.md`, never `CLAUDE.md`

## Working environment expectations

- **Flutter SDK** — 3.18 stable channel or newer (the project's `.metadata` records the create-time revision)
- **Dart SDK** — 3.11.5+ (auto-bundled with Flutter)
- **Android Studio / IntelliJ** — sufficient for Android + Dart work
- **Xcode** — required on macOS for iOS / macOS builds
- **A device or emulator/simulator** for the target platform — the agent should ask if unsure which is connected

If the agent needs to verify the toolchain, run `flutter doctor -v`.

## Identifying the active task

If the user prompt is ambiguous, check git context:

- `git status` — what files are changed/untracked
- `git log -5 --oneline` — recent commits hint at the in-flight feature
- `git branch --show-current` — branch name often encodes the task

For tasks that span multiple files, sketch a plan before editing.

## What to do when stuck

- **Failing build** — run [.claude/skills/fix-build.md](../.claude/skills/fix-build.md) top-to-bottom
- **Conflicting conventions** — `AGENTS.md` wins; `docs/` wins over inferred patterns; in-code comments lose
- **Missing context** — ask the user. Don't guess identifiers, file paths, or product decisions
- **Documentation contradicts code** — the code is correct; flag the doc as stale and update it (per [DOCUMENTATION_GUIDE.md](DOCUMENTATION_GUIDE.md))

## Multi-agent handoff

If multiple AI agents are working on this repo (one in Cursor, one in Claude Code, etc.), follow [AI_AGENT_COLLAB.md](AI_AGENT_COLLAB.md) for handoff conventions.

## See also

- [AGENTS.md](../AGENTS.md) — the master rules
- [README.md](../README.md) — human-facing intro
- [.claude/README.md](../.claude/README.md) — skills + agents catalog
- [DOCUMENTATION_GUIDE.md](DOCUMENTATION_GUIDE.md) — when and how to update docs
