# PC3 status

Phase: 1
Machine: RTX 3060 Ti 8 GB, i7-9700K, 15.9 GB RAM, workspace `E:\NeuroState_Workspace` on a HDD (no SSD). Speed 0.65 of PC1.
Last checkpoint: `03_stage1_routing` (DONE), 2026-12-04
Next prompt: none released after 03
Waiting for: an SSD (then run C timing again); director's answers in checkpoint 03
Open problems:
- Every deep model is reading-limited on the HDD: warm epochs reach 7-44% of the GPU-only speed (`PC3/units/timing.md`).
- Run C data (7.5 GB) doesn't fit the RAM budget; 2 small-model jobs side by side is the safe maximum on 15.9 GB RAM.
- deep4 is GPU-bound at about 2,000 w/s with deterministic cuDNN on this GPU (2.6 GB; checkpoint 03).
- C: has 3.1 GB free (4.5 GB of pytest temp files there; tests now use E:).
- 38 GB of archive parts in Drive's offline cache: turn off *Available offline* (don't delete them in the Drive folder).
- NVIDIA *Sysmem Fallback Policy* (rule 19) not yet confirmed on PC3.
Paths: `NS_DATA` = `E:\NeuroState_Workspace\epilepsy\data` (verified, read-only); `NS_TRANSFER` = `G:\.shortcut-targets-by-id\<folder id>\NeuroState_Transfer` (Drive streaming).
