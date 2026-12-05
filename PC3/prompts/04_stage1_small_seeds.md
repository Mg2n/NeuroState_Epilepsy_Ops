# PC3 / 04: stage 1, seeds 1-4 of EEGNet, Deep4 and Shallow

Phase: 2
Depends on: `PC3/checkpoints/03_stage1_routing.md`; `shared/PREREGISTRATION.md` exists (dated 4 Dec 2026)
Writes code to: nothing

## Goal

Train stage 1 seeds 1-4 of `eegnet`, `deep4` and `shallow` (12 jobs, decided 4 Dec) and upload them.

## Common rules for stage 1 jobs

- Pull NeuroState_V2 and check out `ffc58da` or later on the branch; record the commit. Check `NS_CKPT` holds no stray `s1_*.pt` (names only).
- Run each job with `python -m experiments.epilepsy.run_job --job s1_<model>_s<k>` (PC3/03 routes it to `stage1.py`). Never run a job ID that already finished; a rerun gets `_rerun1`.
- Seed 0 is the only seed scored on TUSZ eval (once). Other seeds score TUSZ dev only.
- No diagnosis data are read in this prompt.
- **Upload** (password: the PC user gives it in the chat or types it at the 7-Zip prompt, rule 5a; never written into any file): each checkpoint as `s1_<model>_s<seed>_<date>.7z` (`-mhe=on -mx=1`) into `NeuroState_Transfer/stage1/`, SHA-256 of every part in the checkpoint. Check free Drive storage first (`shared/TRANSFER.md`).

## Steps

1. **Before starting** (ask the PC3 user): set rule 19 (*Prefer No Sysmem Fallback*) and confirm; clear `%TEMP%\pytest-of-*` on C:; run pytest only with `--basetemp` on E: from now on.
2. Run the 12 jobs, at most 2 side by side, EEGNet and Shallow first, Deep4 last (Deep4 is slow here with deterministic cuDNN: about 2,000 windows/s).
3. Report per job: best epoch, epochs run, minutes, TUSZ dev window AUC (aggregate). If the whole set would take more than 30 hours, stop after the first 6, report, and say so.
4. Upload the checkpoints (one archive per checkpoint).

## Checkpoint must include

- Table per job, checkpoint SHA-256s, archive part SHA-256s, commit, rule 19 yes / no.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
