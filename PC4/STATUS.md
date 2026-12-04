# PC4 status

Phase: 1
Last checkpoint: `03_download_and_checks` (DONE, 5 Dec).
- Core package verified (MANIFEST `db91187f7ddf...`, 4,535 files) and read-only in `NS_DATA`.
- Shortcut checks are done (`PC4/shortcut_checks/RESULTS.md`): side variables alone give AUC 0.76 / 0.73 / 0.71 (runs A / B / C); TUAB normals vs TUEP controls 0.83.
- Level 0 run A spectral, r0, 5 folds: 10 jobs finished, no scores read.
- Model fingerprints equal PC1/11. NeuroState_V2 `cc707d8`.
Earlier:
- `02_merge_code` (DONE, 4 Dec)
- `01_level0_and_checks` (DONE)
- `00_setup` (DONE): RTX 2060 6 GB, speed 0.53 of PC1.
Next prompt: none yet.
Waiting for:
- the study template (PC1/12) and the code switch, before microstates + LR;
- the release of the screening merge;
- phase 2 prompts for PC4.
Open problems:
- Local archive parts (22.7 GB in `NS_WORKSPACE\epilepsy\transfer_in\package`) waiting for the PC4 user's OK to delete. D: has 94.1 GB free.
- Git is on the user PATH from GitHub Desktop's versioned folder (`app-3.5.3`); a GitHub Desktop update moves it.
- 4 cbramod tests fail here with a cuDNN "unable to find an engine" error (cbramod is not run).
- Rule 19 confirmed by the PC4 user on 5 Dec.
