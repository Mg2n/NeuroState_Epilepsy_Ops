# PC2 / 04: stage 1, LaBraM seeds 1-2

Phase: 2
Depends on: `PC2/checkpoints/03_phase1_wrapup.md`; `shared/PREREGISTRATION.md` exists (dated 4 Dec 2026)
Writes code to: nothing

## Goal

Train stage 1 LaBraM seeds 1 and 2 (decided 4 Dec) and upload them.

## Common rules for stage 1 jobs

- Pull NeuroState_V2 and check out `ffc58da` or later on the branch; record the commit. Check `NS_CKPT` holds no stray `s1_*.pt` (names only).
- Run each job with `python -m experiments.epilepsy.run_job --job s1_<model>_s<k>` (PC3/03 routes it to `stage1.py`). Never run a job ID that already finished; a rerun gets `_rerun1`.
- Seed 0 is the only seed scored on TUSZ eval (once). Other seeds score TUSZ dev only.
- No diagnosis data are read in this prompt.
- **Upload** (password: the PC user gives it in the chat or types it at the 7-Zip prompt, rule 5a; never written into any file): each checkpoint as `s1_<model>_s<seed>_<date>.7z` (`-mhe=on -mx=1`) into `NeuroState_Transfer/stage1/`, SHA-256 of every part in the checkpoint. Check free Drive storage first (`shared/TRANSFER.md`).

## Steps

1. Run `s1_labram_s1`, then `s1_labram_s2` (one at a time; nothing next to them).
2. Report per seed: best epoch, epochs run, minutes, TUSZ dev window AUC (aggregate).
3. Upload both checkpoints.
4. Optional, with the user's OK: delete the local package archive parts (decided 4 Dec).

## Checkpoint must include

- Table per seed, checkpoint SHA-256s, archive part SHA-256s, commit.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
