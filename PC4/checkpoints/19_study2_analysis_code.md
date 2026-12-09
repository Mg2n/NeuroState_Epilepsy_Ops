# Checkpoint: PC4 / 19_study2_analysis_code.md

Status: DONE
Date and time: 2026-12-09 14:10, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **code at `01781ba`** (`01781ba425e07eb408dcc1b17d4495d8146feb13`, branch `claude/zealous-hawking-8ht0u0`, pushed), on top of `4963f98`. **This is the commit for PC4/20.**
- The 150 Study 2 confirmation jobs are at `62a949d` (PC1/23, PC2/10). No job was run here.

Ops repo commit at start: `6d14874`

**No score.** No T1, T2, T3 or T4 number was computed, read or written on real data. The real runs were without `--scores`: they read job metadata and check the `test` column for T4 rows; they compute no metric.

## What was done
- **Dependencies:** PC4/18, PC1/23 and PC2/10 are DONE.
- **Step 1: new module `experiments/epilepsy/study2_analysis.py`** (`shared/STUDY2_PREREGISTRATION.md`, *Outcome, comparison and statistics*). It reuses `final_analysis` and `merge.run_comparison`; nothing is copied.
  - **Inputs:** the Study 2 job folders, `jobs.csv`, `choice_s2scr_2026-12-08.json` (run A, `pre`), the side variables.
  - **Gather** (always): `merge.merge(..., study=2)`. It refuses (exit 2, nothing written) on **any** merge problem: `missing`, `duplicate`, `unexpected` (e.g. a confirmation job of another run or arm), `lock`, unit `machine` and `commit`, `pool`, `label`, `t4_early`, `study` (a Study 1 or exploratory job or folder). It also refuses:
    - a choice file that is not a Study 2 choice, or names an unknown run or arm;
    - a `jobs.csv` that is not exactly the 150 confirmation jobs of the chosen run and arm (both models x 3 repeats x 5 folds x 5 seeds), with or without the 60 screening jobs (all or none);
    - an output folder that already exists.
  - **Without `--scores`:** only `gather_report.md` / `.json` (counts per round, model and machine, units on one machine, commits, pool). No metric.
  - **With `--scores`** (PC4/20 only). The screening jobs are then required, because "both arms in screening" is a preregistered secondary.
    - **Primary**, `s2_primary.csv`: one test, no correction. T1 AUC difference `labram_ms` minus `labram`, confirmation, run A `pre`; seeds averaged per fold; 15 fold-repeats; corrected resampled t-test (Nadeau and Bengio), two-sided; paired patient bootstrap 95% interval (2000 resamples, seed 12345). Also folds better / worse.
    - **Secondary, no test:**
      - `s2_t1.csv`: each model's T1 row as in Study 1 (`final_analysis.t1_row`: AUC pooled per repeat, mean over repeats, with interval; balanced accuracy, sensitivity and specificity at the validation threshold; sensitivity at 90% specificity; ECE), and the side-variable reference row for run A.
      - `s2_short_recordings.csv`: the 1, 2, 5, 10 and 14-minute scores.
      - `s2_t2_t3.csv`: T2 share of normals flagged; T3 combined share (52) with its parts, by Study 1's rule.
      - `s2_screening_t1.csv`: both arms in screening for both models (runs A-C, T1 AUC with interval). Run C rows carry Study 1's TUAB caveat.
      - `study2_report.md`, `study2.json`.
    - **T4 is not computed.** A T4 row anywhere is refused (`t4_early`), and the fold ensembles refuse any test other than val / T1 / T2 / T3.
- **Step 2: tests.** New `tests/test_study2_analysis.py`, **31 tests**, on planted folders (210 jobs, both rounds). Every T1 fold has 2 epilepsy and 2 control patients, with a hand-set number of correctly ordered pairs, so each fold's AUC is known. The positive patients get seed offsets of -0.2 / +0.2 / 0 / 0 / 0, so only the 5-seed mean gives the hand values (a test shows that seed 0 alone gives a different AUC).
  - **Primary against hand values:** difference, folds better / worse (9 / 2), corrected t and p (formula written out in the test), both mean fold AUCs. The bootstrap interval matches `stats.bootstrap_diff_ci` on patient x repeat matrices built by hand.
  - **Secondary:** pooled T1 AUC per model against a hand Mann-Whitney; T1 rows equal `final_analysis.t1_row`; side-variable row for run A only; T2 shares (1/2, 1/4) and T3 shares (combined 6/8 and 1/8, held-out 1/3, TUEP 1 and 0) against hand values; 5 short-recording rows per model; screening table (12 rows, TUAB caveat on run C, one value by hand).
  - **Refusals:** Study 1 job, exploratory job, results folder containing `results_explore_eegnet`, missing job, unit split over 2 machines, commit, pool, T4 row, confirmation folder of the wrong arm, wrong run in `jobs.csv`, wrong arm in `jobs.csv`, Study 1 row in `jobs.csv`, `--scores` without screening jobs, 4 bad choice files, existing output folder. `final_analysis` still refuses Study 2 folders. CLI exit codes 0 and 2.
  - **Study 1 tools byte-identical** (same check as PC4/16 and PC4/18): on the planted Study 1 world (265 jobs, with Study 2 folders mixed in), the tools were run from the `4963f98` tree (`git archive`) and from the new code:
    - `final_analysis --scores`: 8 files;
    - `merge.run --scores` with the choice: 5 files;
    - completeness merge: 2 files;
    - `choice.run`: 4 files.

    **All 19 output files are byte-identical.** No existing file was changed.
  - **Whole suite:** 524 passed, 8 skipped, 4 failed (the known cbramod cuDNN tests). Pytest temp folders on C:.
