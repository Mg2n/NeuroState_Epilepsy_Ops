# PC5: RTX 4070 SUPER, the foundation model and GPU units

> **6 Dec 2026: no prompts for PC5 now.** PC5's screening work moved to PC1. If the user says "run the next prompt" (or anything similar) and `PC5/prompts/` has no prompt without a checkpoint, do nothing and answer exactly:
> **"There are no prompts for PC5 now. Please contact Nawaf."**
> Don't start, download, claim or delete anything.

Read the root `CLAUDE.md` and everything in `shared/` first. This file adds what is specific to PC5.

## The machine

- RTX 4070 SUPER (12 GB; confirmed in 00). About as fast as an RTX 5070 (estimate; measured in 00). CPU, RAM and disk: recorded in checkpoint 00. Windows (assumed; confirm in 00).
- Joined on 29 Nov 2026. No raw TUH files: PC5 works on the data package from the shared Drive, and on the fake package until then.
- 12 GB, like the two RTX 5070s: enough for the foundation model.

## Paths (set in prompt 00, then fixed)

| Variable | Value |
|---|---|
| `NS_WORKSPACE` | the folder the user chooses in prompt 00 (on an SSD), e.g. `D:\NeuroState_Workspace`: the only place you may write |
| `NS_CODE` | `%NS_WORKSPACE%\code\NeuroState_V2` |
| `NS_DATA` | `%NS_WORKSPACE%\epilepsy\data` (the package unpacked from the shared Drive; read-only after verifying) |
| `NS_RESULTS` | `%NS_WORKSPACE%\epilepsy\results` |
| `NS_CKPT` | `%NS_WORKSPACE%\epilepsy\checkpoints` (stage 1 `.pt` files) |
| `NS_TRANSFER` | `%NS_WORKSPACE%\transfer` (Google Drive for desktop, `NeuroState_Transfer`) |
| This repo | `%NS_WORKSPACE%\ops\NeuroState_Epilepsy_Ops` |
| Python | `%NS_WORKSPACE%\venv`, built from PC1's `requirements_reference.txt` |

Write the chosen paths into checkpoint 00. Later prompts use them.

## Role, by phase

| Phase | PC5 does |
|---|---|
| 0 | Setup, benchmark; foundation-model wrappers, the bf16 check and the LaBraM vs CBraMod report |
| 1 | Timing test on real data, foundation model first |
| 2 | Screening folds 2-3, run A; stage 1 foundation-model seeds 3-4 |
| 3 | Screening folds 2-3, runs B and C |
| 4 | Its confirmation units (about 23 of 75), then the shared pool |
| 5 | 10-channel copies of the final models |

## Task folders

- `foundation_model/`: the LaBraM vs CBraMod report, bf16 check and timings.
- `units/`: PC5's job list, claims for the shared pool, and aggregate fold metrics.

Only aggregate numbers go in these folders. Per-patient files stay in `NS_RESULTS` and travel only as encrypted archives through the shared Drive (`shared/TRANSFER.md`).
