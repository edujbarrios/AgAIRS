---
name: research-macros
description: Designs transparent abstractions that remove repetition in research code and notebooks — functions, decorators, callbacks, context managers, configuration-driven utilities and, optionally, Lispyn macros (a Hy-based macro layer for AI experiments) — for experiment initialization, model construction, training steps, metric collection, plot generation and experiment comparison. Use when the same multi-step pattern recurs across experiments, or when the user mentions macros or Lispyn.
license: Apache-2.0
metadata:
  family: macros
  version: "0.1.0"
---

# Research macros and abstractions

## Activation

A pattern appears in ≥2 experiments/notebooks; the user asks for macros, decorators or Lispyn.

## Principle

An abstraction must make research code **clearer**, not shorter at any cost. Inputs, outputs and side effects must stay visible; important training parameters must never be hidden inside an implicit abstraction.

## Choosing the mechanism

| Repetition | Conventional Python | Notes |
|---|---|---|
| Same computation, different values | function with parameters | default choice |
| Cross-cutting behavior (timing, logging, seeding, retry) | decorator | keep the wrapped signature; log what it changes |
| Setup/teardown (device context, autocast, profiler, timers, figure creation/saving) | context manager | `with` makes scope explicit |
| Hooks into a training loop | callbacks (framework-native where available) | e.g. Lightning callbacks, Transformers `TrainerCallback` |
| Many experiments differing in config | configuration-driven builder (`build_model(cfg)`) | config file is the record |
| Syntactic patterns (declaring a model, plot or train step compactly) | Lispyn macros (optional) | see below |

## Lispyn (optional)

Verified against the source and macro catalog at revision `5d19e7a` (version `0.42.0a1`, reviewed 2026-11-28). The full mapping of AgAIRS concerns to verified macros, their documented limits and conventional Python alternatives is in [integrations/lispyn.md](../../../integrations/lispyn.md).

- Lispyn is a Hy macro layer whose 89 documented macros compose ordinary Python, pandas, PyTorch, Matplotlib and Jupyter rather than replacing them.
- Experiments can be run directly (`lispyn run`), compiled to an unexecuted notebook (`lispyn build`) or executed and saved (`lispyn execute`); `lispyn audit` reports notebook execution status.
- Relevant macro groups: notebook structure and parameters (`experiment-params`), seeding (`with-seed`), model/optimizer factories (`defmodel`, `defoptimizer`), training (`deftrain-step`, `train-until`), controls (`with-autocast`, `clip-gradients`), diagnostics (`gradient-report`, `model-footprint`), integrity guards (`assert-disjoint`, `assert-finite`), splits (`train-val-test`, `temporal-train-val-test`), plotting (`defplot`, `defcurve`, `compare-curves`) and run comparison (`compare-runs`, `plot-runs`).
- Requirements: Python ≥ 3.10; `pip install lispyn`; PyTorch installed separately for the platform.
- Read each macro's documented limits before use (e.g. `defmodel` is sequential-only; `model-footprint` excludes activations and optimizer state; `compare-runs` gains are descriptive, not significance tests).
- Caveats stated by the project: alpha software, macro interfaces may change; macros execute Python at compile time — compile only trusted `.hy` files; not sandboxed; no guarantees of determinism or leak-free evaluation.
- In notebooks, each code cell compiles independently, so each cell using macros repeats its `require` line.

Use Lispyn only if the user already uses it or explicitly opts in. Installing it requires authorization. Use only macros you have confirmed in the installed version's documentation; do not invent macro names or syntax. Record the Lispyn version in reproducibility metadata.

## Transparency requirements (any mechanism)

- Name says what it does (`train_one_epoch`, not `run`).
- All result-affecting parameters are arguments or config fields and are logged.
- Side effects (files written, global state such as seeds or backend flags) are documented and returned/logged.
- Generated code (for macros) can be inspected — e.g. compile Lispyn to Python and review it.
- Each abstraction is documented in `MACRO_DESIGN.md` ([template](../../../templates/MACRO_DESIGN.md)) or `REUSABLE_UTILITIES.md`.

## Illustrative conventional example (generated in the research project)

```python
@contextmanager
def figure(path: Path | None = None, *, style: PlotStyle):
    fig, ax = plt.subplots(figsize=style.figsize)
    yield fig, ax
    fig.tight_layout()
    if path is not None:
        fig.savefig(path, dpi=style.dpi)   # side effect: explicit, optional
```

## Prohibited

AgAIRS contains no macro implementations. Do not introduce a dependency solely for brevity. Do not hide data splits, metrics or hyperparameters in macros.

## Related skills

reusable-research-code, research-notebooks, scientific-visualization. Protocol: [protocols/reusable-code-and-macros.md](../../../protocols/reusable-code-and-macros.md).
