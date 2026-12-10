# Checkpoint: PC4 / 25_t4_scores.md

Status: DONE
Date and time: 2026-12-10 15:30, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: **`ff792f4`** (`ff792f486330d10b02a693babd2c3936de7af3fb`, clean tree): the PC4/23 commit, as DECISIONS 10 Dec requires.

Ops repo commit at start: `b8da0b3`

**T4 opened once, for Study 1 and Study 2** (team go, DECISIONS 10 Dec, 15:20). There was one `--scores` run, 15:21:52 - 15:23:37, and it was not repeated. **Recorded deviation:** T4 was opened before the T1-T3 drafts were written (DECISIONS 10 Dec). All T1-T3 unit files were checked unchanged before and after (below).

## What was done
- **Dependencies:** PC4/24 DONE; `shared/DECISIONS.md` has "Team go for T4" (10 Dec, opened before the T1-T3 drafts, recorded deviation).
- **Before opening:** SHA-256 of every file in `PC4/units/` (42 files). Each earlier folder has exactly one commit in git, the one that created it, and no local change:
  - `study1_final_2026-12-08` (`303660f`, 8 files);
  - `study2_final_2026-12-09` (`7470347`, 9);
  - `explore_eegnet_2026-12-09` (`c001baa`, 4);
  - `followups_2026-12-10` (`584c77f`, 17);
  - `t4_gather_2026-12-10` (`eb11323`, 2);
  - `choice_scr_2026-12-07.json` (`730a239`);
  - `choice_s2scr_2026-12-08.json` (`e65c861`).
- **Step 1, gather without scores (rerun):** the same three folders as PC4/24 (`t4\pc1`, `t4\pc2\pred_PC2_t4_2026-12-10`, `t4\pc4`), the 125-job list, `--commit ff792f4…`. **125 / 125, 0 refusals.** Both report files are byte-identical to PC4/24's.
- **Step 1, the one `--scores` run** (`--n-boot` default 2,000, stratified patient bootstrap, seed `stats.BOOT_SEED`), as DECISIONS 10 Dec (4) and `t4_analysis.py` define it:
  - patient probability = mean over the model's 25 jobs;
  - threshold = mean of the 25 jobs' validation thresholds (90% specificity on each job's 10-channel validation predictions);
  - unscored patients: 0 in every model (all 316 have predictions in all 125 jobs).
- **Step 2:** the 6 output files were copied to `PC4/units/t4_final_2026-12-10/`. Privacy check: none of the package's patient codes occurs in any of the 6 files. **After: 42 / 42 earlier unit files have the same SHA-256 as before.**

## Results: T4, 10-channel copies (descriptive)
T4 = 316 of 317 patients: Nigeria 219 (127 epilepsy / 92 other), Guinea-Bissau 97 (51 / 46). 1 of 317 is not scorable (no clean minute, DECISIONS 10 Dec).

| Model (level) | Subset | AUC [95% CI] | Balanced accuracy | Sens / spec at threshold | Threshold |
|---|---|---|---|---|---|
| spectral_gbm A (Level 0) | Nigeria | 0.646 [0.569, 0.720] | 0.539 | 0.110 / 0.967 | 0.9324 |
| | Guinea-Bissau | 0.588 [0.474, 0.698] | 0.529 | 0.059 / 1.000 | |
| | both | **0.627 [0.567, 0.688]** | 0.537 | 0.096 / 0.978 | |
| shallow A scratch (Level 1) | Nigeria | 0.641 [0.566, 0.710] | 0.595 | 0.244 / 0.946 | 0.7139 |
| | Guinea-Bissau | 0.583 [0.468, 0.688] | 0.538 | 0.098 / 0.978 | |
| | both | **0.624 [0.563, 0.684]** | 0.579 | 0.202 / 0.957 | |
| hybrid B scratch (Level 2) | Nigeria | 0.707 [0.638, 0.773] | 0.546 | 0.961 / 0.130 | 0.5089 |
| | Guinea-Bissau | 0.629 [0.515, 0.745] | 0.528 | 0.078 / 0.978 | |
| | both | **0.646 [0.585, 0.706]** | 0.560 | 0.708 / 0.413 | |
| labram A pre (Level 3; Study 2 baseline) | Nigeria | 0.642 [0.565, 0.715] | 0.516 | 0.031 / 1.000 | 0.7499 |
| | Guinea-Bissau | 0.474 [0.359, 0.587] | 0.517 | 0.078 / 0.957 | |
| | both | **0.582 [0.513, 0.643]** | 0.515 | 0.045 / 0.986 | |
| labram_ms A pre (Study 2) | Nigeria | 0.591 [0.512, 0.665] | 0.508 | 0.016 / 1.000 | 0.7907 |
| | Guinea-Bissau | 0.477 [0.364, 0.593] | 0.497 | 0.059 / 0.935 | |
| | both | **0.547 [0.477, 0.611]** | 0.503 | 0.028 / 0.978 | |

