# Checkpoint: PC5 / 03_stage1_labram.md

Status: DONE
Date and time: 2026-12-05 16:58 (local)
Machine: PC5 (NVIDIA GeForce RTX 4070 SUPER, 12 GB)
Who ran it: PC5 user (Maan), via Claude Code
NeuroState_V2 commit used: 47f7f23 (branch claude/zealous-hawking-8ht0u0; contains ffc58da; working tree clean, `"dirty": false` in both results.json)
Ops repo commit at start: 9de679b (after pull; PC5/03 released in 864158b)

## What was done
- Checked the dependencies: `PC5/checkpoints/02_download_and_timing.md` is DONE; `shared/PREREGISTRATION.md` exists, "Preregistered 4 Dec 2026".
- Pulled NeuroState_V2 to `47f7f23`. `NS_CKPT` was empty (no stray `s1_*.pt`). Stage 1 and LaBraM tests on that commit: 59 passed, 0 failed (`test_stage1.py`, `test_foundation.py`, `test_train_foundation.py`, `--basetemp` inside the workspace); `NS_CKPT` was still empty afterwards.
- Ran `python -m experiments.epilepsy.run_job --job s1_labram_s3 --machine PC5`, then `s1_labram_s4`, one at a time with nothing else on the GPU. Both started from the published LaBraM weights (`labram-base.pth`, SHA-256 `7c50583826af...`, 219 tensors loaded), 32-bit. TUSZ eval was **not** scored (`"eval_scored": false` in both).
- Packed each checkpoint as its own encrypted archive. **The PC5 user ran the 7-Zip commands and typed the password at 7-Zip's prompt** (not in the chat), then tested both archives with `7z t` and the team password: "Everything is Ok" for both, as the user reported (the terminal had closed before Claude Code could read it). Claude Code checked that both archives refuse a wrong password and hide the file name. Copied both to `NeuroState_Transfer/stage1/`; the SHA-256 on Drive equals the local one. The user confirmed on drive.google.com that the upload finished.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `s1_labram_s3.pt` | `NS_CKPT` (local, not in git) | 23,348,009 B | 08653fa56faf |
| `s1_labram_s4.pt` | `NS_CKPT` (local, not in git) | 23,348,009 B | 917163a94b41 |
| `s1_labram_s3/`, `s1_labram_s4/` (results.json, s1_metrics.csv, log.txt, progress) | `NS_RESULTS` (local, not in git) | 2 folders | - |
| `s1_labram_s3_2026-12-05.7z` | `NeuroState_Transfer/stage1/` (and `NS_WORKSPACE\transfer_out\stage1`) | 21,699,731 B, 1 part | c90eb6d6d6c4 |
| `s1_labram_s4_2026-12-05.7z` | same | 21,696,595 B, 1 part | b192123e2475 |

Full SHA-256:
- `s1_labram_s3.pt`: `08653fa56fafd95fcba2450cd8efb2e0f500fe4fd32a6ec817861b04a90589aa`
- `s1_labram_s4.pt`: `917163a94b4135dc0d669551c88f7bea53ca00c8719d8a5f3132db6ed34110a0`
- `s1_labram_s3_2026-12-05.7z`: `c90eb6d6d6c40b4883f53d64c9cd777ee47b4e915e4fa25d2ae91760eacdf944`
- `s1_labram_s4_2026-12-05.7z`: `b192123e2475c7f48da29589565a1322d2933f224c3d4bb77f4bcaff95206e86`

## Numbers that matter

Per seed, from each job's `results.json` (`fit`, `scores.tusz_dev`). TUSZ dev only: 47 patients, 333,452 windows, 5,851 seizure windows, 430 seizure events, 364.0 background hours. Training: 541 TUSZ train patients, 24,544 seizure and 585,250 background windows.

| Seed | Network seed | Best epoch / epochs run | Fit minutes (job minutes) | TUSZ dev window AUC | Dev event sensitivity (detected / 430) | Dev FA / 24 h |
|---|---|---|---|---|---|---|
| 3 | 3000 | 7 / 15 | 26.3 (27.6) | **0.937** | 0.912 (392) | 267.8 |
| 4 | 4000 | 6 / 14 | 24.0 (25.3) | **0.934** | 0.984 (423) | 796.7 |

For comparison, PC1's seed 0 (`PC1/checkpoints/13_stage1_seed0.md`): 7 / 15 epochs, 34.5 min, dev window AUC 0.936. Event scoring settings as decided on 2 Dec: threshold 0.5, minimum event 8 s, no merging, any overlap.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC5/` text files staged; patient-code pattern search printed nothing; no per-patient table |
| Tests (stage 1 + LaBraM, on `47f7f23`) | 59 passed, 0 failed |
| `NS_CKPT` before the jobs | empty (no stray `s1_*.pt`) |
| Job status | both `done`; exit 0; not resumed |
| TUSZ eval not touched (seeds 3-4) | `eval_scored: false` in both |
| Start weights recorded | published weights, SHA-256 `7c50583826af...`, `in_uv` 1 |
| Archives refuse a wrong password, hide file names | yes, both (checked with a dummy wrong password) |
| `7z t` with the team password (typed by the user) | "Everything is Ok" for both (the user's report) |
| Drive copy equals local archive (SHA-256) | yes, both |
| Upload finished on Drive | yes (the user checked drive.google.com) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
Sent to `NeuroState_Transfer/stage1/` on 5 Dec 2026, 16:55: `s1_labram_s3_2026-12-05.7z` (SHA-256 `c90eb6d6d6c40b4883f53d64c9cd777ee47b4e915e4fa25d2ae91760eacdf944`) and `s1_labram_s4_2026-12-05.7z` (`b192123e2475c7f48da29589565a1322d2933f224c3d4bb77f4bcaff95206e86`). Each archive has one part; packed with `7z a -t7z -mhe=on -mx=1 -p`, as PC1 did for seed 0. Drive storage of the uploader before the upload: 534.37 GB used of 5 TB.

## Problems and deviations
- 7-Zip 24.08 asked for the password only once when packing, with no "verify" step. To rule out a typo, the user tested both archives with `7z t` and the team password: "Everything is Ok" (the user's report; the terminal had closed before Claude Code could read it).
- The user suggested writing the password in the chat. That was declined: rule 5a still applies, and the 4 Dec decision accepted only PC2's earlier slip ("Rule 5a stays for everything else").
- The local archive copies stay in `NS_WORKSPACE\transfer_out\stage1` (about 43 MB).

## Questions for the director
none

## Next
Waiting for the next PC5 prompt (screening folds 2-3).
