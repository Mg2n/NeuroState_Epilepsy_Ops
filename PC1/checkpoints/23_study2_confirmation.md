# Checkpoint: PC1 / 23_study2_confirmation

Status: DONE
Date and time: 2026-12-09 03:43
Machine: PC1 (RTX 5070, 12 GB)
Who ran it: Mohammed
NeuroState_V2 commit used: 62a949dd288a06b5516c199418c777c286b813c1 (detached) for the jobs; `merge.py` from 4963f986d0e9f1fd341c6c6d91a0ecc168a9e29d (head of `claude/zealous-hawking-8ht0u0`) for the completeness merge only
Ops repo commit at start: 6b08887 (units claimed in 59dbc42)

## What was done
- Dependencies: PC1/22 DONE; PC4/18 DONE; `shared/DECISIONS.md` has the 8 Dec entry "Study 2 screening choice": **run A, arm `pre`**, both models.
- `62a949d`, clean tree, `train.DEFAULTS['pool']` = `attention`. Results in the normal `NS_RESULTS`.
- **Stage 1:** LaBraM seeds 0 and 1 were on PC1; seed 2 was downloaded from `stage1/` (PC2) and unpacked into `NS_CKPT`. All hashes match.
- **Inputs (check only):** package `--verify` OK, LaBraM published weights and study template match their pinned SHA-256s.
- **Claimed** the 45 units `s2conf_r{0-2}_f{0-4}_s{0,1,2}` in `PC1/units/claims.md`, pushed before the first job. No other PC had an `s2conf` claim.
- **Jobs:** 90 jobs (45 `labram`, 45 `labram_ms`), one at a time (`--parallel 1`). All 90 done: no failures, no resumes.
- **Completeness merge** in Study 2 mode, no scores: 90 / 90 finished, 0 problems.
- **Sent** the 90 job folders, encrypted, to `predictions/`.
- **Rule 14a:** no validation or test number of these jobs was read, printed or written. The table script reads only status, settings, patient / window counts, epoch counters and minutes.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Stage 1 seed 2 checkpoint received | `NS_CKPT\s1_labram_s2.pt` | 1 | `e40675cf7528` |
| Job list | `NS_WORKSPACE\epilepsy\joblists\pc1_s2conf_s012.csv` | 90 jobs | – |
| Job folders (not in git) | `NS_RESULTS\s2conf_<model>_A_r<r>_f<f>_s<k>_pre\` | 90 | – |
| Logs and table script | `NS_WORKSPACE\epilepsy\logs\pc1_s2conf_*` | – | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc1_s2conf_s012_completeness\` (staged copy: `merge\stage_pc1_s2conf_s012\`) | 2 files | – |
| Prediction archive | `NS_WORKSPACE\epilepsy\pred_out\` and Drive | 1 | `2197fbb66787` |

## Numbers that matter

From the job `results.json` and `progress.pt` (epoch counters), and the run log. No scores.

- **Wall time:** 236.3 min (8 Dec 23:43 - 9 Dec 03:39). Sum of job minutes: 234.9.
- **Every job:** `status` done, `cfg.pool` attention, commit `62a949d`, `dirty` false, `resumed` false, machine PC1, RTX 5070, package MANIFEST `b0148b498b50...`, network seed = 100 r + f + 1000 k.
- **Start weights:** every job of seed k, both models, has `cfg.init_ckpt` = `s1_labram_s<k>.pt`.
- **Pairs:** in all 45 units, `labram` and `labram_ms` have the same machine, seeds, split lock, package hashes and `counts`.

Ranges per model (45 jobs each; max 40 epochs, patience 8):

| Model | Best epoch | Epochs run | Job minutes | Sum of job minutes | Jobs with best epoch 1 |
|---|---|---|---|---|---|
| `labram` | 1-25 | 13-33 | 1.19-2.86 | 77.8 | 6 |
| `labram_ms` | 1-22 | 13-30 | 2.71-5.54 | 157.1 | 7 |

### Job table (run A, `pre`)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool | Start checkpoint |
|---|---|---|---|---|---|---|
| `s2conf_labram_A_r0_f0_s0_pre` | done | 11 / 19 | 1.72 | 2.02 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r0_f0_s0_pre` | done | 6 / 14 | 2.22 | 3.06 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r0_f1_s0_pre` | done | 23 / 31 | 2.46 | 2.73 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r0_f1_s0_pre` | done | 10 / 18 | 2.88 | 3.62 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r0_f2_s0_pre` | done | 17 / 25 | 1.93 | 2.20 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r0_f2_s0_pre` | done | 8 / 16 | 2.47 | 3.22 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r0_f3_s0_pre` | done | 11 / 19 | 1.41 | 1.68 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r0_f3_s0_pre` | done | 11 / 19 | 2.93 | 3.68 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r0_f4_s0_pre` | done | 10 / 18 | 1.33 | 1.60 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r0_f4_s0_pre` | done | 10 / 18 | 2.83 | 3.58 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r1_f0_s0_pre` | done | 13 / 21 | 1.59 | 1.86 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r1_f0_s0_pre` | done | 11 / 19 | 3.01 | 3.75 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r1_f1_s0_pre` | done | 7 / 15 | 1.08 | 1.35 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r1_f1_s0_pre` | done | 12 / 20 | 3.16 | 3.91 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r1_f2_s0_pre` | done | 1 / 13 | 0.92 | 1.19 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r1_f2_s0_pre` | done | 6 / 14 | 2.19 | 2.93 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r1_f3_s0_pre` | done | 21 / 29 | 2.26 | 2.53 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r1_f3_s0_pre` | done | 18 / 26 | 4.14 | 4.90 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r1_f4_s0_pre` | done | 6 / 14 | 1.00 | 1.27 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r1_f4_s0_pre` | done | 6 / 14 | 2.20 | 2.94 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r2_f0_s0_pre` | done | 14 / 22 | 1.67 | 1.93 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r2_f0_s0_pre` | done | 6 / 14 | 2.17 | 2.91 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r2_f1_s0_pre` | done | 6 / 14 | 1.01 | 1.28 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r2_f1_s0_pre` | done | 4 / 13 | 2.03 | 2.77 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r2_f2_s0_pre` | done | 8 / 16 | 1.17 | 1.44 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r2_f2_s0_pre` | done | 13 / 21 | 3.31 | 4.06 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r2_f3_s0_pre` | done | 7 / 15 | 1.07 | 1.35 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r2_f3_s0_pre` | done | 9 / 17 | 2.62 | 3.37 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r2_f4_s0_pre` | done | 1 / 13 | 0.92 | 1.19 | attention | s1_labram_s0.pt |
| `s2conf_labram_ms_A_r2_f4_s0_pre` | done | 1 / 13 | 2.03 | 2.78 | attention | s1_labram_s0.pt |
| `s2conf_labram_A_r0_f0_s1_pre` | done | 12 / 20 | 1.51 | 1.77 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r0_f0_s1_pre` | done | 8 / 16 | 2.53 | 3.27 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r0_f1_s1_pre` | done | 8 / 16 | 1.18 | 1.45 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r0_f1_s1_pre` | done | 4 / 13 | 2.04 | 2.78 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r0_f2_s1_pre` | done | 25 / 33 | 2.59 | 2.86 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r0_f2_s1_pre` | done | 13 / 21 | 3.30 | 4.05 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r0_f3_s1_pre` | done | 18 / 26 | 2.00 | 2.27 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r0_f3_s1_pre` | done | 1 / 13 | 1.98 | 2.73 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r0_f4_s1_pre` | done | 9 / 17 | 1.25 | 1.53 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r0_f4_s1_pre` | done | 9 / 17 | 2.69 | 3.44 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r1_f0_s1_pre` | done | 17 / 25 | 1.94 | 2.21 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r1_f0_s1_pre` | done | 17 / 25 | 4.00 | 4.76 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r1_f1_s1_pre` | done | 1 / 13 | 0.97 | 1.24 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r1_f1_s1_pre` | done | 1 / 13 | 2.07 | 2.83 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r1_f2_s1_pre` | done | 11 / 19 | 1.43 | 1.70 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r1_f2_s1_pre` | done | 6 / 14 | 2.20 | 2.96 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r1_f3_s1_pre` | done | 1 / 13 | 0.92 | 1.19 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r1_f3_s1_pre` | done | 5 / 13 | 2.04 | 2.79 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r1_f4_s1_pre` | done | 11 / 19 | 1.42 | 1.69 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r1_f4_s1_pre` | done | 11 / 19 | 3.02 | 3.77 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r2_f0_s1_pre` | done | 23 / 31 | 2.44 | 2.70 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r2_f0_s1_pre` | done | 4 / 13 | 2.04 | 2.78 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r2_f1_s1_pre` | done | 6 / 14 | 1.02 | 1.28 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r2_f1_s1_pre` | done | 6 / 14 | 2.19 | 2.93 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r2_f2_s1_pre` | done | 13 / 21 | 1.60 | 1.87 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r2_f2_s1_pre` | done | 1 / 13 | 2.00 | 2.80 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r2_f3_s1_pre` | done | 4 / 13 | 0.94 | 1.21 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r2_f3_s1_pre` | done | 4 / 13 | 1.96 | 2.71 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r2_f4_s1_pre` | done | 11 / 19 | 1.42 | 1.70 | attention | s1_labram_s1.pt |
| `s2conf_labram_ms_A_r2_f4_s1_pre` | done | 12 / 20 | 3.32 | 4.10 | attention | s1_labram_s1.pt |
| `s2conf_labram_A_r0_f0_s2_pre` | done | 21 / 29 | 2.31 | 2.60 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r0_f0_s2_pre` | done | 11 / 19 | 3.04 | 3.81 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r0_f1_s2_pre` | done | 1 / 13 | 0.94 | 1.21 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r0_f1_s2_pre` | done | 10 / 18 | 2.90 | 3.68 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r0_f2_s2_pre` | done | 3 / 13 | 0.94 | 1.21 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r0_f2_s2_pre` | done | 1 / 13 | 2.07 | 2.85 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r0_f3_s2_pre` | done | 10 / 18 | 1.34 | 1.63 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r0_f3_s2_pre` | done | 10 / 18 | 2.95 | 3.74 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r0_f4_s2_pre` | done | 15 / 23 | 1.79 | 2.07 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r0_f4_s2_pre` | done | 10 / 18 | 2.93 | 3.70 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r1_f0_s2_pre` | done | 13 / 21 | 1.62 | 1.89 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r1_f0_s2_pre` | done | 20 / 28 | 4.57 | 5.34 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r1_f1_s2_pre` | done | 13 / 21 | 1.61 | 1.87 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r1_f1_s2_pre` | done | 9 / 17 | 2.69 | 3.46 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r1_f2_s2_pre` | done | 6 / 14 | 1.01 | 1.28 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r1_f2_s2_pre` | done | 1 / 13 | 2.05 | 2.80 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r1_f3_s2_pre` | done | 2 / 13 | 0.94 | 1.22 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r1_f3_s2_pre` | done | 20 / 28 | 4.57 | 5.33 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r1_f4_s2_pre` | done | 9 / 17 | 1.26 | 1.53 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r1_f4_s2_pre` | done | 8 / 16 | 2.51 | 3.27 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r2_f0_s2_pre` | done | 12 / 20 | 1.50 | 1.76 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r2_f0_s2_pre` | done | 2 / 13 | 2.07 | 2.82 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r2_f1_s2_pre` | done | 3 / 13 | 0.93 | 1.20 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r2_f1_s2_pre` | done | 3 / 13 | 2.04 | 2.80 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r2_f2_s2_pre` | done | 22 / 30 | 2.32 | 2.59 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r2_f2_s2_pre` | done | 22 / 30 | 4.77 | 5.54 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r2_f3_s2_pre` | done | 18 / 26 | 2.00 | 2.27 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r2_f3_s2_pre` | done | 19 / 27 | 4.26 | 5.01 | attention | s1_labram_s2.pt |
| `s2conf_labram_A_r2_f4_s2_pre` | done | 1 / 13 | 0.93 | 1.20 | attention | s1_labram_s2.pt |
| `s2conf_labram_ms_A_r2_f4_s2_pre` | done | 1 / 13 | 2.02 | 2.79 | attention | s1_labram_s2.pt |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate counts, job IDs and timings only; no patient IDs, no password, no score |
| Tests | not run (PC1 writes no code; no code changed) |
| Commit `62a949d`, clean tree, pool `attention` before the jobs; same commit and clean after | yes |
| Stage 1 seed 0 `s1_labram_s0.pt` | `d00356df88bf0a7b32811e25bcc4b179aba594e0614de49473e028f7f097df9f`; first 12 characters = PC1/13 |
| Stage 1 seed 1 `s1_labram_s1.pt` | `66d786c0147b86f2cda6d9a79ac370d8a8785913b2a1f7a86ffb9be7807a9874` = PC2/04 (its archive was checked in PC1/21) |
| Stage 1 seed 2 archive `s1_labram_s2_2026-12-06.7z` (1 part) | `bcbc57a6780846f414e1297b9a18052b2dc0c00a8ba81ac811ce1c1562655c6a` = PC2/04 |
| Stage 1 seed 2 `s1_labram_s2.pt` | `e40675cf7528f6c37da6e59a02210f6a50aed10e75fc2e5ce1474deb733a474f` = PC2/04 |
| Package `--verify` | "verify OK: 5166 files match MANIFEST.sha256"; MANIFEST `b0148b498b50...` = PC1/15 |
| LaBraM published weights `labram-base.pth` | `7c50583826af...` = PC1/13 |
| Study template | loads with the pinned SHA-256 `7c321de26a05...`, shape (4, 19) |
| No `s2` folder in `NS_RESULTS` before the first job; afterwards exactly the 90 listed jobs | yes |
| All job IDs parse (`jobs.parse_job_id`) | 90 / 90 |
| First finished job of each model: pool, commit, start weights | attention, `62a949d`, `s1_labram_s0.pt`, both |
| Completeness merge (`merge.py` at `4963f98`, `--study 2`, no scores) | finished 90 / 90, **0 problems** |
| Study 1 `conf_` files in `NS_RESULTS` | unchanged: paths, sizes and modification times equal to the listing made in PC1/22 |
| Archive: `7z t`; 90 folders / 450 files; no `progress.pt` inside | OK |
| Archive: `7z l -p-` (no password) | refused, exit 2 |
| Drive copy hash = local hash | yes |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Received** from `NeuroState_Transfer/stage1/`: `s1_labram_s2_2026-12-06.7z`, 1 part (hash above).

