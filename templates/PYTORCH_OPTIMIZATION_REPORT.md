# PyTorch optimization report — <workload> on <machine>

- Date / agent: <…>
- Authorization and profiling budget: <…> · Budget used: <measured>
- Existing profiles checked: <list; why not reusable>

## Environment
<link to HARDWARE_PROFILE.md; versions>

## Bottleneck analysis
| Measurement | Value (MEASURED) | Method |
|---|---|---|
| step time (real data) | | |
| step time (synthetic batch) | | |
| data-loading time per step | | |
| forward / backward / optimizer | | |
| GPU utilization | | |
| peak memory allocated / reserved | | |

Classification: data-bound | compute-bound | memory-bound | overhead-bound

## Candidates
| ID | Settings changed vs. baseline | Throughput (median ± spread) | Peak mem | Compile overhead | Stability | Notes |
|---|---|---|---|---|---|---|
| C0 | baseline | | | | | |

## Selected configuration
<ID; why; trade-offs (e.g. determinism)>

## Not tested / unvalidated
<…>

## Comparability notes
<numerical changes vs. previous runs>

## Resulting profile
`configs/training/<name>.yaml` (status: …)
