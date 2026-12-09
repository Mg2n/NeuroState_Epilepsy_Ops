# PC4 / 19: Study 2 analysis code and gather (no scores)

Phase: Study 2
Depends on: `PC4/checkpoints/18_study2_choice.md` (DONE); `PC1/checkpoints/23_study2_confirmation.md` (DONE); `PC2/checkpoints/10_study2_confirmation.md` (DONE)
Writes code to: NeuroState_V2 (`experiments/epilepsy/`)

## Goal

Write and test the preregistered Study 2 analysis (`shared/STUDY2_PREREGISTRATION.md`, *Analysis*), then gather the 150 real confirmation jobs **without any score**. Scores are opened in PC4/20, only after the team's go is recorded in DECISIONS.

## Steps

1. **New module `study2_analysis.py`** (reuse `final_analysis.py` and `merge.run_comparison`, don't copy them), on top of the branch head:
   - Inputs: the `s2conf_` job folders (Study 2 mode of `merge.py`; refuse any merge problem), the jobs list, `choice_s2scr_2026-12-08.json` (run A, `pre`), side variables.
   - **Primary (one test, no correction):** T1 AUC difference `labram_ms` minus `labram`, run A `pre`: seeds averaged per fold, 15 fold-repeats, corrected resampled t-test two-sided, paired patient bootstrap 95% interval.
   - **Secondary, no test:** each model's T1 row as in Study 1 (AUC with interval, balanced accuracy, sensitivity / specificity at the validation threshold, sensitivity at 90% specificity, ECE); T2 share of normals flagged and T3 share flagged (combined 52, parts beside it, as Study 1); the side-variable reference row for run A. Every other secondary named in the preregistration, and nothing else.
   - **T4 is not computed** (it opens with Study 1's T4, with the 10-channel models). Refuse any T4 row, as Study 1 does.
   - Without `--scores`: gather report only. With `--scores`: the tables.
2. **Tests** on planted fake folders against hand computations (primary test, interval, refusals: Study 1 or exploratory job, missing, machine, commit, pool, T4 row, wrong run or arm). Study 1 tools byte-identical (same check as PC4/16 and 18). Whole suite; commit; push.
3. **Real gather, no scores:** download `pred_PC1_s2conf_*` and `pred_PC2_s2conf_*` from `NeuroState_Transfer/predictions/`, check SHA-256s against PC1/23 and PC2/10, unpack into a new folder `study2_confirmation` (team password, rule 5a). Run without `--scores`: expect 150 / 150, 75 units, one machine per unit, `62a949d`, attention, 0 problems.

## Checkpoint must include

- Commit; changed functions per file; test counts; byte-identity check; the gather result. **No score.**

Then write the checkpoint as in the root `CLAUDE.md` and stop.
