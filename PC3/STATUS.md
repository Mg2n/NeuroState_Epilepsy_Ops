# PC3 status

Phase: exploratory follow-ups (Study 1 paper)
Machine: RTX 3060 Ti 8 GB, i7-9700K, 15.9 GB RAM, workspace `E:\NeuroState_Workspace` on a HDD; package on a 1 TB NVMe SSD (F:) since 6 Dec. Speed 0.65 of PC1.
Last checkpoint: `08_ablation_seeds234` (DONE), 2026-12-09: microstate-off ablation of the 45 `hybrid` B `pre` Study 1 jobs, seeds 2-4, at `c5a4fbb`; 45 / 45 `_msoff` folders, self-check difference 0; source folders unchanged; `predictions/explore_followups/pred_PC3_xfu_2026-12-09.7z` (SHA-256 `0b9f6e764299`). Before that: `07_confirmation_seeds234` (DONE), 2026-12-08.
Next prompt: none released after 08
Waiting for: the next PC3 prompt
Open problems:
- `ablation_msoff.py` leaves cuDNN TF32 on: on this Ampere GPU 38 / 45 jobs failed the self-check (up to 8.1e-4). It was run through a launcher that calls `train.set_determinism(0)` first (`epilepsy\logs_followups\run_msoff_fp32.py`). Reported to the director for PC1/24 and PC4.
- On the SSD, run C is 1.5-2.4x faster than on the HDD; light models still reach only 18-24% of their GPU-only speed, deep4 66% (`PC3/units/timing.md` section 6).
- Run C data (7.5 GB) doesn't fit the RAM budget; 2 small-model jobs side by side is the safe maximum on 15.9 GB RAM (1.54x on the SSD).
- deep4 is GPU-bound at about 2,000 w/s with deterministic cuDNN on this GPU (2.6 GB; checkpoint 03). deep4 jobs log CUDA allocator OOM warnings (warnings only; checkpoint 06).
- C: has about 16.3 GB free (9 Dec) (pytest temp on C: cleared; tests use E:).
- 38 GB of archive parts in Drive's offline cache: turn off *Available offline* (don't delete them in the Drive folder).
- `NS_RESULTS` holds both the fold 4 screening folders and the `conf_` folders: a merge of one job list reports the other as `unexpected` (07 used a junction view, `merge\conf_view`).
Paths: `NS_DATA` = `F:\NeuroState_Fast\epilepsy\data` (SSD, read-only; TUEG Y patch applied 7 Dec, MANIFEST `b0148b498b50` = PC1/15, replaced files in `epilepsy\patch_backup`; the old HDD copy is still in `E:\NeuroState_Workspace\epilepsy\data`); `NS_TRANSFER` = `G:\.shortcut-targets-by-id\<folder id>\NeuroState_Transfer` (Drive streaming). Job code: worktree `code\NeuroState_V2_62a949d`; follow-up code: worktree `code\NeuroState_V2_c5a4fbb`; outputs in `epilepsy\results_explore_followups`; main clone `code\NeuroState_V2` at `27c9e5f`.
