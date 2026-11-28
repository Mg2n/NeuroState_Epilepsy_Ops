# Checkpoint: PC1 / 00_setup_and_benchmark.md

Status: DONE
Date and time: 2026-11-28 16:45 (local)
Machine: PC1 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC1 user, via Claude Code
NeuroState_V2 commit used: 8c6824e8966d75d5f18a2c8f8e6b64981b5fca8a (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: a4b5132

## What was done
- Cloned this repo to `G:\NeuroState\Claude_Workspace\ops\NeuroState_Epilepsy_Ops`. NeuroState_V2 in `NS_CODE`: fetched, on `claude/zealous-hawking-8ht0u0`, was at `a52ef21`, in sync with origin.
- Saved the five path variables (`NS_WORKSPACE`, `NS_CODE`, `NS_DATA`, `NS_RESULTS`, `NS_CKPT`) for the Windows user (not system-wide), with the user's OK; created `epilepsy\data`, `epilepsy\results`, `epilepsy\checkpoints`.
- Made `experiments/` and `experiments/epilepsy/` Python packages; `python -m experiments.epilepsy.<module>` works from the repo root.
- Wrote `check_gpu.py` (exactly as in the prompt), `requirements_reference.txt` (pip freeze of `venvs\eeg_report`), `bench_gpu.py`, `fake_data.py` and `tests/test_fake_data.py`.
- Ran the full benchmark on cuda (and `--quick` once), the tests, and a check of the older scripts.
- Pushed everything as one commit, `8c6824e`. **PC2-PC4: use this commit for your own benchmark.**

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `bench_gpu.py` | NeuroState_V2 `experiments/epilepsy/` | 9,219 B | 81f6e12ae0e7 |
| `fake_data.py` | NeuroState_V2 `experiments/epilepsy/` | 11,441 B | f86bb6a255a9 |
| `check_gpu.py` | NeuroState_V2 `experiments/epilepsy/` | 159 B | 3d2db2a6478b |
| `requirements_reference.txt` | NeuroState_V2 `experiments/epilepsy/` | 1,337 B, 51 packages | af1f2915774f |
| `tests/test_fake_data.py` | NeuroState_V2 `experiments/epilepsy/` | 7,700 B, 10 tests | b505e1398215 |
| `__init__.py` (2 files) | NeuroState_V2 `experiments/`, `experiments/epilepsy/` | 2 | - |
| `bench_DESKTOP-PF075MG.json` | `NS_RESULTS\bench\` (local, not in git) | 1,451 B | d5beaafcace4 |
| Fake package (test run, seed 0) | scratch folder on PC1 (not kept, not in git) | 143 files in manifest, 26 split files, ~137 MB | MANIFEST.sha256: eefc81ee864c |

(Checksums of the .py/.txt files are of the Windows working copy.)

## Numbers that matter

Version check (`python -m experiments.epilepsy.check_gpu`):
```
3.14.0 2.14.1+cu130 13.0 True NVIDIA GeForce RTX 5070
```
Driver 610.88 (`nvidia-smi`), 12,227 MiB. CPU Intel Core i5-14400F, 10 cores / 16 threads. RAM 31.8 GB.
Free disk: G: (1 TB HDD, TUH data) 160.4 GB of 932 GB; C: (2 TB WD SN770 NVMe) 745.5 GB of 1,861 GB; D: (512 GB SATA SSD) 434.8 GB of 477 GB.

Benchmark (`bench_gpu.py --device cuda`, full; from `bench_DESKTOP-PF075MG.json`, 2026-11-28 16:42):

| Test | Windows/s | Peak GPU MB | Seconds |
|---|---|---|---|
| Train EEGNet, batch 64, 800 steps | 22,982 | 148 | 2.23 |
| Train EEGNet, batch 128, 800 steps | 23,364 | 225 | 4.38 |
| Inference, batch 512, 200 steps | 134,190 | 388 | 0.76 |

CPU, mean of 20, one 19-channel 10-minute recording at 256 Hz: FIR 2-20 Hz 0.101 s, FIR 1-40 Hz 0.066 s, resample to 128 Hz 0.124 s, total **0.290 s per recording**.

Run-to-run spread: an earlier full run of the same code (before a one-line warning fix) gave 21,756 / 23,068 / 126,756 windows/s and 0.294 s CPU, so expect about ±5%. The 24 Nov measurement (about 27,000 windows/s) used 2-s windows; these are 4-s windows (19 x 512), twice the data per window.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC1/` text files staged; patient-code pattern search printed nothing; no per-patient table |
| Privacy check on the NeuroState_V2 commit | passed: 7 code/text files only; pattern search printed nothing; no data file types |
| Tests (`python -m pytest experiments/epilepsy/tests -q`) | 10 passed, 0 failed (18.7 s) |
| `check_gpu.py` shows CUDA on the RTX 5070 | yes |
| `python -m experiments.epilepsy.fake_data --out <new folder> --seed 0` | works: 143 files in MANIFEST.sha256 |
| Same seed gives the same package (all files except PACKAGE_INFO.json, which holds the date) | yes (test) |
| No T1 test patient in its fold's training or validation lists | yes (test, all 3 repeats x 5 folds) |
| Older scripts still import their modules when run directly (`import models, microstates` from `experiments/`) | yes |
| Older fake pipeline `make_fake.py` + `prep.py` | not run end to end: `make_fake.py` needs `eeglabio`, which is not in the reference venv (unrelated to this change; see deviations) |

## Code pushed to NeuroState_V2
- `8c6824e` epilepsy: package layout, version check, shared GPU benchmark, fake data package

## Handed over on the SSD
none

## Problems and deviations
- `pytest` was not in the reference venv. I installed it there (pytest 9.2.0, inside the workspace); it is now in `requirements_reference.txt`.
- The older `experiments/make_fake.py` fails in this venv because `eeglabio` is missing (the experiments README lists it). This has nothing to do with the new `__init__.py` files; the import check above shows the old scripts still find their modules. I did not install `eeglabio`, to keep the reference environment to what the epilepsy study uses.
- `experiments/models.py` prints a PyTorch warning about `padding="same"` with even kernels. Harmless. I silenced it with `PYTHONWARNINGS` for the benchmark run and didn't change `models.py`.
- The benchmark JSON stays local at `NS_RESULTS\bench\`, not in git; its numbers are above.
- TF32 is switched off in the benchmark (`allow_tf32 = False`) so "full 32-bit" really is full 32-bit on the RTX 5070.

## Questions for the director
1. **Choices the interface leaves open, made in `fake_data.py`.** Please confirm, or change them before PC1/01 writes the real `package.py`:
   - `labels.csv` has columns `pid, group, label` and lists the diagnosis patients only. Stage 1 seizure patients (`tusz_seiz`) appear in `meta.csv`, the `tusz_*` splits and `seizure/`.
   - Nigeria and Guinea-Bissau have `windows10/` only, no `windows19/`.
   - Windows are stored in **microvolts**, as `experiments/prep.py` does; float16 can't hold EEG in volts.
   - `seizure/<pid>.npz`: `y` is int8.
   - T1 folds use `StratifiedGroupKFold(5, shuffle=True, random_state=100*r)`; validation is a stratified 15% with `random_state=100*r+f`.
   - Split files with only a pid list have a single `pid` column; `run_*_extra` and `*_val` also carry `label`.
2. **Reference environment.** It has no `braindecode` (needed by PC2 for Deep4 and Shallow ConvNet) and no foundation-model packages. Should PC2 add them to the shared reference, or keep its own extra list?
3. **CUDA 13.0 build on the other PCs.** The PyTorch CUDA 13.0 build should support the RTX 3070 (Ampere) and RTX 2060 (Turing); PC3 and PC4 confirm in their prompt 00. The driver must be new enough for CUDA 13.0 (PC1 has 610.88).

## Next
PC1 / `01_data_code`. PC2, PC3 and PC4 can start their prompt 00 using NeuroState_V2 commit `8c6824e`.
