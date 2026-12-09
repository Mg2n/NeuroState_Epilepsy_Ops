# Checkpoint: PC4 / 20_study2_scores.md

Status: DONE
Date and time: 2026-12-09 13:10, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **analysis at `01781ba`** (`01781ba425e07eb408dcc1b17d4495d8146feb13`, the PC4/19 commit; branch `claude/zealous-hawking-8ht0u0`, clean checkout, no local change).
- All 210 Study 2 jobs are at `62a949d`. No job was run and no code was written here.

Ops repo commit at start: `c310985`

**Study 2 T1-T3 opened once** (team go, DECISIONS 9 Dec). **T4 stays closed:** not computed. Study 1 and exploratory jobs were not read.

## What was done
- **Dependencies:** PC4/19 is DONE; DECISIONS has "Team go for Study 2 unblinding" (9 Dec, 12:33).
- **Step 1: gather and one scored run**, from the NeuroState_V2 folder, with the PC4/19 folders and lists:
  - results: `NS_WORKSPACE\epilepsy\study2_confirmation\pc1`, `...\study2_confirmation\pc2\pred_PC2_s2conf_2026-12-09`, `...\study2_screening\pred_PC2_s2scr_2026-12-08`;
  - jobs: `s2_jobs.csv` (150 confirmation + 60 screening jobs, `study2_analysis.expected_jobs("A", "pre")`);
  - choice: `PC4/units/choice_s2scr_2026-12-08.json` (run A, `pre`);
  - side variables: `NS_RESULTS\checks\side_variables_2026-12-05_0147\oof_side_variables.csv` (the Study 1 file, PC4/15).
  - **Gather without scores:** 210 / 210, **0 problems**, 75 confirmation units, one machine per unit, `62a949d`, attention.
  - **One `--scores` run:** exit 0, 13:04-13:10 (5.4 min), bootstrap 2000 resamples, seed 12345. Nothing was rerun.
- **Step 2:** the 9 output files (aggregate only, no patient rows) copied to `PC4/units/study2_final_2026-12-09/`. Privacy check passed.
- **Step 3: locked units unchanged.** SHA-256 before and after, all 12 identical:

  | File | SHA-256 (first 12) |
  |---|---|
  | `study1_final_2026-12-08/analysis.json` | `d60b52dfdf03` |
  | `study1_final_2026-12-08/analysis_report.md` | `c5ab759e7d9a` |
  | `study1_final_2026-12-08/comparisons.csv` | `71be08b6ed15` |
  | `study1_final_2026-12-08/gather_report.json` | `05fd27499cf8` |
  | `study1_final_2026-12-08/gather_report.md` | `a40622536f0b` |
  | `study1_final_2026-12-08/t1_primary.csv` | `e71d27e8fffd` |
  | `study1_final_2026-12-08/t1_short_recordings.csv` | `c30f5279d6c4` |
  | `study1_final_2026-12-08/t2_t3.csv` | `c6bc4925b41b` |
  | `explore_eegnet_2026-12-09/explore_comparisons.csv` | `a637fadfee67` |
  | `explore_eegnet_2026-12-09/explore_report.md` | `4f30a7aefa8b` |
  | `explore_eegnet_2026-12-09/explore_t1.csv` | `efb1985d0571` |
  | `explore_eegnet_2026-12-09/machine_check.csv` | `24ab6ba887a8` |

## Results summary

### Primary (preregistered, one test, no correction)
T1 AUC, LaBraM-MS minus LaBraM, confirmation, run A `pre`, seeds averaged per fold, 15 fold-repeats, 199 T1 patients:

| Difference (mean of fold differences) | Paired patient bootstrap: difference [95% CI] | Corrected t (14 df) | p (two-sided) | Folds better / worse |
|---|---|---|---|---|
| **-0.003** | -0.007 [**-0.033, +0.019**] | -0.11 | **0.915** | 6 / 8 (1 tied) |

- Mean fold AUC: `labram_ms` 0.656, `labram` 0.658. Bootstrap p 0.61.
- **LaBraM-MS is not better than LaBraM.** The difference is near zero, and the interval excludes a gain above about 0.02 AUC.

### T1 (secondary, no test)

| Model | T1 AUC [95% CI] | AUC per repeat | Balanced accuracy at threshold | Sens / spec at threshold | Sens at 90% spec | ECE |
|---|---|---|---|---|---|---|
| `labram_ms` A pre | 0.641 [0.575, 0.705] | 0.667, 0.628, 0.627 | 0.589 | 0.33 / 0.85 | 0.24 | 0.081 |
| `labram` A pre | 0.648 [0.581, 0.715] | 0.653, 0.643, 0.648 | 0.587 | 0.35 / 0.83 | 0.23 | 0.097 |
| side variables (no EEG), run A, reference | 0.756 [0.692, 0.818] | 0.755, 0.753, 0.762 | - | - | - | - |

- Both intervals exclude 0.5. Both models are below the side-variable reference, as in Study 1.
- The `labram` baseline rerun inside Study 2 (0.648) is close to Study 1's `labram` A pre (0.643 [0.577, 0.710]).

### T2 and T3 (at each fold's validation threshold; secondary, no test)

| Model | T2: normals flagged (148) [fold min-max] | T3 combined (52) | T3 held-out (23) | T3 TUEP (29) |
|---|---|---|---|---|
| `labram_ms` | 0.171 [0.014-0.412] | 0.292 | 0.255 | 0.322 |
| `labram` | 0.164 [0.034-0.284] | 0.310 | 0.252 | 0.356 |

### Short recordings (T1 AUC [95% CI]; secondary)

| Minutes | `labram_ms` | `labram` |
|---|---|---|
| 1 | 0.639 [0.573, 0.703] | 0.648 [0.583, 0.714] |
| 2 | 0.630 [0.563, 0.694] | 0.637 [0.571, 0.704] |
| 5 | 0.648 [0.585, 0.712] | 0.651 [0.585, 0.718] |
| 10 | 0.642 [0.577, 0.706] | 0.649 [0.583, 0.715] |
| 14 (all) | 0.641 [0.575, 0.705] | 0.648 [0.581, 0.715] |

### Both arms in screening (repeat 0, 5 folds, seed 0; T1 AUC [95% CI]; secondary, no test)

| Run / arm | `labram_ms` | `labram` |
|---|---|---|
| A scratch | 0.609 [0.531, 0.685] | 0.571 [0.490, 0.649] |
| **A pre (chosen)** | 0.653 [0.579, 0.728] | 0.637 [0.560, 0.713] |
| B scratch | 0.658 [0.584, 0.731] | 0.633 [0.559, 0.706] |
| B pre | 0.604 [0.526, 0.679] | 0.640 [0.561, 0.713] |
| C scratch * | 0.553 [0.475, 0.635] | 0.571 [0.491, 0.651] |
| C pre * | 0.580 [0.503, 0.663] | 0.590 [0.510, 0.669] |

\* Run C carries Study 1's TUAB caveat (reporting rule 2).

## Code pushed to NeuroState_V2
- None (the analysis ran at `01781ba`).

## Transferred (shared Drive, `shared/TRANSFER.md`)
- Received: nothing new (the archives of PC4/19).
- Sent: nothing.

## Problems and deviations
- None. One gather and one scored run, as written in the prompt.
- Note for the paper: `labram_ms` T2 share varies a lot between folds (0.014 to 0.412), more than `labram` (0.034 to 0.284).
- D: has 158 GB free. Nothing was deleted.

## Questions for the director
- None.

## Next
- PC4/21 (`21_followups_code`) is released.
- T4 stays closed until the 10-channel models exist.
