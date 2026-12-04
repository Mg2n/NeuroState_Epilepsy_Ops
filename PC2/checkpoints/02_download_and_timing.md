# Checkpoint: PC2 / 02_download_and_timing.md

Status: DONE
Date and time: 2026-12-04 12:05 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: 9861ca5 (branch claude/zealous-hawking-8ht0u0, pushed)
Ops repo commit at start: fc3f8e4

Everything in *Done when* is met: package verified on this PC, code pushed, timing table written. One step of 5 is
held for the user's OK: deleting the local archive parts (37.1 GB, can't be undone locally; Drive keeps them).

## What was done
- Pushed PC2's 3 commits from 01 (rebased onto the shared branch) and the foundation-model wiring (step 2a).
- Wired `labram` / `cbramod` into `build_model` and `train.fit` (arms scratch / pre / rand, 32-bit), with an integration test on the fake package.
- Installed 7-Zip (winget, with the user's OK) and Google Drive for desktop (by the user). Added a shortcut to `NeuroState_Transfer` in My Drive. Checked that Drive has no backup folders.
- Downloaded both PC1/07 published weight files for the foundation models. Both SHA-256 values match PC5's.
- Copied all 19 archive parts from Drive to the local disk. Every SHA-256 matches PC1/07.
- The user ran 7-Zip and typed the password; Claude Code never typed it. `package.py --verify` passed on the full package, hashes match PC1/06, and `NS_DATA` is read-only.
- Timed the 5 small deep models (runs A and C), EEGNet 1 / 2 / 3 side by side, and LaBraM (runs A and C, 32-bit). Estimated hours per unit in `PC2/units/timing.md`.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Unpacked package | `C:\NeuroState_Workspace\epilepsy\data` (read-only) | 5,166 files + manifest, 43.4 GB | `MANIFEST.sha256` db91187f7ddf, `PACKAGE_INFO.json` ba31768512af |
| LaBraM weights | `C:\NeuroState_Workspace\epilepsy\foundation_weights\labram-base.pth` | 96,612,769 B | 7c505838… (matches PC5) |
| CBraMod weights | `...\foundation_weights\cbramod_pretrained_weights.pth` | 19,775,842 B | 0792cb80… (matches PC5) |
| Timing results | `C:\NeuroState_Workspace\epilepsy\timing\` (`real\*.json` 18 files, `gpu_*.json` 6, `run_all.log`) | speeds and memory only | n/a |
| Timing scripts | same folder: `time_real.py`, `run_all.sh`, `fetch_parts.sh` (not in NeuroState_V2) | 3 | n/a |
| Timing table | `PC2/units/timing.md` | 1 | n/a |

## Numbers that matter
- `package.py --verify C:\NeuroState_Workspace\epilepsy\data`: "verify OK: 5166 files match MANIFEST.sha256", 82 s.
- 7-Zip: core "Everything is Ok", 17 folders, 4,536 files, 26,275,535,374 B. Stage 1: 1 folder, 631 files, 20,344,915,972 B.
- Copy from the Drive mount: 19 parts, 39,802,885,048 B, 1,430 s. Hashing done at 1,515 s (`timing\fetch_parts.log`).
- Timing, from `timing\real\*.json` and `PC2/units/timing.md`:
  - Small models, run C warm epoch: 4,131 w/s (hybrid) to 8,009 w/s (seqcnn), 0.25-0.48 min per epoch. That is 31-51% of the GPU-only speed, so batch assembly is the limit, not the GPU.
  - Side by side, EEGNet run C: 1 / 2 / 3 jobs give 6,784 / 9,651 / 11,219 w/s together (1.00 / 1.42 / 1.65x).
  - LaBraM, batch 64, full fine-tuning: run A 1,248 w/s, run C 1,267 w/s (1.56 min per epoch); the GPU is the limit. Batch 512 is the largest tried, at 10.12 GB, and it fits.
  - Peak GPU per small job is 0.11-0.28 GB and 1.51 GB for LaBraM. Peak RAM is 2.2-8.0 GB per job (hybrid run C 8.0).
  - Maps: run A 33 s, run C 225 s.
- **Hours per confirmation unit:** 4.0 / 5.6 / 7.9 h at 15 / 25 / 40 epochs, one job at a time. With 3 small-model jobs side by side: 3.1 / 4.3 / 6.2 h.
- Disk after unpacking: C: 43 GB free (data 43.4 GB; archive parts 37.1 GB still on disk). RAM 31.1 GB, and no limit hit. GPU 12 GB, no out-of-memory error at any batch tried.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (see below) |
| Tests: `test_train_foundation.py` | 14 passed (scratch arms use the real weights) |
| Tests: full suite after the wiring | 280 passed, 6 failed. 5 are PC4's known failures (side_variables, assemble_no_leak A/B/C, maps_fitted; fixed in PC4/02). 1 was mine (`test_models` still refused `labram`), now fixed. The PC2 + foundation + runner subset after the fix: 159 passed |
| Part SHA-256 vs `PC1/checkpoints/07` | 19 / 19 match; Drive's `PARTS_2026-12-01.sha256` equals PC1's list |
| `package.py --verify` (full) | OK, 5,166 files |
| `MANIFEST.sha256`, `PACKAGE_INFO.json` vs PC1/06 | both match (full hashes) |
| `NS_DATA` read-only | yes (`attrib +R /S`; 0 writable files) |
| torch / numpy unchanged after installs | torch 2.14.1+cu130, numpy 2.5.5 (unchanged); braindecode 2.1.0, einops 0.8.2, lightgbm 4.7.0 present |
| Drive backup folders (*My computer*) | none (user confirmed in Drive settings; the Drive search for synced-computer folders returns none) |
| No score looked at (rule 14a) | validation AUC timed and thrown away; the JSON files hold speeds and memory only |

## Code pushed to NeuroState_V2
Branch `claude/zealous-hawking-8ht0u0`:
- `845cc51` requirements_models.txt (was local 4435cdb)
- `1ad3382` models, pooling, sampler (was c41bbe2)
- `de4de3f` train.py (was 3785d29)
- `9861ca5` labram / cbramod through build_model, train.fit and predict_patients; arm `rand`; integration test (PC2/02)

## Transferred (shared Drive, `shared/TRANSFER.md`)
Received from `NeuroState_Transfer/package/`. The parts were copied from the Drive for desktop mount (G:, through a My Drive shortcut) to `C:\NeuroState_Workspace\transfer\package`, and the copy finished on 4 Dec.

| Part | SHA-256 (first 12) |
|---|---|
| package_core_2026-12-01.7z.001 | 4af740549c43 |
| .002 | e990b1e751a1 |
| .003 | 83e76cd9a64f |
| .004 | 836859946e6a |
| .005 | 1a89882ff13e |
| .006 | 827ab44c3e68 |
| .007 | d3b37e8ab083 |
| .008 | f109fa55377d |
| .009 | 21f23796b2ba |
| .010 | f40644809898 |
| .011 | 4a062afce928 |
| package_stage1_2026-12-01.7z.001 | d0e190eb4456 |
| .002 | 1f1dffcaec47 |
| .003 | 6b18af5cbeeb |
| .004 | 80606ad35998 |
| .005 | 7455b5bc62ff |
| .006 | 5adebea81a89 |
| .007 | a9f5637a4865 |
| .008 | f926df7257eb |

All 19 parts match PC1/07 in full. Core is 11 parts (22,681,483,685 B) and stage 1 is 8 parts (17,121,401,363 B).

## Problems and deviations
- **Password written in the chat (rule 5a).** While unpacking, the PC2 user wrote words in the chat with Claude Code that were meant as the archive password. The first attempts were rejected by 7-Zip; the unpack later succeeded with the password typed in the terminal. Claude Code did not type, store or repeat any of them. Whether the current team password was among the words written in the chat is for the PC2 user to tell PC1's user and the director. If it was, rule 5a says it counts as exposed: change it and remake the archives.
- Those words were also typed at a PowerShell prompt, so they are in PowerShell's local history file on PC2. The user was told how to remove them.
- **Local archive parts not yet deleted (step 5).** Deleting 37.1 GB can't be undone locally, so it waits for the user's OK (the user asked to be asked first). Drive keeps the parts.
- **`in_uv` is 1, not 50 (step 2a).** `train.py` gives the foundation wrappers microvolts, and the 1/50 scaling happens inside PC5's wrappers. `in_uv=50` would scale twice. Tested in `test_train_foundation.py`.
- **Fine-tuning recipe in every foundation arm.** Head phase, then `finetune_lr`, also for scratch (the published weights) and rand, following the 3 Dec "same recipe" decision.
- **32-bit, not bf16 (step 7).** The 3 Dec decision made every model 32-bit, so LaBraM was timed in 32-bit.
- The first epoch is not a true cold read: the file cache was not emptied (the package had just been verified).
- The Drive folder is reached through a My Drive shortcut (`G:\.shortcut-targets-by-id\...\NeuroState_Transfer`), not synced to `NS_TRANSFER`. The parts were copied from there to `NS_TRANSFER\package`.
- Python with `-I` can't find the `experiments` package with `-m`; `package.py --verify` was run with `python -m` from `NS_CODE`, without `-I`. The repo's own code is not an untrusted download.

## Questions for the director
1. `in_uv`: confirm 1 (as wired, which avoids double scaling) rather than the decision text's 50.
2. LaBraM batch: 64 reaches 1,267 w/s and 128-512 about 1,750 (GPU only, +27%). Is a larger batch allowed for LaBraM, or does it stay at 64 like the other models?
3. Side by side on PC2: 3 small-model jobs give 1.65x, and RAM allows it, even with hybrid run C at 8 GB. Is 3 at a time allowed? Running small jobs next to LaBraM was not measured.
4. Deep4 here is 16,004 w/s GPU only at 0.12 GB, against PC3's 2,263 w/s at 2.66 GB. That's large even for a faster GPU, so it may be worth checking whether both PCs build the same Deep4 (same braindecode version and arguments).
5. Rule 19, the sysmem fallback: not confirmed on PC2. Should the user set "Prefer No Sysmem Fallback" before phase 2?

## Next
PC2 has no further prompt released. It waits for the director's answers above and the phase 2 job list. Still pending from this prompt: the user's OK to delete the local archive parts.
