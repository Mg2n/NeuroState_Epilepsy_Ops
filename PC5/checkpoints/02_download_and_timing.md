# Checkpoint: PC5 / 02_download_and_timing.md

Status: DONE
Date and time: 2026-12-05 11:25 (local; started 2026-12-04)
Machine: PC5 (NVIDIA GeForce RTX 4070 SUPER, 12 GB)
Who ran it: PC5 user, via Claude Code
NeuroState_V2 commit used: ffc58da (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: a67d012

## What was done
- Pulled NeuroState_V2 to `ffc58da`. Installed `requirements_models.txt` and `requirements_level0.txt` with `--no-deps`; `requirements_foundation.txt` has no packages. Only those 7 packages were added; torch 2.14.1+cu130 and numpy 2.5.5 are unchanged (pip freeze before and after). Ran the full test suite with `--basetemp` inside the workspace.
- **Integration:** LaBraM through PC3's `run_job.py` (command line) on a fresh fake package. Arms `scratch`, `pre` (fake stage 1 file = the published weights saved through `build_model`) and `rand`, pooling `mean` and `attention`, 32-bit, `in_uv = 1` (4 Dec, replacing the prompt's `in_uv=50`). Throw-away `NS_CKPT` / `NS_RESULTS` folders inside the workspace. No fix to `foundation.py` was needed.
- Fetched the Koenig template (user's OK), checked the NVIDIA setting and Drive.
- Copied the 19 archive parts from the shared Drive folder to the workspace and checked them against PC1/07. **The user ran the two 7-Zip extract commands and typed the password at 7-Zip's prompt** (never in the chat). Then ran `package.py --verify`, compared the package hashes with PC1/06, made `NS_DATA` read-only, and deleted the local archive parts (user's OK; Drive keeps them).
- Timing on real data (repeat 0, fold 0, seed 0; speed only), fingerprints, and hours per unit: `PC5/units/timing.md`. Beyond the prompt's EEGNet, I also timed deep4, shallow, hybrid and seqcnn (runs A and C, 2 epochs), so the hours per unit use PC5's own speed for every model, as PC2 and PC3 did. Deep4 is much slower here.

