# Checkpoint: PC3 / 07_confirmation_seeds234.md

Status: DONE
Date and time: 2026-12-08 01:15 (local, +03)
Machine: PC3 (NVIDIA GeForce RTX 3060 Ti, 8 GB)
Who ran it: Mohammed, via Claude Code
NeuroState_V2 commit used: `62a949d` (`62a949dd288a06b5516c199418c777c286b813c1`, detached worktree `code\NeuroState_V2_62a949d`, clean tree) for every job; the completeness merge ran at the newest branch head `27c9e5f` (branch `claude/zealous-hawking-8ht0u0`), as the prompt asks
Ops repo commit at start: ba33eb8

**Headline:** all 45 PC3 confirmation units (seeds 2-4 x repeats 0-2 x folds 0-4) are done: 270 / 270 jobs at `62a949d`, every one with `cfg.pool` = `attention`, none failed and none resumed. The completeness merge shows 270 / 270 finished with 0 problems. Three encrypted archives, one per level, are in `NeuroState_Transfer/predictions/`. No validation or test number was read (rule 14a).

## What was done
- **Dependencies:** PC3/06 DONE, PC1/20 DONE, and `shared/DECISIONS.md` has the 7 Dec entry "Study 1 screening choice".
- **Code:** the `62a949d` worktree from PC3/06. `train.DEFAULTS['pool']` prints `attention`.
- **Stage 1 seeds 2-4:** 9 archives were copied from `NeuroState_Transfer/stage1/` (hybrid s2-s4 from PC1, labram s2 from PC2, labram s3-s4 from PC5, shallow s2-s4 from PC3). Each was hashed, tested with `7z t` and unpacked into a fresh folder. Every `.pt` was hashed, and the hybrid and labram files were copied into `NS_CKPT`. The shallow files were already there and are identical. The password was given in the chat (rule 5a).
- **Inputs:** `package.py --verify` on the SSD package, and the study template hash (see *Checks run*).
- **Claims:** the 45 units `conf_r<0-2>_f<0-4>_s<2-4>` were added to `PC3/units/claims.md` and pushed (ops `7d60f5e`) before any confirmation job ran. These are the runner's own unit names, and no other PC holds them.
- **Job lists:** `make_job_list('conf', ...)` at `62a949d` gave `pc3_conf_L1.csv` (shallow A), `pc3_conf_L2.csv` (hybrid B) and `pc3_conf_L3.csv` (labram A). Each has 90 jobs, 45 units x 2 arms (`scratch`, `pre`). Asserted: every ID parses, net seed = 100 r + f + 1000 k, and the unit is `conf_r<r>_f<f>_s<k>`.
- **First job alone:** `conf_shallow_A_r0_f0_s2_scratch` (0.53 min). Its `results.json` has status `done`, `cfg.pool` = `attention`, commit `62a949d…`, `dirty: false` and MANIFEST `b0148b498b50`, so the rest were started.
- **Runs:** one background queue (`tools\pc3_conf_queue.sh`) ran `run_job --jobs pc3_conf_L<n>.csv --machine PC3 --parallel 2` for level 1, then 2, then 3. Up to 2 small-model jobs ran side by side, and LaBraM ran alone (runner rule). After each level, the queue packed that level's job folders without `progress.pt*` into an encrypted archive, ran `7z t`, hashed it and copied it into `predictions/`. The password went only through an environment variable of that process and is in no file or log. The 48 h rule was built in and never triggered.
- **Merge:** completeness only (`merge.py` at `27c9e5f`, no `--scores`); see *Checks run*.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Job folders | `NS_RESULTS\conf_<shallow_A,hybrid_B,labram_A>_r<r>_f<f>_s<k>_<arm>\` | 270 | – |
| Job lists | `NS_WORKSPACE\epilepsy\joblists\pc3_conf_L<1,2,3>.csv`, `pc3_conf_all.csv`, `pc3_conf_all_full.csv` (all columns, for the merge) | 90 / 90 / 90 / 270 / 270 rows | – |
| Stage 1 checkpoints added | `NS_CKPT\s1_hybrid_s<2,3,4>.pt`, `NS_CKPT\s1_labram_s<2,3,4>.pt` | 6 files | see *Checks run* |
| Queue script | `NS_WORKSPACE\tools\pc3_conf_queue.sh` (no password inside) | 1 | – |
| Logs | `NS_WORKSPACE\epilepsy\logs\conf\` (`queue.log`, `first_job.out`, `run_L<n>.out`, `pack_L<n>.out`, `test_L<n>.out`, `merge*.out`) | – | – |
| Completeness merge (conf-only view) | `NS_WORKSPACE\epilepsy\merge\pc3_conf_completeness_view\` | merge_report.json / .md | – |
| Completeness merge (whole results folder) | `NS_WORKSPACE\epilepsy\merge\pc3_conf_completeness\` | merge_report.json / .md | – |
| Pack lists | `NS_WORKSPACE\epilepsy\transfer_out\conf\pred_PC3_conf_L<n>_files.txt` | 450 files each | – |
| Archive level 1 | `NeuroState_Transfer/predictions/pred_PC3_conf_L1_2026-12-07.7z.001` | 1,052,641 bytes, 1 part | df9d4a3620c2 |
| Archive level 2 | `NeuroState_Transfer/predictions/pred_PC3_conf_L2_2026-12-07.7z.001` | 1,053,153 bytes, 1 part | 0e5e7c01f518 |
| Archive level 3 | `NeuroState_Transfer/predictions/pred_PC3_conf_L3_2026-12-08.7z.001` | 1,043,025 bytes, 1 part | ea789d44e6bf |

## Numbers that matter
**Source:** each job's `results.json` (`status`, `machine`, `code.commit`, `code.dirty`, `resumed`, `fit_minutes`, `minutes`, `cfg.pool`, `environment.gpu`, `package.manifest_sha256`), the epoch counters `st.best_epoch`, `st.epoch` and `st.done` in its `progress.pt`, and the `patients:` / `split lock` lines of its `log.txt`. Timings come from `logs\conf\queue.log`. No validation or test value was read or printed: not `history`, not `best_auc`, not `threshold_val90`, not any prediction file.

**All 270 jobs:** status `done`, `st.done` true, machine PC3, GPU NVIDIA GeForce RTX 3060 Ti, commit `62a949d`, `dirty: false`, `resumed: false`, pool `attention`, package MANIFEST `b0148b498b50`, split lock `576f979556c2` ("split lock ok" in all 270 logs).

**Patients per job** (from the job logs): fit 135-136 (run A: shallow, labram) or 710-711 (run B: hybrid); val 24 (12 epilepsy) in all 270; T1 39-40 (20), T2 148 (0), T3 25-31 (all epilepsy), depending on repeat and fold.

**Wall time per level** (`queue.log`, `--parallel 2`; the runner reported "90 job(s): 90 done or skipped, 0 not: []" for each level, exit 0):

| Level | Model, run | Wall time | Start - end (local) | Sum of job minutes | Sum of fit minutes |
|---|---|---|---|---|---|
| 1 | shallow A | 19 min | 7 Dec 18:10:55 - 18:30:03 | 30.8 | 22.9 |
| 2 | hybrid B | 140 min | 7 Dec 18:30:13 - 20:50:54 | 260.6 | 240.2 |
| 3 | labram A | 249 min | 7 Dec 20:51:07 - 8 Dec 01:00:49 | 242.3 | 210.1 |
| All | | 410 min (6.8 h) | 7 Dec 18:10:55 - 8 Dec 01:01:01 | 533.7 | 473.2 |

Level 1's wall time leaves out the first job, which ran alone before the queue (0.53 min, 18:09:30 - 18:10:01; the queue skipped it as done). Its minutes are in the sum. The pack, test and copy step took under 15 s per level.

**Per level and arm** (45 jobs each; epochs run include the 5 head epochs of the `pre` arms and of every LaBraM arm):

| Model | Arm | Best epoch min / median / max | Epochs run min / median / max | Job min min / median / max | Job min sum |
|---|---|---|---|---|---|
| shallow | scratch | 1 / 5 / 24 | 9 / 13 / 32 | 0.24 / 0.31 / 0.54 | 14.8 |
| shallow | pre | 1 / 5 / 34 | 13 / 13 / 42 | 0.27 / 0.32 / 0.73 | 15.9 |
| hybrid | scratch | 1 / 3 / 19 | 9 / 11 / 27 | 1.83 / 2.37 / 5.30 | 121.4 |
| hybrid | pre | 1 / 6 / 26 | 13 / 14 / 34 | 2.25 / 2.86 / 6.28 | 139.2 |
| labram | scratch | 1 / 6 / 39 | 13 / 14 / 45 | 1.77 / 1.97 / 5.86 | 124.4 |
| labram | pre | 1 / 10 / 32 | 13 / 18 / 40 | 1.79 / 2.48 / 5.36 | 117.9 |

### Job table, level 1 (shallow A)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool |
|---|---|---|---|---|---|
| `conf_shallow_A_r0_f0_s2_scratch` | done | 9 / 17 | 0.42 | 0.53 | attention |
| `conf_shallow_A_r0_f0_s2_pre` | done | 6 / 14 | 0.24 | 0.32 | attention |
| `conf_shallow_A_r0_f0_s3_scratch` | done | 5 / 13 | 0.24 | 0.34 | attention |
| `conf_shallow_A_r0_f0_s3_pre` | done | 18 / 26 | 0.41 | 0.49 | attention |
| `conf_shallow_A_r0_f0_s4_scratch` | done | 10 / 18 | 0.28 | 0.37 | attention |
| `conf_shallow_A_r0_f0_s4_pre` | done | 3 / 13 | 0.21 | 0.29 | attention |
| `conf_shallow_A_r0_f1_s2_scratch` | done | 1 / 9 | 0.17 | 0.25 | attention |
| `conf_shallow_A_r0_f1_s2_pre` | done | 1 / 13 | 0.22 | 0.30 | attention |
| `conf_shallow_A_r0_f1_s3_scratch` | done | 6 / 14 | 0.24 | 0.32 | attention |
| `conf_shallow_A_r0_f1_s3_pre` | done | 6 / 14 | 0.23 | 0.31 | attention |
| `conf_shallow_A_r0_f1_s4_scratch` | done | 3 / 11 | 0.19 | 0.27 | attention |
| `conf_shallow_A_r0_f1_s4_pre` | done | 5 / 13 | 0.21 | 0.29 | attention |
| `conf_shallow_A_r0_f2_s2_scratch` | done | 1 / 9 | 0.16 | 0.25 | attention |
| `conf_shallow_A_r0_f2_s2_pre` | done | 2 / 13 | 0.23 | 0.32 | attention |
| `conf_shallow_A_r0_f2_s3_scratch` | done | 5 / 13 | 0.22 | 0.30 | attention |
| `conf_shallow_A_r0_f2_s3_pre` | done | 5 / 13 | 0.22 | 0.30 | attention |
| `conf_shallow_A_r0_f2_s4_scratch` | done | 24 / 32 | 0.46 | 0.54 | attention |
| `conf_shallow_A_r0_f2_s4_pre` | done | 4 / 13 | 0.21 | 0.29 | attention |
| `conf_shallow_A_r0_f3_s2_scratch` | done | 4 / 12 | 0.21 | 0.30 | attention |
| `conf_shallow_A_r0_f3_s2_pre` | done | 1 / 13 | 0.21 | 0.29 | attention |
| `conf_shallow_A_r0_f3_s3_scratch` | done | 1 / 9 | 0.16 | 0.25 | attention |
| `conf_shallow_A_r0_f3_s3_pre` | done | 4 / 13 | 0.19 | 0.27 | attention |
| `conf_shallow_A_r0_f3_s4_scratch` | done | 1 / 9 | 0.16 | 0.24 | attention |
| `conf_shallow_A_r0_f3_s4_pre` | done | 34 / 42 | 0.65 | 0.73 | attention |
| `conf_shallow_A_r0_f4_s2_scratch` | done | 11 / 19 | 0.30 | 0.41 | attention |
| `conf_shallow_A_r0_f4_s2_pre` | done | 20 / 28 | 0.41 | 0.52 | attention |
| `conf_shallow_A_r0_f4_s3_scratch` | done | 8 / 16 | 0.27 | 0.36 | attention |
| `conf_shallow_A_r0_f4_s3_pre` | done | 10 / 18 | 0.31 | 0.40 | attention |
| `conf_shallow_A_r0_f4_s4_scratch` | done | 9 / 17 | 0.29 | 0.39 | attention |
| `conf_shallow_A_r0_f4_s4_pre` | done | 21 / 29 | 0.43 | 0.52 | attention |
| `conf_shallow_A_r1_f0_s2_scratch` | done | 1 / 9 | 0.17 | 0.27 | attention |
| `conf_shallow_A_r1_f0_s2_pre` | done | 1 / 13 | 0.20 | 0.28 | attention |
| `conf_shallow_A_r1_f0_s3_scratch` | done | 2 / 10 | 0.17 | 0.26 | attention |
| `conf_shallow_A_r1_f0_s3_pre` | done | 3 / 13 | 0.20 | 0.29 | attention |
| `conf_shallow_A_r1_f0_s4_scratch` | done | 1 / 9 | 0.17 | 0.25 | attention |
| `conf_shallow_A_r1_f0_s4_pre` | done | 3 / 13 | 0.22 | 0.31 | attention |
| `conf_shallow_A_r1_f1_s2_scratch` | done | 6 / 14 | 0.26 | 0.35 | attention |
| `conf_shallow_A_r1_f1_s2_pre` | done | 5 / 13 | 0.20 | 0.30 | attention |
| `conf_shallow_A_r1_f1_s3_scratch` | done | 13 / 21 | 0.35 | 0.43 | attention |
| `conf_shallow_A_r1_f1_s3_pre` | done | 1 / 13 | 0.21 | 0.30 | attention |
| `conf_shallow_A_r1_f1_s4_scratch` | done | 13 / 21 | 0.35 | 0.44 | attention |
| `conf_shallow_A_r1_f1_s4_pre` | done | 18 / 26 | 0.40 | 0.48 | attention |
| `conf_shallow_A_r1_f2_s2_scratch` | done | 2 / 10 | 0.18 | 0.27 | attention |
| `conf_shallow_A_r1_f2_s2_pre` | done | 10 / 18 | 0.26 | 0.35 | attention |
| `conf_shallow_A_r1_f2_s3_scratch` | done | 3 / 11 | 0.19 | 0.27 | attention |
| `conf_shallow_A_r1_f2_s3_pre` | done | 8 / 16 | 0.26 | 0.36 | attention |
| `conf_shallow_A_r1_f2_s4_scratch` | done | 6 / 14 | 0.23 | 0.31 | attention |
| `conf_shallow_A_r1_f2_s4_pre` | done | 12 / 20 | 0.30 | 0.40 | attention |
| `conf_shallow_A_r1_f3_s2_scratch` | done | 1 / 9 | 0.17 | 0.26 | attention |
| `conf_shallow_A_r1_f3_s2_pre` | done | 3 / 13 | 0.23 | 0.32 | attention |
| `conf_shallow_A_r1_f3_s3_scratch` | done | 2 / 10 | 0.20 | 0.29 | attention |
| `conf_shallow_A_r1_f3_s3_pre` | done | 3 / 13 | 0.23 | 0.32 | attention |
| `conf_shallow_A_r1_f3_s4_scratch` | done | 3 / 11 | 0.20 | 0.29 | attention |
| `conf_shallow_A_r1_f3_s4_pre` | done | 1 / 13 | 0.26 | 0.34 | attention |
| `conf_shallow_A_r1_f4_s2_scratch` | done | 2 / 10 | 0.23 | 0.31 | attention |
| `conf_shallow_A_r1_f4_s2_pre` | done | 3 / 13 | 0.22 | 0.31 | attention |
| `conf_shallow_A_r1_f4_s3_scratch` | done | 18 / 26 | 0.38 | 0.47 | attention |
| `conf_shallow_A_r1_f4_s3_pre` | done | 3 / 13 | 0.22 | 0.30 | attention |
| `conf_shallow_A_r1_f4_s4_scratch` | done | 6 / 14 | 0.21 | 0.29 | attention |
| `conf_shallow_A_r1_f4_s4_pre` | done | 5 / 13 | 0.22 | 0.31 | attention |
| `conf_shallow_A_r2_f0_s2_scratch` | done | 3 / 11 | 0.20 | 0.28 | attention |
| `conf_shallow_A_r2_f0_s2_pre` | done | 2 / 13 | 0.20 | 0.29 | attention |
| `conf_shallow_A_r2_f0_s3_scratch` | done | 8 / 16 | 0.26 | 0.35 | attention |
| `conf_shallow_A_r2_f0_s3_pre` | done | 21 / 29 | 0.42 | 0.51 | attention |
| `conf_shallow_A_r2_f0_s4_scratch` | done | 1 / 9 | 0.17 | 0.25 | attention |
| `conf_shallow_A_r2_f0_s4_pre` | done | 5 / 13 | 0.24 | 0.33 | attention |
| `conf_shallow_A_r2_f1_s2_scratch` | done | 9 / 17 | 0.27 | 0.36 | attention |
| `conf_shallow_A_r2_f1_s2_pre` | done | 6 / 14 | 0.23 | 0.32 | attention |
| `conf_shallow_A_r2_f1_s3_scratch` | done | 4 / 12 | 0.20 | 0.29 | attention |
| `conf_shallow_A_r2_f1_s3_pre` | done | 1 / 13 | 0.21 | 0.29 | attention |
| `conf_shallow_A_r2_f1_s4_scratch` | done | 4 / 12 | 0.19 | 0.27 | attention |
| `conf_shallow_A_r2_f1_s4_pre` | done | 8 / 16 | 0.26 | 0.34 | attention |
| `conf_shallow_A_r2_f2_s2_scratch` | done | 6 / 14 | 0.23 | 0.32 | attention |
| `conf_shallow_A_r2_f2_s2_pre` | done | 4 / 13 | 0.22 | 0.30 | attention |
| `conf_shallow_A_r2_f2_s3_scratch` | done | 6 / 14 | 0.24 | 0.32 | attention |
| `conf_shallow_A_r2_f2_s3_pre` | done | 23 / 31 | 0.47 | 0.56 | attention |
| `conf_shallow_A_r2_f2_s4_scratch` | done | 17 / 25 | 0.39 | 0.48 | attention |
| `conf_shallow_A_r2_f2_s4_pre` | done | 1 / 13 | 0.24 | 0.32 | attention |
| `conf_shallow_A_r2_f3_s2_scratch` | done | 6 / 14 | 0.24 | 0.32 | attention |
| `conf_shallow_A_r2_f3_s2_pre` | done | 5 / 13 | 0.21 | 0.29 | attention |
| `conf_shallow_A_r2_f3_s3_scratch` | done | 3 / 11 | 0.18 | 0.28 | attention |
| `conf_shallow_A_r2_f3_s3_pre` | done | 5 / 13 | 0.22 | 0.31 | attention |
| `conf_shallow_A_r2_f3_s4_scratch` | done | 15 / 23 | 0.36 | 0.44 | attention |
| `conf_shallow_A_r2_f3_s4_pre` | done | 13 / 21 | 0.32 | 0.40 | attention |
| `conf_shallow_A_r2_f4_s2_scratch` | done | 6 / 14 | 0.24 | 0.33 | attention |
| `conf_shallow_A_r2_f4_s2_pre` | done | 6 / 14 | 0.24 | 0.33 | attention |
| `conf_shallow_A_r2_f4_s3_scratch` | done | 3 / 11 | 0.19 | 0.28 | attention |
| `conf_shallow_A_r2_f4_s3_pre` | done | 10 / 18 | 0.32 | 0.41 | attention |
| `conf_shallow_A_r2_f4_s4_scratch` | done | 8 / 16 | 0.28 | 0.37 | attention |
| `conf_shallow_A_r2_f4_s4_pre` | done | 1 / 13 | 0.20 | 0.29 | attention |

### Job table, level 2 (hybrid B)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool |
|---|---|---|---|---|---|
| `conf_hybrid_B_r0_f0_s2_scratch` | done | 4 / 12 | 2.78 | 3.06 | attention |
| `conf_hybrid_B_r0_f0_s2_pre` | done | 3 / 13 | 3.05 | 3.33 | attention |
| `conf_hybrid_B_r0_f0_s3_scratch` | done | 12 / 20 | 4.48 | 4.71 | attention |
| `conf_hybrid_B_r0_f0_s3_pre` | done | 9 / 17 | 3.82 | 4.03 | attention |
| `conf_hybrid_B_r0_f0_s4_scratch` | done | 7 / 15 | 3.13 | 3.32 | attention |
| `conf_hybrid_B_r0_f0_s4_pre` | done | 6 / 14 | 2.31 | 2.57 | attention |
| `conf_hybrid_B_r0_f1_s2_scratch` | done | 2 / 10 | 2.02 | 2.28 | attention |
| `conf_hybrid_B_r0_f1_s2_pre` | done | 5 / 13 | 2.62 | 2.83 | attention |
| `conf_hybrid_B_r0_f1_s3_scratch` | done | 1 / 9 | 1.79 | 2.02 | attention |
| `conf_hybrid_B_r0_f1_s3_pre` | done | 14 / 22 | 3.72 | 3.96 | attention |
| `conf_hybrid_B_r0_f1_s4_scratch` | done | 3 / 11 | 2.07 | 2.26 | attention |
| `conf_hybrid_B_r0_f1_s4_pre` | done | 6 / 14 | 2.65 | 2.87 | attention |
| `conf_hybrid_B_r0_f2_s2_scratch` | done | 1 / 9 | 1.74 | 2.06 | attention |
| `conf_hybrid_B_r0_f2_s2_pre` | done | 10 / 18 | 3.35 | 3.58 | attention |
| `conf_hybrid_B_r0_f2_s3_scratch` | done | 1 / 9 | 1.67 | 1.91 | attention |
| `conf_hybrid_B_r0_f2_s3_pre` | done | 7 / 15 | 2.74 | 2.93 | attention |
| `conf_hybrid_B_r0_f2_s4_scratch` | done | 1 / 9 | 1.69 | 1.92 | attention |
| `conf_hybrid_B_r0_f2_s4_pre` | done | 6 / 14 | 2.53 | 2.71 | attention |
| `conf_hybrid_B_r0_f3_s2_scratch` | done | 5 / 13 | 2.39 | 2.60 | attention |
| `conf_hybrid_B_r0_f3_s2_pre` | done | 10 / 18 | 3.29 | 3.52 | attention |
| `conf_hybrid_B_r0_f3_s3_scratch` | done | 1 / 9 | 1.68 | 1.90 | attention |
| `conf_hybrid_B_r0_f3_s3_pre` | done | 9 / 17 | 3.13 | 3.36 | attention |
| `conf_hybrid_B_r0_f3_s4_scratch` | done | 1 / 9 | 1.71 | 1.89 | attention |
| `conf_hybrid_B_r0_f3_s4_pre` | done | 8 / 16 | 2.99 | 3.23 | attention |
| `conf_hybrid_B_r0_f4_s2_scratch` | done | 8 / 16 | 2.98 | 3.20 | attention |
| `conf_hybrid_B_r0_f4_s2_pre` | done | 1 / 13 | 2.42 | 2.66 | attention |
| `conf_hybrid_B_r0_f4_s3_scratch` | done | 1 / 9 | 1.71 | 1.95 | attention |
| `conf_hybrid_B_r0_f4_s3_pre` | done | 5 / 13 | 2.33 | 2.56 | attention |
| `conf_hybrid_B_r0_f4_s4_scratch` | done | 4 / 12 | 2.20 | 2.37 | attention |
| `conf_hybrid_B_r0_f4_s4_pre` | done | 4 / 13 | 2.59 | 2.86 | attention |
| `conf_hybrid_B_r1_f0_s2_scratch` | done | 17 / 25 | 5.05 | 5.30 | attention |
| `conf_hybrid_B_r1_f0_s2_pre` | done | 2 / 13 | 2.69 | 2.89 | attention |
| `conf_hybrid_B_r1_f0_s3_scratch` | done | 2 / 10 | 2.14 | 2.39 | attention |
| `conf_hybrid_B_r1_f0_s3_pre` | done | 1 / 13 | 2.43 | 2.63 | attention |
| `conf_hybrid_B_r1_f0_s4_scratch` | done | 7 / 15 | 2.91 | 3.09 | attention |
| `conf_hybrid_B_r1_f0_s4_pre` | done | 2 / 13 | 2.03 | 2.25 | attention |
| `conf_hybrid_B_r1_f1_s2_scratch` | done | 4 / 12 | 2.29 | 2.52 | attention |
| `conf_hybrid_B_r1_f1_s2_pre` | done | 13 / 21 | 3.74 | 3.96 | attention |
| `conf_hybrid_B_r1_f1_s3_scratch` | done | 19 / 27 | 5.07 | 5.30 | attention |
| `conf_hybrid_B_r1_f1_s3_pre` | done | 5 / 13 | 2.47 | 2.70 | attention |
| `conf_hybrid_B_r1_f1_s4_scratch` | done | 6 / 14 | 2.65 | 2.89 | attention |
| `conf_hybrid_B_r1_f1_s4_pre` | done | 3 / 13 | 2.42 | 2.65 | attention |
| `conf_hybrid_B_r1_f2_s2_scratch` | done | 9 / 17 | 3.14 | 3.39 | attention |
| `conf_hybrid_B_r1_f2_s2_pre` | done | 14 / 22 | 3.47 | 3.71 | attention |
| `conf_hybrid_B_r1_f2_s3_scratch` | done | 9 / 17 | 3.05 | 3.28 | attention |
| `conf_hybrid_B_r1_f2_s3_pre` | done | 5 / 13 | 2.10 | 2.28 | attention |
| `conf_hybrid_B_r1_f2_s4_scratch` | done | 2 / 10 | 1.85 | 2.08 | attention |
| `conf_hybrid_B_r1_f2_s4_pre` | done | 8 / 16 | 2.88 | 3.09 | attention |
| `conf_hybrid_B_r1_f3_s2_scratch` | done | 2 / 10 | 1.81 | 2.04 | attention |
| `conf_hybrid_B_r1_f3_s2_pre` | done | 5 / 13 | 2.27 | 2.50 | attention |
| `conf_hybrid_B_r1_f3_s3_scratch` | done | 6 / 14 | 2.62 | 2.92 | attention |
| `conf_hybrid_B_r1_f3_s3_pre` | done | 5 / 13 | 2.40 | 2.64 | attention |
| `conf_hybrid_B_r1_f3_s4_scratch` | done | 1 / 9 | 1.72 | 1.96 | attention |
| `conf_hybrid_B_r1_f3_s4_pre` | done | 3 / 13 | 2.39 | 2.62 | attention |
| `conf_hybrid_B_r1_f4_s2_scratch` | done | 3 / 11 | 2.10 | 2.34 | attention |
| `conf_hybrid_B_r1_f4_s2_pre` | done | 7 / 15 | 2.62 | 2.88 | attention |
| `conf_hybrid_B_r1_f4_s3_scratch` | done | 12 / 20 | 3.47 | 3.68 | attention |
| `conf_hybrid_B_r1_f4_s3_pre` | done | 6 / 14 | 2.53 | 2.76 | attention |
| `conf_hybrid_B_r1_f4_s4_scratch` | done | 2 / 10 | 1.91 | 2.14 | attention |
| `conf_hybrid_B_r1_f4_s4_pre` | done | 11 / 19 | 3.50 | 3.69 | attention |
| `conf_hybrid_B_r2_f0_s2_scratch` | done | 5 / 13 | 2.45 | 2.69 | attention |
| `conf_hybrid_B_r2_f0_s2_pre` | done | 4 / 13 | 2.36 | 2.59 | attention |
| `conf_hybrid_B_r2_f0_s3_scratch` | done | 1 / 9 | 1.64 | 1.85 | attention |
| `conf_hybrid_B_r2_f0_s3_pre` | done | 16 / 24 | 4.29 | 4.53 | attention |
| `conf_hybrid_B_r2_f0_s4_scratch` | done | 8 / 16 | 2.79 | 3.02 | attention |
| `conf_hybrid_B_r2_f0_s4_pre` | done | 8 / 16 | 2.94 | 3.13 | attention |
| `conf_hybrid_B_r2_f1_s2_scratch` | done | 1 / 9 | 1.66 | 1.89 | attention |
| `conf_hybrid_B_r2_f1_s2_pre` | done | 7 / 15 | 2.77 | 3.02 | attention |
| `conf_hybrid_B_r2_f1_s3_scratch` | done | 1 / 9 | 1.64 | 1.86 | attention |
| `conf_hybrid_B_r2_f1_s3_pre` | done | 2 / 13 | 2.39 | 2.63 | attention |
| `conf_hybrid_B_r2_f1_s4_scratch` | done | 2 / 10 | 1.95 | 2.14 | attention |
| `conf_hybrid_B_r2_f1_s4_pre` | done | 1 / 13 | 2.50 | 2.73 | attention |
| `conf_hybrid_B_r2_f2_s2_scratch` | done | 5 / 13 | 2.50 | 2.67 | attention |
| `conf_hybrid_B_r2_f2_s2_pre` | done | 5 / 13 | 2.49 | 2.74 | attention |
| `conf_hybrid_B_r2_f2_s3_scratch` | done | 6 / 14 | 2.69 | 2.89 | attention |
| `conf_hybrid_B_r2_f2_s3_pre` | done | 26 / 34 | 6.02 | 6.28 | attention |
| `conf_hybrid_B_r2_f2_s4_scratch` | done | 10 / 18 | 3.22 | 3.46 | attention |
| `conf_hybrid_B_r2_f2_s4_pre` | done | 6 / 14 | 2.51 | 2.69 | attention |
| `conf_hybrid_B_r2_f3_s2_scratch` | done | 3 / 11 | 2.13 | 2.36 | attention |
| `conf_hybrid_B_r2_f3_s2_pre` | done | 5 / 13 | 2.51 | 2.69 | attention |
| `conf_hybrid_B_r2_f3_s3_scratch` | done | 3 / 11 | 2.14 | 2.36 | attention |
| `conf_hybrid_B_r2_f3_s3_pre` | done | 14 / 22 | 3.94 | 4.15 | attention |
| `conf_hybrid_B_r2_f3_s4_scratch` | done | 1 / 9 | 1.65 | 1.83 | attention |
| `conf_hybrid_B_r2_f3_s4_pre` | done | 10 / 18 | 3.20 | 3.43 | attention |
| `conf_hybrid_B_r2_f4_s2_scratch` | done | 15 / 23 | 4.08 | 4.32 | attention |
| `conf_hybrid_B_r2_f4_s2_pre` | done | 1 / 13 | 2.35 | 2.58 | attention |
| `conf_hybrid_B_r2_f4_s3_scratch` | done | 7 / 15 | 2.78 | 3.02 | attention |
| `conf_hybrid_B_r2_f4_s3_pre` | done | 1 / 13 | 2.36 | 2.59 | attention |
| `conf_hybrid_B_r2_f4_s4_scratch` | done | 3 / 11 | 2.06 | 2.29 | attention |
| `conf_hybrid_B_r2_f4_s4_pre` | done | 9 / 17 | 2.90 | 3.19 | attention |

### Job table, level 3 (labram A)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool |
|---|---|---|---|---|---|
| `conf_labram_A_r0_f0_s2_scratch` | done | 14 / 22 | 2.65 | 3.01 | attention |
| `conf_labram_A_r0_f0_s2_pre` | done | 13 / 21 | 2.52 | 2.88 | attention |
| `conf_labram_A_r0_f0_s3_scratch` | done | 12 / 20 | 2.29 | 2.64 | attention |
| `conf_labram_A_r0_f0_s3_pre` | done | 8 / 16 | 1.80 | 2.15 | attention |
| `conf_labram_A_r0_f0_s4_scratch` | done | 17 / 25 | 2.94 | 3.29 | attention |
| `conf_labram_A_r0_f0_s4_pre` | done | 14 / 22 | 2.60 | 2.96 | attention |
| `conf_labram_A_r0_f1_s2_scratch` | done | 6 / 14 | 1.60 | 1.97 | attention |
| `conf_labram_A_r0_f1_s2_pre` | done | 1 / 13 | 1.44 | 1.79 | attention |
| `conf_labram_A_r0_f1_s3_scratch` | done | 5 / 13 | 1.43 | 1.78 | attention |
| `conf_labram_A_r0_f1_s3_pre` | done | 21 / 29 | 3.59 | 3.94 | attention |
| `conf_labram_A_r0_f1_s4_scratch` | done | 25 / 33 | 4.10 | 4.46 | attention |
| `conf_labram_A_r0_f1_s4_pre` | done | 13 / 21 | 2.44 | 2.79 | attention |
| `conf_labram_A_r0_f2_s2_scratch` | done | 6 / 14 | 1.57 | 1.93 | attention |
| `conf_labram_A_r0_f2_s2_pre` | done | 15 / 23 | 2.79 | 3.14 | attention |
| `conf_labram_A_r0_f2_s3_scratch` | done | 3 / 13 | 1.43 | 1.78 | attention |
| `conf_labram_A_r0_f2_s3_pre` | done | 14 / 22 | 2.52 | 2.89 | attention |
| `conf_labram_A_r0_f2_s4_scratch` | done | 5 / 13 | 1.46 | 1.81 | attention |
| `conf_labram_A_r0_f2_s4_pre` | done | 16 / 24 | 2.87 | 3.23 | attention |
| `conf_labram_A_r0_f3_s2_scratch` | done | 16 / 24 | 2.85 | 3.20 | attention |
| `conf_labram_A_r0_f3_s2_pre` | done | 23 / 31 | 3.75 | 4.11 | attention |
| `conf_labram_A_r0_f3_s3_scratch` | done | 9 / 17 | 1.88 | 2.24 | attention |
| `conf_labram_A_r0_f3_s3_pre` | done | 11 / 19 | 2.20 | 2.56 | attention |
| `conf_labram_A_r0_f3_s4_scratch` | done | 39 / 45 | 5.43 | 5.78 | attention |
| `conf_labram_A_r0_f3_s4_pre` | done | 12 / 20 | 2.32 | 2.68 | attention |
| `conf_labram_A_r0_f4_s2_scratch` | done | 19 / 27 | 3.35 | 3.71 | attention |
| `conf_labram_A_r0_f4_s2_pre` | done | 10 / 18 | 2.09 | 2.45 | attention |
| `conf_labram_A_r0_f4_s3_scratch` | done | 30 / 38 | 4.72 | 5.08 | attention |
| `conf_labram_A_r0_f4_s3_pre` | done | 9 / 17 | 1.94 | 2.30 | attention |
| `conf_labram_A_r0_f4_s4_scratch` | done | 6 / 14 | 1.60 | 1.96 | attention |
| `conf_labram_A_r0_f4_s4_pre` | done | 9 / 17 | 1.92 | 2.28 | attention |
| `conf_labram_A_r1_f0_s2_scratch` | done | 6 / 14 | 1.58 | 1.93 | attention |
| `conf_labram_A_r1_f0_s2_pre` | done | 13 / 21 | 2.49 | 2.84 | attention |
| `conf_labram_A_r1_f0_s3_scratch` | done | 6 / 14 | 1.60 | 1.95 | attention |
| `conf_labram_A_r1_f0_s3_pre` | done | 9 / 17 | 1.94 | 2.29 | attention |
| `conf_labram_A_r1_f0_s4_scratch` | done | 6 / 14 | 1.56 | 1.92 | attention |
| `conf_labram_A_r1_f0_s4_pre` | done | 24 / 32 | 3.94 | 4.29 | attention |
| `conf_labram_A_r1_f1_s2_scratch` | done | 31 / 39 | 4.86 | 5.21 | attention |
| `conf_labram_A_r1_f1_s2_pre` | done | 10 / 18 | 2.11 | 2.48 | attention |
| `conf_labram_A_r1_f1_s3_scratch` | done | 26 / 34 | 4.21 | 4.56 | attention |
| `conf_labram_A_r1_f1_s3_pre` | done | 5 / 13 | 1.45 | 1.80 | attention |
| `conf_labram_A_r1_f1_s4_scratch` | done | 22 / 30 | 3.74 | 4.10 | attention |
| `conf_labram_A_r1_f1_s4_pre` | done | 12 / 20 | 2.37 | 2.72 | attention |
| `conf_labram_A_r1_f2_s2_scratch` | done | 3 / 13 | 1.42 | 1.78 | attention |
| `conf_labram_A_r1_f2_s2_pre` | done | 5 / 13 | 1.43 | 1.79 | attention |
| `conf_labram_A_r1_f2_s3_scratch` | done | 9 / 17 | 1.95 | 2.30 | attention |
| `conf_labram_A_r1_f2_s3_pre` | done | 6 / 14 | 1.54 | 1.89 | attention |
| `conf_labram_A_r1_f2_s4_scratch` | done | 5 / 13 | 1.46 | 1.81 | attention |
| `conf_labram_A_r1_f2_s4_pre` | done | 6 / 14 | 1.56 | 1.91 | attention |
| `conf_labram_A_r1_f3_s2_scratch` | done | 1 / 13 | 1.48 | 1.83 | attention |
| `conf_labram_A_r1_f3_s2_pre` | done | 2 / 13 | 1.43 | 1.79 | attention |
| `conf_labram_A_r1_f3_s3_scratch` | done | 3 / 13 | 1.46 | 1.81 | attention |
| `conf_labram_A_r1_f3_s3_pre` | done | 32 / 40 | 5.00 | 5.36 | attention |
| `conf_labram_A_r1_f3_s4_scratch` | done | 3 / 13 | 1.51 | 1.87 | attention |
| `conf_labram_A_r1_f3_s4_pre` | done | 22 / 30 | 3.68 | 4.04 | attention |
| `conf_labram_A_r1_f4_s2_scratch` | done | 34 / 42 | 5.50 | 5.86 | attention |
| `conf_labram_A_r1_f4_s2_pre` | done | 10 / 18 | 2.11 | 2.46 | attention |
| `conf_labram_A_r1_f4_s3_scratch` | done | 6 / 14 | 1.60 | 1.97 | attention |
| `conf_labram_A_r1_f4_s3_pre` | done | 6 / 14 | 1.57 | 1.94 | attention |
| `conf_labram_A_r1_f4_s4_scratch` | done | 23 / 31 | 3.80 | 4.16 | attention |
| `conf_labram_A_r1_f4_s4_pre` | done | 1 / 13 | 1.53 | 1.90 | attention |
| `conf_labram_A_r2_f0_s2_scratch` | done | 20 / 28 | 3.76 | 4.12 | attention |
| `conf_labram_A_r2_f0_s2_pre` | done | 15 / 23 | 2.83 | 3.20 | attention |
| `conf_labram_A_r2_f0_s3_scratch` | done | 5 / 13 | 1.52 | 1.89 | attention |
| `conf_labram_A_r2_f0_s3_pre` | done | 13 / 21 | 2.57 | 2.94 | attention |
| `conf_labram_A_r2_f0_s4_scratch` | done | 5 / 13 | 1.49 | 1.85 | attention |
| `conf_labram_A_r2_f0_s4_pre` | done | 11 / 19 | 2.32 | 2.69 | attention |
| `conf_labram_A_r2_f1_s2_scratch` | done | 6 / 14 | 1.62 | 2.00 | attention |
| `conf_labram_A_r2_f1_s2_pre` | done | 3 / 13 | 1.48 | 1.84 | attention |
| `conf_labram_A_r2_f1_s3_scratch` | done | 6 / 14 | 1.63 | 2.00 | attention |
| `conf_labram_A_r2_f1_s3_pre` | done | 7 / 15 | 1.80 | 2.17 | attention |
| `conf_labram_A_r2_f1_s4_scratch` | done | 6 / 14 | 1.61 | 1.98 | attention |
| `conf_labram_A_r2_f1_s4_pre` | done | 6 / 14 | 1.67 | 2.02 | attention |
| `conf_labram_A_r2_f2_s2_scratch` | done | 26 / 34 | 4.14 | 4.50 | attention |
| `conf_labram_A_r2_f2_s2_pre` | done | 15 / 23 | 2.75 | 3.10 | attention |
| `conf_labram_A_r2_f2_s3_scratch` | done | 18 / 26 | 3.29 | 3.65 | attention |
| `conf_labram_A_r2_f2_s3_pre` | done | 9 / 17 | 1.96 | 2.31 | attention |
| `conf_labram_A_r2_f2_s4_scratch` | done | 19 / 27 | 3.21 | 3.58 | attention |
| `conf_labram_A_r2_f2_s4_pre` | done | 13 / 21 | 2.44 | 2.80 | attention |
| `conf_labram_A_r2_f3_s2_scratch` | done | 6 / 14 | 1.55 | 1.91 | attention |
| `conf_labram_A_r2_f3_s2_pre` | done | 12 / 20 | 2.38 | 2.74 | attention |
| `conf_labram_A_r2_f3_s3_scratch` | done | 5 / 13 | 1.42 | 1.77 | attention |
| `conf_labram_A_r2_f3_s3_pre` | done | 12 / 20 | 2.34 | 2.70 | attention |
| `conf_labram_A_r2_f3_s4_scratch` | done | 4 / 13 | 1.41 | 1.77 | attention |
| `conf_labram_A_r2_f3_s4_pre` | done | 7 / 15 | 1.64 | 1.99 | attention |
| `conf_labram_A_r2_f4_s2_scratch` | done | 6 / 14 | 1.58 | 1.94 | attention |
| `conf_labram_A_r2_f4_s2_pre` | done | 1 / 13 | 1.46 | 1.82 | attention |
| `conf_labram_A_r2_f4_s3_scratch` | done | 6 / 14 | 1.57 | 1.93 | attention |
| `conf_labram_A_r2_f4_s3_pre` | done | 8 / 16 | 1.82 | 2.18 | attention |
| `conf_labram_A_r2_f4_s4_scratch` | done | 1 / 13 | 1.42 | 1.77 | attention |
| `conf_labram_A_r2_f4_s4_pre` | done | 1 / 13 | 1.44 | 1.79 | attention |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs, counts, timings and file hashes only; no patient codes, no scores, no password |
| Tests (`pytest`) | not run: no code was changed |
| Rule 14a: no validation / test number read, printed or written | yes. The only fields read are listed under *Numbers that matter*; the merge ran without `--scores` |
| Commit and pool, first job, then all jobs | `62a949d`, `attention`; 270 / 270 |
| One machine and one commit per unit (rules 11, 12) | yes: all 6 jobs of each of the 45 units ran on PC3 at `62a949d` |
| Stage 1 archive files vs senders' SHA-256 | 9 / 9 match: hybrid s2 `b64c49491cb3`, s3 `4cdf1d09d5b5`, s4 `e23ccd409200` (PC1/20); labram s2 `bcbc57a67808` (PC2/04); labram s3 `c90eb6d6d6c4`, s4 `b192123e2475` (PC5/03); shallow s2 `c33d1cdfdea3`, s3 `21afb534d3c0`, s4 `9aa625f73430` (PC3/04). Each is 1 part; `7z t` and `7z x` both "Everything is Ok" |
| Stage 1 `.pt` vs trainers' SHA-256 | 9 / 9 match: hybrid s2 `067588558064`, s3 `e6a78c89d45a`, s4 `664f709a916a` (PC1/20); labram s2 `e40675cf7528` (PC2/04), s3 `08653fa56faf`, s4 `917163a94b41` (PC5/03); shallow s2 `990b71fb4fc9`, s3 `5e0013c844b0`, s4 `d116a6458137` (PC3/04; the copies already in `NS_CKPT` match too) |
| Package (`package.py --verify`, SSD) | "verify OK: 5166 files match MANIFEST.sha256" (2 min 40 s); MANIFEST SHA-256 `b0148b498b50…` = PC1/15 |
| Study template | `study_template.json` `7c321de26a05`, as pinned |
| Completeness merge, conf-only view (`merge.py` at `27c9e5f`, no `--scores`) | exit 0: "jobs finished 270 / 270; problems: 0"; by round: conf 270 / 270; superseded 0; Study 2 ignored 0; equivalent commits used: none; late fusion expected 0 (no Level 0 jobs in this list) |
| Completeness merge, whole `NS_RESULTS` | 270 / 270; 39 problems, all `unexpected`, all the PC3/06 fold 4 screening `_rerun1` folders in the same results folder (not in this job list); 0 problems on any `conf_` job. See *Problems and deviations* |
| Archives | per level: `7z a` "Everything is Ok"; `7z t` "Everything is Ok, Files: 450" (90 folders x 5 files: `results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`); the Drive copy's SHA-256 equals the local one |
| Errors in the run outputs | `run_L<n>.out`: 0 tracebacks, 0 CUDA allocator OOM warnings (no deep4 in this prompt) |
| 48 h rule | not triggered; 6.8 h in all |

## Code pushed to NeuroState_V2
none. The local clone `code\NeuroState_V2` was fast-forwarded to `27c9e5f` for the merge only.

## Transferred (shared Drive, `shared/TRANSFER.md`)
**Received** from `NeuroState_Transfer/stage1/` on 7 Dec, about 18:05 (the password was given in the chat): `s1_hybrid_s2/s3/s4_2026-12-07.7z`, `s1_labram_s2_2026-12-06.7z`, `s1_labram_s3/s4_2026-12-05.7z` and `s1_shallow_s2/s3/s4_2026-12-06.7z`. All checks passed (see *Checks run*).

**Sent** to `NeuroState_Transfer/predictions/` through the Drive for desktop mount, packed with `7z a -t7z -mhe=on -mx=1 -v2g -p<team password>` from `NS_RESULTS` with a pack list. The password was given in the chat; Claude Code ran 7-Zip with it, and it is in no file.
- `pred_PC3_conf_L1_2026-12-07.7z.001` (7 Dec 18:30): 1 part, 1,052,641 bytes, SHA-256 `df9d4a3620c22e1f7ff9b685aa477d595089997c2b0e508e8fee255ac03cf6c4`. Holds the 90 level 1 job folders.
- `pred_PC3_conf_L2_2026-12-07.7z.001` (7 Dec 20:51): 1 part, 1,053,153 bytes, SHA-256 `0e5e7c01f51828e6c77f373e18761ccd02dc728e40eaedacb453dea75394cd28`. Holds the 90 level 2 job folders.
- `pred_PC3_conf_L3_2026-12-08.7z.001` (8 Dec 01:01): 1 part, 1,043,025 bytes, SHA-256 `ea789d44e6bfb580572a6cadd9f245e0b384956156f55f6927dab8be7aebeb9e`. Holds the 90 level 3 job folders.
- Contents per archive: 450 files, with no `progress.pt*`. Each archive is a single part, but because of `-v2g` its name ends in `.001`; it opens with `7z x <name>.7z.001`.
- The files are in the Drive folder with matching hashes. The archives are about 1 MB each, so the uploads were well under the free Drive storage.

## Problems and deviations
- **Merge job list:** the first merge call used a 3-column list (`job_id, unit, machine`), and `merge.late_fusion` stopped with `KeyError: 'model'`. It ran again with the full `make_job_list` columns (`pc3_conf_all_full.csv`, the same 270 IDs, asserted). The merge needs these columns. This was not a code fault on another PC's side, so no change was made.
- **Merge view:** `NS_RESULTS` also holds the 39 PC3/06 fold 4 screening folders, which a merge of `conf_` jobs only reports as `unexpected`. For the clean completeness result, the merge read a folder of Windows junctions to the 270 `conf_` folders only (`merge\conf_view`, inside the workspace). Both reports are kept.
- **Archive dates:** the level 3 archive is dated 2026-12-08 (it was packed after midnight); levels 1-2 are dated 2026-12-07.
- **Archive names end in `.001`** (`-v2g`, as in PC3/06), while PC1's confirmation archives have no part suffix.

## Questions for the director
none

## Next
Waiting for the next PC3 prompt.
