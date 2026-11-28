# Example: automatic dataset labeling

> Instructional walkthrough. No real data or results.

**Objective.** Pre-label unlabeled images with a locally available model, route uncertain cases to human review, and measure label quality.

```text
Use the dataset-intelligence profile. Pre-annotate the images in /data/unlabeled
with a model that is already installed locally. Never overwrite existing labels.
Write labels with provenance to a new file and propose a review queue for
low-confidence items. Ask before running inference.
```

| | |
|---|---|
| Profile · mode | dataset-intelligence · plan → experiment |
| Skills | `dataset-annotation`, `dataset-discovery`, `vlm-multimodal`, `statistical-analysis` |
| Permissions | read data; run local inference (authorized budget); write annotation files in the project; no remote APIs |

**Stages.** Annotation plan (label schema, edge cases, thresholds) → pilot on a diverse subset with human check → production pre-labeling with provenance (model, version, confidence) → confidence-based review queue → audit sample with human labels → quality estimate with confidence interval → versioned annotation set and updated data card.

**Artifacts.** `ANNOTATION_PLAN.md`, `annotations/v1.jsonl` with provenance fields, review queue, quality report.

**Resources.** Batch inference on local hardware; estimate time on a small batch before the full run; if the agent's own model shares the GPU, see [local-agent-shared-gpu](../profiles/training/local-agent-shared-gpu.md).

**Validation criteria.** Original labels untouched; every label has source and review status; auto-label accuracy measured against human labels, reported with uncertainty.

**Failure modes.** Evaluating a model on labels made by a similar model; thresholds tuned on the test set; losing provenance when merging files.

**Follow-up prompts.**

```text
Show the confusion between auto-labels and the human audit sample.
Use active learning to pick the next 200 images for manual labeling.
```
