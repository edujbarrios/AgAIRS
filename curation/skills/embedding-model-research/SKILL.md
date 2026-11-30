---
name: embedding-model-research
description: "Train, adapt and benchmark embedding representations for semantic search, similarity or retrieval. Use for embedding objectives and retrieval ranking rather than full RAG generation."
license: Apache-2.0
metadata:
  family: llm
  version: "0.1.0"
---

# embedding-model-research

## Activation

Train, adapt and benchmark embedding representations for semantic search, similarity or retrieval. Use for embedding objectives and retrieval ranking rather than full RAG generation.

## Method

1. Define query/document modality and relevance judgments; split by source/entity/time as appropriate to prevent duplicate leakage.
2. Establish lexical and pretrained embedding baselines; choose normalization, similarity, pooling and dimension with explicit rationale.
3. Construct positives and negatives, check false negatives and in-batch assumptions; compare contrastive objectives and hard-negative mining under matched budgets.
4. Evaluate recall@k, MRR, nDCG or task-appropriate similarity metrics with fixed candidate pools; report exact versus approximate search separately.
5. Inspect embedding norms, collapse, domain shift, index memory and latency; version encoder and index together.

## Outputs and validation

Embedding training plan, relevance split, ranking metrics and index compatibility. Avoid tuning on test queries or comparing different candidate sets. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[self-supervised-learning](../self-supervised-learning/SKILL.md), [retrieval-augmented-generation](../retrieval-augmented-generation/SKILL.md), [model-evaluation](../model-evaluation/SKILL.md).
