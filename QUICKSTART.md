# Quickstart

Start with the [README quick start](README.md#quick-start-use-agairs-with-your-agent). Agents should first follow the [agent entry point](README.md#for-ai-agents), then use this guide for practical onboarding details.

## 1. Prepare two separate locations

Clone AgAIRS to a stable, readable location such as `~/tools/AgAIRS`. Open your existing research directory (or create one). The AgAIRS checkout contains instructions; the research project contains generated code, notebooks, configs and results. Your datasets can remain anywhere you authorize.

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force "$HOME/tools" | Out-Null
git clone https://github.com/edujbarrios/AgAIRS.git "$HOME/tools/AgAIRS"
New-Item -ItemType Directory -Force "$HOME/research/my-experiment" | Out-Null
Set-Location "$HOME/research/my-experiment"
```

Open your existing research directory instead if you already have one. Reuse an existing AgAIRS checkout rather than cloning it again. Replace the example checkout path in the setup prompt with the actual readable Windows path.

## 2. Start your agent in the research project

- **Codex CLI / IDE:** [Codex guide](integrations/codex.md). Launch `codex` from the project root or open it in your IDE.
- **Claude Code:** [Claude Code guide](integrations/claude-code.md). Launch `claude` from the project root.
- **Qwen Code / local Qwen:** [Qwen guide](integrations/qwen-code.md). Run `qwen` with an existing configured compatible local provider; a local CLI alone does not guarantee local inference.
- **Hosted agent:** the AgAIRS files must be accessible in its own environment, not just on your computer. See [Codex Cloud](integrations/codex.md#codex-cloud).
- **Any other agent:** [generic Markdown fallback](integrations/README.md#generic-fallback-any-agent).

## 3. Configure once

Paste this into the agent, adjusting the paths:

> Read `AGENTS.md` and `SETUP.md` in `~/tools/AgAIRS`. Configure AgAIRS for my current research project. Select a suitable profile and only the relevant skills. Preserve existing files and ask before changes or execution. Report the setup and stop.

Optionally add your task and explicit boundaries, e.g. `My dataset is in /data/projects/xray (read-only). Do not use the network, install packages or run training.`

The agent inspects the environment, proposes project-local skill registration and initializes persistent project state with approval. Preserve existing instructions. The setup report should identify the canonical AgAIRS path and revision, registered skills, hardware, limitations and files created. Restart the session if native skills are not discovered.

## 4. Use skills

Ask in natural language, or explicitly select an installed skill: `$dataset-discovery` in Codex CLI/IDE (or `/skills`), `/dataset-discovery` in Claude Code or Qwen Code when registered. For other agents, name the skill and ask it to read its canonical `SKILL.md`.

Choose a starting skill set and an approach in plain language — "Use the computer-vision profile in plan mode." — see [profiles/](profiles/README.md) and [modes/](modes/README.md). With a small local model, add "Use minimal context" ([context policy](docs/context-policy.md)). Copyable walkthroughs: [examples/](examples/README.md).

```text
What is in /data/projects/xray? Give me a data card.
Propose a baseline and two candidate architectures.
Check whether a validated training profile already matches this GPU.
If not, propose up to 20 minutes of profiling for approval.
Prepare a clean Jupyter notebook with reusable plotting utilities.
```

For training or other resource-consuming work, provide explicit scope and a budget. Ask for actual metrics and training curves, not illustrative outputs. Add focus skills on demand via [catalog/skills.tsv](catalog/skills.tsv).

## 5. Resume later

> Read the project AGENTS.md and STATE.md, then continue using AgAIRS.

Reuse validated profiles, shared modules and visualizations. If the checkout moved, update the project pointer and re-register affected skills. Review updates before changing the pinned revision.

## 6. Troubleshooting

- **Skill missing:** confirm `<project>/.agents/skills/<name>/SKILL.md` or `<project>/.claude/skills/<name>/SKILL.md` or `<project>/.qwen/skills/<name>/SKILL.md` is readable; restart the agent if needed.
- **Sandbox blocks the checkout:** use an approved directory or a complete, pinned documentation snapshot inside the workspace; never bypass permissions.
- **References missing:** use the canonical checkout and its original directory structure, not just a copied `SKILL.md`.
- **No GPU / data:** plan or author notebooks only, and report what cannot run. Hosted agents cannot automatically see local files or GPUs.
- **No terminal:** use the Markdown fallback and perform setup manually.

See [CHEATSHEET.md](CHEATSHEET.md) and [SETUP.md](SETUP.md).
