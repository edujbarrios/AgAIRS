# Protocol: dataset annotation

**Purpose.** Produce labels of known quality and provenance without altering original data or labels.

**Preconditions.** Dataset explored ([dataset exploration protocol](dataset-exploration-and-validation.md)); label schema agreed with the user; review capacity known.

**Relevant skills.** dataset-annotation, vlm-multimodal or computer-vision (for model-assisted labels), statistical-analysis, research-security.

**Required inputs.** Label definitions and edge cases; label types (classes, boxes, masks, keypoints, OCR, captions, VQA, NER, transcripts, video segments, conversations, custom); available local models; human review budget.

## Stages

1. **Plan** — fill [ANNOTATION_PLAN.md](../templates/ANNOTATION_PLAN.md): approach, tools, models, thresholds, review policy, storage format.
2. **Guidelines pilot** — annotate a small, diverse subset (manually or with model + human); measure agreement; refine guidelines.
3. **Production labeling** — manual, model-assisted, weak supervision or active learning per plan; write to new versioned files with full provenance per label.
4. **Review** — confidence-based or disagreement-based routing to humans; record review status.
5. **Validation** — audit sample with human labels; estimate auto-label accuracy with CI; agreement metrics; label-noise detection.
6. **Reconciliation** — adjudicate conflicts with recorded rules.
7. **Versioning** — fingerprint annotation set; update data card with label sources and quality.

## Decision criteria

- Use model pre-labeling only if pilot accuracy justifies the review savings.
- Final evaluation labels: human-verified where feasible; otherwise flagged as model-generated in all reports.

## Expected outputs

Annotation files with provenance, annotation plan, quality report, updated data card.

## Validation criteria

No original label overwritten; every label has source and review status; measured quality reported with uncertainty.

## Failure handling

Low agreement → revise guidelines before scaling; model drift or low confidence on a subgroup → route subgroup to manual annotation.

## Resource considerations

Batch inference for pre-labeling on local hardware; estimate time before running; ask before large runs.

## Security considerations

Private data stays local; remote annotation APIs or crowdsourcing require explicit authorization; anonymize where required.

## Completion criteria

Versioned annotation set meets the agreed quality threshold or the shortfall is documented.
