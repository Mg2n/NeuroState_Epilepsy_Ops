# PC4 / 00: setup and benchmark

Phase: 0
Depends on: `PC1/checkpoints/00_setup_and_benchmark.md` (for the reference environment and the benchmark commit)
Writes code to: nothing

## Goal

Make PC4 (RTX 2060) run the same code in the same environment as PC1, and measure its speed with the shared benchmark.

## Steps

1. **Ask the user** where the workspace should be (a folder on an SSD with at least 120 GB free (the data package with both bands is likely 40-60 GB), e.g. `D:\NeuroState_Workspace`). Create it. This is `NS_WORKSPACE`: from now on you write only inside it.
2. **This repo:** if this session isn't already running inside a clone at `%NS_WORKSPACE%\ops\NeuroState_Epilepsy_Ops`, tell the user and ask them to move or re-clone it there.
3. **NeuroState_V2:** clone `Mohammed-T-AlQarni/NeuroState_V2` into `%NS_WORKSPACE%\code\NeuroState_V2`, check out branch `claude/zealous-hawking-8ht0u0` at commit `8c6824e` (named in PC1's checkpoint 00; it has `bench_gpu.py` and `fake_data.py`).
4. **Environment:** create `%NS_WORKSPACE%\venv` with the same Python version as PC1 and install `experiments/epilepsy/requirements_reference.txt`. PyTorch must be the CUDA build from the PyTorch site matching PC1's (`torch.version.cuda` as in PC1's checkpoint), not the default CPU build. PC1 uses Python 3.14.0 with PyTorch 2.14.1+cu130 (CUDA 13.0) and driver 610.88: the driver must be new enough for CUDA 13.0. Update it if PyTorch reports it is too old (ask the user first). If `experiments/epilepsy/requirements_models.txt` or `requirements_foundation.txt` exist by the time you run this, install them too. `eeglabio` is not needed.
5. **Environment variables:** set `NS_WORKSPACE`, `NS_CODE`, `NS_DATA`, `NS_RESULTS`, `NS_CKPT` (values in `PC4/CLAUDE.md`) for the user and create the folders. Ask before setting anything system-wide.
6. **Version check:** run `python experiments/epilepsy/check_gpu.py`. Record its output, the driver version, CPU model and cores, RAM, free disk space, Windows version.
   - **Report the GPU memory exactly** (`nvidia-smi`): 6 GB or 12 GB changes what PC4 can run.
   - Confirm that the reference PyTorch build runs on the 2060 (Turing). If it doesn't, stop and report: don't install a different version without the director.
7. **Benchmark:** run `python -m experiments.epilepsy.bench_gpu --device cuda` (full, not `--quick`). Compare with PC1's numbers: speed ratio = PC4 training windows/s at batch 128 divided by PC1's.
8. **Fake package:** run `python -m experiments.epilepsy.fake_data --out %NS_WORKSPACE%\epilepsy\fake_data --seed 0` and `pytest experiments/epilepsy/tests -q`. All tests must pass.
9. **Transfer tools** (`shared/TRANSFER.md`): ask the user whether 7-Zip and Google Drive for desktop are installed and whether the `NeuroState_Transfer` folder has been shared with their Google account. If it has, set `NS_TRANSFER` to `%NS_WORKSPACE%\transfer` and ask the user to sync only that folder there. If not yet, note it in the checkpoint: it is needed before the data package arrives, not now. Don't install system software yourself.
10. **Power settings:** ask the user to set sleep to Never while plugged in. Note whether they did.

## Done when

- CUDA is available on the GPU with the same Python, PyTorch and CUDA versions as PC1.
- The benchmark ran and the speed ratio to PC1 is known.
- The tests pass on the fake package.

## Checkpoint must include

- The workspace path and all `NS_*` values.
- Version-check output, driver, CPU, RAM, disk, Windows version (and GPU memory).
- Benchmark table and the speed ratio to PC1.
- Any difference from PC1's environment, however small.
- Transfer tools: 7-Zip installed yes / no; Drive folder shared and synced yes / not yet.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
