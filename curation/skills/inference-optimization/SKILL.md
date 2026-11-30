---
name: inference-optimization
description: "Profile and optimize measured inference latency, throughput and memory under target workload constraints; distinct from export and training profiling."
license: Apache-2.0
metadata:
  family: pytorch-performance
  version: "0.1.0"
---

# inference-optimization

## Activation

Profile and optimize measured inference latency, throughput and memory under target workload constraints; distinct from export and training profiling.

## Method

1. Define target runtime, device, batch/concurrency, input-length distribution, quality tolerance and baseline.
2. Measure warm/cold latency, percentiles, throughput, peak memory and for autoregressive models prefill/time-to-first-token and decode rate separately; synchronize device appropriately.
3. Investigate batching, cache, precision, attention, compilation or quantization only when supported; include compilation/setup costs and concurrent resource usage.
4. Compare candidates at equivalent inputs and quality thresholds; test numerical equivalence or task metrics on independent examples.
5. Report Pareto tradeoffs and validated workload-specific settings, with revalidation conditions and no universal speed claims.

## Outputs and validation

Inference profile and measured comparison, or unvalidated plan. Verify actual hardware, quality and latency definitions. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[model-export-and-inference](../model-export-and-inference/SKILL.md), [model-compression](../model-compression/SKILL.md), [training-profiling](../training-profiling/SKILL.md).
