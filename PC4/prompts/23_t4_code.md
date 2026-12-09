# PC4 / 23: 10-channel copies for T4, code (fake data only)

Phase: 5 (final tests)
Depends on: `PC4/checkpoints/22_followups_scores.md` (DONE); `shared/DECISIONS.md` has the 10 Dec entry "10-channel copies for T4"
Writes code to: NeuroState_V2 (`experiments/epilepsy/`)

## Goal

Make the `t4` round runnable exactly as DECISIONS 10 Dec fixes it, and write the T4 analysis, tested on fake data. **No real T4 row is read.**

## Steps

1. **Check first, report in the checkpoint:** the package has `windows10` for every training, validation and T1 patient of runs A and B, and the external T4 patients; `jobs.py` `t4` round parses the five models of DECISIONS 10 Dec (1). If anything is missing, stop and report.
2. **10-channel template:** the study template restricted to `F7 F3 F4 F8 T3 T4 T5 T6 O1 O2`, re-referenced to their mean, each map unit norm; pinned SHA-256 written in the checkpoint; used by `hybrid` and `labram_ms` in `t4` jobs only.
3. **`pre` start for 10 channels:** load the 19-channel `s1_<model>_s<k>.pt` into the 10-channel model (LaBraM: keep the 10 channels' embeddings; other layers as is). State exactly what is kept and what is fresh.
4. **`t4` jobs** predict validation (10-channel) and T4 rows only; T4 rows are written but never scored by the job; same patients, settings and seeds as the matching `conf_` job (a test checks this).
5. **`t4_analysis.py`:** DECISIONS 10 Dec (4), refusing any non-`t4` job, any missing job, mixed commits, or a unit split over machines. `--scores` only in PC4/25.
6. **Level 0 `spectral_gbm` on 10 channels** (features from the 10 channels only).
7. Tests on planted fake folders against hand values; Study 1, Study 2 and follow-up tools byte-identical; whole suite; commit; push. Short timing check: one fake `t4` job per model.

## Checkpoint must include

- Commit (**the commit for every `t4` job**); step 1 answer; the template SHA-256; step 3 description; changed functions per file; test counts; byte-identity. No real T4 number.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
