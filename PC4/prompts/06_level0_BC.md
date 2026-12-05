# PC4 / 06: Level 0 runs B and C

Phase: 2
Depends on: `PC4/checkpoints/05_l0_rerun_same_commit.md`; `PC1/checkpoints/15_tuegy_seizure_cut.md` (DONE)
Writes code to: nothing

## Goal

Level 0 runs B and C, repeat 0, folds 0-4, for all four Level 0 models, at the same commit as run A (`47f7f23`). No scores read.

## Steps

1. **Patch:** download `package/package_patch_tuegy_2026-12-05`, check its parts against PC1/15, apply it with the newest NeuroState_V2 (password as in rule 5a), and check with `package.py --verify --core` (decided 5 Dec until `--core` lands in `--apply-patch`).
2. Check out `47f7f23` for the jobs. Run `spectral_lr`, `spectral_gbm`, `microstates_lr`, `microstates_koenig_lr` for runs B and C, folds 0-4 (40 jobs).
3. Completeness-only merge with the newest `merge.py` on all Level 0 r0 jobs (A, B, C): expect 60 / 60, 0 problems.
4. With the PC4 user's OK, delete the local core archive parts (22.7 GB).

## Checkpoint must include

- Patch checks; commit; 40 / 40 jobs and times; merge result; free space on D:.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
