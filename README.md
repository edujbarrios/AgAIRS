<p align="center">
  <img src="assets/banner.svg" alt="AgAIRS — Agentic AI Research Stack. Research. Experiment. Discover." width="100%">
</p>

# AgAIRS — Agentic AI Research Stack

**Your agent. Your data. Your research.**

AgAIRS turns the coding agent you already use into a rigorous AI research partner. It is a documentation-only stack of curated [Agent Skills](https://agentskills.io/), research profiles, modes and protocols that guide an agent from **local data** to **reproducible experiments**: custom neural architectures, training from scratch, fine-tuning, hardware-aware PyTorch optimization, clean Jupyter notebooks, reusable macros, scientific visualization and honest reporting.

**Works with** Claude Code · Codex · Qwen Code with a local or hosted model · any agent that reads Markdown and uses tools. No commercial agent or paid service is required.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-60-blueviolet)](catalog/skills.tsv)
[![Research profiles](https://img.shields.io/badge/Research%20profiles-14-0f766e)](profiles/README.md)
[![Documentation only](https://img.shields.io/badge/Executable%20code-none-lightgrey)](ARCHITECTURE.md)

**Research. Experiment. Discover.**

[Quick start](#quick-start-use-agairs-with-your-agent) · [Profiles & modes](#research-profiles-and-modes) · [Examples](examples/README.md) · [Agent guides](integrations/README.md) · [Citation](#citation)

## Why AgAIRS

General-purpose agents can write a training loop. Research needs more: leakage-free splits, baselines, real metrics, validated hardware settings, reusable code and records another agent can continue from. AgAIRS supplies that methodology, and **you bring your own agent, datasets, models and hardware**.

- **Not another framework.** Nothing to install or import. Your agent writes and runs the code in *your* project, within the permissions you grant.
- **Context-efficient.** 60 skills, but agents load only what a step needs, with a [context policy](docs/context-policy.md) that also suits small local models.
- **Evidence over claims.** A [scientific constitution](CONSTITUTION.md): no fabricated metrics, outputs or references; every number traceable to an artifact.

## Quick start: use AgAIRS with your agent

### 1. Clone AgAIRS outside your research project

```bash
mkdir -p ~/tools
git clone https://github.com/edujbarrios/AgAIRS.git ~/tools/AgAIRS
cd /path/to/your/research-project
```

Windows: see the [PowerShell instructions](QUICKSTART.md#windows-powershell).

### 2. Start your agent in the research project

| Agent | Start | Invoke a registered skill |
|---|---|---|
| [Claude Code](integrations/claude-code.md) | `claude` | `/dataset-discovery` |
| [Codex CLI / IDE](integrations/codex.md) | `codex` or your IDE | `$dataset-discovery` |
| [Codex Cloud](integrations/codex.md#codex-cloud) | the research repo with AgAIRS accessible | by name |
| [Qwen Code](integrations/qwen-code.md) | `qwen` with a configured provider | `/dataset-discovery` |
| [Any other agent](integrations/README.md#generic-fallback-any-agent) | open the project with file access | "Read the skill's `SKILL.md`" |

A local CLI does not guarantee local inference, and a model without file or terminal tools can plan but not run experiments — see [what is local and what is not](integrations/README.md#five-things-that-are-not-the-same).

### 3. Paste this setup prompt into the agent

```text
Read ~/tools/AgAIRS/SETUP.md and AGENTS.md from the AgAIRS checkout.
Configure AgAIRS for my current research project with a suitable research
profile. Inspect my environment, propose relevant skills and preserve existing
files. Ask before installing, using the network, training or writing outside
the project. Report the setup and stop.
```

Use your actual checkout path. Setup never trains anything. Details: [QUICKSTART.md](QUICKSTART.md) · [SETUP.md](SETUP.md).

## What your agent can do with AgAIRS

| Capability | Guidance |
|---|---|
| **Local dataset intelligence** | Discover, profile, split, version and label data where it lives — read-only, authorized locations only |
| **Model research** | Custom architectures validated on tiny batches, training from scratch, LoRA/QLoRA/full fine-tuning, LLMs, VLMs, multimodal, RL, time series, scientific ML |
| **Hardware-aware PyTorch** | Precision, `torch.compile`, attention backends, DataLoaders and memory — measured, recorded as reusable [training profiles](profiles/training/README.md), revalidated when conditions change, including a GPU shared with a local model |
| **Clean notebooks and reusable code** | A [notebook standard](docs/notebook-standard.md) with honest execution status; shared utilities instead of copy-paste; optional [Lispyn macros](integrations/lispyn.md) |
| **Scientific visualization** | A [visualization standard](docs/visualization-standard.md) and training curves that separate observations from explanations |
| **Reproducible, resumable research** | Standard [experiment records](docs/experiment-records.md) and a shared `STATE.md` any agent can continue from |

## Research profiles and modes

A **profile** picks the expertise; a **mode** sets the approach; a **context level** sets how much is loaded; **permissions** — always yours — set what may happen. None overrides the others.

- **Profiles:** classical ML, computer vision, deep learning, LLM, VLM, multimodal, dataset intelligence, notebook engineering, PyTorch performance, autonomous research, scientific ML, RL, time series, custom → [profiles/](profiles/README.md)
- **Modes:** plan · experiment · optimization · autonomous · review → [modes/](modes/README.md)

```text
Use the computer-vision profile in plan mode.
Use the VLM research profile with my local image-text dataset.
Use the PyTorch performance profile in optimization mode.
Use the notebook-engineering profile in review mode.
```

## Example prompts

```text
Analyze /data/images read-only. Profile the dataset and identify quality
issues and potential leakage. Tell me what was sampled.
```

```text
Design a custom CNN and validate it on a tiny batch. Reuse my training
profile if it is compatible; otherwise propose bounded profiling. Do not
train until I approve the budget.
```

```text
Compare my runs using their logged metrics. Plot training and validation
curves with the shared plotting utilities and report confidence intervals.
```

More, with expected stages and artifacts: [examples/](examples/README.md) — instructional walkthroughs, never fabricated results.

## Skill discovery

Agents read skill metadata in [catalog/skills.tsv](catalog/skills.tsv) (or a profile's list), then load full skills only when needed. Browse all [60 skills](curation/skills/) or the [research protocols](protocols/README.md).

## Documentation

[Quickstart](QUICKSTART.md) · [Cheatsheet](CHEATSHEET.md) · [Agent instructions](AGENTS.md) · [Constitution](CONSTITUTION.md) · [Methodology](METHODOLOGY.md) · [Architecture](ARCHITECTURE.md) · [Context policy](docs/context-policy.md) · [Templates](templates/README.md) · [External resources](catalog/README.md) · [Audits](audits/) · [Security](SECURITY.md)

Status: agent conventions are checked against official documentation where noted; no end-to-end runtime tests or experimental validation of AgAIRS have been performed ([audits](audits/)).

## Contributing

Corrections, references and carefully scoped improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md), [ROADMAP.md](ROADMAP.md) and the [skill curation guidelines](curation/methodology/skill-curation.md).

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
