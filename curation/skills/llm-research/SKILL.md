---
name: llm-research
description: Guides large language model research — pretraining and continued or domain-adaptive pretraining, tokenizer considerations, data mixtures and packing, context length, inference and decoding settings, LLM evaluation and contamination checks, and mechanistic interpretability entry points — using locally stored or authorized models. Use for language-model-specific research questions; for adapting weights see fine-tuning and post-training-alignment.
license: Apache-2.0
metadata:
  family: llm
  version: "0.1.0"
---

# LLM research

## Activation

Training or studying language models; continued pretraining; LLM evaluation; decoding studies.

## Model access

- Prefer models the user already has locally (`PROJECT`-recorded locations). Do not download weights without authorization; check licence and gated terms.
- Load with `trust_remote_code=False` by default. If a model requires custom code, show the user what code would run and ask.
- Prefer `safetensors` weights.

## Continued / domain-adaptive pretraining

1. Define the target domain corpus, deduplicate it (exact + near-dup), filter quality, and check overlap with evaluation sets.
2. Decide a **replay mixture** of general data to limit forgetting; record proportions.
3. Keep the original tokenizer unless there is strong evidence; vocabulary extension requires embedding initialization and more training.
4. Use packed sequences with correct attention masking or document-boundary handling; record sequence length.
5. LR: typically lower than original pretraining peak, with warmup; validate on held-out domain data *and* a general benchmark to measure forgetting.
6. Track tokens seen, loss per domain, throughput (tokens/s), and checkpoint regularly.

## Evaluation

- Perplexity / bits-per-byte on held-out data (bits-per-byte is tokenizer-independent; use it to compare models with different tokenizers).
- Task benchmarks via an established harness (e.g. EleutherAI lm-evaluation-harness, if installed) with fixed prompts, few-shot settings and versions recorded.
- Generative evaluation: define rubric; human or model-based judging with stated limitations; position-bias control for pairwise judging.
- **Contamination:** n-gram or embedding overlap between training data and benchmarks; report findings.

## Decoding

Record temperature, top-p/top-k, max tokens, repetition penalties, stop sequences and seeds. Compare models under identical decoding settings.

## Interpretability (entry points)

Logit lens / activation patching / probing require hooks on specific modules; record layer names and model revision; validate methods on known behaviors first.

## Failure modes

Comparing perplexities across different tokenizers; evaluating with different prompt templates across models; contamination; forgetting unnoticed because only domain metrics were tracked.

## Related skills

fine-tuning, post-training-alignment, model-evaluation, gpu-memory-optimization, distributed-training.
