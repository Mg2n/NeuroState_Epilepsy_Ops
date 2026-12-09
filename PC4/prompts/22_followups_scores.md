# PC4 / 22: open PC1's two follow-ups once

Phase: exploratory (Study 1 paper)
Depends on: `PC4/checkpoints/21_followups_code.md` (DONE); `PC1/checkpoints/24_followup_jobs.md` (DONE); `PC3/checkpoints/08_ablation_seeds234.md` (DONE); `PC4/checkpoints/20_study2_scores.md` (DONE)
Writes code to: nothing

## Goal

Run `hybrid_vs_labram.py` and `seizure_followup.py` once each with scores, at the PC4/21 commit, and report whatever they show. Every table is labelled "Exploratory, added after unblinding (DECISIONS 9 Dec)".

## Steps

1. Download and check the `explore_followups/` archives (SHA-256 against PC1/24 and PC3/08); unpack into a new folder.
2. Gather without scores (0 problems expected); then one scored run of each module.
3. Copy aggregate outputs to `PC4/units/followups_<date>/`; privacy check. Study 1, Study 2 and EEGNet outputs in `PC4/units/` unchanged (SHA-256 before and after).

## Checkpoint must include

- Commit; gather results; all comparison rows (difference, 95% interval, p, Holm p); the descriptive tables; the cost table.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
