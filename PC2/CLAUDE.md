# PC2: RTX 5070, model code and GPU units

Read the root `CLAUDE.md` and everything in `shared/` first. This file adds what is specific to PC2.

## The machine

- RTX 5070 (12 GB). CPU, RAM and disk: recorded in checkpoint 00. Windows (assumed; confirm in 00).
- No raw TUH files. PC2 works on the data package that arrives through the shared Drive, and on the fake package until then.

## Paths (set in prompt 00, then fixed)

| Variable | Value |
|---|---|
| `NS_WORKSPACE` | the folder the user chooses in prompt 00 (on an SSD), e.g. `D:\NeuroState_Workspace`: the only place you may write |
| `NS_CODE` | `%NS_WORKSPACE%\code\NeuroState_V2` |
| `NS_DATA` | `%NS_WORKSPACE%\epilepsy\data` (the package unpacked from the shared Drive; read-only after verifying) |
| `NS_RESULTS` | `%NS_WORKSPACE%\epilepsy\results` |
| `NS_CKPT` | `%NS_WORKSPACE%\epilepsy\checkpoints` (stage 1 `.pt` files from the shared Drive) |
| `NS_TRANSFER` | `%NS_WORKSPACE%\transfer` (Google Drive for desktop sync of `NeuroState_Transfer`) |
| This repo | `%NS_WORKSPACE%\ops\NeuroState_Epilepsy_Ops` |
| Python | `%NS_WORKSPACE%\venv`, built from PC1's `requirements_reference.txt` |

Write the chosen paths into checkpoint 00. Later prompts use them.

## Role, by phase

| Phase | PC2 does |
|---|---|
| 0 | Setup, benchmark; code for the model wrappers, attention pooling, sampler and training (the foundation-model wrappers moved to PC5 on 29 Nov) |
| 1 | Timing test on real data, including the foundation model |
| 2 | Screening folds 0-1, run A (scratch first, pretrained arms as checkpoints arrive); stage 1 foundation-model seeds 1-2 |
| 3 | Screening folds 0-1, runs B and C |
| 4 | Its confirmation units (about 22 of 75), then the shared pool |
| 5 | 10-channel copies of the final models |

## Task folders

- `model_wrappers/`: notes, parameter counts, timings for the model code.
- `units/`: PC2's job list and aggregate fold metrics.

Only aggregate numbers go in these folders. Per-patient files stay in `NS_RESULTS` and travel only as encrypted archives through the shared Drive (`shared/TRANSFER.md`).
