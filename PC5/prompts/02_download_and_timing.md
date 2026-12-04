# PC5 / 02: wiring check, download the package, timing test on real data

Phase: 1
Depends on: `PC5/checkpoints/01_foundation_model_report.md`; `PC2/checkpoints/02_download_and_timing.md` (DONE: `build_model` routes `labram` to your wrapper, added 3 Dec because PC1 and PC3 found it missing); `PC1/checkpoints/07_core_verify_and_upload.md`; `shared/DECISIONS.md` records the team's choice of **LaBraM or CBraMod** (if it still lists it under *Open*, stop); the shared branch of NeuroState_V2 contains the pushed code of PC2 (`train.py`, `models/__init__.py`) and PC3 (`run_job.py`, `jobs.py`, `scoring.py`) (check with `git log origin/claude/zealous-hawking-8ht0u0` after `git fetch`; if any is missing, stop and say which)
Writes code to: `models/foundation.py` and its tests only if the integration needs a fix

## Goal

Check that the chosen foundation model runs through PC2's training code and PC3's runner, get the real package onto PC5, and measure real speeds so the director can fix the unit split.

## Steps

1. Pull NeuroState_V2. Install `requirements_models.txt`, `requirements_foundation.txt`, `requirements_level0.txt`; check that torch and numpy didn't change. Run the full test suite.
2. **Integration**: the chosen model fine-tunes and predicts through `fit` / `predict_patients` and through `run_job.py` on the fake package, arms `scratch`, `pre` (with a fake stage 1 checkpoint) and `rand`, both pooling modes, 32-bit, `in_uv=50`. Fix only your own file if needed.
3. **NVIDIA setting**: ask the user to set *CUDA - Sysmem Fallback Policy: Prefer No Sysmem Fallback* in the NVIDIA Control Panel; record it.
4. **Drive**: `NS_TRANSFER` = `G:\My Drive\NeuroState_Transfer` (decided 3 Dec); confirm Drive for desktop has **no backup folders** (PC1 incident, 2 Dec).
5. **Download** both archive sets (`package_core_2026-12-01`, `package_stage1_2026-12-01`), check every part against `PC1/checkpoints/07_core_verify_and_upload.md`, print the extract command (**the user types the password**, never into this chat), unpack into `NS_DATA`, run `package.py --verify %NS_DATA%`, compare the hashes with PC1's checkpoint 06, make `NS_DATA` read-only, delete the local archive parts.
6. **Timing on real data** (repeat 0, fold 0, seed 0, results in `NS_WORKSPACE\epilepsy\timing\`, never in `NS_RESULTS`; speed only, no scores): the chosen foundation model, runs A and C, 1 epoch, 32-bit, batch 64: windows/s, minutes per epoch, peak GPU memory and RAM. Then EEGNet runs A and C, 2 epochs, and 1 / 2 / 3 EEGNet jobs side by side. Estimate hours per confirmation unit.
6b. **Koenig template and model fingerprint** (4 Dec): run `python -m experiments.epilepsy.level0.koenig_template --fetch` once (ask the user; report the SHA-256). For eegnet, deep4, shallow, hybrid, seqcnn, labram: parameter count and the fingerprint hash in the format of `shared/DECISIONS.md` (4 Dec; compare with PC1/11's table); for deep4, GPU-only speed and peak memory at batch 64 (compare with PC2's 16,004 w/s at 0.12 GB). LaBraM goes through `train.py` with `in_uv = 1` (4 Dec) and batch 64.
7. Write the table into `PC5/units/timing.md` (aggregate only).

## Checkpoint must include

- Test results and the integration result; verify results and hashes; the NVIDIA and Drive checks; the timing table and hours per unit.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
