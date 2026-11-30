---
name: research-orchestration
description: Plans and routes multi-stage AI research tasks through the AgAIRS methodology. Use when a request spans several stages (data, design, training, evaluation, reporting), when starting or resuming a research project, when formulating hypotheses, or when deciding which other skills to activate. Not needed for single-step tasks such as plotting a file.
license: Apache-2.0
metadata:
  family: scientific-research
  version: "0.1.0"
---

# Research orchestration

## Activation

Activate when the task needs more than one research stage, when `STATE.md` must be created or resumed, or when you need to choose skills. For a single, well-scoped step, activate only the specific skill instead.

## Objectives

- Turn a request into an objective, hypotheses, metrics, baselines and a budget.
- Select the minimum set of skills and protocols.
- Keep `STATE.md`, `HYPOTHESES.md` and `DECISIONS.md` current.

## Required inputs

User request; project `STATE.md` (if any); authorization and budget; data and hardware records.

## Method

1. **Read state.** Load `STATE.md`. Note stage, active research profile, mode and context level, validated training profiles, utilities, open hypotheses, pending work. If no research profile is active, propose one from [profiles/](../../../profiles/README.md) (or `custom-research`) and use its core skills as the starting set; follow the [context policy](../../../docs/context-policy.md) for how much to load.
2. **Clarify the objective.** One sentence: *what decision does this research inform?* Define success (target metric, or "characterize behavior").
3. **Classify task size** (small / medium / large, see [AGENTS.md §6](../../../AGENTS.md)) and choose the level of formality.
4. **Write hypotheses** that are specific and falsifiable: "Replacing BatchNorm with GroupNorm improves validation macro-F1 by ≥1 point at batch size 8 on split v2", not "GroupNorm is better".
5. **Fix the evaluation contract** before building: metric(s), split, baseline(s), number of seeds, statistical comparison. See [model-evaluation](../model-evaluation/SKILL.md).
6. **Set budget and stopping criteria** (GPU-hours, wall-clock, runs, consecutive failures, target, minimum improvement).
7. **Route** using the table below; record activated skills in `STATE.md`.
8. **Execute stage by stage**, passing the gates in [METHODOLOGY.md](../../../METHODOLOGY.md).
9. **Close the loop:** update hypotheses (supported / refuted / inconclusive), decisions and next actions.

## Routing table

| Situation | Skills |
|---|---|
| Unknown data | dataset-discovery → dataset-profiling → dataset-splitting-and-versioning |
| Unlabeled or partially labeled data | dataset-annotation |
| Tabular or small data | classical-ml first, as baseline |
| New or custom network | literature-review → neural-architecture-design |
| Domain-specific models | computer-vision, llm-research, vlm-multimodal, reinforcement-learning, generative-modeling |
| Adapting pretrained models | fine-tuning, post-training-alignment, model-compression |
| First training on new hardware | hardware-environments → training-profiling (+ PyTorch family) |
| Randomly initialized model | training-from-scratch |
| Full/selective tuning, unfreezing | deep-fine-tuning (+ fine-tuning) |
| Unknown checkpoint | model-inspection |
| Network topology search | neural-architecture-search |
| New loss or update rule | custom-loss-functions or custom-optimizers |
| Run logging or recovery | experiment-tracking or checkpoint-and-resume |
| Existing notebook/code audit | notebook-quality-audit or research-code-refactoring |
| Export and verify inference | model-export-and-inference |
| Internal mechanisms | mechanistic-interpretability |
| Sequential, unlabeled or teacher-student training | continual-learning, self-supervised-learning or knowledge-distillation |
| Temporal, graph, scientific, physics, audio or video tasks | time-series-research, graph-neural-networks, scientific-machine-learning, physics-informed-networks, audio-and-speech or video-understanding, respectively |
| Choose next experiment under a budget | experiment-prioritization |
| Cross-agent handoff / long-term memory | research-memory-management |
| First setup or missing AgAIRS registration | agairs-bootstrap |
| Merge weights / generate synthetic samples | model-merging or synthetic-data-generation |
| Retrieval and embeddings | retrieval-augmented-generation or embedding-model-research |
| Implementation/inference bug or inference bottleneck | model-debugging or inference-optimization |
| Confidence / distribution shift / inference adaptation | model-uncertainty, out-of-distribution-detection or test-time-adaptation |
| Federated / meta / evolutionary research | federated-learning, meta-learning or evolutionary-computation |
| Training misbehaves | training-stability-debugging, gpu-memory-optimization |
| Many runs / search | hyperparameter-optimization, autonomous-research |
| Results | training-curves, model-evaluation, statistical-analysis, experiment-comparison |
| Write-up | scientific-reporting, reproducibility |
| Domain without a dedicated skill (time series, GNNs, PINNs, federated, continual, meta-learning, interpretability, …) | [research-domains reference](../../references/research-domains.md) + the skills it lists |

## Expected outputs

`RESEARCH_PLAN.md`, `HYPOTHESES.md`, `EXPERIMENT_PLAN.md` (for medium/large tasks), updated `STATE.md`.

## Validation

- Every hypothesis has a metric, split and decision rule.
- Budget and stopping criteria are written before any run.
- Selected skills are recorded.

## Common failure modes

- Starting to code before the metric and split are fixed.
- Vague hypotheses that no result could refute.
- Loading many skills "just in case".
- Forgetting to record negative results and decisions.

## Security

Never expand scope (new data locations, network, spending) without asking. See [research-security](../research-security/SKILL.md).

## Reproducibility

All plans and decisions are versioned files in the project; decisions include reasons.

## References

- [METHODOLOGY.md](../../../METHODOLOGY.md), [CONSTITUTION.md](../../../CONSTITUTION.md)
- Templates: [RESEARCH_PLAN](../../../templates/RESEARCH_PLAN.md), [HYPOTHESES](../../../templates/HYPOTHESES.md), [EXPERIMENT_PLAN](../../../templates/EXPERIMENT_PLAN.md), [DECISIONS](../../../templates/DECISIONS.md)

## Related skills

autonomous-research, literature-review, scientific-reporting, reproducibility.
