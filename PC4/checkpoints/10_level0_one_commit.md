# Checkpoint: PC4 / 10_level0_one_commit.md

Status: DONE
Date and time: 2026-12-07 15:25, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **jobs at `62a949d`** (`62a949dd288a06b5516c199418c777c286b813c1`, the attention rerun's job commit);
- merge at `f895f70` (branch `claude/zealous-hawking-8ht0u0`; the checkout was returned there after the jobs).

Ops repo commit at start: `1069b73`

## What was done
- **Dependencies:** PC4/09 is DONE. `shared/DECISIONS.md` 7 Dec has option (a): rerun all 60 Level 0 screening jobs at `62a949d`.
- **Step 1:** the checkout was set to `62a949d` (clean working tree) and recorded above.
- **Step 2: all 60 Level 0 screening jobs were rerun** at `62a949d`, one process, machine `PC4`. The jobs are `spectral_lr`, `spectral_gbm`, `microstates_lr`, `microstates_koenig_lr` x runs A, B, C x repeat 0 x folds 0-4.
  - **Suffixes:** the 10 run A spectral jobs, which already had a `_rerun1` (PC4/05), ran as `_rerun2`; the other 50 as `_rerun1`.
  - **Feature cache:** features were computed again into a fresh cache (`NS_WORKSPACE\tools\tmp\pc4_10_features`), as at PC4/05, not taken from the older caches.
  - **No scores read:** `run_l0` logs only patient counts and times, and its `fold_metrics.csv` files were not opened.
- **The checkout was returned** to the branch tip, `f895f70`.
- **Step 3: completeness merge** with the newest `merge.py` (`f895f70`), no `--scores`, over `screening_all` (PC1, PC2, PC3) and `NS_RESULTS`.
- **Step 4: the choice was not run.** It waits for the Study 2 date.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Level 0 reruns at `62a949d` | `NS_RESULTS\l0_{spectral_lr,spectral_gbm}_A_r0_f{0-4}_rerun2\`; the other 50 `NS_RESULTS\l0_<model>_<run>_r0_f<f>_rerun1\` | 60 jobs | - |
| Run log (no scores) | `NS_RESULTS\pc4_10_l0_rerun.log` | 1 | - |
| Feature cache | `NS_WORKSPACE\tools\tmp\pc4_10_features\` | 5 files, 37 MB | - |
| Completeness merge report (no scores) | `NS_WORKSPACE\tools\tmp\pc4_10_merge\merge_report.md` / `.json` | 1 + 1 | - |
| Jobs list (195 `scr` + 60 `l0`, from PC4/09) | `NS_WORKSPACE\tools\tmp\pc4_09_merge\jobs.csv` | 255 rows | - |

## Numbers that matter
**Jobs** (from each job's `results.json` and the run log):
- **60 / 60 done**, all with commit `62a949d` and machine `PC4`. No error in the log; exit 0.
- **Total 48.8 min** (14:26-15:15). The jobs' own times sum to 48.6 min.
- Fit set sizes as at PC4/03-06: run A 135 patients (136 in some folds), run B 710 / 711, run C 1,859 / 1,860.

Seconds per job, folds 0-4. The first job of each run and spectral model computes the features for all patients; the following folds read the cache.

| Model | Run A | Run B | Run C |
|---|---|---|---|
| `spectral_lr` | 40.7 / 0.3 / 0.2 / 0.2 / 0.2 | 57.0 / 0.4 / 0.4 / 0.4 / 0.4 | 118.6 / 0.5 / 0.5 / 0.5 / 0.5 |
| `spectral_gbm` | 0.5 / 0.3 / 0.3 / 0.3 / 0.3 | 0.9 / 0.8 / 0.8 / 0.8 / 0.8 | 1.0 / 1.1 / 1.0 / 1.0 / 1.0 |
| `microstates_lr` | 30.2 / 21.3 / 21.4 / 21.3 / 21.4 | 65.6 / 52.3 / 51.8 / 52.0 / 52.0 | 177.5 / 187.9 / 186.2 / 191.3 / 185.8 |
| `microstates_koenig_lr` | 22.0 / 21.7 / 21.7 / 21.7 / 21.9 | 52.6 / 53.0 / 52.7 / 53.0 / 53.2 | 188.9 / 188.5 / 188.9 / 210.1 / 213.8 |

**Completeness merge.** Source: `merge_report.md` / `.json` from `python -m experiments.epilepsy.merge --results screening_all\PC1 screening_all\PC2\pred_PC2_scr_att_2026-12-07 screening_all\PC3 NS_RESULTS --jobs jobs.csv --out ...`, no `--scores`, at `f895f70`:
- **Jobs finished: 255 / 255.**
  - Round `scr`: 195 / 195, the attention `_rerun1` jobs at `62a949d`.
  - Round `l0`: 60 / 60, the new reruns at `62a949d`.
- **Problems: 0.**
  - No commit problem in any unit or late fusion.
  - No pool, missing, duplicate, unexpected, lock, machine, T4 or label problems.
- **Late fusion folds complete: 30 / 30** (was 0 / 30 at PC4/09).
- **Superseded, not used: 70.** These are the earlier Level 0 runs:
  - the 50 originals at `47f7f23` (run A microstates and runs B, C; PC4/04-06), used: `_rerun1`;
  - for the 10 run A spectral jobs, the original at `cc707d8` and the PC4/05 `_rerun1` at `47f7f23`, used: `_rerun2` (20 lines).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (only `PC4/` text files staged; pattern: no hits) |
| Tests | not run: no code changed (the prompt writes no code); the suite at `f895f70` was 391 passed, 4 failed (known cbramod cuDNN), 8 skipped in PC4/09 |
| Checkout at `62a949d` before the jobs (`git log -1`), clean working tree | yes |
| `status` / commit / machine in all 60 `results.json` | `done` / `62a949d` / `PC4` (60 / 60) |
| Fit set sizes vs PC4/03-06 | equal |
| Next free suffix: no `_rerun2` existed; `_rerun2` used only where a `_rerun1` existed | yes (10 `_rerun2`, 50 `_rerun1`) |
| Checkout returned to `f895f70` after the jobs; working tree clean | yes |
| Completeness merge | 255 / 255, **0 problems**, late fusion 30 / 30, 70 superseded |

## Code pushed to NeuroState_V2
- None.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- None.

## Problems and deviations
- None in the prompt's steps.
- **D: free space is down to 28.4 GB** (80.2 GB at PC4/06).
  - `NS_WORKSPACE\tools\tmp` holds about 19 GB of pytest temp folders of fake packages: `pc4_09_pytest` 5.0 GB, `pc4_08_pytest` 4.8 GB, `pc4_07_pytest` 3.6 GB, `pt_04_full` 3.0 GB, `pc4_08_pkg` 1.4 GB and smaller ones. They are throw-away and can be deleted; nothing was deleted without the PC4 user.
  - The rest of the drop is outside `NS_WORKSPACE`.
  - C: has 114.6 GB free.

## Questions for the director
- None.

## Next
- No PC4 prompt is left without a checkpoint.
- All of screening (195 deep + 60 Level 0) is on PC4 at one commit, `62a949d`, and passes every completeness check. The choice is ready to run with `choice.py` when the Study 2 date releases it.
- PC4 waits for that release, and for further prompts.
