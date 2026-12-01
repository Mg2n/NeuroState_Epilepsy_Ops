# Checkpoint: PC3 / 00_setup.md

Status: DONE
Date and time: 2026-12-01 07:45 (local)
Machine: PC3 (NVIDIA GeForce RTX 3060 Ti, 8 GB). **Not the RTX 3070 named in `PC3/CLAUDE.md`.**
Who ran it: Mohammed, via Claude Code
NeuroState_V2 commit used: 8c6824e (branch claude/zealous-hawking-8ht0u0) for the benchmark, fake package and tests
Ops repo commit at start: 488f0ed

## What was done
- The user did steps 2-4 before this run: ops repo cloned to `E:\NeuroState_Workspace\ops\NeuroState_Epilepsy_Ops`, NeuroState_V2 cloned to `NS_CODE`, Python 3.14.0 at `E:\Python314`, venv at `E:\NeuroState_Workspace\venv` with `requirements_reference.txt`. I checked them all.
- The `pip freeze` of the venv is **identical** to `requirements_reference.txt` at `8c6824e` (all 51 pinned packages, incl. `torch==2.14.1+cu130`). `requirements_models.txt` and `requirements_foundation.txt` don't exist yet on the branch (head `15e4510`), so there was nothing extra to install.
- The clone was at the branch head `15e4510`. I checked out `8c6824e` for this prompt (as PC1 did), then put the clone back on the branch (head `15e4510`, in sync with origin, working tree clean).
- Set the five `NS_*` variables for the Windows user (not system-wide) and created `epilepsy\data`, `epilepsy\results`, `epilepsy\checkpoints`. C: (system SSD) has only 17.7 GB free, so the user asked for every cache on E:. I also set `PIP_CACHE_DIR`, `TORCH_HOME` and `HF_HOME` for the user, pointing to `E:\NeuroState_Workspace\cache\...`, and created `E:\NeuroState_Workspace\tmp` for temp files (set per command; the user-wide `TEMP` was not changed).
- Ran the version check, the full benchmark (twice, for spread), the fake package (seed 0) and the tests.

