# PC2 pool claims (unit, PC, time)

Format read by `run_job.read_claims` (shared/INTERFACES.md): one line per claim, `- unit, PC, time (UTC)`. A claimed
unit is PC2's for every compared version (rule 11). `scr_r0_f0_s0` and `scr_r0_f1_s0` are the prompt's
`scr_A_r0_f0` and `scr_A_r0_f1` (PC2/05, decided 5 Dec: PC2 folds 0-1). The runner names
runs B and C of these folds with the same units; the `scr_B_r0_f<f>` / `scr_C_r0_f<f>` lines are the prompt's names
(PC2/06), claimed before any run B / C job starts.

- scr_r0_f0_s0, PC2, 2026-12-05T22:30:34.000000+00:00
- scr_r0_f1_s0, PC2, 2026-12-05T22:30:34.000000+00:00
- scr_B_r0_f0, PC2, 2026-12-05T23:01:07.000000+00:00
- scr_B_r0_f1, PC2, 2026-12-05T23:01:07.000000+00:00
- scr_C_r0_f0, PC2, 2026-12-05T23:01:07.000000+00:00
- scr_C_r0_f1, PC2, 2026-12-05T23:01:07.000000+00:00
