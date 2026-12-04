# PC4 shortcut checks on the real core package (PC4/03, 5 Dec 2026)

Aggregate numbers only. Package `package_core_2026-12-01` (MANIFEST `db91187f7ddf...`), split lock checked against PC1 checkpoint 04. NeuroState_V2 `04f7239` (side variables), `cc707d8` (dataset detector). Patient-level AUC with stratified patient bootstrap 95% intervals (2,000 resamples). Per-patient scores stay in `NS_RESULTS\checks\` (never in git).

## 1. Side-variable model (no EEG): epilepsy vs control on the T1 folds

- LightGBM on these inputs:
  - age, sex, recording year, montage, original sampling rate, clean minutes and windows;
  - from `side_variables.csv`: raw recording duration, number of recordings, photic and flat shares removed;
  - the mean `clip_frac` of the patient's clean windows.
- Each fold trains on the training patients of that T1 fold and run (fit + validation) and predicts the fold's T1 test patients.
- Out-of-fold scores are pooled per repeat: 100 epilepsy and 99 control patients each.
- Source: `NS_RESULTS\checks\side_variables_2026-12-05_0147\summary.json`.

| Run | r0 | r1 | r2 | Mean AUC |
|---|---|---|---|---|
| A | 0.755 [0.687, 0.818] | 0.753 [0.680, 0.817] | 0.761 [0.692, 0.823] | **0.756** |
| B | 0.708 [0.636, 0.775] | 0.751 [0.681, 0.818] | 0.715 [0.644, 0.782] | **0.725** |
| C | 0.709 [0.637, 0.777] | 0.708 [0.633, 0.777] | 0.709 [0.631, 0.780] | **0.709** |

What drives it. One LightGBM fit on all 199 TUEP patients (run A inputs, gain share; an aggregate description, not a test score):

| Feature | Gain share | AUC alone (all 199 TUEP patients) |
|---|---|---|
| raw recording duration (`duration_min`) | 0.48 | 0.78 |
| age | 0.21 | 0.37 (controls older) |
| photic share removed | 0.09 | - |
| recording year | 0.08 | 0.36 |
| number of recordings | 0.04 | 0.73 |
| all others (flat share, montage, clip_frac, sex) | < 0.03 each | 0.46-0.54 |

## 2. Dataset detector: groups with the same label, Level 0 spectral features

- LightGBM, using the `spectral_gbm` settings on 179 spectral features from all clean minutes.
- Patient-level stratified 5-fold CV, seed 0. Out-of-fold AUC is pooled.
- T2 and T3 held-out patients are left out. Patients without a windows file (no clean window) are dropped: 3 in TUSZ Y.
- Source: `NS_RESULTS\checks\dataset_detector_2026-12-05_0159\summary.json`.

| Pair (positive vs negative) | Patients | AUC [95% CI] |
|---|---|---|
| TUEG Y vs TUEP epilepsy | 305 / 100 | 0.561 [0.495, 0.624] |
| TUSZ Y vs TUEP epilepsy | 270 / 100 (3 TUSZ Y without windows dropped) | 0.596 [0.527, 0.660] |
| TUAB normals (train) vs TUEP controls | 1,149 / 99 | **0.833 [0.790, 0.875]** |

## Reading

**Side variables are a strong shortcut.**
- With no EEG at all, they separate TUEP epilepsy from TUEP controls at AUC 0.71-0.76. That is the same size as the 0.70 seen from header facts on 24 Nov.
- Most of it is recording length. Epilepsy patients have longer raw recordings (AUC 0.78 alone) and more recordings (0.73); controls are older.
- The EEG models see an equal cap of M clean minutes per patient, so they don't see duration directly. Any EEG result near 0.75 must still be read against this baseline, and must beat it on the same folds.
- The baseline is lower in runs B and C. The added TUSZ / TUEG epilepsy patients and TUAB negatives break the TUEP-specific duration pattern.

**Dataset detector.**
- The added epilepsy groups (TUEG Y, TUSZ Y) are only weakly distinguishable from TUEP epilepsy (0.56-0.60, lower intervals near 0.5).
- **TUAB normals are easy to tell from TUEP controls (0.83).** In run C, "TUAB-like EEG" means "negative", so a run C model can learn TUAB-vs-TUEP recording differences instead of epilepsy.
- Run C gains on T1 (TUEP controls only) are therefore not inflated by this directly. But T2 (TUAB eval normals) false alarms in run C will look too good: a run C model has learned that TUAB-style recordings are negative.
- T2 from run C should be read with that in mind, and run C vs B is the comparison most exposed to a dataset shortcut.
