# PC2 / 08: Study 2 screening (LaBraM vs LaBraM-MS)

Phase: Study 2
Depends on: `PC2/checkpoints/07_screening_attention.md`; `PC4/checkpoints/07_labram_ms_code.md`; `shared/STUDY2_PREREGISTRATION.md` exists (dated 7 Dec 2026)
Writes code to: nothing

## Goal

Run Study 2's screening on PC2 (12 GB): `labram` and `labram_ms`, runs A, B, C, arms `scratch` and `pre`, repeat 0, folds 0-4, seed 0 (60 jobs). No validation or test number is read, printed or written.

## Steps

1. Check out NeuroState_V2 `62a949d` (attention default; contains `labram_ms`); record it; `train.DEFAULTS['pool']` must print `attention`.
2. Inputs already on PC2, check only: package with the TUEG Y patch (`package.py --verify` = PC1/15's MANIFEST SHA-256), LaBraM stage 1 seed 0 (`s1_labram_s0.pt`, SHA-256 as in PC1/13), the study template (`load_template(sha256=TEMPLATE_SHA256)`).
3. **First job alone:** `s2scr_labram_ms_A_r0_f0_s0_scratch`. Report `cfg.pool`, minutes and peak GPU memory. If it runs out of memory or fails, stop and report (no setting changed).
4. **Job lists** per run (A, then B, then C): `s2scr_<model>_<R>_r0_f<f>_s0_<arm>` for model in `labram`, `labram_ms`; arm in `scratch`, `pre`; f in 0-4 (20 per run). Run with `run_job --jobs <list> --machine PC2`, one job at a time (LaBraM never side by side).
5. **Report only:** per job finished / failed, best epoch, epochs run, minutes, `cfg.pool`; wall time per run; completeness-only merge of the 60 `s2scr_` jobs (newest `merge.py`, no `--scores`): 60 / 60, 0 problems.
6. **Send:** the 60 job folders without `progress.pt*` as `pred_PC2_s2scr_<date>.7z` into `NeuroState_Transfer/predictions/` with the **team** password (rule 5a); test it with `7z t` before uploading. Part SHA-256s in the checkpoint.

## Checkpoint must include

- Commit and pool check; input checks; the step 3 table; job table (no scores); wall times; merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
