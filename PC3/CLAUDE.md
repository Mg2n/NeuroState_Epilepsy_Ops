# PC3: RTX 3060 Ti, scoring, job runner and GPU units

Read the root `CLAUDE.md` and everything in `shared/` first. This file adds what is specific to PC3.

## The machine

- RTX 3060 Ti (8 GB), i7-9700K, 15.9 GB RAM. 0.65x the training speed of PC1 (measured in checkpoint 00). Workspace `E:\NeuroState_Workspace` on a hard disk; C: has little space, so caches are on E:.
- No raw TUH files. PC3 works on the data package from the shared Drive, and on the fake package until then.
- 8 GB may be tight for the foundation model: smaller batches, measured in phase 1.

## Paths (set in prompt 00, then fixed)

| Variable | Value |
|---|---|
| `NS_WORKSPACE` | the folder the user chooses in prompt 00 (on an SSD), e.g. `D:\NeuroState_Workspace`: the only place you may write |
| `NS_CODE` | `%NS_WORKSPACE%\code\NeuroState_V2` |
| `NS_DATA` | `%NS_WORKSPACE%\epilepsy\data` (the package unpacked from the shared Drive; read-only after verifying) |
| `NS_RESULTS` | `%NS_WORKSPACE%\epilepsy\results` |
| `NS_CKPT` | `%NS_WORKSPACE%\epilepsy\checkpoints` |
| `NS_TRANSFER` | `%NS_WORKSPACE%\transfer` (Google Drive for desktop sync of `NeuroState_Transfer`) |
| This repo | `%NS_WORKSPACE%\ops\NeuroState_Epilepsy_Ops` |
| Python | `%NS_WORKSPACE%\venv`, built from PC1's `requirements_reference.txt` |

Write the chosen paths into checkpoint 00. Later prompts use them.

## Role, by phase

| Phase | PC3 does |
|---|---|
| 0 | Setup, benchmark; code for scoring, statistics, the job runner and progress saving |
| 1 | Timing test on real data, including the foundation model on 8 GB |
| 2 | Screening fold 4, run A; stage 1 seeds 1-4 of the small deep models (EEGNet, Deep4, Shallow, hybrid, sequence CNN; scored on TUSZ dev only; moved from PC4 on 29 Nov) |
| 3 | Screening fold 4, runs B and C |
| 4 | Its confirmation units (about 12 of 75; small models if the foundation model doesn't fit in 8 GB), then the shared pool |
| 5 | Helps if another PC is behind |

## Task folders

- `scoring_and_runner/`: notes on the scoring module and the job runner.
- `units/`: PC3's job list, the 8 GB foundation-model check, and aggregate fold metrics.

Only aggregate numbers go in these folders. Per-patient files stay in `NS_RESULTS` and travel only as encrypted archives through the shared Drive (`shared/TRANSFER.md`).
