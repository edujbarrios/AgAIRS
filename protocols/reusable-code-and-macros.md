# Protocol: reusable research code, macros and Lispyn integration

**Purpose.** Build research code once, transparently, and reuse it across experiments.

**Preconditions.** Project exists; `REUSABLE_UTILITIES.md` present (or created now).

**Relevant skills.** reusable-research-code, research-macros, research-notebooks, scientific-visualization.

**Required inputs.** The functionality needed; list of existing utilities; project conventions.

## Stages

1. **Inventory** — search project modules, macros and notebooks for existing implementations.
2. **Decide** — reuse / extend / create (record the decision for non-trivial cases in `DECISIONS.md`).
3. **Design the interface** — explicit inputs/outputs, config-driven parameters, documented side effects; mechanism per [research-macros](../curation/skills/research-macros/SKILL.md).
4. **Implement once** — in the appropriate module; type annotations; docstring with shapes/units.
5. **Validate** — tiny-input check (and tests if the project has them).
6. **Register** — `REUSABLE_UTILITIES.md` / `MACRO_DESIGN.md`.
7. **Adopt** — replace duplicated copies in notebooks with imports (with user agreement for existing work).

## §L Lispyn integration (optional; based on Lispyn's README — revision not yet pinned)

1. Use only if the user already uses Lispyn or opts in; installation (`pip install lispyn`, Python ≥ 3.10, PyTorch installed separately) requires authorization.
2. Confirm the installed version and its documented macro catalog; use only documented macros (e.g. `defmodel`, `deftrain-step`, `defplot`, `defcurve`) — never invented ones.
3. Compile `.hy` sources to Python and review the generated code for transparency.
4. Remember that macros execute Python at compile time: compile only trusted files.
5. In notebooks, repeat the `require` line in each cell that uses macros (cells compile independently).
6. Record the Lispyn version in reproducibility metadata.
7. Provide or keep a conventional Python path for collaborators who do not use Lispyn.

See [integrations/lispyn.md](../integrations/lispyn.md).

## Decision criteria

Abstract when a pattern has ≥ 2 real consumers and a stable shape; do not abstract speculative future needs.

## Expected outputs

Shared modules, updated registries, notebooks that import rather than duplicate.

## Validation criteria

No duplicated implementations of the same behavior; all result-affecting parameters visible and logged.

## Failure handling

If an abstraction obscures behavior or forces dissimilar tasks together, split or inline it.

## Resource considerations

Negligible; avoid new dependencies unless justified.

## Security considerations

Third-party macro libraries and generated code are reviewed before execution.

## Completion criteria

Functionality available from one place and recorded; consumers updated.
