---
name: dataset-annotation
description: Plans and executes dataset labeling — manual, model-assisted, automatic and semi-automatic annotation, active learning, weak supervision, pseudo-labeling, confidence-based human review, label-noise detection, inter-annotator agreement and annotation provenance — for classification, boxes, masks, keypoints, OCR, captions, VQA, NER, transcription, video and multimodal conversations. Use when data is unlabeled, partially labeled or suspected to be mislabeled.
license: Apache-2.0
metadata:
  family: dataset-annotation
  version: "0.1.0"
---

# Dataset annotation

## Activation

Unlabeled or partially labeled data; label quality concerns; building an annotation workflow.

## Rules

- **Never overwrite original labels.** Write annotations to a new, versioned file/table.
- **Generated labels are not ground truth.** Mark every label with its source and keep this distinction in training, evaluation and reports.
- **Private data stays local by default:** prefer locally run models for pre-annotation; using a remote API requires explicit authorization.
- Validation and test labels used for final evaluation should be human-verified where feasible.

## Provenance record (per label)

`item_id, label, label_type, source (human|model|rule|import), annotator_or_model_id, model_version, prompt_or_config_hash, confidence (if available), review_status (unreviewed|accepted|corrected|rejected), reviewer, timestamp`.

## Choosing an approach

| Situation | Approach |
|---|---|
| Few items, high stakes | manual annotation with guidelines and double annotation on a subset |
| Strong pretrained model exists for the label type | model-assisted pre-labeling + human review |
| Many items, limited review budget | confidence-based review: humans check low-confidence or disagreement cases |
| Expensive labels, iterative training | active learning (uncertainty, diversity or hybrid sampling) |
| Heuristics or metadata available | weak supervision (labeling functions combined by a label model) |
| Small labeled + large unlabeled set | pseudo-labeling with confidence threshold, validated on held-out human labels |

Candidate local tools for pre-annotation vary by label type (e.g. open-vocabulary detectors, promptable segmentation models, OCR engines, speech recognition models, local VLMs). Select based on what is installed or available locally, and record model identity and version. Verify licences.

## Method

1. Write annotation guidelines (classes with definitions and edge cases) — [templates/ANNOTATION_PLAN.md](../../../templates/ANNOTATION_PLAN.md).
2. Pilot on a small set; measure agreement; refine guidelines.
3. Produce labels with provenance.
4. Review according to the plan; reconcile disagreements (adjudication or majority with recorded rules).
5. Validate: agreement metrics, label-noise detection, spot checks with visualization.
6. Version the annotation set; update the data card.

## Quality measurement

- **Agreement:** Cohen's κ (2 annotators), Fleiss' κ or Krippendorff's α (many/missing), IoU agreement for boxes/masks, word error rate between transcriptions.
- **Label noise:** disagreement with cross-validated model predictions (confident-learning style), loss-based ranking, duplicate items with conflicting labels.
- **Auto-label accuracy:** measured against a human-labeled audit sample, reported with a confidence interval.

## Format notes

Boxes: be explicit about format (`xywh` absolute for COCO, normalized `cxcywh` for YOLO, `xyxy` for VOC). Masks: RLE vs. polygons vs. PNG; class-index vs. instance masks. NER: character offsets vs. token BIO tags (tokenizer-dependent).

## Failure modes

Evaluating a model on labels produced by a similar model (inflated metrics); threshold tuned on the test set; annotator drift over time; losing provenance when merging files.

## Related skills

dataset-profiling, vlm-multimodal, computer-vision, model-evaluation. Protocol: [protocols/dataset-annotation.md](../../../protocols/dataset-annotation.md).
