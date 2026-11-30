# Context policy

AgAIRS has 75 skills. No agent should load them all. This policy tells agents — including small local models with limited context windows — how much to load, in what order, and what is never dropped.

## Never dropped (every level)

- The constitution principles on fabrication, authorization and data (in short form: [AGENTS.md §3](../AGENTS.md) and [curation/rules/](../curation/rules/)).
- The user's recorded permissions and budget.
- The project's `STATE.md` sections relevant to the task.

A context level changes how much *expertise* is loaded. It never relaxes safety, scientific integrity or authorization requirements.

## Levels

| Level | Load | Suitable for |
|---|---|---|
| **Minimal** | always-on rules; relevant `STATE.md` sections; the 1–2 most relevant skills; task instructions | small tasks; local models with small context; dataset inspection; simple notebook edits; single technical questions |
| **Standard** | minimal + selected skills (typically 3–6); the active [profile](../profiles/README.md) and [mode](../modes/README.md); the protocol and template the step needs | ordinary experiments |
| **Deep** | standard + [METHODOLOGY.md](../METHODOLOGY.md); `DECISIONS.md` and experiment history; specialist skills; skill `references/`; evaluation methodology; literature notes | architecture discovery, extended experimentation, reviews of complex projects |

Record the level in `STATE.md` (*Context loading level*). The user can request a level ("use minimal context"); otherwise choose the smallest level that covers the step.

## Loading order (progressive disclosure)

1. `AGENTS.md` (or the project's pointer to it).
2. Project `STATE.md` — resume from it instead of re-reading prior work.
3. Skill **metadata** only: [catalog/skills.tsv](../catalog/skills.tsv) or the profile's skill list in [profiles/index.yaml](../profiles/index.yaml).
4. The full `SKILL.md` of a skill only when the current step needs it.
5. A skill's `references/`, a protocol or a template only when the skill or step calls for that depth.

For long projects, read only relevant entries in the optional [research memory index](research-memory.md). Reopen authoritative evidence before decisions, and reload the current skill if its revision or scope changes.

## Practices

- **Smallest useful set.** Prefer one specific skill over a broad one plus a specialist that says the same thing.
- **No redundant activation.** If a skill is already loaded and summarized in state, do not reload it for the next step.
- **References over expansion.** Open a reference file for depth rather than loading more skills.
- **Summarize finished stages.** At the end of a stage, write a short summary (decisions, artifacts, open questions) to `STATE.md` and drop the stage's detail from working context.
- **Preserve critical facts in state**, not only in conversation: profile names, budgets, split IDs, run IDs, validated profiles.
- **Resume, don't replay.** A new session reads state and the latest journal entries, not the whole history.
- **Recognize limits.** If the task needs more context than is available, say so and propose a narrower scope.

## Fallbacks for smaller local models

Local models differ greatly in context length and in tool-use reliability. These fallbacks keep work safe and useful:

| Symptom | Fallback |
|---|---|
| Context window too small for a full `SKILL.md` | Read only its *Method* and *Validation* sections; keep the always-on rules |
| Unreliable tool calls (malformed commands, wrong paths) | Switch to [plan mode](../modes/plan.md): the model proposes commands, the user or a more capable agent runs them |
| Loses track across long tasks | One research stage per session; write a stage summary to `STATE.md` before ending |
| Confuses skills | Name the skill explicitly ("Read `<AgAIRS>/curation/skills/dataset-profiling/SKILL.md`") instead of relying on automatic selection |
| No filesystem or execution tools | Advisory only: the model can explain and plan but cannot inspect data or run experiments; say so plainly |
| Hallucinated numbers risk | Require every number to cite an artifact path; otherwise label it ESTIMATED or omit it |

The harness (e.g. Qwen Code), the model, the inference provider, the execution environment and the research hardware are separate things. A capable harness with a weak model, or a local CLI with remote inference, behaves differently — see [integrations/README.md](../integrations/README.md).
