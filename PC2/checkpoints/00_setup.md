# Checkpoint: PC2 / 00_setup.md

Status: PARTIAL
Date and time: 2026-11-30 00:58 (local)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: 8c6824e (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: 9f68420

PARTIAL only because Python is **3.14.3**, not PC1's 3.14.0 (see *Problems*). Everything else in *Done when* is met: CUDA works with the same PyTorch 2.14.1+cu130 / CUDA 13.0 / driver as PC1, the benchmark ran, all tests pass.

## What was done
- Workspace `C:\NeuroState_Workspace` (user's choice; this PC has no D: drive, C: is a 2 TB NVMe SSD). Installed Git for Windows 2.56.1 with winget (user's OK) because git was missing.
- Cloned this repo to `C:\NeuroState_Workspace\ops\NeuroState_Epilepsy_Ops`.
- Cloned NeuroState_V2 to `NS_CODE`; local branch `claude/zealous-hawking-8ht0u0` set at `8c6824e` (origin's tip is now `0c6fba7`; not used here).
- Built `C:\NeuroState_Workspace\venv` with Python 3.14.3 and installed `requirements_reference.txt`: all 51 packages identical to the file (`pip freeze` compared line by line, 0 differences). `requirements_models.txt` and `requirements_foundation.txt` do not exist at `8c6824e`, so nothing extra was installed.
- Saved `NS_WORKSPACE`, `NS_CODE`, `NS_DATA`, `NS_RESULTS`, `NS_CKPT` as **user** environment variables (user's OK, not system-wide); created the folders.
- Ran `check_gpu.py`, the full benchmark, the fake package (seed 0) and the tests.

Paths:

| Variable | Value |
|---|---|
| `NS_WORKSPACE` | `C:\NeuroState_Workspace` |
| `NS_CODE` | `C:\NeuroState_Workspace\code\NeuroState_V2` |
| `NS_DATA` | `C:\NeuroState_Workspace\epilepsy\data` |
| `NS_RESULTS` | `C:\NeuroState_Workspace\epilepsy\results` |
| `NS_CKPT` | `C:\NeuroState_Workspace\epilepsy\checkpoints` |
| `NS_TRANSFER` | not set yet (planned `C:\NeuroState_Workspace\transfer`) |
| Python venv | `C:\NeuroState_Workspace\venv` |

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `bench_Home.json` | `NS_RESULTS\bench\` (local, not in git) | 1 file | c12feb2f55d3 |
| Fake package (seed 0) | `NS_WORKSPACE\epilepsy\fake_data` (local, not in git) | 143 files in manifest, 136.6 MB | MANIFEST.sha256: ac1b40bbd4f5 |

The fake manifest hash differs from PC1's (`eefc81ee864c`) as expected: `PACKAGE_INFO.json` holds the date, so its line in the manifest differs. The same-seed test (all files except `PACKAGE_INFO.json`) passes.

## Numbers that matter

Version check (`python experiments/epilepsy/check_gpu.py`):
```
3.14.3 2.14.1+cu130 13.0 True NVIDIA GeForce RTX 5070
```
Driver 610.88, 12,227 MiB (`nvidia-smi`). CPU AMD Ryzen 7 7700, 8 cores / 16 threads. RAM 31.1 GB. Disk: C: (Netac 2 TB NVMe SSD, only drive) 236 GB free of 1,862 GB after setup. Windows 11 Pro 10.0.26300.

Benchmark (`python -m experiments.epilepsy.bench_gpu --device cuda`, full; from `bench_Home.json`, 2026-11-30 00:56):

| Test | Windows/s | Peak GPU MB | Seconds | PC1 windows/s |
|---|---|---|---|---|
| Train EEGNet, batch 64, 800 steps | 24,176 | 148 | 2.12 | 22,982 |
| Train EEGNet, batch 128, 800 steps | 24,196 | 225 | 4.23 | 23,364 |
| Inference, batch 512 | 143,346 | 388 | 0.71 | 134,190 |

CPU per 10-min 19-channel recording (mean of 20): 2-20 Hz 0.131 s, 1-40 Hz 0.043 s, resample 0.075 s, total **0.249 s** (PC1 0.290 s).

**Speed ratio to PC1 (training, batch 128): 24,196 / 23,364 = 1.04**, within PC1's ±5% run-to-run spread, so effectively 1.0.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC2/` text files staged; patient-code pattern search printed nothing; no per-patient table |
| Tests (`python -m pytest experiments/epilepsy/tests -q`) | 10 passed, 0 failed (6.1 s) |
| CUDA available on the RTX 5070 | yes |
| Installed packages vs `requirements_reference.txt` | 51 / 51 identical |
| `fake_data --out ... --seed 0` | works: 143 files in MANIFEST.sha256 |
| NeuroState_V2 working tree clean after the run | yes (benchmark JSON moved to `NS_RESULTS\bench`) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
none. Transfer tools: **7-Zip installed: no. Google Drive for desktop: no. `NeuroState_Transfer` shared with this user's account: not yet.** Needed before the data package arrives, not now. The PC2 user installs them.

## Problems and deviations
- **Python 3.14.3 instead of 3.14.0.** The PC already had Python 3.14.3. Getting 3.14.0 exactly (a portable copy inside the workspace) was not done in this run. All 51 packages, PyTorch, CUDA and the driver match PC1 exactly, and the tests and benchmark pass.
- No D: drive on this PC: the workspace is on C: (NVMe SSD, 236 GB free), with the user's OK.
- Git was missing; Git for Windows 2.56.1 installed system-wide with winget, with the user's OK.
- Sleep on AC power is 15 minutes; the user will set it to Never themselves (not yet confirmed done).
- `PYTHONWARNINGS=ignore` set for the benchmark and test runs only (as PC1 did, for the `padding="same"` warning).

## Questions for the director
1. Is Python 3.14.3 acceptable for PC2 (same packages, PyTorch, CUDA, driver as PC1; benchmark and tests match), or must PC2 use 3.14.0 exactly? If 3.14.0 is required, PC2 can add a portable 3.14.0 inside the workspace and rebuild the venv.

## Next
Waiting for the director's answer on the Python version. Then `01_model_code` (it needs this checkpoint to be DONE). Before the package arrives: 7-Zip, Google Drive for desktop, the shared folder synced to `C:\NeuroState_Workspace\transfer`.
