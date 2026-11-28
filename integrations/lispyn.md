# Lispyn integration guidance

**Status:** optional. AgAIRS never requires Lispyn. Every abstraction below has a conventional Python alternative.

## Verification record

| Item | Value |
|---|---|
| Repository | [edujbarrios/lispyn](https://github.com/edujbarrios/lispyn) |
| Reviewed revision | `5d19e7a16fa7fda91ef9fe406e7104996c4b9b99` (2026-11-23) |
| Reviewed on | 2026-11-28 |
| Package version at that revision | `0.42.0a1` (classifier: Development Status 3 — Alpha) |
| Licence | Apache-2.0 (`pyproject.toml`, `LICENSE`) |
| Python | `>=3.10` |
| What was read | `README.md`, `supported_macros/README.md` (macro catalog), `pyproject.toml`, `src/lispyn/macros.hy` (macro definitions), parts of `src/lispyn/research_comparison.py` |
| Cross-check | The 89 macros documented in the catalog are exactly the 89 `defmacro` definitions in `src/lispyn/macros.hy` (name-by-name comparison) |
| Not done | Installing Lispyn, compiling or executing any macro, running its tests |

Re-verify when using a different revision: macro interfaces may change in alpha releases.

## What Lispyn is (verified)

- A Hy (Lisp-on-Python) macro layer for AI experiments and Jupyter notebooks. Its API is Hy macros that compose ordinary Python, pandas, PyTorch, Matplotlib and Jupyter.
- Macros are imported per form: `(require lispyn.macros [with-seed train-until report-run])`.
- Notebook code cells compile **independently**; each cell that uses a macro repeats its `require`.
- CLI (not macros): `lispyn new`, `build` (compile to an unexecuted `.ipynb`), `execute` (run and save the notebook), `run` (execute Hy directly), `parameters`, `sweep` (bounded, unexecuted parameter variants), `audit` (execution status and source hash), `export`, `gallery`, `compare`, `leaderboard`, `report`, `doctor`.
- Dependencies of the base install: `hy>=1.0,<2.0`, `nbformat`, `packaging`, `nbclient`, `ipykernel`, `matplotlib>=3.8`. Optional extras: `data` (pandas), `vision`, `audio`, `text`, `peft`, `notebook`. PyTorch must be installed separately for the platform.

## Verified capabilities mapped to AgAIRS concerns

| AgAIRS concern | Verified Lispyn macros | Documented limits | Conventional Python alternative |
|---|---|---|---|
| Notebook organization and parameters | `md`, `markdown`, `cell-tags`, `experiment-params` (compiles a `parameters`-tagged cell; overrides via `lispyn build --set` or `--params`) | top-level notebook macros must occupy their own lines | Markdown cells + one tagged `parameters` cell (papermill convention) |
| Experiment initialization / seeding | `with-seed`, `with-torch-seed`, `with-rng-fork`, `with-determinism` | `with-determinism` does not seed RNGs, configure DataLoader workers or set CUDA environment variables | a `seed_everything(seed)` utility and a determinism context manager |
| Model construction | `defmodel` (factory for a fresh `torch.nn.Sequential`), `defoptimizer` | sequential architectures only; optimizer class and LR stay explicit | `build_model(cfg) -> nn.Module`; `torch.optim.X(model.parameters(), lr=...)` |
| Repeated training procedures | `deftrain-step`, `defeval-step`, `defpredict-step`, `train-for`, `train-until` (early stopping; returns a `Run` with `.history`), `train-accumulating`, `head-tune`, `full-tune` | `deftrain-step` covers only `criterion(model(inputs), labels)`; use native PyTorch for custom batches, accumulation or mixed precision | shared `train_one_epoch` / `evaluate` functions in `src/training/` |
| PyTorch controls | `with-autocast` (explicit device type and dtype), `clip-gradients`, `freeze-module`, `unfreeze-module`, `with-no-grad`, `move-to-device`, `save-model`, `load-model` | autocast is not `no_grad`; FP16 still needs `GradScaler` | native `torch.autocast`, `clip_grad_norm_`, `requires_grad_` |
| Diagnostics | `gradient-report`, `assert-gradients`, `model-footprint`, `with-anomaly-detection`, `parameter-count` | `model-footprint` counts parameter/buffer storage only — **not** activations, gradients, optimizer state or peak GPU memory | `torch.cuda.max_memory_allocated()` after one measured step |
| Data integrity | `assert-finite`, `assert-shape`, `assert-disjoint` (ID overlap between splits), `assert-probabilities`, `array-profile`, `table-profile`, `label-balance`, `class-weights` | `assert-disjoint` needs explicit stable IDs; check all three split pairs | set intersection of split ID lists; `np.isfinite` checks |
| Splits | `train-val-test` (stratified or grouped, not both), `cross-validation-folds`, `repeated-cross-validation-folds`, `temporal-train-val-test` (optional embargo `:gap`), `temporal-folds`, tabular variants, `cross-validate` | temporal input must already be time-ordered | scikit-learn splitters with explicit groups/time |
| Metric collection | `collect-epochs`, `collect-batches`; `Run.history` from `train-until` | `collect-epochs` does not validate schedules or stop on its own | append to a metric history following [experiment records](../docs/experiment-records.md) |
| Scientific plotting | `with-figure`, `defplot` (reusable plot function returning a fresh figure), `curve`, `defcurve` (reusable curve style), `compare-curves`, `learning-rate-curve`, `confusion-matrix`, `plot-label-balance`, `plot-threshold-metrics` | native Matplotlib underneath | shared `plot_*` functions taking data + style ([visualization standard](../docs/visualization-standard.md)) |
| Experiment comparison and reporting | `compare-runs`, `plot-runs`, `experiment-leaderboard`, `metric-table`, `report-run`, `experiment-check`, `checklist-report`, `narrate` | `compare-runs` needs 2–20 run directories with `history.json`; gains are descriptive, **not** significance tests | comparison utilities + [statistical-analysis](../curation/skills/statistical-analysis/SKILL.md) |
| Dependencies | `pip-install`, `ensure-package`, `use-package` | installing remains a user decision under the constitution | document dependencies; ask before installing |

Full catalog with syntax: [supported_macros/README.md](https://github.com/edujbarrios/lispyn/blob/5d19e7a16fa7fda91ef9fe406e7104996c4b9b99/supported_macros/README.md).

### Illustrative syntax (copied in form from the catalog at the reviewed revision)

```hy
(require lispyn.macros [with-seed defmodel experiment-params])
(experiment-params
  (setv seed 42)
  (setv epochs 10))
(with-seed seed
  (setv model (make-mlp 2 8)))
```

## Possible future applications (not verified as Lispyn features)

These are ideas for how a project *might* combine verified macros; none is a documented Lispyn feature:

- Using `experiment-params` together with AgAIRS training-profile values so that profile settings appear in the notebook's parameters cell.
- Feeding `Run.history` into the AgAIRS metric schema for cross-framework comparison (format compatibility not checked).

## Custom abstractions a consuming agent could generate

In the research project (never inside AgAIRS), an agent may write project-specific Hy macros in `macros/`, following Lispyn's [MACRO_AUTHORING.md](https://github.com/edujbarrios/lispyn/blob/5d19e7a16fa7fda91ef9fe406e7104996c4b9b99/MACRO_AUTHORING.md), or plain Python functions. Document each in `MACRO_DESIGN.md`. These are the project's code, not Lispyn capabilities.

## Security and limitations

- **Compile-time execution:** Hy macros run Python while compiling, including during `lispyn build`. Compile only trusted `.hy` sources. Lispyn states that macros are not sandboxed.
- Lispyn does not guarantee determinism, leak-free evaluation or better accuracy.
- Comparison macros refuse symlinked `history.json`/`manifest.json` files (observed in `research_comparison.py`), and check run completion only when a manifest exists.
- Documentation observation: the `curve` entry mentions a `plots` extra, while the install notes say Matplotlib is now part of the base install and the older extras remain only for compatibility.

## When to use it

1. The user already uses Lispyn, or opts in after seeing this page (installation requires authorization).
2. The repeated pattern matches a documented macro.
3. Generated Python is reviewed and result-affecting parameters stay visible.
4. The Lispyn version is recorded in reproducibility metadata.

Otherwise use conventional Python ([research-macros](../curation/skills/research-macros/SKILL.md)).
