# Strategy: low-resource

**Primary objective.** Make research feasible on CPU-only machines, laptops, small GPUs or Apple Silicon.

**Suitable hardware.** CPU; integrated or small GPUs; MPS.
**Suitable workloads.** Classical ML, small networks, frozen-feature approaches, PEFT on small models, debugging.

**Candidate settings.**
- Prefer approaches that need less compute: classical baselines, linear probes on frozen features, smaller models, lower resolution or shorter sequences (record as deviations).
- CPU: set intra-op threads to available physical cores; avoid oversubscription with DataLoader workers; BF16 autocast only if the CPU supports it.
- MPS: FP32 baseline; mixed precision only if the installed version supports it on MPS; watch for CPU fallbacks; unified memory is shared with the system.
- Gradient accumulation for effective batch; checkpoint frequently.

**Compatibility checks.** Op support on MPS; thread quotas in containers; RAM limits.

**Profiling metrics.** Samples/s, RAM peak, CPU utilization, time per epoch.

**Trade-offs.** Smaller models or inputs change the research question; say so.

**Scientific implications.** Results from scaled-down settings may not transfer; label them.

**Failure conditions.** Swapping; time budget infeasible; unsupported ops.

**Revalidation conditions.** Hardware change; workload scale change.
