---
name: reusable-research-code
description: Enforces clean, maintainable and reusable research code in the user's project — inspecting existing utilities before writing new ones, organizing shared modules by responsibility (data, devices, training, evaluation, metrics, plotting, configuration, reproducibility, checkpoints, logging, comparison), separating experiment configuration from implementation, and avoiding both duplication and premature frameworks. Use whenever generating code that more than one notebook or experiment could use.
license: Apache-2.0
metadata:
  family: reusable-research-code
  version: "0.1.0"
---

# Reusable research code

## Activation

Writing any training loop, evaluation, metric, plotting, device selection, checkpointing, config parsing or preprocessing code; starting a second related experiment; refactoring notebooks.

## Inspect before creating

1. **Inspect research state:** `STATE.md` (*Reusable utilities*, *Existing macros*) and `REUSABLE_UTILITIES.md`.
2. **Inspect existing modules and macros:** search `src/`, `macros/`, `utils/` and notebooks for equivalent functionality, by name *and* by behavior.
3. **Identify suitable abstractions** among what exists.
4. **Reuse or extend:** reuse as-is, or extend with a backward-compatible parameter.
5. **Create only when justified:** a new shared component needs at least two real consumers or a clear imminent second use. Never paste a near-copy.
6. **Register** new or changed components in `REUSABLE_UTILITIES.md` ([template](../../../templates/REUSABLE_UTILITIES.md)).
7. **Document** behavior, inputs, outputs, side effects and shapes/units.
8. **Validate equivalence when refactoring:** same inputs → same outputs (or documented, intended differences) on a small fixture before replacing the old copies; see [research-code-refactoring](../research-code-refactoring/SKILL.md).

Components that should normally be shared rather than duplicated: dataset readers, DataLoader builders, preprocessing, device configuration and training-profile application, model construction, training loops or steps, evaluation functions, metric collectors, logging, checkpointing, visualization, experiment comparison, configuration readers, reproducibility helpers.

**Proportionality.** A project with three small experiments needs a `utils.py` and a few functions, not a package with layers. Grow structure only when real consumers appear.

## Organization (scale to need)

```text
src/
  data/           datasets, transforms, collate, loaders
  models/         architectures and components
  training/       train/eval steps, loops or trainer config, callbacks
  evaluation/     metrics, evaluation runners, error analysis helpers
  visualization/  shared plotting functions and style
  utils/          device, seeding, config, checkpoint, logging
configs/          hardware/, training/, experiments/ (declarative)
```

A single experiment may need only one `utils.py` beside the notebook. Grow structure when a second consumer appears.

## Design rules

- **Explicit inputs and outputs.** Functions take data and config as arguments and return results; no hidden globals.
- **Configuration separate from implementation.** Experiment values (LR, paths, seeds) live in config files or a config object, not inside reusable functions.
- **One device/precision utility** that applies the selected training profile; notebooks call it.
- **Small, testable functions** (≈ one responsibility each). Type annotations and docstrings stating shapes and units.
- **No hidden training parameters.** Defaults that affect results must be visible in the config and logged.
- **Avoid over-abstraction.** Do not build a framework; do not force different tasks (e.g. detection and LM training) into one trainer. Prefer existing frameworks' extension points (callbacks, hooks) over re-implementing them.
- **Import, do not copy** into notebooks; use `%autoreload` during development if appropriate, and restart the kernel before final execution.
- **Determinism helpers** (seed everything, worker init) live in one place.
- **Failure-friendly:** clear error messages for shape and config mismatches.

## Anti-patterns to remove

Copy-pasted training loops, evaluation functions or plotting code; repeated device selection; repeated checkpoint logic; monolithic notebook cells; configuration parsed differently in each script; unnecessary global variables.

## Validation

When a utility is created or changed, run a quick check in the project (tiny input, expected output), and record the check in `REUSABLE_UTILITIES.md`. If the project uses tests, add one.

## Related skills

research-macros, research-notebooks, scientific-visualization, reproducibility. Protocol: [protocols/reusable-code-and-macros.md](../../../protocols/reusable-code-and-macros.md).

## Specialist routing

- For behavior-preserving consolidation of existing code use the refactoring specialist. See [research-code-refactoring](../research-code-refactoring/SKILL.md).
