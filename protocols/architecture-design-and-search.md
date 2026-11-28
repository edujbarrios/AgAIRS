# Protocol: custom architecture design and neural architecture search

**Purpose.** Design or search architectures with verified correctness and fair comparisons.

**Preconditions.** Objective, data and evaluation contract defined; baseline architecture identified.

**Relevant skills.** literature-review, mathematical-reasoning, neural-architecture-design, hyperparameter-optimization, benchmarking-and-ablation, gpu-memory-optimization.

**Required inputs.** Task and data characteristics; constraints (parameters, FLOPs, latency, memory); budget.

## §A Custom architecture design

1. **Motivate** — inductive bias and expected benefit; literature check for prior art.
2. **Specify** — block diagram, tensor shapes per block, equations, complexity estimate.
3. **Implement** — in `src/models/`, reusing existing components.
4. **Unit-validate components** — compare against naive references; gradcheck custom autograd.
5. **Model-validate** — full checklist on tiny real batches; single-batch overfit; memory at target batch.
6. **Pilot** — short training vs. baseline at matched budget.
7. **Ablate** — isolate the novel component(s).
8. **Scale** — only if pilot and ablation support the hypothesis.

## §B Neural architecture search

1. Define the search space (bounded; include the baseline).
2. Choose the strategy (random search baseline first; evolutionary or weight-sharing if justified).
3. Define proxy evaluation (short training, subset) and verify its rank correlation with full training on a few architectures.
4. Run within budget; record all candidates.
5. Retrain top-k fully with multiple seeds; compare at matched cost; report Pareto front.

## Decision criteria

Advance a design only if validation passes and the pilot shows a gain beyond seed noise at matched budget.

## Expected outputs

Design note, validation record, pilot results, ablation report, NAS trial log (if applicable).

## Validation criteria

Shapes/gradients verified; parameter count matches design; comparisons at stated matched budget.

## Failure handling

Validation failure → fix before any further training; poor proxy correlation → change proxy or reduce search.

## Resource considerations

NAS can consume budgets quickly; cap trials and per-trial cost; prefer cheap proxies with verified correlation.

## Security considerations

Reference implementations from external repositories are reviewed before running.

## Completion criteria

Design or search conclusion recorded with evidence and limitations.