## Paths
| Variable | Value |
|---|---|
| `NS_WORKSPACE` | `E:\NeuroState_Workspace` (**hard disk, not SSD**: see Problems) |
| `NS_CODE` | `E:\NeuroState_Workspace\code\NeuroState_V2` |
| `NS_DATA` | `E:\NeuroState_Workspace\epilepsy\data` |
| `NS_RESULTS` | `E:\NeuroState_Workspace\epilepsy\results` |
| `NS_CKPT` | `E:\NeuroState_Workspace\epilepsy\checkpoints` |
| `NS_TRANSFER` | not set yet (`NeuroState_Transfer` not shared with this account); planned `E:\NeuroState_Workspace\transfer` |
| This repo | `E:\NeuroState_Workspace\ops\NeuroState_Epilepsy_Ops` |
| Python | `E:\NeuroState_Workspace\venv` (base `E:\Python314`) |
| Caches (extra) | `PIP_CACHE_DIR`, `TORCH_HOME`, `HF_HOME` under `E:\NeuroState_Workspace\cache\` |

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `bench_DESKTOP-ESHHK16_run1.json` | `NS_RESULTS\bench\` (local, not in git) | 1,462 B | 430d94a1dd97 |
| `bench_DESKTOP-ESHHK16_run2.json` | `NS_RESULTS\bench\` (local, not in git) | 1,464 B | 63190c7cb78d |
| Fake package (seed 0) | `NS_WORKSPACE\epilepsy\fake_data` (local, not in git) | 143 files in manifest (144 on disk), 136.6 MB, built in 8.3 s | MANIFEST.sha256: 3c85dfcacf0d |

The MANIFEST hash differs from PC1's (`eefc81ee864c`) as expected: the manifest lists `PACKAGE_INFO.json`, which holds the build date. Without that line, the manifest hashes to `46e670447f27`. The same-seed test (everything except `PACKAGE_INFO.json` identical) passed.

## Numbers that matter

Version check (`python experiments/epilepsy/check_gpu.py`):
```
3.14.0 2.14.1+cu130 13.0 True NVIDIA GeForce RTX 3060 Ti
```
`nvidia-smi`: NVIDIA GeForce RTX 3060 Ti, driver **616.56**, **8192 MiB** total memory, power limit 220 W.
CPU Intel Core i7-9700K @ 3.60 GHz, 8 cores / 8 threads. RAM 15.9 GB. Windows 10 Pro 10.0.19045 (build 19045). Host `DESKTOP-ESHHK16`.
Disks: disk 0 Seagate ST2000DM008 (2 TB **HDD**, SATA) holds E: (830.4 GB free of 886.4 GB) and D: (10.3 GB free of 976.6 GB); disk 1 Kingston SA400S37240G (240 GB SATA SSD) holds C: (17.7 GB free of 223.0 GB).

Benchmark (`python -m experiments.epilepsy.bench_gpu --device cuda`, full; from the two JSON files above, 2026-12-01 07:37 and 07:38):

| Test | Run 1 windows/s | Run 2 windows/s | Peak GPU MB | PC1 windows/s | Ratio to PC1 (run 1 / run 2) |
|---|---|---|---|---|---|
| Train EEGNet, batch 64, 800 steps | 14,749 | 14,230 | 101 | 22,982 | 0.64 / 0.62 |
| Train EEGNet, batch 128, 800 steps | 15,170 | 15,471 | 177 | 23,364 | **0.65 / 0.66** |
| Inference, batch 512, 200 steps | 71,845 | 75,572 | 340 | 134,190 | 0.54 / 0.56 |

**Speed ratio to PC1 (training, batch 128): 0.65** (mean of the two runs, 15,321 / 23,364 = 0.656). The ~0.6 estimate in `shared/PLAN.md` holds.

CPU, mean of 20, one 19-channel 10-minute recording at 256 Hz: run 1 FIR 2-20 Hz 0.475 s, FIR 1-40 Hz 0.086 s, resample 0.142 s, total 0.704 s; run 2 0.158 / 0.093 / 0.157 s, total **0.408 s** (PC1: 0.290 s). The 2-20 Hz time in run 1 looks like a first-run warm-up; run 2 is the better figure (about 1.4x PC1's time).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC3/` text files staged; patient-code pattern search printed nothing; no per-patient table |
| Tests (`python -m pytest experiments/epilepsy/tests -q`, at `8c6824e`) | 10 passed, 0 failed (11.9 s) |
| `check_gpu.py` shows CUDA on the GPU | yes: RTX 3060 Ti, CUDA 13.0 build works on Ampere with driver 616.56 |
| Python / PyTorch / CUDA same as PC1 | yes: 3.14.0 / 2.14.1+cu130 / 13.0 |
| `pip freeze` vs `requirements_reference.txt` | identical, 51 packages |
| Fake package, seed 0 | works: 143 files in MANIFEST.sha256 |
| Sleep while plugged in | Never (`powercfg`: AC standby 0); set by the user |
| 7-Zip | installed (`C:\Program Files\7-Zip\7z.exe`) |
| Google Drive for desktop | installed (user); `NeuroState_Transfer` **not shared yet** with this account |
| Anything new written to C: during this run | no (C: free 17.72 GB before and after) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **GPU is an RTX 3060 Ti (8 GB), not an RTX 3070.** Same 8 GB of memory. Measured speed 0.65 of PC1. `PC3/CLAUDE.md` and `shared/PLAN.md` say RTX 3070.
- **The workspace is on a hard disk, not an SSD.** E: is on a Seagate ST2000DM008 2 TB HDD. The only SSD is the 240 GB system drive C:, with 17.7 GB free, too small for the ~43 GB package. The prompt asks for an SSD. The 29 Nov decision has the package memory-mapped on an SSD on every PC so parallel jobs can read random windows quickly. On this HDD, data loading may limit GPU training. The phase 1 timing test on real data will show how much.
- **RAM is 15.9 GB** (PC1: 31.8 GB), like PC4. Memory-mapped loading matters here too.
- Driver 616.56 (PC1: 610.88, newer is fine). Windows 10 Pro 19045 (PC1: Windows 11). CPU i7-9700K, 8 cores, no hyper-threading (PC1: i5-14400F, 16 threads).
- The user's install of the venv left about **1.5 GB of pip cache on C:** (`%LOCALAPPDATA%\pip\cache`). I didn't delete it, since it's outside the workspace. It is the user's choice (`pip cache purge`). New pip, PyTorch and Hugging Face caches now go to E:.
- The benchmark writes its JSON to the current folder (the repo root), not to `NS_RESULTS\bench`. I moved both files there; nothing was left in the NeuroState_V2 working tree.
- Steps 2-4 were done by the user, not by Claude Code. I checked them all, as listed above.

## Questions for the director
1. **No SSD on PC3.** Options: (a) the PC3 user adds an SSD of at least 120 GB (e.g. 500 GB+ NVMe or SATA) for the package; (b) keep the package on the HDD and decide after the phase 1 timing test whether loading limits speed (with 15.9 GB RAM the OS can't cache the whole 43 GB package); (c) fewer side-by-side jobs on PC3. I'd suggest (b), with (a) if the timing test shows slow loading.
2. Please change "RTX 3070" to "RTX 3060 Ti" in `PC3/CLAUDE.md` and `shared/PLAN.md`, and PC3's speed to 0.65 (measured).

## Next
PC3 / `01_scoring_and_runner`. Before the package arrives, the `NeuroState_Transfer` folder must be shared with this account and synced to `E:\NeuroState_Workspace\transfer`.
