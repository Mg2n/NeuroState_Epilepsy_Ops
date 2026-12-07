# PC4 / 11: the Study 1 screening choice (validation only)

Phase: 2
Depends on: `PC4/checkpoints/10_level0_one_commit.md`; `shared/STUDY2_PREREGISTRATION.md` exists (dated 7 Dec 2026)
Writes code to: nothing

## Goal

Pick, by **mean validation AUC only**, the run and arm of every Study 1 model and the winner of every level (preregistration, *Rounds and selection rules*). No T1, T2, T3 or T4 number is computed, printed or written.

## Steps

1. Code at the branch head with `choice.py` (PC4/09) and the job results at `62a949d`; record both commits.
2. Run `choice.py` on `screening_all` + `NS_RESULTS` (the 255 jobs of PC4/10's merge). It must first pass the completeness and pool checks (0 problems).
3. Report, from `choice.json` only:
   - **per level** (0, 1, 2, 3): the chosen model, run and arm, its mean validation AUC and the number of folds;
   - **per model** (spectral_lr, spectral_gbm, microstates_lr, eegnet, deep4, shallow, hybrid, seqcnn, late_fusion, labram): the chosen run and arm and its mean validation AUC.
   - `microstates_koenig_lr` and `labram` `rand` are secondary: list them per model, but they are not candidates for a level.
4. Check by grep that no output file contains a T1, T2, T3 or T4 row.
5. Copy `choice.json` (aggregate, no patient codes) into `PC4/units/choice_scr_2026-12-07.json` in this repo.

## Checkpoint must include

- The two tables above, the commits, the grep check. Nothing else about scores.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