Paths: `NS_DATA` = `E:\NeuroState_Workspace\epilepsy\data` (read-only). `NS_TRANSFER` = `G:\.shortcut-targets-by-id\<folder id>\NeuroState_Transfer` (see *Problems*), set in the workspace's `ns_env.ps1` only, not as a Windows variable.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Data package (core + stage 1) | `NS_DATA` (local, read-only, not in git) | 43.42 GB, 5,166 files in the manifest (+ the manifest) | MANIFEST.sha256 db91187f7ddf; PACKAGE_INFO.json ba31768512af |
| `koenig2002_19ch.json` (+ `Koenig2002.set`, 42,424 B) | `NS_WORKSPACE\epilepsy\templates\` (local, not in git) | 4 x 19 maps | source 56244c3009e2 (pinned); json 53854626da55 |
| `PC5/units/timing.md` | this repo | 1 file | - |
| Timing files: `real_*.json` (12), `side2.json`, `side3.json`, `gpu.json`, `deep4_b64.json` | `NS_WORKSPACE\epilepsy\timing\` (local) | speeds and memory only | gpu.json 47a0ca5645ca; deep4_b64.json 194bbcba9631; side2 1267c01b953b; side3 b17b197b077a |
| Scripts: `pc5_timing.py`, `deep4_check.py`, `hours.py` | same (local, not in git) | 3 | 037228b35f1e; a0dd990dd240; 04d28450def2 |
| Integration script and results | `NS_WORKSPACE\tmp\integration\` (local, fake data) | 6 jobs | script 52c2fc783e1f |

## Numbers that matter

**Tests** (`pytest experiments/epilepsy/tests -p no:cacheprovider --basetemp <workspace>`): **312 passed, 1 skipped, 0 failed** (4.2 min). The skipped test needed the local Koenig template; after the fetch, `test_level0.py` gives 23 passed, 0 skipped. Files in the real `NS_CKPT` + `NS_RESULTS`: 14 before and 14 after; no `s1_*.pt` in `NS_CKPT`.

**Integration** (through `python -m experiments.epilepsy.run_job --job scr_labram_A_r0_f0_s0_<arm> --cfg pool=<pool>`, 1 head + 1 whole-network epoch):

| Pool | Arm | Exit | Status | cfg | Stage 1 file used | Predictions |
|---|---|---|---|---|---|---|
| mean | scratch | 0 | done | amp False | no | 12 rows, T1 / T2 / T3, all in [0, 1] |
| mean | pre | 0 | done | amp False | yes | same |
| mean | rand | 0 | done | amp False | no | same |
| attention | scratch | 0 | done | amp False | no | same |
| attention | pre | 0 | done | amp False | yes | same |
| attention | rand | 0 | done | amp False | no | same |

PC2's `tests/test_train_foundation.py` (`fit` / `predict_patients`, all arms and both pools; it checks that `scratch` loads the published weights and `rand` does not) passed on PC5 with the weight files present.

**Download and verify**
- Copy from Drive: 20 files (19 parts + the list), 37.069 GB, 0 failed, 39 min (robocopy exit 1 = files copied).
- **SHA-256: 19 / 19 parts match `PC1/checkpoints/07_core_verify_and_upload.md`**, and the `PARTS_2026-12-01.sha256` file in Drive agrees with the checkpoint.
- 7-Zip: core 4,536 files, 26,275,535,374 B, "Everything is Ok"; stage 1 631 files, 20,344,915,972 B, "Everything is Ok".
- `package.py --verify %NS_DATA%`: **"verify OK: 5166 files match MANIFEST.sha256"** (0.6 min).
- `MANIFEST.sha256` `db91187f7ddf090424359025289cff3aaf98ca9efd00a37736a6ce82e6136384` and `PACKAGE_INFO.json` `ba31768512af30fba6a4219508b07c779b86e8be8fb1889f4426e17075e0dcd0`: **equal to PC1/06**.
- Read-only: 5,167 / 5,167 files; a write test was refused. Local archive parts deleted (user's OK, 4 Dec decision 9); E: 873 GB free.

**NVIDIA and Drive checks**
- *CUDA - Sysmem Fallback Policy* set to *Prefer No Sysmem Fallback* by the user. Checked: allocating 512 MiB blocks stops with out-of-memory at 11,264 MiB instead of spilling into system RAM.
- Drive for desktop: **no backup folders** (the user's screenshot of Preferences, *My Computer*, shows none, 4 Dec). Correction to checkpoint 00, which recorded "no backup folders" on 2 Dec: Drive was in fact backing up Documents, Desktop (162.5 GB) and Downloads (345.8 GB) to the user's own Drive. The user removed all three on 4 Dec. No study files were in those folders: the data, code and workspace are on E:, and the session's start folder on the Desktop was empty.
- OneDrive syncs only its own folder on C: (checkpoint 00).

**Timing (aggregate, from `PC5/units/timing.md`)**

| Model | Run C warm epoch | Peak GPU | Note |
|---|---|---|---|
| eegnet | 7,139 w/s, 0.28 min | 0.27 GB | GPU only 27,354 w/s |
| deep4 | 2,042 w/s, 0.97 min | 3.21 GB | GPU only 2,519 w/s (deterministic cuDNN; 24,699 with benchmark on, for comparison only) |
| shallow | 8,746 w/s, 0.23 min | 0.14 GB | |
| hybrid | 4,287 w/s, 0.46 min | 0.28 GB | RAM 7.9 GB; maps about 32 s (A) / 43 s (C) |
| seqcnn | 8,068 w/s, 0.25 min | 0.11 GB | |
| labram | whole network 1,319 w/s, 1.50 min; head 3,162 w/s, 0.63 min | 1.51 GB | GPU only 1,658 w/s; RAM 4.8 GB |

EEGNet run C side by side: 1 / 2 / 3 jobs = 7,139 / 8,942 / 10,835 w/s in total (1.00 / 1.25 / 1.52x); 4.6 GB RAM and 0.27 GB GPU per job.

**Hours per confirmation unit** (30 small-model jobs + 6 LaBraM jobs + maps): 4.3 / 6.1 / 8.8 h one job at a time at 15 / 25 / 40 epochs per job; 3.4 / 4.8 / 6.9 h with 3 small-model jobs side by side (LaBraM alone). For about 23 units: roughly 77-159 h side by side.

**Fingerprints:** eegnet, deep4, shallow, hybrid, seqcnn and labram all **equal PC1/11's** parameter counts and SHA-256 (format of 4 Dec).

**Koenig template:** source SHA-256 `56244c3009e212d01c64288b539c35769d2be560e29fdcddab05d78f303e0f8c`, the pinned value, the same as PC1-PC4.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC5/` text files staged; patient-code pattern search printed nothing; no per-patient table |
| Tests | 312 passed, 1 skipped (Koenig, then passed after the fetch), 0 failed |
| torch / numpy unchanged after the installs | yes (2.14.1+cu130 / 2.5.5) |
| Integration through `run_job.py`, 3 arms x 2 pools, 32-bit, `in_uv = 1` | 6 / 6 done |
| Archive parts vs PC1/07 | 19 / 19 SHA-256 match |
| `package.py --verify` | OK, 5,166 files |
| Package hashes vs PC1/06 | equal |
| `NS_DATA` read-only | 5,167 / 5,167 files; write refused |
| Sysmem fallback off | yes (OOM at 11,264 MiB) |
| Drive backup folders | none (since 4 Dec) |
| No score stored, printed or looked at | yes: `train.py` prints nothing; the timing script keeps only times, phases and memory |
| Real `NS_CKPT` / `NS_RESULTS` untouched by tests and timing | yes (14 files before and after; timing writes only to `epilepsy\timing\`) |

## Code pushed to NeuroState_V2
none (the integration needed no fix)

## Transferred (shared Drive, `shared/TRANSFER.md`)
Received: `package_core_2026-12-01.7z.001`-`.011` and `package_stage1_2026-12-01.7z.001`-`.008`, from `NeuroState_Transfer/package/`, copied 4-5 Dec 2026 (finished 5 Dec 00:01). SHA-256 of every part equals the list in PC1/07 (19 / 19; first part of each set: core `4af740549c43...`, stage 1 `d0e190eb4456...`). Unpacked by the user with 7-Zip; `--verify` OK; local parts deleted afterwards.

## Problems and deviations
- **`NS_TRANSFER` path.** On PC5 the decided `G:\My Drive\NeuroState_Transfer` is a Windows shortcut file (`NeuroState_Transfer.lnk`; Drive for desktop in streaming mode), not a folder. The folder it points to is `G:\.shortcut-targets-by-id\<folder id>\NeuroState_Transfer`, used for the copy and set in `ns_env.ps1`.
- **Correction to checkpoint 00** (Drive backups): see *NVIDIA and Drive checks* above.
- **Deep4 is slow on PC5** (Ada) under deterministic cuDNN, like PC3 (Ampere): 2,519 w/s GPU only vs 24,699 with benchmark on. It does not change the network (fingerprint equal) and costs about 1.5 h per unit.
- **Extra timings:** deep4, shallow, hybrid and seqcnn on real data, beyond the prompt's EEGNet, for an honest unit estimate.
- The first attempt at those timings did nothing, because a PowerShell variable name clashed. It was rerun at once; no files from it exist.
- Epoch times include the validation pass (taken when `fit` saves progress). Run B is estimated at run C's speed. The 2 min of predictions per job is PC3's assumption.
- Side-by-side byte-identity was not checked on PC5 (PC2 checked it).
- `in_uv = 1` was used, as decided on 4 Dec; the prompt text still says `in_uv=50`.
- **Drive's streaming cache:** copying from Drive left encrypted archive data in Drive for desktop's own cache on C: (C: free went from 161 to 135 GB). It is encrypted and managed by Drive, outside the workspace. It can be cleared in Drive's settings if needed.
- The full test suite was not rerun after the Koenig fetch; only `test_level0.py` (the file with the skipped test) was.

## Questions for the director
1. **`results.json` doesn't record which foundation-model weights were used.** `foundation.py` exposes `model.config` and `model.pretrained_info` (weight file, SHA-256, `in_uv`, `pretrained`), but PC2's `train.py` / PC3's `run_job.py` don't write them. Could the owner add them, so every LaBraM result names its weights?
2. **Deep4 on PC5 and PC3.** Under rule 14 Deep4 runs about 10x slower on Ada / Ampere than on Blackwell. Keep deterministic cuDNN (results identical everywhere), and share units by these measured hours? Or give Deep4-heavy work to PC1 / PC2?
3. **Side by side on PC5:** 3 small-model jobs give 1.52x (EEGNet). Allow 3 at once on PC5, as on PC2 (RAM is no limit here)?

## Next
PC5 has no further prompt released (`PC5/prompts/` ends at 02). Ready for phase 2 (screening folds 2-3, stage 1 LaBraM seeds 3-4) when the director releases it.
