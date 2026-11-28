# Protocol: notebook creation and execution

**Purpose.** Produce professional research notebooks that are readable, modular and executable from a clean kernel, with honest execution status.

**Preconditions.** Research question and notebook purpose defined; shared utilities identified.

**Relevant skills.** research-notebooks, reusable-research-code, scientific-visualization, training-curves, reproducibility.

**Required inputs.** [NOTEBOOK_PLAN.md](../templates/NOTEBOOK_PLAN.md); kernel/environment; configuration file or parameters.

## Creation stages

1. Plan sections from the standard structure; drop irrelevant ones.
2. Create the notebook with Markdown headings and a top status line (`NOT EXECUTED` until run).
3. Imports from project modules; one configuration/parameters cell.
4. Environment cell printing versions, device and profile name.
5. Analysis/training cells — each one coherent step; heavy logic in modules.
6. Figure cells use shared plotting utilities; caption below each figure.
7. Conclusions, limitations, reproducibility sections.

## Execution stages (when authorized)

1. Restart kernel (or execute programmatically with nbclient/nbconvert/papermill, whichever is installed).
2. Run all top-to-bottom.
3. Fix errors in modules, not by reordering cells.
4. Record execution metadata (date, kernel, environment, duration) in the reproducibility section; update status line to `EXECUTED`.
5. Save the executed notebook; large outputs to files.

## Decision criteria

Long-running training → script/background job, notebook loads results. Parameter sweeps → papermill-style parameterized runs or configs, not copied notebooks.

## Expected outputs

Clean notebook (executed or explicitly not), referenced figures and metric files.

## Validation criteria

Clean-kernel execution succeeds (when possible); no handwritten outputs; no duplicated utilities; concise outputs.

## Failure handling

Environment unavailable → deliver unexecuted notebook clearly marked, with instructions to run; kernel crashes (OOM) → memory protocol.

## Resource considerations

Avoid training in notebooks beyond interactive time; cap logging output.

## Security considerations

Never execute untrusted notebooks without review and authorization.

## Completion criteria

Notebook meets structure and execution requirements; status accurate.
