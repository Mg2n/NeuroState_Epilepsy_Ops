# Checkpoint: PC2 / 11_t4_copies.md

Status: DONE
Date and time: 2026-12-10 11:54 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: `ff792f4` (`ff792f486330d10b02a693babd2c3936de7af3fb`, detached, clean tree; the commit recorded in PC4/23 and DECISIONS 10 Dec) for the jobs and the completeness merge
Ops repo commit at start: 4abc6c9 (labels claimed in 508dea2)

**Headline:** 50 / 50 10-channel t4 copies done (25 `shallow` A `scratch`, 25 `hybrid` B `scratch`), completeness merge 0 problems, predictions sent to `predictions/t4/`.

**No validation or T4 number was read, printed or written** (rule 14a). Only status, settings, epoch counters, minutes, patient counts and hashes were read; `threshold_val90` was not opened.

## What was done
- **Dependencies:** PC4/23 DONE; `shared/DECISIONS.md` has the 10 Dec entry "10-channel copies for T4" and the answer to PC4/23 (T4 = 316, commit `ff792f4`, 10-channel template `d8801265960c...`).
- **Commit:** checked out `ff792f4`, clean tree, `train.DEFAULTS['pool']` = `attention`.
- **Inputs, check only:** package `--verify` OK; `load_template10()` accepts the pinned SHA-256 and gives (4, 10) maps. No stage 1 start (both models `scratch`).
- **Claimed** `t4_r0_f{0-4}_s{0-4}` (25 labels) in `PC2/units/claims.md`, pushed before the first job. The job list's `unit` column (`t4_shallow_r0_f<f>_s<k>`, `t4_hybrid_r0_f<f>_s<k>`, 50 units, all PC2) is what the code checks (PC4/23).
- **Job list:** `python -m experiments.epilepsy.jobs --t4-list pc2_t4.csv --machine PC2`: 50 jobs, all machine PC2.
- **Jobs:** the first `hybrid` and first `shallow` job ran alone and were checked, then `run_job --jobs pc2_t4.csv --machine PC2 --parallel 3`. Exit code 0; 50 / 50 done; no failures, no resumes.
- **Completeness merge** (`merge.py --final`, no `--scores`) on a copy holding only the 50 t4 folders without `progress.pt*` (the folders that were sent): **50 / 50, 0 problems.**
- **Sent** that copy as one encrypted archive, tested first.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| t4 job folders (not in git) | `NS_RESULTS\t4_shallow_A_r0_f<f>_s<k>_scratch\`, `t4_hybrid_B_r0_f<f>_s<k>_scratch\` | 50 | – |
| Job list, run script, logs, table script | `NS_WORKSPACE\epilepsy\joblists\*t4*` | 50 jobs | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc2_t4_completeness\` | 2 files | – |
| Prediction archive | `NS_WORKSPACE\epilepsy\pred_out\` and Drive | 577,537 bytes | `8a9e232c8bb6` |

## Numbers that matter

From `run_t4_status.log` (wall time) and each job's `results.json` and `progress.pt` (epoch counters). No scores.

- **Wall time:** 17.3 min (1,036 s), 10 Dec 11:35 - 11:52, both models, first two jobs included.
- **Every job (50):** `status` done, `cfg.pool` attention, commit `ff792f4`, `dirty` false, `resumed` false, machine PC2, RTX 5070, no `init_ckpt`, 10 channels `F7 F3 F4 F8 T3 T4 T5 T6 O1 O2`, `scored_by_job` false.
- **Matching job:** each `t4_<model>_..._scratch` names `conf_<model>_..._scratch`, as PC4/23 defines (50 / 50).
- **Microstate maps:** all 25 `hybrid` jobs use the 10-channel template `d8801265960c...`.
- **Patients per job** (counts only): T4 316 and validation 24 in all 50; fit 135-136 (`shallow`, run A) and 710-711 (`hybrid`, run B); `t4_without_windows` = 1 in all 50 (the Nigeria patient left out, DECISIONS 10 Dec).

| Model | Jobs done / failed | Best epoch | Epochs run | Job minutes | Sum of job minutes |
|---|---|---|---|---|---|
| `shallow` A `scratch` | 25 / 0 | 1-22 | 9-30 | 0.16-0.44 | 7.4 |
| `hybrid` B `scratch` | 25 / 0 | 1-18 | 9-26 | 0.96-2.55 | 34.9 |

### Job table (`hybrid`)
| Job | Status | Best epoch / epochs run | Fit min | Job min |
|---|---|---|---|---|
| `t4_hybrid_B_r0_f0_s0_scratch` | done | 18 / 26 | 2.12 | 2.19 |
| `t4_hybrid_B_r0_f0_s1_scratch` | done | 13 / 21 | 2.01 | 2.11 |
| `t4_hybrid_B_r0_f0_s2_scratch` | done | 8 / 16 | 1.55 | 1.65 |
| `t4_hybrid_B_r0_f0_s3_scratch` | done | 16 / 24 | 2.28 | 2.38 |
| `t4_hybrid_B_r0_f0_s4_scratch` | done | 1 / 9 | 0.88 | 0.97 |
| `t4_hybrid_B_r0_f1_s0_scratch` | done | 1 / 9 | 0.89 | 0.99 |
| `t4_hybrid_B_r0_f1_s1_scratch` | done | 3 / 11 | 1.06 | 1.16 |
| `t4_hybrid_B_r0_f1_s2_scratch` | done | 2 / 10 | 0.98 | 1.06 |
| `t4_hybrid_B_r0_f1_s3_scratch` | done | 1 / 9 | 0.88 | 0.98 |
| `t4_hybrid_B_r0_f1_s4_scratch` | done | 2 / 10 | 0.97 | 1.06 |
| `t4_hybrid_B_r0_f2_s0_scratch` | done | 1 / 9 | 0.88 | 0.96 |
| `t4_hybrid_B_r0_f2_s1_scratch` | done | 2 / 10 | 0.97 | 1.07 |
| `t4_hybrid_B_r0_f2_s2_scratch` | done | 2 / 10 | 0.97 | 1.06 |
| `t4_hybrid_B_r0_f2_s3_scratch` | done | 1 / 9 | 0.89 | 0.98 |
| `t4_hybrid_B_r0_f2_s4_scratch` | done | 5 / 13 | 1.26 | 1.36 |
| `t4_hybrid_B_r0_f3_s0_scratch` | done | 14 / 22 | 2.08 | 2.17 |
| `t4_hybrid_B_r0_f3_s1_scratch` | done | 5 / 13 | 1.26 | 1.36 |
| `t4_hybrid_B_r0_f3_s2_scratch` | done | 18 / 26 | 2.46 | 2.55 |
| `t4_hybrid_B_r0_f3_s3_scratch` | done | 1 / 9 | 0.89 | 0.99 |
| `t4_hybrid_B_r0_f3_s4_scratch` | done | 6 / 14 | 1.34 | 1.43 |
| `t4_hybrid_B_r0_f4_s0_scratch` | done | 3 / 11 | 1.08 | 1.17 |
| `t4_hybrid_B_r0_f4_s1_scratch` | done | 8 / 16 | 1.51 | 1.59 |
| `t4_hybrid_B_r0_f4_s2_scratch` | done | 5 / 13 | 1.26 | 1.33 |
| `t4_hybrid_B_r0_f4_s3_scratch` | done | 3 / 11 | 1.08 | 1.18 |
| `t4_hybrid_B_r0_f4_s4_scratch` | done | 2 / 10 | 1.01 | 1.17 |

### Job table (`shallow`)
| Job | Status | Best epoch / epochs run | Fit min | Job min |
|---|---|---|---|---|
| `t4_shallow_A_r0_f0_s0_scratch` | done | 5 / 13 | 0.12 | 0.16 |
| `t4_shallow_A_r0_f0_s1_scratch` | done | 6 / 14 | 0.19 | 0.29 |
| `t4_shallow_A_r0_f0_s2_scratch` | done | 5 / 13 | 0.19 | 0.26 |
| `t4_shallow_A_r0_f0_s3_scratch` | done | 13 / 21 | 0.31 | 0.39 |
| `t4_shallow_A_r0_f0_s4_scratch` | done | 9 / 17 | 0.28 | 0.35 |
| `t4_shallow_A_r0_f1_s0_scratch` | done | 10 / 18 | 0.25 | 0.31 |
| `t4_shallow_A_r0_f1_s1_scratch` | done | 8 / 16 | 0.23 | 0.30 |
| `t4_shallow_A_r0_f1_s2_scratch` | done | 4 / 12 | 0.13 | 0.25 |
| `t4_shallow_A_r0_f1_s3_scratch` | done | 3 / 11 | 0.16 | 0.23 |
| `t4_shallow_A_r0_f1_s4_scratch` | done | 1 / 9 | 0.14 | 0.21 |
| `t4_shallow_A_r0_f2_s0_scratch` | done | 11 / 19 | 0.25 | 0.39 |
| `t4_shallow_A_r0_f2_s1_scratch` | done | 15 / 23 | 0.33 | 0.38 |
| `t4_shallow_A_r0_f2_s2_scratch` | done | 10 / 18 | 0.28 | 0.36 |
| `t4_shallow_A_r0_f2_s3_scratch` | done | 5 / 13 | 0.17 | 0.29 |
| `t4_shallow_A_r0_f2_s4_scratch` | done | 2 / 10 | 0.18 | 0.27 |
| `t4_shallow_A_r0_f3_s0_scratch` | done | 11 / 19 | 0.25 | 0.30 |
| `t4_shallow_A_r0_f3_s1_scratch` | done | 20 / 28 | 0.36 | 0.44 |
| `t4_shallow_A_r0_f3_s2_scratch` | done | 4 / 12 | 0.20 | 0.34 |
| `t4_shallow_A_r0_f3_s3_scratch` | done | 22 / 30 | 0.37 | 0.42 |
| `t4_shallow_A_r0_f3_s4_scratch` | done | 4 / 12 | 0.13 | 0.26 |
| `t4_shallow_A_r0_f4_s0_scratch` | done | 11 / 19 | 0.24 | 0.30 |
| `t4_shallow_A_r0_f4_s1_scratch` | done | 5 / 13 | 0.19 | 0.25 |
| `t4_shallow_A_r0_f4_s2_scratch` | done | 5 / 13 | 0.14 | 0.23 |
| `t4_shallow_A_r0_f4_s3_scratch` | done | 7 / 15 | 0.19 | 0.25 |
| `t4_shallow_A_r0_f4_s4_scratch` | done | 2 / 10 | 0.15 | 0.22 |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs, aggregate counts and timings only; no patient IDs, no password, no score |
| Tests (`pytest ...`) | not run (no code changed) |
| Commit `ff792f4` and clean tree, before and after; pool `attention` | yes |
| Package `--verify` | "verify OK: 5166 files match MANIFEST.sha256"; MANIFEST `b0148b498b50`, split lock `576f979556c2` = PC4/23 |
| 10-channel template | `load_template10()` OK, (4, 10), `TEMPLATE10_SHA256` `d8801265960c` = PC4/23 |
| First finished job of each model | done, attention, `ff792f4`, 10 channels, no start checkpoint, matching `conf_` job; `hybrid` maps `d8801265960c` |
| t4 folders | none before; afterwards exactly the 50 listed jobs |
| Older folders in `results` (all but `t4_` and `s2conf_`) | unchanged: fingerprint of paths, sizes and modification times `66272f6bc1e06530`, as in PC2/09 and PC2/10; the 60 `s2conf_` folders still there |
| Completeness merge (`--final`, no `--scores`) on the 50 folders that were sent | finished 50 / 50, **0 problems** |
| Archive: `7z t`; contents | OK; 50 job folders, 200 files (`results.json`, `oof_predictions.csv`, `val_predictions.csv`, `log.txt`), no `progress.pt*` |
| Archive with a wrong password, and with none | refused both times (exit 2) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Sent** to `NeuroState_Transfer/predictions/t4/` (folder already made by PC1), with the **team** password (rule 5a; the password was given in the chat):

| Archive | Parts | Written | Bytes | SHA-256 |
|---|---|---|---|---|
| `pred_PC2_t4_2026-12-10.7z` | 1 | 10 Dec 11:53 | 577,537 | `8a9e232c8bb6d25206495c439b1d4c3a178a09225b04aae989b5269b1c56ae6a` |

- The copy in the Drive folder has the same SHA-256 as the local file. A Drive search after the upload shows the file in the cloud with the same size.

## Problems and deviations
- The completeness merge ran only on the copy of the 50 t4 folders, as in PC1/25: the whole `NS_RESULTS` folder also holds PC2's older folders, which a t4 merge lists as problems.
- The NeuroState_V2 checkout is left at `ff792f4` (it was at `62a949d`).

## Questions for the director
none

## Next
- No PC2 prompt is left without a checkpoint. PC4/24 (Level 0 t4 + gather without scores), then PC4/25 opens T4 once.
- PC2 waits for the next release.
