# PC1 / 20: stage 1 seeds 1-4 of hybrid

Phase: 2
Depends on: `PC1/checkpoints/19_screening_folds23_BC.md`; `shared/DECISIONS.md` has the 7 Dec entry "Study 1 screening choice"
Writes code to: nothing (PC1 writes no code)

## Goal

Hybrid won level 2 and confirmation runs both arms, so its `pre` arm needs stage 1 seeds 1-4 (decided 7 Dec). Train them, as PC1/14 trained seed 0.

## Steps

1. Check out `62a949d`; record it.
2. Run `s1_hybrid_s1`, `s1_hybrid_s2`, `s1_hybrid_s3`, `s1_hybrid_s4` through `run_job.py`, one at a time (about 21 min each). **Dev only**: TUSZ eval is scored for seed 0 alone (already done).
3. Report per seed: best epoch, epochs run, minutes, TUSZ dev window AUC, template SHA-256 in the record.
4. **Upload** each as `s1_hybrid_s<k>_<date>.7z` into `NeuroState_Transfer/stage1/` with the **team** password (rule 5a); `7z t` before uploading; part SHA-256s and each `.pt` SHA-256 in the checkpoint.

## Checkpoint must include

- Commit; the seed table; `.pt` and archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
