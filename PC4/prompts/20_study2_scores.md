# PC4 / 20: Study 2 scores, opened once (T1-T3)

Phase: Study 2
Depends on: `PC4/checkpoints/19_study2_analysis_code.md` (DONE); `shared/DECISIONS.md` has an entry "Team go for Study 2 unblinding"
Writes code to: nothing

## Goal

Run `study2_analysis.py` with `--scores` **once**, at the commit recorded in PC4/19, on the folder gathered there. Report whatever it shows. T4 stays closed.

## Steps

1. Check out the PC4/19 commit; rerun the gather without scores (expect 0 problems); then one `--scores` run.
2. Copy the outputs (aggregate only) to `PC4/units/study2_final_<date>/`; privacy check.
3. Record the SHA-256 of `PC4/units/study1_final_2026-12-08/*` and `PC4/units/explore_eegnet_2026-12-09/*` before and after: unchanged.

## Checkpoint must include

- Commit; gather result; **the primary result** (difference, 95% interval, t, p, folds better / worse); both models' T1 rows; T2 and T3; side-variable row.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
