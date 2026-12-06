# PC3 status

Phase: 2 (prompt 04, phase 2, next)
Machine: RTX 3060 Ti 8 GB, i7-9700K, 15.9 GB RAM, workspace `E:\NeuroState_Workspace` on a HDD; package on a 1 TB NVMe SSD (F:) since 6 Dec. Speed 0.65 of PC1.
Last checkpoint: `04_stage1_small_seeds` (PARTIAL: archives must be remade after the password change), 2026-12-06
Next prompt: `05_foundation_weights_record`
Waiting for: the new team password (rule 5a), then the 12 stage 1 archives are remade
Open problems:
- On the SSD, run C is 1.5-2.4x faster than on the HDD; light models still reach only 18-24% of their GPU-only speed, deep4 66% (`PC3/units/timing.md` section 6).
- Run C data (7.5 GB) doesn't fit the RAM budget; 2 small-model jobs side by side is the safe maximum on 15.9 GB RAM (1.54x on the SSD).
- deep4 is GPU-bound at about 2,000 w/s with deterministic cuDNN on this GPU (2.6 GB; checkpoint 03).
- C: has 17.9 GB free (pytest temp on C: cleared; tests use E:).
- 38 GB of archive parts in Drive's offline cache: turn off *Available offline* (don't delete them in the Drive folder).
- Team archive password typed into a Claude chat on 6 Dec (rule 5a): to be changed; PC3's 12 stage 1 archives remade after.
Paths: `NS_DATA` = `F:\NeuroState_Fast\epilepsy\data` (SSD, verified, read-only, 6 Dec; the old HDD copy is still in `E:\NeuroState_Workspace\epilepsy\data`); `NS_TRANSFER` = `G:\.shortcut-targets-by-id\<folder id>\NeuroState_Transfer` (Drive streaming).
