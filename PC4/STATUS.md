# PC4 status

Phase: 0
Last checkpoint: `01_level0_and_checks` (DONE; code pushed 3 Dec as NeuroState_V2 `e6a212e`, `a14d6ab`; 90 tests pass after the rebase onto `15e4510`)
Earlier: `00_setup` (DONE): RTX 2060 6 GB, speed 0.53 of PC1, NeuroState_V2 `8c6824e`.
Next prompt: `02_merge_code`, then `03_download_and_checks`
Waiting for: PC2's code (`train.py`, `models/`) and PC3's code (`run_job.py`, `jobs.py`, `scoring.py`) on the shared NeuroState_V2 branch (not there on 3 Dec; branch tip `a14d6ab`)
Open problems:
- The 200,000-peak cap for microstate maps (director, 30 Nov) is not in the code yet.
- Workspace D: is a hard disk with about 21 GB free; needs at least 60 GB before `package_core` arrives (prompt 03, step 1).
- 7-Zip and Google Drive for desktop not installed; `NeuroState_Transfer` not yet synced; no Drive backup folders allowed.
