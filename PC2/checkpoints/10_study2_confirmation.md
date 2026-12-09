# Checkpoint: PC2 / 10_study2_confirmation.md

Status: DONE
Date and time: 2026-12-09 03:04 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: `62a949d` (`62a949dd288a06b5516c199418c777c286b813c1`, detached, clean tree) for all jobs; `merge.py` from `4963f98` (head of `claude/zealous-hawking-8ht0u0`, Study 2 mode) for the completeness merge only
Ops repo commit at start: 162584c (units claimed in fadb7a6)

**Headline:** PC2's Study 2 confirmation units are complete: 60 / 60 jobs done (30 units, seeds 3-4), completeness merge 0 problems, predictions sent.

## What was done
- Dependencies: PC2/09 DONE; PC4/18 DONE; `shared/DECISIONS.md` has "Study 2 screening choice": run A, arm `pre`.
- **Code:** `62a949d`, clean tree, `train.DEFAULTS['pool']` = `attention`. Normal results folder (`NS_RESULTS`).
- **Stage 1:** `s1_labram_s3` and `s1_labram_s4` (PC5) downloaded and unpacked into `NS_CKPT`; hashes match PC5/03. Seeds 0-2 are not used by these jobs.
- **Claimed** the 30 units `s2conf_r{0-2}_f{0-4}_s{3,4}`, pushed before the first job. No other PC had claimed them.
- **Jobs:** `s2conf_<model>_A_r<r>_f<f>_s<k>_pre`, `labram` and `labram_ms`, one job at a time. The first job of each model was checked before the rest started. No failures, no resumes.
- **Completeness merge** in Study 2 mode and **upload** of the 60 job folders, encrypted.
- **Rule 14a:** no validation or test number was read, printed or written. The table script uses only status, settings, counts, epoch counters and minutes.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Stage 1 checkpoints received | `NS_CKPT\s1_labram_s3.pt`, `s1_labram_s4.pt` | 2 | `08653fa56faf`, `917163a94b41` |
| Job folders (not in git) | `NS_RESULTS\s2conf_<model>_A_r<r>_f<f>_s<k>_pre\` | 60 | – |
| Job list, logs, table script | `NS_WORKSPACE\epilepsy\joblists\*s2conf*` | 60 jobs | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc2_s2conf_completeness\` | 2 files | – |
| Prediction archive | `NS_WORKSPACE\epilepsy\pred_out\` and Drive | 705,969 bytes | `162b09df9d6c` |

## Numbers that matter

From `run_s2conf_status.log` (wall time), and each job's `results.json` and `progress.pt` (epoch counters). No scores.

- **Wall time:** 108.8 min (6,529 s), 9 Dec 01:14 - 03:03, both models together (they alternate within each unit).
- **Every job (60):** `status` done, `cfg.pool` attention, commit `62a949d`, `dirty` false, `resumed` false, machine PC2, RTX 5070.
- **Start weights:** every job of seed k, for both models, starts from `s1_labram_s<k>.pt`.
- **Pairing:** for all 30 units, the `labram` and `labram_ms` jobs have the same `counts`, seeds, package record and split lock.

| Model | Jobs done / failed | Best epoch | Epochs run | Job minutes | Sum of job minutes | Jobs with best epoch 1 |
|---|---|---|---|---|---|---|
| `labram` | 30 / 0 | 1-18 | 13-26 | 0.87-1.65 | 36.1 | 1 |
| `labram_ms` | 30 / 0 | 1-40 | 13-45 | 1.64-4.75 | 72.3 | 2 |

### Job table (`labram`, run A, `pre`)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool | Start checkpoint |
|---|---|---|---|---|---|---|
| `s2conf_labram_A_r0_f0_s3_pre` | done | 10 / 18 | 1.01 | 1.23 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r0_f1_s3_pre` | done | 6 / 14 | 0.75 | 0.97 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r0_f2_s3_pre` | done | 6 / 14 | 0.72 | 0.93 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r0_f3_s3_pre` | done | 11 / 19 | 1.01 | 1.23 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r0_f4_s3_pre` | done | 3 / 13 | 0.66 | 0.88 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r1_f0_s3_pre` | done | 8 / 16 | 0.85 | 1.06 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r1_f1_s3_pre` | done | 5 / 13 | 0.67 | 0.88 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r1_f2_s3_pre` | done | 9 / 17 | 0.91 | 1.12 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r1_f3_s3_pre` | done | 14 / 22 | 1.22 | 1.43 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r1_f4_s3_pre` | done | 12 / 20 | 1.09 | 1.31 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r2_f0_s3_pre` | done | 11 / 19 | 1.03 | 1.25 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r2_f1_s3_pre` | done | 9 / 17 | 0.92 | 1.13 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r2_f2_s3_pre` | done | 2 / 13 | 0.66 | 0.87 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r2_f3_s3_pre` | done | 18 / 26 | 1.44 | 1.65 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r2_f4_s3_pre` | done | 17 / 25 | 1.40 | 1.61 | attention | s1_labram_s3.pt |
| `s2conf_labram_A_r0_f0_s4_pre` | done | 14 / 22 | 1.22 | 1.44 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r0_f1_s4_pre` | done | 13 / 21 | 1.16 | 1.37 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r0_f2_s4_pre` | done | 15 / 23 | 1.29 | 1.52 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r0_f3_s4_pre` | done | 16 / 24 | 1.35 | 1.58 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r0_f4_s4_pre` | done | 14 / 22 | 1.22 | 1.44 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r1_f0_s4_pre` | done | 6 / 14 | 0.74 | 0.97 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r1_f1_s4_pre` | done | 12 / 20 | 1.13 | 1.35 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r1_f2_s4_pre` | done | 6 / 14 | 0.72 | 0.94 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r1_f3_s4_pre` | done | 3 / 13 | 0.66 | 0.88 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r1_f4_s4_pre` | done | 17 / 25 | 1.39 | 1.61 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r2_f0_s4_pre` | done | 16 / 24 | 1.33 | 1.54 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r2_f1_s4_pre` | done | 6 / 14 | 0.73 | 0.94 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r2_f2_s4_pre` | done | 8 / 16 | 0.85 | 1.07 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r2_f3_s4_pre` | done | 7 / 15 | 0.77 | 0.99 | attention | s1_labram_s4.pt |
| `s2conf_labram_A_r2_f4_s4_pre` | done | 1 / 13 | 0.66 | 0.88 | attention | s1_labram_s4.pt |

