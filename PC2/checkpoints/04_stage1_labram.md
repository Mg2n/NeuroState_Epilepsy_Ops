# Checkpoint: PC2 / 04_stage1_labram.md

Status: DONE
Date and time: 2026-12-06 00:35 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: 643fb6b (branch claude/zealous-hawking-8ht0u0; contains ffc58da; `"dirty": false` in both results.json)
Ops repo commit at start: 2493ea2 (checkpoint 03 updated to DONE in c988c5d before this run)

## What was done
- Updated checkpoint 03 to DONE (c988c5d). The PowerShell-history step was superseded by the 5 Dec rule 5a, and keeping the archive parts is optional.
- Pulled NeuroState_V2 to `643fb6b`. `NS_CKPT` was empty (no stray `s1_*.pt`). Stage 1 and LaBraM tests: 64 passed, 0 failed (`test_stage1.py`, `test_foundation.py`, `test_train_foundation.py`, `--basetemp` inside the workspace).
- Ran `python -m experiments.epilepsy.run_job --job s1_labram_s1 --machine PC2`, then `s1_labram_s2`, one at a time with nothing else on the GPU. Both started from the published LaBraM weights (`labram-base.pth`, SHA-256 `7c50583826af...`, 219 tensors loaded), 32-bit, `in_uv` 1, batch 64. TUSZ eval was **not** scored (`"eval_scored": false` in both). No diagnosis data were read.
- Packed each checkpoint with 7-Zip (`a -t7z -mhe=on -mx=1 -p`). The PC2 user typed the password at the 7-Zip prompt. Both archives refuse a wrong password, and their file names are hidden.
- Copied both archives to `NeuroState_Transfer/stage1/` through the Drive for desktop mount. The hashes are the same on the mount as locally.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `s1_labram_s1.pt` | `NS_CKPT` (local, not in git) | 23,348,009 B | 66d786c0147b |
| `s1_labram_s2.pt` | `NS_CKPT` (local, not in git) | 23,348,009 B | e40675cf7528 |
| `s1_labram_s1/`, `s1_labram_s2/` (results.json, log.txt) | `NS_RESULTS` (local, not in git) | 2 folders | - |
| `s1_labram_s1_2026-12-06.7z` | `NeuroState_Transfer/stage1/` (and `NS_WORKSPACE\transfer_out\stage1`) | 21,696,659 B, 1 part | fd2ac696a682 |
| `s1_labram_s2_2026-12-06.7z` | same | 21,696,179 B, 1 part | bcbc57a67808 |

Full SHA-256:
- `s1_labram_s1.pt`: `66d786c0147b86f2cda6d9a79ac370d8a8785913b2a1f7a86ffb9be7807a9874`
- `s1_labram_s2.pt`: `e40675cf7528f6c37da6e59a02210f6a50aed10e75fc2e5ce1474deb733a474f`
- `s1_labram_s1_2026-12-06.7z`: `fd2ac696a682fa885c64b82d98edd713496490ff699c29e92d17232b09294eb6`
- `s1_labram_s2_2026-12-06.7z`: `bcbc57a6780846f414e1297b9a18052b2dc0c00a8ba81ac811ce1c1562655c6a`

## Numbers that matter
All numbers come from each job's `results.json` (`fit`, `scores.tusz_dev`, `seeds`, `minutes`).
- TUSZ dev only: 47 patients, 333,452 windows, 5,851 seizure windows, 430 seizure events, 364.0 background hours.
- Training: 541 TUSZ train patients, with 24,544 seizure and 585,250 background windows. No missing files.

| Seed | Network seed | Best epoch / epochs run | Fit minutes (job minutes) | TUSZ dev window AUC | Dev event sensitivity (detected / 430) | Dev FA / 24 h |
|---|---|---|---|---|---|---|
| 1 | 1000 | 6 / 14 | 25.9 (27.2) | **0.928** | 0.937 (403) | 519.2 |
| 2 | 2000 | 6 / 14 | 25.5 (26.9) | **0.944** | 0.942 (405) | 339.3 |

- The runs took 23:05-23:32 and 23:32-23:59 on 5 Dec. The settings were 5 head epochs, up to 40, patience 8. torch is 2.14.1+cu130.
- For comparison: seed 0 on PC1 reached 0.936 (7 / 15 epochs, 34.5 min). Seeds 3 and 4 on PC5 reached 0.937 and 0.934. The event metrics use the 2 Dec settings: threshold 0.5, minimum event 8 s, any overlap. The best epoch is chosen by window AUC.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC2/` text files staged; patient-code pattern search finds nothing; no per-patient rows; no password |
| Tests (stage 1 + LaBraM) | 64 passed, 0 failed |
| `NS_CKPT` empty before the run | yes |
| Job status | `"status": "done"`, `"resumed": false`, `"dirty": false`, read mode `mmap`, in both |
| TUSZ eval not scored | yes (`"eval_scored": false`, both) |
| Archives encrypted, names hidden | `7z l` with a wrong password: "Cannot open encrypted archive. Wrong password?" for both |
| Archives opened with the right password | not tested here: each receiver's extract is the check, as for PC1/PC5 |
| SHA-256 on the Drive mount = local | yes, both |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
Sent to `NeuroState_Transfer/stage1/` on 6 Dec 2026 at 00:24, through the Drive for desktop mount. The upload finished: Drive lists both files in the `stage1` folder with sizes 21,696,659 B and 21,696,179 B, the same as local (checked with the Drive connector, 6 Dec about 00:35).
- `s1_labram_s1_2026-12-06.7z`: 1 part, SHA-256 `fd2ac696a682fa885c64b82d98edd713496490ff699c29e92d17232b09294eb6`
- `s1_labram_s2_2026-12-06.7z`: 1 part, SHA-256 `bcbc57a6780846f414e1297b9a18052b2dc0c00a8ba81ac811ce1c1562655c6a`

The PC2 user's Drive had 313.7 GB free before the upload, against about 43 MB needed. The password was typed by the PC2 user at the 7-Zip prompt.

## Problems and deviations
- The archive date is 2026-12-06, the day they were packed, just after midnight. Training finished on 5 Dec.
- 7-Zip asked for the password once per archive, not twice, so a typo would not have been caught. Whoever extracts first will see it.
- The local archive parts of the package (37.1 GB) are still kept. Deleting them (step 4) is optional, and the user has not asked for it.

## Questions for the director
none

## Next
Waiting for the next PC2 prompt (phase 2 screening).
