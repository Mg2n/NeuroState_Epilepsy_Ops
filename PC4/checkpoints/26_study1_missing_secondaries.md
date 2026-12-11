# Checkpoint: PC4 / 26_study1_missing_secondaries.md

Status: DONE
Date and time: 2026-12-11 16:28, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: **`96dd725`** (`96dd7255a17b9666fc8a1ee0543f213655ba2ac0`, clean tree) for the gather and the one scoring run; `dc699a1` (`dc699a1f96dbbc2f097db119012c2e9062826970`) only for the text of the `.md` report (see *Problems and deviations*).

Ops repo commit at start: `3dcacef`

**Preregistered secondary, descriptive, scored 11 Dec after T1-T4 were opened; screening jobs (1 repeat, 1 seed).** No test, nothing added to the 41 Holm comparisons. No training, no new predictions.

## What was done
- **Dependencies:** PC4/25 DONE; the 11 Dec entry "Two preregistered Study 1 secondaries were never scored" is in `shared/DECISIONS.md`.
- **Code:** a small module, `study1_secondaries.py`, that calls `final_analysis.py`'s own functions (list below). No existing file was changed.
- **Step 1, the job check, before any score:** passed (below).
- **Step 2, one `--scores` run** (16:14:03 - 16:15:25, 2,000 resamples, seed 12345).
- **Step 3:** the 5 output files were copied to `PC4/units/study1_secondaries_2026-12-11/`.
- **Step 4:** earlier unit files unchanged, 48 / 48.

## Step 1: the jobs against the PC4/10 merge
75 jobs: 5 versions x runs A, B, C x folds 0-4 (repeat 0, seed 0).

| Check | Result |
|---|---|
| Gather as Study 1 (`final_analysis.gather`, the PC4/15 folders and `jobs.csv`) | 780 / 780 jobs, 0 problems |
| PC4/10 merge report | 255 / 255, 0 problems; all 75 jobs are in its jobs list |
| Job folder used = the one the PC4/10 merge used (`_rerun1`) | 75 / 75 |
| Finished; commit `62a949d` itself (no equivalent commit) | 75 / 75 |
| Pool `attention` (45 LaBraM jobs) | 45 / 45 |
| Validation AUC per job = PC4/11's table (made from that merge; numbers already reported) | 75 / 75 equal; run B means 0.7014 (`rand`) and 0.5431 (Koenig), as PC4/11 |

## Results: T1 (199 patients, pooled over the 5 folds)
*Preregistered secondary, descriptive, scored 11 Dec after T1-T4 were opened; screening jobs (1 repeat, 1 seed)*

| Version | Run A | Run B | Run C |
|---|---|---|---|
| **`labram` `rand` (secondary)** | **0.552 [0.476, 0.632]** | **0.581 [0.503, 0.655]** | **0.554 [0.472, 0.633]** |
| `labram` `scratch` (beside) | 0.607 [0.528, 0.682] | 0.626 [0.550, 0.698] | 0.566 [0.487, 0.647] |
| `labram` `pre` (beside) | 0.629 [0.552, 0.706] | 0.643 [0.562, 0.716] | 0.577 [0.497, 0.659] |
| **`microstates_koenig_lr` (secondary)** | **0.563 [0.478, 0.646]** | **0.590 [0.515, 0.671]** | **0.497 [0.419, 0.578]** |
| `microstates_lr` (beside) | 0.537 [0.460, 0.616] | 0.581 [0.501, 0.660] | 0.482 [0.403, 0.563] |

## Results: T2 and T3 (at each fold's validation threshold)
*Preregistered secondary, descriptive, scored 11 Dec after T1-T4 were opened; screening jobs (1 repeat, 1 seed)*

T2 = share of the 148 normals flagged, mean over the 5 folds (lowest-highest fold). T3 = combined share of the 52 (23 held-out + 29 TUEP), as in Study 1.

| Version | Run | T2 share flagged | T3 combined share |
|---|---|---|---|
| **`labram` `rand` (secondary)** | A | 0.054 (0.014-0.182) | 0.162 |
| | B | 0.146 (0.014-0.385) | 0.258 |
| | C | 0.012 (0.000-0.034) | 0.069 |
| `labram` `scratch` | A | 0.114 (0.000-0.297) | 0.219 |
| | B | 0.185 (0.027-0.405) | 0.242 |
| | C | 0.001 (0.000-0.007) | 0.062 |
| `labram` `pre` | A | 0.131 (0.081-0.182) | 0.238 |
| | B | 0.134 (0.020-0.257) | 0.254 |
| | C | 0.001 (0.000-0.007) | 0.054 |
| **`microstates_koenig_lr` (secondary)** | A | 0.077 (0.041-0.149) | 0.165 |
| | B | 0.128 (0.034-0.297) | 0.212 |
| | C | 0.000 (0.000-0.000) | 0.023 |
| `microstates_lr` | A | 0.068 (0.007-0.115) | 0.127 |
| | B | 0.184 (0.068-0.466) | 0.235 |
| | C | 0.001 (0.000-0.007) | 0.023 |

