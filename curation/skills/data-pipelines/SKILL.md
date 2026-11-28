---
name: data-pipelines
description: Designs preprocessing, transformation, augmentation, synthetic data, multimodal alignment and custom PyTorch Dataset/DataLoader implementations with lazy loading, streaming and memory-efficient processing, without copying or altering original data. Use when turning raw data into model-ready batches or building a custom Dataset class. For DataLoader throughput tuning, use pytorch-dataloader-optimization.
license: Apache-2.0
metadata:
  family: data-engineering
  version: "0.1.0"
---

# Data pipelines

## Activation

Preprocessing, augmentation, custom `Dataset`/`IterableDataset`, collate functions, multimodal pairing, streaming large data.

## Principles

- **Originals stay untouched.** Read from source; cache derivatives under the project (`datasets/cache/`) with a version name.
- **Deterministic preprocessing** (fit on train) is separate from **stochastic augmentation** (train-time only).
- **Lazy by default:** store paths/indices, load per item. Materialize caches only when profiling shows I/O or decode is the bottleneck.
- **One implementation:** dataset and transform code lives in `src/data/`, imported by notebooks.

## Design steps

1. Define the item contract: what `__getitem__` returns (dict with named tensors and metadata like `id`), dtypes, shapes.
2. Choose map-style (`Dataset`, random access) vs. iterable (`IterableDataset`, streaming/shards; handle worker sharding explicitly with `get_worker_info()`).
3. Implement transforms as composable, parameterized callables; record parameters in the experiment config.
4. Write a collate function for variable-length data (padding + masks; or bucketing by length).
5. Validate: iterate a few batches, check shapes/dtypes/value ranges, visualize augmented samples, verify label alignment after geometric transforms (boxes, masks, keypoints must transform with the image).

## Modality notes

- **Images:** handle EXIF orientation, channel order, 16-bit inputs; normalize with train statistics or the pretrained model's documented statistics.
- **Text:** use the tokenizer matching the model; record its revision; truncation/padding side; packing strategy for LMs.
- **Audio:** resample consistently; fixed-length crops vs. padding; feature extraction (log-mel) parameters recorded.
- **Video:** decode cost dominates — sample frames, decode on workers, consider pre-extracted frames as a versioned cache.
- **Tabular:** pipelines (imputation, encoding, scaling) fitted on train only; keep categorical vocabularies.
- **Multimodal:** pair by stable IDs, verify alignment (timestamps, captions to images), track missing modalities explicitly.

## Synthetic data

Label synthetic samples as synthetic in metadata; never mix them into validation/test without explicit design; record the generator and its version; watch for distribution collapse and evaluation contamination.

## Memory efficiency

Memory-map arrays (`np.load(mmap_mode="r")`, HDF5/Zarr chunks); avoid holding Python lists of large objects in the dataset (copy-on-access with forked workers inflates memory); store compact dtypes.

## Outputs

`src/data/` modules, documented transforms, sample-visualization figure, entry in `REUSABLE_UTILITIES.md`.

## Failure modes

Augmenting validation data; misaligned masks after flips; tokenizer mismatch; per-worker identical random augmentation (seed workers via `worker_init_fn` or generator).

## Related skills

pytorch-dataloader-optimization, dataset-splitting-and-versioning, reusable-research-code.
