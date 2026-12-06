# PC4: RTX 2060, Level 0, shortcut checks, merging and statistics

> **6 Dec 2026: PC4 is the code PC.** Every new code task comes to PC4, including fixes to files PC1 owns. List every changed function per file in the checkpoint, so the file's owner can review it (`shared/DECISIONS.md`, 6 Dec).

Read the root `CLAUDE.md` and everything in `shared/` first. This file adds what is specific to PC4.

## The machine

- RTX 2060, 6 GB; i7-10700, 15.8 GB RAM; Windows 10. 0.53x the training speed of PC1 (measured in checkpoint 00). Workspace `D:\NeuroState_Workspace` on a hard disk: fine for CPU work; needs at least 60 GB free before the package arrives.
- Mostly CPU work: Level 0 models, shortcut checks, merging, statistics, figures. Light GPU jobs only. **The foundation model does not run here.**
- No raw TUH files. PC4 downloads only `package_core` (labels, meta, splits, windows; not the stage 1 windows), and works on the fake package until then. Per-patient predictions from PC1-PC3 also arrive through the shared Drive, for the merge.

## Paths (set in prompt 00, then fixed)

| Variable | Value |
|---|---|
| `NS_WORKSPACE` | the folder the user chooses in prompt 00 (on an SSD), e.g. `D:\NeuroState_Workspace`: the only place you may write |
| `NS_CODE` | `%NS_WORKSPACE%\code\NeuroState_V2` |
| `NS_DATA` | `%NS_WORKSPACE%\epilepsy\data` (the package unpacked from the shared Drive; read-only after verifying) |
| `NS_RESULTS` | `%NS_WORKSPACE%\epilepsy\results` (PC4's own jobs, plus the other PCs' results from the shared Drive) |
| `NS_CKPT` | `%NS_WORKSPACE%\epilepsy\checkpoints` (only if a light GPU job needs a stage 1 checkpoint) |
| `NS_TRANSFER` | `%NS_WORKSPACE%\transfer` (Google Drive for desktop sync of `NeuroState_Transfer`) |
| This repo | `%NS_WORKSPACE%\ops\NeuroState_Epilepsy_Ops` |
| Python | `%NS_WORKSPACE%\venv`, built from PC1's `requirements_reference.txt` |

Write the chosen paths into checkpoint 00. Later prompts use them.

## Role, by phase

| Phase | PC4 does |
|---|---|
| 0 | Setup, benchmark; code for Level 0, the shortcut checks and the merge |
| 1 | Side-variable model, dataset detector, Level 0 run A |
| 2 | Level 0 runs B and C once TUEG Y is cleaned |
| 3 | Merge; pick the best setting per level on validation data only, level by level; write each choice down |
| 4 | Level 0 confirmation, late fusion, rolling merge to catch missing jobs |
| 5 | T2 and T3 (thresholds fixed on T1 validation data), T4 once, statistics, tables, figures |

## Task folders

- `level0_baselines/`: Level 0 settings and aggregate fold metrics.
- `shortcut_checks/`: side-variable model and dataset detector results.
- `merge_and_stats/`: merge reports, preregistered tests, final tables and figures.

Only aggregate numbers go in these folders. Per-patient files stay in `NS_RESULTS` and travel only as encrypted archives through the shared Drive (`shared/TRANSFER.md`).
