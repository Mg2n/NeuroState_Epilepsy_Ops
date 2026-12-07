# PC1 pool claims (unit, PC, time)

Format read by `run_job.read_claims` (shared/INTERFACES.md): one line per claim, `- unit, PC, time (UTC)`. A claimed
unit is PC1's for every compared version (rule 11: runs A, B, C, both pretraining arms, every level, levels released
later). `scr_r0_f4_s0` is the prompt's `scr_A_r0_f4` (PC1/16, decided 5 Dec: PC1 fold 4). The runner names
runs B and C of fold 4 with the same unit `scr_r0_f4_s0`; the `scr_B_r0_f4` / `scr_C_r0_f4` lines are the prompt's names
(PC1/17), claimed before any run B / C job starts. `scr_r0_f2_s0` / `scr_r0_f3_s0`: folds 2-3, moved from PC5 to PC1
(DECISIONS 6 Dec; PC1/18 run A, PC1/19 runs B and C), claimed before any job of theirs starts.

- scr_r0_f4_s0, PC1, 2026-12-05T20:20:00.000000+00:00
- scr_B_r0_f4, PC1, 2026-12-05T21:29:52.621703+00:00
- scr_C_r0_f4, PC1, 2026-12-05T21:29:52.621703+00:00
- scr_r0_f2_s0, PC1, 2026-12-06T14:30:56.002869+00:00
- scr_r0_f3_s0, PC1, 2026-12-06T14:30:56.002869+00:00

`conf_r<r>_f<f>_s<k>` for seeds 0-1: Study 1 confirmation (PC1/21, DECISIONS 7 Dec: PC1 seeds 0-1, 30 units; each unit = levels 1-3, both arms), claimed before any confirmation job starts.

- conf_r0_f0_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r0_f1_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r0_f2_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r0_f3_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r0_f4_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f0_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f1_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f2_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f3_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f4_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f0_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f1_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f2_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f3_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f4_s0, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r0_f0_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r0_f1_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r0_f2_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r0_f3_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r0_f4_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f0_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f1_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f2_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f3_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r1_f4_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f0_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f1_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f2_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f3_s1, PC1, 2026-12-07T15:01:55.935605+00:00
- conf_r2_f4_s1, PC1, 2026-12-07T15:01:55.935605+00:00
