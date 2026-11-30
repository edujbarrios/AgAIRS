# Diagnose overfitting

> Analyze real train/validation curves and data splits; distinguish observations from causes; recommend controlled tests.

**Profile:** [deep-learning](../profiles/deep-learning.md) · **Suggested mode:** [review](../modes/review.md)

**Inputs:** Raw histories, metric definitions, split and config.

**Select skills as needed:** [training-curves](../curation/skills/training-curves/SKILL.md), [training-stability-debugging](../curation/skills/training-stability-debugging/SKILL.md), [dataset-splitting-and-versioning](../curation/skills/dataset-splitting-and-versioning/SKILL.md), [experiment-prioritization](../curation/skills/experiment-prioritization/SKILL.md).

**Route:** Check metric alignment and split integrity; identify generalization gap; inspect regularization/data/model hypotheses; rank one-variable tests.

**Protocols:** [visualization-and-training-curves.md](../protocols/visualization-and-training-curves.md), [evaluation-ablation-and-comparison.md](../protocols/evaluation-ablation-and-comparison.md).

**Expected artifacts:** Curve report, hypotheses and prioritized experiments.

**Completion checks:** No causal claims from curves alone; no test-driven selection.

A recipe is a task-level routing card, not a permission grant or executable workflow. Read canonical instructions, select the smallest skill set, and obtain approval before writes or execution where required. Report unexecuted checks as NOT DONE.
