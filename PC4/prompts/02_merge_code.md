# PC4 / 02: merge, late fusion and the report tables

Phase: 0
Depends on: `PC4/checkpoints/01_level0_and_checks.md` and `PC3/checkpoints/01_scoring_and_runner.md` (DONE, or PARTIAL only because the code push was refused); the shared branch of NeuroState_V2 contains the pushed code of PC2 (`train.py`, `models/`) and PC3 (`run_job.py`, `jobs.py`, `scoring.py`) (check with `git log origin/claude/zealous-hawking-8ht0u0` after `git fetch`; if any is missing, stop and say which). This PC's own unpushed commits are pushed in step 1
Writes code to: NeuroState_V2 `experiments/epilepsy/merge.py`, `report.py`, `tests/test_merge.py`; step 1b: `level0/microstate_lr.py`, `level0/koenig2002_19ch.json`, `checks/side_variables.py`, PC4's tests

## Goal

Write and test, on fake results, the code that collects every PC's job folders, checks them, combines late fusion, runs the preregistered comparisons and makes the tables and figures.

## Steps

1. **Push your own local commits** from prompt 01 if any are left (`git pull --rebase`, `git push`; record the hashes), then pull NeuroState_V2. Add `experiments/epilepsy/requirements_level0.txt` with the exact `lightgbm` version you use (3 Dec: PC5's tests failed without it) and push it. Read PC3's `scoring.py`, `stats.py`, `jobs.py`, and `experiments/confirmation.py`, `make_figures.py`. Use PC3's functions; don't copy them.
1b. **Fixes before anything else** (3 Dec, `shared/DECISIONS.md`; PC1/09 and PC3/02 found them). Each in its own commit, pushed before step 2:
   - **Koenig order and total cap in the shared map function** (`level0.microstate_lr.fit_fold_maps`): draw at most **200,000 GFP peaks in total**, the same number per training patient (as many as a patient has if fewer, the rest shared out among the others; seeded), then put the 4 maps in Koenig 2002 A-D order: |r| between each fitted map and each template map (both average-referenced, 19 channels in `CH19` order), one-to-one assignment that maximises the summed |r| (`scipy.optimize.linear_sum_assignment`), sign flipped so r > 0. Return value stays `(maps, gev, pids)`; also return or store the 4 match |r| values (for example `fit_fold_maps(..., return_match=True)` or a 4th item that PC3's runner and PC1's `stage1.py` can ignore; check both callers still work and say which way you chose).
   - **The template**: take the 4-class Koenig 2002 template from NeuroState-Microstates (`templates/Koenig2002_4class.json`, as `experiments/validate_microstates.py` and `make_figures.py` use it with `koenig_on`), map it to our 19 channels and average reference once, and save it as `experiments/epilepsy/level0/koenig2002_19ch.json` (maps, channel order, source file, its SHA-256). The function reads this file, not the NeuroState-Microstates repo. If you can't get the template file, stop and say so.
   - **Tests**: a shuffled and sign-flipped copy of the template comes back in A-D order with r = 1; the total number of peaks is at most 200,000 with many patients and equal per patient; same seed gives the same maps; the earlier Level 0 tests still pass.
   - **Your two test failures on PC3's runner**: `checks/side_variables.py` assembles with a real Level 0 job ID (for example `l0_spectral_lr_<run>_r<r>_f<f>_s0_scratch`; the patient sets are the same) instead of `l0_side_...`; your fake test package writes `splits/LOCK.sha256` the way PC1's `splits.py` / `fake_data.py` does.
   - **`label` in `oof_predictions.csv` is an integer, 1 = epilepsy, 0 = not** (3 Dec), in Level 0's output too. `merge.py` (step 2) checks it.
   - Run the **whole** suite (`pytest experiments/epilepsy/tests`) and report passed / failed / skipped, naming any failure that is not yours.
2. **`merge.py`** `--results <folders...> --jobs jobs.csv`:
   - reads every `results/<job_id>/` (results.json, fold_metrics.csv, oof_predictions.csv);
   - **checks**, and writes a merge report with every problem: expected jobs missing; jobs present twice; jobs whose split-lock hash differs; both arms (and every compared version) of a unit not from the same machine; different NeuroState_V2 commits inside one comparison; T4 predictions present before the final round;
   - combines into one long table (job, model, run, repeat, fold, seed, arm, test, metrics).
3. **Late fusion** (`late_fusion` model): average of the EEGNet ensemble probability and the microstate logistic regression probability, 0.5 / 0.5, per patient and fold, from saved predictions (no training). Same machine-and-commit checks.
4. **Comparisons** (the preregistered list in `shared/PLAN.md`): run B vs A, C vs B; pretrained vs scratch per deep model; each level vs the level below; hybrid vs EEGNet. Paired over folds, corrected t-test on T1 AUC, patient bootstrap 95% intervals. Each comparison marked complete or incomplete (missing jobs): incomplete comparisons are never reported as results.
5. **Screening choice helper:** for the screening round, the best setting per level by **validation** AUC only. It must refuse to read T1 test, T2, T3 or T4 numbers for this choice (assert on the column used).
6. **`report.py`**: the results table of the Final Epilepsy Plan, section 7 (one row per model, best run: T1 AUC [95% CI], balanced accuracy, sensitivity at 90% specificity, T2 false alarms, T3 found, T4 AUC), as Markdown and CSV, plus figures (ROC per level, comparison forest plot). Aggregate only: the output must be safe to commit.
7. **Tests** on fake results (make them with PC3's runner and its stub on the fake package, across two fake "machines"): every merge check fires on a planted problem; late fusion matches a hand calculation; an incomplete comparison is flagged; the screening helper refuses test columns; the report contains no patient codes (run the privacy-check pattern from `shared/RULES.md` on the output).
8. Commit and push in small commits; record hashes.

## Done when

- All tests pass.
- A fake merge produces the report table and the merge report.

## Checkpoint must include

- Step 1b: commits, the template's source and SHA-256, the match |r| of the 4 maps on one real fold if the package is already on PC4 (otherwise on the fake package, labelled fake), whole-suite test counts.

- Commit hashes and files added.
- Test results.
- The fake report table (fake numbers, clearly labelled as fake).

Then write the checkpoint as in the root `CLAUDE.md` and stop.
