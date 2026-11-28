---
name: training-stability-debugging
description: Diagnoses deep learning training problems systematically — NaN or Inf losses, divergence, loss spikes, plateaus, no learning, overfitting, underfitting, exploding or vanishing gradients, mixed-precision overflow and train/validation discrepancies. Use when training behaves unexpectedly or the user asks why a model is not learning or is unstable. For out-of-memory errors use gpu-memory-optimization.
license: Apache-2.0
metadata:
  family: deep-learning
  version: "0.1.0"
---

# Training stability and debugging

## Activation

"Loss is NaN", "training diverges", "loss is flat", "validation is much worse than training", "spikes every N steps".

## Approach

Change one thing at a time; reproduce on the smallest setting that shows the problem; log evidence for each hypothesis.

## Triage

1. **Reproduce:** same seed and config; find the first bad step (log loss, grad norm, LR, per step).
2. **Data first:** check the batch at the failure step (NaN/Inf inputs, empty targets, wrong label range, corrupted sample). Disable augmentation to test.
3. **Precision:** rerun in FP32. If the problem disappears → overflow/underflow in FP16/BF16 (see below).
4. **Learning rate:** reduce LR by 3–10×; check warmup; check the scheduler is stepping at the intended interval (per step vs. per epoch).
5. **Gradients:** log global and per-layer grad norms; add/adjust clipping (`clip_grad_norm_`); look for one layer dominating.
6. **Model:** initialization, normalization placement (pre-norm is usually more stable for deep transformers), residual scaling, missing activation, wrong `dim` in softmax.
7. **Loss:** use stable forms (`cross_entropy` on logits); check reduction; check class weights; for custom losses evaluate on known inputs.
8. **Optimizer:** epsilon (too small with low precision), weight decay applied to norms/biases unintentionally, betas.
9. **Anomaly detection:** `torch.autograd.set_detect_anomaly(True)` on a short reproduction only (slow).

## Symptom table

| Symptom | Likely causes | Checks |
|---|---|---|
| NaN at step 0–10 | bad data, LR too high, log(0), division by zero | inspect batch, FP32 rerun, lower LR |
| NaN later, FP16 | overflow; loss scaler skipping repeatedly | GradScaler scale history; switch to BF16 if supported |
| Periodic spikes | bad samples in specific shards, LR schedule restarts, Adam epsilon | log sample IDs per step; check data order |
| Flat loss from start | LR too low/high, frozen params, bug in labels, detached graph | overfit single batch; check `requires_grad`; label distribution |
| Train ↓, val ↑ | overfitting, leakage in train, train/val preprocessing mismatch | regularization, augmentation, data checks |
| Val ≫ train loss from start | eval-mode differences, normalization mismatch, distribution shift | compare preprocessing; BatchNorm statistics |
| Plateau then drop | normal for some tasks; or warmup/LR issues | compare with longer schedule before acting |
| Slow divergence | weight norm growth, insufficient weight decay | monitor parameter norms |

## Mixed-precision specifics

- FP16 requires loss scaling (`torch.amp.GradScaler`); BF16 usually does not.
- Keep softmax/normalization/loss in FP32 (autocast does this for many ops).
- Unscale before clipping: `scaler.unscale_(optimizer)` then `clip_grad_norm_`.

## Outputs

A diagnosis note in `EXPERIMENT_LOG.md`: symptom, hypotheses tested, evidence, fix, confirmation run.

## Related skills

neural-architecture-design, pytorch-precision-and-backends, training-curves, gpu-memory-optimization.
