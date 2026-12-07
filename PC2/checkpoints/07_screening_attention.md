# Checkpoint: PC2 / 07_screening_attention.md

Status: DONE
Date and time: 2026-12-07 04:10 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: `62a949d` (`62a949dd288a06b5516c199418c777c286b813c1`, the job commit from PC4/08; detached, clean tree). It is also the newest branch head, so the merge ran at it too.
Ops repo commit at start: 00bf11e

**Headline:** the attention rerun of folds 0-1, runs A, B and C, is complete: 78 / 78 `_rerun1` jobs done, all with `cfg.pool` = `attention`; completeness merge 78 / 78 with 0 problems.

## What was done
- **Dependencies:** PC2/06 DONE, PC4/08 DONE, `shared/DECISIONS.md` has the 6 Dec entries "screening trained with mean pooling" and "Attention rerun can start".
- **Code:** checked out `62a949d`; `train.DEFAULTS["pool"]` is `attention`. The run script checks the commit and the clean tree before each run.
- **Inputs:** already in place. The six stage 1 seed 0 checkpoints, the study template and the package MANIFEST were hashed again (see *Checks run*).
- **Claims:** `scr_r0_f0_s0` and `scr_r0_f1_s0` were already PC2's (PC2/05, ops `6ce8f4c`), and a claim covers every compared version of a unit. `run_job.owner` returns PC2 for both, so no new line was added.
- **Job lists:** `jobs.make_job_list("scr", 6 models, [R], [0], [0, 1], [0])` for R = A, B, C, with `_rerun1` added to every ID. Each ID was checked with `jobs.parse_job_id` and against the first round's list: 26 jobs per run.
- **First job alone:** `scr_eegnet_A_r0_f0_s0_scratch_rerun1`. Its `results.json` has `cfg.pool` = `attention`, so the rest was started.
- **Runs:** `python -m experiments.epilepsy.run_job --jobs <list> --machine PC2 --parallel 3`, run A, then B, then C. Up to 3 small-model jobs side by side, LaBraM alone.
- **Merge:** completeness only (`merge.py` at `62a949d` without `--scores`).
- **Send:** the 78 `_rerun1` folders, without `progress.pt*`, packed as one encrypted archive and copied to `NeuroState_Transfer/predictions/`. The password was given in the chat (rule 5a).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Job folders | `NS_RESULTS\scr_<model>_<A,B,C>_r0_f<0,1>_s0_<arm>_rerun1\` | 78 | – |
| Job lists | `NS_WORKSPACE\epilepsy\joblists\pc2_att_scr_<A,B,C>_r0_f01.csv` | 26 rows each | – |
| Merge job list (base IDs) | `NS_WORKSPACE\epilepsy\joblists\pc2_scr_ABC_r0_f01.csv` | 78 rows | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc2_att_f01_completeness\` | merge_report.json / .md | – |
| Upload copy (no `progress.pt`) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC2_scr_att_2026-12-07\` | 78 folders, 390 files, 2,670,959 bytes | – |
| Encrypted archive | `NeuroState_Transfer/predictions/pred_PC2_scr_att_2026-12-07.7z` | 907,969 bytes, 1 part | d646f7823d7e |

## Numbers that matter
**Source:** each job's `results.json` (`status`, `machine`, `code`, `resumed`, `fit_minutes`, `minutes`, `cfg.pool`, `environment.gpu`) and the epoch counters (`st.best_epoch`, `st.epoch`) in its `progress.pt`. No validation or test value was read or printed.

**Patients per job** (from the job logs; the same in all 13 jobs of a fold and run):
- Fit: run A 135 (68 epilepsy), run B 710 (643), run C 1,859 (643).
- All runs: val 24 (12), T1 40 (20), T2 148 (0), T3 28 (28) in fold 0 and 27 (27) in fold 1.

**Wall time per run** (`--parallel 3`; the runner reported "26 job(s): 26 done or skipped, 0 not" for each):

| Run | Wall time | Start - end (local, 7 Dec) | Sum of job minutes, fold 0 / fold 1 | First round, mean pool (PC2/05, 06) |
|---|---|---|---|---|
| A | 737 s (12.3 min) | 01:42 - 01:55 | 8.5 / 6.9 | 20.4 min |
| B | 2,614 s (43.6 min) | 01:55 - 02:38 | 35.2 / 28.2 | 91.7 min |
| C | 5,363 s (89.4 min) | 02:38 - 04:07 | 77.4 / 64.7 | 170.3 min |

Run A's wall time leaves out the first job, which ran alone before it (0.25 job min). Its job minutes are in the sum.

| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool |
|---|---|---|---|---|---|
| `scr_eegnet_A_r0_f0_s0_scratch_rerun1` | done | 7 / 15 | 0.18 | 0.25 | attention |
| `scr_eegnet_A_r0_f0_s0_pre_rerun1` | done | 6 / 14 | 0.17 | 0.28 | attention |
| `scr_deep4_A_r0_f0_s0_scratch_rerun1` | done | 9 / 17 | 0.23 | 0.32 | attention |
| `scr_deep4_A_r0_f0_s0_pre_rerun1` | done | 1 / 13 | 0.17 | 0.26 | attention |
| `scr_shallow_A_r0_f0_s0_scratch_rerun1` | done | 11 / 19 | 0.29 | 0.43 | attention |
| `scr_shallow_A_r0_f0_s0_pre_rerun1` | done | 3 / 13 | 0.23 | 0.37 | attention |
| `scr_hybrid_A_r0_f0_s0_scratch_rerun1` | done | 9 / 17 | 0.36 | 0.55 | attention |
| `scr_hybrid_A_r0_f0_s0_pre_rerun1` | done | 5 / 13 | 0.23 | 0.38 | attention |
| `scr_seqcnn_A_r0_f0_s0_scratch_rerun1` | done | 1 / 9 | 0.12 | 0.22 | attention |
| `scr_seqcnn_A_r0_f0_s0_pre_rerun1` | done | 1 / 13 | 0.14 | 0.22 | attention |
| `scr_labram_A_r0_f0_s0_scratch_rerun1` | done | 14 / 22 | 1.24 | 1.46 | attention |
| `scr_labram_A_r0_f0_s0_pre_rerun1` | done | 11 / 19 | 1.06 | 1.27 | attention |
| `scr_labram_A_r0_f0_s0_rand_rerun1` | done | 31 / 39 | 2.28 | 2.50 | attention |
| `scr_eegnet_A_r0_f1_s0_scratch_rerun1` | done | 1 / 9 | 0.14 | 0.23 | attention |
| `scr_eegnet_A_r0_f1_s0_pre_rerun1` | done | 1 / 13 | 0.17 | 0.25 | attention |
| `scr_deep4_A_r0_f1_s0_scratch_rerun1` | done | 4 / 12 | 0.17 | 0.26 | attention |
| `scr_deep4_A_r0_f1_s0_pre_rerun1` | done | 12 / 20 | 0.28 | 0.38 | attention |
| `scr_shallow_A_r0_f1_s0_scratch_rerun1` | done | 6 / 14 | 0.24 | 0.36 | attention |
| `scr_shallow_A_r0_f1_s0_pre_rerun1` | done | 1 / 13 | 0.22 | 0.35 | attention |
| `scr_hybrid_A_r0_f1_s0_scratch_rerun1` | done | 1 / 9 | 0.20 | 0.35 | attention |
| `scr_hybrid_A_r0_f1_s0_pre_rerun1` | done | 1 / 13 | 0.26 | 0.41 | attention |
| `scr_seqcnn_A_r0_f1_s0_scratch_rerun1` | done | 5 / 13 | 0.16 | 0.28 | attention |
| `scr_seqcnn_A_r0_f1_s0_pre_rerun1` | done | 4 / 13 | 0.12 | 0.19 | attention |
| `scr_labram_A_r0_f1_s0_scratch_rerun1` | done | 3 / 13 | 0.69 | 0.91 | attention |
| `scr_labram_A_r0_f1_s0_pre_rerun1` | done | 23 / 31 | 1.79 | 2.01 | attention |
| `scr_labram_A_r0_f1_s0_rand_rerun1` | done | 2 / 13 | 0.69 | 0.91 | attention |
| `scr_eegnet_B_r0_f0_s0_scratch_rerun1` | done | 13 / 21 | 2.08 | 2.20 | attention |
| `scr_eegnet_B_r0_f0_s0_pre_rerun1` | done | 6 / 14 | 1.45 | 1.56 | attention |
| `scr_deep4_B_r0_f0_s0_scratch_rerun1` | done | 2 / 10 | 1.11 | 1.24 | attention |
| `scr_deep4_B_r0_f0_s0_pre_rerun1` | done | 1 / 13 | 1.26 | 1.36 | attention |
| `scr_shallow_B_r0_f0_s0_scratch_rerun1` | done | 1 / 9 | 0.89 | 1.01 | attention |
| `scr_shallow_B_r0_f0_s0_pre_rerun1` | done | 19 / 27 | 2.57 | 2.71 | attention |
| `scr_hybrid_B_r0_f0_s0_scratch_rerun1` | done | 8 / 16 | 2.63 | 2.81 | attention |
| `scr_hybrid_B_r0_f0_s0_pre_rerun1` | done | 9 / 17 | 2.75 | 2.91 | attention |
| `scr_seqcnn_B_r0_f0_s0_scratch_rerun1` | done | 9 / 17 | 1.41 | 1.50 | attention |
| `scr_seqcnn_B_r0_f0_s0_pre_rerun1` | done | 1 / 13 | 1.01 | 1.09 | attention |
| `scr_labram_B_r0_f0_s0_scratch_rerun1` | done | 6 / 14 | 4.46 | 4.68 | attention |
| `scr_labram_B_r0_f0_s0_pre_rerun1` | done | 7 / 15 | 4.86 | 5.08 | attention |
| `scr_labram_B_r0_f0_s0_rand_rerun1` | done | 12 / 20 | 6.88 | 7.09 | attention |
| `scr_eegnet_B_r0_f1_s0_scratch_rerun1` | done | 2 / 10 | 0.94 | 1.04 | attention |
| `scr_eegnet_B_r0_f1_s0_pre_rerun1` | done | 1 / 13 | 1.18 | 1.28 | attention |
| `scr_deep4_B_r0_f1_s0_scratch_rerun1` | done | 1 / 9 | 0.93 | 1.04 | attention |
| `scr_deep4_B_r0_f1_s0_pre_rerun1` | done | 4 / 13 | 1.25 | 1.37 | attention |
| `scr_shallow_B_r0_f1_s0_scratch_rerun1` | done | 6 / 14 | 1.34 | 1.47 | attention |
| `scr_shallow_B_r0_f1_s0_pre_rerun1` | done | 9 / 17 | 1.61 | 1.73 | attention |
| `scr_hybrid_B_r0_f1_s0_scratch_rerun1` | done | 1 / 9 | 1.41 | 1.59 | attention |
| `scr_hybrid_B_r0_f1_s0_pre_rerun1` | done | 6 / 14 | 2.06 | 2.21 | attention |
| `scr_seqcnn_B_r0_f1_s0_scratch_rerun1` | done | 6 / 14 | 1.25 | 1.36 | attention |
| `scr_seqcnn_B_r0_f1_s0_pre_rerun1` | done | 1 / 13 | 0.99 | 1.06 | attention |
| `scr_labram_B_r0_f1_s0_scratch_rerun1` | done | 7 / 15 | 4.87 | 5.09 | attention |
| `scr_labram_B_r0_f1_s0_pre_rerun1` | done | 6 / 14 | 4.46 | 4.68 | attention |
| `scr_labram_B_r0_f1_s0_rand_rerun1` | done | 3 / 13 | 4.05 | 4.27 | attention |
| `scr_eegnet_C_r0_f0_s0_scratch_rerun1` | done | 3 / 11 | 2.83 | 2.95 | attention |
| `scr_eegnet_C_r0_f0_s0_pre_rerun1` | done | 3 / 13 | 3.29 | 3.38 | attention |
| `scr_deep4_C_r0_f0_s0_scratch_rerun1` | done | 4 / 12 | 3.07 | 3.18 | attention |
| `scr_deep4_C_r0_f0_s0_pre_rerun1` | done | 1 / 13 | 3.06 | 3.18 | attention |
| `scr_shallow_C_r0_f0_s0_scratch_rerun1` | done | 20 / 28 | 6.71 | 6.86 | attention |
| `scr_shallow_C_r0_f0_s0_pre_rerun1` | done | 1 / 13 | 3.04 | 3.17 | attention |
| `scr_hybrid_C_r0_f0_s0_scratch_rerun1` | done | 2 / 10 | 4.31 | 4.50 | attention |
| `scr_hybrid_C_r0_f0_s0_pre_rerun1` | done | 26 / 34 | 11.66 | 11.79 | attention |
| `scr_seqcnn_C_r0_f0_s0_scratch_rerun1` | done | 4 / 12 | 3.14 | 3.27 | attention |
| `scr_seqcnn_C_r0_f0_s0_pre_rerun1` | done | 1 / 13 | 3.00 | 3.11 | attention |
| `scr_labram_C_r0_f0_s0_scratch_rerun1` | done | 9 / 17 | 10.47 | 10.69 | attention |
| `scr_labram_C_r0_f0_s0_pre_rerun1` | done | 9 / 17 | 10.46 | 10.68 | attention |
| `scr_labram_C_r0_f0_s0_rand_rerun1` | done | 9 / 17 | 10.45 | 10.67 | attention |
| `scr_eegnet_C_r0_f1_s0_scratch_rerun1` | done | 2 / 10 | 2.32 | 2.42 | attention |
| `scr_eegnet_C_r0_f1_s0_pre_rerun1` | done | 6 / 14 | 3.19 | 3.30 | attention |
| `scr_deep4_C_r0_f1_s0_scratch_rerun1` | done | 1 / 9 | 2.22 | 2.35 | attention |
| `scr_deep4_C_r0_f1_s0_pre_rerun1` | done | 1 / 13 | 3.07 | 3.18 | attention |
| `scr_shallow_C_r0_f1_s0_scratch_rerun1` | done | 11 / 19 | 4.41 | 4.53 | attention |
| `scr_shallow_C_r0_f1_s0_pre_rerun1` | done | 1 / 13 | 3.05 | 3.18 | attention |
| `scr_hybrid_C_r0_f1_s0_scratch_rerun1` | done | 1 / 9 | 4.00 | 4.21 | attention |
| `scr_hybrid_C_r0_f1_s0_pre_rerun1` | done | 13 / 21 | 8.17 | 8.35 | attention |
| `scr_seqcnn_C_r0_f1_s0_scratch_rerun1` | done | 12 / 20 | 4.94 | 5.07 | attention |
| `scr_seqcnn_C_r0_f1_s0_pre_rerun1` | done | 13 / 21 | 5.03 | 5.11 | attention |
| `scr_labram_C_r0_f1_s0_scratch_rerun1` | done | 1 / 13 | 7.48 | 7.70 | attention |
| `scr_labram_C_r0_f1_s0_pre_rerun1` | done | 4 / 13 | 7.46 | 7.68 | attention |
| `scr_labram_C_r0_f1_s0_rand_rerun1` | done | 1 / 13 | 7.45 | 7.67 | attention |

- The epoch counts include the 5 head epochs of the `pre` arms and of every LaBraM arm.
- **All 78 jobs:** machine PC2, GPU NVIDIA GeForce RTX 5070, commit `62a949d`, `dirty: false`, `resumed: false`, pool `attention`.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs and aggregate counts only; no patient IDs, scores or password |
| No validation / test number read, printed or written | yes: only status, epochs, minutes, pool, GPU, commit, patient counts and the merge's completeness fields |
| Pool in the first job, then in all jobs | `attention`; 78 / 78 |
| One commit per unit (rule 11) | yes, `62a949d` in all 78 |
| Stage 1 `.pt` vs PC1/13, PC1/14 | 6 / 6 match (`128b81c98f50` eegnet, `e2a45f2f2b05` deep4, `09fd9cd19be3` shallow, `d00356df88bf` labram, `7fe3e7943c1f` hybrid, `13b18a78052a` seqcnn) |
| Study template | `7c321de26a05`, loads with the pinned SHA-256 as (4, 19) |
| Package MANIFEST SHA-256 vs PC1/15 | match, `b0148b498b50`. The full `--verify` passed in PC2/06 and was not repeated; `NS_DATA` has been read-only since |
| Completeness merge (`merge.py` at `62a949d`, no `--scores`) | finished 78 / 78; problems: 0 (pool 0); superseded: 78, the mean-pool originals, each replaced by its `_rerun1` |
| Late fusion | 0 / 12 complete: it needs PC4's Level 0 jobs, which are not merged here. Expected |
| Archive | `7z t` with the password: 390 files, "Everything is Ok"; a wrong password gives "Cannot open encrypted archive" |
| SHA-256 on the Drive mount = local | yes |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
**Sent** to `NeuroState_Transfer/predictions/` on 7 Dec 2026 at 04:09, through the Drive for desktop mount:
- `pred_PC2_scr_att_2026-12-07.7z`: 1 part, 907,969 bytes, SHA-256 `d646f7823d7edf965c8dd39b7c34c877f9d2b2949f07966459f9932fe9e06b98`
- Contents: the 78 `_rerun1` job folders (`results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`). No mean-pool folder.
- Packed with `7z a -t7z -mhe=on -mx=1 -p<password>`. The password was given in the chat.
- Upload finished: Drive lists the file in `predictions/` at 907,969 bytes, the same as local (checked with the Drive connector).

## Problems and deviations
- The prompt says `NeuroState_Transfer/pred/`, but the Drive folder is `predictions/`, as in `shared/TRANSFER.md` and PC2/05-06. The archive went there.
- The 78 mean-pool originals stay in `NS_RESULTS`, unused, as decided on 6 Dec.

## Questions for the director
none

## Next
Waiting for the next PC2 prompt.
