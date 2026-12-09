# PC1 / 24: follow-up jobs (LaBraM-MS stage 1, eval predictions, ablation seeds 0-1)

Phase: exploratory (Study 1 paper)
Depends on: `PC4/checkpoints/21_followups_code.md` (DONE); `shared/DECISIONS.md` 9 Dec entries for PC1's two proposals
Writes code to: nothing

## Goal

Produce the predictions for PC1's two 9 Dec follow-ups. **No metric is computed, read, printed or written**, including TUSZ dev and eval numbers for the new jobs beyond what `stage1.py` itself stores for early stopping.

## Steps

1. Check out the commit recorded in PC4/21; record it. The ablation step uses `62a949d`'s model code as the PC4/21 script says.
2. **Train `s1_labram_ms_s0` to `s4`** (TUSZ train, early stopping on TUSZ dev; **no eval scoring** inside the job). One at a time. Record minutes and best epoch only.
3. **Stage 1 eval predictions** (PC4/21 script, predictions only) for `s1_{eegnet,hybrid,labram,labram_ms}_s{0..4}` (20 checkpoints). Download any you don't hold from `stage1/` and check its SHA-256 against its trainer's checkpoint.
4. **Ablation** (only if PC4/21 says the weights exist): for your Study 1 `hybrid` B `pre` jobs, seeds 0-1 (30 jobs), write the `_msoff` predictions with the PC4/21 script.
   - **Run it with the training determinism settings on** (director, 9 Dec, from PC3/08): without them the script's self-check refused 38 / 45 jobs on PC3 (differences 1e-4 to 8e-4). Use one command line, no new file: `python -c "import sys; from experiments.epilepsy import train, ablation_msoff; train.set_determinism(0); sys.argv=['ablation_msoff'] + sys.argv[1:]; ablation_msoff.main()" <the same arguments>`. Expect every self-check difference 0. If a job is still refused, stop and report (no workaround).
5. **Send** all prediction folders (no weights, no `progress.pt*`) as `pred_PC1_xfu_<date>.7z` into `NeuroState_Transfer/predictions/explore_followups/` with the team password; `7z t` first. Also upload the five `s1_labram_ms_s<k>` checkpoints as encrypted archives to `stage1/`, as for other stage 1 checkpoints.

## Checkpoint must include

- Commits; job table for step 2 (minutes, best epoch, no AUC); the list of 20 eval prediction folders; ablation folders (or "not possible"); archive and checkpoint SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
