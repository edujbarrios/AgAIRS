# AgAIRS — Agentic AI Research Stack

**Turn your AI coding agent into an AI research partner.**

AgAIRS is an open-source, local-first collection of Agent Skills and research protocols for machine learning and deep learning. Use it with **Claude Code, Codex, Qwen Code (including local Qwen models)** or any agent that can read Markdown and use tools.

Analyze your own datasets, design CNNs and novel architectures, train or fine-tune LLMs and VLMs, optimize PyTorch, and produce reproducible Jupyter experiments with reusable code and real training curves.

AgAIRS provides the knowledge; your agent writes and runs the research code in your project. No AgAIRS package, runtime, API key or mandatory paid service.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-75-blueviolet)](catalog/skills.tsv)
[![Research profiles](https://img.shields.io/badge/Research%20profiles-14-0f766e)](profiles/README.md)

[Quick start](#quick-start-use-agairs-with-your-agent) · [Skills](#skill-discovery) · [Examples](#example-prompts) · [Agent guides](integrations/README.md) · [Citation](#citation)

> [!CAUTION]
> **Use with professional judgment.** AgAIRS is designed for researchers and practitioners with relevant technical knowledge who want to improve their workflows logically and efficiently. It is not a substitute for scientific understanding or a license for unguided automation. Define clear objectives, guide the agent, review its decisions and generated code, and validate results before relying on them. Without informed oversight, you may not understand what the agent is doing or whether its methods and conclusions are sound.

## For AI agents

Compact discovery index: [llms.txt](llms.txt). Optional entry skill: [agairs-bootstrap](curation/skills/agairs-bootstrap/SKILL.md).

- **Start:** read [AGENTS.md](AGENTS.md) for canonical instructions; for first-time setup, follow [SETUP.md](SETUP.md).
- **Resume:** read the research project's `STATE.md` (not the AgAIRS repository state).
- **Route:** select relevant skills from [catalog/skills.tsv](catalog/skills.tsv) or [profiles/index.yaml](profiles/index.yaml); read only the required `curation/skills/<name>/SKILL.md` files. Follow the [context policy](docs/context-policy.md).
- **Boundaries:** follow [CONSTITUTION.md](CONSTITUTION.md) and the user's permissions. Do not install, train, download, upload or spend resources without authorization. Never fabricate results.

Reading this README does not authorize setup or execution. Keep research artifacts outside the AgAIRS checkout.

## Quick start: use AgAIRS with your agent

### 1. Clone AgAIRS outside your research project

```bash
mkdir -p ~/tools
git clone https://github.com/edujbarrios/AgAIRS.git ~/tools/AgAIRS
cd /path/to/your/research-project
```

Use your actual project path. Reuse an existing checkout if available. [Windows instructions](QUICKSTART.md#windows-powershell).

### 2. Start your agent in the research project

Run **one** of these commands in your project directory. It launches the agent with the setup request already supplied; no prompt to compose or paste into the chat.

**Claude Code**
```sh
claude "Follow the AgAIRS setup instructions in $HOME/tools/AgAIRS/SETUP.md for this project."
```

**Codex CLI**
```sh
codex "Follow the AgAIRS setup instructions in $HOME/tools/AgAIRS/SETUP.md for this project."
```

**Qwen Code** (with your existing local or hosted provider configured)
```sh
qwen -i "Follow the AgAIRS setup instructions in $HOME/tools/AgAIRS/SETUP.md for this project."
```

These commands work in POSIX shells and PowerShell using the default checkout path. If you cloned elsewhere, replace that path. Use an existing agent installation and its normal permission controls.

### 3. Approve setup and start researching

Your agent follows [SETUP.md](SETUP.md), inspects the environment, proposes a profile and selected skills, and asks for approval before project-local configuration writes. Setup never trains models. Restart the session if new skills are not visible.

| Agent | Invoke a registered skill |
|---|---|
| [Claude Code](integrations/claude-code.md) | `/dataset-discovery` |
| [Codex CLI / IDE](integrations/codex.md) | `$dataset-discovery` |
| [Qwen Code](integrations/qwen-code.md) | `/dataset-discovery` |

Configure once per research project. In later sessions, launch the agent normally from the project root; its project instructions point to AgAIRS and its research state. No setup prompt is needed again unless the environment or configuration changes.

For an IDE, [Codex Cloud](integrations/codex.md#codex-cloud) or [other agents](integrations/README.md#generic-fallback-any-agent), use the [fallback](QUICKSTART.md#without-a-cli). The checkout must be readable in that agent's environment. A local CLI alone does not guarantee local inference.

[Full quickstart](QUICKSTART.md).

## What your agent can do with AgAIRS

| Research task | Capability |
|---|---|
| [Dataset intelligence](profiles/dataset-intelligence.md) | Discover, profile, split and annotate authorized local or remote datasets. |
| [Model research](profiles/deep-learning.md) | Design architectures, train from scratch, fine-tune with LoRA/QLoRA or full weight updates, evaluate models. |
| [PyTorch optimization](profiles/pytorch-performance.md) | Profile precision, batch size, VRAM, backends and DataLoaders; reuse compatible validated training settings. |
| [Notebook engineering](profiles/notebook-engineering.md) | Clean Jupyter notebooks, shared functions, optional [Lispyn macros](integrations/lispyn.md), reusable plots. |
| [Experiment analysis](docs/experiment-records.md) | Real metrics, training curves, ablations, checkpoint recovery and reproducible comparisons. |

## Example prompts

```text
Use AgAIRS to analyze /data/images read-only. Report quality,
label balance, leakage risks and whether the analysis was sampled.
```

```text
Use the computer-vision profile in plan mode. Design a custom CNN,
reuse my PyTorch profile and prepare a clean Jupyter notebook with
shared training and plotting utilities. Do not train yet.
```

```text
Use the vlm-research profile. Plan QLoRA fine-tuning of my local VLM
within 4 GPU-hours. Ask before running.
```

[More research examples](examples/README.md) · [Prompt cheatsheet](CHEATSHEET.md)

Use [research recipes](recipes/README.md) for task-specific skill routing, or [research memory](docs/research-memory.md) to continue long experiments across agents.

## Research profiles and modes

[14 profiles](profiles/README.md) select expertise; [5 modes](modes/README.md) define the approach (plan, experiment, optimization, autonomous, review); [context levels](docs/context-policy.md) control how much is loaded (minimal, standard, deep). User permissions always govern execution.

## Skill discovery

Browse [75 skills](curation/skills/) or search [catalog/skills.tsv](catalog/skills.tsv). Use [research protocols](protocols/README.md) and [templates](templates/README.md) only as needed.

## Documentation

[Knowledge guides](knowledge/README.md) · [Agent evaluation protocol](evaluations/README.md) (not run) · [Optional bootstrap plugin](integrations/packaging.md)


[Architecture](ARCHITECTURE.md) · [Methodology](METHODOLOGY.md) · [Notebook standard](docs/notebook-standard.md) · [Visualization standard](docs/visualization-standard.md) · [Training strategies](profiles/training/README.md) · [Security](SECURITY.md) · [Audits](audits/)

Documentation-only; no executable runtime, sandbox or GitHub Actions. Agent conventions are documented, but end-to-end integration and experimental effectiveness remain untested.

## Contributing and license

[Contributions](CONTRIBUTING.md) welcome. [Roadmap](ROADMAP.md) · [Apache License 2.0](LICENSE) · [Third-party attribution](ATTRIBUTION.md). Inspired by [Skills Unified](https://github.com/MoradDev/skills-unified).

## Citation

Created and maintained by [Eduardo J. Barrios (edujbarrios)](https://github.com/edujbarrios). Cite AgAIRS using [CITATION.cff](CITATION.cff); include the version or commit used.

**Your agent. Your data. Your research.** — Research. Experiment. Discover.

[AgAIRS visual identity](assets/banner.svg)
