# PC4 status

Phase: 0
Last checkpoint: `02_merge_code` (DONE, 4 Dec).
- Step 1b pushed: 200,000-peak total cap and Koenig A-D order in the shared map function (match |r| returned as a 4th item), int labels, and side_variables / test LOCK fixes.
- `merge.py`, `report.py` and `test_merge.py` pushed. NeuroState_V2 `1f44b4a`.
Earlier:
- `01_level0_and_checks` (DONE; code pushed 3 Dec as `e6a212e`, `a14d6ab`).
- `00_setup` (DONE): RTX 2060 6 GB, speed 0.53 of PC1.
Next prompt: `03_download_and_checks`
Waiting for: the operator's OK and space before prompt 03 (60 GB free on D:, 7-Zip, Google Drive for desktop).
Open problems:
- The Koenig template is kept locally, not in git (licence: none declared). Every PC that fits maps must run `python -m experiments.epilepsy.level0.koenig_template --fetch` once. The director needs to confirm this (checkpoint 02, questions).
- Workspace D: is a hard disk with 17.7 GB free; it needs at least 60 GB before `package_core` arrives (prompt 03, step 1).
- 7-Zip and Google Drive for desktop are not installed; `NeuroState_Transfer` is not yet synced; no Drive backup folders allowed.
- `git` is not on PATH (GitHub Desktop's copy is used by full path). PC3's runner calls `git` for the commit hash and pool claims, so it needs PATH set before PC4 runs deep jobs or pool units. That is a system setting, so it needs the operator's OK.
- 4 cbramod tests fail here with a cuDNN "unable to find an engine" error (cbramod is not run in the study); reported in checkpoint 02.
