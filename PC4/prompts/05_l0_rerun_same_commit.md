# PC4 / 05: Level 0 run A spectral jobs at one commit

Phase: 2
Depends on: `PC4/checkpoints/04_template_switch.md`
Writes code to: `merge.py` only if step 2 needs it, with a test

## Goal

Every Level 0 unit holds all versions at one commit (rule 11; decided 5 Dec).

## Steps

1. At NeuroState_V2 `47f7f23` (or later on the branch with no change to Level 0; record it), rerun the 10 spectral run A r0 jobs (`spectral_lr`, `spectral_gbm`, folds 0-4) as `<job id>_rerun1`.
2. `merge.py` (completeness only, no scores) must use the latest run of each job and report 0 commit problems for `l0_r0_f0`-`f4`. If it doesn't handle `_rerun1` yet, add that with a test.
3. Commit / push any code; report the merge result.
4. With the PC4 user's OK, delete the local package archive parts (decided 4 Dec).

## Checkpoint must include

- Commit used, 10 / 10 reruns finished, merge result (0 problems expected), free space on D:.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
