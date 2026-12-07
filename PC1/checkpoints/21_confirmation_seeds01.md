# Checkpoint: PC1 / 21_confirmation_seeds01

Status: DONE
Date and time: 2026-12-07 22:05
Machine: PC1 (RTX 5070, 12 GB)
Who ran it: Mohammed
NeuroState_V2 commit used: 62a949dd288a06b5516c199418c777c286b813c1 (detached at the head of `claude/zealous-hawking-8ht0u0`)
Ops repo commit at start: 6daee38 (units claimed in ba33eb8)

## What was done
- Dependencies: PC1/20 DONE; `shared/DECISIONS.md` has the 7 Dec entry "Study 1 screening choice".
- Checked out `62a949d`: clean tree, `train.DEFAULTS['pool']` = `attention`.
- **Stage 1 for seeds 0-1:**
  - downloaded `stage1/s1_shallow_s1_2026-12-06.7z` (PC3) and `stage1/s1_labram_s1_2026-12-06.7z` (PC2) and unpacked them into `NS_CKPT`;
  - every archive and all six `.pt` files match the trainers' checkpoints.
- **Inputs (check only):** package `--verify` OK, and the study template loads with the pinned SHA-256.
- **Claimed** the 30 units `conf_r{0-2}_f{0-4}_s{0,1}` in `PC1/units/claims.md` (ops `ba33eb8`), pushed before the first job. No other PC had a `conf_` claim.
- **Jobs:** 180 `conf_` jobs, run level by level over all 30 units:
  - level 1 `shallow` A and level 2 `hybrid` B with `--parallel 2`;
  - level 3 `labram` A alone (`--parallel 1`).
  - All 180 are done: no failures, no resumes.
