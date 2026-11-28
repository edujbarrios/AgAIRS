# Illustrative research project layout

This is a template for **consuming research projects**. Do not create these directories or any code inside AgAIRS. Scale to need: a small experiment may need only `notebooks/`, a `src/utils.py` and `STATE.md`.

```text
research-project/
├── AGENTS.md                 pointer to AgAIRS AGENTS.md + project notes
├── STATE.md                  persistent research state
├── configs/
│   ├── hardware/             HARDWARE_PROFILE.md
│   ├── training/             validated training profiles (YAML + Markdown)
│   └── experiments/          one config per experiment
├── datasets/
│   └── manifests/            dataset manifests, split ID lists, fingerprints (not the data)
├── notebooks/                thin narrative notebooks importing from src/
├── src/
│   ├── data/                 datasets, transforms, loaders
│   ├── models/               architectures and components
│   ├── training/             train/eval steps, callbacks
│   ├── evaluation/           metrics, evaluation runners
│   ├── visualization/        shared plotting + style
│   └── utils/                device, seeding, config, checkpoints, logging
├── macros/                   optional reusable macros (e.g. Lispyn .hy files)
├── experiments/              per-run metadata and metric histories
├── checkpoints/              model checkpoints (often git-ignored)
├── results/                  evaluation outputs, tables
├── figures/                  exported figures by experiment
└── reports/                  plans, comparisons, final report
```

Guidelines:

- Original datasets stay where they are; manifests point to them.
- Large artifacts (checkpoints, caches) are excluded from version control or tracked with a data-versioning tool.
- Multiple related experiments share `src/` instead of duplicating code.
