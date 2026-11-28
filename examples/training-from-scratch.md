# Example: training from scratch

> Instructional walkthrough. No real data or results.

**Objective.** Train a randomly initialized model on a local dataset with a sound recipe, baselines and reproducible records.

```text
Use the deep-learning profile in experiment mode. Train a model from scratch on
the dataset described in STATE.md. Reuse the validated training profile if it is
compatible. Budget: 6 GPU-hours, 3 seeds. Log metrics using the AgAIRS
experiment-record conventions and plot training curves.
```

| | |
|---|---|
| Profile · mode | deep-learning · experiment |
| Skills | `training-from-scratch`, `neural-architecture-design`, `training-profiling`, `experiment-tracking`, `checkpoint-and-resume`, `training-curves`, `model-evaluation` |
| Permissions | training within 6 GPU-hours; write project code and results |

**Stages.** Read state and split manifests → baseline (simple model) → architecture validation on tiny batches → profile compatibility check (reuse or `UNVALIDATED`) → LR sanity sweep (short) → training runs with checkpoints → curves and validation evaluation → final test once.

**Artifacts.** Run metadata and metric histories per run, checkpoints, curves, evaluation report.

**Resources.** Checkpoint regularly; count compilation and evaluation in the budget.

**Validation criteria.** Initial loss plausible; single-batch overfit succeeded; seeds recorded; test set used once.

**Failure modes.** Changing the split mid-project; unlabelled smoothing; resuming without restoring the scheduler and RNG states.

**Follow-up prompts.**

```text
Resume run E2-s1 from its last checkpoint and verify the step continuity.
Compare against the baseline with confidence intervals across seeds.
```
