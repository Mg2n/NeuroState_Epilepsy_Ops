# Checkpoint: PC3 / 06_screening_attention.md

Status: DONE
Date and time: 2026-12-07 08:35 (local, +03)
Machine: PC3 (NVIDIA GeForce RTX 3060 Ti, 8 GB)
Who ran it: Mohammed, via Claude Code
NeuroState_V2 commit used: `62a949d` (`62a949dd288a06b5516c199418c777c286b813c1`, the job commit from PC4/08; detached worktree, clean tree). It is also the newest branch head, so the merge ran at it too.
Ops repo commit at start: 00bf11e

**Headline:** the attention rerun of fold 4, runs A, B and C, is complete. All 39 `_rerun1` jobs are done, and every one has `cfg.pool` = `attention`. The completeness merge shows 39 / 39 with 0 problems. The archive is on Drive in `predictions/`.

## What was done
- **Dependencies:** PC3/05 DONE, PC4/08 DONE, and `shared/DECISIONS.md` has the 6 Dec entry "screening trained with mean pooling".
- **Code:** `62a949d` was checked out as a separate worktree (`code\NeuroState_V2_62a949d`). `train.DEFAULTS["pool"]` is `attention`. The queue script runs every job from that worktree.
- **Patch first:** `package_patch_tuegy_2026-12-05` (2 parts) was downloaded and checked against PC1/15, then applied to the package on F: with `package.py --apply-patch` at `62a949d`, keeping a backup of the replaced files in the workspace. The result: 616 files, "patch applied, verify OK: 5166 files". The new MANIFEST SHA-256 equals PC1/15's, and the package is read-only again.
- **Inputs:** the six stage 1 seed 0 checkpoints and the study template were downloaded (rule 5a: the user typed the password) and checked against PC1/13 and PC1/14 (see *Checks run*).
- **Claims:** `scr_att_A_r0_f4`, `scr_att_B_r0_f4` and `scr_att_C_r0_f4` were added to `PC3/units/claims.md` (ops `1da71d3`) before any job ran. The runner's unit name, `scr_r0_f4_s0`, is already PC1's from the mean-pool round, so PC3 used per-run names (see *Problems and deviations*).
- **Job lists:** `pc3_att_scr_<A,B,C>_r0_f4.csv`, 13 jobs each: eegnet, shallow, hybrid, seqcnn and deep4 with `scratch` and `pre`, and labram with `scratch`, `pre` and `rand`, each ID ending in `_rerun1`. Every ID parses with `jobs.parse_job_id`, and all 39 are distinct.
- **First job alone:** `scr_eegnet_A_r0_f4_s0_scratch_rerun1`. Its `results.json` has `cfg.pool` = `attention`, so the rest were started.
- **Runs:** one background queue (`tools\pc3_att_queue.sh`) ran `python -m experiments.epilepsy.run_job --jobs <list> --machine PC3 --parallel 2` for run A, then B, then C. Up to 2 small-model jobs ran side by side (the RAM limit, PC3/02); LaBraM ran alone. The prompt's 48 h rule was built into the script but never triggered.
- **Merge:** completeness only (`merge.py` at `62a949d`, without `--scores`).
- **Send:** the 39 `_rerun1` folders, without `progress.pt*`, packed by the user as one encrypted archive into `NeuroState_Transfer/predictions/` (rule 5a: the user typed the password).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Job folders | `NS_RESULTS\scr_<model>_<A,B,C>_r0_f4_s0_<arm>_rerun1\` | 39 | – |
| Job lists | `NS_WORKSPACE\epilepsy\joblists\pc3_att_scr_<A,B,C>_r0_f4.csv` | 13 rows each | – |
| Merge job list (base IDs) | `NS_WORKSPACE\epilepsy\joblists\pc3_scr_ABC_r0_f4.csv` | 39 rows | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc3_att_f4_completeness\` | merge_report.json / .md | – |
| Queue log, run outputs | `NS_WORKSPACE\epilepsy\logs\att\` (`queue.log`, `first_job.out`, `run_<A,B,C>.out`) | 5 files | – |
| Pack list (no `progress.pt`) | `NS_WORKSPACE\epilepsy\transfer_out\pred_PC3_scr_att_files.txt` | 195 files, 1,351,009 bytes | – |
| Encrypted archive | `NeuroState_Transfer/predictions/pred_PC3_scr_att_2026-12-07.7z.001` | 460,865 bytes, 1 part | d6c5886c3b85 |
| Patch backup (replaced package files) | `NS_WORKSPACE\epilepsy\patch_backup\` | 615 files, 3.54 GB | – |

## Numbers that matter
**Source:** each job's `results.json` (`status`, `machine`, `code`, `resumed`, `fit_minutes`, `minutes`, `cfg.pool`, `environment.gpu`, `package.manifest_sha256`) and the epoch counters (`st.best_epoch`, `st.epoch`) in its `progress.pt`. No validation or test value was read or printed.

**Patients per job** (from the job logs; the same in all 13 jobs of a run):
- Fit: run A 136 (68 epilepsy), run B 711 (643), run C 1,860 (643).
- All runs: val 24 (12), T1 39 (20), T2 148 (0), T3 30 (30).

**Wall time per run** (from `queue.log`, `--parallel 2`; the runner reported "13 job(s): 13 done or skipped, 0 not" for each run, exit 0):

| Run | Wall time | Start - end (local, 7 Dec) | Sum of job minutes |
|---|---|---|---|
| A | 733 s (12.2 min) | 02:21:51 - 02:34:04 | 13.8 |
| B | 2,405 s (40.1 min) | 02:34:05 - 03:14:10 | 47.5 |
| C | 5,096 s (84.9 min) | 03:14:10 - 04:39:06 | 107.2 |
| All | 137 min | 02:21:51 - 04:39:06 | 168.5 |

Run A's wall time leaves out the first job, which ran alone before the queue (0.46 job min, 02:21:06 - 02:21:34). Its job minutes are in the sum.

| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool |
|---|---|---|---|---|---|
| `scr_eegnet_A_r0_f4_s0_scratch_rerun1` | done | 10 / 18 | 0.35 | 0.46 | attention |
| `scr_eegnet_A_r0_f4_s0_pre_rerun1` | done | 1 / 13 | 0.18 | 0.27 | attention |
| `scr_shallow_A_r0_f4_s0_scratch_rerun1` | done | 2 / 10 | 0.26 | 0.34 | attention |
| `scr_shallow_A_r0_f4_s0_pre_rerun1` | done | 21 / 29 | 0.42 | 0.51 | attention |
| `scr_hybrid_A_r0_f4_s0_scratch_rerun1` | done | 16 / 24 | 0.56 | 0.81 | attention |
| `scr_hybrid_A_r0_f4_s0_pre_rerun1` | done | 1 / 13 | 0.28 | 0.45 | attention |
| `scr_seqcnn_A_r0_f4_s0_scratch_rerun1` | done | 3 / 11 | 0.14 | 0.23 | attention |
| `scr_seqcnn_A_r0_f4_s0_pre_rerun1` | done | 8 / 16 | 0.17 | 0.27 | attention |
| `scr_deep4_A_r0_f4_s0_scratch_rerun1` | done | 10 / 18 | 0.36 | 0.46 | attention |
| `scr_deep4_A_r0_f4_s0_pre_rerun1` | done | 11 / 19 | 0.36 | 0.44 | attention |
| `scr_labram_A_r0_f4_s0_scratch_rerun1` | done | 29 / 37 | 4.59 | 4.95 | attention |
| `scr_labram_A_r0_f4_s0_pre_rerun1` | done | 10 / 18 | 2.13 | 2.49 | attention |
| `scr_labram_A_r0_f4_s0_rand_rerun1` | done | 7 / 15 | 1.73 | 2.09 | attention |
| `scr_eegnet_B_r0_f4_s0_scratch_rerun1` | done | 3 / 11 | 1.40 | 1.51 | attention |
| `scr_eegnet_B_r0_f4_s0_pre_rerun1` | done | 1 / 13 | 1.58 | 1.67 | attention |
| `scr_shallow_B_r0_f4_s0_scratch_rerun1` | done | 4 / 12 | 1.05 | 1.14 | attention |
| `scr_shallow_B_r0_f4_s0_pre_rerun1` | done | 6 / 14 | 1.21 | 1.29 | attention |
| `scr_hybrid_B_r0_f4_s0_scratch_rerun1` | done | 3 / 11 | 2.13 | 2.35 | attention |
| `scr_hybrid_B_r0_f4_s0_pre_rerun1` | done | 4 / 13 | 2.20 | 2.37 | attention |
| `scr_seqcnn_B_r0_f4_s0_scratch_rerun1` | done | 5 / 13 | 1.44 | 1.56 | attention |
| `scr_seqcnn_B_r0_f4_s0_pre_rerun1` | done | 6 / 14 | 1.34 | 1.44 | attention |
| `scr_deep4_B_r0_f4_s0_scratch_rerun1` | done | 4 / 12 | 1.50 | 1.60 | attention |
| `scr_deep4_B_r0_f4_s0_pre_rerun1` | done | 8 / 16 | 1.79 | 1.88 | attention |
| `scr_labram_B_r0_f4_s0_scratch_rerun1` | done | 13 / 21 | 13.34 | 13.69 | attention |
| `scr_labram_B_r0_f4_s0_pre_rerun1` | done | 1 / 13 | 7.40 | 7.76 | attention |
| `scr_labram_B_r0_f4_s0_rand_rerun1` | done | 7 / 15 | 8.91 | 9.27 | attention |
| `scr_eegnet_C_r0_f4_s0_scratch_rerun1` | done | 13 / 21 | 6.15 | 6.28 | attention |
| `scr_eegnet_C_r0_f4_s0_pre_rerun1` | done | 1 / 13 | 3.90 | 4.01 | attention |
| `scr_shallow_C_r0_f4_s0_scratch_rerun1` | done | 10 / 18 | 5.08 | 5.20 | attention |
| `scr_shallow_C_r0_f4_s0_pre_rerun1` | done | 3 / 13 | 3.71 | 3.82 | attention |
| `scr_hybrid_C_r0_f4_s0_scratch_rerun1` | done | 3 / 11 | 6.82 | 7.06 | attention |
| `scr_hybrid_C_r0_f4_s0_pre_rerun1` | done | 1 / 13 | 7.95 | 8.20 | attention |
| `scr_seqcnn_C_r0_f4_s0_scratch_rerun1` | done | 4 / 12 | 3.90 | 4.06 | attention |
| `scr_seqcnn_C_r0_f4_s0_pre_rerun1` | done | 6 / 14 | 4.38 | 4.53 | attention |
| `scr_deep4_C_r0_f4_s0_scratch_rerun1` | done | 1 / 9 | 3.40 | 3.51 | attention |
| `scr_deep4_C_r0_f4_s0_pre_rerun1` | done | 2 / 13 | 3.69 | 3.82 | attention |
| `scr_labram_C_r0_f4_s0_scratch_rerun1` | done | 11 / 19 | 21.68 | 22.09 | attention |
| `scr_labram_C_r0_f4_s0_pre_rerun1` | done | 10 / 18 | 20.31 | 20.70 | attention |
| `scr_labram_C_r0_f4_s0_rand_rerun1` | done | 1 / 13 | 13.51 | 13.89 | attention |

- The epoch counts include the 5 head epochs of the `pre` arms and of every LaBraM arm.
- **All 39 jobs:** machine PC3, GPU NVIDIA GeForce RTX 3060 Ti, commit `62a949d`, `dirty: false`, `resumed: false`, `st.done: true`, pool `attention`, package MANIFEST `b0148b498b50`.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs and aggregate counts only; no patient IDs, scores or password |
| No validation / test number read, printed or written | yes: only status, epochs, minutes, pool, GPU, commit, patient counts and the merge's completeness fields. `progress.pt` was read for `best_epoch` / `epoch` only, never `history` or `best_auc` |
| Pool in the first job, then in all jobs | `attention`; 39 / 39 |
| One commit per unit (rule 11) | yes, `62a949d` in all 39, all on PC3 |
| Patch parts vs PC1/15 | 2 / 2 match (`ba4b2235…` .001, `79fabb01…` .002) |
| Patch applied, `--verify` | "patch applied, verify OK: 5166 files"; MANIFEST `b0148b498b50…` = PC1/15 |
| Stage 1 `.pt` vs PC1/13, PC1/14 | 6 / 6 match (`128b81c98f50` eegnet, `e2a45f2f2b05` deep4, `09fd9cd19be3` shallow, `d00356df88bf` labram, `7fe3e7943c1f` hybrid, `13b18a78052a` seqcnn) |
| Study template | `7c321de26a05`, as pinned; template archive `2acfb7efa712` matched the sender's hash |
| Completeness merge (`merge.py` at `62a949d`, no `--scores`) | finished 39 / 39; problems: 0 (pool 0); superseded: 0 (the mean-pool fold 4 originals are on PC1, not in PC3's results folder) |
| Late fusion | 0 / 6 complete: it needs the Level 0 jobs, which are not merged here. Expected |
| 48 h rule | not triggered; 137 min in all |
| Archive | the user's `7z a` ended with "Everything is Ok"; a wrong password gives "Cannot open encrypted archive. Wrong password?" (names hidden, `-mhe=on`) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
**Received** from `NeuroState_Transfer` (rule 5a: the user typed the password; every archive matched its sender's SHA-256; each 7-Zip extract ended with "Everything is Ok"):
- `package/package_patch_tuegy_2026-12-05` (2 parts, from PC1/15): 616 files, 3,793,487,733 bytes unpacked.
- The six stage 1 seed 0 archives (PC1/13) and the study template archive (PC1/14).

**Sent** to `NeuroState_Transfer/predictions/` on 7 Dec 2026 at 08:30, through the Drive for desktop mount:
- `pred_PC3_scr_att_2026-12-07.7z.001`: 1 part, 460,865 bytes, SHA-256 `d6c5886c3b85b5c3ecb82a809087f3e17eba3fe0214500ae840b01c2b919b92b`
- Contents: the 39 `_rerun1` job folders (`results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`), 195 files, 1,351,009 bytes. No `progress.pt*`, no mean-pool folder.
- Packed with `7z a -t7z -mhe=on -mx=1 -v2g -p` from `NS_RESULTS`, with the pack list above. The user typed the password at the prompt; Claude Code never saw it.
- The archive is a single part, but because of `-v2g` its name ends in `.001`. It opens with `7z x pred_PC3_scr_att_2026-12-07.7z.001`.

## Problems and deviations
- **Claim names:** `run_job` groups these jobs under the unit `scr_r0_f4_s0`, which PC1 already holds from the mean-pool round. So PC3 claimed `scr_att_<A,B,C>_r0_f4`, with a note in `claims.md`. Every compared version of the attention rerun of fold 4 ran on PC3 (rule 11).
- **Drive folder:** the prompt says `NeuroState_Transfer/pred/`, but the Drive folder is `predictions/`, as in `shared/TRANSFER.md` and PC2/07. The archive went there.
- **CUDA allocator warnings in the deep4 jobs:** the run outputs hold 70 `CUDACachingAllocator ... memory allocation failed with OOM` warnings. Each is a single request of 8.5-9.2 GB, which is more than the card's 8 GB, so it can never succeed. By timestamp, they all fall while a deep4 job was running (A: 12, B: 30, C: 28). They are warnings only: no exception, no failed or resumed job, and every deep4 job finished with `done`. They are most likely cuDNN workspace probes that fall back to an algorithm that fits (rule 19: sysmem fallback is off, so nothing spilled to system RAM). Earlier PC3 deep4 runs didn't send stderr to a file, so there's nothing to compare against.
- The first job ran on its own before the queue (to check the pool), and the queue skipped it as done.

## Questions for the director
- Is the per-run claim naming (`scr_att_<R>_r0_f4`) fine, or should the claim be written differently for the record?

## Next
Waiting for the next PC3 prompt.
