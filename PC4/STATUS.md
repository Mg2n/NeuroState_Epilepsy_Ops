# PC4 status

Phase: 2
Last checkpoint: `05_l0_rerun_same_commit` (DONE, 5 Dec).
- The 10 spectral Level 0 run A r0 jobs were rerun as `_rerun1` at `47f7f23`: 10 / 10 finished in 0.69 min; no scores read.
- Completeness merge of the 20 Level 0 run A jobs: **20 / 20, 0 problems**; every unit `l0_r0_f0`-`f4` is at one commit. The 10 originals are listed as superseded.
- `merge.py` (`643fb6b`): the latest run of each job is used; earlier runs are "superseded", not "duplicate".
- NeuroState_V2 `643fb6b`.
Earlier:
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
- Local archive parts (11 files, 22.7 GB, in `NS_WORKSPACE\epilepsy\transfer_in\package`): the PC4 user chose to keep them (5 Dec); asked again at PC4/05. D: has 86.8 GB free.
- Git is on the user PATH from GitHub Desktop's versioned folder (`app-3.5.3`); a GitHub Desktop update moves it.
- 4 cbramod tests fail here with a cuDNN "unable to find an engine" error (cbramod is not run).
- Rule 19 confirmed by the PC4 user on 5 Dec.