- Checked the first finished jobs (`conf_shallow_A_r0_f0_s0_{scratch,pre}`): `cfg.pool` = `attention`, commit `62a949d`, `pre` starts from `s1_shallow_s0.pt`.
- After each level: packed its 60 job folders (without `progress.pt*`) as an encrypted archive, tested it and copied it to `NeuroState_Transfer/predictions/`.
- **Completeness merge** (no `--scores`) of the 180: 180 / 180 finished, 0 problems.
- **Rule 14a:** no validation or test number was read, printed or written. The scripts read only status, epoch counters, minutes and settings.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Stage 1 seed 1 checkpoints received | `NS_CKPT\s1_shallow_s1.pt`, `NS_CKPT\s1_labram_s1.pt` | 139,797 / 23,348,009 bytes | `075f240421ba` / `66d786c0147b` |
| Job lists | `NS_WORKSPACE\epilepsy\joblists\pc1_conf_L{1,2,3}_s01.csv`, `pc1_conf_s01_all.csv` | 60 + 60 + 60 = 180 jobs | – |
| Job folders (not in git) | `NS_RESULTS\conf_<model>_<run>_r<r>_f<f>_s<k>_<arm>\` | 180 | – |
| Logs | `NS_WORKSPACE\epilepsy\logs\pc1_conf_L{1,2,3}_s01.log`, `pc1_conf_L{1,2,3}_table*.md`, `pc1_conf_s01_merge.log` | – | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc1_conf_s01_completeness\` (staged copy: `merge\stage_pc1_conf_s01\`) | 2 files | – |
| Prediction archives | `NS_WORKSPACE\epilepsy\pred_out\` and Drive | 3 | see *Transferred* |

## Numbers that matter

From the job `results.json` and `progress.pt` (epoch counters), and the run logs. No scores.

**Units:** seeds 0-1 × repeats 0-2 × folds 0-4 = 30 units, 6 jobs each. Network seed = 100 r + f + 1000 k (recorded in `seeds`).

**Every job:** `status` done, `cfg.pool` attention, commit `62a949d`, `dirty` false, `resumed` false, machine PC1, RTX 5070.

**Start weights:**
- Every `pre` job of seed k starts from stage 1 seed k of its model (`cfg.init_ckpt` = `s1_<model>_s<k>.pt`). The table script asserts this for all 90 `pre` jobs.
- No `scratch` job has an `init_ckpt`.

| Level | Model, run | Jobs done | Wall time | Job minutes (sum) | Longest job |
|---|---|---|---|---|---|
| 1 | `shallow` A | 60 / 60 | 16.7 min (18:03-18:20) | 28.6 | 0.83 min |
| 2 | `hybrid` B | 60 / 60 | 112.3 min (18:20-20:12) | 211.9 | 7.65 min |
| 3 | `labram` A | 60 / 60 | 98.4 min (20:12-21:51) | 98.0 | 2.79 min |
| **All** | | **180 / 180** | **227.4 min** | 338.5 | |

Epoch ranges per level and arm (30 jobs each; max 40 epochs, patience 8):

| Level | Arm | Best epoch | Epochs run | Job minutes |
|---|---|---|---|---|
| 1 | scratch | 1-23 | 9-31 | 0.35-0.80 |
| 1 | pre | 1-32 | 13-40 | 0.37-0.83 |
| 2 | scratch | 1-11 | 9-19 | 2.43-4.82 |
| 2 | pre | 1-23 | 13-31 | 2.81-7.65 |
| 3 | scratch | 1-24 | 13-32 | 1.16-2.70 |
| 3 | pre | 1-25 | 13-33 | 1.17-2.79 |

### Job table: level 1 (`shallow` A)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool | Start checkpoint |
|---|---|---|---|---|---|---|
| `conf_shallow_A_r0_f0_s0_scratch` | done | 11 / 19 | 0.66 | 0.80 | attention | - |
| `conf_shallow_A_r0_f0_s0_pre` | done | 3 / 13 | 0.56 | 0.73 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r0_f1_s0_scratch` | done | 6 / 14 | 0.30 | 0.46 | attention | - |
| `conf_shallow_A_r0_f1_s0_pre` | done | 1 / 13 | 0.28 | 0.43 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r0_f2_s0_scratch` | done | 4 / 12 | 0.27 | 0.41 | attention | - |
| `conf_shallow_A_r0_f2_s0_pre` | done | 2 / 13 | 0.27 | 0.41 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r0_f3_s0_scratch` | done | 2 / 10 | 0.23 | 0.38 | attention | - |
| `conf_shallow_A_r0_f3_s0_pre` | done | 4 / 13 | 0.27 | 0.41 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r0_f4_s0_scratch` | done | 6 / 14 | 0.29 | 0.44 | attention | - |
| `conf_shallow_A_r0_f4_s0_pre` | done | 23 / 31 | 0.56 | 0.71 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r1_f0_s0_scratch` | done | 1 / 9 | 0.22 | 0.35 | attention | - |
| `conf_shallow_A_r1_f0_s0_pre` | done | 2 / 13 | 0.27 | 0.41 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r1_f1_s0_scratch` | done | 23 / 31 | 0.55 | 0.69 | attention | - |
| `conf_shallow_A_r1_f1_s0_pre` | done | 16 / 24 | 0.42 | 0.56 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r1_f2_s0_scratch` | done | 5 / 13 | 0.26 | 0.40 | attention | - |
| `conf_shallow_A_r1_f2_s0_pre` | done | 10 / 18 | 0.34 | 0.49 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r1_f3_s0_scratch` | done | 17 / 25 | 0.47 | 0.61 | attention | - |
| `conf_shallow_A_r1_f3_s0_pre` | done | 4 / 13 | 0.27 | 0.39 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r1_f4_s0_scratch` | done | 14 / 22 | 0.41 | 0.56 | attention | - |
| `conf_shallow_A_r1_f4_s0_pre` | done | 5 / 13 | 0.27 | 0.42 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r2_f0_s0_scratch` | done | 2 / 10 | 0.24 | 0.38 | attention | - |
| `conf_shallow_A_r2_f0_s0_pre` | done | 3 / 13 | 0.28 | 0.41 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r2_f1_s0_scratch` | done | 3 / 11 | 0.23 | 0.38 | attention | - |
| `conf_shallow_A_r2_f1_s0_pre` | done | 1 / 13 | 0.27 | 0.40 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r2_f2_s0_scratch` | done | 22 / 30 | 0.54 | 0.69 | attention | - |
| `conf_shallow_A_r2_f2_s0_pre` | done | 29 / 37 | 0.65 | 0.78 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r2_f3_s0_scratch` | done | 4 / 12 | 0.24 | 0.39 | attention | - |
| `conf_shallow_A_r2_f3_s0_pre` | done | 4 / 13 | 0.26 | 0.39 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r2_f4_s0_scratch` | done | 2 / 10 | 0.22 | 0.36 | attention | - |
| `conf_shallow_A_r2_f4_s0_pre` | done | 6 / 14 | 0.27 | 0.41 | attention | s1_shallow_s0.pt |
| `conf_shallow_A_r0_f0_s1_scratch` | done | 7 / 15 | 0.29 | 0.43 | attention | - |
| `conf_shallow_A_r0_f0_s1_pre` | done | 1 / 13 | 0.26 | 0.39 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r0_f1_s1_scratch` | done | 3 / 11 | 0.24 | 0.39 | attention | - |
| `conf_shallow_A_r0_f1_s1_pre` | done | 5 / 13 | 0.29 | 0.42 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r0_f2_s1_scratch` | done | 7 / 15 | 0.29 | 0.43 | attention | - |
| `conf_shallow_A_r0_f2_s1_pre` | done | 1 / 13 | 0.26 | 0.39 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r0_f3_s1_scratch` | done | 11 / 19 | 0.36 | 0.51 | attention | - |
| `conf_shallow_A_r0_f3_s1_pre` | done | 5 / 13 | 0.27 | 0.41 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r0_f4_s1_scratch` | done | 9 / 17 | 0.33 | 0.47 | attention | - |
| `conf_shallow_A_r0_f4_s1_pre` | done | 32 / 40 | 0.69 | 0.83 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r1_f0_s1_scratch` | done | 4 / 12 | 0.26 | 0.40 | attention | - |
| `conf_shallow_A_r1_f0_s1_pre` | done | 3 / 13 | 0.26 | 0.44 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r1_f1_s1_scratch` | done | 19 / 27 | 0.56 | 0.75 | attention | - |
| `conf_shallow_A_r1_f1_s1_pre` | done | 5 / 13 | 0.34 | 0.49 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r1_f2_s1_scratch` | done | 2 / 10 | 0.23 | 0.38 | attention | - |
| `conf_shallow_A_r1_f2_s1_pre` | done | 7 / 15 | 0.30 | 0.46 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r1_f3_s1_scratch` | done | 2 / 10 | 0.23 | 0.37 | attention | - |
| `conf_shallow_A_r1_f3_s1_pre` | done | 6 / 14 | 0.29 | 0.43 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r1_f4_s1_scratch` | done | 5 / 13 | 0.27 | 0.40 | attention | - |
| `conf_shallow_A_r1_f4_s1_pre` | done | 11 / 19 | 0.35 | 0.50 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r2_f0_s1_scratch` | done | 10 / 18 | 0.35 | 0.48 | attention | - |
| `conf_shallow_A_r2_f0_s1_pre` | done | 4 / 13 | 0.27 | 0.42 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r2_f1_s1_scratch` | done | 13 / 21 | 0.41 | 0.55 | attention | - |
| `conf_shallow_A_r2_f1_s1_pre` | done | 2 / 13 | 0.26 | 0.42 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r2_f2_s1_scratch` | done | 18 / 26 | 0.48 | 0.62 | attention | - |
| `conf_shallow_A_r2_f2_s1_pre` | done | 16 / 24 | 0.42 | 0.58 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r2_f3_s1_scratch` | done | 7 / 15 | 0.30 | 0.44 | attention | - |
| `conf_shallow_A_r2_f3_s1_pre` | done | 5 / 13 | 0.26 | 0.40 | attention | s1_shallow_s1.pt |
| `conf_shallow_A_r2_f4_s1_scratch` | done | 2 / 10 | 0.22 | 0.35 | attention | - |
| `conf_shallow_A_r2_f4_s1_pre` | done | 1 / 13 | 0.25 | 0.37 | attention | s1_shallow_s1.pt |

