# PC1: the data PC

> **6 Dec 2026: PC1 writes no code.** PC1 runs jobs and data steps only. Don't change any file in NeuroState_V2, even a small fix: if something fails on a code fault, stop, describe it in the checkpoint under *Questions for the director*, and PC4 fixes it (`shared/DECISIONS.md`, 6 Dec).

Read the root `CLAUDE.md` and everything in `shared/` first. This file adds what is specific to PC1.

## The machine

- RTX 5070 (12 GB), i5-14400F (10 cores), 32 GB RAM, 2 TB SSD; TUH data on a 1 TB hard disk (`G:`). Windows.
- **The only PC with the raw TUH files.** Everything that needs the raw files runs here.

## Paths

| Variable | Value |
|---|---|
| `NS_WORKSPACE` | `G:\NeuroState\Claude_Workspace` (the only place you may write) |
| `NS_CODE` | `G:\NeuroState\Claude_Workspace\code\NeuroState_V2` |
| `NS_DATA` | `G:\NeuroState\Claude_Workspace\epilepsy\data` |
| `NS_RESULTS` | `G:\NeuroState\Claude_Workspace\epilepsy\results` |
| `NS_CKPT` | `G:\NeuroState\Claude_Workspace\epilepsy\checkpoints` |
| `NS_TRANSFER` | `H:\My Drive\NeuroState_Transfer` (Google Drive for desktop, streaming mode; decided 29 Nov). Besides the workspace, the only place you may write, and only encrypted archives |
| This repo | `G:\NeuroState\Claude_Workspace\ops\NeuroState_Epilepsy_Ops` |
| Python | `G:\NeuroState\Claude_Workspace\venvs\eeg_report` (Python 3.14, PyTorch 2.14.1 for CUDA 13.0): the reference environment |

Raw data, read-only: `G:\NeuroState\TUH`, `G:\NeuroState\New_TUH_Downloads`, `G:\NeuroState\External_Datasets`, `G:\NeuroState\NeuroState_CNN_Seizure_Detection`. Label lists and file listings in `Claude_Workspace\inventory` contain patient codes: use them, never commit them.

If the work would be faster with prepared files on the 2 TB SSD, ask the user first and keep them inside a folder the user names as part of the workspace.

## Role, by phase

| Phase | PC1 does |
|---|---|
| 0 | Setup, the shared benchmark (`bench_gpu.py`), the fake data package (`fake_data.py`), code for labels, splits, preprocessing, seizure removal, data package |
| 1 | Real label tables and split files; preprocessing (19 + 10 channels); timed seizures cut; data package + checksum list; **encrypted upload to the shared Drive** |
| 2 | Stage 1 seizure pretraining, seed 0 for every deep model, scored once on TUSZ eval; detector over TUEG Y; seizure cut; updated package |
| 3 | Helps where screening is behind (whole folds) |
| 4 | Its confirmation units (about 17 of 75), then the shared pool |
| 5 | 10-channel copies of the final models |

PC1 is on the critical path: other PCs wait for its data package and stage 1 checkpoints. Report delays in the checkpoint as soon as you see them.

## Task folders

- `data_prep/`: notes and aggregate summaries for labels, splits, preprocessing and the data package.
- `stage1_seizure/`: stage 1 settings and aggregate scores (seizure sensitivity, false alarms per 24 h).
- `units/`: the job list for PC1's screening and confirmation units, and aggregate fold metrics.

Only aggregate numbers go in these folders. Per-patient files stay in `NS_RESULTS` and travel only as encrypted archives through the shared Drive (`shared/TRANSFER.md`).
