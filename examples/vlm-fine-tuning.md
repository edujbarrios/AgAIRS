# Example: VLM fine-tuning

> Instructional walkthrough. No real data or results.

**Objective.** Fine-tune a locally stored vision-language model on a local image-text dataset within a fixed budget.

```text
Use the VLM research profile with my local image-text dataset in /data/captions.
The model is in ~/models/my-vlm. Plan QLoRA or LoRA within 4 GPU-hours.
No downloads. Ask before enabling any remote code or starting training.
```

| | |
|---|---|
| Profile · mode | vlm-research · plan → experiment |
| Skills | `vlm-multimodal`, `model-inspection`, `fine-tuning`, `gpu-memory-optimization`, `dataset-discovery`, `model-evaluation` |
| Permissions | read model and data; training within 4 GPU-hours; remote code only after review and explicit approval |

**Stages.** Model intake (vision encoder, projector, language model, chat template, visual tokens per image); if custom code is referenced, stop and show which files would run → memory estimate and method choice → format data with the model's template and verify by decoding → mask loss to target tokens → group-aware split → base evaluation → smoke test → training within budget → adapted vs. base evaluation and qualitative review → save adapters with config.

**Artifacts.** Intake record, fine-tuning plan, adapters, evaluation tables, sample grid (rendered only if the data may be shown).

**Resources.** Visual tokens lengthen sequences; freezing the vision encoder is a common starting point.

**Validation criteria.** Identical evaluation settings; generated captions treated as annotations, not ground truth.

**Failure modes.** Wrong chat template; resolution mismatch between training and evaluation; contamination of public benchmarks.

**Follow-up prompts.**

```text
Unfreeze the projector only and compare at the same budget.
Write a model card for the adapted model.
```
