# PC1: screening rerun with gated attention, folds 2-3, runs A-C

Phase: 2
Depends on: `PC4/checkpoints/08_attention_default.md` (DONE); `shared/DECISIONS.md` has the 6 Dec entry "screening trained with mean pooling"
Writes code to: nothing

## Goal

Rerun the deep screening units of folds 2-3 (repeat 0, seed 0, runs A, B, C) with the preregistered gated attention pooling (decided 6 Dec). No validation or test number is read, printed or written, whatever anyone relays.

## Steps

1. Check out the NeuroState_V2 commit recorded in `PC4/checkpoints/08_attention_default.md`; record it. Every job of this prompt runs at it. The package already has the TUEG Y patch (PC1/15). **This prompt replaces the earlier 19 (mean pooling), stopped on 6 Dec:** its partial jobs stay where they are, unused.
2. Stage 1 seed 0 checkpoints and the study template must be in place (as for the first screening; check SHA-256s against PC1/13 and PC1/14). Download from `NeuroState_Transfer` if missing (rule 5a).
3. **Claim** the units in `PC1/units/claims.md` before running.
4. **Jobs** per fold f and run R in A, B, C (in that order): `scr_<model>_<R>_r0_f<f>_s0_<arm>_rerun1`: eegnet, deep4, shallow, hybrid, seqcnn with `scratch` and `pre`; labram with `scratch`, `pre`, `rand`. Up to 2 small-model jobs side by side. LaBraM runs alone. Check in the first finished job's `results.json` that `cfg.pool` is `attention`; if not, stop at once.
5. **Report only:** per job finished / failed, best epoch, epochs run, minutes, pool; wall time per run; completeness-only merge with the newest `merge.py` (0 pool problems expected for the `_rerun1` jobs).
6. **Send:** `pred_PC1_scr_att_<date>.7z` into `NeuroState_Transfer/pred/` (rule 5a), part SHA-256s in the checkpoint.
7. If it would take more than 48 hours, finish whole runs, send them, write PARTIAL, and stop.

## Checkpoint must include

- Commit; pool check; job table (no scores); wall times; merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
