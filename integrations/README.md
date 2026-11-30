# Agent integrations

AgAIRS is not tied to any commercial agent. It works with **Claude Code**, **Codex**, **Qwen Code** connected to a local or hosted inference provider, and any other agent that can read Markdown files and use tools. `AGENTS.md` is the single source of truth; native conventions below are conveniences, and every agent keeps the [generic Markdown fallback](#generic-fallback-any-agent).

## Five things that are not the same

| Layer | Examples | Why it matters |
|---|---|---|
| Agent harness | Claude Code, Codex CLI/IDE/Cloud, Qwen Code, OpenCode, Aider | Decides how skills are discovered, which tools exist and how permissions work |
| Language model | a hosted frontier model, a local Qwen model | Decides reasoning quality, context length and tool-call reliability |
| Inference provider | hosted API, Ollama, vLLM, another local server | Decides where prompts (and any data inside them) are sent |
| Execution environment | your workstation, a remote sandbox, a cloud task | Decides which files, datasets and GPUs are reachable |
| Research hardware | the GPU/CPU that runs experiments | May be shared with a local inference server |

A locally running CLI does not guarantee local inference. A model without filesystem or execution tools can plan and explain but cannot inspect data or run experiments. Record all five layers in the project's `STATE.md`.

**Status legend:** `docs-checked` = official documentation checked (date in the guide); `reported` = convention reported but not confirmed from official documentation; `generic` = Markdown fallback; `pending` = not verified. **No integration has been runtime-tested end-to-end with AgAIRS.**

| Agent | Guide | Instruction file | Project skill location | Invoke | Status |
|---|---|---|---|---|---|
| Claude Code | [claude-code.md](claude-code.md) | `CLAUDE.md` (can import `@AGENTS.md`) | `.claude/skills/<name>/` | `/dataset-discovery` or by description | docs-checked |
| Codex CLI / IDE | [codex.md](codex.md) | `AGENTS.md` | `.agents/skills/<name>/` | `$dataset-discovery`, `/skills` | docs-checked (URL now redirects; re-check pending) |
| Codex Cloud | [codex.md#codex-cloud](codex.md#codex-cloud) | `AGENTS.md` in the research repo | as above, inside the hosted environment | by name | docs-checked |
| Qwen Code (local or hosted model) | [qwen-code.md](qwen-code.md) | project instructions; `AGENTS.md` pointer | `.qwen/skills/<name>/` (also reads `.agents/skills/`) | `/dataset-discovery`, `/skills` | docs-checked |
| OpenCode | — | `AGENTS.md` | pending | generic | pending |
| Gemini CLI | [../GEMINI.md](../GEMINI.md) | `GEMINI.md` (context file name configurable) | pending | generic | pending |
| Cursor | — | project rules; `AGENTS.md` | point a rule at selected `SKILL.md` paths | generic | pending |
| GitHub Copilot | — | repository custom instructions; `AGENTS.md` | `.github/skills/` reported by a community list | generic | reported |
| Aider | — | conventions file passed to the session (e.g. `--read`) | — | generic | generic |
| Continue | — | rules/config files | — | generic | generic |
| Local / custom agents | [qwen-code.md](qwen-code.md#other-local-harnesses) | `AGENTS.md` in the system or first prompt | — | read `SKILL.md` explicitly | generic |

## Common tasks (all agents)

| Task | How |
|---|---|
| Configure AgAIRS | Run the agent's [one-command setup](../README.md#2-start-your-agent-in-the-research-project), or use the [fallback](../QUICKSTART.md#without-a-cli); the agent follows [SETUP.md](../SETUP.md) |
| Register selected skills | Link or copy complete skill folders into the agent's project skill location (see guide); never the whole library |
| Invoke one skill | Native command if registered; otherwise "Read `<AgAIRS>/curation/skills/<name>/SKILL.md` and follow it" |
| Select a research profile | "Use the `<profile>` research profile" — see [profiles/](../profiles/README.md) |
| Switch research mode | "Switch to review mode" — see [modes/](../modes/README.md); new authorization is confirmed explicitly |
| Choose a context level | "Use minimal context" — see [context policy](../docs/context-policy.md) |
| Continue existing research | "Read `STATE.md` and continue" — works across agents because state is plain Markdown |
| Update AgAIRS | `git -C <AgAIRS> pull`; then record the new revision in `STATE.md`. Linked skills update automatically; **copied** skills must be refreshed deliberately after reviewing the diff |
| Resolve a missing skill reference | Resolve relative links from the canonical `<AgAIRS>/curation/skills/<name>/SKILL.md`, not from a copied folder; if the checkout is unreachable, report it |
| Preserve existing project instructions | Append a short AgAIRS section to existing `AGENTS.md`/`CLAUDE.md`; never overwrite |
| Handle conflicting skill names | Keep the user's skill; invoke the AgAIRS file by explicit path; optionally register the AgAIRS copy under a prefixed folder name only if the agent allows `name` ≠ folder (most do not — prefer explicit paths) |
| Restricted environments (no network, no symlinks, read-only home) | Use an approved documentation snapshot inside the project, folder copies instead of links, or the generic fallback; never bypass sandbox permissions |

## Generic fallback (any agent)

1. Give the agent `AGENTS.md` (paste, attach or point to it).
2. Ask it to read `catalog/skills.tsv` (or a profile in `profiles/`) and choose relevant skills.
3. Have it read only the chosen `SKILL.md` files from `curation/skills/`.
4. Keep shared state in the research project's `STATE.md`. Record the actual canonical AgAIRS path and revision. Resolve skill links against the canonical directory tree, not an isolated copied skill.
5. When a skill is not registered natively, ask explicitly: `Read <AgAIRS>/curation/skills/dataset-discovery/SKILL.md and follow it for this authorized dataset.`

## Principles

- No proprietary agent APIs are required; no paid service is required.
- Register skills selectively; never all at once.
- Keep research state in `STATE.md`, not only in an agent's private memory.
- Before claiming a native integration works, verify against the agent's current documentation and record the result here with a date. Documentation checks are not runtime tests.

## Packaging and Lispyn

- Optional bootstrap-only declarative packaging (plugins, extensions; untested): [packaging.md](packaging.md).
- Optional macro library: [lispyn.md](lispyn.md).