**Study 2 pair** (secondary, descriptive, no test; DECISIONS 10 Dec (4)): AUC `labram_ms` − `labram`, paired patient bootstrap 95% CI:
- Nigeria (219): **−0.051 [−0.079, −0.027]**;
- Guinea-Bissau (97): +0.003 [−0.033, +0.038];
- both (316): **−0.034 [−0.059, −0.011]**.

## Side notes (descriptive only)
- **Discrimination:** every model's AUC on both sites together lies between 0.55 and 0.65. All CIs for "both" exclude 0.5 except labram_ms (0.547 [0.477, 0.611]).
  - On Guinea-Bissau alone (97 patients) only hybrid's CI excludes 0.5 (lower bound 0.515); both LaBraM versions are below 0.5 there, with CIs covering 0.5.
  - Every model's AUC is higher on Nigeria than on Guinea-Bissau.
- **Thresholds do not transfer well.** Each threshold is set on 24 TUEP validation patients per fold, so the 25 per-job thresholds vary widely (e.g. shallow 0.16-0.98, hybrid 0.20-1.00). For 4 of 5 models the mean threshold gives low sensitivity (0.03-0.24) and high specificity (0.93-1.00) on T4, so balanced accuracy is 0.50-0.60.
- **hybrid works at different operating points on the two sites:** at the same threshold, Nigeria has sensitivity 0.961 / specificity 0.130 and Guinea-Bissau 0.078 / 0.978. Its probabilities are on a different level on the two sites' recordings (both Emotiv 14-channel, reduced to 10). This is described, not tested.
- **Study 2 pair:** on T4, `labram_ms` is below `labram` on Nigeria and on both sites (intervals exclude 0) and equal on Guinea-Bissau. On T1 the preregistered primary test showed no difference (−0.003, p 0.915, PC4/20). The T4 pair is secondary and descriptive: no test, no p.
- The T4 models are 10-channel copies trained on the same patients as their 19-channel versions (PC4/23). T4 therefore measures the transfer of the preregistered final settings to a reduced montage and new sites and devices; it is not the 19-channel models' T4.
- **Deviation:** T4 was opened before the T1-T3 drafts (DECISIONS 10 Dec, disclosed in both papers). Every T1-T3 result file was unchanged before and after (42 / 42).

## Files and outputs

| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| T4 scores | `PC4/units/t4_final_2026-12-10/t4_scores.csv` (and `NS_WORKSPACE\epilepsy\t4\t4_final_2026-12-10\`) | 15 rows | `ddadd553d183` |
| Study 2 pair | `…/t4_pair.csv` | 3 rows | `0e4f6b9d08e5` |
| Report | `…/t4_report.md` | 1 | `c388c7a624e4` |
| Full record (per-job thresholds, n_boot, gather) | `…/t4_analysis.json` | 1 | `2a701f5b4b71` |
| Gather | `…/gather_report.json`, `.md` | 2 | `0cdc8e8d7373`, `51a5856e0161` (= PC4/24) |
| Gather rerun (no scores) | `NS_WORKSPACE\epilepsy\t4\gather_pc4_25\` | 2 | identical to PC4/24 |

(SHA-256s are of the local files; git may store the text files with other line endings.)

## Checks

| Check | Result |
|---|---|
| Code at `ff792f4`, clean | yes |
| Gather without scores | 125 / 125, 0 refusals, = PC4/24 |
| `--scores` runs | 1 |
| Unscored patients | 0 in all 5 models (316 each); 1 of 317 not scorable |
| Earlier `PC4/units` files unchanged (SHA-256 before / after) | 42 / 42 |
| Privacy check (`shared/RULES.md`) | passed: no patient code in the 6 output files or this checkpoint; aggregate numbers only; no password |

## Problems
- None.

## Next
- Nothing released for PC4 after 25. T4 is now open for both studies; PC1/26 writes the drafts (T4 numbers only in the T4 cells and the one T4 paragraph).
