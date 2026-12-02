# PC1 / 09: stage 1 seizure-pretraining code

Phase: 1
Depends on: `PC1/checkpoints/07_core_verify_and_upload.md`; the shared branch of NeuroState_V2 contains the pushed code of PC2 (`train.py`, `models/`), PC3 (`run_job.py`, `jobs.py`, `scoring.py`) and PC4 (`level0/`, `checks/`): check with `git log origin/claude/zealous-hawking-8ht0u0` after `git fetch`; if any is missing, stop and say which
Writes code to: NeuroState_V2 `experiments/epilepsy/stage1.py`, `tests/test_stage1.py`

## Goal

Write and test the stage 1 code that PC1 (seed 0), PC2 and PC5 (foundation-model seeds 1-4) and PC3 (small-model seeds 1-4) will run in phase 2. **No real training in this prompt**, apart from a short speed check.

## Decisions it must follow (`shared/DECISIONS.md`, `shared/INTERFACES.md`)

- Sampling: every seizure window of TUSZ train plus an equal number of background windows drawn at random each epoch (seeded); balanced batches; early stopping and tuning on TUSZ dev only (30 Nov).
- Models built with `build_model(name)` and saved as that wrapper's state dict to `NS_CKPT\s1_<model>_s<k>.pt`, so `train.load_encoder` can load it (30 Nov).
- Hybrid and sequence CNN: microstate maps fitted on the TUSZ stage 1 training patients with the shared, Koenig-matched map function; the maps are saved inside the checkpoint.
- Network seed for stage 1 = 1000 x k (2 Dec).
- Scoring with PC3's `scoring.py` seizure-event functions: threshold 0.5, minimum event 8 s, no merging, any-overlap. **TUSZ eval is scored once, only for seed 0** of each model; seeds 1-4 on TUSZ dev only (29 Nov).

## Steps

1. Pull NeuroState_V2. Read PC2's `train.py` and PC3's `run_job.py`, `jobs.py`, `scoring.py`.
2. `stage1.py` with `fit_stage1(model_name, seed, cfg, progress)`, using PC2's training loop where it can (Adam, schedule, early stopping, progress saving and resume) and a `SeizureSet` that memory-maps `seizure/` like `PatientSet`.
3. Hook it into `run_job.py` for `s1_<model>_s<k>` job IDs (coordinate through the checkpoint if PC3's file needs a change: PC3 owns it; a one-line call in PC3's file is fine if PC3's checkpoint 02 hasn't started yet, otherwise ask).
4. A detector function for phase 2: run a stage 1 model over raw TUEG Y recordings (PC1 only) and return seizure intervals for `seizure_cut.py --intervals`. Use a lower threshold for **removal** than for scoring: windows with probability >= 0.3 are marked, plus 60 s either side (2 Dec: removing too much background costs little at a 14-minute cap; leaving a seizure in costs more).
5. Tests on the fake package: balanced epochs, checkpoint loads into `train.load_encoder`, resume works, a fake checkpoint's scoring matches a hand calculation.
6. Speed check on the real `seizure/` windows: EEGNet, 1 epoch, windows/s. No scoring on dev or eval.
7. Push.

## Checkpoint must include

- Commit hashes and test results; the speed check; the function names other PCs call.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
