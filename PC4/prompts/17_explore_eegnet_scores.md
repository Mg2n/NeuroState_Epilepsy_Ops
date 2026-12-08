# PC4 / 17: exploratory EEGNet pair, open the scores once

Phase: 3 (exploratory, Study 1 paper)
Depends on: `PC4/checkpoints/16_explore_eegnet_code.md` (DONE); `PC1/checkpoints/22_explore_eegnet_seeds01.md` (DONE); `PC2/checkpoints/09_explore_eegnet_seeds234.md` (DONE)
Writes code to: nothing

## Goal

Run the analysis fixed in DECISIONS 8 Dec ("Exploratory EEGNet pair approved", point 5) once, with the code from PC4/16, and report it whatever it shows.

## Steps

1. Check out the commit recorded in PC4/16; record it.
2. **Download** from `NeuroState_Transfer/predictions/explore_eegnet/`: `pred_PC1_xeeg_*` and `pred_PC2_xeeg_*`. Check part SHA-256s against PC1/22 and PC2/09; unpack into a new local folder `results_explore_eegnet` (never into the Study 1 folder). Team password (rule 5a).
3. **Gather first, no scores:** `explore_eegnet` without `--scores`. Expect 75 units complete, every pair on one machine, commit `62a949d`, pool attention, 0 problems. If anything is wrong, stop and report (no `--scores`).
4. **Then once with `--scores`**, plus the machine check (`--pc3-hybrid` = your Study 1 `hybrid` seeds 2-4 folders).
5. Copy the outputs to `PC4/units/explore_eegnet_<date>/` (`explore_report.md`, `explore_t1.csv`, `explore_comparisons.csv`, `machine_check.csv`): aggregate numbers only, no patient code (privacy check).
6. Check the locked Study 1 outputs are unchanged: rerun nothing; just record the SHA-256 of `PC4/units/study1_final_2026-12-08/*` before and after.

## Checkpoint must include

- Commit; archive checks; gather result; the two comparison rows (difference, 95% interval, p, Holm p) and the T1 rows per model and arm; the side-variable row; machine check summary; the label "Exploratory, added after unblinding" on every table.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
