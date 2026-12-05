# PC5 / 03: stage 1, LaBraM seeds 3-4

Phase: 2
Depends on: `PC5/checkpoints/02_download_and_timing.md`; `shared/PREREGISTRATION.md` exists (dated 4 Dec 2026)
Writes code to: nothing

## Goal

Train stage 1 LaBraM seeds 3 and 4 (decided 4 Dec) and upload them.

## Common rules for stage 1 jobs

- Pull NeuroState_V2 and check out `ffc58da` or later on the branch; record the commit. Check `NS_CKPT` holds no stray `s1_*.pt` (names only).
- Run each job with `python -m experiments.epilepsy.run_job --job s1_<model>_s<k>` (PC3/03 routes it to `stage1.py`). Never run a job ID that already finished; a rerun gets `_rerun1`.
- Seed 0 is the only seed scored on TUSZ eval (once). Other seeds score TUSZ dev only.
- No diagnosis data are read in this prompt.
- **Upload** (password: the PC user gives it in the chat or types it at the 7-Zip prompt, rule 5a; never written into any file): each checkpoint as `s1_<model>_s<seed>_<date>.7z` (`-mhe=on -mx=1`) into `NeuroState_Transfer/stage1/`, SHA-256 of every part in the checkpoint. Check free Drive storage first (`shared/TRANSFER.md`).

## Steps

1. Run `s1_labram_s3`, then `s1_labram_s4` (one at a time; nothing next to them).
2. Report per seed: best epoch, epochs run, minutes, TUSZ dev window AUC (aggregate).
3. Upload both checkpoints.

## Checkpoint must include

- Table per seed, checkpoint SHA-256s, archive part SHA-256s, commit.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
