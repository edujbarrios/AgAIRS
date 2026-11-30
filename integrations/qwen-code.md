# Use AgAIRS with Qwen Code or a local Qwen model

Qwen Code is an agent **harness**; Qwen models provide **inference**. They are configured separately. A local `qwen` CLI may still send prompts to a remote provider, and a local model may lack reliable tool use. Decide and record all five layers ([harness, model, provider, environment, hardware](README.md#five-things-that-are-not-the-same)) before research starts.

## Set up

1. Clone AgAIRS separately from your project ([README](../README.md)).
2. Use an existing Qwen Code installation and configured provider. Confirm that requests stay within the approved environment using the official [configuration documentation](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/settings/).
3. From the research project root, run `qwen -i "Follow the AgAIRS setup instructions in $HOME/tools/AgAIRS/SETUP.md for this project."`. The `-i` flag starts an interactive session with an initial instruction (checked 2026-11-30). Approve the proposed project-local configuration; record canonical AgAIRS path/revision, provider, model, tool permissions, context window and hardware in `STATE.md`. Current Qwen Code reads `AGENTS.md`; if your installed version requires another context filename, use a project-local pointer as documented in [SETUP.md](../SETUP.md) and [Qwen memory documentation](https://qwenlm.github.io/qwen-code-docs/en/users/features/memory/).
4. With approval, register selected complete skill folders in `.qwen/skills/<name>/SKILL.md`. Preserve existing skills and instructions; keep the canonical AgAIRS checkout for cross-references.
5. Ask in natural language or type `/<skill-name>` (for example `/dataset-discovery`); `/skills` opens a panel to browse and toggle skills.

## Skill discovery facts (from official documentation, checked 2026-11-28)

- Project skills live in `.qwen/skills/`; Qwen Code also reads `.agents/skills/`, and `.qwen/skills/` wins on a name conflict. Personal skills live in `~/.qwen/skills/` (also `~/.agents/skills/`).
- Additional directories can be listed in the `skills.directories` setting; each skill must sit directly at `<directory>/<skill-name>/SKILL.md`. This is a way to expose a curated subset without copying it into each project.
- Collision order: project, then personal, then extension, then bundled.
- `name` and `description` are required. Qwen Code reads `allowedTools`; a field named `allowed-tools` (used by other agents) is ignored. AgAIRS skills set neither.
- Because a skills directory shared between Codex and Qwen Code (`.agents/skills/`) is read by both, one registration can serve both harnesses.

Source: [Qwen Code — Agent Skills](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/).

## Working with local models

Local models vary in context length and tool-call reliability. Use the [context policy](../docs/context-policy.md):

- Start with the **minimal** context level; name skills explicitly instead of relying on automatic selection.
- Prefer one research stage per session and write stage summaries to `STATE.md`.
- If tool calls are unreliable, use [plan mode](../modes/plan.md): the model proposes commands; you or another agent run them.
- Require every number to cite an artifact path.

Example prompt:

```text
Use minimal context and plan mode. Read the canonical AgAIRS
dataset-discovery and dataset-profiling skills. Inspect /data/images
read-only. Do not upload data or use a remote provider. Report sampled
versus complete analysis.
```

## Sharing the GPU with training

If the local model runs on the same GPU as your experiments, follow [profiles/training/local-agent-shared-gpu.md](../profiles/training/local-agent-shared-gpu.md). Do not stop the model server or move workloads without permission.

## Privacy

Local inference does not by itself prevent network calls by tools. Inspect provider and tool permissions. No new models, packages or servers are required by AgAIRS.

## Other local harnesses

Any harness that can read files can use the [generic fallback](README.md#generic-fallback-any-agent): load `AGENTS.md` first, then explicitly read the selected `SKILL.md` files from the canonical checkout.

## Verification

Conventions checked against [Qwen Code Agent Skills](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/), [configuration](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/settings/) and the [Qwen Code repository](https://github.com/QwenLM/qwen-code) on 2026-11-28. No end-to-end AgAIRS runtime test has been performed.
