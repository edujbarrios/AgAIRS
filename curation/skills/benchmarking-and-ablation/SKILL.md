---
name: benchmarking-and-ablation
description: Designs benchmarks and ablation studies — controlled ablations isolating components, sensitivity analysis, benchmark suites with contamination checks, and inference and training efficiency benchmarking (latency, throughput, memory) with proper warm-up, synchronization and repetition. Use when measuring which components matter, comparing against published benchmarks, or measuring speed and memory.
license: Apache-2.0
metadata:
  family: benchmarking
  version: "0.1.0"
---

# Benchmarking and ablation studies

## Activation

"Which part of my method matters?", "how fast is it?", benchmark comparisons.

## Ablations

1. List components of the full method; define the reference (full model) and each ablated variant (remove/replace one component).
2. Keep everything else fixed: data, split, budget, seeds, training profile, tuning effort (or document re-tuning).
3. Run each variant with the same seeds (≥3 when effects are small).
4. Report a table: variant, Δ vs. full with CI, cost. Note interactions if a factorial design was used.
5. Template: [ABLATION_REPORT.md](../../../templates/ABLATION_REPORT.md).

## Sensitivity analysis

Vary one hyperparameter at a time around the chosen value (or use a global method); plot metric vs. value with variability; report the range where performance is stable.

## Benchmark suites

- Use official splits and evaluation scripts; record versions.
- Check contamination (training data overlap with benchmark items).
- Compare against baselines reproduced under the same conditions where possible; when citing published numbers, state they come from different conditions.

## Efficiency benchmarking

- Fix hardware, software versions, batch size, input shape, precision, and threads.
- Warm up; synchronize GPU before timing; repeat (≥ several runs) and report median and IQR.
- Latency (batch 1 and target batch), throughput (samples or tokens/s), peak memory, model size; energy only when measured with real instrumentation.
- Separate end-to-end (including preprocessing) from model-only timings.
- Template: [BENCHMARK_REPORT.md](../../../templates/BENCHMARK_REPORT.md).

## Failure modes

Ablating several components at once; re-tuning only the full model; timing without synchronization; including compilation in latency; comparing to numbers from a different hardware generation without saying so.

## Related skills

model-evaluation, statistical-analysis, experiment-comparison, training-profiling. Protocol: [protocols/evaluation-ablation-and-comparison.md](../../../protocols/evaluation-ablation-and-comparison.md).
