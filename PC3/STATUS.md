# PC3 status

Phase: 1
Machine: RTX 3060 Ti 8 GB, i7-9700K, 15.9 GB RAM, workspace `E:\NeuroState_Workspace` on a HDD (no SSD). Speed 0.65 of PC1.
Last checkpoint: `02_download_and_timing` (DONE), 2026-12-03
Next prompt: none released after 02
Waiting for: SSD decision / hardware; director's answers in checkpoint 02; PC2's LaBraM wiring in `train.py` (to time LaBraM through `train.fit`)
Open problems:
- Every deep model is reading-limited on the HDD: warm epochs reach 7-44% of the GPU-only speed (`PC3/units/timing.md`).
- Run C data (7.5 GB) doesn't fit the RAM budget; 2 small-model jobs side by side is the safe maximum on 15.9 GB RAM.
- PC4-side test failures on the shared branch: `l0_side_*` job ID, fake fixture without `LOCK.sha256` (checkpoint 02).
- 38 GB of archive parts in Drive's offline cache: turn off *Available offline* (don't delete them in the Drive folder).
- NVIDIA *Sysmem Fallback Policy* (rule 19) not yet confirmed on PC3.
Paths: `NS_DATA` = `E:\NeuroState_Workspace\epilepsy\data` (verified, read-only); `NS_TRANSFER` = `G:\.shortcut-targets-by-id\<folder id>\NeuroState_Transfer` (Drive streaming).
