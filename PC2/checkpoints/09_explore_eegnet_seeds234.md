# Checkpoint: PC2 / 09_explore_eegnet_seeds234.md

Status: DONE
Date and time: 2026-12-09 00:20 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: `62a949d` (`62a949dd288a06b5516c199418c777c286b813c1`, detached, clean tree) for all jobs; `merge.py` from `4963f98` (head of `claude/zealous-hawking-8ht0u0`) for the completeness merge only
Ops repo commit at start: 5ad927e (units claimed in 800099f)

**Headline:** 180 / 180 jobs done (90 `eegnet`, 90 `hybrid`), completeness merge 0 problems, predictions sent to `predictions/explore_eegnet/`.

## What was done
- Dependencies: PC2/08 DONE; `shared/DECISIONS.md` has the 8 Dec entry "Exploratory EEGNet pair approved".
- **Code:** `62a949d`, clean tree, `train.DEFAULTS['pool']` = `attention`.
- **Separate results folder:** `NS_RESULTS` was set to the new folder `results_explore_eegnet` for this prompt's commands only. It was empty before the first job. The normal `results` folder is unchanged (see *Checks run*).
- **Stage 1:** `eegnet` seeds 2-4 (PC3) and `hybrid` seeds 2-4 (PC1) downloaded and unpacked into `NS_CKPT`; all archives and `.pt` files match.
- **Claimed** the 45 units `xeeg_r{0-2}_f{0-4}_s{2,3,4}`, pushed before the first job.
- **Jobs:** `eegnet`, then `hybrid`; for each model the first `scratch` and `pre` job ran alone and were checked, then the rest ran three side by side. No failures, no resumes.
- **Completeness merge** (no `--scores`) and **upload** of the 180 job folders, encrypted.
- **Rule 14a:** no validation or test number was read, printed or written. The table script uses only status, settings, counts, epoch counters and minutes.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Job folders (not in git) | `NS_WORKSPACE\epilepsy\results_explore_eegnet\conf_<model>_B_r<r>_f<f>_s<k>_<arm>\` | 180 | – |
| Job lists, logs, table script | `NS_WORKSPACE\epilepsy\joblists\*xeeg*` | 90 + 90 jobs | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc2_xeeg_completeness\` | 2 files | – |
| Prediction archive | `NS_WORKSPACE\epilepsy\pred_out\` and Drive | 2,101,569 bytes | `f61ef872a3c8` |

## Numbers that matter

From `run_xeeg_status.log` (wall times), and each job's `results.json` and `progress.pt` (epoch counters). No scores.

| Model | Jobs done / failed | Wall time (first jobs included) | Start - end | Sum of job minutes |
|---|---|---|---|---|
| `eegnet` | 90 / 0 | 49.4 min (2,963 s) | 8 Dec 22:15 - 23:05 | 135.6 |
| `hybrid` | 90 / 0 | 72.6 min (4,355 s) | 8 Dec 23:05 - 9 Dec 00:17 | 200.2 |

- **Every job (180):** `status` done, `cfg.pool` attention, commit `62a949d`, `dirty` false, `resumed` false, machine PC2, RTX 5070.
- **Start weights:** every `pre` job of seed k starts from `s1_<model>_s<k>.pt` of its own model; no `scratch` job has an `init_ckpt`.
- **Pairing:** for all 90 pairs, the `eegnet` and `hybrid` job of the same repeat, fold, seed and arm have the same `counts`, seeds and package record.

| Model | Arm | Jobs | Best epoch | Epochs run | Job minutes | Jobs with best epoch 1 |
|---|---|---|---|---|---|---|
| `eegnet` | scratch | 45 | 1-18 | 9-26 | 0.91-2.66 | 13 |
| `eegnet` | pre | 45 | 1-25 | 13-33 | 1.06-3.24 | 5 |
| `hybrid` | scratch | 45 | 1-19 | 9-27 | 1.41-4.12 | 16 |
| `hybrid` | pre | 45 | 1-20 | 13-28 | 1.86-4.20 | 8 |

### Job table (`eegnet` B)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool | Start checkpoint |
|---|---|---|---|---|---|---|
| `conf_eegnet_B_r0_f0_s2_scratch` | done | 8 / 16 | 1.14 | 1.20 | attention | - |
| `conf_eegnet_B_r0_f0_s2_pre` | done | 7 / 15 | 0.99 | 1.06 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r0_f0_s3_scratch` | done | 13 / 21 | 2.04 | 2.15 | attention | - |
| `conf_eegnet_B_r0_f0_s3_pre` | done | 3 / 13 | 1.23 | 1.31 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r0_f0_s4_scratch` | done | 1 / 9 | 0.98 | 1.09 | attention | - |
| `conf_eegnet_B_r0_f0_s4_pre` | done | 6 / 14 | 1.25 | 1.33 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r0_f1_s2_scratch` | done | 6 / 14 | 1.34 | 1.44 | attention | - |
| `conf_eegnet_B_r0_f1_s2_pre` | done | 2 / 13 | 1.08 | 1.18 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r0_f1_s3_scratch` | done | 1 / 9 | 0.82 | 0.91 | attention | - |
| `conf_eegnet_B_r0_f1_s3_pre` | done | 9 / 17 | 1.50 | 1.61 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r0_f1_s4_scratch` | done | 6 / 14 | 1.37 | 1.47 | attention | - |
| `conf_eegnet_B_r0_f1_s4_pre` | done | 6 / 14 | 1.29 | 1.37 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r0_f2_s2_scratch` | done | 2 / 10 | 0.95 | 1.06 | attention | - |
| `conf_eegnet_B_r0_f2_s2_pre` | done | 16 / 24 | 2.26 | 2.36 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r0_f2_s3_scratch` | done | 2 / 10 | 0.95 | 1.04 | attention | - |
| `conf_eegnet_B_r0_f2_s3_pre` | done | 20 / 28 | 2.73 | 2.83 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r0_f2_s4_scratch` | done | 2 / 10 | 1.17 | 1.25 | attention | - |
| `conf_eegnet_B_r0_f2_s4_pre` | done | 20 / 28 | 2.76 | 2.86 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r0_f3_s2_scratch` | done | 2 / 10 | 1.08 | 1.17 | attention | - |
| `conf_eegnet_B_r0_f3_s2_pre` | done | 10 / 18 | 1.76 | 1.84 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r0_f3_s3_scratch` | done | 15 / 23 | 2.30 | 2.41 | attention | - |
| `conf_eegnet_B_r0_f3_s3_pre` | done | 18 / 26 | 2.46 | 2.56 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r0_f3_s4_scratch` | done | 3 / 11 | 1.07 | 1.18 | attention | - |
| `conf_eegnet_B_r0_f3_s4_pre` | done | 11 / 19 | 1.80 | 1.87 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r0_f4_s2_scratch` | done | 1 / 9 | 1.04 | 1.13 | attention | - |
| `conf_eegnet_B_r0_f4_s2_pre` | done | 6 / 14 | 1.25 | 1.34 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r0_f4_s3_scratch` | done | 1 / 9 | 0.86 | 0.98 | attention | - |
| `conf_eegnet_B_r0_f4_s3_pre` | done | 1 / 13 | 1.17 | 1.25 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r0_f4_s4_scratch` | done | 3 / 11 | 1.06 | 1.17 | attention | - |
| `conf_eegnet_B_r0_f4_s4_pre` | done | 1 / 13 | 1.11 | 1.19 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r1_f0_s2_scratch` | done | 1 / 9 | 0.90 | 0.99 | attention | - |
| `conf_eegnet_B_r1_f0_s2_pre` | done | 2 / 13 | 1.17 | 1.28 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r1_f0_s3_scratch` | done | 6 / 14 | 1.34 | 1.43 | attention | - |
| `conf_eegnet_B_r1_f0_s3_pre` | done | 2 / 13 | 1.20 | 1.28 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r1_f0_s4_scratch` | done | 1 / 9 | 0.84 | 0.95 | attention | - |
| `conf_eegnet_B_r1_f0_s4_pre` | done | 1 / 13 | 1.10 | 1.21 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r1_f1_s2_scratch` | done | 16 / 24 | 2.24 | 2.32 | attention | - |
| `conf_eegnet_B_r1_f1_s2_pre` | done | 4 / 13 | 1.19 | 1.30 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r1_f1_s3_scratch` | done | 5 / 13 | 1.25 | 1.36 | attention | - |
| `conf_eegnet_B_r1_f1_s3_pre` | done | 5 / 13 | 1.07 | 1.19 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r1_f1_s4_scratch` | done | 9 / 17 | 1.66 | 1.74 | attention | - |
| `conf_eegnet_B_r1_f1_s4_pre` | done | 6 / 14 | 1.31 | 1.41 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r1_f2_s2_scratch` | done | 3 / 11 | 1.10 | 1.19 | attention | - |
| `conf_eegnet_B_r1_f2_s2_pre` | done | 6 / 14 | 1.26 | 1.35 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r1_f2_s3_scratch` | done | 5 / 13 | 1.24 | 1.33 | attention | - |
| `conf_eegnet_B_r1_f2_s3_pre` | done | 4 / 13 | 1.16 | 1.25 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r1_f2_s4_scratch` | done | 1 / 9 | 0.89 | 0.99 | attention | - |
| `conf_eegnet_B_r1_f2_s4_pre` | done | 5 / 13 | 1.16 | 1.25 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r1_f3_s2_scratch` | done | 18 / 26 | 2.54 | 2.63 | attention | - |
| `conf_eegnet_B_r1_f3_s2_pre` | done | 2 / 13 | 1.28 | 1.39 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r1_f3_s3_scratch` | done | 9 / 17 | 1.69 | 1.78 | attention | - |
| `conf_eegnet_B_r1_f3_s3_pre` | done | 17 / 25 | 2.26 | 2.34 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r1_f3_s4_scratch` | done | 8 / 16 | 1.62 | 1.71 | attention | - |
| `conf_eegnet_B_r1_f3_s4_pre` | done | 1 / 13 | 1.30 | 1.41 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r1_f4_s2_scratch` | done | 11 / 19 | 1.85 | 1.94 | attention | - |
| `conf_eegnet_B_r1_f4_s2_pre` | done | 6 / 14 | 1.40 | 1.51 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r1_f4_s3_scratch` | done | 17 / 25 | 2.55 | 2.66 | attention | - |
| `conf_eegnet_B_r1_f4_s3_pre` | done | 6 / 14 | 1.32 | 1.40 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r1_f4_s4_scratch` | done | 13 / 21 | 2.16 | 2.28 | attention | - |
| `conf_eegnet_B_r1_f4_s4_pre` | done | 7 / 15 | 1.41 | 1.50 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r2_f0_s2_scratch` | done | 5 / 13 | 1.32 | 1.39 | attention | - |
| `conf_eegnet_B_r2_f0_s2_pre` | done | 25 / 33 | 3.14 | 3.24 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r2_f0_s3_scratch` | done | 13 / 21 | 2.16 | 2.27 | attention | - |
| `conf_eegnet_B_r2_f0_s3_pre` | done | 6 / 14 | 1.40 | 1.51 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r2_f0_s4_scratch` | done | 5 / 13 | 1.32 | 1.41 | attention | - |
| `conf_eegnet_B_r2_f0_s4_pre` | done | 6 / 14 | 1.18 | 1.29 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r2_f1_s2_scratch` | done | 1 / 9 | 0.87 | 0.98 | attention | - |
| `conf_eegnet_B_r2_f1_s2_pre` | done | 8 / 16 | 1.37 | 1.46 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r2_f1_s3_scratch` | done | 1 / 9 | 0.86 | 0.94 | attention | - |
| `conf_eegnet_B_r2_f1_s3_pre` | done | 4 / 13 | 1.08 | 1.19 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r2_f1_s4_scratch` | done | 1 / 9 | 0.85 | 0.96 | attention | - |
| `conf_eegnet_B_r2_f1_s4_pre` | done | 10 / 18 | 1.56 | 1.69 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r2_f2_s2_scratch` | done | 14 / 22 | 2.15 | 2.28 | attention | - |
| `conf_eegnet_B_r2_f2_s2_pre` | done | 13 / 21 | 2.07 | 2.16 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r2_f2_s3_scratch` | done | 4 / 12 | 1.27 | 1.36 | attention | - |
| `conf_eegnet_B_r2_f2_s3_pre` | done | 6 / 14 | 1.36 | 1.47 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r2_f2_s4_scratch` | done | 5 / 13 | 1.27 | 1.37 | attention | - |
| `conf_eegnet_B_r2_f2_s4_pre` | done | 2 / 13 | 1.28 | 1.37 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r2_f3_s2_scratch` | done | 1 / 9 | 0.89 | 1.01 | attention | - |
| `conf_eegnet_B_r2_f3_s2_pre` | done | 13 / 21 | 1.97 | 2.09 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r2_f3_s3_scratch` | done | 2 / 10 | 0.97 | 1.08 | attention | - |
| `conf_eegnet_B_r2_f3_s3_pre` | done | 10 / 18 | 1.65 | 1.78 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r2_f3_s4_scratch` | done | 2 / 10 | 0.98 | 1.09 | attention | - |
| `conf_eegnet_B_r2_f3_s4_pre` | done | 8 / 16 | 1.41 | 1.54 | attention | s1_eegnet_s4.pt |
| `conf_eegnet_B_r2_f4_s2_scratch` | done | 2 / 10 | 0.91 | 1.02 | attention | - |
| `conf_eegnet_B_r2_f4_s2_pre` | done | 6 / 14 | 1.25 | 1.37 | attention | s1_eegnet_s2.pt |
| `conf_eegnet_B_r2_f4_s3_scratch` | done | 1 / 9 | 0.83 | 0.94 | attention | - |
| `conf_eegnet_B_r2_f4_s3_pre` | done | 2 / 13 | 1.14 | 1.26 | attention | s1_eegnet_s3.pt |
| `conf_eegnet_B_r2_f4_s4_scratch` | done | 1 / 9 | 0.82 | 0.93 | attention | - |
| `conf_eegnet_B_r2_f4_s4_pre` | done | 1 / 13 | 1.08 | 1.14 | attention | s1_eegnet_s4.pt |

