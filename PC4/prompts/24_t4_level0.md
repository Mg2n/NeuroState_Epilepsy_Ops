# PC4 / 24: 10-channel Level 0 copy and T4 gather (no scores)

Phase: 5 (final tests)
Depends on: `PC4/checkpoints/23_t4_code.md` (DONE); `PC1/checkpoints/25_t4_copies.md` (DONE); `PC2/checkpoints/11_t4_copies.md` (DONE)
Writes code to: nothing

## Goal

Run the 25 `t4_spectral_gbm_A_r0_f<f>_s<k>_scratch` jobs (Level 0, 10 channels) at the PC4/23 commit, then gather all 125 `t4` jobs **without scores**.

## Steps

1. Run the 25 Level 0 jobs (machine PC4). Report status and minutes only.
2. Download `predictions/t4/pred_PC1_t4_*` and `pred_PC2_t4_*`; check SHA-256s against PC1/25 and PC2/11; unpack into a new folder `t4`.
3. `t4_analysis.py` without `--scores`: expect 125 / 125, one machine per model pair, one commit, 0 problems.

## Checkpoint must include

- Commit; Level 0 job table (no scores); archive checks; gather result. No T4 or validation number.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
