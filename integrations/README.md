# Agent integrations

AgAIRS works with any agent that can read Markdown files. `AGENTS.md` is the single source of truth; native conventions below are conveniences.

**Status legend:** `reported` = convention described in the agent's or a third party's public documentation as of 2026-11-28, not tested with AgAIRS · `generic` = use the Markdown fallback · `pending` = not yet verified. No integration has been tested end-to-end.

| Agent | Instruction file | Skills location (in the research project) | Status |
|---|---|---|---|
| OpenAI Codex | `AGENTS.md` | `.agents/skills/<name>/` (reported in third-party documentation) | reported |
| Claude Code | `CLAUDE.md` (can import `@AGENTS.md`) | `.claude/skills/<name>/` | reported |
| Gemini CLI | `GEMINI.md` (context file name configurable) | native skills/extensions: pending | pending |
| Cursor | project rules; `AGENTS.md` | point a rule at selected `SKILL.md` paths | pending |
| GitHub Copilot | repository custom instructions; `AGENTS.md` | `.github/skills/` reported by a community list | pending |
| OpenCode | `AGENTS.md` | pending | pending |
| Aider | conventions file passed to the session (e.g. `--read`) | generic | generic |
| Continue | rules/config files | generic | generic |
| Local / custom agents | include `AGENTS.md` in the system or first prompt | read `catalog/skills.tsv`, then selected `SKILL.md` | generic |

## Generic fallback (any agent)

1. Give the agent `AGENTS.md` (paste, attach or point to it).
2. Ask it to read `catalog/skills.tsv` and choose relevant skills.
3. Have it read only the chosen `SKILL.md` files from `curation/skills/`.
4. Keep shared state in the research project's `STATE.md`.

## Principles

- No proprietary agent APIs are required; no paid service is required.
- Link skills selectively; never all at once.
- Keep research state in `STATE.md`, not only in an agent's private memory.
- Before claiming a native integration works, verify against the agent's current documentation and record the result here with a date.

## Lispyn

See [lispyn.md](lispyn.md).
