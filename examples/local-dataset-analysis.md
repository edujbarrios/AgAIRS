# Example: local dataset analysis

> Instructional walkthrough. No real data or results.

**Objective.** Understand an unfamiliar dataset on a NAS without copying or modifying it, and decide whether it is usable.

```text
Use the dataset-intelligence profile in plan mode. Analyze /mnt/nas/microscopy
read-only. Do not copy, convert or upload anything. Tell me for every finding
whether it comes from a full scan or a sample.
```

| | |
|---|---|
| Profile · mode | dataset-intelligence · plan |
| Skills | `dataset-discovery`, `dataset-profiling`, `dataset-splitting-and-versioning`, `scientific-visualization` |
| Permissions | read access to `/mnt/nas/microscopy`; write access to the project for manifests and reports |

**Stages.** Confirm the authorized root → metadata-only inventory (counts, sizes, extensions) → identify formats by signature → sample content reads → parse small annotation files fully → look for group identifiers (e.g. specimen ID) and existing splits → check cross-split overlap → write manifest, draft data card and profiling notes.

**Artifacts.** `datasets/manifests/microscopy.yaml`, `DATASET_CARD.md` (draft), profiling notebook (status `AUTHORED — NOT EXECUTED` until run), issue list.

**Resources.** NAS reads are slow: metadata pass first, then a stratified sample; state sample size and method.

**Validation criteria.** Every statistic states coverage; counts reconcile with the inventory; corrupted files are listed, not silently dropped.

**Failure modes.** Recursive scan of a huge share; trusting file extensions; loading untrusted pickles; printing sensitive content.

**Follow-up prompts.**

```text
Propose a group-aware split by specimen and write the split manifests.
Profile the full annotation file and list images without labels.
```
