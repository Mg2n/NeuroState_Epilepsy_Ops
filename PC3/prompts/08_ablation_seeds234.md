# PC3 / 08: hybrid ablation predictions, seeds 2-4

Phase: exploratory (Study 1 paper)
Depends on: `PC4/checkpoints/21_followups_code.md` (DONE); `shared/DECISIONS.md` 9 Dec entry for `hybrid_vs_labram_followup.md`
Writes code to: nothing

## Goal

If PC4/21 says the trained weights exist: for your Study 1 `hybrid` B `pre` confirmation jobs (seeds 2-4, 45 jobs), write predictions with the microstate input set to zero, using the PC4/21 script. **No metric is computed, read or written.** If PC4/21 says the weights don't exist, check that your job folders confirm it, write the checkpoint as DONE with "not possible", and stop.

## Steps

1. Check out the commit recorded in PC4/21; record it.
2. Run the ablation script on the 45 jobs; new `<job id>_msoff` folders only, originals untouched (count and fingerprint before and after).
3. Send the 45 folders (no weights, no `progress.pt*`) as `pred_PC3_xfu_<date>.7z` into `NeuroState_Transfer/predictions/explore_followups/` with the team password; `7z t` first.

## Checkpoint must include

- Commit; the folder check; archive SHA-256.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
