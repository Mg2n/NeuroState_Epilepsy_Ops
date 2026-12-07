# PC3 status

Phase: 4 (confirmation)
Machine: RTX 3060 Ti 8 GB, i7-9700K, 15.9 GB RAM, workspace `E:\NeuroState_Workspace` on a HDD; package on a 1 TB NVMe SSD (F:) since 6 Dec. Speed 0.65 of PC1.
Last checkpoint: `07_confirmation_seeds234` (DONE), 2026-12-08: Study 1 confirmation seeds 2-4, 45 units, 270 / 270 jobs at `62a949d` (pool attention), completeness merge 0 problems; archives `pred_PC3_conf_L1/L2/L3` in `predictions/`
Next prompt: none released after 07
Waiting for: the next PC3 prompt
Open problems:
- On the SSD, run C is 1.5-2.4x faster than on the HDD; light models still reach only 18-24% of their GPU-only speed, deep4 66% (`PC3/units/timing.md` section 6).
- Run C data (7.5 GB) doesn't fit the RAM budget; 2 small-model jobs side by side is the safe maximum on 15.9 GB RAM (1.54x on the SSD).
- deep4 is GPU-bound at about 2,000 w/s with deterministic cuDNN on this GPU (2.6 GB; checkpoint 03). deep4 jobs log CUDA allocator OOM warnings (warnings only; checkpoint 06).
- C: has about 17.9 GB free (pytest temp on C: cleared; tests use E:).
- 38 GB of archive parts in Drive's offline cache: turn off *Available offline* (don't delete them in the Drive folder).
- `NS_RESULTS` holds both the fold 4 screening folders and the `conf_` folders: a merge of one job list reports the other as `unexpected` (07 used a junction view, `merge\conf_view`).
Paths: `NS_DATA` = `F:\NeuroState_Fast\epilepsy\data` (SSD, read-only; TUEG Y patch applied 7 Dec, MANIFEST `b0148b498b50` = PC1/15, replaced files in `epilepsy\patch_backup`; the old HDD copy is still in `E:\NeuroState_Workspace\epilepsy\data`); `NS_TRANSFER` = `G:\.shortcut-targets-by-id\<folder id>\NeuroState_Transfer` (Drive streaming). Job code: worktree `code\NeuroState_V2_62a949d`; main clone `code\NeuroState_V2` at `27c9e5f`.
