# Profile: computer-vision

**Purpose.** Image or video recognition, detection, segmentation, keypoints, OCR and medical/scientific imaging.

**Activate when** inputs are images or video and targets are vision-only. For image-text models use [vlm-research](vlm-research.md).

| | Skills |
|---|---|
| Core | `computer-vision`, `dataset-discovery`, `dataset-profiling`, `dataset-splitting-and-versioning`, `data-pipelines`, `training-profiling`, `training-curves`, `model-evaluation` |
| Optional | `video-understanding`, `dataset-annotation`, `neural-architecture-design`, `training-from-scratch`, `fine-tuning`, `self-supervised-learning`, `pytorch-dataloader-optimization`, `gpu-memory-optimization`, `model-compression`, `model-export-and-inference`, `benchmarking-and-ablation`, `experiment-comparison` |

**Protocols.** [dataset-exploration-and-validation](../protocols/dataset-exploration-and-validation.md), [model-training §B](../protocols/model-training.md), [pytorch-training-configuration](../protocols/pytorch-training-configuration.md), [evaluation-ablation-and-comparison](../protocols/evaluation-ablation-and-comparison.md).

**External tools (optional).** PyTorch + torchvision, Pillow/OpenCV, pycocotools for COCO metrics, Matplotlib.

**Expected artifacts.** Dataset card and split manifests; training profile; experiment records; training curves; confusion matrices or mAP/mIoU tables; error-analysis grids.

**Hardware.** Decode and augmentation are frequent CPU bottlenecks; channels-last and mixed precision are candidates to profile on tensor-core GPUs. 3D volumes need memory planning.

**Datasets.** Check EXIF orientation, bit depth, near-duplicate frames and group identifiers (patient, scene, camera). Box/mask formats must be explicit.

**Reproducibility.** Record resize/crop policy, normalization statistics, augmentation parameters and evaluation resolution.

**Metrics.** Accuracy / macro-F1 / top-k; COCO mAP@[.5:.95]; mIoU / Dice; OKS-AP; CER/WER for OCR.

**Security.** Medical images (DICOM) contain identifiers; do not render sensitive samples in shared reports.

**Completion.** Baseline and candidate evaluated under identical splits and profile, with uncertainty, error analysis and limitations recorded.
