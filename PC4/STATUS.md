# PC4 status

Phase: 2
Last checkpoint: `04_template_switch` (DONE, 5 Dec).
- Study template received and verified (archive `2acfb7efa712...`, file `7c321de26a05...` = pinned); read-only in `NS_WORKSPACE\epilepsy\templates\`.
- Hybrid / seqcnn (`jobs.py` map step, `498585f`) and Level 0 microstates (`47f7f23`) use the pinned template, backfitting every sample. New secondary model `microstates_koenig_lr`.
- Level 0 run A, r0, 5 folds: `microstates_lr` and `microstates_koenig_lr` finished (10 jobs, 3.9 min); no scores read.
  - Completeness merge of all 20 Level 0 run A jobs: 20 / 20.
  - 5 "commit" flags (spectral `cc707d8` vs microstates `47f7f23` in the same units); question to the director.
- NeuroState_V2 `47f7f23`.
Earlier:
- `03_download_and_checks` (DONE, 5 Dec): core package verified, shortcut checks, Level 0 run A spectral
- `02_merge_code` (DONE, 4 Dec)
- `01_level0_and_checks` (DONE)
- `00_setup` (DONE): RTX 2060 6 GB, speed 0.53 of PC1.
Next prompt: none yet.
Waiting for:
- the director's answer on mixed commits in Level 0 units;
- the release of the screening merge;
- further phase 2 prompts for PC4.
Open problems:
- Local archive parts (22.7 GB in `NS_WORKSPACE\epilepsy\transfer_in\package`): the PC4 user chose to keep them (5 Dec). D: has 90.5 GB free.
- Git is on the user PATH from GitHub Desktop's versioned folder (`app-3.5.3`); a GitHub Desktop update moves it.
- 4 cbramod tests fail here with a cuDNN "unable to find an engine" error (cbramod is not run).
- `stage1.stage1_maps` still fits maps per fit set until PC1/14 switches it.
- Rule 19 confirmed by the PC4 user on 5 Dec.
