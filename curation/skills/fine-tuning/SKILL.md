---
name: fine-tuning
description: Plans and executes adaptation of pretrained models — transfer learning, full-parameter fine-tuning, selective layer fine-tuning, layer freezing and progressive unfreezing, LoRA, QLoRA, AdaLoRA, adapters, prompt and prefix tuning, and supervised fine-tuning data formatting — for vision, language, VLM and other models stored locally or authorized for download. Use when adapting existing weights to a new task or domain; for preference optimization or RL-based alignment use post-training-alignment.
license: Apache-2.0
metadata:
  family: fine-tuning
  version: "0.1.0"
---

# Fine-tuning

## Activation

"Fine-tune my model", transfer learning, PEFT methods, SFT on instruction data.

## Choosing a method

| Constraint / goal | Method |
|---|---|
| Small data, strong pretrained features | linear probe or freeze backbone + train head |
| Moderate data, enough memory | full fine-tuning (lower LR than pretraining; often discriminative LRs) |
| Domain shift in early layers | selective/progressive unfreezing |
| Limited memory, large model | LoRA (adapters on attention/MLP projections) |
| Very limited memory | QLoRA (4-bit quantized frozen base + LoRA; needs a quantization backend such as bitsandbytes, platform support varies) |
| Adaptive rank budget | AdaLoRA |
| Many tasks on one base | adapters / LoRA per task |
| Minimal trainable parameters | prompt tuning / prefix tuning (usually weaker on smaller models) |

Frameworks (optional): Hugging Face Transformers, PEFT, TRL (SFT), Accelerate, Unsloth, LLaMA-Factory, Axolotl, Lightning. Prefer what is installed; check that the installed version supports the chosen method and model.

## Method

1. **Model identity:** local path, revision/hash, licence, tokenizer/processor, chat template.
2. **Data:** formatted to the model's template; split with leakage checks; for SFT mask loss to response tokens where appropriate; record max length and truncation.
3. **Baseline:** evaluate the base model zero-shot (or with the simplest head) on the validation set.
4. **Configuration** (record all):
   - LoRA: rank `r`, `lora_alpha`, dropout, target modules (verify module names in the actual model), bias handling.
   - QLoRA: quantization type (e.g. NF4), double quantization, compute dtype (BF16 if supported).
   - LR (LoRA typically uses higher LR than full fine-tuning), schedule, warmup, epochs/steps, effective batch size, weight decay, gradient clipping.
   - Precision and memory techniques (gradient checkpointing, accumulation) via the project's training profile.
5. **Smoke test** a few steps: loss decreases, trainable parameter count as expected, memory within limits.
6. **Train** with periodic validation and checkpointing; early stopping on validation metric.
7. **Evaluate** vs. baseline; check for regressions on general capability if relevant (forgetting).
8. **Save** adapters separately with config; record whether weights were merged; merged-weight evaluation must be re-run (merging after quantization may change results).

## Layer freezing details

Freeze with `requires_grad_(False)`; keep BatchNorm layers of frozen parts in eval mode if their statistics should not change; build the optimizer from trainable parameters only; verify counts.

## Continued pretraining vs. fine-tuning

Unlabeled domain text/images → continued pretraining ([llm-research](../llm-research/SKILL.md)); labeled task data → fine-tuning.

## Failure modes

Wrong target module names (LoRA silently applies to nothing — check trainable count); chat template mismatch; training on padding tokens; evaluating on training prompts; catastrophic forgetting; LR copied from full fine-tuning into LoRA or vice versa.

## Related skills

post-training-alignment, gpu-memory-optimization, training-profiling, model-evaluation, vlm-multimodal. Protocol: [protocols/fine-tuning.md](../../../protocols/fine-tuning.md).

## Specialist routing

- For full/selective weight adaptation or progressive unfreezing, use the specialist; this skill remains the broad method selector. See [deep-fine-tuning](../deep-fine-tuning/SKILL.md).
