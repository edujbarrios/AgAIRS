# Example: custom CNN research

> Instructional walkthrough. No real data or results.

**Objective.** Design a custom CNN for single-channel 512×512 images, validate it, and compare it with a pretrained baseline.

```text
Use the computer-vision profile in plan mode. Design a custom CNN for
1-channel 512x512 inputs with 6 classes, and a pretrained baseline.
Write the hypothesis, evaluation plan and budget. Do not train yet.
```

| | |
|---|---|
| Profile · mode | computer-vision · plan → experiment |
| Skills | `computer-vision`, `neural-architecture-design`, `training-profiling`, `training-curves`, `model-evaluation`, `reusable-research-code` |
| Permissions | plan mode: read-only; experiment mode: tiny validation runs, then the agreed training budget |

**Stages.** Hypothesis and evaluation contract → architecture spec (shapes per block, parameters, FLOPs estimate labelled ESTIMATED) → implementation in `src/models/` → tiny-batch validation checklist (shapes, gradient flow, initial loss, single-batch overfit) → reuse or create a training profile → baseline and candidate runs with ≥3 seeds → curves, evaluation, error analysis → comparison.

**Artifacts.** Design note, validation record, training profile, experiment records, curves, comparison table.

**Resources.** 512×512 inputs make activations large; check peak memory at the target batch; channels-last and AMP are candidates to profile, not defaults.

**Validation criteria.** Validation checklist passed before full training; identical split, profile and budget for both models; uncertainty reported.

**Failure modes.** Training before validation; comparing a tuned custom model with an untuned baseline; augmentations invalid for the domain.

**Follow-up prompts.**

```text
Switch to experiment mode and run the validation checklist only.
Ablate the custom block and report the difference with confidence intervals.
```