- **Step 3: real gather, no scores.**
  - **Downloaded** by browser from `NeuroState_Transfer/predictions/`; SHA-256 equal to the senders':

    | Archive | Bytes | SHA-256 | Sender |
    |---|---|---|---|
    | `pred_PC1_s2conf_2026-12-09.7z` | 1,049,937 | `2197fbb6678775c566b74ff66cee83107becc0878c67ed6059628205df79a786` | PC1/23 |
    | `pred_PC2_s2conf_2026-12-09.7z` | 705,969 | `162b09df9d6c129841dede2bb1e43279c3647ddc7463849df76d1d02dcc7bca0` | PC2/10 |

  - 7-Zip test OK for both (450 and 300 files). The password was given in the chat (rule 5a).
  - **Unpacked** into the new folder `NS_WORKSPACE\epilepsy\study2_confirmation\`: `pc1\` (90 job folders) and `pc2\pred_PC2_s2conf_2026-12-09\` (60 job folders). Nothing else is in either archive.
  - **Gather, confirmation only** (`jobs.csv` = the 150 confirmation jobs): **150 / 150, 75 units, 75 on one machine, 0 problems**, every job at `62a949d`, pool attention, 0 superseded.
  - **Gather for PC4/20** (`jobs.csv` = 150 confirmation + 60 screening jobs; folders `study2_confirmation\pc1`, `study2_confirmation\pc2\pred_PC2_s2conf_2026-12-09`, `study2_screening\pred_PC2_s2scr_2026-12-08`): **210 / 210, 0 problems**; 75 confirmation units; all 80 units (with the 5 screening units) on one machine; `62a949d`; attention.

    | Round / model | PC1 | PC2 |
    |---|---|---|
    | `s2conf` `labram` | 45 | 30 |
    | `s2conf` `labram_ms` | 45 | 30 |
    | `s2scr` `labram` | - | 30 |
    | `s2scr` `labram_ms` | - | 30 |

## Results summary
- Code: Study 2 analysis written and tested (31 tests, hand values); Study 1 tools byte-identical (19 / 19).
- Real gather: **150 / 150 confirmation jobs, 75 units, one machine per unit, `62a949d`, attention, 0 problems.** No score.

## Code pushed to NeuroState_V2
- `01781ba` (branch `claude/zealous-hawking-8ht0u0`):
  - **`experiments/epilepsy/study2_analysis.py`** (new): `chosen`, `expected_jobs`, `gather`, `gather_summary`, `primary`, `analyse`, `write_gather`, `write_tables`, `run`, `main`; constants `MODEL`, `BASELINE`, `CONF`, `SCR`, `SCR_RUNS`, `TUAB_RUN`.
  - **`experiments/epilepsy/tests/test_study2_analysis.py`** (new, 31 tests).
  - No existing file changed.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Received** from `NeuroState_Transfer/predictions/` by browser: the two archives above, SHA-256 equal.
- Sent: nothing.

## Problems and deviations
- **Folder layout:** PC2's archive unpacks into a top folder (`pred_PC2_s2conf_2026-12-09\`); PC1's does not. The first gather with `study2_confirmation\pc2` as the folder reported 60 `missing` and was refused. The rerun with the inner folder found all jobs. Nothing was changed in the data. PC4/20 uses the same three folders.
- **Screening jobs in the gather:** the prompt names the `s2conf_` folders as input. The preregistration also lists "both arms in screening" as a secondary, so `--scores` requires the 60 `s2scr_` jobs too, and the PC4/20 gather includes them. They are the same 60 jobs merged in PC4/18 (validation only then). Their T1 numbers are computed only in PC4/20.
- **D: has 158 GB free.** This prompt added about 10 MB on D:. Nothing was deleted.

## Questions for the director
- None.

## Next
- PC4/20 (scores once, T1-T3) at `01781ba`: the DECISIONS entry "Team go for Study 2 unblinding" (9 Dec) is recorded, so PC4/20 may run now.
- The command for PC4/20 (from the NeuroState_V2 folder):
  `python -m experiments.epilepsy.study2_analysis --results <study2_confirmation\pc1> <study2_confirmation\pc2\pred_PC2_s2conf_2026-12-09> <study2_screening\pred_PC2_s2scr_2026-12-08> --jobs s2_jobs.csv --choice PC4\units\choice_s2scr_2026-12-08.json --side-variables <oof_side_variables.csv> --out <new folder> --scores`
