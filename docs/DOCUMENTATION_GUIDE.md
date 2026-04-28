# Documentation Guide

When and how to update the documentation in this repo. The docs are a contract between past, present, and future agents (human and AI) — keeping them in sync with the code is part of every change, not an afterthought.

## When to update docs

### Always require a doc update

A PR **must** include doc changes when it:

- Adds a new feature folder under `lib/features/<x>/`
- Introduces a new pattern (state-management library, router, dependency injection, etc.)
- Adds or removes a dependency with non-trivial impact (state-management, networking, navigation)
- Adds or removes a platform target (Android, iOS, macOS, Linux, Windows, Web)
- Adds a platform channel
- Bumps a major dependency version
- Changes a documented identifier (Dart package name, Android `applicationId`, iOS bundle id, app display name)
- Adds, removes, or modifies a slash-command skill or specialized agent in `.claude/`

### Often require a doc update

- A non-obvious convention is decided (folder layout choice, naming pattern)
- A workaround for a bug-prone area lands (e.g., a special `-keep` rule for ProGuard)
- A build flag changes meaning (signing config, minification toggle)

### Rarely require a doc update

- Bug fix within an existing pattern
- Routine version bump within the same major version
- Style-only refactor

## Where each fact lives (single source of truth)

If the same fact would naturally live in two places, pick one and link from the other.

| Concept | Source of truth |
|---|---|
| Coding conventions (naming, imports, widgets) | [STANDARDS.md](STANDARDS.md) |
| Commands and how to run | [DEVELOPMENT_COMMANDS.md](DEVELOPMENT_COMMANDS.md) |
| Stack and versions | [TECHNOLOGIES.md](TECHNOLOGIES.md) — synced with `pubspec.yaml` |
| Architectural patterns | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Per-platform notes | [PLATFORMS.md](PLATFORMS.md) |
| Release procedures | [BUILD_DEPLOY.md](BUILD_DEPLOY.md) |
| i18n workflow | [I18N_GUIDE.md](I18N_GUIDE.md) |
| Performance guidance | [PERFORMANCE.md](PERFORMANCE.md) |
| Accessibility | [ACCESSIBILITY.md](ACCESSIBILITY.md) |
| Security | [SECURITY.md](SECURITY.md) |
| Fork rebrand checklist | [FORK_CUSTOMIZATION.md](FORK_CUSTOMIZATION.md) |
| First-time setup | [getting-started/ENVIRONMENT_SETUP.md](getting-started/ENVIRONMENT_SETUP.md) |
| First-time run | [getting-started/RUNNING_THE_APP.md](getting-started/RUNNING_THE_APP.md) |
| Common errors | [getting-started/TROUBLESHOOTING.md](getting-started/TROUBLESHOOTING.md) |
| AI agent setup / handoff | [AI_AGENT_ONBOARDING.md](AI_AGENT_ONBOARDING.md), [AI_AGENT_COLLAB.md](AI_AGENT_COLLAB.md) |
| Master AI rules + index | [AGENTS.md](../AGENTS.md) |
| Skills + agents catalog | [.claude/README.md](../.claude/README.md) |
| Human introduction | [README.md](../README.md) |

## `AGENTS.md` vs `docs/`

```
AGENTS.md       — non-negotiable rules + summaries + index. Aim ≤ 500 lines.
docs/<TOPIC>.md — full rationale, examples, edge cases. Typical 100-300 lines.
```

**Rule of thumb:** AGENTS.md states the rule and gives one example. `docs/` explains why the rule exists and shows three examples.

If you find AGENTS.md growing past ~500 lines, push detail into a new or existing `docs/` file.

## Style conventions

### File layout

Every Markdown file in this repo:

1. **H1 title** at the top (one per file)
2. **One-paragraph scope statement** before the first H2 — what the doc is, who it's for
3. **H2 for major sections**, **H3 for subsections**, rarely H4

### Voice

