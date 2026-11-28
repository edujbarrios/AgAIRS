---
name: computer-vision
description: Guides computer vision research — image classification, object detection, semantic and instance segmentation, keypoints, OCR, video understanding and medical or scientific imaging — including CNN and ViT training, pretrained backbones, vision augmentation and task-specific evaluation. Use for image or video modeling tasks; for image-text models use vlm-multimodal.
license: Apache-2.0
metadata:
  family: computer-vision
  version: "0.1.0"
---

# Computer vision

## Activation

Images or video as the primary input with vision-only targets.

## Recipe skeleton (CNN or ViT training)

1. Baseline: pretrained backbone + linear head (frozen) → full fine-tune. From-scratch only when domain is far from natural images *and* data is large, or when the research question requires it.
2. Input pipeline: resize/crop policy, normalization (pretrained model's statistics), augmentation (random resized crop, flip if semantically valid, color jitter; stronger policies like RandAugment/mixup/cutmix for larger runs).
3. Optimizer: SGD with momentum and cosine schedule is a strong CNN default; AdamW is common for ViTs. Neither is universally optimal — tune LR first.
4. Use channels-last and mixed precision as **candidates** to profile ([training-profiling](../training-profiling/SKILL.md)).
5. Evaluate with task metrics; inspect per-class errors and sample grids.

## Task notes

| Task | Key decisions | Metrics |
|---|---|---|
| Classification | label granularity, imbalance handling | accuracy, macro-F1, top-k, calibration |
| Detection | box format, anchor-free vs. anchor-based, input resolution, NMS thresholds | COCO-style mAP@[.5:.95], AP50, per-size AP |
| Semantic segmentation | resolution, loss (CE, Dice, focal), class weights | mIoU, per-class IoU, Dice |
| Instance segmentation | mask representation | mask AP |
| Keypoints | heatmap vs. regression; flip pairs | OKS-based AP, PCK |
| OCR | detection + recognition vs. end-to-end | CER, WER, exact match |
| Video | frame sampling, temporal modeling, decode cost | clip/video accuracy, temporal mAP |

## Medical and scientific imaging

Preserve physical metadata (pixel spacing, intensity rescaling); split by patient/specimen; intensity normalization per modality; DICOM contains identifiers — handle as sensitive data. 3D volumes need memory planning (patches, sliding-window inference).

## Failure modes

Horizontal flips on text or laterality-dependent images; resizing masks with bilinear interpolation (use nearest); evaluating at a different resolution than trained without noting it; leakage through near-duplicate frames across splits.

## Related skills

neural-architecture-design, data-pipelines, dataset-annotation, model-evaluation, pytorch-dataloader-optimization. Protocol: [protocols/model-training.md](../../../protocols/model-training.md).