### Job table (`hybrid` B)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool | Start checkpoint |
|---|---|---|---|---|---|---|
| `conf_hybrid_B_r0_f0_s2_scratch` | done | 4 / 12 | 1.29 | 1.41 | attention | - |
| `conf_hybrid_B_r0_f0_s2_pre` | done | 9 / 17 | 1.75 | 1.86 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r0_f0_s3_scratch` | done | 13 / 21 | 3.09 | 3.27 | attention | - |
| `conf_hybrid_B_r0_f0_s3_pre` | done | 9 / 17 | 2.55 | 2.73 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r0_f0_s4_scratch` | done | 7 / 15 | 2.29 | 2.48 | attention | - |
| `conf_hybrid_B_r0_f0_s4_pre` | done | 12 / 20 | 2.85 | 3.02 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r0_f1_s2_scratch` | done | 2 / 10 | 1.45 | 1.64 | attention | - |
| `conf_hybrid_B_r0_f1_s2_pre` | done | 4 / 13 | 1.93 | 2.12 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r0_f1_s3_scratch` | done | 1 / 9 | 1.32 | 1.50 | attention | - |
| `conf_hybrid_B_r0_f1_s3_pre` | done | 7 / 15 | 2.15 | 2.34 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r0_f1_s4_scratch` | done | 2 / 10 | 1.47 | 1.66 | attention | - |
| `conf_hybrid_B_r0_f1_s4_pre` | done | 6 / 14 | 2.02 | 2.20 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r0_f2_s2_scratch` | done | 1 / 9 | 1.30 | 1.49 | attention | - |
| `conf_hybrid_B_r0_f2_s2_pre` | done | 7 / 15 | 2.12 | 2.31 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r0_f2_s3_scratch` | done | 1 / 9 | 1.31 | 1.50 | attention | - |
| `conf_hybrid_B_r0_f2_s3_pre` | done | 12 / 20 | 2.85 | 3.04 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r0_f2_s4_scratch` | done | 1 / 9 | 1.33 | 1.53 | attention | - |
| `conf_hybrid_B_r0_f2_s4_pre` | done | 8 / 16 | 2.31 | 2.49 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r0_f3_s2_scratch` | done | 2 / 10 | 1.45 | 1.64 | attention | - |
| `conf_hybrid_B_r0_f3_s2_pre` | done | 11 / 19 | 2.71 | 2.90 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r0_f3_s3_scratch` | done | 1 / 9 | 1.32 | 1.52 | attention | - |
| `conf_hybrid_B_r0_f3_s3_pre` | done | 6 / 14 | 2.03 | 2.22 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r0_f3_s4_scratch` | done | 1 / 9 | 1.29 | 1.48 | attention | - |
| `conf_hybrid_B_r0_f3_s4_pre` | done | 9 / 17 | 2.46 | 2.63 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r0_f4_s2_scratch` | done | 5 / 13 | 1.91 | 2.09 | attention | - |
| `conf_hybrid_B_r0_f4_s2_pre` | done | 1 / 13 | 1.90 | 2.08 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r0_f4_s3_scratch` | done | 1 / 9 | 1.32 | 1.51 | attention | - |
| `conf_hybrid_B_r0_f4_s3_pre` | done | 4 / 13 | 1.89 | 2.07 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r0_f4_s4_scratch` | done | 5 / 13 | 1.89 | 2.07 | attention | - |
| `conf_hybrid_B_r0_f4_s4_pre` | done | 4 / 13 | 1.85 | 2.05 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r1_f0_s2_scratch` | done | 2 / 10 | 1.44 | 1.61 | attention | - |
| `conf_hybrid_B_r1_f0_s2_pre` | done | 2 / 13 | 1.87 | 2.05 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r1_f0_s3_scratch` | done | 6 / 14 | 2.06 | 2.23 | attention | - |
| `conf_hybrid_B_r1_f0_s3_pre` | done | 4 / 13 | 1.94 | 2.11 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r1_f0_s4_scratch` | done | 7 / 15 | 2.19 | 2.38 | attention | - |
| `conf_hybrid_B_r1_f0_s4_pre` | done | 2 / 13 | 1.89 | 2.08 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r1_f1_s2_scratch` | done | 8 / 16 | 2.28 | 2.47 | attention | - |
| `conf_hybrid_B_r1_f1_s2_pre` | done | 14 / 22 | 3.16 | 3.36 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r1_f1_s3_scratch` | done | 8 / 16 | 2.32 | 2.49 | attention | - |
| `conf_hybrid_B_r1_f1_s3_pre` | done | 19 / 27 | 3.87 | 4.06 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r1_f1_s4_scratch` | done | 3 / 11 | 1.64 | 1.83 | attention | - |
| `conf_hybrid_B_r1_f1_s4_pre` | done | 5 / 13 | 1.92 | 2.08 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r1_f2_s2_scratch` | done | 5 / 13 | 1.88 | 2.08 | attention | - |
| `conf_hybrid_B_r1_f2_s2_pre` | done | 16 / 24 | 3.45 | 3.65 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r1_f2_s3_scratch` | done | 9 / 17 | 2.46 | 2.66 | attention | - |
| `conf_hybrid_B_r1_f2_s3_pre` | done | 5 / 13 | 1.88 | 2.06 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r1_f2_s4_scratch` | done | 2 / 10 | 1.46 | 1.64 | attention | - |
| `conf_hybrid_B_r1_f2_s4_pre` | done | 6 / 14 | 1.98 | 2.18 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r1_f3_s2_scratch` | done | 1 / 9 | 1.30 | 1.50 | attention | - |
| `conf_hybrid_B_r1_f3_s2_pre` | done | 4 / 13 | 1.88 | 2.05 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r1_f3_s3_scratch` | done | 5 / 13 | 1.91 | 2.10 | attention | - |
| `conf_hybrid_B_r1_f3_s3_pre` | done | 2 / 13 | 1.90 | 2.08 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r1_f3_s4_scratch` | done | 1 / 9 | 1.33 | 1.50 | attention | - |
| `conf_hybrid_B_r1_f3_s4_pre` | done | 1 / 13 | 1.88 | 2.07 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r1_f4_s2_scratch` | done | 9 / 17 | 2.46 | 2.63 | attention | - |
| `conf_hybrid_B_r1_f4_s2_pre` | done | 7 / 15 | 2.21 | 2.39 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r1_f4_s3_scratch` | done | 9 / 17 | 2.46 | 2.63 | attention | - |
| `conf_hybrid_B_r1_f4_s3_pre` | done | 20 / 28 | 4.03 | 4.20 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r1_f4_s4_scratch` | done | 1 / 9 | 1.37 | 1.56 | attention | - |
| `conf_hybrid_B_r1_f4_s4_pre` | done | 6 / 14 | 2.09 | 2.27 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r2_f0_s2_scratch` | done | 5 / 13 | 1.97 | 2.14 | attention | - |
| `conf_hybrid_B_r2_f0_s2_pre` | done | 1 / 13 | 1.92 | 2.11 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r2_f0_s3_scratch` | done | 9 / 17 | 2.45 | 2.64 | attention | - |
| `conf_hybrid_B_r2_f0_s3_pre` | done | 16 / 24 | 3.42 | 3.59 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r2_f0_s4_scratch` | done | 1 / 9 | 1.32 | 1.51 | attention | - |
| `conf_hybrid_B_r2_f0_s4_pre` | done | 8 / 16 | 2.29 | 2.47 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r2_f1_s2_scratch` | done | 1 / 9 | 1.34 | 1.51 | attention | - |
| `conf_hybrid_B_r2_f1_s2_pre` | done | 1 / 13 | 1.87 | 2.05 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r2_f1_s3_scratch` | done | 1 / 9 | 1.33 | 1.52 | attention | - |
| `conf_hybrid_B_r2_f1_s3_pre` | done | 4 / 13 | 1.89 | 2.07 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r2_f1_s4_scratch` | done | 1 / 9 | 1.34 | 1.51 | attention | - |
| `conf_hybrid_B_r2_f1_s4_pre` | done | 1 / 13 | 1.92 | 2.11 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r2_f2_s2_scratch` | done | 19 / 27 | 3.92 | 4.12 | attention | - |
| `conf_hybrid_B_r2_f2_s2_pre` | done | 5 / 13 | 1.95 | 2.15 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r2_f2_s3_scratch` | done | 4 / 12 | 1.78 | 1.98 | attention | - |
| `conf_hybrid_B_r2_f2_s3_pre` | done | 15 / 23 | 3.36 | 3.56 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r2_f2_s4_scratch` | done | 11 / 19 | 2.81 | 2.99 | attention | - |
| `conf_hybrid_B_r2_f2_s4_pre` | done | 8 / 16 | 2.37 | 2.55 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r2_f3_s2_scratch` | done | 1 / 9 | 1.35 | 1.53 | attention | - |
| `conf_hybrid_B_r2_f3_s2_pre` | done | 5 / 13 | 1.89 | 2.06 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r2_f3_s3_scratch` | done | 3 / 11 | 1.62 | 1.81 | attention | - |
| `conf_hybrid_B_r2_f3_s3_pre` | done | 9 / 17 | 2.46 | 2.65 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r2_f3_s4_scratch` | done | 7 / 15 | 2.21 | 2.40 | attention | - |
| `conf_hybrid_B_r2_f3_s4_pre` | done | 8 / 16 | 2.33 | 2.50 | attention | s1_hybrid_s4.pt |
| `conf_hybrid_B_r2_f4_s2_scratch` | done | 1 / 9 | 1.32 | 1.51 | attention | - |
| `conf_hybrid_B_r2_f4_s2_pre` | done | 1 / 13 | 1.88 | 2.07 | attention | s1_hybrid_s2.pt |
| `conf_hybrid_B_r2_f4_s3_scratch` | done | 7 / 15 | 2.16 | 2.35 | attention | - |
| `conf_hybrid_B_r2_f4_s3_pre` | done | 1 / 13 | 1.89 | 2.06 | attention | s1_hybrid_s3.pt |
| `conf_hybrid_B_r2_f4_s4_scratch` | done | 3 / 11 | 1.70 | 1.88 | attention | - |
| `conf_hybrid_B_r2_f4_s4_pre` | done | 1 / 13 | 1.81 | 1.93 | attention | s1_hybrid_s4.pt |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs, aggregate counts and timings only; no patient IDs, no password, no score |
| Tests (`pytest ...`) | not run (no code changed) |
| Commit `62a949d` and clean tree, before and after; pool `attention` | yes |
| Package `--verify` | OK, 5,166 files; MANIFEST `b0148b498b50` = PC1/15 |
| Study template | loads with the pinned SHA-256, shape (4, 19) |
| Stage 1 archives and `.pt` files against PC3/04 and PC1/20 | 6 / 6 archives and 6 / 6 `.pt` match (table below) |
| `results_explore_eegnet` | empty before the first job; afterwards exactly the 180 listed jobs |
| Study 1 / Study 2 folders in `results`, before / after | 220 / 220 entries (156 `scr_`, 60 `s2scr_`, 2 `s1_`, 2 others); fingerprint of all paths, sizes and modification times identical (`66272f6bc1e06530`) |
| First finished jobs of each model | attention, `62a949d`; `pre` from `s1_eegnet_s2.pt` / `s1_hybrid_s2.pt`, `scratch` none |
| Completeness merge (`merge.py` at `4963f98`, no `--scores`) | finished 180 / 180, **0 problems** |
| Archive: `7z t`; contents | OK; 180 job folders, 900 files, no `progress.pt*` |
| Archive with a wrong password, and with none | refused both times (exit 2) |
| Team password | opens PC1's `s1_hybrid_s2` archive; the same one was used for packing |

| Stage 1 file | Archive SHA-256 (first 12) | `.pt` SHA-256 (first 12) |
|---|---|---|
| `s1_eegnet_s2` | `39d19aa340ef` | `29cdb9edd8de` |
| `s1_eegnet_s3` | `f19f9a0e7c6a` | `c2b5634e4699` |
| `s1_eegnet_s4` | `26576d919595` | `ce7641c1fad8` |
| `s1_hybrid_s2` | `b64c49491cb3` | `067588558064` |
| `s1_hybrid_s3` | `4cdf1d09d5b5` | `e6a78c89d45a` |
| `s1_hybrid_s4` | `e23ccd409200` | `664f709a916a` |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Received** from `NeuroState_Transfer/stage1/`: the six stage 1 archives above, 1 part each.

**Sent** to `NeuroState_Transfer/predictions/explore_eegnet/`, with the **team** password (rule 5a; the password was given in the chat):

| Archive | Parts | Written | Bytes | SHA-256 |
|---|---|---|---|---|
| `pred_PC2_xeeg_2026-12-09.7z` | 1 | 9 Dec 00:19 | 2,101,569 | `f61ef872a3c8943a9bc8d913086dec430c246d963a968c47136a6900148a3555` |

- **Contents:** per job `results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`.
- The copy in the Drive folder has the same SHA-256 as the local file. A Drive search after the upload shows the file in the cloud with the same size.

## Problems and deviations
- `merge.py` ran from an exported copy of `4963f98`, so the `62a949d` checkout stayed unchanged.

## Questions for the director
none

## Next
- PC2's part of the EEGNet pair is done; the scores open in PC4/17.
- Next PC2 prompt: `10_study2_confirmation` (released).
