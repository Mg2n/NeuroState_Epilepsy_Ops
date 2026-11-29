# NeuroState_Epilepsy_Ops

Operations repo for the NeuroState epilepsy study on the TUH data: **who runs what, on which PC, with which Claude Code prompt.**

- The **model code** lives in [`Mohammed-T-AlQarni/NeuroState_V2`](https://github.com/Mohammed-T-AlQarni/NeuroState_V2) (shared branch, see `shared/PLAN.md`). This repo holds no code, no data and no results per patient.
- The **plan** is the *Final Epilepsy Plan* (24 Nov 2026) and the *GPU Work Split v2* (27 Nov 2026). `shared/PLAN.md` is the short version Claude Code works from.
- The five PCs are in **different places**. They share this repo (text only) and one private Google Drive folder for encrypted archives (data package, model weights, per-patient predictions): see `shared/TRANSFER.md`.

Research use only: none of this is a diagnostic test.

## Layout

```
CLAUDE.md                  rules for every Claude Code session in this repo
shared/
  RULES.md                 the non-negotiable rules (data, privacy, testing)
  PLAN.md                  the plan in short: data, runs, tests, models, phases, who does what
  INTERFACES.md            file formats and names every PC must use
  DECISIONS.md             locked decisions (dated)
  TRANSFER.md              how data, weights and predictions move between PCs (encrypted, private Drive)
  STATUS_LOG.md            the director's log: what is done, what is next
  CHECKPOINT_TEMPLATE.md   the form every checkpoint fills in
PC1/ PC2/ PC3/ PC4/ PC5/
  CLAUDE.md                that PC's role, paths and current phase
  STATUS.md                that PC's current state (updated at every checkpoint)
  prompts/                 the prompts for that PC, in order (00_, 01_, ...)
  checkpoints/             one checkpoint file per finished prompt
  <task folders>/          notes, settings and aggregate summaries for that PC's tasks
```

## How a PC works through its prompts

1. Open a terminal in **your PC's folder** (e.g. `PC2/`) inside your clone of this repo.
2. `git pull`
3. Start Claude Code there (`claude`) and say: **"Run the next prompt."**
4. Claude Code finds the lowest-numbered prompt in `prompts/` that has no checkpoint yet, checks its dependencies, does the work, writes the checkpoint, commits and pushes **only your PC's folder**, then stops.
5. If a dependency isn't met (for example PC1's data package isn't ready), Claude Code says so and stops without doing anything.

## How the director works

The director (Claude, in the planning chat) reads every checkpoint, updates `shared/STATUS_LOG.md`, and pushes the next prompts into each PC's `prompts/` folder. New prompts appear after a `git pull`.

## Who may write where

| Who | Writes |
|---|---|
| PC1 ... PC5 | only their own `PCn/` folder (STATUS.md, checkpoints/, task folders) |
| Director | `shared/`, every `PCn/prompts/`, every `PCn/CLAUDE.md` |

Because no two writers share a file, `git pull --rebase` before every push is always clean.

## Before anyone starts

- Every person using PC1-PC4 has signed the TUH data-use agreement, and copies to PC2-PC4 are confirmed allowed.
- Everyone has push access to this repo and to `NeuroState_V2`.