## Side notes (descriptive only; no difference was tested and no interval of a difference was computed)
- **`rand`** has a lower T1 AUC than `scratch` (published weights, fine-tuned directly) in every run: -0.055 / -0.045 / -0.012 (A / B / C). Against `pre` it is -0.077 / -0.062 / -0.023. The direction is the same three times, but the runs share the same 199 patients and the intervals overlap widely.
- **Validation had put `rand` closer:** in run B its validation AUC (0.7014) was above `scratch` (0.6833) and `pre` (0.6472); on T1 it is below both. Each fold has only 24 validation patients.
- **Koenig features** are close to the study template's features: +0.026 / +0.009 / +0.015. Both are near 0.5, and only run B's intervals exclude 0.5.
- These are single-repeat, single-seed screening jobs. Don't put them beside the confirmation numbers (3 repeats, 5 seeds) as if they were the same estimate: `labram` A `pre` is 0.629 here and 0.643 in `t1_primary.csv`.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| T1 table | `PC4/units/study1_secondaries_2026-12-11/secondaries_t1.csv` | 15 rows | `7dcc03486ae3` |
| T2 / T3 table | `.../secondaries_t2_t3.csv` | 15 rows | `1dfeb36fab93` |
| Report | `.../secondaries_report.md` | 1 | `fe0dfddb6aed` |
| Gather | `.../gather_report.json`, `.md` | 2 | `0c50784c68d0`, `fcc16a683618` |
| Local copy of the same 5 files | `NS_WORKSPACE\epilepsy\study1_secondaries_2026-12-11\` | 5 files | same |
| Gather without scores (step 1) | `NS_WORKSPACE\tools\tmp\pc4_26_gather\` | 2 files | `.json` identical to the scored run's |

(SHA-256s are of the local files; git may store the text files with other line endings.) In both CSVs the first line is the label, as a `#` comment: read with `comment="#"`.

## Checks run
| Check | Result |
|---|---|
| `--scores` runs | 1 |
| Cross-check with the locked `comparisons.csv`: pooled T1 differences B - A and C - B of `labram` `scratch`, `labram` `pre` and `microstates_lr` | 6 / 6 equal |
| **Earlier `PC4/units` files unchanged (SHA-256 before / after)** | **48 / 48** |
| `study1_final_2026-12-08` in the ops repo = the local original | 8 / 8 identical |
| Privacy check (`shared/RULES.md`) | passed: none of the 370 patient codes of these jobs is in any output file; aggregate numbers only |
| Tests | 3 new (hand values for AUC, T2, T3; refusals); whole suite: **644 passed, 4 failed (the 4 known cbramod tests), 8 skipped** (12 min 10 s; PC4/23's 640 + its 62nd t4 test, added after that run, + these 3). The suite started at `96dd725`; the 3 new tests were run again at `dc699a1`'s code (3 passed) |

## Code pushed to NeuroState_V2
Branch `claude/zealous-hawking-8ht0u0`, two new files, no existing function changed:
- `96dd725`: `experiments/epilepsy/study1_secondaries.py`:
  - `gather`: `final_analysis.gather`, then refuses unless every version has exactly its 5 jobs, at `62a949d` itself and from `_rerun1`;
  - `analyse`: `final_analysis.fold_ensembles`, `_t1`, `_auc_with_ci`, `t2_t3_row`, unchanged;
  - the labelled writers;
  - `tests/test_study1_secondaries.py`.
- `dc699a1`: `write_report` split out of `write_tables`; text only.

## Problems and deviations
- **15 T1 rows, not 12:** the prompt's checkpoint list says 12 rows, but the versions it names are 5 x 3 runs = 15. All 15 are reported.
- **Job names:** the prompt writes the microstate jobs as `scr_microstates...`; Level 0 screening jobs are named `l0_microstates...`. Same jobs as in the PC4/10 merge.
- **Report text:** the first `.md` printed "nan" for the two microstate models, which have no arm. At `dc699a1` the `.md` was written again from the two saved CSVs, without scoring again. The only difference is the removed "nan"; the CSVs were not touched.

## Questions for the director
- None.

## Next
- Nothing released for PC4 after 26. PC1/26 can use the two tables in Paper 1, with the disclosure of DECISIONS 11 Dec.
