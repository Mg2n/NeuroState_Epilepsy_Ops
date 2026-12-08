# Checkpoint: PC4 / 15_study1_unblinding.md

Status: DONE
Date and time: 2026-12-08 18:50, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **analysis commit `7ac01bd`** (`7ac01bd17568786693a1dc870184615107cbce36`, branch `claude/zealous-hawking-8ht0u0`, pushed before any score). The jobs are at `62a949d` (all deep, Level 0 screening) and `e4ea966` (Level 0 confirmation).

Ops repo commit at start: `a2fb281`

## What was done
- **Dependencies:**
  - PC4/14 is DONE.
  - **`shared/DECISIONS.md` has "Team go for Study 1 unblinding"** (8 Dec, line 75, commit `a2fb281`). Its condition: open T1-T3 once, as coded, with the 8 Dec answers; T4 closed; Study 2 out.
- **Step 1: the 8 Dec answers, before any score** (commit `7ac01bd`). Changed functions in `final_analysis.py`:
  - `comparison_specs`: **comparison 5 = hybrid vs EEGNet, both at hybrid's chosen run and arm** (B scratch). It runs in screening, because EEGNet is not a level winner. It is in confirmation only if EEGNet is a level winner at that run and arm.
  - `t2_t3_row`: **T3 headline = the combined share of the 52 patients**, with the parts beside it. It is computed per repeat as (TUEP T3 patients flagged + 23 x the repeat's mean held-out share) / 52, then the mean over repeats.
  - Module docstring.
  - The Holm family is unchanged: the 41 comparisons.
  - Tests (`test_final_analysis.py`, now 18):
    - EEGNet B added to the planted world;
    - comparison 5 pairs B scratch with B scratch;
    - the combined T3 share matches a hand value;
    - new test: comparison 5 is in confirmation only when both models are winners at the same run and arm.
  - Whole suite: 444 passed, 4 failed (known cbramod cuDNN), 8 skipped. Committed and pushed; the working tree was clean before the run.
- **Step 2: one run** of the PC4/14 command at `7ac01bd`, with `--scores`, into the new folder `NS_WORKSPACE\epilepsy\study1_final_2026-12-08`.
  - The command is below. The folder did not exist before.
  - **It ran once, exit 0, in 19.7 min. No failure, so there was no fix and no rerun.**
  - Gathering inside the run: 780 / 780 jobs, 0 problems, 70 superseded runs not used. The Level 0 commit equivalence was used once, in the level 1 vs level 0 comparison.
  - Bootstrap: 2,000 resamples, seed 12345.
- **Step 4:** the aggregate tables were copied to `PC4/units/study1_final_2026-12-08/` after the privacy check. No patient code and no `pid` column is in them.

**Command (run once):**
```
cd NS_WORKSPACE\code\NeuroState_V2   (at 7ac01bd)
python -m experiments.epilepsy.final_analysis ^
  --results NS_WORKSPACE\epilepsy\screening_all\PC1 NS_WORKSPACE\epilepsy\screening_all\PC2\pred_PC2_scr_att_2026-12-07 ^
            NS_WORKSPACE\epilepsy\screening_all\PC3 NS_RESULTS ^
            NS_WORKSPACE\tools\tmp\pc4_13_merge\pc1_L1 NS_WORKSPACE\tools\tmp\pc4_13_merge\pc1_L2 NS_WORKSPACE\tools\tmp\pc4_13_merge\pc1_L3 ^
            NS_WORKSPACE\tools\tmp\pc4_14_gather\pc3_L1 NS_WORKSPACE\tools\tmp\pc4_14_gather\pc3_L2 NS_WORKSPACE\tools\tmp\pc4_14_gather\pc3_L3 ^
  --jobs NS_WORKSPACE\tools\tmp\pc4_14_gather\jobs.csv ^
  --choice <ops repo>\PC4\units\choice_scr_2026-12-07.json ^
  --side-variables NS_RESULTS\checks\side_variables_2026-12-05_0147\oof_side_variables.csv ^
  --out NS_WORKSPACE\epilepsy\study1_final_2026-12-08 --scores
```

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Result folder (aggregate tables only; no patient-level file) | `NS_WORKSPACE\epilepsy\study1_final_2026-12-08\` | 8 files | - |
| T1 primary | `PC4/units/study1_final_2026-12-08/t1_primary.csv` | 10 rows | `e71d27e8fffd` |
| Short recordings | `.../t1_short_recordings.csv` | 38 rows | `c30f5279d6c4` |
| T2 / T3 | `.../t2_t3.csv` | 7 rows | `c6bc4925b41b` |
| Comparisons 1-5 | `.../comparisons.csv` | 41 rows | `71be08b6ed15` |
| Reports | `.../analysis_report.md`, `analysis.json`, `gather_report.md` / `.json` | 4 | `c5ab759e7d9a`, `d60b52dfdf03`, `a40622536f0b`, `05fd27499cf8` |

## Numbers that matter
All from the tables above. T1 has 199 patients per repeat, 3 repeats x 5 folds; seeds are averaged per fold first.

### T1 headline (patient-level AUC, mean over 3 repeats, patient bootstrap 95% interval)
"Thr" = the validation threshold, which is 90% specificity on the fold's TUEP validation patients.

| Level | Version | Chosen | AUC [95% CI] | Bal. acc. (thr) | Sens. (thr) | Spec. (thr) | Sens. at 90% spec. | ECE |
|---|---|---|---|---|---|---|---|---|
| 0 | `spectral_gbm` A | yes | 0.487 [0.422, 0.552] | 0.514 | 0.187 | 0.842 | 0.123 | 0.337 |
| 1 | `shallow` A scratch | yes | 0.585 [0.528, 0.643] | 0.557 | 0.317 | 0.798 | 0.140 | 0.165 |
| 1 | `shallow` A pre | | 0.585 [0.516, 0.649] | 0.561 | 0.307 | 0.815 | 0.173 | 0.074 |
| 2 | `hybrid` B scratch | yes | 0.565 [0.497, 0.632] | 0.547 | 0.290 | 0.805 | 0.207 | 0.193 |
| 2 | `hybrid` B pre | | 0.632 [0.558, 0.703] | 0.557 | 0.297 | 0.818 | 0.227 | 0.078 |
| 3 | `labram` A scratch | | 0.572 [0.511, 0.632] | 0.566 | 0.313 | 0.818 | 0.147 | 0.073 |
| 3 | `labram` A pre | yes | 0.643 [0.577, 0.710] | 0.599 | 0.353 | 0.845 | 0.277 | 0.091 |
| ref | side variables (no EEG), run A | | 0.756 [0.692, 0.818] | - | - | - | - | - |
| ref | side variables, run B | | 0.725 [0.657, 0.790] | - | - | - | - | - |
| ref | side variables, run C | | 0.709 [0.633, 0.778] | - | - | - | - | - |

- AUC per repeat (r0 / r1 / r2):
  - `spectral_gbm` 0.436 / 0.517 / 0.506;
  - shallow scratch 0.621 / 0.572 / 0.563;
  - shallow pre 0.599 / 0.601 / 0.555;
  - hybrid scratch 0.554 / 0.599 / 0.542;
  - hybrid pre 0.642 / 0.649 / 0.603;
  - labram scratch 0.582 / 0.582 / 0.553;
  - labram pre 0.653 / 0.643 / 0.633.
- **Check:** the reference rows reproduce PC4/03's own `summary.json` exactly (0.7564 / 0.7246 / 0.7086), from the same out-of-fold scores through this code.

### Primary hypothesis (T1 AUC > 0.5, interval excludes 0.5; not corrected)
| Level winner | AUC [95% CI] | Interval excludes 0.5 |
|---|---|---|
| 0 `spectral_gbm` A | 0.487 [0.422, 0.552] | **no** |
| 1 `shallow` A scratch | 0.585 [0.528, 0.643] | **yes** |
| 2 `hybrid` B scratch | 0.565 [0.497, 0.632] | **no** (lower bound 0.497) |
| 3 `labram` A pre | 0.643 [0.577, 0.710] | **yes** |

- **Every EEG model's T1 AUC is below every side-variable reference row** (no EEG, 0.709-0.756).
  - The highest EEG AUC is `labram` A pre at 0.643, interval up to 0.710. Only the `labram` pre and `hybrid` pre intervals overlap the reference intervals.
  - Reporting rule 1 of amendment 1 applies to every result.

### Comparisons 1-5 (T1 AUC)
How to read the table:
- **Diff** = mean of the per-fold AUC differences (a - b). The t-test and p are computed on these.
- **Boot diff [95% CI]** = paired patient bootstrap of the difference in pooled AUC (patients x repeats).
- The two can differ: per-fold AUCs are not pooled AUCs.
- p = corrected resampled t-test, two-sided. Holm runs across all 41.
- **All 41 comparisons are `complete`.** Every comparison is at `62a949d`. Level 1 vs 0 also pairs Level 0 jobs at `e4ea966`, which count as equivalent (7 Dec).

**Confirmation (15 fold-repeats):**

| # | a vs b | Diff | Better / worse folds | t | p | Holm p | Boot diff [95% CI] |
|---|---|---|---|---|---|---|---|
| 3 | shallow A pre vs scratch | -0.028 | 5 / 10 | -0.56 | 0.584 | 1.00 | -0.000 [-0.047, 0.046] |
| 3 | hybrid B pre vs scratch | +0.063 | 12 / 3 | 1.68 | 0.115 | 1.00 | +0.067 [0.010, 0.123] |
| 3 | labram A pre vs scratch | +0.054 | 12 / 3 | 1.56 | 0.140 | 1.00 | +0.071 [0.019, 0.124] |
| 4 | level 1 (shallow A scratch) vs level 0 (spectral_gbm A) | +0.144 | 15 / 0 | 2.20 | **0.045** | 1.00 | +0.098 [0.025, 0.176] |
| 4 | level 2 (hybrid B scratch) vs level 1 | -0.053 | 4 / 11 | -1.78 | 0.096 | 1.00 | -0.020 [-0.075, 0.031] |
| 4 | level 3 (labram A pre) vs level 2 | +0.087 | 13 / 2 | 1.57 | 0.138 | 1.00 | +0.078 [0.014, 0.142] |

**Screening (repeat 0, 5 folds, seed 0):**

| # | a vs b | Diff | Better / worse | t | p | Holm p | Boot diff [95% CI] |
|---|---|---|---|---|---|---|---|
| 5 | hybrid B scratch vs EEGNet B scratch | -0.045 | 1 / 4 | -1.56 | 0.194 | 1.00 | -0.003 [-0.083, 0.079] |
| 1 | deep4 pre B vs A | -0.021 | 2 / 3 | -1.34 | 0.252 | 1.00 | -0.016 [-0.080, 0.045] |
| 1 | deep4 scratch B vs A | +0.000 | 2 / 3 | 0.02 | 0.986 | 1.00 | +0.012 [-0.033, 0.058] |
| 2 | deep4 pre C vs B | -0.035 | 1 / 4 | -1.57 | 0.193 | 1.00 | -0.036 [-0.101, 0.030] |
| 2 | deep4 scratch C vs B | -0.066 | 1 / 4 | -1.39 | 0.237 | 1.00 | -0.031 [-0.145, 0.087] |
| 1 | eegnet pre B vs A | +0.025 | 4 / 1 | 1.51 | 0.207 | 1.00 | +0.046 [-0.013, 0.111] |
| 1 | eegnet scratch B vs A | +0.078 | 4 / 1 | 1.94 | 0.125 | 1.00 | +0.045 [-0.037, 0.134] |
| 2 | eegnet pre C vs B | -0.040 | 1 / 4 | -2.73 | 0.053 | 1.00 | -0.037 [-0.104, 0.028] |
| 2 | eegnet scratch C vs B | -0.065 | 0 / 4 | -2.31 | 0.082 | 1.00 | -0.021 [-0.119, 0.072] |
| 1 | hybrid pre B vs A | +0.042 | 3 / 1 | 1.42 | 0.228 | 1.00 | +0.054 [-0.018, 0.124] |
| 1 | hybrid scratch B vs A | +0.040 | 3 / 1 | 0.58 | 0.596 | 1.00 | +0.043 [-0.049, 0.141] |
| 2 | hybrid pre C vs B | -0.090 | 0 / 5 | -2.55 | 0.063 | 1.00 | -0.075 [-0.156, 0.002] |
| 2 | hybrid scratch C vs B | -0.059 | 2 / 3 | -1.05 | 0.352 | 1.00 | -0.063 [-0.173, 0.042] |
| 1 | labram pre B vs A | +0.037 | 4 / 1 | 1.12 | 0.324 | 1.00 | +0.014 [-0.068, 0.094] |
| 1 | labram scratch B vs A | +0.055 | 3 / 2 | 0.99 | 0.380 | 1.00 | +0.019 [-0.058, 0.100] |
| 2 | labram pre C vs B | -0.096 | 0 / 5 | -1.80 | 0.147 | 1.00 | -0.066 [-0.170, 0.038] |
| 2 | labram scratch C vs B | -0.081 | 1 / 4 | -1.82 | 0.143 | 1.00 | -0.060 [-0.160, 0.042] |
| 1 | late_fusion pre B vs A | +0.057 | 4 / 1 | 1.22 | 0.289 | 1.00 | +0.047 [-0.002, 0.102] |
| 1 | late_fusion scratch B vs A | +0.031 | 3 / 2 | 0.62 | 0.568 | 1.00 | +0.045 [-0.021, 0.107] |
| 2 | late_fusion pre C vs B | -0.089 | 0 / 5 | -3.02 | **0.039** | 1.00 | -0.082 [-0.176, 0.017] |
| 2 | late_fusion scratch C vs B | -0.071 | 0 / 4 | -1.78 | 0.150 | 1.00 | -0.067 [-0.175, 0.041] |
| 1 | microstates_lr B vs A | +0.049 | 3 / 1 | 1.32 | 0.257 | 1.00 | +0.044 [-0.008, 0.096] |
| 2 | microstates_lr C vs B | -0.101 | 0 / 5 | -2.69 | 0.054 | 1.00 | -0.099 [-0.211, 0.012] |
| 1 | seqcnn pre B vs A | +0.091 | 4 / 1 | 0.92 | 0.411 | 1.00 | +0.048 [-0.067, 0.173] |
| 1 | seqcnn scratch B vs A | -0.000 | 3 / 2 | -0.01 | 0.994 | 1.00 | +0.008 [-0.090, 0.099] |
| 2 | seqcnn pre C vs B | -0.056 | 2 / 3 | -0.65 | 0.553 | 1.00 | -0.053 [-0.185, 0.078] |
| 2 | seqcnn scratch C vs B | -0.022 | 2 / 3 | -0.36 | 0.734 | 1.00 | -0.019 [-0.142, 0.101] |
| 1 | shallow pre B vs A | +0.032 | 2 / 3 | 0.54 | 0.616 | 1.00 | +0.024 [-0.064, 0.106] |
| 1 | shallow scratch B vs A | +0.022 | 3 / 2 | 0.37 | 0.729 | 1.00 | +0.060 [-0.006, 0.132] |
| 2 | shallow pre C vs B | -0.064 | 1 / 4 | -1.55 | 0.197 | 1.00 | -0.057 [-0.172, 0.065] |
| 2 | shallow scratch C vs B | -0.006 | 2 / 3 | -0.11 | 0.919 | 1.00 | -0.009 [-0.110, 0.091] |
| 1 | spectral_gbm B vs A | +0.087 | 4 / 1 | 1.76 | 0.153 | 1.00 | +0.091 [0.014, 0.167] |
| 2 | spectral_gbm C vs B | -0.026 | 2 / 3 | -0.68 | 0.532 | 1.00 | -0.026 [-0.132, 0.076] |
| 1 | spectral_lr B vs A | +0.093 | 4 / 1 | 1.86 | 0.137 | 1.00 | +0.079 [0.012, 0.147] |
| 2 | spectral_lr C vs B | -0.069 | 1 / 4 | -1.62 | 0.181 | 1.00 | -0.068 [-0.171, 0.034] |

- The "better / worse" counts leave out tied folds (the rest of 5 or 15).
- **No comparison survives Holm** (all adjusted p = 1.00; the smallest uncorrected p is 0.039, x 41 > 1).
- Two uncorrected t-test p values are below 0.05:
  - level 1 vs 0 (p 0.045);
  - late fusion pre C vs B (p 0.039).
- Several bootstrap intervals exclude 0 while the corrected t-test does not reach 0.05:
  - hybrid and labram pre vs scratch;
  - level 1 vs 0 and level 3 vs 2;
  - spectral B vs A.

  The preregistered test is the corrected t-test, with Holm.

### T2 and T3 (validation threshold, per confirmation version)
- **T2** = share of the 148 TUAB eval normals flagged, mean over the 15 fold-repeats (range).
- **T3** = combined share of the 52 patients (headline), with its parts:
  - held-out 23: mean over the fold-repeats;
  - TUEP 29: each patient in its own fold, pooled per repeat, then the mean over repeats.

| Level | Version | Chosen | T2 share flagged (min-max) | **T3 combined (52)** | T3 held-out (23) | T3 TUEP (29) |
|---|---|---|---|---|---|---|
| 0 | `spectral_gbm` A | yes | 0.199 (0.034-0.520) | **0.160** | 0.145 | 0.172 |
| 1 | `shallow` A scratch | yes | 0.184 (0.014-0.351) | **0.310** | 0.310 | 0.310 |
| 1 | `shallow` A pre | | 0.118 (0.014-0.365) | **0.247** | 0.183 | 0.299 |
| 2 | `hybrid` B scratch | yes | 0.209 (0.081-0.338) | **0.299** | 0.313 | 0.287 |
| 2 | `hybrid` B pre | | 0.111 (0.014-0.236) | **0.245** | 0.177 | 0.299 |
| 3 | `labram` A scratch | | 0.109 (0.020-0.297) | **0.229** | 0.157 | 0.287 |
| 3 | `labram` A pre | yes | 0.168 (0.007-0.514) | **0.305** | 0.241 | 0.356 |

- **T2:** the versions flag 11-21% of the normal EEGs on average, with a wide spread between folds (0.7-52%).
  - For comparison, the T1 specificity at the same thresholds is 0.80-0.85.
  - Every run A / B version is compared on TUEP controls only (reporting rule 2 concerns run C, which no confirmation version uses).
- **T3 combined:** the versions flag 16-31% of the 52 epilepsy patients whose EEG was read as normal.

### Short recordings (T1 AUC [95% CI] from the first 1, 2, 5, 10 and all 14 clean minutes)
| Version | 1 min | 2 min | 5 min | 10 min | 14 min |
|---|---|---|---|---|---|
| `spectral_gbm` A | 0.537 [0.474, 0.604] | 0.506 [0.441, 0.574] | 0.483 [0.419, 0.550] | 0.484 [0.418, 0.551] | 0.487 [0.422, 0.552] |
| `shallow` A scratch | 0.586 [0.530, 0.643] | 0.571 [0.515, 0.631] | 0.584 [0.526, 0.641] | 0.585 [0.528, 0.644] | 0.585 [0.528, 0.643] |
| `shallow` A pre | 0.565 [0.497, 0.632] | 0.573 [0.506, 0.640] | 0.587 [0.518, 0.652] | 0.588 [0.519, 0.652] | 0.585 [0.516, 0.649] |
| `hybrid` B scratch | 0.555 [0.489, 0.623] | 0.562 [0.496, 0.631] | 0.573 [0.504, 0.642] | 0.566 [0.497, 0.635] | 0.565 [0.497, 0.632] |
| `hybrid` B pre | 0.638 [0.566, 0.707] | 0.624 [0.551, 0.696] | 0.631 [0.559, 0.701] | 0.630 [0.556, 0.701] | 0.632 [0.558, 0.703] |
| `labram` A scratch | 0.564 [0.504, 0.626] | 0.555 [0.495, 0.618] | 0.573 [0.513, 0.634] | 0.571 [0.510, 0.630] | 0.572 [0.511, 0.632] |
| `labram` A pre | 0.643 [0.580, 0.710] | 0.631 [0.567, 0.695] | 0.647 [0.582, 0.713] | 0.646 [0.580, 0.713] | 0.643 [0.577, 0.710] |

- Within each version, the AUC changes by at most 0.05 between 1 and 14 minutes (`spectral_gbm`: 0.537 at 1 minute vs 0.487 at 14). For the deep versions, the 1-minute and 14-minute AUCs are within 0.02.

## Checks run
| Check | Result |
|---|---|
| Team go recorded in DECISIONS before the run | yes (line 75, `a2fb281`) |
| 8 Dec answers coded, tested, committed and pushed **before** any score; working tree clean at the run | yes (`7ac01bd`) |
| Tests | `test_final_analysis.py` 18 passed; whole suite 444 passed, 4 failed (known cbramod cuDNN), 8 skipped |
| Runs of the scored command | **1** (exit 0, 19.7 min); output folder new |
| Gathering in the run | 780 / 780, 0 problems; no T4 row or job; no Study 2 job; all deep jobs at `attention` |
| Reference rows = PC4/03 `summary.json` | equal (0.7564 / 0.7246 / 0.7086) |
| All 41 comparisons complete, one counted commit each | yes |
| Privacy check (`shared/RULES.md`) on the copied tables and this checkpoint | passed (pattern: no hits; no `pid` column, no T4) |
| Privacy check on the NeuroState_V2 commit | passed |
| Password not in any staged file (diff checked) | yes, both commits |

## Code pushed to NeuroState_V2
- `7ac01bd` (branch `claude/zealous-hawking-8ht0u0`): `final_analysis.py`, with `comparison_specs` (comparison 5), `t2_t3_row` (combined T3) and the docstring changed; `tests/test_final_analysis.py`.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- Nothing sent or received. The tables are in this repo (`PC4/units/study1_final_2026-12-08/`).

## Problems and deviations
- **None in the analysis:** one run, no failure, no change after any number was seen.
- **The run took 19.7 min,** mostly in the bootstrap. `stats.bootstrap_ci` scores every resample with `scoring.patient_metrics`, which also computes Brier, ECE and sensitivity each time. This is not a problem; it is noted for later analyses.
- **D: has 2.3 GB free** (7.5 GB before this prompt). The whole-suite run added about 5 GB of pytest temp folders. The PC4 user chose to keep these throw-away folders (7 and 8 Dec). **The next whole-suite run will not fit on D:** before the next code prompt, either the `pc4_*_pytest*` folders in `NS_WORKSPACE\tools\tmp` go (over 35 GB), or the tests use a `--basetemp` on C:.

## Questions for the director
- None about the analysis.
- The write-up is for the team. Before T4: the side-variable reference row is above every EEG model on T1 (amendment 1, reporting rule 1).

## Next
- No PC4 prompt is left without a checkpoint.
- T4 stays closed. PC4 waits for the next prompt.
