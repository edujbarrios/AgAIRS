---
name: audio-and-speech
description: "Guides audio and speech research — feature extraction (waveforms, log-mel), speech recognition, speaker and sound classification, audio tagging and speech-specific evaluation (WER, CER, EER) with speaker-aware splits. Use when the primary input is audio; for audio combined with other modalities also use vlm-multimodal."
license: Apache-2.0
metadata:
  family: audio
  version: "0.1.0"
---

# Audio And Speech

## Activation

Research audio classification, transcription, synthesis and acoustic representations with temporal and speaker-aware evaluation.

## Inputs

Audio formats, sample rates, labels, speaker/session IDs and licenses. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Inspect duration, clipping, channels and labels using bounded samples.
2. Choose resampling, normalization, window/hop, waveform or spectral features; record masks and alignment.
3. Split by speaker/session/source where applicable; compare acoustic or pretrained baselines.
4. Use task-specific metrics such as WER/CER with declared normalization; analyze language/error categories and synthesis quality appropriately.
5. Measure inference real-time factor and protect recordings; never upload without authorization.

## Outputs

Audio data card, preprocessing, split and evaluation report.

## Validation and failure modes

Check sampling/alignment and speaker independence; avoid padded-label errors and inconsistent WER normalization. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[data-pipelines](../data-pipelines/SKILL.md), [dataset-annotation](../dataset-annotation/SKILL.md), [model-evaluation](../model-evaluation/SKILL.md).
