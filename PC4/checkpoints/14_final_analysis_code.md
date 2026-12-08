# Checkpoint: PC4 / 14_final_analysis_code.md

Status: DONE
Date and time: 2026-12-08 18:10, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **code and gathering at `ae732dc`** (`ae732dcd14380f4ac182eed47f78b6ae529c4fe5`, branch `claude/zealous-hawking-8ht0u0`, pushed). The jobs themselves are at `62a949d` (all deep jobs, Level 0 screening) and `e4ea966` (Level 0 confirmation). No job was run.

Ops repo commit at start: `0ff7f13`

**No score was computed or read in this prompt.** The real data went only through the gathering step: completeness and refusal checks, no metric. Scores were computed only on the planted fake job folders of the tests.

## What was done
- **Dependencies:**
  - PC4/13 is DONE.
  - PC1/21 and PC3/07 are DONE.
  - `shared/DECISIONS.md` 8 Dec: "Study 1 confirmation complete".
- **Step 1: `experiments/epilepsy/final_analysis.py`** (new, PC4's file), from saved predictions only. The main parts are:
  - **Gathering.**
    - Function: `gather` (always runs; reads no metric).
    - Method: `merge.merge` + `merge.late_fusion` over the folders and `jobs.csv`.
    - **Refuses** (exception `Refused`, CLI exit 2, nothing written) on:
      - `jobs.csv` rounds other than `scr` / `l0` / `conf` (so no `t4_`, `s1_`, `s2*`);
      - any Study 2 job folder among the folders;
      - any merge problem, including:
        - `t4_early`: a T4 row or `t4_` job;
        - `pool`: a deep job not on gated attention. A mean-pool original superseded by its `_rerun<k>` is not used and is not a problem.
        - `missing`, `duplicate`, `unexpected`, `lock`, `machine`, `commit`, `label`;
      - any job used whose commit, counted by `merge.rule12_commit`, is not in `ALLOWED_COMMITS = (62a949d…,)`. So a Level 0 job at `e4ea966` is accepted (DECISIONS 7 Dec). A deep job at `e4ea966`, or any other commit, is refused.
    - The output folder must be new.
    - **Without `--scores`** only `gather_report.md` / `.json` are written: counts, commits, superseded, late-fusion folds.
  - **Seed ensemble** (`fold_ensembles`): per (model, run, arm, repeat, fold), every probability column is the mean over the fold's seeds (`merge._ensemble`). Every expected seed must be present. Rows other than `val` / T1 / T2 / T3 are refused.
  - **Validation threshold** (`fold_threshold`): per fold, `scoring.threshold_at_specificity` on that fold's seed-ensembled **validation** rows only. It is applied to that fold's T1, T2 and T3 patients.
  - **T1 primary** (`t1_row`, `_auc_with_ci`):
    - AUC pooled over the 5 folds of each repeat, then the mean over the 3 repeats;
    - patient bootstrap 95% interval, from `stats.bootstrap_ci` over patients x repeats (2,000 resamples, seed 12345);
    - mean over repeats of: balanced accuracy, sensitivity and specificity at the validation threshold, sensitivity at 90% specificity (`scoring.sens_at_specificity`), and ECE (`scoring.expected_calibration_error`);
    - a column showing whether the interval excludes 0.5. The primary hypothesis is not corrected.
  - **Versions** (`confirmation_versions`): each level's chosen model and run from the recorded choice; deep levels with both arms, each marked `chosen`.
  - **Reference rows** (`reference_rows`): the side-variable model (no EEG; PC4/03 `oof_side_variables.csv`), runs A, B and C. It uses the same pooled AUC and bootstrap code, and appears in both T1 tables (amendment 1).
  - **Short recordings** (`t1_short_rows`): the same T1 AUC and interval from `prob_1m`, `prob_2m`, `prob_5m`, `prob_10m` and `prob` (14 min).
  - **T2 / T3** (`t2_t3_row`), at each fold's validation threshold:
    - T2: share of the normals flagged, mean over the 15 fold-repeats (min and max too);
    - T3 held-out: share flagged, mean over the fold-repeats;
    - T3 TUEP: each patient in its own T1 fold (the T3 rows whose patient is also in that job's T1 rows), pooled per repeat, then the mean over repeats.
  - **Comparisons** (`comparison_specs`, `comparisons`), with `merge.run_comparison`:
    - seeds averaged per fold first;
    - corrected resampled t-test on the per-fold T1 AUC differences;
    - paired patient bootstrap of the difference;
    - two-sided;
    - Holm (`stats.holm`) across all of them, beside the uncorrected p.
    - The comparisons are:
      - **1, 2** (screening): run B vs A and C vs B, per model and arm, late fusion included. The secondary versions (Koenig, LaBraM `rand`) are left out.
      - **3** (confirmation): `pre` vs `scratch`, each deep level winner.
      - **4** (confirmation): each level vs the level below, at the chosen arm.
      - **5**: hybrid vs EEGNet, in confirmation if both are level winners, else in screening at each model's recorded choice.
  - **CLI** `main`; `--scores` writes `t1_primary.csv`, `t1_short_recordings.csv`, `t2_t3.csv`, `comparisons.csv`, `analysis_report.md` and `analysis.json`.
- **`stats.py`** (PC3's file, the small addition the prompt allows): new `holm(pvalues)`. It is Holm step-down, keeps the input order, caps at 1, and leaves NaN out of the family. The docstring is updated.
- **Step 2: tests**, new `tests/test_final_analysis.py`, 17 tests on a planted world of fake job folders. The world has 260 jobs:
  - screening: shallow A/B/C, EEGNet C, hybrid B, `spectral_gbm` A/B;
  - confirmation: shallow A both arms and `spectral_gbm` A, 3 x 5 x 5;
  - Level 0 confirmation at `e4ea966`.

  What the tests check against hand computations:
  - Holm on a hand example (0.01, 0.04, 0.03, NaN, 0.005 → 0.03, 0.06, 0.06, NaN, 0.02), with the cap and the bounds.
  - Seed ensemble = the mean of the 5 planted seeds; it is not seed 0 alone.
  - Threshold:
    - it equals the planted 0.50 + 0.01 f, which is 90% specificity on the validation patients;
    - changing every T1 / T2 / T3 value leaves it unchanged;
    - without validation rows it is refused.
  - T1 AUC = the mean over repeats of the pair-counting AUC of the pooled seed ensembles. Balanced accuracy, sensitivity and specificity at the threshold match by hand. So does the side-variable reference row.
  - T2 share (13/30), T3 held-out share (7/15) and the TUEP T3 share, all by hand.
  - Short recordings: 5 rows per version; the 14-minute row equals the primary AUC.
  - Comparisons:
    - 6 rows in order: 1, 2, 1, 3, 4, 5;
    - comparison 3's t and p equal the Nadeau-Bengio formula on the hand per-fold AUC differences;
    - `p_holm` equals `stats.holm` of the p column;
    - the level comparison counts `e4ea966` as `62a949d`.
  - **Refused:** a planted T4 row; a `t4_` job in `jobs.csv`; a Study 2 folder; a mean-pool job; another commit; a deep unit at `e4ea966`; a Level 0 unit at another commit; a missing job. A superseded mean-pool original is not refused.
  - CLI:
    - without `--scores` it writes only the gather report, with no metric;
    - an existing output folder is refused;
    - with `--scores` it writes the four tables, marked FAKE DATA, with no T4.
- **Step 3:** whole suite with `--basetemp`, then commit and push (`ae732dc`).
- **Step 4: gathering, with no scores.**
  - **PC3 archives:** the PC4 user downloaded PC3/07's three archives by browser into `NS_WORKSPACE\tools\tmp\`. Their SHA-256s and sizes equal PC3/07's. `7z t` passed with the team password (given in the chat). They were unpacked into three new folders, `NS_WORKSPACE\tools\tmp\pc4_14_gather\pc3_L1`, `pc3_L2` and `pc3_L3`.
  - **PC1's three archives** were received and checked in PC4/13 (`pc4_13_merge\pc1_L1..L3`).
  - **Jobs list:** PC4/09's 255 screening jobs, plus the 525 confirmation jobs from `jobs.make_job_list`.
  - **Run:** `final_analysis` without `--scores`, over every Study 1 folder; the command is below.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| PC3 archives (downloaded) | `NS_WORKSPACE\tools\tmp\pred_PC3_conf_L{1,2,3}_*.7z.001` | 3 files | `df9d4a3620c2` / `0e5e7c01f518` / `ea789d44e6bf` |
| PC3 job folders (unpacked) | `NS_WORKSPACE\tools\tmp\pc4_14_gather\pc3_L{1,2,3}\` | 3 x 90 folders, 3 x 450 files | - |
| Study 1 jobs list | `NS_WORKSPACE\tools\tmp\pc4_14_gather\jobs.csv` | 780 rows | `eaa0ee487e0b` |
| Gather report (no scores) | `NS_WORKSPACE\tools\tmp\pc4_14_gather\out\gather_report.md` / `.json` | 1 + 1 | - |
| Helper scripts (jobs list; comparison list, names only) | `NS_WORKSPACE\tools\tmp\pc4_14\make_jobs.py`, `specs.py` | 2 | - |

## Numbers that matter
**Tests:**
- new: 17 passed;
- whole suite at `ae732dc`: **443 passed, 4 failed (known cbramod cuDNN), 8 skipped**. At PC4/13 it was 426 passed, so this adds exactly the 17 new tests.

**Gathering:** source `gather_report.md` / `.json`, from `final_analysis` without `--scores`.
- **Jobs finished: 780 / 780; problems: 0.**
  - confirmation (`conf`): 525 / 525 = 450 deep + 75 Level 0;
  - screening: `scr` 195 / 195 + `l0` 60 / 60 = 255.
- Late-fusion folds (screening): 30.
- Superseded earlier runs, not used: 70. These are the mean-pool and older Level 0 originals, as in PC4/10.
- Commits:
  - `62a949d` at levels 0-3;
  - `e4ea966` at level 0 only (Level 0 confirmation);
  - nothing else.
- **Metadata** (`results.json` only):

  | Source | Jobs | Commit | Pooling | Status |
  |---|---|---|---|---|
  | PC3 | 270 (`shallow` / `hybrid` / `labram`, 90 each) | `62a949d` | `attention` | done |
  | PC1 | 180 (PC4/13) | `62a949d` | `attention` | done |

  - One split lock throughout, `576f979556c2`.
- **What `--scores` will compute** (names only, from `comparison_specs` / `confirmation_versions`; no metric):
  - **41 comparisons** in the Holm family:

    | # | What | Count |
    |---|---|---|
    | 1 | run B vs A: 3 Level 0 models; 6 deep models x 2 arms; late fusion x 2 arms | 17 |
    | 2 | run C vs B | 17 |
    | 3 | `pre` vs `scratch`: shallow A, hybrid B, labram A | 3 |
    | 4 | levels 1 vs 0, 2 vs 1, 3 vs 2 | 3 |
    | 5 | hybrid B scratch vs EEGNet C scratch, screening | 1 |

  - **7 confirmation versions:** `spectral_gbm` A (chosen); `shallow` A scratch (chosen) / pre; `hybrid` B scratch (chosen) / pre; `labram` A scratch / pre (chosen).
  - Plus 3 side-variable reference rows (runs A-C).

**The exact command that will produce the real tables** (only on the team's go; `--out` must be a new folder):

```
cd NS_WORKSPACE\code\NeuroState_V2   (at ae732dc or later)
python -m experiments.epilepsy.final_analysis ^
  --results NS_WORKSPACE\epilepsy\screening_all\PC1 NS_WORKSPACE\epilepsy\screening_all\PC2\pred_PC2_scr_att_2026-12-07 ^
            NS_WORKSPACE\epilepsy\screening_all\PC3 NS_RESULTS ^
            NS_WORKSPACE\tools\tmp\pc4_13_merge\pc1_L1 NS_WORKSPACE\tools\tmp\pc4_13_merge\pc1_L2 NS_WORKSPACE\tools\tmp\pc4_13_merge\pc1_L3 ^
            NS_WORKSPACE\tools\tmp\pc4_14_gather\pc3_L1 NS_WORKSPACE\tools\tmp\pc4_14_gather\pc3_L2 NS_WORKSPACE\tools\tmp\pc4_14_gather\pc3_L3 ^
  --jobs NS_WORKSPACE\tools\tmp\pc4_14_gather\jobs.csv ^
  --choice <ops repo>\PC4\units\choice_scr_2026-12-07.json ^
  --side-variables NS_RESULTS\checks\side_variables_2026-12-05_0147\oof_side_variables.csv ^
  --out NS_WORKSPACE\epilepsy\study1_final_<date> --scores
```

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on the NeuroState_V2 commit | passed (3 code / test files staged; pattern: no hits) |
| Privacy check on this ops commit | passed (only `PC4/` text files staged; pattern: no hits) |
| Password not in any staged file (diff checked) | yes, both commits |
| New tests `test_final_analysis.py` | 17 passed |
| Whole suite at `ae732dc` (`--basetemp NS_WORKSPACE\tools\tmp\pc4_14_pytest_full`) | 443 passed, 4 failed (known cbramod cuDNN "unable to find an engine"), 8 skipped |
| Pushed; branch in sync with origin | yes |
| PC3 archives: size and SHA-256 = PC3/07 | 3 / 3 equal (1,052,641 / 1,053,153 / 1,043,025 bytes) |
| PC3 archives: `7z t` with the team password; 90 folders, 450 files, no `progress.pt` | OK, 3 / 3 |
| Gathering, no scores | 780 / 780, **0 problems**, 0 refusals |
| No metric file written for real data (gather output folder holds only `gather_report.md` / `.json`) | yes |

## Code pushed to NeuroState_V2
- `ae732dc` (branch `claude/zealous-hawking-8ht0u0`): `final_analysis.py` (new), `stats.holm`, `tests/test_final_analysis.py`.
  - Changed functions in `stats.py`: new `holm`, plus the docstring.
  - `final_analysis.py` is all new: `gather`, `gather_summary`, `fold_ensembles`, `fold_threshold`, `_auc_with_ci`, `t1_row`, `t1_short_rows`, `reference_rows`, `t2_t3_row`, `confirmation_versions`, `comparison_specs`, `comparisons`, `analyse`, `write_gather`, `write_tables`, `run`, `main`.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Received** from `NeuroState_Transfer/predictions/` by browser: `pred_PC3_conf_L1_2026-12-07.7z.001`, `pred_PC3_conf_L2_2026-12-07.7z.001` and `pred_PC3_conf_L3_2026-12-08.7z.001`. The SHA-256s equal PC3/07's.
- Sent: nothing.

## Problems and deviations
- **Tests use planted fake job folders, not the fake EEG package.** That way every number has a hand value. The prompt asks for "tests on the fake package". The planted folders have the same file format and the same merge path, but no model is trained. The end-to-end jobs on the fake package are already covered by `test_merge.py` / `test_choice.py`.
- **D: is down to 7.5 GB free** (12.7 GB at PC4/13). Each whole-suite run leaves about 5 GB of pytest temp folders in `NS_WORKSPACE\tools\tmp`, mostly fake packages. With the earlier ones that is over 30 GB of throw-away data, which the PC4 user chose to keep (7 Dec). The real tables need only a few MB, but the next whole-suite run may not fit. PC4 suggests deleting the `pc4_*_pytest*` folders before the next code prompt; this needs the PC4 user's OK.

## Questions for the director
1. **Comparison 5, which EEGNet?** The prompt says "hybrid vs EEGNet at their chosen run and arm". The code takes each model's own recorded screening choice: hybrid B scratch vs EEGNet C scratch. This reading pairs two runs, so the contrast is not only "adding microstates".
   - The other reading is hybrid B scratch vs EEGNet B scratch: the same run and arm, adding microstates only.
   - Which one? The change is one line in `comparison_specs`, made before any score.
2. **The comparisons 1-2 family:**
   - **Included:** late fusion (a Level 2 model in the preregistration table).
   - **Left out:** the secondary versions (Koenig features, LaBraM `rand`).
   - **Holm:** 41 comparisons in all. Confirm?
3. **T2 / T3 aggregation:**
   - T2 and T3 held-out: mean share over the 15 fold-repeats.
   - T3 TUEP: pooled per repeat (each patient in its own fold), then the mean over repeats.
   - No combined 52-patient T3 share; the prompt asks for the two parts.
   - Confirm, or name another rule, before the team's go.

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for the answers above and for the team's go to open T1-T3 (a separate prompt). The command above produces the tables.
