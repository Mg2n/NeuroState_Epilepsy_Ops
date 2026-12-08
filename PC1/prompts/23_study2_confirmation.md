# PC1 / 23: Study 2 confirmation, seeds 0-2

Phase: Study 2
Depends on: `PC1/checkpoints/22_explore_eegnet_seeds01.md` (DONE); `PC4/checkpoints/18_study2_choice.md` (DONE); `shared/DECISIONS.md` has the entry "Study 2 screening choice"
Writes code to: nothing

## Goal

Run this PC's Study 2 confirmation units (`shared/STUDY2_PREREGISTRATION.md`, step 3): the run and arm written in DECISIONS "Study 2 screening choice", both models (`labram`, `labram_ms`), seeds 0-2 x repeats 0-2 x folds 0-4 = **45 units, 90 jobs**. PC1 has seeds 0-2 and PC2 seeds 3-4; each unit holds both models, on one PC (rule 11).

**No validation or test number is read, printed or written** (rule 14a), whatever anyone relays.

## Steps

1. Check out NeuroState_V2 **`62a949d`**; record it; `train.DEFAULTS['pool']` must print `attention`. Use the newest `merge.py` (Study 2 mode, PC4/18) from an exported copy, as in PC1/22, for the completeness merge only.
2. Normal results folder (`NS_RESULTS`), not `results_explore_eegnet`.
3. **Stage 1** (only if the chosen arm is `pre`): the `pre` job of seed k starts from `s1_labram_s<k>.pt`; seed 0 is on PC1; seeds 1-2 from PC2 (`s1_labram_s1_*`, `s1_labram_s2_*`) if not already in `NS_CKPT`. Check every archive part and `.pt` against PC1/13 (seed 0), PC2/04 (seeds 1-2), PC5/03 (seeds 3-4). Team password (rule 5a).
4. Inputs, check only: package with the TUEG Y patch (MANIFEST `b0148b498b50...`), LaBraM published weights, the study template.
5. **Claim** the units in `PC1/units/claims.md` as `s2conf_r<r>_f<f>_s<k>` (k = 0, 1, 2).
6. **Jobs:** `s2conf_<model>_<run>_r<r>_f<f>_s<k>_<arm>`, model `labram` and `labram_ms`, with `run_job --jobs <list> --machine PC1`, **one job at a time** (LaBraM never side by side). Check the first finished job of each model: `cfg.pool` = `attention`, commit `62a949d`, start weights as in step 3.
7. **Report only:** per job finished / failed, best epoch, epochs run, minutes; wall time; completeness merge in Study 2 mode, no scores: expect 90 / 90, 0 problems.
8. **Send:** the job folders without `progress.pt*` as `pred_PC1_s2conf_<date>.7z` into `NeuroState_Transfer/predictions/` with the **team** password; `7z t` first; part SHA-256s in the checkpoint.
9. If the prompt would pass 48 hours, finish whole units, send them, write PARTIAL, and stop.

## Checkpoint must include

- Commit and pool check; stage 1 checks; job table (no scores); wall time; merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
