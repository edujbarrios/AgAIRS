# Example: neural architecture discovery

> Instructional walkthrough. No real data or results.

**Objective.** Investigate an architecture idea not covered by existing profiles — e.g. a new attention variant for long sequences — from literature to a controlled pilot.

```text
Use the custom-research profile in plan mode with deep context. I want to test
a linear-complexity attention variant for sequences of 16k tokens. Review prior
work, specify the mechanism mathematically, and design a pilot against
standard SDPA attention at matched parameters and compute.
```

| | |
|---|---|
| Profile · mode | custom-research · plan → experiment |
| Skills | `literature-review`, `mathematical-reasoning`, `neural-architecture-design`, `neural-architecture-search`, `benchmarking-and-ablation`, `statistical-analysis` |
| Permissions | network for literature (if authorized); later: small pilot training budget |

**Stages.** Literature note (primary sources only; unverified citations marked) → mathematical specification (shapes, equations, complexity) → reference implementation and naive equivalence test → gradcheck for custom autograd → validation checklist → matched-budget pilot vs. baseline → ablation of the new component → decision to scale or stop.

**Artifacts.** Literature note, design note, equivalence and gradient tests, pilot records, ablation report.

**Resources.** Long sequences: memory planning first; compare on the same hardware and precision.

**Validation criteria.** Equivalence with the naive reference within tolerance; matched budget stated (parameters, FLOPs or wall-clock); multiple seeds before claims.

**Failure modes.** Invented citations; comparing at unmatched budgets; claiming asymptotic advantages as wall-clock gains without measurement.

**Follow-up prompts.**

```text
Search a small space of head counts and feature dimensions within 4 GPU-hours.
Write the findings with evidence labels.
```
