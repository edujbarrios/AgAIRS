# Train a custom CNN

> Design a CNN for my local images, validate shapes and gradients, reuse a compatible PyTorch profile, and ask before training.

**Profile:** [computer-vision](../profiles/computer-vision.md) · **Suggested mode:** [experiment](../modes/experiment.md)

**Inputs:** Authorized image root; split and metric; input resolution; compute budget.

**Select skills as needed:** [dataset-profiling](../curation/skills/dataset-profiling/SKILL.md), [neural-architecture-design](../curation/skills/neural-architecture-design/SKILL.md), [training-from-scratch](../curation/skills/training-from-scratch/SKILL.md), [training-profiling](../curation/skills/training-profiling/SKILL.md), [training-curves](../curation/skills/training-curves/SKILL.md).

**Route:** Inspect split/labels; choose simple CNN baseline; define architecture; smoke-test with approval; profile only if necessary; train and compare on validation.

**Protocols:** [architecture-design-and-search.md](../protocols/architecture-design-and-search.md), [model-training.md](../protocols/model-training.md).

**Expected artifacts:** Architecture note, config, notebook, logs, curves and comparison.

**Completion checks:** Finite loss/gradients; source-independent split; fair comparison; final test untouched.

A recipe is a task-level routing card, not a permission grant or executable workflow. Read canonical instructions, select the smallest skill set, and obtain approval before writes or execution where required. Report unexecuted checks as NOT DONE.
