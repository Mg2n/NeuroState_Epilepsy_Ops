# Checkpoint: PC4 / 00_setup.md

Status: DONE
Date and time: 2026-11-29 19:40 (local)
Machine: PC4 (NVIDIA GeForce RTX 2060, 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: 8c6824e8966d75d5f18a2c8f8e6b64981b5fca8a (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: 3562f69

## What was done
- Workspace `D:\NeuroState_Workspace` created (the user's choice). This repo cloned to `%NS_WORKSPACE%\ops\NeuroState_Epilepsy_Ops`.
- NeuroState_V2 cloned to `NS_CODE`, checked out at `8c6824e` (detached; branch tip is now `0c6fba7`). Working tree clean.
- Python 3.14.0 taken from the official Python Software Foundation NuGet package (`python.3.14.0.nupkg`, Authenticode signature valid, PSF), unpacked inside the workspace (`tools\python314_pkg`). Nothing installed system-wide. The venv `%NS_WORKSPACE%\venv` was built from it, and `requirements_reference.txt` was installed from the PyTorch cu130 index.
- The five `NS_*` variables saved for the Windows user (not system-wide), with the user's OK. Data, results and checkpoint folders created.
- Ran `check_gpu.py`, the full benchmark on cuda, the fake package (seed 0) and the tests.
- `requirements_models.txt` and `requirements_foundation.txt` don't exist yet (not at `8c6824e`, not at the branch tip `0c6fba7`), so nothing extra was installed.

## Paths
| Variable | Value |
|---|---|
| `NS_WORKSPACE` | `D:\NeuroState_Workspace` |
| `NS_CODE` | `D:\NeuroState_Workspace\code\NeuroState_V2` |
| `NS_DATA` | `D:\NeuroState_Workspace\epilepsy\data` |
| `NS_RESULTS` | `D:\NeuroState_Workspace\epilepsy\results` |
| `NS_CKPT` | `D:\NeuroState_Workspace\epilepsy\checkpoints` |
| `NS_TRANSFER` | not set yet (planned: `D:\NeuroState_Workspace\transfer`) |
| This repo | `D:\NeuroState_Workspace\ops\NeuroState_Epilepsy_Ops` |
| Python | `D:\NeuroState_Workspace\venv` (base interpreter `D:\NeuroState_Workspace\tools\python314_pkg\tools\python.exe`) |

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Python 3.14.0 NuGet package | `%NS_WORKSPACE%\tools\download\python.3.14.0.nupkg` | 14,839,285 B | 620fb3527428 |
| venv (`pip freeze`) | `%NS_WORKSPACE%\tools\pip_freeze_pc4.txt` (local) | 51 packages, identical to `requirements_reference.txt` | - |
| `bench_DESKTOP-J4T8PG4.json` | `NS_RESULTS\bench\` (local, not in git) | 1,462 B | 40225e22be85 |
| Fake package (seed 0) | `%NS_WORKSPACE%\epilepsy\fake_data` (local, not in git) | 143 files in manifest, 26 split files, 136.6 MB | MANIFEST.sha256: bc1b9d567430; without the `PACKAGE_INFO.json` line (142 lines, LF-joined): 46e670447f27 |

## Numbers that matter

Version check (`python experiments/epilepsy/check_gpu.py`, the same output via `-m experiments.epilepsy.check_gpu`):
```
3.14.0 2.14.1+cu130 13.0 True NVIDIA GeForce RTX 2060
```
- **GPU memory: 6,144 MiB (6 GB version)** (`nvidia-smi`). Compute capability 7.5 (Turing); `sm_75` is in the build's arch list, and a test matmul on cuda worked. cuDNN 92400.
- Driver **610.88** (the same as PC1). nvidia-smi reports CUDA UMD 13.3.
- CPU Intel Core i7-10700 @ 2.90 GHz, 8 cores / 16 threads. RAM 15.8 GB.
- Windows 10 Pro 22H2, build 19045.
- Disks: C: TEAM TM8FP6512G NVMe SSD, 7.4 GB free of 475.9 GB. **D: Seagate ST1000DM010 SATA hard disk (HDD)**, 21.6 GB free of 931.5 GB after setup (27.7 GB before). The workspace uses 5.9 GB, about 3 GB of it pip cache.

Benchmark (`bench_gpu.py --device cuda`, full; from `bench_DESKTOP-J4T8PG4.json`, 2026-11-29 19:33):

| Test | PC4 windows/s | PC1 windows/s | Ratio PC4/PC1 | Peak GPU MB | Seconds |
|---|---|---|---|---|---|
| Train EEGNet, batch 64, 800 steps | 11,844 | 22,982 | 0.52 | 101 | 4.32 |
| **Train EEGNet, batch 128, 800 steps** | **12,378** | **23,364** | **0.53** | 177 | 8.27 |
| Inference, batch 512, 200 steps | 48,142 | 134,190 | 0.36 | 340 | 2.13 |

**Speed ratio to PC1 (training, batch 128): 0.53**, well above the 0.3 estimate in `shared/PLAN.md`.

CPU, mean of 20, one 19-channel 10-minute recording at 256 Hz: FIR 2-20 Hz 0.302 s, FIR 1-40 Hz 0.076 s, resample 0.126 s, total **0.504 s per recording**. PC1's total is 0.290 s, so PC4 takes 1.74x as long. Most of the gap is in the 2-20 Hz filter (0.302 vs 0.101 s).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC4/` text files staged; the patient-code pattern search printed nothing; no per-patient table |
| Tests (`python -m pytest experiments/epilepsy/tests -q`) | 10 passed, 0 failed (10.3 s) |
| `check_gpu.py` shows CUDA on the RTX 2060 | yes |
| The reference PyTorch build runs on Turing | yes (sm_75 in the arch list; benchmark ran on cuda) |
| `pip freeze` of the venv vs `requirements_reference.txt` | identical, all 51 pinned packages |
| `python -m experiments.epilepsy.fake_data --out ... --seed 0` | works: 143 files in MANIFEST.sha256 |
| NeuroState_V2 working tree after all runs | clean (`git status` empty) |
| Sleep while plugged in | already Never (`powercfg`, AC standby index 0) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
none. Transfer tools: **7-Zip installed: no** (not in the default location). **Google Drive for desktop: not found. `NeuroState_Transfer` shared with this user's account: not yet** (the user says). `NS_TRANSFER` is not set. All of these are needed before the data package arrives, not now.

## Problems and deviations
- **The workspace is not on an SSD and has less than 120 GB free.** D: is a 1 TB hard disk with 21.6 GB free now. The only SSD, C:, has 7.4 GB free. The user chose `D:\NeuroState_Workspace` knowing this. The data package (likely 40-60 GB) will **not fit** until space is freed, and memory-mapped loading from an HDD may be slow for the parallel GPU jobs (DECISIONS 29 Nov, point 6).
- Git is not on PATH on this PC. I used the git bundled with GitHub Desktop (by full path), so nothing was installed.
- Python 3.14.0 comes from the official PSF NuGet package unpacked in the workspace, not from the python.org installer. The interpreter build is the same: `3.14.0 (tags/v3.14.0:ebf955d, Oct 7 2025) [MSC v.1944 64 bit]`.
- pip in the venv was upgraded to 26.3. pip isn't in the reference list, so this doesn't change the 51 pinned packages.
- `TEMP`/`TMP` and the pip cache pointed into `%NS_WORKSPACE%\tools` during installs and runs, to keep writes inside the workspace. The pip cache (about 3 GB) can be deleted to save space.
- I set `PYTHONWARNINGS=ignore::UserWarning` for the benchmark, as PC1 did (the `padding="same"` warning).
- Differences from PC1: Windows 10 Pro 22H2 (PC1: Windows 11); RAM 15.8 GB (PC1: 31.8 GB); GPU 6 GB (PC1: 12 GB). Python, PyTorch, CUDA build, driver and every package are the same.
- The fake-package `MANIFEST.sha256` hash differs from PC1's (`eefc81ee864c`) because the manifest includes `PACKAGE_INFO.json`, which holds the build date. The manifest hash without that line is given above for cross-PC comparison.

## Questions for the director
1. **Disk space and HDD on PC4.** D: has 21.6 GB free and is a hard disk. C: (NVMe SSD) has 7.4 GB free. Before the package arrives, PC4 needs about 60-80 GB more space (package plus archive parts in `NS_TRANSFER`), ideally on an SSD. Options: the PC4 user frees space on C: or D:, or adds an SSD. Or PC4 receives only what its role needs (e.g. Level 0 could use `windows19/` plus splits; the merge needs only predictions). Please decide.
2. **6 GB GPU with 15.8 GB RAM.** This limits the stage 1 seeds 1-4 of the small deep models and any side-by-side jobs on PC4. The per-job peaks in the benchmark are small (177 MB at batch 128), so EEGNet-size models should fit. A side-by-side timing test on real data is still needed.
3. The measured speed ratio is 0.53, not 0.3. Should PC4's share of GPU work (stage 1 seeds 1-4) or any confirmation units be revisited?

## Next
PC4 / `01_level0_and_checks` (check its dependencies first). Before the data package arrives, the PC4 user needs to install 7-Zip and Google Drive for desktop, accept the shared folder, sync it to `D:\NeuroState_Workspace\transfer`, and free disk space.
