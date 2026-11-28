# Example: investigate unstable training

> Instructional walkthrough. No real runs or results.

| | |
|---|---|
| Profile · mode | deep-learning · review → experiment |
| Skills | `training-stability-debugging`, `training-curves`, `pytorch-precision-and-backends` |
| Permissions | read logs (review); short reproduction runs from a checkpoint once authorized |

```text
Use review mode. My loss goes to NaN after epoch 3. Read the run's metric history
and logs, separate observations from hypotheses, and propose short diagnostic runs.
Do not train until I approve.
```

**User:** "My loss goes to NaN after epoch 3. Why?"

**Agent process**

1. Activates `training-stability-debugging` and `training-curves`.
2. Reads the experiment log and metric history; plots loss, LR, gradient norm and GradScaler scale per step. Locates the first NaN step from the logs.
3. Hypotheses, tested one at a time on a short reproduction from the last good checkpoint:
   - H-a: bad batch → logs sample IDs around the failure step; inspects inputs for NaN/Inf.
   - H-b: FP16 overflow → reruns the segment in FP32.
   - H-c: LR schedule → checks whether the scheduler is stepped per step or per epoch (e.g. warmup ending at epoch 3).
   - H-d: gradient explosion in one layer → per-layer gradient norms.
4. Records evidence for each hypothesis in `EXPERIMENT_LOG.md`.
5. Applies the supported fix (e.g. move to BF16 where supported, or add clipping after `scaler.unscale_`), confirms with a run past the previous failure point.
6. Updates the training profile if the fix changes a profile setting, and notes the comparability impact on earlier runs.

**Report:** symptom, tested hypotheses with evidence, fix, confirmation run ID — no speculation presented as fact.
