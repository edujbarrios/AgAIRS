# Metric selection

Define metric and aggregation before training: macro/micro classification scores, detection AP protocol, segmentation IoU/Dice with ignored labels, regression error with units, retrieval recall@k/nDCG and calibration proper scores. Specify positive class, threshold-selection split, group weighting and uncertainty. Compare only identical metric definitions.

## Load next, only as needed

- [model-evaluation](../curation/skills/model-evaluation/SKILL.md)
- [statistical-analysis](../curation/skills/statistical-analysis/SKILL.md)
- [model-uncertainty](../curation/skills/model-uncertainty/SKILL.md)
- [out-of-distribution-detection](../curation/skills/out-of-distribution-detection/SKILL.md)

External reading starting point: https://scikit-learn.org/stable/modules/model_evaluation.html (verify installed version and current documentation before using; not a new dependency or verified integration).
