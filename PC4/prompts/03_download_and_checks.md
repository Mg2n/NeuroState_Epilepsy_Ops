# PC4 / 03: download the core package and run the shortcut checks on real data

Phase: 1
Depends on: `PC1/checkpoints/07_core_verify_and_upload.md`; `PC4/checkpoints/02_merge_code.md`; the shared branch of NeuroState_V2 contains the pushed code of PC2 (`train.py`, `models/`) and PC3 (`run_job.py`, `jobs.py`, `scoring.py`) (check with `git log origin/claude/zealous-hawking-8ht0u0` after `git fetch`; if any is missing, stop and say which). This PC's own code was pushed in prompt 02
Writes code to: bug fixes in own files only

## Goal

Download and verify the core package, then run the two shortcut checks and Level 0 run A on the real data. These answer, before any deep model is trained, how easily the groups can be told apart **without** epilepsy information.

## Steps

1. Free space first: D: needs at least 60 GB free (checkpoint 00). If it doesn't have it, stop and say so.
2. Download **only** `package_core_2026-12-01` from `NeuroState_Transfer/package/`, check every part against `PC1/checkpoints/07_core_verify_and_upload.md`, print the extract command (**the user types the password**), unpack into `NS_DATA`, run `package.py --verify %NS_DATA% --core`, compare the hashes with checkpoint 06, make `NS_DATA` read-only, delete the local archive parts.
3. Confirm Google Drive for desktop has **no backup folders** (PC1 incident, 2 Dec).
3a. **Git on the PATH** (4 Dec, with the PC4 user's OK): install Git for Windows or add GitHub Desktop's bundled `git` folder to the user PATH; check from Python as PC1/10 step 2 did. **Rule 19:** ask the user to set *Prefer No Sysmem Fallback* and confirm. **Model fingerprint** (format in `shared/DECISIONS.md`, 4 Dec; compare with PC1/11's table): all six models (LaBraM with random weights). **Map check** (4 Dec): in step 6, save each T1 fold's 4x4 Koenig |r| matrix and GEV, and report median and range over the 5 folds of run A (aggregate only); once PC1/12 is done, also the |r| between the stage 1 maps (`NS_CKPT`/stage 1 map cache, or ask PC1's numbers) and each fold's maps, ordered A-D.
4. **Side-variable model** (`checks/side_variables.py`) on the T1 folds, runs A, B and C: patient-level AUC with 95% intervals. Inputs: age, sex, year, montage, original sampling rate, plus `side_variables.csv` (raw duration, number of recordings, photic and flat shares) and the mean `clip_frac` per patient.
5. **Dataset detector** (`checks/dataset_detector.py`): TUEG Y vs TUEP epilepsy, TUSZ Y vs TUEP epilepsy, TUAB normals vs TUEP controls: AUC per pair.
6. **Level 0 run A** (spectral LR / GBM, microstates + LR), repeat 0, all 5 folds: write results in the standard layout. Report only that the jobs finished and their run time (**no scores**: rule 14a applies to the screening comparison too, until the director releases the screening merge).
7. Write the check results to `PC4/shortcut_checks/RESULTS.md` (aggregate only).

## Done when

- Core package verified; both checks done with AUCs; Level 0 run A jobs finished.

## Checkpoint must include

- Verify results; the two check tables (AUC and intervals); Level 0 run A run times.
- Your reading of the checks in one paragraph: which shortcuts look strong.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
