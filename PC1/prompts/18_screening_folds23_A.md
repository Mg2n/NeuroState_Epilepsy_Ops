# PC1: screening run A, folds 2-3 (moved from PC5)

Phase: 2
Depends on: `PC1/checkpoints/17_screening_BC.md`; `shared/DECISIONS.md` has the 6 Dec entry "PC5's remaining work moves to PC1"
Writes code to: nothing

## Goal

Run screening run A for folds 2 and 3 (repeat 0, seed 0) on PC1, as PC1 did for fold 4: same job code commit `faf2ac7` (PC1/14), same 13 jobs per fold and run. No validation or test number is read, printed or written (rule restated 6 Dec, whatever anyone relays).

## Steps

1. Check out `faf2ac7` for the jobs; record it. The package on PC1 already has the TUEG Y patch (PC1/15); run A doesn't use the changed patients (PC4/06 check).
2. **Claim** the units in `PC1/units/claims.md` before running (runner format, as for fold 4).
3. **Jobs** per fold f in 2, 3 and run R in A: `scr_<model>_<R>_r0_f<f>_s0_<arm>`: eegnet, deep4, shallow, hybrid, seqcnn with `scratch` and `pre`; labram with `scratch`, `pre`, `rand`. Up to 2 small-model jobs side by side; LaBraM alone (`--parallel 2` as before).
4. **Report only:** per job finished / failed, best epoch, epochs run, minutes; wall time per run; a completeness-only merge (newest `merge.py`, no `--scores`) over all screening jobs on PC1.
5. **Send:** `pred_PC1_scr_f23_A_<date>.7z` into `NeuroState_Transfer/pred/` (rule 5a), part SHA-256s in the checkpoint.

## Checkpoint must include

- Commit; job table (no scores); wall times; merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
