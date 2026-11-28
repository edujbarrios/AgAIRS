# Profile: vlm-research

**Purpose.** Vision-language models: captioning, VQA, grounding, retrieval, document understanding and VLM fine-tuning, including locally stored models.

**Activate when** inputs combine images (or video) with text, or the model is a VLM.

| | Skills |
|---|---|
| Core | `vlm-multimodal`, `model-inspection`, `dataset-discovery`, `data-pipelines`, `fine-tuning`, `gpu-memory-optimization`, `model-evaluation` |
| Optional | `dataset-annotation`, `deep-fine-tuning`, `post-training-alignment`, `computer-vision`, `video-understanding`, `training-profiling`, `training-curves`, `checkpoint-and-resume` |

**Protocols.** [llm-vlm-multimodal-research](../protocols/llm-vlm-multimodal-research.md), [fine-tuning](../protocols/fine-tuning.md), [dataset-annotation](../protocols/dataset-annotation.md).

**External tools (optional).** Transformers processors, PEFT, TRL; local VLMs for pre-annotation.

**Expected artifacts.** Model intake record including visual-token scheme and chat template; formatted-sample verification; baseline and adapted evaluation; adapters.

**Hardware.** Visual tokens lengthen sequences; budget memory accordingly; freezing the vision encoder is a common starting point.

**Datasets.** Pair modalities by stable IDs; verify image-text alignment; generated captions are annotations with provenance, not ground truth.

**Reproducibility.** Processor revision, image resolution/tiling, template, decoding settings.

**Metrics.** CIDEr/SPICE (with caution), VQA accuracy, ANLS, grounding IoU, Recall@K, hallucination probes.

**Security.** Local image-text data stays local; remote judges or annotation APIs require authorization.

**Completion.** Adapted VLM compared with the base model on held-out data with qualitative review and limitations.
