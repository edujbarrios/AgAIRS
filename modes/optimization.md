# Optimization mode

**Purpose.** Improve how training or inference runs: PyTorch configuration, DataLoader throughput, GPU memory, numerical stability, inference throughput, architecture efficiency — and, as a separate activity, hyperparameters.

**Two separate tracks.**

| Track | Optimizes | Evidence | Skills |
|---|---|---|---|
| Systems | throughput, memory, stability of the *same* computation | profiling measurements | training-profiling, pytorch-precision-and-backends, pytorch-dataloader-optimization, gpu-memory-optimization, distributed-training |
| Scientific | model quality | validation metrics with seeds | hyperparameter-optimization, neural-architecture-search |

Run the systems track first and freeze its result as a training profile; then the scientific track uses that profile unchanged. Never mix them in one search.

**Preconditions.** Authorization and a bounded budget for profiling or search.

**Steps.**
1. Check for a reusable validated profile ([training strategies](../profiles/training/README.md)); reuse if compatible.
2. Inspect hardware, software versions and concurrent resource usage.
3. Measure a conservative baseline; classify the bottleneck.
4. Test a small candidate set; compare from identical starting state.
5. Record all candidates, including rejected ones, and the selected profile with its status.

**Not allowed.** Claiming convergence or generalization from short profiling runs; enabling unsupported settings; exceeding the profiling budget.

**Outputs.** `PYTORCH_OPTIMIZATION_REPORT.md`, training profile, or HPO trial log.

**Stops when** the bottleneck is resolved, gains fall below the agreed threshold, or the budget is spent.