### Job table (`labram_ms`, run A, `pre`)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool | Start checkpoint |
|---|---|---|---|---|---|---|
| `s2conf_labram_ms_A_r0_f0_s3_pre` | done | 40 / 45 | 4.27 | 4.75 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r0_f1_s3_pre` | done | 17 / 25 | 2.35 | 2.82 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r0_f2_s3_pre` | done | 13 / 21 | 1.91 | 2.38 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r0_f3_s3_pre` | done | 11 / 19 | 1.71 | 2.18 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r0_f4_s3_pre` | done | 17 / 25 | 2.33 | 2.81 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r1_f0_s3_pre` | done | 23 / 31 | 2.93 | 3.40 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r1_f1_s3_pre` | done | 5 / 13 | 1.18 | 1.66 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r1_f2_s3_pre` | done | 6 / 14 | 1.27 | 1.74 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r1_f3_s3_pre` | done | 6 / 14 | 1.28 | 1.75 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r1_f4_s3_pre` | done | 6 / 14 | 1.27 | 1.75 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r2_f0_s3_pre` | done | 9 / 17 | 1.56 | 2.03 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r2_f1_s3_pre` | done | 11 / 19 | 1.76 | 2.23 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r2_f2_s3_pre` | done | 16 / 24 | 2.21 | 2.69 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r2_f3_s3_pre` | done | 15 / 23 | 2.08 | 2.55 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r2_f4_s3_pre` | done | 10 / 18 | 1.66 | 2.13 | attention | s1_labram_s3.pt |
| `s2conf_labram_ms_A_r0_f0_s4_pre` | done | 14 / 22 | 2.05 | 2.52 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r0_f1_s4_pre` | done | 11 / 19 | 1.77 | 2.23 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r0_f2_s4_pre` | done | 1 / 13 | 1.51 | 2.05 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r0_f3_s4_pre` | done | 12 / 20 | 1.88 | 2.38 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r0_f4_s4_pre` | done | 15 / 23 | 2.21 | 2.71 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r1_f0_s4_pre` | done | 24 / 32 | 3.17 | 3.68 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r1_f1_s4_pre` | done | 15 / 23 | 2.19 | 2.67 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r1_f2_s4_pre` | done | 6 / 14 | 1.26 | 1.73 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r1_f3_s4_pre` | done | 17 / 25 | 2.32 | 2.80 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r1_f4_s4_pre` | done | 1 / 13 | 1.17 | 1.64 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r2_f0_s4_pre` | done | 8 / 16 | 1.46 | 1.92 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r2_f1_s4_pre` | done | 6 / 14 | 1.27 | 1.75 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r2_f2_s4_pre` | done | 13 / 21 | 1.92 | 2.40 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r2_f3_s4_pre` | done | 15 / 23 | 2.06 | 2.54 | attention | s1_labram_s4.pt |
| `s2conf_labram_ms_A_r2_f4_s4_pre` | done | 13 / 21 | 1.94 | 2.41 | attention | s1_labram_s4.pt |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs, aggregate counts and timings only; no patient IDs, no password, no score |
| Tests (`pytest ...`) | not run (no code changed) |
| Commit `62a949d` and clean tree, before and after; pool `attention` | yes |
| Package `--verify` | OK, 5,166 files; MANIFEST `b0148b498b50` = PC1/15 |
| LaBraM published weights | `7c50583826af` = PC5/03 |
| Study template | loads with the pinned SHA-256 `7c321de26a05`, shape (4, 19) |
| `s1_labram_s3`: archive, `.pt` | `c90eb6d6d6c4`, `08653fa56faf` = PC5/03 |
| `s1_labram_s4`: archive, `.pt` | `b192123e2475`, `917163a94b41` = PC5/03 |
| First finished job of each model | attention, `62a949d`, start weights `s1_labram_s3.pt` |
| Job folders | no `s2conf_` folder before; afterwards exactly the 60 listed jobs |
| The 220 older entries in `results` | unchanged (fingerprint of paths, sizes and modification times `66272f6bc1e06530`, before and after) |
| Completeness merge (`--study 2`, no scores) on the 60 folders that were sent | finished 60 / 60, **0 problems** |
| Archive: `7z t`; contents | OK; 60 job folders, 300 files, no `progress.pt*` |
| Archive with a wrong password, and with none | refused both times (exit 2) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Received** from `NeuroState_Transfer/stage1/`: `s1_labram_s3_2026-12-05.7z` and `s1_labram_s4_2026-12-05.7z`, 1 part each (hashes above).

**Sent** to `NeuroState_Transfer/predictions/`, with the **team** password (rule 5a; the password was given in the chat):

| Archive | Parts | Written | Bytes | SHA-256 |
|---|---|---|---|---|
| `pred_PC2_s2conf_2026-12-09.7z` | 1 | 9 Dec 03:04 | 705,969 | `162b09df9d6c129841dede2bb1e43279c3647ddc7463849df76d1d02dcc7bca0` |

- **Contents:** per job `results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`.
- The copy in the Drive folder has the same SHA-256 as the local file. A Drive search after the upload shows the file in the cloud with the same size.

## Problems and deviations
- **The merge ran twice.** On the whole `results` folder, Study 2 mode found 60 / 60 jobs and listed 218 problems, all about other folders kept there: 158 Study 1 folders (156 `scr_`, 2 `s1_`; check `study`) and the 60 `s2scr_` folders (check `unexpected`, not in this job list). None is about an `s2conf_` job. The second run, on a copy holding only the 60 `s2conf_` folders without `progress.pt*`, gave 0 problems.

## Questions for the director
none

## Next
- PC2's Study 2 confirmation part is done. The scores stay closed until all 75 units are done (PC1/23 has seeds 0-2).
- No PC2 prompt is left without a checkpoint; PC2 waits for the next release.
