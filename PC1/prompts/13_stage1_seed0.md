# PC1 / 13: stage 1, seed 0

Phase: 2
Depends on: `PC1/checkpoints/12_study_template.md`; `shared/PREREGISTRATION.md` exists (dated 4 Dec 2026)
Writes code to: nothing (fixes to `stage1.py` only if a job fails, with a test)

## Goal

Train stage 1 seed 0 of `eegnet`, `deep4`, `shallow` and `labram`, score each once on TUSZ eval, pick the TUEG Y detector model, and upload the four checkpoints (decided 4 Dec).

## Common rules for stage 1 jobs

- Pull NeuroState_V2 and check out `ffc58da` or later on the branch; record the commit. Check `NS_CKPT` holds no stray `s1_*.pt` (names only).
- Run each job with `python -m experiments.epilepsy.run_job --job s1_<model>_s<k>` (PC3/03 routes it to `stage1.py`). Never run a job ID that already finished; a rerun gets `_rerun1`.
- Seed 0 is the only seed scored on TUSZ eval (once). Other seeds score TUSZ dev only.
- No diagnosis data are read in this prompt.
- **Upload** (the PC user types the password at the 7-Zip prompt, never in the chat): each checkpoint as `s1_<model>_s<seed>_<date>.7z` (`-mhe=on -mx=1`) into `NeuroState_Transfer/stage1/`, SHA-256 of every part in the checkpoint. Check free Drive storage first (`shared/TRANSFER.md`).

## Steps

1. **LaBraM weights:** with the PC1 user's OK, download the published weights as PC5's wrapper expects; check the SHA-256 against PC5/01's pinned value (`7c50583826af...`).
2. Run `s1_eegnet_s0`, `s1_deep4_s0`, `s1_shallow_s0`, `s1_labram_s0` one at a time (or 2 small ones side by side if the timing allows; never next to LaBraM).
3. For each: best epoch, epochs run, minutes, TUSZ dev window AUC at the best epoch, and TUSZ eval (once): window AUC, event sensitivity, false alarms per 24 h (threshold 0.5, 8 s, any-overlap). Aggregate only.
4. **Detector choice:** the model with the highest **TUSZ dev** window AUC (never eval). Name it; don't run the detector yet.
5. Upload the four checkpoints (above).

## Checkpoint must include

- The stage 1 table (dev and eval per model), the detector model, checkpoint SHA-256s, archive part SHA-256s, commit.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
