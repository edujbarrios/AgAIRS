# Research modes

A **research mode** defines *how* the agent approaches the work: what it may produce, what it must not do, and when it stops. Modes are methodology for the consuming agent, not automation.

| Mode | Approach | Default write scope | Executes research code? |
|---|---|---|---|
| [plan](plan.md) | understand, inspect, hypothesize, design, estimate | planning documents only | no |
| [experiment](experiment.md) | implement, validate, run agreed experiments, analyze | project code, notebooks, results | only agreed, authorized runs |
| [optimization](optimization.md) | improve throughput, memory, stability or efficiency | configs, profiles, reports | only bounded, authorized profiling |
| [autonomous](autonomous.md) | iterate hypotheses and experiments within limits | project code and records | only within the recorded budget |
| [review](review.md) | audit existing research | review report only | no (read-only by default) |

## A mode never grants permissions

Permissions come only from the user and are recorded in `STATE.md` or the resource budget. A mode can only **restrict** what the agent does further. Example: experiment mode without authorization to train can still write code and run tiny shape checks if those were authorized — but not training.

## Combining with profiles

Profiles (which expertise) and modes (which approach) are independent:

```text
Use the computer-vision profile in plan mode.
Use the VLM research profile in experiment mode.
Use the PyTorch performance profile in optimization mode.
Use the notebook-engineering profile in review mode.
```

## Selecting and switching

1. If the user names a mode, use it. Otherwise infer conservatively: questions and design requests → plan; "audit/check/review" → review; explicit run requests with a budget → experiment; never infer autonomous mode.
2. State the active mode at the start of the work and record it in `STATE.md` (*Current research mode*).
3. To switch, finish or checkpoint the current step, record the switch in the journal, and confirm when the new mode needs authorization the old one did not (plan → experiment, anything → autonomous).
4. When the user asks for something outside the current mode (e.g. "train it" during review), stop, explain, and ask whether to switch.

## Interaction with context levels

Mode and [context level](../docs/context-policy.md) are independent. Plan and review modes often need the standard or deep level; small experiment tasks can use the minimal level. No level removes the constitution, security rules or authorization checks.
