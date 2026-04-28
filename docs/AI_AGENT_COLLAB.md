# AI Agent Collaboration

How multiple AI coding assistants share this repo without stepping on each other. Different developers may use different AIs (Claude Code, Cursor, OpenAI Codex, Google Gemini, GitHub Copilot) — the conventions below let them coexist.

## The shared substrate

Every AI assistant on this repo reads from the same source of truth:

- [AGENTS.md](../AGENTS.md) — non-negotiable rules + index
- [README.md](../README.md) — human-facing intro
- All files under [`docs/`](.)
- [`.claude/`](../.claude) — skills (procedural) and agents (personas)

`CLAUDE.md` at the repo root is a **symlink** to `AGENTS.md`. AIs that look for `CLAUDE.md` (Claude Code, some Cursor setups) and AIs that look for `AGENTS.md` (Codex, Gemini) all read the same content.

## Per-host conventions

| Host | Where it looks for repo rules | How users invoke skills |
|---|---|---|
| Claude Code | `CLAUDE.md` (symlink) → `AGENTS.md` | `/<skill>` (native slash command) |
| Cursor AI | `AGENTS.md`, project rules | `#<skill>` or plain text |
| OpenAI Codex | `AGENTS.md` | `#<skill>` or plain text |
| Google Gemini | `AGENTS.md` | `#<skill>` or plain text |
| GitHub Copilot | `.github/copilot-instructions.md` (if present), `AGENTS.md` | (no slash-command system; quote the skill name) |

**Why `#` and not `/` on non-Claude hosts?** Most non-Claude CLIs intercept `/` for their own system commands. Using `#<skill>` (or just typing the skill name in plain text) avoids the conflict.

## Single source of truth, one master file

Whenever a rule, identifier, or convention can be expressed in **one** file, it lives there. Other files link to it instead of restating.

When you must update a rule:

- Edit `AGENTS.md` for non-negotiable rules
- Edit the relevant `docs/<TOPIC>.md` for rationale + examples
- Edit `.claude/<skill or agent>.md` only when the procedure / persona itself changes

Don't update three files with the same edit. Pick the source of truth and link from the others.

## Handoff between agents (same task)

When one agent hands off work to another (mid-PR, switched IDE, second pair of eyes):

1. **Stage your work-in-progress** so it's visible: `git add -A && git status` should clearly show what's done and what's pending
2. **Leave a short note** in the PR description, commit message, or `tmp/` scratch file describing:
   - What's done
   - What's pending
   - Any non-obvious decisions made
3. **Never leave half-applied formatting / lint changes** mixed with feature changes — it's confusing for the next agent

## Multi-agent on the same PR

If two agents are reviewing or co-editing the same PR:

- The **proposing agent** writes the change.
- The **reviewing agent** reviews against AGENTS.md + the relevant `docs/`. The matching specialized agent in `.claude/agents/` describes the review surface (what to check, what to push back on).
- Conflicts are resolved by **AGENTS.md > `docs/` > in-code patterns**. If the existing code violates AGENTS.md, the new change should bring it in line, not preserve the violation.

## Multi-agent on different parts of the codebase

When agents work in parallel on different features, prevent merge conflicts:

- **Feature folders are isolation boundaries.** `lib/features/<x>/` should be self-contained — touching `lib/features/<y>/` from a `<x>` PR is a code smell
- **Cross-cutting changes** (e.g., a new design token, a new linter rule) are sequenced — one agent at a time
- **`pubspec.yaml`** is a hot file. Two agents shouldn't bump dependencies in parallel; one merges, the other rebases

## When agents disagree

The hierarchy:

1. **AGENTS.md** wins — it's the constitution
2. **`docs/`** wins over agent inference
3. **The persona's `.claude/agents/<x>.md`** wins for specialty decisions in its scope (e.g., `flutter-architect` decides where code lives; `widget-designer` decides how a widget is composed)
4. **Existing code patterns** are weakest — they may be legacy and need updating

If an agent encounters a contradiction between two of these, they should **flag it** rather than picking arbitrarily — usually the docs are stale and need fixing.

## Documentation updates are part of changes

If an agent introduces a new pattern (state-management library, navigation library, dependency injection container), the same PR must include:

- An update to [ARCHITECTURE.md](ARCHITECTURE.md) recording the pattern
- An update to [AGENTS.md](../AGENTS.md) if the pattern alters a "DO/DON'T" rule
- Updates to relevant skills in `.claude/skills/` if the procedure changes

The [`doc-writer`](../.claude/agents/doc-writer.md) persona owns this. Trigger them when reviewing.

## Hooks for non-Claude hosts

Other AI assistants don't natively understand the `.claude/` folder. To make skills discoverable:

- The skill files in `.claude/skills/<name>.md` are plain Markdown — any AI can read them
- A user on Cursor / Codex can prompt: "run the add-screen skill — read `.claude/skills/add-screen.md` and follow it exactly"
- The catalog in [.claude/README.md](../.claude/README.md) lists every available skill so the user can discover them without a slash-command UI

For GitHub Copilot, consider mirroring the most-used skill names into `.github/copilot-instructions.md` if the team adopts Copilot heavily.

## The `tmp/` scratch space

`tmp/` is git-ignored and shared across all agents. Use it for:

- One-off prompts and outputs
- Mid-task scratch files (an agent may leave one for the next agent)
- Throw-away `.dart` snippets or analysis logs

Don't leave anything important in `tmp/` — by convention it can be wiped at any time.

## See also

- [AI_AGENT_ONBOARDING.md](AI_AGENT_ONBOARDING.md) — the first-run flow for any AI agent
- [DOCUMENTATION_GUIDE.md](DOCUMENTATION_GUIDE.md) — when to update docs
- [AGENTS.md](../AGENTS.md) — master rules
- [.claude/README.md](../.claude/README.md) — skills + agents catalog
