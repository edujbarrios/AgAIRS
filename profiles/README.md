# Research profiles

A **research profile** is a starting skill selection for a common research objective. It answers *which expertise is useful*, nothing more. Profiles do not contain methodology of their own: every instruction lives in the referenced skills, protocols and the [constitution](../CONSTITUTION.md).

| Concept | Defines | Overrides permissions? |
|---|---|---|
| Profile | which skills are useful for the objective | never |
| [Mode](../modes/README.md) | how the agent approaches the work | never |
| [Context level](../docs/context-policy.md) | how much knowledge is loaded | never |
| Permissions | what the agent is authorized to do | — (set by the user) |

## Using a profile

```text
Configure AgAIRS with the computer-vision research profile.
Use the VLM research profile with my local image-text dataset in plan mode.
Use the custom research profile to investigate an architecture not covered by existing profiles.
```

The agent:

1. Reads the profile file (and [index.yaml](index.yaml) for a quick overview).
2. Reads metadata (`catalog/skills.tsv`) for the **core** skills, then loads the full `SKILL.md` only when a skill is actually needed for the current step.
3. Adds **optional** skills when the task calls for them, and drops core skills the task does not need.
4. Records the active profile in the project's `STATE.md` (*Active research profile*).

Profiles are starting points, not workflows. Switching or combining profiles is allowed; record the change in `STATE.md`.

## Baseline skills (implicit in every profile)

`research-orchestration` (routing), `reproducibility`, `research-security`. These are listed once here and not repeated in each profile.

## Profiles

| Profile | Objective |
|---|---|
| [classical-machine-learning](classical-machine-learning.md) | Tabular and small-data modeling with strong baselines |
| [computer-vision](computer-vision.md) | Image and video recognition, detection, segmentation |
| [deep-learning](deep-learning.md) | General neural network training and debugging |
| [llm-research](llm-research.md) | Language-model training, adaptation and evaluation |
| [vlm-research](vlm-research.md) | Vision-language models and image-text data |
| [multimodal-research](multimodal-research.md) | Models combining several modalities |
| [dataset-intelligence](dataset-intelligence.md) | Understanding, validating and labeling data |
| [notebook-engineering](notebook-engineering.md) | Clean, reusable, reproducible notebooks and research code |
| [pytorch-performance](pytorch-performance.md) | Hardware-aware training configuration |
| [autonomous-research](autonomous-research.md) | Bounded, authorized multi-run experimentation |
| [scientific-ml](scientific-ml.md) | Scientific and physics-informed machine learning |
| [reinforcement-learning](reinforcement-learning.md) | Sequential decision-making |
| [time-series-research](time-series-research.md) | Forecasting and temporal modeling |
| [custom-research](custom-research.md) | Objectives not covered by any other profile |

Training optimization strategies (balanced, maximum throughput, minimum VRAM, …) are a different concept and live in [profiles/training/](training/README.md).

Skill names in profiles refer to `curation/skills/<name>/SKILL.md` in the canonical AgAIRS checkout.
