# CLAUDE.md — Claude Code notes for AgAIRS

@AGENTS.md

The line above imports [AGENTS.md](AGENTS.md), which is the canonical instruction set. This file only adds Claude Code specifics.

- **Skills.** Claude Code discovers Agent Skills placed in a project's `.claude/skills/<name>/SKILL.md` (and user-level `~/.claude/skills/`). During setup, register only selected complete skill folders from `curation/skills/` in the *research project's* `.claude/skills/`. Use readable links if supported, or copies with canonical checkout references. Do not link the whole library. Invoke a registered skill as `/dataset-discovery` or let Claude select it by description. See the [Claude Code guide](integrations/claude-code.md).
- **Project memory.** In the research project, keep `CLAUDE.md` short: a pointer to the project's `AGENTS.md`/`STATE.md` and to this repository's `AGENTS.md`. Shared state belongs in `STATE.md`, not in private memory, so other agents can read it.
- **Subagents.** Role files in [agents/](agents/) are plain Markdown. They may be adapted into Claude Code subagents in the research project, but AgAIRS never requires subagents; a single session can adopt any role.
- **Permissions.** Respect the session's permission mode. Training runs, downloads, installs and network access still require the user's authorization under the constitution, even if the harness would allow them.
- **Plugin packaging.** AgAIRS deliberately ships no Claude Code plugin manifest: an enabled plugin keeps every skill description in context on every turn. See [integrations/packaging.md](integrations/packaging.md).
- **Profiles and modes.** Ask for them in plain language ("Use the llm-research profile in plan mode"); see [profiles/](profiles/README.md) and [modes/](modes/README.md).

Verify these conventions against current Claude Code documentation if behavior differs; record discrepancies in [integrations/README.md](integrations/README.md).
