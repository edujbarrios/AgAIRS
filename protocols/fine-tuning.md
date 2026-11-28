# Protocol: full fine-tuning, LoRA and QLoRA

**Purpose.** Adapt a pretrained model to a task with a method suited to the memory budget, measured against the base model.

**Preconditions.** Base model available locally (or download authorized); data split and formatted; evaluation plan; hardware profile.

**Relevant skills.** fine-tuning, gpu-memory-optimization, training-profiling, model-evaluation, reproducibility.

**Required inputs.** Base model ID/path + revision; task data; memory budget; time budget.

## Stages

1. **Method selection** — estimate memory for full fine-tuning (weights + grads + optimizer + activations). If it does not fit with checkpointing and mixed precision, choose LoRA; if base weights alone are too large in BF16/FP16, choose QLoRA (check quantization backend support on the platform).
2. **Base evaluation** — zero-shot / linear-probe baseline on validation.
3. **Configuration** — record method parameters (full: LR, discriminative LRs, freezing; LoRA: r, alpha, dropout, target modules verified against `model.named_modules()`; QLoRA: quant type, compute dtype), schedule, effective batch, precision, checkpointing.
4. **Trainable-parameter check** — counts printed and recorded.
5. **Smoke test** — few steps: loss decreases, memory within limit.
6. **Training** — periodic validation, best/last checkpoints, early stopping.
7. **Evaluation** — vs. base on validation; forgetting check if general capability matters; then test once.
8. **Packaging** — save adapters + config; if merging, re-evaluate merged weights.

## Decision criteria

Choose the least invasive method that achieves the target; compare methods at matched budgets if the method itself is under study.

## Expected outputs

[FINE_TUNING_PLAN.md](../templates/FINE_TUNING_PLAN.md), training records, adapters/checkpoints, evaluation report.

## Validation criteria

Base vs. adapted under identical evaluation; trainable count as intended; no evaluation data in training.

## Failure handling

LoRA "not learning" → check target modules and LR; QLoRA errors → backend/hardware compatibility; overfitting → fewer epochs, more data, regularization.

## Resource considerations

Gradient checkpointing trades compute for memory; record overhead.

## Security considerations

Model licence permits fine-tuning and intended use; no remote code without approval.

## Completion criteria

Adapted model meets or fails the hypothesis with evidence; artifacts reproducible from records.
