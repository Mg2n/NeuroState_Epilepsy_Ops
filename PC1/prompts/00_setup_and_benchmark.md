# PC1 / 00: setup, shared benchmark and fake data package

Phase: 0
Depends on: nothing
Writes code to: NeuroState_V2 `experiments/__init__.py`, `experiments/epilepsy/__init__.py`, `check_gpu.py`, `requirements_reference.txt`, `bench_gpu.py`, `fake_data.py`, `tests/test_fake_data.py` (all in `experiments/epilepsy/` except the first)

## Goal

Get PC1 ready, and make the two tools every other PC needs before it can start: one GPU benchmark that runs the same on all four PCs, and a fake data package in the exact format of `shared/INTERFACES.md`, so the other PCs can write and test code without real data.

## Steps

1. **Repos.**
   - This repo: make sure it's cloned at `G:\NeuroState\Claude_Workspace\ops\NeuroState_Epilepsy_Ops` and up to date.
   - NeuroState_V2: in `NS_CODE`, `git fetch`, check out branch `claude/zealous-hawking-8ht0u0`, `git pull`. Record the commit hash.
2. **Environment.** Use the reference venv (`venvs\eeg_report`). Save this as `experiments/epilepsy/check_gpu.py` in NeuroState_V2 and run it:
   ```python
   import platform, torch
   print(platform.python_version(), torch.__version__, torch.version.cuda,
         torch.cuda.is_available(), torch.cuda.get_device_name(0))
   ```
   Also record: driver version (`nvidia-smi`), CPU model and cores, RAM, free disk space on G: and on the 2 TB SSD.
   Write the exact package list (`pip freeze`) to `experiments/epilepsy/requirements_reference.txt` in NeuroState_V2. This is the environment the other three PCs copy.
3. **Environment variables.** Set `NS_WORKSPACE`, `NS_CODE`, `NS_DATA`, `NS_RESULTS`, `NS_CKPT` for the user (values in `PC1/CLAUDE.md`) and create the folders that don't exist yet. Ask the user before setting anything system-wide.
4. **Package layout:** make `experiments/epilepsy/` a Python package (`__init__.py` in `experiments/` and `experiments/epilepsy/`), so every PC can run `python -m experiments.epilepsy.<module>` from the repo root. Check that the existing scripts in `experiments/` still run the way their README says.
5. **`bench_gpu.py`** (synthetic data only, no files read):
   - EEGNet from `experiments/models.py` (`MicroStateNet(use_ms=False)`), input 19 x 512.
   - Training: 800 steps, batch 64 and batch 128, Adam, full 32-bit, `cudnn.deterministic=True`, `benchmark=False`. Report windows per second and peak GPU memory.
   - Inference: windows per second at batch 512.
   - CPU: time a 2-20 Hz and a 1-40 Hz FIR filter (MNE) on 19 channels x 10 minutes at 256 Hz, plus resampling to 128 Hz, repeated 20 times. Report seconds per recording-equivalent.
   - Prints one summary table and writes `bench_<hostname>.json` to the current folder. Arguments: `--device cuda|cpu`, `--quick` (100 steps) for a fast check.
   - The foundation model is not included here: PC2 adds its own timing in its prompt 02.
6. **`fake_data.py`**: writes a complete fake package in the `NS_DATA` format of `shared/INTERFACES.md`:
   - Random EEG-like signals (pink noise plus a 10 Hz rhythm) for a few patients per group: e.g. 12 `tuep_epi`, 12 `tuep_ctrl`, 6 `tueg_y`, 6 `tusz_y`, 10 `tuab_train`, 4 `tuab_eval`, 6 `tusz_seiz` with some seizure windows, 4 `nigeria`, 4 `guinea_bissau`.
   - Fake patient codes like `fake0001` (never real ones).
   - All split files, `labels.csv`, `meta.csv`, `windows19/`, `windows10/`, `seizure/`, `PACKAGE_INFO.json` and `MANIFEST.sha256`, with exactly the columns and shapes in `shared/INTERFACES.md`.
   - Usage: `python -m experiments.epilepsy.fake_data --out <folder> --seed 0`.
7. **Test.** `tests/test_fake_data.py` (pytest) checks that the fake package matches the interface: file names, columns, shapes, dtypes (float16 windows), channel order, the checksum list, and that no T1 test patient appears in its fold's training or validation lists.
8. **Run** `bench_gpu.py` (full, on cuda) and the tests. Commit the new files to NeuroState_V2 with clear messages, `git pull --rebase`, push. Record the commit hash.

## Done when

- `check_gpu.py` shows CUDA available on the RTX 5070.
- `bench_gpu.py` and `fake_data.py` are pushed to NeuroState_V2, and their tests pass.
- The benchmark numbers are in the checkpoint.

## Checkpoint must include

- The version-check output, driver, CPU, RAM, free disk space.
- The NeuroState_V2 commit hash that contains `bench_gpu.py` and `fake_data.py`. **PC2-PC4 will use this exact commit for their own benchmark.**
- The benchmark table (training windows/s at batch 64 and 128, inference windows/s, peak memory, CPU filter time).
- Test results.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
