# Lispyn integration guidance

**Source:** README of [edujbarrios/lispyn](https://github.com/edujbarrios/lispyn), read on 2026-11-28. No revision has been pinned and the macro catalog has not been cross-checked line by line. Re-verify against the installed version before use.

**Status:** optional. AgAIRS never requires Lispyn. Conventional Python alternatives are always available ([research-macros](../curation/skills/research-macros/SKILL.md)).

## What Lispyn is (as documented)

- A Lisp-style layer built on [Hy](https://hylang.org) for writing AI experiments as macros, aimed at both humans and agents.
- It states that it adds no new tensor framework or opaque training runtime: macros produce standard `torch.nn`, `torch.optim` and Matplotlib objects; custom architectures can use ordinary `torch.nn.Module`.
- Experiments can be run directly, compiled to readable Python, built into unexecuted `.ipynb` notebooks, or executed through Jupyter so cells keep their real outputs.
- The README lists 89 macros with Hy examples.

## Documented capabilities relevant to AgAIRS

| AgAIRS concern | Documented Lispyn feature | Notes |
|---|---|---|
| Model construction | `defmodel` | builds standard PyTorch modules |
| Optimizer setup | `defoptimizer` | standard `torch.optim` objects |
| Training steps | `deftrain-step` | keep LR, loss and other parameters explicit at the call site |
| Metric collection | `collect-epochs` | check what it records against the project metrics schema |
| Plot generation | `defplot`, `with-figure` | Matplotlib figures |
| Training curves | `curve`, `defcurve` | includes PNG/SVG export per README |
| Data validation | assertion macros for shapes, finiteness, dataset disjointness, probabilities | exact names: consult the installed macro catalog |
| Dependency declaration | `pip-install` | creates a dependency cell; packages install only when the notebook/script runs, not during build — installing still requires user authorization |
| Notebook organization | build / execute modes | each code cell compiles independently; repeat `require` in each cell that uses macros |

Illustrative syntax (from the README; verify against your version):

```hy
(require lispyn.macros [pip-install])
(pip-install "matplotlib>=3.8")
```

## Requirements and installation (documented)

- Python 3.10 or later.
- `pip install lispyn` (base includes Hy, notebook compilation/execution and Matplotlib); `pip install "lispyn[data]"` adds pandas.
- PyTorch must be installed separately using PyTorch's platform-specific instructions.
- Licence: Apache-2.0.

Installation is a dependency decision: ask the user first.

## Limitations and safety (documented)

- Alpha software; macro interfaces may change → pin the version in the project and record it in reproducibility metadata.
- Macros run Python at compile time → compile (including `build`) only trusted `.hy` files.
- Not sandboxed; no guarantee of determinism, leak-free evaluation or better accuracy → AgAIRS reproducibility and evaluation rules still apply.

## Recommended use in research projects

1. Use when the user already uses Lispyn or opts in, and the repeated patterns map to documented macros.
2. Keep macros in `macros/` (Hy files) and document each in `MACRO_DESIGN.md`.
3. Compile to Python and review the generated code; keep result-affecting parameters visible.
4. Use the project's shared visualization style with Lispyn plots for consistency.
5. Do not invent macro names, imports or syntax; if a needed macro is not documented, write a conventional Python function instead.

## Pending verification

- Pin a reviewed commit and record it in `catalog/repos.tsv`.
- Cross-check macro names above with the published macro catalog.
- Confirm exact CLI command names for run/build/execute modes.
