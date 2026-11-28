# Example: reusable macros with Lispyn

> Instructional walkthrough. No real code execution or outputs. Macro names refer to the Lispyn revision reviewed in [integrations/lispyn.md](../integrations/lispyn.md).

**Objective.** In a project that already uses Lispyn, replace repeated seeding, model construction, plotting and run-comparison code with documented Lispyn macros, keeping everything transparent.

```text
Use the notebook-engineering profile in experiment mode. This project uses Lispyn.
Check the installed Lispyn version, then replace the repeated seeding, MLP
construction, loss plotting and run comparison in my experiments with documented
Lispyn macros only. Compile to Python so I can review the generated code.
Keep a plain-Python path for collaborators.
```

| | |
|---|---|
| Profile · mode | notebook-engineering · experiment |
| Skills | `research-macros`, `reusable-research-code`, `research-notebooks`, `scientific-visualization` |
| Permissions | write project files; compile trusted `.hy` sources; installing Lispyn only if the user approves |

**Stages.** Confirm installed version and its macro catalog → map patterns to documented macros (e.g. `with-seed`, `defmodel`, `defplot`/`defcurve`, `compare-runs`) and check each macro's documented limits → write `.hy` sources in `macros/` or the experiment file → compile and review the generated Python → document each abstraction in `MACRO_DESIGN.md` → record the Lispyn version in reproducibility metadata.

**Artifacts.** `.hy` experiment sources, reviewed generated Python, `MACRO_DESIGN.md` entries.

**Resources.** Negligible.

**Validation criteria.** Only documented macros used; result-affecting parameters visible at the call site; conventional Python alternative documented.

**Failure modes.** Using `defmodel` for non-sequential architectures (documented as sequential-only); treating `compare-runs` gains as significance tests; compiling untrusted `.hy` files (compile-time execution).

**Follow-up prompts.**

```text
Use experiment-params so the learning rate and epochs are overridable at build time.
Plot validation loss for runs/baseline and runs/candidate with plot-runs.
```
