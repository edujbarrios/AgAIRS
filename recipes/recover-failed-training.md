# Recover interrupted training

> Inspect my failed run and checkpoints; determine whether it can resume without changing its scientific meaning.

**Profile:** [deep-learning](../profiles/deep-learning.md) · **Suggested mode:** [review](../modes/review.md)

**Inputs:** Run log, checkpoint paths, versions and authorized files.

**Select skills as needed:** [checkpoint-and-resume](../curation/skills/checkpoint-and-resume/SKILL.md), [experiment-tracking](../curation/skills/experiment-tracking/SKILL.md), [training-stability-debugging](../curation/skills/training-stability-debugging/SKILL.md).

**Route:** Classify failure; verify checkpoint state and compatibility; inspect counters and logs; propose recovery; validate a resume only when approved.

**Protocols:** [model-training.md](../protocols/model-training.md), [reproducibility.md](../protocols/reproducibility.md).

**Expected artifacts:** Recovery plan, checkpoint manifest and evidence.

**Completion checks:** Never overwrite last valid checkpoint; restore optimizer/scheduler where possible; record changed conditions.

A recipe is a task-level routing card, not a permission grant or executable workflow. Read canonical instructions, select the smallest skill set, and obtain approval before writes or execution where required. Report unexecuted checks as NOT DONE.
