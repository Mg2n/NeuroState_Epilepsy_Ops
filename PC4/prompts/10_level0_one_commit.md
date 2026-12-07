# PC4 / 10: Level 0 screening at the rerun commit

Phase: 2
Depends on: `PC4/checkpoints/09_choice_only_tool.md`
Writes code to: nothing

## Goal

All of screening at one commit (rule 12; decided 7 Dec, PC4/09 question 1, option a): rerun **all 60 Level 0 screening jobs** (spectral_lr, spectral_gbm, microstates_lr, microstates_koenig_lr; runs A, B, C; repeat 0; folds 0-4) at **`62a949d`**, so late fusion and every level comparison use one commit. No score is read.

## Steps

1. Check out `62a949d` (the attention rerun's job commit); record it.
2. Rerun the 60 jobs with the next free suffix of each job ID (`_rerun2` where a `_rerun1` exists, else `_rerun1`).
3. Completeness merge (newest `merge.py`, no `--scores`) over `screening_all` + `NS_RESULTS`: expect 255 / 255, **0 problems** (no commit problem in late fusion; late fusion folds 30 / 30), the earlier Level 0 runs listed as superseded.
4. **Don't run the choice**: it waits for the Study 2 date (`shared/DECISIONS.md`).

## Checkpoint must include

- Commit; 60 / 60 and times; the merge result.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
