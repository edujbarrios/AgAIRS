# Protocol: LLM, VLM and multimodal research

**Purpose.** Study, adapt or evaluate language, vision-language and multimodal models using local or authorized models, with contamination-aware evaluation.

**Preconditions.** Model location and licence known; evaluation contract defined; hardware profile recorded.

**Relevant skills.** llm-research, vlm-multimodal, fine-tuning, post-training-alignment, model-evaluation, gpu-memory-optimization, research-security.

**Required inputs.** Model path or authorized hub ID + revision; datasets (training/evaluation) with provenance; prompt/chat templates; decoding settings; budget.

## Stages

1. **Model intake** — identify architecture, tokenizer/processor, chat template, context length, visual token scheme (VLM); `trust_remote_code` off unless approved; record hashes.
2. **Baseline evaluation** — evaluate the unmodified model on validation tasks with fixed prompts and decoding.
3. **Data preparation** — format to template; mask non-target tokens; deduplicate; contamination check against evaluation sets; multimodal alignment checks.
4. **Configuration** — training profile for the model class (`llm-fine-tuning`/`vlm-fine-tuning` templates as starting points); memory plan.
5. **Pilot** — short run; verify loss, memory, throughput, sample outputs.
6. **Training / experiment** — per [fine-tuning protocol](fine-tuning.md) or continued pretraining guidance.
7. **Evaluation** — task metrics, judged evaluation with bias controls, regression/forgetting checks, qualitative review.
8. **Report** — with decoding settings, templates, contamination findings.

## Decision criteria

Prefer PEFT when memory-limited; continued pretraining only with sufficient unlabeled domain data and a forgetting check.

## Expected outputs

Model intake record, evaluation results (baseline and adapted), training records, adapters/checkpoints, report.

## Validation criteria

Identical evaluation settings across compared models; contamination addressed; template verified by decoding formatted samples.

## Failure handling

Template mismatch symptoms (garbage or repeated outputs) → re-verify formatting; OOM → memory protocol; judge disagreement → human spot checks.

## Resource considerations

Visual tokens and long contexts dominate memory; budget evaluation compute as well as training.

## Security considerations

No remote code without review; licence/acceptable-use terms of models respected; private data not sent to remote judges without authorization.

## Completion criteria

Comparison with baseline reported under identical settings, with limitations.
