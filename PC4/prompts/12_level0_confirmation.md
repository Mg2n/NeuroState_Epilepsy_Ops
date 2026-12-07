# PC4 / 12: Study 1 confirmation, Level 0

Phase: 3 (confirmation)
Depends on: `PC4/checkpoints/11_screening_choice.md`; `shared/DECISIONS.md` has the 7 Dec entry "Study 1 screening choice"
Writes code to: NeuroState_V2 only if step 1 finds the confirmation ID form missing for Level 0 (PC4 is the code PC; with a test)

## Goal

Level 0's confirmation: `spectral_gbm`, run A, repeats 0-2 x folds 0-4 x seeds 0-4 (75 jobs) at `62a949d` (decided 7 Dec). Rule 14a: no validation or test number is read, printed or written.

## Steps

1. Check that the runner accepts Level 0 confirmation IDs in the same form as the deep ones (`conf_spectral_gbm_A_r<r>_f<f>_s<k>`, no arm, or the form the code defines; report it). If it doesn't, add it at a new commit with a test, and use that commit for these 75 jobs only (Level 0 code otherwise unchanged; say so).
2. Run the 75 jobs. Report finished / failed and times.
3. Completeness-only merge (no `--scores`): 75 / 75, 0 problems.
4. Send `pred_PC4_conf_L0_<date>.7z` into `NeuroState_Transfer/predictions/` with the team password, `7z t` first; part SHA-256s in the checkpoint.

## Checkpoint must include

- Commit(s); the ID form; 75 / 75; merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
