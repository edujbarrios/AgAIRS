# Annotation plan — <dataset / task>

## Label schema
| Label | Definition | Edge cases | Examples |
|---|---|---|---|

## Annotation type and format
<classification | boxes (format) | masks (format) | keypoints | OCR | captions | VQA | NER (offsets/BIO) | transcription | video segments | conversations | custom>

## Approach
<manual | model-assisted | automatic | semi-automatic | active learning | weak supervision | pseudo-labeling>
- Models (local preferred): <name, version, licence>
- Confidence threshold / routing: <…>
- Human review policy: <which items, by whom>

## Provenance fields
`item_id, label, source, annotator_or_model_id, model_version, config_hash, confidence, review_status, reviewer, timestamp`

## Quality control
- Pilot size: <…> · Agreement metric and target: <…>
- Audit sample for auto-labels: <size, sampling> · Target accuracy: <…>
- Label-noise detection method: <…>
- Reconciliation rule: <…>

## Storage
<new versioned file path; originals untouched>

## Privacy and authorization
<local only | remote service authorized for …>
