# Analyze an unknown dataset

> Inspect this authorized dataset read-only; identify format, schema, modality, split and quality risks; report sampling.

**Profile:** [dataset-intelligence](../profiles/dataset-intelligence.md) · **Suggested mode:** [plan](../modes/plan.md)

**Inputs:** Authorized dataset root, access mode, scan limits.

**Select skills as needed:** [dataset-discovery](../curation/skills/dataset-discovery/SKILL.md), [dataset-profiling](../curation/skills/dataset-profiling/SKILL.md), [dataset-splitting-and-versioning](../curation/skills/dataset-splitting-and-versioning/SKILL.md).

**Route:** Inventory metadata; sample safely; infer structure and pairing; check leakage indicators and labels; propose split/manifest.

**Protocols:** [dataset-exploration-and-validation.md](../protocols/dataset-exploration-and-validation.md).

**Expected artifacts:** Inventory, dataset card, quality report.

**Completion checks:** No source changes; explicit sample versus full coverage; no unapproved paths.

A recipe is a task-level routing card, not a permission grant or executable workflow. Read canonical instructions, select the smallest skill set, and obtain approval before writes or execution where required. Report unexecuted checks as NOT DONE.