### Job table: level 2 (`hybrid` B)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool | Start checkpoint |
|---|---|---|---|---|---|---|
| `conf_hybrid_B_r0_f0_s0_scratch` | done | 8 / 16 | 3.93 | 4.24 | attention | - |
| `conf_hybrid_B_r0_f0_s0_pre` | done | 9 / 17 | 4.18 | 4.42 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r0_f1_s0_scratch` | done | 1 / 9 | 2.26 | 2.52 | attention | - |
| `conf_hybrid_B_r0_f1_s0_pre` | done | 6 / 14 | 3.47 | 3.73 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r0_f2_s0_scratch` | done | 4 / 12 | 2.88 | 3.09 | attention | - |
| `conf_hybrid_B_r0_f2_s0_pre` | done | 7 / 15 | 3.36 | 3.58 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r0_f3_s0_scratch` | done | 5 / 13 | 3.06 | 3.28 | attention | - |
| `conf_hybrid_B_r0_f3_s0_pre` | done | 18 / 26 | 5.96 | 6.17 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r0_f4_s0_scratch` | done | 2 / 10 | 2.48 | 2.73 | attention | - |
| `conf_hybrid_B_r0_f4_s0_pre` | done | 4 / 13 | 3.17 | 3.42 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r1_f0_s0_scratch` | done | 2 / 10 | 2.47 | 2.68 | attention | - |
| `conf_hybrid_B_r1_f0_s0_pre` | done | 4 / 13 | 2.89 | 3.10 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r1_f1_s0_scratch` | done | 11 / 19 | 4.37 | 4.59 | attention | - |
| `conf_hybrid_B_r1_f1_s0_pre` | done | 7 / 15 | 3.36 | 3.58 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r1_f2_s0_scratch` | done | 3 / 11 | 2.60 | 2.81 | attention | - |
| `conf_hybrid_B_r1_f2_s0_pre` | done | 9 / 17 | 3.87 | 4.07 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r1_f3_s0_scratch` | done | 1 / 9 | 2.22 | 2.47 | attention | - |
| `conf_hybrid_B_r1_f3_s0_pre` | done | 1 / 13 | 2.98 | 3.19 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r1_f4_s0_scratch` | done | 3 / 11 | 2.67 | 2.88 | attention | - |
| `conf_hybrid_B_r1_f4_s0_pre` | done | 4 / 13 | 2.99 | 3.21 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r2_f0_s0_scratch` | done | 1 / 9 | 2.20 | 2.43 | attention | - |
| `conf_hybrid_B_r2_f0_s0_pre` | done | 4 / 13 | 3.02 | 3.21 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r2_f1_s0_scratch` | done | 1 / 9 | 2.26 | 2.50 | attention | - |
| `conf_hybrid_B_r2_f1_s0_pre` | done | 1 / 13 | 3.19 | 3.48 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r2_f2_s0_scratch` | done | 9 / 17 | 4.13 | 4.39 | attention | - |
| `conf_hybrid_B_r2_f2_s0_pre` | done | 2 / 13 | 3.14 | 3.41 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r2_f3_s0_scratch` | done | 2 / 10 | 2.49 | 2.73 | attention | - |
| `conf_hybrid_B_r2_f3_s0_pre` | done | 1 / 13 | 3.17 | 3.42 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r2_f4_s0_scratch` | done | 3 / 11 | 2.80 | 3.11 | attention | - |
| `conf_hybrid_B_r2_f4_s0_pre` | done | 2 / 13 | 3.21 | 3.51 | attention | s1_hybrid_s0.pt |
| `conf_hybrid_B_r0_f0_s1_scratch` | done | 6 / 14 | 3.52 | 3.74 | attention | - |
| `conf_hybrid_B_r0_f0_s1_pre` | done | 6 / 14 | 3.42 | 3.68 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r0_f1_s1_scratch` | done | 1 / 9 | 2.34 | 2.63 | attention | - |
| `conf_hybrid_B_r0_f1_s1_pre` | done | 1 / 13 | 3.16 | 3.38 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r0_f2_s1_scratch` | done | 1 / 9 | 2.31 | 2.53 | attention | - |
| `conf_hybrid_B_r0_f2_s1_pre` | done | 1 / 13 | 3.17 | 3.37 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r0_f3_s1_scratch` | done | 3 / 11 | 2.80 | 3.05 | attention | - |
| `conf_hybrid_B_r0_f3_s1_pre` | done | 7 / 15 | 3.63 | 3.88 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r0_f4_s1_scratch` | done | 4 / 12 | 3.04 | 3.31 | attention | - |
| `conf_hybrid_B_r0_f4_s1_pre` | done | 2 / 13 | 3.22 | 3.53 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r1_f0_s1_scratch` | done | 11 / 19 | 4.62 | 4.82 | attention | - |
| `conf_hybrid_B_r1_f0_s1_pre` | done | 1 / 13 | 3.18 | 3.49 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r1_f1_s1_scratch` | done | 3 / 11 | 2.73 | 2.94 | attention | - |
| `conf_hybrid_B_r1_f1_s1_pre` | done | 23 / 31 | 7.35 | 7.65 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r1_f2_s1_scratch` | done | 6 / 14 | 3.46 | 3.68 | attention | - |
| `conf_hybrid_B_r1_f2_s1_pre` | done | 6 / 14 | 3.29 | 3.49 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r1_f3_s1_scratch` | done | 9 / 17 | 4.09 | 4.35 | attention | - |
| `conf_hybrid_B_r1_f3_s1_pre` | done | 3 / 13 | 3.16 | 3.44 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r1_f4_s1_scratch` | done | 1 / 9 | 2.35 | 2.61 | attention | - |
| `conf_hybrid_B_r1_f4_s1_pre` | done | 23 / 31 | 7.26 | 7.52 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r2_f0_s1_scratch` | done | 3 / 11 | 2.77 | 3.03 | attention | - |
| `conf_hybrid_B_r2_f0_s1_pre` | done | 6 / 14 | 3.42 | 3.70 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r2_f1_s1_scratch` | done | 1 / 9 | 2.28 | 2.50 | attention | - |
| `conf_hybrid_B_r2_f1_s1_pre` | done | 1 / 13 | 3.05 | 3.26 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r2_f2_s1_scratch` | done | 10 / 18 | 4.44 | 4.65 | attention | - |
| `conf_hybrid_B_r2_f2_s1_pre` | done | 3 / 13 | 3.07 | 3.28 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r2_f3_s1_scratch` | done | 2 / 10 | 2.56 | 2.76 | attention | - |
| `conf_hybrid_B_r2_f3_s1_pre` | done | 10 / 18 | 4.18 | 4.40 | attention | s1_hybrid_s1.pt |
| `conf_hybrid_B_r2_f4_s1_scratch` | done | 1 / 9 | 2.28 | 2.48 | attention | - |
| `conf_hybrid_B_r2_f4_s1_pre` | done | 3 / 13 | 2.62 | 2.81 | attention | s1_hybrid_s1.pt |

### Job table: level 3 (`labram` A)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool | Start checkpoint |
|---|---|---|---|---|---|---|
| `conf_labram_A_r0_f0_s0_scratch` | done | 14 / 22 | 1.79 | 2.06 | attention | - |
| `conf_labram_A_r0_f0_s0_pre` | done | 11 / 19 | 1.39 | 1.66 | attention | s1_labram_s0.pt |
| `conf_labram_A_r0_f1_s0_scratch` | done | 3 / 13 | 0.91 | 1.18 | attention | - |
| `conf_labram_A_r0_f1_s0_pre` | done | 23 / 31 | 2.37 | 2.64 | attention | s1_labram_s0.pt |
| `conf_labram_A_r0_f2_s0_scratch` | done | 6 / 14 | 0.99 | 1.26 | attention | - |
| `conf_labram_A_r0_f2_s0_pre` | done | 17 / 25 | 1.88 | 2.15 | attention | s1_labram_s0.pt |
| `conf_labram_A_r0_f3_s0_scratch` | done | 24 / 32 | 2.43 | 2.70 | attention | - |
| `conf_labram_A_r0_f3_s0_pre` | done | 11 / 19 | 1.38 | 1.65 | attention | s1_labram_s0.pt |
| `conf_labram_A_r0_f4_s0_scratch` | done | 14 / 22 | 1.64 | 1.91 | attention | - |
| `conf_labram_A_r0_f4_s0_pre` | done | 10 / 18 | 1.31 | 1.57 | attention | s1_labram_s0.pt |
| `conf_labram_A_r1_f0_s0_scratch` | done | 1 / 13 | 0.91 | 1.18 | attention | - |
| `conf_labram_A_r1_f0_s0_pre` | done | 13 / 21 | 1.56 | 1.83 | attention | s1_labram_s0.pt |
| `conf_labram_A_r1_f1_s0_scratch` | done | 15 / 23 | 1.71 | 1.98 | attention | - |
| `conf_labram_A_r1_f1_s0_pre` | done | 7 / 15 | 1.06 | 1.33 | attention | s1_labram_s0.pt |
| `conf_labram_A_r1_f2_s0_scratch` | done | 16 / 24 | 1.80 | 2.06 | attention | - |
| `conf_labram_A_r1_f2_s0_pre` | done | 1 / 13 | 0.90 | 1.17 | attention | s1_labram_s0.pt |
| `conf_labram_A_r1_f3_s0_scratch` | done | 6 / 14 | 0.99 | 1.26 | attention | - |
| `conf_labram_A_r1_f3_s0_pre` | done | 21 / 29 | 2.21 | 2.48 | attention | s1_labram_s0.pt |
| `conf_labram_A_r1_f4_s0_scratch` | done | 1 / 13 | 0.90 | 1.17 | attention | - |
| `conf_labram_A_r1_f4_s0_pre` | done | 6 / 14 | 0.98 | 1.25 | attention | s1_labram_s0.pt |
| `conf_labram_A_r2_f0_s0_scratch` | done | 4 / 13 | 0.90 | 1.17 | attention | - |
| `conf_labram_A_r2_f0_s0_pre` | done | 14 / 22 | 1.64 | 1.90 | attention | s1_labram_s0.pt |
| `conf_labram_A_r2_f1_s0_scratch` | done | 11 / 19 | 1.39 | 1.66 | attention | - |
| `conf_labram_A_r2_f1_s0_pre` | done | 6 / 14 | 0.98 | 1.25 | attention | s1_labram_s0.pt |
| `conf_labram_A_r2_f2_s0_scratch` | done | 9 / 17 | 1.23 | 1.49 | attention | - |
| `conf_labram_A_r2_f2_s0_pre` | done | 8 / 16 | 1.14 | 1.41 | attention | s1_labram_s0.pt |
| `conf_labram_A_r2_f3_s0_scratch` | done | 5 / 13 | 0.89 | 1.16 | attention | - |
| `conf_labram_A_r2_f3_s0_pre` | done | 7 / 15 | 1.05 | 1.32 | attention | s1_labram_s0.pt |
| `conf_labram_A_r2_f4_s0_scratch` | done | 1 / 13 | 0.91 | 1.18 | attention | - |
| `conf_labram_A_r2_f4_s0_pre` | done | 1 / 13 | 0.90 | 1.17 | attention | s1_labram_s0.pt |
| `conf_labram_A_r0_f0_s1_scratch` | done | 23 / 31 | 2.37 | 2.64 | attention | - |
| `conf_labram_A_r0_f0_s1_pre` | done | 12 / 20 | 1.47 | 1.74 | attention | s1_labram_s1.pt |
| `conf_labram_A_r0_f1_s1_scratch` | done | 4 / 13 | 0.91 | 1.18 | attention | - |
| `conf_labram_A_r0_f1_s1_pre` | done | 8 / 16 | 1.15 | 1.41 | attention | s1_labram_s1.pt |
| `conf_labram_A_r0_f2_s1_scratch` | done | 6 / 14 | 0.99 | 1.26 | attention | - |
| `conf_labram_A_r0_f2_s1_pre` | done | 25 / 33 | 2.52 | 2.79 | attention | s1_labram_s1.pt |
| `conf_labram_A_r0_f3_s1_scratch` | done | 1 / 13 | 0.90 | 1.18 | attention | - |
| `conf_labram_A_r0_f3_s1_pre` | done | 18 / 26 | 1.94 | 2.21 | attention | s1_labram_s1.pt |
| `conf_labram_A_r0_f4_s1_scratch` | done | 20 / 28 | 2.14 | 2.41 | attention | - |
| `conf_labram_A_r0_f4_s1_pre` | done | 9 / 17 | 1.22 | 1.49 | attention | s1_labram_s1.pt |
| `conf_labram_A_r1_f0_s1_scratch` | done | 6 / 14 | 1.00 | 1.27 | attention | - |
| `conf_labram_A_r1_f0_s1_pre` | done | 17 / 25 | 1.89 | 2.16 | attention | s1_labram_s1.pt |
| `conf_labram_A_r1_f1_s1_scratch` | done | 19 / 27 | 2.04 | 2.31 | attention | - |
| `conf_labram_A_r1_f1_s1_pre` | done | 1 / 13 | 0.90 | 1.17 | attention | s1_labram_s1.pt |
| `conf_labram_A_r1_f2_s1_scratch` | done | 9 / 17 | 1.24 | 1.51 | attention | - |
| `conf_labram_A_r1_f2_s1_pre` | done | 11 / 19 | 1.40 | 1.67 | attention | s1_labram_s1.pt |
| `conf_labram_A_r1_f3_s1_scratch` | done | 1 / 13 | 0.90 | 1.17 | attention | - |
| `conf_labram_A_r1_f3_s1_pre` | done | 1 / 13 | 0.91 | 1.17 | attention | s1_labram_s1.pt |
| `conf_labram_A_r1_f4_s1_scratch` | done | 13 / 21 | 1.56 | 1.82 | attention | - |
| `conf_labram_A_r1_f4_s1_pre` | done | 11 / 19 | 1.39 | 1.66 | attention | s1_labram_s1.pt |
| `conf_labram_A_r2_f0_s1_scratch` | done | 18 / 26 | 1.97 | 2.23 | attention | - |
| `conf_labram_A_r2_f0_s1_pre` | done | 23 / 31 | 2.37 | 2.63 | attention | s1_labram_s1.pt |
| `conf_labram_A_r2_f1_s1_scratch` | done | 4 / 13 | 0.91 | 1.18 | attention | - |
| `conf_labram_A_r2_f1_s1_pre` | done | 6 / 14 | 0.99 | 1.26 | attention | s1_labram_s1.pt |
| `conf_labram_A_r2_f2_s1_scratch` | done | 1 / 13 | 0.90 | 1.17 | attention | - |
| `conf_labram_A_r2_f2_s1_pre` | done | 13 / 21 | 1.56 | 1.83 | attention | s1_labram_s1.pt |
| `conf_labram_A_r2_f3_s1_scratch` | done | 4 / 13 | 0.90 | 1.17 | attention | - |
| `conf_labram_A_r2_f3_s1_pre` | done | 4 / 13 | 0.89 | 1.17 | attention | s1_labram_s1.pt |
| `conf_labram_A_r2_f4_s1_scratch` | done | 6 / 14 | 0.99 | 1.26 | attention | - |
| `conf_labram_A_r2_f4_s1_pre` | done | 11 / 19 | 1.39 | 1.66 | attention | s1_labram_s1.pt |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate counts, job IDs and timings only; no patient IDs, names only, no password, no score |
| Tests | not run (PC1 writes no code; no code changed) |
| Commit `62a949d`, clean tree, pool `attention` before the jobs | yes |
| Stage 1 archives (Drive) = trainer's SHA-256 | `s1_shallow_s1_2026-12-06.7z` `97705e050a3d...` = PC3/04; `s1_labram_s1_2026-12-06.7z` `fd2ac696a682...` = PC2/04 |
| Stage 1 `.pt` = trainer's SHA-256 | 6 / 6: shallow s0 `09fd9cd19be3` (PC1/13), s1 `075f240421ba` (PC3/04); hybrid s0 `7fe3e7943c1f` (PC1/14), s1 `d61e8004a0af` (PC1/20); labram s0 `d00356df88bf` (PC1/13), s1 `66d786c0147b` (PC2/04) |
| Package `--verify` | "verify OK: 5166 files match MANIFEST.sha256"; MANIFEST `b0148b498b50...` = PC1/15 |
| Study template | `load_template(sha256=TEMPLATE_SHA256)` loads, shape (4, 19), `7c321de26a05...` |
| Job IDs parse (`jobs.parse_job_id`), arms only `scratch` / `pre`, levels 1 / 2 / 3, all units PC1 | yes, 180 / 180 |
| Claims read back by `run_job.read_claims` | 30 PC1 `conf_` claims |
| First finished job: pool, commit, start weights | attention, `62a949d`, `pre` from `s1_shallow_s0.pt` |
| All jobs: status, pool, commit, dirty, resumed, machine, start checkpoint | done / attention / `62a949d` / false / false / PC1 / as above, 180 / 180 |
| Completeness merge (`merge.py` at `62a949d`, no `--scores`) | expected 180, finished 180, **0 problems**, 0 superseded, 0 Study 2 ignored |
| Archives: `7z t`, 60 folders / 300 files each, no `progress.pt` inside | yes, 3 / 3 |
| Archives: `7z l -p-` (no password) | refused, exit 2, 3 / 3 |
| Drive copy hash = local hash | yes, 3 / 3 |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Received** from `NeuroState_Transfer/stage1/`: `s1_shallow_s1_2026-12-06.7z` (128,626 bytes) and `s1_labram_s1_2026-12-06.7z` (21,696,659 bytes), 1 part each. The hashes match (see *Checks run*).

**Sent** to `NeuroState_Transfer/predictions/`: one part per archive, with the **team** password (rule 5a; the password was given in the chat). Each archive holds the level's 60 job folders: `results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`.

| Archive | Written | Bytes | SHA-256 |
|---|---|---|---|
| `pred_PC1_conf_L1_2026-12-07.7z` | 18:20 | 705,505 | `3f70057a83f23bcd4c4188f9a583701468b901d1b6c4af502f0d125f1e7e1eb8` |
| `pred_PC1_conf_L2_2026-12-07.7z` | 20:12 | 702,769 | `ceacccb1a588af013bb500dbd6e8c2df663d75e6da5751a21e9431291428b59b` |
| `pred_PC1_conf_L3_2026-12-07.7z` | 21:52 | 695,873 | `5c34587b843efae0a9fd052fdf5ebc95e4aabe46686abe674eaab89407ec9e12` |

- **Packing:** `7z a -t7z -mhe=on -mx=1 -p<password>`, excluding `progress.pt*`.
- **Not checked:** nobody confirmed in the Drive web page that the cloud copies finished (about 2.1 MB in total).

## Problems and deviations
- **Merge on a staged copy:** the completeness merge read a copy of only the 180 `conf_` folders (`merge\stage_pc1_conf_s01\`, without `progress.pt*`), not the whole `NS_RESULTS`. The whole folder also holds PC1's superseded mean-pool screening jobs, as in PC1/19.
- **Folder name:** the Drive folder is `predictions/`, as the prompt says.
- **Some jobs have best epoch 1** in every level and arm (see the epoch table). Early stopping worked as set (patience 8); nothing was changed.

## Questions for the director
none

## Next
- No PC1 prompt is left without a checkpoint. PC1 waits for the next release (Study 2 or the shared pool).
