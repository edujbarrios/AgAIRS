# Example: optimize PyTorch once, reuse the profile

**User:** "Find a good PyTorch configuration for my GPU (20 minutes max), then use it for all CNN experiments."

**Agent process**

1. Reads `STATE.md` and `configs/training/` — no profile for this workload class. Activates `training-profiling` and `pytorch-precision-and-backends`.
2. Reads `HARDWARE_PROFILE.md`: GPU `<model>`, compute capability `<x.y>`, PyTorch `<version>` with CUDA `<build>`.
3. Records the budget (20 min) in the resource budget file.
4. Baseline C0 (FP32, no compile, 4 workers): measures step time on real data and on a synthetic batch → classifies the bottleneck.
5. Chooses candidates appropriate to the hardware (e.g. BF16 only if `torch.cuda.is_bf16_supported()` is true; otherwise FP16 + GradScaler), channels-last, `cudnn.benchmark`, workers 4 vs. 8, optional `torch.compile`.
6. Runs warm-up + measured steps for each; profiles the top candidate briefly.
7. Checks a short loss trajectory against the FP32 baseline.
8. Writes `PYTORCH_OPTIMIZATION_REPORT.md` (all candidates, including rejected ones) and `configs/training/cnn-<gpu>.yaml` with status `validated` (throughput and stability) and the note "convergence not assessed".
9. Updates `STATE.md` → *Validated training profiles*.

**Next session:** user asks for a new CNN experiment. The agent finds the profile, checks revalidation conditions (same GPU, same PyTorch minor version, similar input size), reuses it, and cites it in the experiment config — no re-profiling.

**When revalidation triggers:** PyTorch upgraded → profile marked `revalidation-required`; agent re-runs only the measurements needed.
