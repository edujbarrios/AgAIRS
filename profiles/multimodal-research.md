# Profile: multimodal-research

**Purpose.** Models and datasets combining several modalities (image, video, audio, text, tabular, sensor).

**Activate when** more than one input modality must be aligned or fused and the task is not a standard VLM task.

| | Skills |
|---|---|
| Core | `vlm-multimodal`, `data-pipelines`, `dataset-profiling`, `neural-architecture-design`, `model-evaluation`, `training-curves` |
| Optional | `audio-and-speech`, `video-understanding`, `self-supervised-learning`, `dataset-annotation`, `training-from-scratch`, `fine-tuning`, `pytorch-dataloader-optimization`, `benchmarking-and-ablation` |

**Protocols.** [llm-vlm-multimodal-research](../protocols/llm-vlm-multimodal-research.md), [architecture-design-and-search](../protocols/architecture-design-and-search.md).

**External tools (optional).** torchaudio, video decoders, Transformers.

**Expected artifacts.** Alignment report; fusion design note; per-modality and fused baselines; ablations removing each modality.

**Hardware.** Video and audio decoding often dominate; cache decoded representations only as versioned derivatives.

**Datasets.** Track missing modalities explicitly; verify temporal alignment; split by source entity.

**Reproducibility.** Per-modality preprocessing parameters and sampling rates.

**Metrics.** Task metrics plus modality-ablation deltas.

**Security.** Audio and video may contain personal data; aggregate rather than display.

**Completion.** Fused model compared with the best single-modality baseline, with modality ablations.
