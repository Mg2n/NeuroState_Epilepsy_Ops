# PC4 / 25: open T4 once (Study 1 and Study 2)

Phase: 5 (final tests)
Depends on: `PC4/checkpoints/24_t4_level0.md` (DONE); `shared/DECISIONS.md` has an entry "Team go for T4" (10 Dec; opened before the T1-T3 drafts, recorded deviation)
Writes code to: nothing

## Goal

Run `t4_analysis.py --scores` once at the PC4/23 commit, on the PC4/24 folder, and report whatever it shows (DECISIONS 10 Dec (4)).

## Steps

1. Rerun the gather without scores (0 problems), then one `--scores` run.
2. Copy aggregate outputs to `PC4/units/t4_final_<date>/`; privacy check; every earlier `PC4/units/*_final_*` and follow-up folder unchanged (SHA-256 before and after).

## Checkpoint must include

- Commit; gather; per model T4 AUC [95% CI] and balanced accuracy for Nigeria, Guinea-Bissau and both; the Study 2 pair difference with its interval; side notes.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
