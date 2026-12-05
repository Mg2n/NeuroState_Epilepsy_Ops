# PC4 status

Phase: 2
Last checkpoint: `06_level0_BC` (DONE, 6 Dec).
- TUEG Y patch (PC1/15) applied to the local core package: `--verify --core` OK; MANIFEST `b0148b498b50`. The 615 replaced files are backed up in `NS_WORKSPACE\epilepsy\patch_tuegy_backup\`.
- Level 0 runs B and C, r0, folds 0-4, all 4 models: 40 / 40 at `47f7f23`, 45.9 min; no scores read.
- Completeness merge of all 60 Level 0 r0 jobs (A, B, C): **60 / 60, 0 problems**; one commit per unit.
- The patch changed 11 patients, all in the run B / C extras; none are in any test set, so run A's inputs are unchanged.
- NeuroState_V2 checkout back at `643fb6b`.
Earlier:
- `05_l0_rerun_same_commit` (DONE, 5 Dec): run A spectral `_rerun1` at `47f7f23`; `merge.py` "superseded" rule (`643fb6b`)
- `04_template_switch` (DONE, 5 Dec): study template in `jobs.py` map step and Level 0; `microstates_koenig_lr`
- `03_download_and_checks` (DONE, 5 Dec): core package verified, shortcut checks, Level 0 run A spectral
- `02_merge_code` (DONE, 4 Dec)
- `01_level0_and_checks` (DONE)
- `00_setup` (DONE): RTX 2060 6 GB, speed 0.53 of PC1.
Next prompt: none yet.
Waiting for:
- the release of the screening merge;
- further phase 2 prompts for PC4.
Open problems:
- Local archive parts (core: 11 files, 22.7 GB, in `NS_WORKSPACE\epilepsy\transfer_in\package`; patch: 2 files, 3.4 GB, in `transfer_in\patch`): the PC4 user chose to keep the core parts (5 Dec twice, and again at PC4/06 on 6 Dec). D: has 80.2 GB free.
- Git is on the user PATH from GitHub Desktop's versioned folder (`app-3.5.3`); a GitHub Desktop update moves it.
- 4 cbramod tests fail here with a cuDNN "unable to find an engine" error (cbramod is not run).
- Rule 19 confirmed by the PC4 user on 5 Dec.
