# Automatically label images

> Propose model-assisted labeling for my local images; preserve originals and ground truth and ask before inference.

**Profile:** [dataset-intelligence](../profiles/dataset-intelligence.md) · **Suggested mode:** [experiment](../modes/experiment.md)

**Inputs:** Authorized image paths, label taxonomy, local model, review policy.

**Select skills as needed:** [dataset-discovery](../curation/skills/dataset-discovery/SKILL.md), [dataset-annotation](../curation/skills/dataset-annotation/SKILL.md), [model-inspection](../curation/skills/model-inspection/SKILL.md), [vlm-multimodal](../curation/skills/vlm-multimodal/SKILL.md).

**Route:** Define annotation schema and gold subset; inspect model; generate proposals only with permission; route uncertain examples to review; audit label quality.

**Protocols:** [dataset-annotation.md](../protocols/dataset-annotation.md).

**Expected artifacts:** Separate annotation manifest, provenance and review queue.

**Completion checks:** Original labels unchanged; confidence is not correctness; independent review sample.

A recipe is a task-level routing card, not a permission grant or executable workflow. Read canonical instructions, select the smallest skill set, and obtain approval before writes or execution where required. Report unexecuted checks as NOT DONE.
