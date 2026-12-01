# PC3 status

Phase: 0
Machine: RTX 3060 Ti 8 GB (not 3070), i7-9700K, 15.9 GB RAM, workspace `E:\NeuroState_Workspace` on a HDD. Speed 0.65 of PC1.
Last checkpoint: `01_scoring_and_runner` (PARTIAL, only the push: 4 NeuroState_V2 commits local, 403), 2026-12-01
Next prompt: none released after 01
Waiting for: write access to NeuroState_V2 for `MohammedAAlasad` (then `git push`); director's answers in checkpoint 01; `NeuroState_Transfer` shared with this account
Open problems:
- No SSD: on the HDD a cold run C job reads about 700 windows/s against 12,627 for the GPU; run C doesn't fit in RAM (checkpoint 01, question 1).
- NeuroState_V2 commits 52dafff, 44e8b91, 031f212, 07c5c3a not pushed (403).
- `NS_TRANSFER` not set yet (Drive folder not shared).
