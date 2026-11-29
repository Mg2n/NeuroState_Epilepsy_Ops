# PC2 / 01: model wrappers, pooling, sampler and training code

Phase: 0
Depends on: `PC2/checkpoints/00_setup.md` (DONE; or PARTIAL only because Python is 3.14.3 instead of 3.14.0, which is accepted: `shared/DECISIONS.md`, 30 Nov)
Writes code to: NeuroState_V2 `experiments/epilepsy/requirements_models.txt`, `experiments/epilepsy/models/`, `sampler.py`, `train.py`, `tests/test_models.py`, `tests/test_train.py`

## Goal

Write and test, on the fake package, every deep model of levels 1 and 2 behind the one interface in `shared/INTERFACES.md`, plus the training code the job runner (PC3) will call. The foundation model is prompt 02.

## Steps

1. Pull NeuroState_V2. Read `experiments/models.py` (EEGNet, the microstate branch, the hybrid), `experiments/run_experiment.py` (training loop, crops, early stopping, class weights) and `experiments/microstates.py`. Reuse them; don't change them.
2. **`models/`**, each exposing `build_model(name, n_chans=19, n_times=512, n_classes=2, **kw)`, plus `model.embed(x)` (window embedding) and `model.head`:
   - `eegnet`: wraps `MicroStateNet(use_ms=False)`.
   - `deep4`, `shallow`: braindecode `Deep4Net` and `ShallowFBCSPNet` for 19 x 512 at 128 Hz. Install braindecode into the venv and write it, with its exact version and any packages it pulls in, to `experiments/epilepsy/requirements_models.txt` (yours; don't edit PC1's `requirements_reference.txt`). Check that installing it didn't change torch or numpy. Check that the input length works for Deep4 and note any setting you had to choose.
   - `hybrid`: `MicroStateNet(use_ms=True)`. Its microstate input is the 4 |spatial correlation| traces of `x_ms` against the 4 maps fitted on the **training patients of the fold** (`experiments/microstates.py`). The wrapper takes the maps as an argument (`set_maps(maps)`); it never fits maps itself.
   - `seqcnn`: the microstate branch alone on one-hot A-D labels (as in the follow-up study).
   - `late_fusion` is not a network: it averages saved probabilities, so it lives in PC4's merge, not here.
3. **`models/pooling.py`**: `mean` (average of window probabilities, as now) and `attention` (gated attention over window embeddings, Ilse et al. 2018), giving one probability per patient.
4. **`sampler.py`**:
   - window mode: every epoch draws the **same number of windows per patient** (setting, default 64, as the crops in `run_experiment.py`), in batches with equal numbers of epilepsy and negative windows (decided 29 Nov: patients have up to M clean minutes, and none may dominate);
   - bag mode (attention pooling): each step draws patients balanced by label and up to K windows per patient (K a setting, default 32).
   - Patients have the same cap of clean minutes (some have fewer); the sampler never gives a patient more draws because it has more windows.
5. **`train.py`**: `fit(...)` and `predict_patients(...)` exactly as in `shared/INTERFACES.md`:
   - from scratch: Adam lr 1e-3, weight decay 1e-3, cosine schedule, dropout 0.5, class-weighted cross-entropy as a back-up, up to 40 epochs, early stopping on validation AUC (patience 8);
   - pretrained arm: load the encoder from `init_ckpt`, new head; train the head only for `head_epochs` at 1e-3, then the whole network at 1e-4 with the same early stopping;
   - full 32-bit, `cudnn.deterministic=True`, `benchmark=False`, seeds from `cfg`;
   - data read through PC3's memory-mapped `PatientSet` (float16 on disk, float32 per batch; `shared/INTERFACES.md`, *Loading*), never a full 32-bit copy in RAM;
   - calls `progress.save(...)` after every epoch and resumes from `progress.load()`. PC3 writes `progress.py`; until it exists, use a tiny local stand-in in the tests with the same two functions.
6. **Tests** on the fake package: every model's forward shape and parameter count; one epoch of `fit` for each model in both pooling modes; the pretrained arm loads a fake stage 1 checkpoint and changes only the head in the head-only epochs; two runs with the same seed on this GPU give identical predictions; resume after a simulated crash gives the same result as an uninterrupted run.
7. **Timing on fake data**: training windows per second and peak GPU memory for each model at batch 64 (window mode) and for attention pooling (bag mode). Then run 1, 2 and 3 EEGNet jobs side by side (separate processes): windows per second per job and in total, and whether results stay identical to a single run (decided 29 Nov: side-by-side runs are kept only if they don't slow each job down).
8. Commit and push in small commits; record hashes.

## Done when

- All tests pass on PC2's GPU.
- Every model in levels 1-2 trains and predicts through `fit` / `predict_patients`.

## Checkpoint must include

- Commit hashes and files added.
- Table: model, parameters, windows/s, peak memory, any setting you had to choose (e.g. Deep4 input length).
- Test results, including the determinism and resume tests.
- Questions for the director (anything the plan didn't specify).

Then write the checkpoint as in the root `CLAUDE.md` and stop.
