# PC4 / 26: score two missing Study 1 secondaries (no training)

Phase: 5 (final tests)
Depends on: `PC4/checkpoints/25_t4_scores.md` (DONE); `shared/DECISIONS.md` has the 11 Dec entry "Two preregistered Study 1 secondaries were never scored"
Writes code to: NeuroState_V2 only if needed (a small reporting function; reuse `final_analysis.py`, don't copy it)

## Goal

Report, on T1, the two preregistered secondaries that were never scored: **LaBraM from random weights** (`labram` `rand`) and **Koenig 2002 microstate features** (`microstates_koenig_lr`). **Descriptive only**: no test, nothing added to the 41 Holm comparisons. No training, no new predictions.

## Steps

1. **Jobs** (screening, repeat 0, folds 0-4, seed 0, runs A, B, C), already on PC4 and in the PC4/10 merge (255 / 255):
   - `scr_labram_<run>_r0_f<f>_s0_rand_rerun1` (attention) and, beside them, `scr_labram_<run>_r0_f<f>_s0_scratch_rerun1` and `..._pre_rerun1`;
   - `scr_microstates_koenig_lr_<run>_...` and, beside them, `scr_microstates_lr_<run>_...` (both at `62a949d`).
   Check each folder against the PC4/10 merge (commit, pool, finished) before any score; stop if one is missing or differs.
2. **Per model, run and arm:** T1 AUC pooled over the 5 folds (199 patients) with a patient bootstrap 95% interval (2,000 resamples, seed 12345, as Study 1); T2 share flagged and T3 combined share at each job's validation threshold (Study 1 rules). Use the `final_analysis.py` functions.
3. **Output:** `PC4/units/study1_secondaries_2026-12-11/` (`secondaries_t1.csv`, `secondaries_t2_t3.csv`, `secondaries_report.md`); every table header says "Preregistered secondary, descriptive, scored 11 Dec after T1-T4 were opened; screening jobs (1 repeat, 1 seed)". Privacy check.
4. All earlier `PC4/units/` result folders unchanged (SHA-256 before and after).

## Checkpoint must include

- Commit used (and any code change, with changed functions); the step 1 check; the two tables (12 rows of T1, with intervals); the unchanged-files check.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
