# Review mode

**Purpose.** Audit existing research: notebooks, experiment configurations, code duplication, data leakage, methodology, reproducibility, unsupported claims and training stability; propose improvements.

**Read-only by default.** The agent writes only a review report (e.g. `reports/REVIEW_<date>.md`). Changing code, notebooks or configs requires the user's explicit authorization, after which the agent switches to [experiment mode](experiment.md) for the fixes.

**Checklist (apply what is relevant).**

| Area | Questions | Skill |
|---|---|---|
| Leakage | shared groups or duplicates across splits? preprocessing fitted on all data? temporal leakage? | dataset-profiling, dataset-splitting-and-versioning |
| Evaluation | baseline present? test set used once? metric implementation consistent? | model-evaluation |
| Statistics | replication unit named? enough seeds? CIs? multiplicity? | statistical-analysis |
| Claims | every number traceable to an artifact? labels MEASURED/ESTIMATED/HYPOTHESIS? | scientific-reporting |
| Notebooks | clean-kernel executable? hidden state? duplicated loops or plots? honest status? | notebook-quality-audit |
| Code | duplicated utilities? hidden parameters? | research-code-refactoring |
| Configuration | profile cited and compatible? unsupported settings? | training-profiling |
| Stability | NaNs, spikes, scaler skips, divergence in logs? | training-stability-debugging, training-curves |
| Reproducibility | seeds, versions, fingerprints, revisions recorded? | reproducibility |

**Finding format.** ID · severity (blocking / major / minor) · location · evidence · recommendation. Observations are separated from suspected causes.

**Not allowed.** Executing notebooks or training to "check" them without authorization; correcting records silently.

**Stops when** the report is delivered.
