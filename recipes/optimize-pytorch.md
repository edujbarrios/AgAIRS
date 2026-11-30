# Optimize PyTorch

> Find the best observed PyTorch training configuration for this workload within an approved profiling budget; reuse a compatible profile if one exists.

**Profile:** [pytorch-performance](../profiles/pytorch-performance.md) · **Suggested mode:** [optimization](../modes/optimization.md)

**Inputs:** Hardware, workload, existing profiles, budget and primary optimization objective.

**Select skills as needed:** [hardware-environments](../curation/skills/hardware-environments/SKILL.md), [training-profiling](../curation/skills/training-profiling/SKILL.md), [pytorch-precision-and-backends](../curation/skills/pytorch-precision-and-backends/SKILL.md), [pytorch-dataloader-optimization](../curation/skills/pytorch-dataloader-optimization/SKILL.md), [gpu-memory-optimization](../curation/skills/gpu-memory-optimization/SKILL.md).

**Route:** Check profile compatibility; choose conservative baseline; compare few candidates at equal workload; restore comparable model/optimizer state; record throughput, memory and stability.

**Protocols:** [pytorch-training-configuration.md](../protocols/pytorch-training-configuration.md).

**Expected artifacts:** Profile and profiling report, measured or explicitly unvalidated.

**Completion checks:** Warm-up/synchronization; real metrics; precision and batch semantics accounted for.

A recipe is a task-level routing card, not a permission grant or executable workflow. Read canonical instructions, select the smallest skill set, and obtain approval before writes or execution where required. Report unexecuted checks as NOT DONE.
