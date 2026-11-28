# Example: LLM fine-tuning

> Instructional walkthrough. No real data or results.

**Objective.** Adapt a locally stored language model to a domain task and compare it with the base model under identical evaluation.

```text
Use the llm-research profile in plan mode. Inspect the model in ~/models/base-llm
(do not download anything). Propose full fine-tuning, LoRA or QLoRA based on my
GPU memory, with an evaluation plan and contamination check. Budget: 8 GPU-hours.
Do not train until I approve.
```

| | |
|---|---|
| Profile · mode | llm-research · plan → experiment |
| Skills | `llm-research`, `model-inspection`, `fine-tuning`, `gpu-memory-optimization`, `model-evaluation`, `training-curves` |
| Permissions | read model and data; later: training within 8 GPU-hours; no downloads; `trust_remote_code` off unless approved |

**Stages.** Model intake (architecture, tokenizer, chat template, licence, hash) → memory estimate → method choice → data formatting and loss masking verified by decoding samples → contamination check → base-model evaluation → smoke test (trainable-parameter count, memory) → training with validation and checkpoints → adapted vs. base evaluation; forgetting check.

**Artifacts.** Model intake record, `FINE_TUNING_PLAN.md`, adapters and configs, evaluation tables with decoding settings.

**Resources.** Sequence length dominates activation memory; see [minimum-vram](../profiles/training/minimum-vram.md).

**Validation criteria.** Identical prompts, templates and decoding across compared models; LoRA target modules verified against the actual module names.

**Failure modes.** Template mismatch; training on padding; evaluating on training prompts; perplexities compared across different tokenizers.

**Follow-up prompts.**

```text
Run a DPO stage on top of the SFT adapter with the preference data in data/prefs.
Merge the adapter and re-evaluate the merged weights.
```
