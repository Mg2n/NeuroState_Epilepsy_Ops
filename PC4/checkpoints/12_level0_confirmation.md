# Checkpoint: PC4 / 12_level0_confirmation.md

Status: DONE
Date and time: 2026-12-07 16:55, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **jobs and merge at `e4ea966`** (`e4ea966c9f4fdae86078a3c586d8d7906f9d5ec8`, branch `claude/zealous-hawking-8ht0u0`, pushed). It is a new commit for these 75 jobs only, as step 1 allows (see Problems and deviations).

Ops repo commit at start: `23d615a`

## What was done
- **Dependencies:**
  - PC4/11 is DONE.
  - `shared/DECISIONS.md` has the 7 Dec entry "Study 1 screening choice". Level 0 is `spectral_gbm` run A, 75 jobs on PC4.
- **Step 1: the ID form was missing.** The code knew only `l0_<model>_<run>_r<r>_f<f>`, which has no seed.
  - Added at `e4ea966`, with tests: **`conf_<Level 0 model>_<run>_r<r>_f<f>_s<k>`**, with a seed and no arm (e.g. `conf_spectral_gbm_A_r0_f0_s0`).
  - Its **unit is `conf_l0_r<r>_f<f>_s<k>`**, PC4's own unit. It is kept apart from the deep unit `conf_r<r>_f<f>_s<k>` (PC1 / PC3), so the merge's one-machine-per-unit check holds.
  - **Seed:** LightGBM `random_state` = 100 r + f + 1000 k (rule 13). Seed 0 is exactly the screening fit; a test checks that its predictions are equal.
  - Changed functions, per file (PC4 is the code PC):
    - `jobs.py` (PC3's file): new `_RE_L0_CONF`; `parse_job_id`, `build_job_id`, `Job.unit`, `make_job_list` (no arm for Level 0 models); docstring.
    - `level0/run_l0.py`: `run_job` accepts `conf_` Level 0 IDs and writes `seed` / `model_seed` to `results.json` and `seed` to `fold_metrics.csv`. New `model_seed` and `job_unit`; docstring.
    - `run_job.py` (PC3's file): `check_runnable` refuses `conf_` Level 0 IDs (they run through `run_l0`).
    - `merge.py`: new `_l0_round`. `_versions`, `_version_entries` and `_expected_folds` take Level 0 from `conf_` jobs in the confirmation round, and still from `l0_` jobs in screening.
    - New `tests/test_level0_conf.py` (14 tests).
  - **Level 0 model and feature code unchanged.** Between `62a949d` and `e4ea966`, `level0/` differs only in `run_l0.py` (the ID, seed and unit handling above). `spectral.py`, `common.py` and `microstate_lr.py` are identical, and so are `GBM_PARAMS`.
- **Step 2: all 75 jobs ran** at `e4ea966` in one process, machine `PC4`, with a fresh feature cache (`NS_WORKSPACE\tools\tmp\pc4_12_features`).
  - The jobs are `spectral_gbm` run A x repeats 0-2 x folds 0-4 x seeds 0-4.
  - **No scores read:** the run log has only job IDs, status and times. No `fold_metrics.csv` was opened.
- **Step 3: completeness-only merge** (no `--scores`) at `e4ea966`, over a folder holding just the 75 job folders (copied from `NS_RESULTS`).
  - The first try, over all of `NS_RESULTS`, also found the 60 Level 0 screening jobs (`l0_...`), which are not in this jobs list. It reported them as 60 `unexpected` and nothing else.
- **Step 4: archive** `pred_PC4_conf_L0_2026-12-07.7z` was packed with 7-Zip (`-mhe=on -mx=1 -v2g`) and tested with `7z t`.
  - The team password was given in the chat.
  - The archive holds the 75 job folders and `MANIFEST.sha256` (SHA-256 of all 375 files).
  - PC4 has no Drive for desktop sync, so the PC4 user uploads the part by browser into `NeuroState_Transfer/predictions/`.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| 75 confirmation jobs | `NS_RESULTS\conf_spectral_gbm_A_r<r>_f<f>_s<k>\` | 75 folders, 375 files | - |
| Copy for merge and archive, with manifest | `NS_WORKSPACE\tools\tmp\pc4_12_merge\conf_l0\` | 75 folders + `MANIFEST.sha256` | manifest `55e1602bcea1` |
| Jobs list | `NS_WORKSPACE\tools\tmp\pc4_12_merge\jobs.csv` | 75 rows | - |
| Completeness merge report (no scores) | `NS_WORKSPACE\tools\tmp\pc4_12_merge\out\merge_report.md` / `.json` | 1 + 1 | - |
| Run log (no scores) | `NS_RESULTS\pc4_12_conf_l0.log` | 1 | - |
| Archive part | `NS_WORKSPACE\epilepsy\transfer_out\predictions\pred_PC4_conf_L0_2026-12-07.7z.001` | 880,497 bytes | `79a7802ca119` |

## Numbers that matter
**ID form:** `conf_spectral_gbm_A_r<r>_f<f>_s<k>`; unit `conf_l0_r<r>_f<f>_s<k>`.

**Jobs:** from `results.json` and the run log.
- **75 / 75 done, 0 failed.** All have status `done`, commit `e4ea966`, machine `PC4`, round `conf`, and the same split lock.
  - The split lock is `576f979556c2`, the same as screening.
- **Times: 16:38:57-16:40:01, 1.0 min in total.**
  - The first job took 37.0 s: it computed the spectral features of all patients into the fresh cache.
  - The other 74 took 0.3-0.4 s each (median 0.3 s). The jobs' own times sum to 59.8 s.
- `model_seed` = `fold_seed` + 1000 x seed and `fold_seed` = 100 r + f in all 75.
- 75 distinct units.
- Fit set 135 / 136 patients, as in screening run A.

**Completeness merge:** source `merge_report.md` / `.json`, from `python -m experiments.epilepsy.merge --results <the 75 folders> --jobs jobs.csv --out ...`, no `--scores`.
- **Jobs finished: 75 / 75** (round `conf`).
- **Problems: 0.**
- Late fusion: 0 / 0 (none in confirmation).
- Superseded: none.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (only `PC4/` text files staged; pattern: no hits) |
| Password not in any staged file (diff checked) | yes |
| New tests `test_level0_conf.py` | 14 passed |
| Related files (`test_level0`, `test_level0_conf`, `test_merge`, `test_choice`, `test_runner`) | 160 passed, 1 skipped |
| Whole suite at `e4ea966` | 406 passed, 4 failed (known cbramod cuDNN), 8 skipped |
| Working tree clean at `e4ea966` before the jobs; pushed (branch in sync with origin) | yes |
| `status` / commit / machine / round in all 75 `results.json` | `done` / `e4ea966` / `PC4` / `conf` (75 / 75) |
| Seed 0 = screening fit (test on the fake package) | equal predictions |
| Completeness merge | 75 / 75, **0 problems** |
| `7z t` | Everything is Ok (75 folders, 376 files) |
| Names hidden (`7z l` with a wrong password) | cannot open: "Wrong password?" |

## Code pushed to NeuroState_V2
- `e4ea966` (branch `claude/zealous-hawking-8ht0u0`): Level 0 confirmation job IDs. Changed functions, per file, are listed under *What was done*, step 1.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Sent: `NeuroState_Transfer/predictions/pred_PC4_conf_L0_2026-12-07.7z.001`.**
  - One part, 880,497 bytes, SHA-256 `79a7802ca119d44e992ce58106cdc920bd6df6aa519b6c85d998329718c176fe`.
  - It is encrypted with the team password (the password was given in the chat).
  - The PC4 user uploads it by browser from `NS_WORKSPACE\epilepsy\transfer_out\predictions\`.
- Inside: the 75 job folders (`results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`) and `MANIFEST.sha256` (SHA-256 `55e1602bcea1705d532b33ce0836237c05bb3fa185cf39895a8066b08fe24c89`).

## Problems and deviations
- **New commit for the Level 0 jobs.** As step 1 allows, the 75 jobs ran at `e4ea966`, not `62a949d`. The model and feature code are the same (see step 1).
  - The completeness checks are not affected, because the Level 0 units are PC4's own.
  - But the scored confirmation merge will run comparisons that pair Level 0 with a deep version (Level 1 vs Level 0). These pair `e4ea966` with `62a949d`, and `merge.run_comparison` reports `mixed_commits` and computes no numbers.
  - See question 1.
- **D: is down to 18.0 GB free** (28.4 GB at PC4/10). Most of the drop is this prompt's pytest temp folders: `pc4_12_pytest`, and `pc4_12_pytest_full` from the whole suite.
  - These, and the older ones (about 19 GB in `NS_WORKSPACE\tools\tmp`), are throw-away. The PC4 user chose to keep them.
  - C: has 113.9 GB free.

## Questions for the director
1. **Level 0 commit in confirmation comparisons.** The Level 0 confirmation is at `e4ea966` and the deep confirmation at `62a949d`. Between them, `level0/` differs only in `run_l0.py`'s ID, seed and unit handling. No feature, model or setting changed, and seed 0 reproduces the screening fit exactly.
   - (a) Record that `e4ea966` and `62a949d` count as one commit for Level 0 comparisons. PC4 then adds an explicit, tested list of equivalent commits to `merge.py`; no number changes.
   - (b) Rerun the deep confirmation at `e4ea966`. This costs hours on PC1 / PC3, for no change in what they run.
   - PC4 recommends (a).

## Next
- No PC4 prompt is left without a checkpoint.
- The PC4 user uploads the archive part. PC4 then waits for the deep confirmation archives (PC1/21, PC3/07) and the director's answer to question 1.
