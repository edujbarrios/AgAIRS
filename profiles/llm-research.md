# Profile: llm-research

**Purpose.** Language-model pretraining, continued pretraining, fine-tuning, alignment, evaluation and interpretability.

**Activate when** the model is a language model or the task involves tokens, prompts or decoding.

| | Skills |
|---|---|
| Core | `llm-research`, `model-inspection`, `fine-tuning`, `gpu-memory-optimization`, `training-profiling`, `model-evaluation`, `training-curves` |
| Optional | `deep-fine-tuning`, `post-training-alignment`, `knowledge-distillation`, `mechanistic-interpretability`, `distributed-training`, `checkpoint-and-resume`, `experiment-tracking`, `model-compression`, `model-export-and-inference`, `statistical-analysis` |

**Protocols.** [llm-vlm-multimodal-research](../protocols/llm-vlm-multimodal-research.md), [fine-tuning](../protocols/fine-tuning.md), [pytorch-training-configuration](../protocols/pytorch-training-configuration.md).

**External tools (optional).** Transformers, PEFT, TRL, Accelerate, Unsloth, lm-evaluation-harness — only those installed or authorized.

**Expected artifacts.** Model intake record (tokenizer, template, licence, hash); baseline evaluation; fine-tuning plan; adapters/checkpoints; evaluation with fixed decoding settings.

**Hardware.** Memory is dominated by sequence length, optimizer state and activations; plan with [minimum-vram](training/minimum-vram.md). If the agent itself runs on a local model on the same GPU, see [local-agent-shared-gpu](training/local-agent-shared-gpu.md).

**Datasets.** Deduplicate; check contamination against evaluation sets; mask loss to target tokens; record packing and truncation.

**Reproducibility.** Model and tokenizer revisions, chat template, decoding settings, seeds.

**Metrics.** Perplexity or bits-per-byte (tokenizer-independent), task accuracy via a fixed harness, judged quality with bias controls, forgetting checks.

**Security.** `trust_remote_code` off unless reviewed and approved; respect model licences.

**Completion.** Adapted model compared with the base model under identical evaluation settings, with contamination findings and limitations.
