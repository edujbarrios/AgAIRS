# Quickstart

## 1. Clone

Clone AgAIRS anywhere outside your research project, for example `~/tools/AgAIRS`. Keep it separate: AgAIRS holds methodology; your project holds code, data and results.

## 2. Configure with your agent

Open your research project in your agent and say:

> Read `~/tools/AgAIRS/SETUP.md`, configure AgAIRS for my environment and follow its research methodology. My datasets are in `/data/projects/xray` (read-only). Do not use the network.

The agent will inspect your system, ask what it may access, link a small set of skills, create `STATE.md` and `HARDWARE_PROFILE.md`, and report what is and is not available.

## 3. Ask research questions

```text
What is in /data/projects/xray? Give me a data card.
Propose a baseline and two candidate architectures; validate shapes on a tiny batch.
Find a training configuration for this GPU (budget: 20 minutes of profiling) and save it as a profile.
Train the baseline with 3 seeds and plot training curves.
Compare the baseline with the candidate; report confidence intervals.
```

## 4. Come back later

Start a new session with:

> Read `STATE.md` and continue.

The agent resumes from recorded state, reuses validated profiles and utilities, and does not repeat finished work.

## 5. What to expect

- The agent asks before training, downloading, installing or using the network.
- Every number it reports points to a real artifact; anything else is labelled estimated or hypothesized.
- Shared code goes in `src/` (or similar); notebooks import it instead of copying it.

See [CHEATSHEET.md](CHEATSHEET.md) for a one-page reference.
