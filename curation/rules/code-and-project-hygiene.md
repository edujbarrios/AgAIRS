# Rule: code and project hygiene (always on)

1. Generated code, notebooks, configs and artifacts go in the user's research project — never inside the AgAIRS clone.
2. Inspect existing project utilities and profiles before writing new ones; reuse or extend instead of duplicating.
3. Keep experiment configuration separate from reusable implementation.
4. Do not hide result-affecting parameters inside abstractions; log them.
5. Notebooks must run top-to-bottom from a clean kernel when the environment allows; mark unexecuted notebooks.
6. Do not install packages, download models or datasets, or use the network without authorization; recommend dependencies based on the task.
7. Use APIs that exist in the installed library versions.
8. Update `STATE.md` after meaningful work.
