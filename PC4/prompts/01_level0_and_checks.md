# PC4 / 01: Level 0 models and the shortcut checks

Phase: 0
Depends on: `PC4/checkpoints/00_setup.md`
Writes code to: NeuroState_V2 `experiments/epilepsy/level0/`, `experiments/epilepsy/checks/`, `tests/test_level0.py`, `tests/test_checks.py`

## Goal

Write and test, on the fake package, the explainable Level 0 models and the two shortcut checks. They run on the CPU and use the same results layout as the deep models.

## Steps

1. Pull NeuroState_V2. Read `experiments/microstates.py` (GFP peaks, modified k-means, backfitting, the 24 features) and the baselines in `experiments/run_experiment.py`. Reuse them.
2. **`level0/spectral.py`**: per patient, averaged over that patient's windows of `x`: relative band power (delta, theta, alpha, beta, gamma up to 40 Hz) per channel, spectral entropy, and coherence between a fixed set of channel pairs (list them in the code). Models: logistic regression (standardised inside the training fold, `class_weight="balanced"`) and gradient boosting (LightGBM; add it to the environment and record the version).
3. **`level0/microstate_lr.py`**: maps fitted on the **training patients of the fold only** (GFP peaks of `x_ms`, K = 4, the settings of the Alzheimer's study); backfit every patient; the 24 features; logistic regression (`C=0.5`, balanced), as in the earlier work.
4. **`level0/run_l0.py`**: `python -m experiments.epilepsy.level0.run_l0 --job l0_<model>_<run>_r<r>_f<f>`. It assembles patients exactly like PC3's `jobs.py` (use it once it exists; until then a local copy in `tests/` only), checks the split lock, predicts T1, T2 and T3 patients, and writes the standard results folder (`shared/INTERFACES.md`).
5. **`checks/side_variables.py`**: a model on side variables only (age, sex, recording year, montage, original sampling rate, recording duration, number of recordings; no EEG), on the T1 folds and per training run. Report patient-level AUC. In the 24 Nov test, header facts alone gave AUC 0.70: this check is required.
6. **`checks/dataset_detector.py`**: tries to tell apart groups that share a label, so anything it learns is a dataset difference: TUEG Y vs TUEP epilepsy, TUSZ Y vs TUEP epilepsy, and TUAB normals vs TUEP controls. Spectral features + gradient boosting, patient-level 5-fold CV. Report AUC per pair.
7. **Tests** on the fake package: feature shapes; maps fitted without any test or validation patient (assert on the pid lists); one job end to end writes a valid results folder; the side-variable model and the dataset detector run and return an AUC.
8. **Timing on fake data:** seconds per fold job for each Level 0 model; extrapolate to the real package sizes in `shared/PLAN.md`.
9. Commit and push in small commits; record hashes.

## Done when

- All tests pass.
- One Level 0 job and both checks run end to end on the fake package.

## Checkpoint must include

- Commit hashes and files added.
- Test results and timings.
- The channel pairs used for coherence, and any other choice the plan didn't specify (under *Questions for the director*).

Then write the checkpoint as in the root `CLAUDE.md` and stop.
