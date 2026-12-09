# PC1 / 25: 10-channel copies for T4 (labram labram_ms)

Phase: 5 (final tests)
Depends on: `PC4/checkpoints/23_t4_code.md` (DONE); `shared/DECISIONS.md` 10 Dec "10-channel copies for T4"
Writes code to: nothing

## Goal

Train the 10-channel copies of labram labram_ms (A pre, both): repeat 0, folds 0-4, seeds 0-4 = 25 jobs per model, 50 jobs. **No validation or T4 number is read, printed or written** (rule 14a). T4 is opened later, once, by PC4/25.

## Steps

1. Check out the commit recorded in PC4/23; record it; pool `attention`.
2. Inputs, check only: package (`--verify`, MANIFEST as in PC4/23), the 10-channel template SHA-256 from PC4/23. Stage 1 start: s1_labram_s<k> (PC1/13, PC2/04, PC5/03; you hold all five from PC1/23 and 24).
3. Claim `t4_r0_f<f>_s<k>` in `PC1/units/claims.md`.
4. Jobs `t4_<model>_<run>_r0_f<f>_s<k>_<arm>` with `run_job --jobs <list> --machine PC1`, one job at a time (LaBraM never side by side). Check the first job of each model: 10 channels, commit, start weights as PC4/23 says.
5. Report only: per job status, best epoch, epochs, minutes; wall time; completeness merge without scores (50 / 50, 0 problems).
6. Send the 50 folders without `progress.pt*` as `pred_PC1_t4_<date>.7z` into `NeuroState_Transfer/predictions/t4/` with the team password; `7z t` first; SHA-256 in the checkpoint.

## Checkpoint must include

- Commit; checks; job table (no scores); wall time; merge result; archive SHA-256.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
