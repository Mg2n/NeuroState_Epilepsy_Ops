# PC4 / 14: the preregistered Study 1 analysis, as code (no scores read)

Phase: 4 (analysis)
Depends on: `PC4/checkpoints/13_commit_equivalence.md`; `PC1/checkpoints/21_confirmation_seeds01.md` and `PC3/checkpoints/07_confirmation_seeds234.md` (DONE)
Writes code to: NeuroState_V2 `experiments/epilepsy/final_analysis.py` (new) and tests; small additions to `stats.py` (Holm) with tests. PC4 is the code PC.

## Goal

Write and test, **on fake data only**, the exact analysis of `shared/PREREGISTRATION.md` (*Outcomes and metrics*, *Preregistered comparisons and statistics*, amendments 1-3), and gather every confirmation result on PC4. **No real T1, T2, T3, T4 or validation number is computed in this prompt.** Opening the real results is a separate prompt, released only when the team says so.

## Steps

1. **`final_analysis.py`**, from saved predictions only (no training), one command, writing tables to a folder:
   - **Seed ensemble:** per (model, run, arm, repeat, fold), the patient probability is the mean over seeds 0-4. Headline numbers use it.
   - **T1 primary:** patient-level AUC pooled over 5 folds per repeat, then the mean over the 3 repeats, with a patient bootstrap 95% interval (`stats.bootstrap_ci` with the repeats). Also balanced accuracy, sensitivity and specificity at the **validation threshold**, sensitivity at 90% specificity, and calibration (ECE).
   - **Validation threshold:** per fold, `scoring.threshold_at_specificity` on that fold's TUEP validation patients (seed-ensembled validation predictions), applied to that fold's test patients and to T2 / T3.
   - **Comparisons 3 and 4** (confirmation): `pre` vs `scratch` for each deep level winner; each level vs the level below (1 vs 0, 2 vs 1, 3 vs 2), each level's chosen arm. Corrected resampled t-test (`stats.corrected_ttest`) on the 15 per-fold-repeat AUC differences (seeds averaged first); paired patient bootstrap interval of the difference; two-sided.
   - **Comparisons 1, 2 and 5** (screening, repeat 0, 5 folds, seed 0, `_rerun1` jobs): run B vs A, run C vs B per model and arm; hybrid vs EEGNet at their chosen run and arm. Same test over 5 folds; labelled "screening".
   - **Holm** across comparisons 1-5 (add `stats.holm(pvalues)` with a test), reported beside the uncorrected p. The primary hypothesis (T1 AUC > 0.5, interval excludes 0.5) is not corrected.
   - **Reference row:** the side-variable model's T1 AUC (PC4/03 outputs), in every T1 table (amendment 1).
   - **T2** share of 148 flagged; **T3** share of the 23 held-out and of the 29 TUEP flagged (each in its own fold), per model, at the validation threshold.
   - **Short recordings:** the same T1 AUC from `prob_1m`, `prob_2m`, `prob_5m`, `prob_10m` and `prob`.
   - **Refuses** T4 rows, Study 2 (`s2*`) jobs, mean-pool jobs and anything not at the allowed commits.
2. **Tests on the fake package:** each number above matches a hand computation on a small planted example (seed mean, pooled AUC, threshold at 90% specificity on validation only, corrected t-test, Holm, flagged shares); a planted T4 row is refused; a test-set number never enters the threshold.
3. Commit, push, record the hash. Whole suite with `--basetemp`.
4. **Gather (no scores):** download and check (SHA-256 against PC1/21, PC3/07; team password) the confirmation archives of PC1 and PC3; with PC4's own Level 0 confirmation and the screening folders, run the **completeness-only** merge: expect 450 deep + 75 Level 0 confirmation jobs and 255 screening jobs, 0 problems (Level 0 commits equivalent, 7 Dec).

## Checkpoint must include

- Commit; test counts; the exact command that will produce the real tables; the completeness result. **No score.**

Then write the checkpoint as in the root `CLAUDE.md` and stop.
