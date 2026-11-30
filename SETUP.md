# SETUP.md — Configure AgAIRS for a research environment

**Audience:** an AI agent explicitly asked to configure AgAIRS, including the one-command launch in the [README](README.md#2-start-your-agent-in-the-research-project).

## Bootstrap contract

When the user launches an agent with a request to follow this file, treat it as an interactive setup request, not permission to execute research. Resolve the checkout from the supplied SETUP.md path and the research project from the agent's working directory. Read the canonical [AGENTS.md](AGENTS.md) and follow the [constitution](CONSTITUTION.md) before continuing. If the two locations are identical or the checkout is inaccessible, stop and ask for the correct authorized path.

Inspect only within the permitted scope. Select a suitable profile and the smallest useful skill set. If the objective is unknown, propose the baseline/custom profile rather than blocking setup on a complete research plan. Present a single grouped proposal for project-local configuration and obtain approval before writing. Preserve existing files and research state. Do not install dependencies, download models/data, upload information, start training or change global agent settings. Report capabilities and stop after setup; wait for a separate research request.

Simply reading this file while browsing the repository is not authorization to configure a project.

**Outcome:** the user's research project is initialized with a `STATE.md`, a `HARDWARE_PROFILE.md`, a selected set of linked skills, and a capability report. Nothing is installed, downloaded, uploaded or trained during setup unless the user explicitly asks.

Terminology: `AGAIRS_HOME` is the directory where AgAIRS was cloned. `PROJECT` is the user's research project directory (ask if unclear; never use `AGAIRS_HOME` as `PROJECT`).

---

## Ground rules for setup

- Do not assume Internet access, GPU access or paid subscriptions.
- Do not install dependencies. Recommend them later, based on the actual research task.
- Run only read-only inspection commands. Obtain approval for project-local configuration writes (links, copies, instructions and templates) as a group; ask separately before system changes or writes outside the project. If approval is not given, report the proposed changes without applying them.
- Do not scan the filesystem broadly. Inspect only `PROJECT` and locations the user names.
- If a command is unavailable (no terminal, sandboxed agent), record "unknown" and continue; ask the user to supply the information if it matters.
- Commands below are illustrative examples for common platforms. Adapt them; do not run commands you do not understand.

## 1. Identify the operating system

Examples: `uname -a` (Linux/macOS), `sw_vers` (macOS), `ver` or `systeminfo` (Windows). Record OS, version and architecture (x86_64, arm64).

## 2. Identify your agent environment

Record which agent you are (e.g. Claude Code, Codex, Qwen Code, Gemini CLI, Cursor, Copilot, Aider, Continue, OpenCode, local model, custom), whether you run locally or in a hosted environment; for local Qwen or another local model, record inference provider, tool support and GPU memory shared with training, and which native conventions apply. See [integrations/README.md](integrations/README.md). Resolve and record the canonical, readable `AGAIRS_HOME` path and Git revision if available; do not assume a path on the user's computer exists in a cloud workspace. If unavailable, propose an approved local checkout or complete documentation snapshot; do not bypass sandbox permissions.

## 3. Identify available permissions

Determine and record: can you read files, write files, run shell commands, run long processes, access the network, execute notebooks? Note any approval mode the harness imposes.

## 4. Identify available tools

List the tools your harness exposes (file read/write, shell, notebook editing, web fetch, MCP servers). Do not invoke paid tools.

## 5. Detect terminal access

If you can run commands, confirm with a harmless command (e.g. `pwd`). If not, switch to a "guide the user" mode: give the user commands to run and ask for their output.

## 6. Inspect the computational environment

| Item | Example inspection (illustrative) |
|---|---|
| Python environments | `python --version`, `which -a python python3`, `conda env list`, presence of `.venv/`, `uv.lock`, `requirements*.txt`, `pyproject.toml` in `PROJECT` |
| CPU | `lscpu` (Linux), `sysctl -n machdep.cpu.brand_string hw.ncpu` (macOS), `os.cpu_count()` in Python |
| RAM | `free -h` (Linux), `sysctl hw.memsize` (macOS) |
| Storage | `df -h PROJECT` and each authorized data location; note whether storage is local SSD, HDD, network or removable |
| GPUs (NVIDIA) | `nvidia-smi` (name, memory, driver, CUDA driver version) |
| GPUs (AMD) | `rocm-smi` or `amd-smi` |
| Apple Silicon | `torch.backends.mps.is_available()`; chip from `sysctl` |
| Intel accelerators | `torch.xpu.is_available()` if the installed PyTorch provides `torch.xpu` |
| GPU architecture / compute capability | `torch.cuda.get_device_capability()` per device |
| Accelerator backends in PyTorch | `torch.__version__`, `torch.version.cuda`, `torch.version.hip`, `torch.backends.cudnn.is_available()`, `torch.backends.cudnn.version()` |
| Installed frameworks | `pip list` / `conda list` filtered for torch, tensorflow, jax, mlx, transformers, peft, trl, accelerate, lightning, scikit-learn, optuna, matplotlib, seaborn, plotly, pandas, jupyter, nbclient, papermill |

Record only what you observe. Write "not detected" rather than guessing. Note that the driver's supported CUDA version and the CUDA version PyTorch was built with are different facts; record both.

## 7. Inspect existing research utilities

Search `PROJECT` for existing `src/`, `utils/`, `macros/`, `configs/`, notebooks, training profiles, `STATE.md`, `REUSABLE_UTILITIES.md`. Summarize what exists. These will be reused in preference to new code ([AGENTS.md §8](AGENTS.md)).

## 8. Identify authorized data and model locations

Ask the user which dataset and model locations you may read (local paths, external drives, NAS, mounted filesystems, databases, Hugging Face, Kaggle, object storage). Record each with its access mode (read-only by default) and whether network transfer is permitted. Do not scan anything not listed. Do not resolve symbolic links to targets outside authorized roots without asking.

## 9. Determine network availability

Record whether network access exists and is permitted. If permitted, record restrictions (e.g. "Hugging Face downloads allowed, no uploads").

## 10. Determine notebook execution capability

Check for `jupyter`, `ipykernel`, `nbclient` or `papermill`, and available kernels (`jupyter kernelspec list`). Record whether you can execute notebooks or only author them.

## 11. Configure relevant skills

1. Ask (or infer from the request) the research focus and propose a matching **research profile** from [profiles/](profiles/README.md) (e.g. `computer-vision`, `llm-research`, `pytorch-performance`); use `custom-research` if none fits. The user may name a profile directly ("Configure AgAIRS with the computer-vision research profile").
2. Start from the profile's baseline and core skills ([profiles/index.yaml](profiles/index.yaml)). The baseline (`research-orchestration`, `reproducibility`, `research-security`) applies to every profile.
3. Add optional skills the task clearly needs, from the profile or [catalog/skills.tsv](catalog/skills.tsv). Keep the set small: register what the next research stage needs, not every skill the project might use.
3a. Set the initial **research mode** (default: [plan](modes/plan.md)) and **context level** (default: standard; minimal for small local models — see [docs/context-policy.md](docs/context-policy.md)). Neither grants permissions.
4. Propose registration of the selected folders using the native mechanism (see [Codex](integrations/codex.md) and [Claude Code](integrations/claude-code.md)). With approval, place each complete skill folder under `PROJECT/.agents/skills/<name>/` for Codex or `PROJECT/.claude/skills/<name>/` for Claude Code, or `PROJECT/.qwen/skills/<name>/` for Qwen Code (see [Qwen guide](integrations/qwen-code.md)). Prefer readable directory links when supported and permitted; otherwise copy the whole folder, or use the generic fallback. Never overwrite an unrelated same-named skill. On Windows a directory junction or copy may be more practical than a symbolic link.
5. Preserve access to the canonical checkout. Resolve cross-skill, protocol, rule and template references relative to the original `AGAIRS_HOME/curation/skills/<name>/SKILL.md`, not a copied or linked discovery location. Record the canonical path, revision and registration method in project state. If using copies, document that updates do not propagate automatically.
6. Do **not** link all skills. Offer `agairs-bootstrap` as an optional reusable entry skill; it does not replace the canonical checkout. Remaining skills stay discoverable through the catalog. Confirm the registered `SKILL.md` files are readable; explain how to invoke them and restart the session if discovery is stale. When native registration is unavailable, use the project instruction pointer and read the selected canonical files directly.

## 12. Initialize the research project

Propose (and create only with approval) a minimal layout scaled to the task, from [templates/PROJECT_LAYOUT.md](templates/PROJECT_LAYOUT.md). A small project may need only `notebooks/`, `src/` and `STATE.md`.

With approval, create or update a short AgAIRS section in `PROJECT/AGENTS.md` with the actual readable canonical checkout path, its `AGENTS.md`, its skill catalog and the project's `STATE.md`. Preserve all existing instructions. For Claude Code also create or update `PROJECT/CLAUDE.md` to import the project instructions (e.g. `@AGENTS.md`), unless an equivalent entry point already exists. For Qwen Code, current versions read `AGENTS.md`; if the installed version or configured context filename does not discover it, propose a short pointer in the project-local `QWEN.md` (or configured context file). Preserve existing instructions in every case. Do not overwrite these files or change user-global configuration. Confirm discovery using the harness's supported context inspection if available. The pointer must remain usable in the environment where the agent runs.

## 13. Initialize persistent research state

With approval, initialize missing project files from [templates/STATE.md](templates/STATE.md) and [templates/HARDWARE_PROFILE.md](templates/HARDWARE_PROFILE.md). Place the hardware profile in `PROJECT/configs/hardware/` or the project root for small projects. If files already exist, merge relevant findings without replacing previous research records or validated profiles. Record the canonical AgAIRS location and revision, selected skills and registration method, active profile, mode and context level, the consuming agent, the model and inference environment where known, and concurrent GPU users (e.g. a local inference server).

## 14. Establish conventions

- Training: record that training profiles live in `PROJECT/configs/training/` (template: [templates/TRAINING_PROFILE.md](templates/TRAINING_PROFILE.md)); none are validated yet.
- Visualization: reuse existing conventions, or initialize from [templates/VISUALIZATION_STYLE.md](templates/VISUALIZATION_STYLE.md) if missing and approved.
- Metrics: reuse existing compatible definitions, or initialize from [templates/METRICS_SCHEMA.md](templates/METRICS_SCHEMA.md) if missing and approved.

## 15. Report capabilities

Give the user a concise report:

```text
AgAIRS setup report
- Agent / harness: …
- OS / CPU / RAM / storage: …
- Accelerators: … (or none detected)
- PyTorch: version …, CUDA build …, cuDNN …, MPS …  (or not installed)
- Notebook execution: available / author-only
- Network: available+permitted / unavailable / not permitted
- Authorized data locations: … (read-only)
- AgAIRS canonical path / revision: …
- Skills registered (links, copies or Markdown fallback): …
- How to invoke a skill in this agent: …
- Files created: …
- Unavailable or unknown: …
- Recommended next step: …
```

If configuration writes were approved, update `STATE.md` and record the project-local entry point. If approval was withheld, report the proposed changes without writing any files. Wait for the user's research request. On later launches, the project instructions should lead the agent to the canonical AgAIRS instructions and project state; do not rerun setup automatically unless requested or a configuration issue requires it.

## Re-running setup

If `STATE.md` exists, do not overwrite it. Re-inspect the environment, compare with `HARDWARE_PROFILE.md`, and report changes (new GPU, new PyTorch version, new driver). Changes may invalidate training profiles; mark affected profiles "revalidation required".
