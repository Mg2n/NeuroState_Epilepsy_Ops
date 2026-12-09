# PC4 / 21: code for PC1's two 9 Dec follow-ups (fake data only)

Phase: exploratory (Study 1 paper)
Depends on: `PC4/checkpoints/19_study2_analysis_code.md` (DONE); `shared/DECISIONS.md` has the 9 Dec entries for `hybrid_vs_labram_followup.md` and `seizure_detection_microstates_followup.md`
Writes code to: NeuroState_V2 (`experiments/epilepsy/`)

## Goal

Write and test, on fake data only, everything the two 9 Dec decisions need. No real score is read.

## Steps

1. **Weights check (decides Part 2 of the first proposal).** From the code at `62a949d`, find out whether a finished `conf_` job folder still holds the trained (best-epoch) weights, and in which file. Write the answer in the checkpoint. If not, Part 2 is "not possible" and Holm is over 3 (DECISIONS 9 Dec).
2. **`hybrid_vs_labram.py`** (reuse `final_analysis` and `merge` functions): comparisons (1)-(4) and the descriptive tables of DECISIONS 9 Dec, Holm over 4 (or 3). Study 1 confirmation jobs only; refuse PC2's exploratory `hybrid` reruns, Study 2 and T4. The cost table is measured by a small script that needs no labels.
3. **Ablation inference** (only if step 1 says the weights exist): a script that loads a finished `hybrid` job's weights at `62a949d`'s model code, sets the microstate input to zero, and writes `oof_predictions.csv` for the same patients into a new folder `<job id>_msoff` **without computing any metric**. Run by PC1 and PC3.
4. **Stage 1, LaBraM-MS:** a stage 1 job ID `s1_labram_ms_s<k>` and its path in `stage1.py` (published LaBraM weights + fresh microstate branch, study template; everything else as `s1_labram_s<k>`). Its `pre` use in Study 2 is **not** changed.
5. **Stage 1 eval predictions:** a script that, for a given stage 1 checkpoint, writes TUSZ eval window predictions to a new folder **without computing or printing any metric**, and refuses to overwrite.
6. **`seizure_followup.py`:** the two comparisons and descriptive tables of DECISIONS 9 Dec (seizure entry), Holm over 2, from those prediction folders.
7. **Tests** for each part on planted fake data against hand computations; Study 1, Study 2 and exploratory tools byte-identical; whole suite; commit; push.

## Checkpoint must include

- Commit; the step 1 answer; changed functions per file; test counts; byte-identity checks. No real score.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