**Sent** to `NeuroState_Transfer/predictions/`, with the **team** password (rule 5a; the password was given in the chat):

| Archive | Parts | Written | Bytes | SHA-256 |
|---|---|---|---|---|
| `pred_PC1_s2conf_2026-12-09.7z` | 1 | 03:42 | 1,049,937 | `2197fbb6678775c566b74ff66cee83107becc0878c67ed6059628205df79a786` |

- **Contents:** the 90 job folders with `results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`; `progress.pt*` left out.
- **Not checked:** nobody confirmed in the Drive web page that the cloud copy finished uploading (1.0 MB).

## Problems and deviations
- **Merge on a staged copy:** Study 2 mode counts any Study 1 job folder as a problem, and `NS_RESULTS` holds both. So the merge read a copy of only the 90 `s2conf_` folders, without `progress.pt*`. The copied files have the same SHA-256s as the originals. The archive was packed from this copy.
- **Merge tool:** it ran from an exported copy of `4963f98` (`NS_WORKSPACE\code\merge_4963f98\`), as the prompt says; the `62a949d` checkout stayed unchanged.

## Questions for the director
none

## Next
- No PC1 prompt is left without a checkpoint. PC1's Study 2 confirmation units are done; the scores open once, with T4, in a later PC4 prompt.
- PC1 waits for the next release.
