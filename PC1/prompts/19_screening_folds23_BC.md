# PC1 / 19: screening rerun with gated attention, folds 2-3, runs A-C

Phase: 2
Depends on: `PC1/checkpoints/18_screening_folds23_A.md`; `PC4/checkpoints/08_attention_default.md` (DONE); `shared/DECISIONS.md` has the 6 Dec entry "screening trained with mean pooling"
Writes code to: nothing (PC1 writes no code, 6 Dec)

## Goal

Rerun the deep screening units of folds 2 and 3 (repeat 0, seed 0, runs A, B, C: 78 jobs) with the preregistered gated attention pooling (decided 6 Dec). **This prompt replaces the earlier prompt 19 (mean pooling), stopped on 6 Dec;** its partial job folders stay where they are, unused and undeleted. No validation or test number is read, printed or written, whatever anyone relays.

## Steps

1. **Code:** `git fetch` in `NS_CODE` and check out the commit recorded in `PC4/checkpoints/08_attention_default.md` (detached is fine). Record it, and check `python -c "from experiments.epilepsy import train; print(train.DEFAULTS['pool'])"` prints `attention`. If not, stop.
2. **Inputs already on PC1, check only:**
   - package in `NS_DATA` (`C:\NeuroState_Fast\epilepsy\data` since PC1/12) with the TUEG Y patch: `package.py --verify` gives the MANIFEST SHA-256 of PC1/15;
   - the six stage 1 seed 0 checkpoints in `NS_CKPT`: SHA-256s as in PC1/13 and PC1/14;
   - the study template: `load_template(sha256=TEMPLATE_SHA256)` loads.
3. **Claims:** units `scr_r0_f2_s0` and `scr_r0_f3_s0` are already claimed by PC1 (6 Dec, `c7cf685`). Don't claim them again.
4. **First job alone, as a check:** `scr_labram_A_r0_f2_s0_scratch_rerun1` by itself. From its `results.json` report `cfg.pool` (must be `attention`), minutes, and peak GPU memory (`torch.cuda.max_memory_allocated` from the log, or `nvidia-smi` during the run). If it fails or runs out of memory, **stop and report** (no workaround: don't change the batch, the pool or any setting).
5. **Job lists:** write them as before (`NS_WORKSPACE\epilepsy\joblists\`), one per run: `pc1_att_scr_<R>_r0_f23.csv`. Every job ID ends in `_rerun1`: `scr_<model>_<R>_r0_f<f>_s0_<arm>_rerun1`, for f in 2, 3, models eegnet, deep4, shallow, hybrid, seqcnn with arms `scratch` and `pre`, and labram with `scratch`, `pre`, `rand`. That's 26 per run, 78 in total (the step 4 job counts as done and is skipped).
6. **Run** each list with `python -m experiments.epilepsy.run_job --jobs <list> --machine PC1 --parallel 2`, run A, then B, then C (LaBraM runs alone, as before).
7. **Report only:** per job finished / failed, best epoch, epochs run, minutes and `cfg.pool`; wall time per run. Completeness-only merge with the newest `merge.py` (no `--scores`) on the 78 `_rerun1` jobs: expect 78 / 78 and **0 pool problems**. The old mean-pool folders of folds 2-3 must show as superseded, not as problems.
8. **Send:** pack only the 78 `_rerun1` job folders, without `progress.pt` and `progress.pt.prev` (the same files as PC1/17: `results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`), as `pred_PC1_scr_att_f23_<date>.7z` into `NeuroState_Transfer/pred/` (rule 5a). Part SHA-256s in the checkpoint.
9. If the whole prompt would pass 48 hours, finish whole runs, send them, write PARTIAL, and stop.

## Checkpoint must include

- Commit and the `attention` check; input checks; the step 4 table (pool, minutes, peak memory); job table (no scores); wall time per run; merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
