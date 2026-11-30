# PC3 / 01: scoring, statistics, job runner and progress saving

Phase: 0
Depends on: `PC3/checkpoints/00_setup.md`
Writes code to: NeuroState_V2 `experiments/epilepsy/` `scoring.py`, `stats.py`, `jobs.py`, `run_job.py`, `progress.py`, `tests/test_scoring.py`, `tests/test_runner.py`

## Goal

Write and test, on the fake package, the code that turns a job ID into a finished, scored job folder: parse the ID, assemble the right patients, call the training code, score the patients, write the results, resume after a crash. Every PC runs its jobs through this.

## Steps

1. Pull NeuroState_V2. Read `PC4/checkpoints/01_level0_and_checks.md` in this repo: PC4 already calls `parse_job_id`, `assemble(job, data)` returning `fit / val / t1 / t2 / t3` PatientSets, `patient_metrics` and `bootstrap_ci` through a stand-in. Use those names and shapes where they fit `shared/INTERFACES.md`; if you choose differently, list every difference in your checkpoint so PC4 can adapt `level0/common.py: job_api()`. Read `experiments/confirmation.py` (corrected t-test, bootstrap) and `experiments/run_experiment.py` (results layout, `results.json`). Reuse them.
2. **`scoring.py`** (`shared/INTERFACES.md`):
   - `patient_metrics`: AUC, balanced accuracy at 0.5, sensitivity at 90% specificity (from the ROC curve), Brier score and expected calibration error, counts.
   - `threshold_at_specificity(y_val, s_val, 0.90)`: the threshold later used for T2 and T3, fixed on T1 validation patients only.
   - T2: share of normal-EEG patients flagged at that threshold. T3: share of epilepsy patients flagged.
   - Seizure detection (stage 1): merge window predictions into events (threshold and minimum duration as settings), event sensitivity (any-overlap) and false alarms per 24 hours of background.
3. **`stats.py`**: patient bootstrap 95% intervals (stratified, 2000 resamples, seed 12345); Nadeau-Bengio corrected resampled t-test over folds (test/train ratio from the real fold sizes), as in `confirmation.py`; paired differences per fold for the preregistered comparisons.
4. **`jobs.py`**:
   - Parse and build job IDs exactly as in `shared/INTERFACES.md`; reject anything else.
   - `PatientSet` (interface in `shared/INTERFACES.md`) that **memory-maps** windows from `NS_DATA` (float16 on disk, float32 per batch), so several jobs on one PC share the file cache (decided 29 Nov), with `windows_at(pid, idx, band)` that reads only the given windows (PC2's `train.py` uses it: about a third faster). Window files have four keys; read by name.
   - Microstate maps: once per fold and run, call PC4's map-fitting function (`shared/INTERFACES.md`, *Stage 1 checkpoints and microstate maps*) on the training patients only and pass the maps to Level 0 and to `hybrid` / `seqcnn`. Until PC4's code is on NeuroState_V2, use a stand-in in `tests/` only.
   - From a job ID, assemble: training patients (T1 training fold, plus `run_B_extra` or `run_C_extra`, minus the fold's validation patients), validation patients, T1 test patients, T2 and T3 held-out patients.
   - Before anything, verify the split files against `splits/LOCK.sha256`; stop if they don't match.
   - `make_job_list(round, models, runs, repeats, folds, seeds, arms, assignment)` writes `jobs.csv` (columns as in the GPU split v2, section 8). The machine assignment comes from a small file the director provides; for testing, use any.
5. **`progress.py`**: `save(state)` after every epoch and `load()` to resume (model, optimiser, scheduler, epoch, best score, all RNG states), written atomically so a crash mid-save can't corrupt it.
6. **`run_job.py`**: `python -m experiments.epilepsy.run_job --job <id>` or `--jobs jobs.csv --machine PC3`:
   - skips jobs already finished (never overwrites); resumes unfinished ones;
   - `--parallel k`: runs up to k small-model jobs at once in separate processes (default 1; the foundation model always 1);
   - **units:** runs all compared versions of one unit (fold, repeat, seed) on this PC; `--pool` takes unclaimed units from the shared pool using the claim procedure in `shared/INTERFACES.md`;
   - calls `train.fit` / `train.predict_patients` (PC2). **Until PC2's `train.py` exists, test with a stub** (e.g. logistic regression on mean band power) that has the same two functions; keep the stub only in `tests/`;
   - writes `results.json` (job ID, settings, seeds, commit, machine name, GPU, driver, CUDA, torch, minutes, split-lock hash), `fold_metrics.csv`, `oof_predictions.csv` (T1, T2, T3 rows, with `prob` from all clean minutes and `prob_1m` / `prob_2m` / `prob_5m` / `prob_10m` from the first 1 / 2 / 5 / 10 clean minutes: the secondary analysis decided 29 Nov), `log.txt`, as in `shared/INTERFACES.md`;
   - Level 0 jobs (`l0_...`) are PC4's; `run_job.py` only needs to recognise and refuse them.
7. **Tests** on the fake package: metrics on hand-made examples with known answers (e.g. perfect and random scores; a case where sensitivity at 90% specificity is known); bootstrap and t-test against `confirmation.py` on the same inputs; job-ID round trip; the patient assembly for runs A, B, C (no test patient in training, right counts on the fake package); a leak injected into a split file is caught by the lock check; crash and resume gives the same result; a finished job is skipped.
8. Commit and push in small commits; record hashes.

## Done when

- All tests pass.
- `run_job.py` runs a fake job end to end with the stub and writes a complete results folder.

## Checkpoint must include

- Commit hashes and files added.
- Test results.
- One example `results.json` from a fake job (it contains no patient codes: check).
- Questions for the director (anything the plan didn't specify, e.g. event-merging settings for seizure scoring).

Then write the checkpoint as in the root `CLAUDE.md` and stop.
