# Checkpoint: PC1 / 09_stage1_code

Status: DONE
Date and time: 2026-12-03 10:10
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: 9336384 (branch claude/zealous-hawking-8ht0u0, on top of origin's 92e2d5e)
Ops repo commit at start: 0cb9717

## What was done
- Checked the dependencies:
  - checkpoint 07 is DONE;
  - after `git fetch`, `origin/claude/zealous-hawking-8ht0u0` holds PC2's `train.py` and `models/`, PC3's `run_job.py`, `jobs.py` and `scoring.py`, and PC4's `level0/` and `checks/`.
- Read PC2's `train.py`, `sampler.py` and `models/`, PC3's `run_job.py`, `jobs.py`, `progress.py` and `scoring.py`, PC4's `level0/microstate_lr.py`, and PC5's `models/foundation.py`.
- Wrote `experiments/epilepsy/stage1.py`: training, checkpoint, scoring, one-job runner, detector, speed check.
- It reuses PC2's training pieces:
  - Adam with weight decay 1e-3, cosine schedule, augmentation, determinism;
  - optimiser and random-state saving, so a stopped job resumes;
  - head freezing.
- It reuses PC3's pieces:
  - the memory-mapped `PatientSet` (`SeizureSet` is a subclass reading `seizure/`);
  - the split-lock check;
  - `Progress`;
  - the job-folder helpers;
  - `scoring.seizure_event_metrics`.
- It reuses PC4's map function and PC5's foundation wrapper.
- Wrote `tests/test_stage1.py`, 18 tests on the fake package, all passing.
- Ran the speed check on the real `seizure/` windows: EEGNet, no dev or eval scoring, nothing saved.
- Did **not** edit PC3's `run_job.py`. PC3's checkpoint 02 is already DONE, so the prompt says to ask. The exact lines are under *Questions for the director*.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `stage1.py` | NeuroState_V2 `experiments/epilepsy/` | 1 file, 689 lines | in git, 9336384 |
| `test_stage1.py` | NeuroState_V2 `experiments/epilepsy/tests/` | 18 tests | in git, 9336384 |

No checkpoint, results or data files were written. The speed check saves nothing.

## Functions other PCs call
| Function | Use |
|---|---|
| `stage1.run_s1_job(job_id, data=None, results=None, device=None, machine=None, cfg_overrides=None, quiet=False, ckpt_dir=None)` | One `s1_<model>_s<k>` job. Returns `done` / `skipped` / `busy` / `refused` / `failed`, the same as `run_job.run_one`. It writes `NS_CKPT/s1_<model>_s<k>.pt` and `NS_RESULTS/s1_<model>_s<k>/` (`results.json`, `s1_metrics.csv` aggregate, `log.txt`, `progress.pt`). |
| `python -m experiments.epilepsy.stage1 --job s1_<model>_s<k>` | The same from the command line, until `run_job.py` routes `s1_` IDs (below). |
| `stage1.fit_stage1(model_name, seed, cfg, progress)` | `seed` = k (0-4). Network seed = 1000 x k. |
| `stage1.save_checkpoint(fit, path)` / `stage1.load_stage1(path)` | The file is `{"model": build_model(name) state dict, "maps": [4, 19] or None, "info": {...}}`. `train.load_encoder` reads it as it is: it skips the head and the maps (tested, including PC2's pretrained arm running from it). |
| `stage1.score_split(model, seizure_set)` | Window AUC plus PC3's any-overlap event metrics: threshold 0.5, minimum 8 s, no merging, per patient and then summed. |
| `stage1.detect_to_csv(ckpt, edf_paths, out_csv, thr=0.3)` | TUEG Y detector (PC1 only). Writes `path,start_s,stop_s` for `seizure_cut.py --intervals`. |

## Numbers that matter
**Speed check** (`python -m experiments.epilepsy.stage1 --speed eegnet`, package in `C:\NeuroState_Fast\epilepsy\data`, RTX 5070, memory map):

| | Epoch 1 | Epoch 2 |
|---|---|---|
| Training windows per epoch (24,544 seizure + 24,544 background) | 49,088 | 49,088 |
| Seconds | 11.8 | 15.8 |
| Windows per second | 4,164 | 3,109 |

- The first version read the windows batch by batch and managed 2,409 windows/s in one epoch (36,639 reads). It now reads each epoch's draws once, as `train.py` does.
- The speed is limited by reading the 18.95 GB `seizure/` folder from the NVMe drive. The second epoch draws new background windows that aren't in the file cache yet.
- So one EEGNet epoch takes about 12-16 s, plus TUSZ dev scoring. Up to 40 epochs is about 10-15 minutes per model.

**Stage 1 data**, aggregate, from the same run:
- TUSZ train: 541 patients, 0 without a file, 24,544 seizure windows, 585,250 background windows.
- Split lock 576f979556c2... (as locked in checkpoint 04).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (no patient codes, aggregate numbers only, names only) |
| `pytest experiments/epilepsy/tests/test_stage1.py` | 18 passed, 0 failed (16 s, GPU) |
| Balanced epochs | every TUSZ-train seizure window exactly once per epoch, the same number of background windows without repeats, every batch half and half, a new background draw each epoch, same seed gives the same plan |
| Checkpoint loads into `train.load_encoder` | yes: encoder weights equal, head skipped; PC2's `fit(arm="pre", init_ckpt=...)` runs from it; hybrid / seqcnn maps saved inside and ignored by fine-tuning (the fold's maps stay) |
| Resume | a run stopped after epoch 2 of 4 and resumed gives the same history and byte-identical weights; a job that failed after training resumes and finishes without retraining |
| Scoring vs a hand calculation | a stand-in network with known window probabilities over 2 patients and 3 recordings: 2 reference events, 1 detected, 1 false alarm, background hours and false alarms per 24 h, window AUC: all equal to the hand values |
| TUSZ eval only for seed 0, once | seed 1 scores dev only; seed 0 scores dev and eval; a rerun of seed 0 (`_rerun1`) does not score eval again |
| Maps from the shared function | PC4's `fit_fold_maps` on the TUSZ-train patients only, cached and reused |
| LaBraM path (random weights in the test) | head only first, then the whole network; the checkpoint loads into PC5's wrapper |
| Whole suite `pytest experiments/epilepsy/tests` on PC1, before `stage1.py` | 230 passed, 21 failed, 3 skipped. None of the failures is PC1 code (see *Problems*) |

## Code pushed to NeuroState_V2
- `9336384` epilepsy: `stage1.py`, stage 1 seizure pretraining, scoring and the TUEG Y detector, with tests (PC1/09).

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **`seizure/` has no 2-20 Hz band (`x_ms`).** Only `x`, `y` and `start_s` are stored (`shared/INTERFACES.md`). Hybrid, seqcnn and the stage 1 maps need `x_ms`.
  - `stage1.py` derives it from `x` with the package's own filter (MNE FIR 2-20 Hz, zero phase), run by run over continuous windows.
  - It caches the result once per patient as float16 in `NS_S1_MS_CACHE`, default `<package>/../seizure_ms_cache`, about 19 GB for all 631 patients.
  - It differs slightly from the diagnosis package's `x_ms`, which was filtered from the raw signal before clipping and with no gaps.
  - Nothing is cached yet. On PC1 the default folder is outside the approved fast folder, so the PC1 user will be asked before the first hybrid / seqcnn stage 1 run.
- **The shared map function is not Koenig-matched yet**, and has no 200,000-peak cap. `level0.microstate_lr.fit_fold_maps` (PC4) returns k-means maps in arbitrary order and caps peaks per patient, not in total.
  - `stage1.py` calls it, as decided, and keeps the total under 200,000 by giving each training patient the same number of windows.
  - Until the function matches maps to Koenig A-D, a stage 1 hybrid / seqcnn would learn map k in a different order from the fold's maps used in fine-tuning. **Hybrid and seqcnn stage 1 should not run before that is fixed.**
- **Early-stopping score:** window-level AUC on TUSZ dev. The prompt names no score. The event metrics need a threshold and jump from epoch to epoch.
- **Foundation model in stage 1:** it starts from the published weights and uses the fine-tuning recipe: head only for 5 epochs at 1e-3, then the whole network at 1e-4. CNNs train from scratch at 1e-3. This follows "same recipe as every other deep model" (3 Dec).
  - `stage1.py` builds LaBraM through PC5's wrapper with `in_uv=1.0`, because x is in microvolts.
  - PC2's `build_model` does not route `labram` yet: it raises. So `train.fit` can't fine-tune LaBraM until it does. That is for PC2 / PC5.
- **Detector margin:**
  - `stage1.py` marks windows with p >= 0.3 and joins consecutive ones.
  - `seizure_cut.py` already widens every interval by `MARGIN_S` = 60 s on each side, so the detector does not add it again (tested).
  - The detector reads the same span as the package (up to 62 minutes), cleans it with `preprocess.clean_raw`, and also scores the first minute, because a seizure there reaches later windows through the 60 s margin.
  - It has not been run on a real TUEG Y recording: that is phase 2.
- **PC1's environment, from the whole test suite:**
  - (a) `braindecode` and `lightgbm` are not installed on PC1 (`requirements_models.txt`, `requirements_level0.txt`). So deep4 and shallow can't run here, stage 1 included, and the Level 0 GBM / checks tests fail. Installing them needs the PC1 user's OK (a download).
  - (b) `git` is not on the PATH that Python sees on PC1. PC3's pool-claim test fails, and `results.json` would record the code commit as "unknown". The test passes with Git added to the PATH. The PC1 user should add `C:\Program Files\Git\cmd` to the PATH, or run jobs from a shell that has it.
  - (c) PC4's `test_level0.py::test_assemble_no_leak` and two related tests write a fake package without `splits/LOCK.sha256`, and PC3's `jobs.py` now refuses that. This is for PC4.
- Deep4 and shallow stage 1 are not tested on PC1 because of (a). The code path is the same as EEGNet's.

## Questions for the director
1. **PC3's `run_job.py`:** please let PC3 route `s1_` IDs to `stage1.py`. In `run_one`, before `check_runnable(job)`:
   ```python
   if job.round == "s1":
       from experiments.epilepsy import stage1
       return stage1.run_s1_job(job_id, data, results, device, machine, cfg_overrides, quiet=quiet)
   ```
   Then delete the `s1` refusal in `check_runnable`. Until then, stage 1 runs with `python -m experiments.epilepsy.stage1 --job s1_<model>_s<k>`.
2. **Koenig matching and the 200,000-peak cap** in the shared map function (PC4): needed before any hybrid / seqcnn job, stage 1 or fold maps.
3. Is a derived `x_ms` for `seizure/` acceptable (above)? The other choice is rebuilding `package_stage1` with `x_ms`: about 19 GB more to upload, and PC2, PC3 and PC5 download again.
4. Early stopping on TUSZ dev window AUC: OK?

## Next
Phase 2 stage 1 runs, once the director releases them, after questions 1-2. PC1 user:
- OK to install `braindecode` / `lightgbm` into the workspace venv;
- Git on the PATH.
