# Checkpoint: PC4 / 22_followups_scores.md

Status: DONE
Date and time: 2026-12-10 00:25, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: **`c5a4fbb`** (`c5a4fbb1d764e16ac3816c7ff606fd730fec710f`, the PC4/21 commit; clean checkout). No code written.
Ops repo commit at start: `4a537db`

**Exploratory, added after unblinding (DECISIONS 9 Dec).** Each module was run once with scores. Study 1 T1-T3 and TUSZ eval only; **T4 not computed**. No Study 2 job was used.

## What was done
- **Dependencies:** PC4/20, PC4/21, PC1/24 and PC3/08 are DONE; the director's answers to PC1/24 are in DECISIONS 9 Dec. The 2 CPU `_msoff` folders are accepted, so comparison 4 stays in and Holm is over 4.
- **Step 1, archives** (downloaded by the PC4 user from `NeuroState_Transfer/predictions/explore_followups/` into `NS_WORKSPACE\tools\tmp\`):

  | Archive | Bytes | SHA-256 | = sender |
  |---|---|---|---|
  | `pred_PC1_xfu_2026-12-09.7z` | 26,529,602 | `cbb0d6b44b0996a3...` | PC1/24, yes |
  | `pred_PC3_xfu_2026-12-09.7z` | 523,921 | `0b9f6e7642997b1c...` | PC3/08, yes |

  - `7z t`: "Everything is Ok" for both (PC1: 50 folders, 130 files; PC3: 45 folders, 135 files). The password was given in the chat.
  - Unpacked into the new folder `NS_WORKSPACE\epilepsy\explore_followups\` (`pc1\`, `pc3\`): 30 + 45 `_msoff` folders and 20 `_tusz_eval` folders; no `.pt` or `progress.pt*` file.
- **Cost table** (`cost_table.py`, on PC4, no labels): see below. It was run before the scored runs and given to `hybrid_vs_labram.py --cost`.
- **Step 2, gather without scores:**
  - **`hybrid_vs_labram.py`**, with the same Study 1 folders and `jobs.csv` as PC4/15:
    - **780 / 780 Study 1 jobs, 0 problems**;
    - `hybrid` B `pre` 75 (s0-1 PC1, s2-4 PC3, 15 each); `labram` A `pre` 75;
    - **ablation 75 / 75 folders**, each matching its job (id, machine, commit, patients, labels); **Holm family 4**.
  - **`seizure_followup.py`**: **20 / 20 folders**, one split lock `576f979556c2`, identical windows; 43 TUSZ eval patients, 102,150 windows.
    - The 20 checkpoint SHA-256s equal PC1/24's table.
    - All were written at `c5a4fbb`.
    - `machine` is PC1's Windows host name, which the director accepted.
  - **Ablation folders, per device** (from `msoff.json`; the director asked for this):

    | Machine | Device | Folders | Largest self-check difference |
    |---|---|---|---|
    | PC1 | cuda | 28 | 7.0e-05 |
    | PC1 | cpu | 2 (`conf_hybrid_B_r0_f0_s1_pre`, `conf_hybrid_B_r0_f3_s1_pre`) | 3.4e-07 |
    | PC3 | cuda | 45 | 0.0 |

    All 75 are at `c5a4fbb` with `dirty` = false. The tolerance is 1e-04.
- **Scored runs, one each:**
  - `hybrid_vs_labram.py --scores --ablation ... --side-variables ... --cost ...`: exit 0, 4 min;
  - `seizure_followup.py --scores`: exit 0, 1 min.
  - Outputs are in `NS_WORKSPACE\epilepsy\followups_2026-12-10\` (`hybrid_vs_labram\`, `seizure\`).
- **Step 3:** copied the 17 aggregate files to `PC4/units/followups_2026-12-10/`. They have no per-patient rows and no patient IDs. The 23 earlier files in `PC4/units/` (Study 1, Study 2, EEGNet, the choices) are **unchanged** (SHA-256 before = after).
- **Consistency:** labram A pre T1 AUC 0.643 [0.577, 0.710] equals PC4/15. The side-variable rows (A 0.756, B 0.725) equal PC4/15 and PC4/17.

## Results 1: hybrid next to LaBraM (T1, Study 1 confirmation jobs)
Seeds are averaged per fold, 15 fold-repeats. The test is the corrected resampled t-test; the interval is a paired patient bootstrap (2000 resamples, seed 12345). **Holm over 4** on the t-test p. "diff" is the mean over folds of the fold AUC difference. "bootstrap diff" is the difference of the pooled T1 AUC (per repeat, mean over repeats).

| # | Comparison (a vs b) | diff | bootstrap diff [95% CI] | t | p | Holm p | folds better / worse |
|---|---|---|---|---|---|---|---|
| 1 | hybrid B pre vs labram A pre | -0.024 | -0.012 [-0.067, +0.046] | -0.73 | 0.477 | 1.000 | 5 / 9 |
| 2 | side variables + hybrid B pre vs side variables alone (run B) | +0.010 | +0.010 [-0.015, +0.036] | +0.67 | 0.513 | 1.000 | 9 / 6 |
| 3 | side variables + labram A pre vs side variables alone (run A) | +0.026 | +0.018 [-0.009, +0.047] | +1.40 | 0.183 | 0.731 | 12 / 3 |
| 4 | hybrid B pre with the microstate input zero vs as trained | -0.014 | -0.057 [-0.112, -0.004] | -0.89 | 0.389 | 1.000 | 4 / 11 |

- **No comparison survives Holm.** hybrid is not distinguishable from LaBraM, and neither model adds to the side variables beyond chance.
- **Comparison 4** is the one place where the two summaries disagree:
  - The pooled-AUC bootstrap interval excludes 0 (-0.057 [-0.112, -0.004]).
  - The decided test, on fold AUCs, does not (diff -0.014, p 0.389, Holm 1.000).
  - So zeroing the microstate input changes the ranking within a fold little, but it lowers the pooled AUC a lot (0.632 to 0.575). That suggests the microstate input mainly sets the level of the scores, and that level differs between folds.
  - This is a descriptive reading. The preregistered-style decision is the Holm p, and it is 1.000.

**T1 AUC [95% CI]**, pooled per repeat and averaged over 3 repeats; 199 patients:

| Version | AUC [95% CI] |
|---|---|
| hybrid B pre | 0.632 [0.558, 0.703] |
| labram A pre | 0.643 [0.577, 0.710] |
| side variables B | 0.725 [0.657, 0.790] |
| side variables A | 0.756 [0.692, 0.818] |
| side variables B + hybrid B pre | 0.735 [0.666, 0.800] |
| side variables A + labram A pre | 0.774 [0.713, 0.828] |
| average of hybrid B pre and labram A pre | 0.648 [0.578, 0.714] |
| hybrid B pre, microstate input zero | 0.575 [0.516, 0.635] |

**T1 secondary metrics** (Study 1 rule: validation threshold at 90% specificity):

| Version | Balanced acc. at thr. | Sens. at thr. | Spec. at thr. | Sens. at 90% spec. | ECE |
|---|---|---|---|---|---|
| hybrid B pre | 0.557 | 0.297 | 0.818 | 0.227 | 0.078 |
| labram A pre | 0.599 | 0.353 | 0.845 | 0.277 | 0.091 |

**T2 / T3** (Study 1 rules):

| Version | T2 share of normals flagged [min, max over folds] (n 148) | T3 combined (52) | T3 held-out (23) | T3 TUEP (29) |
|---|---|---|---|---|
| hybrid B pre | 0.111 [0.014, 0.237] | 0.245 | 0.177 | 0.299 |
| labram A pre | 0.168 [0.007, 0.514] | 0.305 | 0.241 | 0.356 |

**Agreement** (T1 patient probabilities, 199 patients per repeat; each model flags at its own validation threshold):

| Repeat | Pearson r | Epilepsy: both / hybrid only / labram only / neither | Control: both / hybrid only / labram only / neither |
|---|---|---|---|
| 0 | 0.590 | 18 / 10 / 6 / 66 | 3 / 11 / 4 / 81 |
| 1 | 0.592 | 28 / 7 / 16 / 49 | 10 / 9 / 10 / 70 |
| 2 | 0.729 | 25 / 1 / 13 / 61 | 11 / 10 / 8 / 70 |
| mean | 0.637 | 23.7 / 6.0 / 11.7 / 58.7 | 8.0 / 10.0 / 7.3 / 73.7 |

**Cost table** (`cost_table.py` on PC4: Intel CPU, 8 threads; RTX 2060; torch 2.14.1+cu130). Times are for scoring 210 random windows, i.e. one 14-minute recording, as the median of 5 repetitions after one warm-up; EEG reading and filtering are not included:

| Model | Parameters: network + attention pool = total | File size | CPU time | GPU time |
|---|---|---|---|---|
| hybrid | 8,370 + 74,691 = 83,061 | 347,423 bytes (0.35 MB) | 0.086 s | 0.010 s |
| labram | 5,820,338 + 51,987 = 5,872,325 | 23,563,697 bytes (23.6 MB) | 1.277 s | 0.107 s |

- LaBraM has about 71x the parameters, a 68x larger file, and is about 15x slower on the CPU (11x on the GPU). Both are well under a second on the GPU per recording.

## Results 2: microstates in seizure detection (TUSZ eval, stage 1 models)
Window AUC, seizure vs background, over all 102,150 windows, per seed. A model's score is the mean over seeds 0-4. The interval is a paired patient bootstrap (43 patients, stratified on whether a patient has seizures, 2000 resamples, seed 12345), with a two-sided p. **Holm over 2.**

| With vs without microstates | AUC with | AUC without | diff [95% CI] | p | Holm p | seeds of "with" above the best "without" |
|---|---|---|---|---|---|---|
| hybrid vs eegnet | 0.915 | 0.913 | +0.002 [-0.005, +0.012] | 0.636 | 1.000 | 2 / 5 |
| labram_ms vs labram | 0.930 | 0.933 | -0.003 [-0.010, +0.004] | 0.507 | 1.000 | 0 / 5 |

- **Microstates do not improve seizure detection,** neither in the small CNN nor in LaBraM. Both differences are within ±0.003, and both intervals include 0.

**Window AUC per seed:**

| Model | s0 | s1 | s2 | s3 | s4 | mean |
|---|---|---|---|---|---|---|
| eegnet | 0.907 | 0.918 | 0.920 | 0.910 | 0.912 | 0.913 |
| hybrid | 0.922 | 0.912 | 0.908 | 0.921 | 0.912 | 0.915 |
| labram | 0.936 | 0.922 | 0.933 | 0.938 | 0.934 | 0.933 |
| labram_ms | 0.931 | 0.930 | 0.925 | 0.929 | 0.934 | 0.930 |

**Events at threshold 0.5** (8 s minimum, any overlap, no merging; 344 reference events; 107.2 h of background). Each cell is event sensitivity / false alarms per 24 h:

| Model | s0 | s1 | s2 | s3 | s4 | mean |
|---|---|---|---|---|---|---|
| eegnet | 0.703 / 165 | 0.674 / 133 | 0.730 / 249 | 0.683 / 178 | 0.756 / 244 | 0.709 / 194 |
| hybrid | 0.651 / 68 | 0.669 / 183 | 0.706 / 184 | 0.645 / 78 | 0.680 / 116 | 0.670 / 126 |
| labram | 0.753 / 283 | 0.828 / 586 | 0.797 / 438 | 0.782 / 367 | 0.895 / 866 | 0.811 / 508 |
| labram_ms | 0.797 / 386 | 0.759 / 237 | 0.785 / 392 | 0.837 / 630 | 0.802 / 461 | 0.796 / 421 |

**Matched operating points** (mean over seeds; the thresholds were scanned from 0.99 down to 0.01; the targets are the without-microstates model's means at 0.5):

| Pair | Target sensitivity | FA/24h at matched sensitivity (with / without) | Target FA/24h | Sensitivity at matched FA/24h (with / without) |
|---|---|---|---|---|
| hybrid vs eegnet | 0.709 | 190.1 / 196.9 | 193.7 | 0.708 / 0.711 |
| labram_ms vs labram | 0.811 | 492.6 / 507.6 | 508.0 | 0.814 / 0.811 |

- At matched operating points the two members of each pair are practically the same. The differences at 0.5 come from where each model's threshold falls, not from better detection.
- The false-alarm rates are high for all models (126-508 per 24 h at 0.5); none is usable as a clinical detector as it stands. Per-seed rows are in `seizure_matched.csv`.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Unpacked prediction folders | `NS_WORKSPACE\epilepsy\explore_followups\` (`pc1\`, `pc3\`) | 95 folders, 265 files | archives above |
| Full outputs | `NS_WORKSPACE\epilepsy\followups_2026-12-10\` | 17 files | as below |
| Gather-only reports | `NS_WORKSPACE\tools\tmp\pc4_22\hvl_gather\`, `seizure_gather\` | 2 + 2 files | - |
| Cost table | `NS_WORKSPACE\tools\tmp\pc4_22\cost_table.csv` (= `hvl_cost.csv`) | 2 rows | `844afdd4e402` |
| Run logs | `NS_WORKSPACE\tools\tmp\pc4_22\hvl_scores.log`, `seizure_scores.log` | - | - |
| Units | `PC4/units/followups_2026-12-10/hybrid_vs_labram/` (9 files), `seizure/` (8 files) | 17 files | `hvl_comparisons.csv` `207c628decf3`, `hvl_t1.csv` `6407caab5df9`, `seizure_comparisons.csv` `25e4296464b2`, `seizure_window_auc.csv` `ac0bd684b0f8` |

## Checks run
| Check | Result |
|---|---|
| Archive SHA-256 = PC1/24, PC3/08 | yes, 2 / 2 |
| `7z t` | "Everything is Ok", 2 / 2 |
| Gather (no scores) | 780 / 780, 0 problems; 75 + 75 + 75 ablation; seizure 20 / 20 |
| Checkpoint SHA-256 in `predictions.json` = PC1/24 | yes, 20 / 20 |
| Scored runs | one each, exit 0 |
| Every table labelled "Exploratory, added after unblinding (DECISIONS 9 Dec)" | yes (first line of every csv, every report) |
| T4 | not computed; no T4 column in any output |
| Earlier `PC4/units/` files | 23 / 23 SHA-256 unchanged |
| Privacy check on this commit | passed (pattern search prints nothing; no per-patient rows) |
| Password | only on the 7-Zip command line; not in any file |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Received** by browser from `NeuroState_Transfer/predictions/explore_followups/`: the two archives above, SHA-256 equal. The password was given in the chat.
- Sent: nothing.

## Problems and deviations
- The Drive folder `NeuroState_Transfer` is not on PC4's Google Drive mount, so the PC4 user downloaded the archives by browser, as before.
- Comparison 4: the pooled-AUC bootstrap and the fold-level t-test point the same way but disagree on significance (see Results 1). Both are reported. The Holm p (1.000) is the decided result.

## Questions for the director
- None.

## Next
- No PC4 prompt is released after 22. Waiting for the director.
