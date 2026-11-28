---
name: vlm-multimodal
description: Guides vision-language and multimodal research — image-text, video-text and audio-text models, multimodal conversation data, cross-modal alignment, fine-tuning locally stored VLMs, multimodal annotation and multimodal evaluation (captioning, VQA, grounding, retrieval). Use when inputs combine modalities or when working with a VLM.
license: Apache-2.0
metadata:
  family: vlm
  version: "0.1.0"
---

# Vision-language and multimodal research

## Activation

VLMs, CLIP-style models, multimodal fine-tuning, captioning/VQA/grounding, multimodal datasets.

## Architecture awareness

Typical VLMs combine a vision encoder, a projector/connector, and a language model. Before training, identify from the model's config and documentation:

- image resolution and tiling/patching scheme, number of visual tokens per image;
- the chat/prompt template and image placeholder tokens expected by the processor;
- which components are trainable in the intended recipe.

## Fine-tuning a local VLM

1. Load from the local path with its processor; `trust_remote_code` only with explicit approval after code review.
2. Format data in the model's expected conversation format; verify by decoding a formatted sample back to text.
3. Mask loss to assistant tokens only (not image tokens or user turns) unless the research says otherwise.
4. Common recipe: freeze the vision encoder; train projector and/or LoRA on the language model; unfreeze vision encoder only with enough data and memory.
5. Memory: visual tokens increase sequence length substantially; budget for it ([gpu-memory-optimization](../gpu-memory-optimization/SKILL.md)).
6. Validate on a held-out set with task metrics and qualitative samples.

## Multimodal data

- Pair modalities by stable IDs; verify alignment (timestamps, captions to frames).
- Track missing modalities explicitly.
- Generated captions or answers are annotations with provenance, not ground truth ([dataset-annotation](../dataset-annotation/SKILL.md)).

## Evaluation

| Task | Metrics |
|---|---|
| Captioning | CIDEr, BLEU, METEOR, SPICE (report with caution), human/judge evaluation |
| VQA | exact-match / VQA accuracy with answer normalization |
| Grounding | IoU-based accuracy at thresholds |
| Retrieval | Recall@K, mAP, median rank (image→text and text→image) |
| Document/OCR VQA | ANLS, exact match |
| Hallucination | object-hallucination benchmarks or targeted probes |

## Failure modes

Wrong chat template (silently degrades performance); training on image tokens; resolution mismatch between training and evaluation; contamination of public VQA benchmarks.

## Related skills

fine-tuning, llm-research, computer-vision, dataset-annotation, model-evaluation. Protocol: [protocols/llm-vlm-multimodal-research.md](../../../protocols/llm-vlm-multimodal-research.md).
