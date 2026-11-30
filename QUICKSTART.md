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

Open your existing research directory instead if you already have one. Reuse an existing AgAIRS checkout rather than cloning it again. Replace the checkout path in the launch command if it differs.

## 2. Start your agent in the research project

With the agent already installed, run the corresponding command from the research project root:

```sh
# Choose ONE:
claude "Follow the AgAIRS setup instructions in $HOME/tools/AgAIRS/SETUP.md for this project."
codex "Follow the AgAIRS setup instructions in $HOME/tools/AgAIRS/SETUP.md for this project."
qwen -i "Follow the AgAIRS setup instructions in $HOME/tools/AgAIRS/SETUP.md for this project."
```

The same commands work in PowerShell. The shell expands `$HOME` before sending the instruction to the agent; replace the path if your checkout is elsewhere. Qwen Code must already have a suitable provider configured. These are ordinary interactive sessions, not unattended jobs. No permission-bypass flags are used.

Official CLI references (checked 2026-11-30): [Claude Code](https://code.claude.com/docs/en/cli-reference), [Codex](https://developers.openai.com/codex/cli/reference), [Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/settings/). The launch syntax is documented; no end-to-end AgAIRS session has been executed.

## 3. Configure once

The agent reads the canonical setup and instructions, inspects the environment, proposes a suitable profile and selected skills, and asks for approval before creating project-local links, instruction files or templates. It preserves existing project files. The setup report identifies the canonical checkout path/revision, registered skills, hardware, limitations and changes. No training runs during setup.

### Without a CLI

In an IDE, cloud session or generic file-capable agent, open the research project and send a short request instead:

> Follow the AgAIRS setup instructions in /actual/path/to/AgAIRS/SETUP.md for this project.

Use an actual path accessible to the agent. See [Codex Cloud](integrations/codex.md#codex-cloud) and the [generic fallback](integrations/README.md#generic-fallback-any-agent). Optionally specify your research goal or authorized data paths. Hosted agents cannot automatically read local files or GPUs.

### Optional bootstrap skill

For a persistent native entry point, ask the agent during setup to register [agairs-bootstrap](curation/skills/agairs-bootstrap/SKILL.md) alongside the selected skills, or register that single complete folder using the manual registration method in your [agent guide](integrations/README.md). Keep the canonical checkout accessible. Invoke `$agairs-bootstrap` in Codex or `/agairs-bootstrap` in Claude Code or Qwen Code when registered. It discovers the checkout, follows SETUP.md and routes relevant research requests; it does not itself grant permissions or run code. Native invocation and installation have not been runtime-tested with AgAIRS. An optional [bootstrap-only declarative package](integrations/packaging.md) is available for supported plugin hosts; it still requires the canonical checkout.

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

Launch your agent normally from the initialized research project. Project-local instructions lead it to AgAIRS and `STATE.md`. If they are not discovered, ask it to read those files explicitly. No setup prompt needs to be repeated.

Reuse validated profiles, shared modules and visualizations. If the checkout moved, update the project pointer and re-register affected skills. Review updates before changing the pinned revision.

## 6. Troubleshooting

- **Skill missing:** confirm `<project>/.agents/skills/<name>/SKILL.md` or `<project>/.claude/skills/<name>/SKILL.md` or `<project>/.qwen/skills/<name>/SKILL.md` is readable; restart the agent if needed.
- **Sandbox blocks the checkout:** use an approved directory or a complete, pinned documentation snapshot inside the workspace; never bypass permissions.
- **References missing:** use the canonical checkout and its original directory structure, not just a copied `SKILL.md`.
- **No GPU / data:** plan or author notebooks only, and report what cannot run. Hosted agents cannot automatically see local files or GPUs.
- **No terminal:** use the Markdown fallback and perform setup manually.

See [CHEATSHEET.md](CHEATSHEET.md) and [SETUP.md](SETUP.md).
