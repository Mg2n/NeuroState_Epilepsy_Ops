# PC4 / 16: exploratory EEGNet pair, analysis code (fake data only)

Phase: 3 (exploratory, Study 1 paper)
Depends on: `PC4/checkpoints/15_study1_unblinding.md` (DONE); `shared/DECISIONS.md` has the 8 Dec entry "Exploratory EEGNet pair approved"
Writes code to: NeuroState_V2 (`experiments/epilepsy/`)

## Goal

Write and test the analysis fixed in DECISIONS 8 Dec (point 5), **before any exploratory job is scored**. No real job is read in this prompt: fake data only.

## Steps

1. Start from the branch head (contains `final_analysis.py`, `7ac01bd`).
2. **Guard on the locked Study 1 analysis.** `final_analysis.py` refuses (stops with a clear message) if its `--results` input contains any job folder from `results_explore_eegnet` or any `conf_eegnet_*` job. Test: the planted Study 1 world gives byte-identical outputs before and after the change; adding one `conf_eegnet_*` folder makes it refuse.
3. **New module `explore_eegnet.py`** (`python -m experiments.epilepsy.explore_eegnet --study1-results ... --explore-results ... --jobs ... --side-variables ... --out <new dir> [--scores]`):
   - **Pairs per unit:** seeds 0-1 = `hybrid` from the Study 1 results (machine PC1) + `eegnet` from the explore results (machine PC1); seeds 2-4 = `hybrid` and `eegnet` both from the explore results (machine PC2). Refuse if any of the 75 units x 2 models x 2 arms is missing, or if the two sides of a unit differ in `machine`, commit (must be `62a949d`), `cfg.pool` (must be `attention`) or run (must be B). PC3's `hybrid` seeds 2-4 are never used in the pair.
   - **Without `--scores`:** gather report only (counts, machines, commits, pool), no number from predictions.
   - **With `--scores`:** for each arm, T1 AUC of each model (seed ensemble per fold, pooled per repeat, mean over repeats, patient bootstrap 95% interval), the same metrics and threshold as `final_analysis.py` (reuse its functions, don't copy them); comparison `hybrid` vs `eegnet` per arm with `merge.run_comparison` (corrected resampled t-test, two-sided, 15 fold-repeats, paired patient bootstrap); **Holm over these 2** only; side-variable reference row for run B.
   - **Machine check (no labels):** PC2 vs PC3 `hybrid` seeds 2-4, per job, per-patient predicted probability: max and median absolute difference and Pearson r; summary over the 90 job pairs. Runs with or without `--scores` (it reads predictions, not labels). PC3's folders come from a `--pc3-hybrid` path.
   - Output: `explore_report.md`, `explore_t1.csv`, `explore_comparisons.csv`, `machine_check.csv`. Every table header says "Exploratory, added after unblinding (DECISIONS 8 Dec)".
4. **Tests** (`test_explore_eegnet.py`) on planted fake folders checked against hand computations: pairing, each refusal case, Holm over 2, the machine check, and that `--scores` is needed for any AUC.
5. Run the full test suite; commit and push to the branch.

## Checkpoint must include

- Commit hash; every changed or new function; test counts (new and full suite); the byte-identity check of step 2. No real score.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
