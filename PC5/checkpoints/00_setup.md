# Checkpoint: PC5 / 00_setup.md

Status: DONE
Date and time: 2026-12-02 22:55 (local)
Machine: PC5 (NVIDIA GeForce RTX 4070 SUPER, 12 GB)
Who ran it: PC5 user, via Claude Code
NeuroState_V2 commit used: 8c6824e (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: 9b150aa

Every item in *Done when* is met: CUDA works on the RTX 4070 SUPER with PyTorch 2.14.1+cu130 / CUDA 13.0 / driver 610.88, the same as PC1; Python is **3.14.6** (accepted under the 30 Nov decision: any 3.14.x if every pinned package matches, and all 51 match); the benchmark ran (speed ratio **1.11**); 10 / 10 tests pass on the fake package.

## What was done
- Workspace `E:\NeuroState_Workspace` (user's choice): a Kingston NV2 1 TB NVMe SSD, 928.5 GB free before setup.
- Cloned this repo to `E:\NeuroState_Workspace\ops\NeuroState_Epilepsy_Ops` (fresh clone at `9b150aa`).
- Cloned NeuroState_V2 to `NS_CODE`. Local branch `claude/zealous-hawking-8ht0u0` set at `8c6824e`. The origin tip is now `15e4510`, which was not used here.
- Built `E:\NeuroState_Workspace\venv` from the PC's Python 3.14.6 and installed `requirements_reference.txt`. `pip freeze` was compared with the file line by line: 51 / 51 identical, 0 differences. `requirements_models.txt` and `requirements_foundation.txt` don't exist yet (not at `8c6824e`, not at the origin tip), so nothing extra was installed.
- Saved `NS_WORKSPACE`, `NS_CODE`, `NS_DATA`, `NS_RESULTS`, `NS_CKPT` as **user** environment variables (user's OK, not system-wide) and created the folders.
- Ran `check_gpu.py`, the full benchmark (twice, to see the spread), the fake package (seed 0) and the tests.
- Checked the transfer tools and cloud-sync apps (rule 5b): details under *Transferred*.

Paths:

| Variable | Value |
|---|---|
| `NS_WORKSPACE` | `E:\NeuroState_Workspace` |
| `NS_CODE` | `E:\NeuroState_Workspace\code\NeuroState_V2` |
| `NS_DATA` | `E:\NeuroState_Workspace\epilepsy\data` |
| `NS_RESULTS` | `E:\NeuroState_Workspace\epilepsy\results` |
| `NS_CKPT` | `E:\NeuroState_Workspace\epilepsy\checkpoints` |
| `NS_TRANSFER` | not set yet (the Drive folder is shared but not synced; see *Transferred*) |
| This repo | `E:\NeuroState_Workspace\ops\NeuroState_Epilepsy_Ops` |
| Python venv | `E:\NeuroState_Workspace\venv` |

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `bench_BoMaNa3.json` (official run) | `NS_RESULTS\bench\` (local, not in git) | 1,459 B | 1ab860070135 |
| `bench_BoMaNa3.json` (repeat, spread only) | `NS_RESULTS\bench\repeat2\` (local, not in git) | 1,460 B | 560a396ab2ca |
| Fake package (seed 0) | `NS_WORKSPACE\epilepsy\fake_data` (local, not in git) | 143 files in manifest, 26 split files, 136.6 MB | MANIFEST.sha256: 92fbd74de8e5 |
| `ns_env.ps1` (process-only env: `NS_*` paths, pip / temp / CUDA / matplotlib caches inside the workspace) | `NS_WORKSPACE\` (local) | 1 file | - |

The fake manifest hash differs from PC1's (`eefc81ee864c`) and PC2's (`ac1b40bbd4f5`) as expected: `PACKAGE_INFO.json` holds the date. The same-seed test (all files except `PACKAGE_INFO.json`) passes.

## Numbers that matter

Version check (`python experiments/epilepsy/check_gpu.py`):
```
3.14.6 2.14.1+cu130 13.0 True NVIDIA GeForce RTX 4070 SUPER
```
GPU (`nvidia-smi`): **NVIDIA GeForce RTX 4070 SUPER, 12,282 MiB** (12,281 MiB as seen by PyTorch), driver **610.88**, compute capability 8.9, bf16 supported (`torch.cuda.is_bf16_supported()` True), cuDNN 9.24 (92400).
CPU AMD Ryzen 9 7900X3D, 12 cores / 24 threads. RAM 95.1 GB. Windows 11 Pro 10.0.26300 (build 26300).
Disks (all NVMe SSDs): C: Kingston NV2 2 TB, 192.6 GB free; **E: (workspace) Kingston NV2 1 TB, 922.6 GB free of 931.5 GB after setup** (venv 3.41 GB, pip cache 1.98 GB); F: Kingston NV2 1 TB, 931.3 GB free.

Benchmark (`python -m experiments.epilepsy.bench_gpu --device cuda`, full; from `NS_RESULTS\bench\bench_BoMaNa3.json`, 2026-12-02 22:53):

| Test | Windows/s | Peak GPU MB | Seconds | PC1 windows/s | Ratio |
|---|---|---|---|---|---|
| Train EEGNet, batch 64, 800 steps | 27,090 | 101 | 1.89 | 22,982 | 1.18 |
| Train EEGNet, batch 128, 800 steps | 25,928 | 177 | 3.95 | 23,364 | **1.11** |
| Inference, batch 512 | 145,705 | 340 | 0.70 | 134,190 | 1.09 |

CPU per 10-min 19-channel recording (mean of 20): 2-20 Hz 0.248 s, 1-40 Hz 0.055 s, resample 0.100 s, total **0.403 s** (PC1 0.290 s).

**Speed ratio to PC1 (training, batch 128): 25,928 / 23,364 = 1.11.**

Repeat run one minute later (`NS_RESULTS\bench\repeat2\bench_BoMaNa3.json`, 22:54; recorded for the spread only, not a replacement): 28,277 / 26,551 / 145,308 windows/s (batch 128 ratio 1.14); CPU 2-20 Hz 0.105 s, 1-40 Hz 0.058 s, resample 0.101 s, total 0.264 s. The training spread between the two runs is 2.4%, inside PC1's ±5%. The CPU 2-20 Hz filter time of the first run (0.248 s) looks like a one-off: the repeat gave 0.105 s, close to PC1's 0.101 s.

Before the benchmark the GPU was not fully idle: 12% use and 1,292 MiB taken by other programs (`nvidia-smi`).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC5/` text files staged; patient-code pattern search printed nothing; no per-patient table |
| Tests (`python -m pytest experiments/epilepsy/tests -q -p no:cacheprovider`) | 10 passed, 0 failed (7.26 s) |
| CUDA available on the RTX 4070 SUPER | yes |
| GPU model and memory | RTX 4070 SUPER, 12,282 MiB (as expected) |
| Installed packages vs `requirements_reference.txt` | 51 / 51 identical (pip 26.1.2 itself is not pinned) |
| `fake_data --out ... --seed 0` | works: 143 files in MANIFEST.sha256 (6.1 s) |
| NeuroState_V2 working tree clean after the run | yes (`git status --short` empty; benchmark JSON written to `NS_RESULTS\bench`) |
| Sleep while plugged in | already **Never** (`powercfg`: AC standby index 0); nothing changed |
| Cloud backup of the workspace (rule 5b) | none: Google Drive for desktop has no backup folders (user checked in its settings); OneDrive is running but syncs only its own folder on C: (no known-folder backup), nothing on E: |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
none. Transfer tools:
- **7-Zip installed: yes**, 24.08 (x64), a copy in the user's Downloads folder (`...\Downloads\7-Zip\7z.exe`), not in Program Files and not on PATH. Printed 7-Zip commands on PC5 must use the full path.
- **Google Drive for desktop: yes**, 134.0.1.0, installed by the user during this run, streaming mode on drive `G:`, with **no backup folders** (rule 5b).
- **`NeuroState_Transfer` shared with this user's account: yes** (in *Shared with me*). **Synced: not yet**: it isn't under `G:\My Drive` yet, so `NS_TRANSFER` is not set. It is needed before the data package arrives, not now.

## Problems and deviations
- **Python 3.14.6 instead of PC1's 3.14.0.** This is the Python already installed on the PC, accepted by the 30 Nov decision; all 51 pinned packages, PyTorch, CUDA and the driver match PC1 exactly.
- Step 2: the Claude Code session was not started inside the repo clone; Claude Code made the clone at the required path itself and worked there with absolute paths. Future runs should start in `E:\NeuroState_Workspace\ops\NeuroState_Epilepsy_Ops\PC5`.
- To keep every write inside the workspace, the runs used `ns_env.ps1`, which sets (for the process only) `TEMP`/`TMP`, `PIP_CACHE_DIR`, `CUDA_CACHE_PATH`, `MPLCONFIGDIR`, `XDG_CACHE_HOME`, `TORCH_HOME` and `MNE_DATA` to folders under `NS_WORKSPACE`. pytest ran with `-p no:cacheprovider` so no cache folder was left in the code tree.
- `PYTHONWARNINGS=ignore` was set for the benchmark, fake-package and test runs only, as on PC1 and PC2.
- The benchmark ran twice; the first run is the reported one, and the second only shows the spread (2.4%).
- Peak GPU memory in the benchmark is lower than on PC1 (101 / 177 / 340 MB vs 148 / 225 / 388 MB), probably because the Ada GPU (compute 8.9) picks different kernels than PC1's RTX 5070. Speeds are unaffected.
- Nothing was installed outside the workspace by Claude Code. The user installed Google Drive for desktop themselves.

## Questions for the director
1. **`NS_TRANSFER` on PC5.** Drive for desktop here runs in streaming mode on `G:`, and it can't mirror one shared folder into `%NS_WORKSPACE%\transfer`. Proposal: as on PC1, add a shortcut of `NeuroState_Transfer` to My Drive and set `NS_TRANSFER = G:\My Drive\NeuroState_Transfer` in the download prompt. Is that OK, or do you want mirror mode into the workspace?
2. PC5 measures **1.11** of PC1 (1.14 on the repeat), a little faster than the "~1.0" assumed in `shared/PLAN.md`. This may matter when confirmation units are shared out by measured speed.

## Next
`01_foundation_model_report` (its only dependency is this checkpoint, DONE). Before the data package arrives: add the shared folder to My Drive and set `NS_TRANSFER`.