- Decisive — use "MUST", "DO", "DON'T". Avoid "consider" and "might"
- Concrete — exact paths, runnable commands, real identifiers (`hello_world_flutter`, `com.xergioalex.hello_world_flutter`)
- Short paragraphs, scannable
- AI-first audience but readable to humans

### Formatting

- **Tables** for structured data (decision matrices, command lists, file inventories)
- **Fenced code blocks** with language tag: ` ```dart `, ` ```bash `, ` ```yaml `
- **Cross-link** with relative paths: `[STANDARDS.md](STANDARDS.md)` from inside `docs/`, `[../AGENTS.md](../AGENTS.md)` from `docs/`
- **No emojis**

### Code examples

- **Authentic** — based on real Flutter patterns and the actual codebase
- **Complete** — full imports, full class signatures (copy-pastable)
- **Comments only when the WHY is non-obvious** — well-named identifiers self-document the WHAT

### Cross-linking

A broken `[link](path.md)` is a doc bug. When you move or rename a file, grep for inbound references:

```bash
grep -rn 'OLD_FILE\.md' --include='*.md' .
```

Update them in the same commit.

## Updating `AGENTS.md`

`AGENTS.md` is the single source of truth for AI assistants. Edits here are higher-stakes than edits to `docs/`:

- Edit AGENTS.md when a **rule** changes — a new "MUST", a removed "DON'T"
- Don't bloat AGENTS.md with examples or rationale — those live in `docs/`
- Mirror table-of-contents changes — if you add a new file in `docs/`, add a row to AGENTS.md's "Detailed Documentation" table
- Mirror "Skills & Agents" changes — when adding/removing/renaming an entry in `.claude/`, update both [.claude/README.md](../.claude/README.md) and AGENTS.md

`CLAUDE.md` is a **symlink** to `AGENTS.md`. Never edit it directly.

## Updating `README.md`

`README.md` is for humans landing in the repo for the first time. Keep it:

- Short — under 100 lines
- Welcoming — Quick start + getting-started links
- Free of internal jargon — link out to `AGENTS.md` for the AI-first content

## Updating `.claude/`

When adding a skill or agent:

1. Create the file under `.claude/skills/<name>.md` or `.claude/agents/<name>.md` with the YAML frontmatter:
   ```
   ---
   name: <kebab-case-name>
   description: <one-line description>
   ---
   ```
2. Add a row to [.claude/README.md](../.claude/README.md)'s skills or agents table
3. Add a bullet to AGENTS.md's "Skills & Agents (Claude Code)" section
4. Commit with `feat: add <name> skill` or `feat: add <name> agent`

## Conventions for new docs

If you decide a new top-level topic deserves its own file in `docs/`:

1. **Pick a name** in `SCREAMING_SNAKE_CASE.md`
2. **Add it to** AGENTS.md's "Detailed Documentation" table
3. **Link from related docs** — at minimum from any doc that previously inlined the content
4. **Update README.md's "Documentation" table** if the topic is human-facing

For sub-topics that branch from a single parent, prefer subdirectories (e.g., `docs/getting-started/`) over flat names like `GETTING_STARTED_SETUP.md`.

## Verifying

Before merging a PR that touches docs:

- [ ] Every new internal link resolves (`grep -E '\(\.\./|\(\.\/' docs/ | manual scan`)
- [ ] No file inflated past its intended scope — long files are fine if focused
- [ ] No content duplicated between AGENTS.md and a `docs/` file (cross-link instead)
- [ ] Identifiers and paths match the actual code (`hello_world_flutter`, etc.)
- [ ] All English, no emojis, no AI assistant attribution lines

## See also

- [AGENTS.md](../AGENTS.md) — the master AI reference
- [.claude/agents/doc-writer.md](../.claude/agents/doc-writer.md) — the persona for doc work
- [AI_AGENT_COLLAB.md](AI_AGENT_COLLAB.md) — coordinating doc updates across agents
