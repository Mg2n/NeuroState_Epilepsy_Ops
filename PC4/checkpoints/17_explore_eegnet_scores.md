# Checkpoint: PC4 / 17_explore_eegnet_scores.md

Status: DONE
Date and time: 2026-12-09 02:00, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **analysis at `2aec105`** (`2aec105009d256d7b389a0d62a00247ea0e2611b`), the commit recorded in PC4/16.
- It is checked out as a detached worktree in `NS_WORKSPACE\tools\tmp\pc4_17_code`, so the main checkout stays at the branch head `4963f98`.
- The jobs are at `62a949d`. No job was run here.

Ops repo commit at start: `fadb7a6`

**Exploratory, added after unblinding (DECISIONS 8 Dec).** This analysis is not preregistered. It was run **once** with `--scores`, as fixed in DECISIONS 8 Dec ("Exploratory EEGNet pair approved", point 5), and is reported whatever it shows.

## What was done
- **Dependencies:** PC4/16, PC1/22 and PC2/09 are DONE. The director released PC4/17 on 9 Dec at 00:35.
- **Step 1:** checked out `2aec105` (above). Wrote the pair list with `explore_eegnet.pair_job_list()`: 300 jobs, 150 `hybrid` + 150 `eegnet`, run B, both arms.
- **Step 2: archives.** The PC4 user downloaded both by browser from `NeuroState_Transfer/predictions/explore_eegnet/` into `NS_WORKSPACE\tools\tmp\`.
  - **Checks:** both match their senders' sizes and full SHA-256s (table below). `7z t` with the team password gave "Everything is Ok" for both, with no `progress.pt`. The password was given in the chat (rule 5a).
  - **Unpacked** into the new folder `NS_WORKSPACE\epilepsy\results_explore_eegnet\` (never into a Study 1 folder):
    - `pc1\`: 60 `conf_eegnet_B` folders, 300 files;
    - `pc2\pred_PC2_xeeg_2026-12-09\`: 90 `conf_eegnet_B` + 90 `conf_hybrid_B` folders, 900 files.
- **Step 3: gather, no scores.**
  - Inputs:
    - `--study1-results` = `tools\tmp\pc4_13_merge\pc1_L1..L3` (PC1's Study 1 jobs);
    - `--explore-results` = the two folders above;
    - `--jobs` = the pair list.
  - **Result: 300 / 300 jobs, 75 units, 0 problems.**
    - commit `62a949d` only; pool `attention` only; no superseded runs;
    - every pair on one machine: PC1 for seeds 0-1, PC2 for seeds 2-4;
    - 120 other Study 1 jobs in PC1's folders ignored (its `shallow` and `labram` jobs).
  - So the scored run could go ahead.
- **Step 4: one run with `--scores`** and the machine check:
  - `--pc3-hybrid` = `tools\tmp\pc4_14_gather\pc3_L1..L3` (PC3's Study 1 `hybrid` seeds 2-4);
  - `--side-variables` = PC4/03's `oof_side_variables.csv`;
  - 2,000 bootstrap resamples, seed 12345;
  - one run, exit 0, 2.8 min (01:48-01:51).
- **Step 5:** copied `explore_report.md`, `explore_t1.csv`, `explore_comparisons.csv` and `machine_check.csv` to `PC4/units/explore_eegnet_2026-12-09/`. They hold aggregate numbers and job IDs only, no patient code (privacy check).
- **Step 6: locked Study 1 outputs unchanged.** Nothing was rerun. The SHA-256 of the 8 files in `PC4/units/study1_final_2026-12-08/` is identical before and after: `analysis.json` `d60b52dfdf03`, `analysis_report.md` `c5ab759e7d9a`, `comparisons.csv` `71be08b6ed15`, `gather_report.json` `05fd27499cf8`, `gather_report.md` `a40622536f0b`, `t1_primary.csv` `e71d27e8fffd`, `t1_short_recordings.csv` `c30f5279d6c4`, `t2_t3.csv` `c6bc4925b41b`.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| PC1 archive (downloaded) | `NS_WORKSPACE\tools\tmp\pred_PC1_xeeg_2026-12-08.7z` | 698,161 bytes, 1 part | `1879d5281c66` (= PC1/22) |
| PC2 archive (downloaded) | `NS_WORKSPACE\tools\tmp\pred_PC2_xeeg_2026-12-09.7z` | 2,101,569 bytes, 1 part | `f61ef872a3c8` (= PC2/09) |
| Exploratory job folders | `NS_WORKSPACE\epilepsy\results_explore_eegnet\pc1\`, `...\pc2\pred_PC2_xeeg_2026-12-09\` | 60 + 180 folders | - |
| Pair list | `NS_WORKSPACE\tools\tmp\pc4_17\pair_jobs.csv` | 300 rows | `e0dd94b54452` |
| Gather report (no scores) | `NS_WORKSPACE\tools\tmp\pc4_17\gather\` | 2 | - |
| Scored outputs | `NS_WORKSPACE\tools\tmp\pc4_17\scores\` | 5 | - |
| **In git** | `PC4/units/explore_eegnet_2026-12-09/` | 4 files | `explore_report.md` `4f30a7aefa8b`, `explore_t1.csv` `efb1985d0571`, `explore_comparisons.csv` `a637fadfee67`, `machine_check.csv` `24ab6ba887a8` |

## Numbers that matter
**Every table below: Exploratory, added after unblinding (DECISIONS 8 Dec).** Source: `explore_report.md`, `explore_t1.csv`, `explore_comparisons.csv`, `machine_check.csv`.

**T1** (199 patients, 3 repeats x 5 folds; seeds averaged per fold; AUC pooled per repeat, mean over repeats; patient bootstrap 95% CI):

| Model | Arm | T1 AUC [95% CI] | Bal. acc. at thr | Sens / spec at thr | Sens at 90% spec | ECE |
|---|---|---|---|---|---|---|
| `hybrid` | scratch | 0.569 [0.500, 0.637] | 0.548 | 0.233 / 0.862 | 0.193 | 0.196 |
| `eegnet` | scratch | 0.569 [0.504, 0.633] | 0.542 | 0.273 / 0.811 | 0.180 | 0.179 |
| `hybrid` | pre | 0.626 [0.554, 0.697] | 0.556 | 0.273 / 0.838 | 0.233 | 0.070 |
| `eegnet` | pre | 0.637 [0.565, 0.705] | 0.584 | 0.327 / 0.842 | 0.220 | 0.057 |
| side variables (no EEG), run B | - | 0.725 [0.657, 0.790] | - | - | - | - |

**hybrid vs eegnet** (run B; corrected resampled t-test, two-sided, 15 fold-repeats; paired patient bootstrap; Holm over these 2):

| Comparison | Mean per-fold AUC (hybrid / eegnet) | Difference (mean per fold) | Bootstrap difference [95% CI] | t | p | Holm p | Folds hybrid better / worse |
|---|---|---|---|---|---|---|---|
| scratch | 0.575 / 0.582 | -0.007 | -0.001 [-0.054, +0.053] | -0.30 | 0.768 | 0.863 | 6 / 8 |
| pre | 0.637 / 0.650 | -0.013 | -0.011 [-0.044, +0.022] | -0.81 | 0.432 | 0.863 | 5 / 9 |

- **Adding microstates to EEGNet shows no benefit in either arm.** Both differences are slightly negative, and both intervals include 0. For `pre`, the interval rules out a gain larger than about 0.02.
- Both models stay below the side-variable reference (0.725).
- The `hybrid` rows differ a little from Study 1's (0.565 scratch, 0.632 pre), because seeds 2-4 here are PC2's reruns, not PC3's jobs (rule 11).

**Machine check** (no labels read): PC2 vs PC3 `hybrid` B seeds 2-4, the same job IDs at the same commit; per job, the predicted probability on every row, about 240 rows per job:

| Arm | Job pairs | Identical | Max abs diff (max / median) | Median abs diff (median / max) | Pearson r (min / median) |
|---|---|---|---|---|---|
| all | 90 | 0 | 1.000 / 0.443 | 0.039 / 0.303 | 0.472 / 0.912 |
| pre | 45 | 0 | 0.907 / 0.434 | 0.035 / 0.303 | 0.496 / 0.918 |
| scratch | 45 | 0 | 1.000 / 0.491 | 0.043 / 0.272 | 0.472 / 0.890 |

- **No job is reproduced exactly on the other machine.** Agreement is usually high (median r 0.91; median absolute difference at most 0.05 in 54 of 90 jobs), but 21 of 90 jobs have r < 0.8.
- By seed, the median r is 0.90 (seed 2), 0.87 (seed 3) and 0.93 (seed 4).
- So the same commit, data and seeds on two GPUs (PC2 RTX 5070 vs PC3) give noticeably different models for some folds.
- This is why rule 11 keeps both sides of a pair on one machine. It is also worth a sentence in the paper: single-run differences of a few AUC points between machines are within this noise.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this ops commit | passed (only `PC4/` files staged; pattern: no hits; aggregate numbers and job IDs only) |
| Password not in any staged file (diff checked) | yes |
| Archive sizes and full SHA-256 = PC1/22 and PC2/09 | 2 / 2 equal |
| `7z t` with the team password; no `progress.pt` | OK, 2 / 2 (300 and 900 files) |
| Gather, no scores | 300 / 300, 75 units, **0 problems**, `62a949d`, attention, one machine per unit |
| `--scores` run once | yes, exit 0 |
| Label "Exploratory, added after unblinding (DECISIONS 8 Dec)" on every table | yes: first line of each CSV; every section of the report |
| Locked Study 1 outputs (`PC4/units/study1_final_2026-12-08/*`) | SHA-256 identical before / after, 8 / 8 |
| No T4; no Study 2 job read | yes (the pair code refuses both) |

## Code pushed to NeuroState_V2
- None. The run used `2aec105` unchanged.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Received** by browser from `NeuroState_Transfer/predictions/explore_eegnet/`: `pred_PC1_xeeg_2026-12-08.7z` and `pred_PC2_xeeg_2026-12-09.7z`. Their SHA-256s equal the senders'.
- Sent: nothing.

## Problems and deviations
- **Worktree.** `2aec105` is checked out as a detached git worktree (`tools\tmp\pc4_17_code`), not in the main checkout, which stays at `4963f98`. Remove it with `git worktree remove` when no longer needed.
- **Machine check finding** (above): PC2's and PC3's `hybrid` predictions differ, sometimes a lot, for the same job. This is not a pipeline error: every check passed and the commit, seeds and package match. GPU training is not bit-reproducible across machines.
- **D:** had 158 GB free at the start (the PC4 user freed space). Nothing was deleted by this prompt.

## Questions for the director
- None for the analysis. The machine check result may deserve a line in the Study 1 paper's methods or limitations.

## Next
- No PC4 prompt is left without a checkpoint.
- Remove the `pc4_17_code` worktree when no longer needed.
