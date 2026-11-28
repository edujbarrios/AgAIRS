# Declarative agent packaging — assessment

**Decision (2026-11-28): AgAIRS ships no plugin or extension manifests.** Skills are registered selectively per project instead. This page records the evidence and the conditions under which the decision could change.

## Claude Code plugins (official documentation checked 2026-11-28)

- A plugin is a directory with a manifest at `.claude-plugin/plugin.json`; components include `skills/<name>/SKILL.md`, agents, hooks and MCP servers.
- A marketplace is a repository with `.claude-plugin/marketplace.json` requiring `name`, `owner` and a `plugins` array whose entries need `name` and `source`; users add it with `claude plugin marketplace add <owner>/<repo>`.
- **Context cost:** for an enabled plugin, the name and description of every model-invocable skill are in context on every turn, even when unused.

Assessment: a single plugin containing all 60 skills would put 60 descriptions into every session, contradicting the [context policy](../docs/context-policy.md). It would also add a second copy of each skill to maintain. The only defensible form would be **per-profile plugins** (e.g. 5–8 skills each), whose `source` points at the existing skill folders; that requires verifying whether a plugin may reference skill folders outside its own directory, which has not been done.

Sources: [Plugins overview](https://code.claude.com/docs/en/plugins), [Create a marketplace](https://code.claude.com/docs/en/plugins/create-marketplace).

## Qwen Code extensions

Official skill documentation states that extensions can provide skills in their `skills/` directory and that the extension's `qwen-extension.json` may contain a `skills` field. The full manifest format was not reviewed. Not implemented. Qwen Code's `skills.directories` setting already allows pointing at a curated subset without packaging (see [qwen-code.md](qwen-code.md)).

## Codex

Codex discovers skills from `.agents/skills/` (see [codex.md](codex.md)). Packaging conventions were not re-verified in this review (the documentation URL now redirects). Not implemented.

## Conditions for revisiting

1. Packaging can include a profile-sized subset without duplicating skill files.
2. The format is verified against current official documentation.
3. It contains no executable components (no hooks, scripts or servers).
4. The generic Markdown fallback remains documented as equivalent.
