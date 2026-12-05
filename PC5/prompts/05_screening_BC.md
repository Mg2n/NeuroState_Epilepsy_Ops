# PC5: screening runs B and C, folds 2-3

Phase: 2
Depends on: `PC5/checkpoints/04_screening_A.md`; `PC1/checkpoints/15_tuegy_seizure_cut.md` (DONE); `shared/DECISIONS.md` has the 5 Dec entry with "Screening runs B and C"
Writes code to: nothing

## Goal

Run screening runs B and C for folds 2-3 (repeat 0, seed 0) on this PC, at the same job code commit as run A (rule 11; decided 5 Dec). No validation or test numbers are read or reported.

## Steps

1. **Patch:** download `package/package_patch_tuegy_2026-12-05`, check its parts against `PC1/checkpoints/15_tuegy_seizure_cut.md`, and apply it with the newest NeuroState_V2 (`package.py --apply-patch`; password as in rule 5a). `package.py --verify` must pass with the new MANIFEST SHA-256 from PC1/15. Record it.
2. **Code for the jobs:** check out the commit recorded in `PC1/checkpoints/14_stage1_maps_models.md` (the same as run A). Record it.
3. **Claim** the units in `PC5/units/claims.md` (`scr_B_r0_f<f>`, `scr_C_r0_f<f>`).
4. **Jobs per fold f and run R in B, C:** `scr_<model>_<R>_r0_f<f>_s0_<arm>`: eegnet, deep4, shallow, hybrid, seqcnn with `scratch` and `pre`; labram with `scratch`, `pre`, `rand` (13 per fold and run). Run B before run C. Up to 3 small-model jobs side by side. LaBraM runs alone.
5. **Report only:** per job finished / failed, best epoch, epochs run, minutes; a completeness-only merge (newest `merge.py`, no `--scores`). **Never print or write any score.**
6. **Send:** `pred_PC5_scr_BC_<date>.7z` into `NeuroState_Transfer/pred/` (rule 5a), part SHA-256s in the checkpoint.
7. If the whole prompt would take more than 48 hours, finish run B for all its folds, send it, write a PARTIAL checkpoint, and stop.

## Checkpoint must include

- Patch and MANIFEST checks; job commit; job table (no scores); merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
