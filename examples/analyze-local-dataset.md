# Example: analyze a local dataset

**User:** "Analyze the datasets in `/mnt/nas/microscopy` (read-only). Don't copy anything."

**Agent process**

1. Reads `STATE.md`; confirms `/mnt/nas/microscopy` is an authorized read-only root. Activates `dataset-discovery`, then `dataset-profiling`.
2. Notes the location is NAS storage → plans a metadata-only inventory first, then a sampled content inspection.
3. Inventory (metadata): counts and sizes by extension and top-level folder. Finds `.tif` images, `.json` files and a `README`.
4. Identifies formats by signature: 16-bit multi-page TIFF; JSON in COCO structure.
5. Reads the README: licence and acquisition notes recorded in the draft data card.
6. Samples `<N>` images (stratified by folder) to measure size/bit-depth distribution — reports this as **sampled**.
7. Parses the full annotation JSON (small) — **full** coverage: class counts, boxes outside image bounds, images without annotations.
8. Finds a `specimen_id` field → flags group-aware splitting requirement; checks existing `train/` and `val/` folders for shared specimens.
9. Computes perceptual hashes on the sample to estimate near-duplicates; states this is a sample-based estimate.
10. Writes `datasets/manifests/microscopy.yaml`, `DATASET_CARD.md` (draft), a profiling notebook using shared plotting utilities, and updates `STATE.md`.

**Agent report (shape)**

- Inventory: `<counts>` (full metadata scan).
- Formats: 16-bit TIFF, COCO JSON.
- Quality: `<findings>` — coverage stated per item.
- Blocking issue: existing splits share `<k>` specimens (MEASURED from full annotation scan) → propose a group-aware re-split as a new version.
- Nothing was modified, copied or uploaded.
