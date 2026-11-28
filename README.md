# AgAIRS — Agentic AI Research Stack

**Turn your AI coding agent into an AI research partner.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-60-blueviolet)](catalog/skills.tsv)
[![Local-first](https://img.shields.io/badge/Local--first-yes-2e8b57)](SETUP.md)

**Research. Experiment. Discover.**

AgAIRS gives **Claude Code, Codex and local AI agents such as Qwen Code** the skills to take a machine learning idea from **local data to reproducible experiments**: design neural networks, optimize training, fine-tune models, write clean Jupyter notebooks and compare real results.

No new framework to learn. No AgAIRS package to install. Bring your agent, your datasets and your hardware.

[Quick start](#quick-start-use-agairs-with-your-agent) · [Skills](#research-skills) · [Example prompts](#what-you-can-ask) · [Agent guides](integrations/README.md) · [Citation](#citation)

## What you can do

| Capability | What AgAIRS guides your agent to do |
|---|---|
| **Dataset intelligence** | Discover, profile, validate and annotate local or remote data without moving the originals. |
| **Model research** | Design custom CNNs, neural networks, LLMs, VLMs and multimodal architectures; train from scratch or fine-tune with LoRA/QLoRA and other methods. |
| **Hardware-aware training** | Select and profile PyTorch precision, batch sizes, DataLoaders, attention backends and memory settings. Reuse validated profiles across experiments. |
| **Clean Jupyter notebooks** | Share training loops, metrics, plotting functions and optional [Lispyn macros](integrations/lispyn.md) instead of duplicating code. |
| **Experiment analysis** | Generate real training/validation curves, compare runs, diagnose failures and conduct ablations. |
| **Reproducible research** | Preserve seeds, dataset splits, configurations, evidence and research state; run bounded autonomous experiments when authorized. |

## Quick start: use AgAIRS with your agent

### 1. Clone AgAIRS outside your research project

```bash
mkdir -p ~/tools
git clone https://github.com/edujbarrios/AgAIRS.git ~/tools/AgAIRS
cd /path/to/your/research-project
```

Replace the example project path with your own. Using Windows? See the [PowerShell instructions](QUICKSTART.md#windows-powershell).

### 2. Choose your agent

| Agent | Start in your research project | Invoke a registered skill |
|---|---|---|
| [Codex CLI / IDE](integrations/codex.md) | `codex` or open the project in your IDE | `$dataset-discovery` |
| [Claude Code](integrations/claude-code.md) | `claude` | `/dataset-discovery` |
| [Codex Cloud](integrations/codex.md#codex-cloud) | Open the research repo with AgAIRS accessible | Ask for the skill by name |
| [Qwen Code / local Qwen](integrations/qwen-code.md) | Run `qwen` with a configured local model | `/dataset-discovery` or explicit skill path |
| [Other agents](integrations/README.md#generic-fallback-any-agent) | Open the project with file access | Ask to read the relevant `SKILL.md` |

### 3. Paste this setup prompt into the agent

```text
Read ~/tools/AgAIRS/SETUP.md and AGENTS.md from the AgAIRS checkout.
Configure AgAIRS for my current research project.
Inspect my environment, propose relevant skills and preserve existing files.
Ask before installing, using the network, training or writing outside
the project. Report the setup and stop.
```

Use the actual checkout path. Approve the proposed configuration; restart the agent if registered skills are not visible. Setup does not run training.

**That's it.** Ask a research question in natural language or invoke a registered skill directly. Add more skills on demand. Use a local agent for local GPUs and private datasets; hosted agents need their own authorized access. Qwen Code can use a compatible local inference provider; a local CLI alone does not guarantee local inference.

[Detailed setup and troubleshooting](QUICKSTART.md) · [Agent setup protocol](SETUP.md)

## What you can ask

```text
Analyze /data/images in read-only mode. Profile the dataset and
identify quality issues and potential leakage.
```

```text
Design a custom CNN and prepare a Jupyter notebook.
Reuse my PyTorch training profile or propose bounded profiling.
Do not train until I approve the budget.
```

```text
Fine-tune my local VLM with QLoRA. Compare the available configurations
and propose a plan within 4 GPU-hours. Ask before running.
```

```text
Compare my experiments using real logged metrics. Plot training and
validation curves with shared plotting utilities; explain overfitting.
```

## Research skills

60 curated [Agent Skills](https://agentskills.io/), loaded only when relevant.

| Area | Selected skills |
|---|---|
| Research | [Orchestration](curation/skills/research-orchestration/SKILL.md), [literature review](curation/skills/literature-review/SKILL.md), [autonomous research](curation/skills/autonomous-research/SKILL.md) |
| Data | [Discovery](curation/skills/dataset-discovery/SKILL.md), [profiling](curation/skills/dataset-profiling/SKILL.md), [annotation](curation/skills/dataset-annotation/SKILL.md) |
| Models | [Neural architectures](curation/skills/neural-architecture-design/SKILL.md), [LLMs](curation/skills/llm-research/SKILL.md), [VLMs](curation/skills/vlm-multimodal/SKILL.md), [fine-tuning](curation/skills/fine-tuning/SKILL.md) |
| Performance | [PyTorch backends](curation/skills/pytorch-precision-and-backends/SKILL.md), [profiling](curation/skills/training-profiling/SKILL.md), [GPU memory](curation/skills/gpu-memory-optimization/SKILL.md), [hyperparameters](curation/skills/hyperparameter-optimization/SKILL.md) |
| Notebooks | [Research notebooks](curation/skills/research-notebooks/SKILL.md), [reusable code](curation/skills/reusable-research-code/SKILL.md), [macros](curation/skills/research-macros/SKILL.md) |
| Advanced research | [Architecture search](curation/skills/neural-architecture-search/SKILL.md), [deep fine-tuning](curation/skills/deep-fine-tuning/SKILL.md), [custom losses](curation/skills/custom-loss-functions/SKILL.md), [interpretability](curation/skills/mechanistic-interpretability/SKILL.md) |
| Specialist domains | [Time series](curation/skills/time-series-research/SKILL.md), [GNNs](curation/skills/graph-neural-networks/SKILL.md), [scientific ML](curation/skills/scientific-machine-learning/SKILL.md), [audio](curation/skills/audio-and-speech/SKILL.md), [video](curation/skills/video-understanding/SKILL.md) |
| Results | [Training curves](curation/skills/training-curves/SKILL.md), [evaluation](curation/skills/model-evaluation/SKILL.md), [experiment comparison](curation/skills/experiment-comparison/SKILL.md), [reproducibility](curation/skills/reproducibility/SKILL.md) |

[Browse all 60 skills](curation/skills/) · [Machine-readable skill index](catalog/skills.tsv) · [Research protocols](protocols/)

## Why AgAIRS?

- **Use your existing stack.** AgAIRS is agent-, model- and framework-agnostic. PyTorch, JAX and other tools are selected per task.
- **Optimize once, reuse deliberately.** Reuse compatible, validated hardware profiles and shared notebook utilities; revalidate when conditions change.
- **Keep control of your data and budget.** Read-only originals, authorized locations, explicit compute limits and no unauthorized uploads.
- **Continue across sessions.** Shared `STATE.md` records decisions, experiments, profiles and next steps, so a different agent can pick up the research.
- **Evidence over claims.** Baselines, independent test sets, real metrics and recorded failures are part of the [scientific constitution](CONSTITUTION.md).

## How it works

```text
Your research request
        ↓
Claude Code / Codex / local Qwen / another agent
        ↓
AgAIRS: select skills → follow research protocols
        ↓
Your project: code, notebooks, models, curves and results
        ↓
STATE.md: evidence, decisions and next experiments
```

AgAIRS is a documentation-only knowledge layer, not an executable runtime or security sandbox. Your agent generates and executes research code in **your** project, subject to its tools, permissions and hardware. No GitHub Actions or automation are required. Native agent conventions are documented; end-to-end integrations and experimental effectiveness have not yet been validated.

## Documentation

[Quickstart](QUICKSTART.md) · [Cheatsheet](CHEATSHEET.md) · [Agent instructions](AGENTS.md) · [Methodology](METHODOLOGY.md) · [Architecture](ARCHITECTURE.md) · [Templates](templates/) · [External resources](catalog/) · [Security](SECURITY.md)

## Contributing

Suggestions, corrections and new research skills are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md), [ROADMAP.md](ROADMAP.md) and [skill curation guidelines](curation/methodology/skill-curation.md).

## License

[Apache License 2.0](LICENSE). Third-party material retains its own license; see [ATTRIBUTION.md](ATTRIBUTION.md). Inspired by [Skills Unified](https://github.com/MoradDev/skills-unified).

## Citation

Created and maintained by [Eduardo J. Barrios (edujbarrios)](https://github.com/edujbarrios). If you use AgAIRS, cite it via [CITATION.cff](CITATION.cff) or:

```bibtex
@software{agairs,
  title   = {{AgAIRS: Agentic AI Research Stack}},
  author  = {Barrios, Eduardo J.},
  url     = {https://github.com/edujbarrios/AgAIRS},
  license = {Apache-2.0}
}
```

Include the version or commit you used for reproducibility.
