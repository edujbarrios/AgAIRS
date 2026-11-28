---
name: pytorch-dataloader-optimization
description: Diagnoses and tunes PyTorch input-pipeline throughput — batch size interplay, num_workers, pin_memory, persistent_workers, prefetch_factor, multiprocessing start methods, non-blocking transfers, caching, storage and decode bottlenecks, augmentation cost, collation and streaming — with operating-system-specific limitations. Use when GPUs are underutilized, data loading is slow, or a DataLoader must be configured for a new machine.
license: Apache-2.0
metadata:
  family: pytorch-performance
  version: "0.1.0"
---

# DataLoader optimization

## Activation

Low GPU utilization; step time dominated by waiting for data; first configuration on new hardware or storage.

## Diagnose first

1. Measure **data time** vs. **compute time** per step (time between batches arriving vs. forward/backward/optimizer; synchronize before reading CUDA timings).
2. Compare step time with a **synthetic in-memory batch** of the same shape: if much faster, the input pipeline is the bottleneck.
3. Locate the stage: storage read (cold vs. warm cache; network storage), decode (JPEG/video/audio), augmentation (CPU-heavy transforms), collation, host→device transfer.
4. Watch CPU utilization and RAM per worker.

## Settings to investigate

| Setting | Guidance |
|---|---|
| `num_workers` | Start around min(physical cores available to the job, a small multiple of GPUs) and measure a few values (e.g. 0, 2, 4, 8). More is not always better: RAM, contention and startup cost grow. |
| `pin_memory=True` | Usually helps CUDA host→device copies; combine with `.to(device, non_blocking=True)`. Not relevant on CPU-only. |
| `persistent_workers=True` | Avoids worker restart each epoch (requires `num_workers > 0`); helps with short epochs or heavy worker init. |
| `prefetch_factor` | Batches prefetched per worker (only with `num_workers > 0`); raise if bursts of slow samples; costs RAM. |
| `batch_size` | Larger batches amortize overhead but change optimization; coordinate with hyperparameters (effective batch). |
| `collate_fn` | Avoid Python-heavy per-sample work; pad efficiently; bucket by length for sequences. |
| Caching | Pre-decode or resize into a versioned cache when decode dominates and storage allows; or cache in RAM for small datasets. |
| GPU augmentation | Move heavy augmentation to GPU (batched) when CPU-bound. |
| Streaming | `IterableDataset` / sharded formats (WebDataset, Parquet row groups, HF streaming) for data larger than storage or memory. |

## Operating-system limitations

- **Windows and macOS** default to the `spawn` start method: the dataset and transforms must be picklable and defined in importable modules (not only in a notebook cell); scripts need `if __name__ == "__main__":` guards. Worker startup is slower — `persistent_workers` matters more.
- **Linux** uses `fork` by default; large Python objects in the dataset may be duplicated through copy-on-access refcount changes — store data in NumPy arrays or memory maps rather than lists of Python objects.
- Containers may have small shared memory (`/dev/shm`); worker crashes with bus errors suggest increasing it or reducing prefetch.
- Respect CPU quotas in shared/HPC environments (`os.sched_getaffinity` on Linux shows usable cores).

## Reproducibility

Use `worker_init_fn` and a seeded `generator` for shuffling; record worker count (augmentation randomness may depend on it).

## Outputs

DataLoader section of the training profile: chosen values, measured data vs. compute time, conditions for revalidation (new storage, new dataset format, different CPU).

## Failure modes

Maximizing workers until RAM swaps; measuring the first epoch only (cold cache); notebook-defined datasets failing under `spawn`; identical augmentations across workers.

## Related skills

data-pipelines, training-profiling, hardware-environments. Protocol: [protocols/pytorch-training-configuration.md](../../../protocols/pytorch-training-configuration.md).
