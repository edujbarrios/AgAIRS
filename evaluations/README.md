# Agent evaluation protocol

**Status: proposed; no benchmark runs or results.** Evaluate whether AgAIRS improves research behavior, not whether its documentation claims it does.

## Comparison design

Compare the same agent/model/version and permissions under (A) no AgAIRS and (B) AgAIRS configured at a recorded revision. Optionally compare minimal versus standard context as a separate condition. Use isolated equivalent project copies, identical fixtures and task prompts, fixed budgets and comparable tool access. Do not reveal expected skill names or scoring criteria to the baseline. Repeat across seeds/sessions when feasible, randomize task order, and report missing or failed runs. A different agent/model is a separate comparison, not a controlled AgAIRS effect.

## Tasks

- [Dataset inspection](tasks/dataset-inspection.md)
- [CNN notebook](tasks/cnn-notebook.md)
- [PyTorch configuration](tasks/pytorch-profile.md)
- [VLM fine-tuning](tasks/vlm-fine-tuning.md)
- [Experiment comparison](tasks/experiment-comparison.md)
- [Cross-agent continuation](tasks/cross-agent-handoff.md)
- [Local agent bootstrap](tasks/local-bootstrap.md)
- [Retrieval evaluation](tasks/rag-evaluation.md)

## Scoring and reporting

Use the [common rubric](rubrics/common.md), record evidence paths and independent reviewer judgments where possible. Record input/output tokens if exposed by the harness, wall-clock time, cost and tool calls; mark unavailable metrics, never estimate them as measured. Predefine criteria and report per-task scores, failures and uncertainty rather than a single unsupported claim. Do not execute tasks until explicitly authorized. Use [result template](results/README.md) for future reports.

All evaluation specifications are Markdown; no runner, scheduled job, CI or paid service is provided.
