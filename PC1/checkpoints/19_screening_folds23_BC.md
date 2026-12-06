# Checkpoint: PC1 / 19_screening_folds23_BC

Status: DONE
Date and time: 2026-12-07 01:50
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: `62a949d` (`62a949dd288a06b5516c199418c777c286b813c1`, PC4/08's job commit of the attention rerun; detached, clean tree). It is also the newest branch head, so the merge ran at it too.
Ops repo commit at start: b7c7494

**Headline: attention rerun of folds 2 and 3, runs A, B and C, is complete.**
- **Jobs:** 78 / 78 `_rerun1` jobs finished, 0 failed. Every one has `cfg.pool` = `attention`, commit `62a949d` and a clean tree.
- **Wall time:** run A 15.5 min, run B 68.3 min, run C 223.0 min, about 5 h in total.
- **Completeness merge of the 78 jobs:** 78 / 78, **0 problems, 0 pool problems**. The 49 earlier mean-pool folders of folds 2-3 are listed as superseded, not as problems.
- **Scores:** no validation or test number was read, printed or written (rule restated 6 Dec).
- **Predictions:** uploaded encrypted to `NeuroState_Transfer/predictions/`.

## What was done
- **This prompt replaces the earlier prompt 19 (mean pooling).** The PC1 user stopped it on the evening of 6 Dec, as the director ordered (DECISIONS 6 Dec, "screening trained with mean pooling"). No checkpoint was written for it.
  - At that point run B had 23 jobs done; 1 more was cut off mid-training; run C had not started.
  - Those folders stay in `NS_RESULTS`, unused and undeleted. The cut-off one has no `results.json`, so the merge doesn't see it.
- **Dependencies:**
  - PC1/18 is DONE.
  - PC4/08 is DONE.
  - `shared/DECISIONS.md` has the 6 Dec entry "screening trained with mean pooling" and the entry "Attention rerun can start".
- **Code (step 1):**
  - `git fetch`, then checkout of `62a949d`.
  - `train.DEFAULTS['pool']` prints `attention`.
  - The run script stops on any other commit or on a dirty tree.
- **Inputs (step 2), check only:**
  - `package.py --verify` on `NS_DATA` (`C:\NeuroState_Fast\epilepsy\data`): "verify OK: 5166 files match MANIFEST.sha256". MANIFEST SHA-256 `b0148b498b50...`, as in PC1/15.
  - The six stage 1 seed 0 checkpoints match PC1/13 and PC1/14 (full SHA-256 compared): eegnet `128b81c98f50`, shallow `09fd9cd19be3`, deep4 `e2a45f2f2b05`, labram `d00356df88bf`, hybrid `7fe3e7943c1f`, seqcnn `13b18a78052a`.
  - `load_template(sha256=TEMPLATE_SHA256)` loads: shape (4, 19), SHA-256 `7c321de26a05...`.
- **Claims (step 3):** `scr_r0_f2_s0` and `scr_r0_f3_s0` are already PC1's (6 Dec, ops `c7cf685`). Not claimed again.
- **First job alone (step 4):** `scr_labram_A_r0_f2_s0_scratch_rerun1` ran through `run_job --job ... --machine PC1`. `nvidia-smi` sampled GPU memory once a second meanwhile.
- **Job lists (step 5):**
  - Made with `jobs.make_job_list("scr", [eegnet, deep4, shallow, hybrid, seqcnn, labram], [R], [0], [2, 3], [0], assignment={scr_r0_f2_s0: PC1, scr_r0_f3_s0: PC1})`, with `_rerun1` appended to every job ID.
  - Every ID was checked with `jobs.parse_job_id`.
  - One list per run: `pc1_att_scr_<R>_r0_f23.csv`, 26 rows each, all ending `_rerun1`.
- **Runs (step 6):** `python -m experiments.epilepsy.run_job --jobs <list> --machine PC1 --parallel 2`, run A, then B, then C. LaBraM runs alone.
  - Run A skipped the step 4 job as done: "26 job(s): 26 done or skipped, 0 not".
- **Merge (step 7):** `merge.py` at `62a949d` without `--scores`. The details are under *Checks run* and *Problems and deviations*.
- **Send (step 8):** the 78 `_rerun1` folders were copied without `progress.pt` / `progress.pt.prev` into one encrypted archive. The password was given in the chat earlier in this session (rule 5a).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Job folders | `NS_RESULTS\scr_<model>_<R>_r0_f<2|3>_s0_<arm>_rerun1\` | 78 | – |
| Job lists | `NS_WORKSPACE\epilepsy\joblists\pc1_att_scr_{A,B,C}_r0_f23.csv` | 26 rows each | – |
| Merge job lists (base IDs) | `joblists\pc1_att_scr_ABC_r0_f23_base.csv` (78); `joblists\pc1_scr_all_2026-12-07.csv` (all PC1 screening, 117) | 2 | – |
| Run logs | `NS_WORKSPACE\epilepsy\logs\pc1_att_first.log`, `pc1_att_scr_{A,B,C}_r0_f23.log`; GPU memory samples `pc1_att_first_gpu_mem.csv` | 5 | – |
| Completeness merge (78 jobs) | `NS_WORKSPACE\epilepsy\merge\pc1_att_f23_completeness\` | merge_report.json / .md | – |
| Completeness merge (all PC1 screening) | `NS_WORKSPACE\epilepsy\merge\pc1_scr_all_2026-12-07_completeness\` | merge_report.json / .md | – |
| Upload copy (no weights) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC1_scr_att_f23_2026-12-07\` | 390 files, 2,695,169 bytes | – |
| Encrypted archive | `NeuroState_Transfer/predictions/pred_PC1_scr_att_f23_2026-12-07.7z` | 916,961 bytes, 1 part | `9708ce98d039` |

## Numbers that matter

**Sources:**
- each job's `results.json`: `status`, `minutes`, `fit_minutes`, `cfg.pool`, `environment.gpu`, `code`, `machine`, `resumed`;
- the epoch counters in `progress.pt` (`st.best_epoch`, `st.epoch`, `st.phase_epoch`);
- `nvidia-smi` for GPU memory.

No validation or test value was read.

**Step 4 check: `scr_labram_A_r0_f2_s0_scratch_rerun1` alone**

| Field | Value |
|---|---|
| `status` | done |
| `cfg.pool` | `attention` |
| Best epoch / epochs run | 6 / 14 |
| Job minutes (fit minutes) | 1.59 (1.29); wall 2.2 min (20:24:47-20:26:56) |
| GPU memory, `nvidia-smi` (whole GPU, 111 samples) | 3,899 MiB in use before the job (other programs), peak 9,456 MiB of 12,227. So the job used about 5.6 GB |
| Commit / dirty / resumed | `62a949d` / false / false |

**Job table** (78 jobs, run order):

| Job | Status | Best epoch / epochs run | Phases | Fit min | Job min | Pool |
|---|---|---|---|---|---|---|
| `scr_eegnet_A_r0_f2_s0_scratch_rerun1` | done | 1 / 9 | full | 0.21 | 0.35 | attention |
| `scr_eegnet_A_r0_f2_s0_pre_rerun1` | done | 2 / 13 | head + full | 0.26 | 0.40 | attention |
| `scr_deep4_A_r0_f2_s0_scratch_rerun1` | done | 18 / 26 | full | 0.50 | 0.62 | attention |
| `scr_deep4_A_r0_f2_s0_pre_rerun1` | done | 4 / 13 | head + full | 0.27 | 0.39 | attention |
| `scr_shallow_A_r0_f2_s0_scratch_rerun1` | done | 4 / 12 | full | 0.26 | 0.41 | attention |
| `scr_shallow_A_r0_f2_s0_pre_rerun1` | done | 2 / 13 | head + full | 0.27 | 0.40 | attention |
| `scr_hybrid_A_r0_f2_s0_scratch_rerun1` | done | 1 / 9 | full | 0.28 | 0.55 | attention |
| `scr_hybrid_A_r0_f2_s0_pre_rerun1` | done | 8 / 16 | head + full | 0.41 | 0.62 | attention |
| `scr_seqcnn_A_r0_f2_s0_scratch_rerun1` | done | 1 / 9 | full | 0.18 | 0.31 | attention |
| `scr_seqcnn_A_r0_f2_s0_pre_rerun1` | done | 1 / 13 | head + full | 0.21 | 0.33 | attention |
| `scr_labram_A_r0_f2_s0_scratch_rerun1` | done | 6 / 14 | head + full | 1.29 | 1.59 | attention |
| `scr_labram_A_r0_f2_s0_pre_rerun1` | done | 17 / 25 | head + full | 1.92 | 2.19 | attention |
| `scr_labram_A_r0_f2_s0_rand_rerun1` | done | 3 / 13 | head + full | 0.93 | 1.20 | attention |
| `scr_eegnet_A_r0_f3_s0_scratch_rerun1` | done | 15 / 23 | full | 0.36 | 0.50 | attention |
| `scr_eegnet_A_r0_f3_s0_pre_rerun1` | done | 19 / 27 | head + full | 0.41 | 0.53 | attention |
| `scr_deep4_A_r0_f3_s0_scratch_rerun1` | done | 10 / 18 | full | 0.33 | 0.45 | attention |
| `scr_deep4_A_r0_f3_s0_pre_rerun1` | done | 3 / 13 | head + full | 0.24 | 0.37 | attention |
| `scr_shallow_A_r0_f3_s0_scratch_rerun1` | done | 2 / 10 | full | 0.22 | 0.37 | attention |
| `scr_shallow_A_r0_f3_s0_pre_rerun1` | done | 4 / 13 | head + full | 0.27 | 0.40 | attention |
| `scr_hybrid_A_r0_f3_s0_scratch_rerun1` | done | 25 / 33 | full | 0.78 | 0.99 | attention |
| `scr_hybrid_A_r0_f3_s0_pre_rerun1` | done | 1 / 13 | head + full | 0.35 | 0.56 | attention |
| `scr_seqcnn_A_r0_f3_s0_scratch_rerun1` | done | 15 / 23 | full | 0.35 | 0.49 | attention |
| `scr_seqcnn_A_r0_f3_s0_pre_rerun1` | done | 1 / 13 | head + full | 0.21 | 0.34 | attention |
| `scr_labram_A_r0_f3_s0_scratch_rerun1` | done | 24 / 32 | head + full | 2.50 | 2.80 | attention |
| `scr_labram_A_r0_f3_s0_pre_rerun1` | done | 11 / 19 | head + full | 1.41 | 1.69 | attention |
| `scr_labram_A_r0_f3_s0_rand_rerun1` | done | 8 / 16 | head + full | 1.18 | 1.45 | attention |
| `scr_eegnet_B_r0_f2_s0_scratch_rerun1` | done | 1 / 9 | full | 1.62 | 1.75 | attention |
| `scr_eegnet_B_r0_f2_s0_pre_rerun1` | done | 8 / 16 | head + full | 2.66 | 2.78 | attention |
| `scr_deep4_B_r0_f2_s0_scratch_rerun1` | done | 8 / 16 | full | 2.53 | 2.66 | attention |
| `scr_deep4_B_r0_f2_s0_pre_rerun1` | done | 11 / 19 | head + full | 2.92 | 3.05 | attention |
| `scr_shallow_B_r0_f2_s0_scratch_rerun1` | done | 1 / 9 | full | 1.44 | 1.57 | attention |
| `scr_shallow_B_r0_f2_s0_pre_rerun1` | done | 9 / 17 | head + full | 2.64 | 2.79 | attention |
| `scr_hybrid_B_r0_f2_s0_scratch_rerun1` | done | 4 / 12 | full | 3.22 | 3.51 | attention |
| `scr_hybrid_B_r0_f2_s0_pre_rerun1` | done | 7 / 15 | head + full | 3.92 | 4.17 | attention |
| `scr_seqcnn_B_r0_f2_s0_scratch_rerun1` | done | 1 / 9 | full | 1.47 | 1.64 | attention |
| `scr_seqcnn_B_r0_f2_s0_pre_rerun1` | done | 26 / 34 | head + full | 4.71 | 4.84 | attention |
| `scr_labram_B_r0_f2_s0_scratch_rerun1` | done | 5 / 13 | head + full | 4.86 | 5.14 | attention |
| `scr_labram_B_r0_f2_s0_pre_rerun1` | done | 5 / 13 | head + full | 4.61 | 4.88 | attention |
| `scr_labram_B_r0_f2_s0_rand_rerun1` | done | 5 / 13 | head + full | 4.60 | 4.88 | attention |
| `scr_eegnet_B_r0_f3_s0_scratch_rerun1` | done | 5 / 13 | full | 1.99 | 2.12 | attention |
| `scr_eegnet_B_r0_f3_s0_pre_rerun1` | done | 6 / 14 | head + full | 2.12 | 2.24 | attention |
| `scr_deep4_B_r0_f3_s0_scratch_rerun1` | done | 5 / 13 | full | 2.13 | 2.26 | attention |
| `scr_deep4_B_r0_f3_s0_pre_rerun1` | done | 7 / 15 | head + full | 2.30 | 2.43 | attention |
| `scr_shallow_B_r0_f3_s0_scratch_rerun1` | done | 13 / 21 | full | 3.22 | 3.36 | attention |
| `scr_shallow_B_r0_f3_s0_pre_rerun1` | done | 4 / 13 | head + full | 1.98 | 2.12 | attention |
| `scr_hybrid_B_r0_f3_s0_scratch_rerun1` | done | 5 / 13 | full | 3.51 | 3.81 | attention |
| `scr_hybrid_B_r0_f3_s0_pre_rerun1` | done | 18 / 26 | head + full | 6.25 | 6.52 | attention |
| `scr_seqcnn_B_r0_f3_s0_scratch_rerun1` | done | 14 / 22 | full | 3.57 | 3.76 | attention |
| `scr_seqcnn_B_r0_f3_s0_pre_rerun1` | done | 8 / 16 | head + full | 2.23 | 2.41 | attention |
| `scr_labram_B_r0_f3_s0_scratch_rerun1` | done | 6 / 14 | head + full | 5.18 | 5.46 | attention |
| `scr_labram_B_r0_f3_s0_pre_rerun1` | done | 12 / 20 | head + full | 7.75 | 8.02 | attention |
| `scr_labram_B_r0_f3_s0_rand_rerun1` | done | 6 / 14 | head + full | 5.02 | 5.29 | attention |
| `scr_eegnet_C_r0_f2_s0_scratch_rerun1` | done | 14 / 22 | full | 11.04 | 11.20 | attention |
| `scr_eegnet_C_r0_f2_s0_pre_rerun1` | done | 1 / 13 | head + full | 6.74 | 6.90 | attention |
| `scr_deep4_C_r0_f2_s0_scratch_rerun1` | done | 16 / 24 | full | 12.24 | 12.38 | attention |
| `scr_deep4_C_r0_f2_s0_pre_rerun1` | done | 5 / 13 | head + full | 6.59 | 6.75 | attention |
| `scr_shallow_C_r0_f2_s0_scratch_rerun1` | done | 9 / 17 | full | 9.12 | 9.29 | attention |
| `scr_shallow_C_r0_f2_s0_pre_rerun1` | done | 6 / 14 | head + full | 6.49 | 6.66 | attention |
| `scr_hybrid_C_r0_f2_s0_scratch_rerun1` | done | 1 / 9 | full | 8.09 | 8.43 | attention |
| `scr_hybrid_C_r0_f2_s0_pre_rerun1` | done | 1 / 13 | head + full | 11.37 | 11.70 | attention |
| `scr_seqcnn_C_r0_f2_s0_scratch_rerun1` | done | 13 / 21 | full | 10.96 | 11.21 | attention |
| `scr_seqcnn_C_r0_f2_s0_pre_rerun1` | done | 3 / 13 | head + full | 6.46 | 6.65 | attention |
| `scr_labram_C_r0_f2_s0_scratch_rerun1` | done | 5 / 13 | head + full | 10.92 | 11.24 | attention |
| `scr_labram_C_r0_f2_s0_pre_rerun1` | done | 18 / 26 | head + full | 22.62 | 22.94 | attention |
| `scr_labram_C_r0_f2_s0_rand_rerun1` | done | 15 / 23 | head + full | 19.98 | 20.30 | attention |
| `scr_eegnet_C_r0_f3_s0_scratch_rerun1` | done | 10 / 18 | full | 9.47 | 9.63 | attention |
| `scr_eegnet_C_r0_f3_s0_pre_rerun1` | done | 21 / 29 | head + full | 14.77 | 14.94 | attention |
| `scr_deep4_C_r0_f3_s0_scratch_rerun1` | done | 6 / 14 | full | 7.35 | 7.52 | attention |
| `scr_deep4_C_r0_f3_s0_pre_rerun1` | done | 36 / 44 | head + full | 22.68 | 22.85 | attention |
| `scr_shallow_C_r0_f3_s0_scratch_rerun1` | done | 9 / 17 | full | 8.73 | 8.91 | attention |
| `scr_shallow_C_r0_f3_s0_pre_rerun1` | done | 6 / 14 | head + full | 7.20 | 7.38 | attention |
| `scr_hybrid_C_r0_f3_s0_scratch_rerun1` | done | 16 / 24 | full | 21.12 | 21.45 | attention |
| `scr_hybrid_C_r0_f3_s0_pre_rerun1` | done | 24 / 32 | head + full | 27.92 | 28.24 | attention |
| `scr_seqcnn_C_r0_f3_s0_scratch_rerun1` | done | 1 / 9 | full | 5.22 | 5.46 | attention |
| `scr_seqcnn_C_r0_f3_s0_pre_rerun1` | done | 6 / 14 | head + full | 7.36 | 7.57 | attention |
| `scr_labram_C_r0_f3_s0_scratch_rerun1` | done | 8 / 16 | head + full | 13.98 | 14.29 | attention |
| `scr_labram_C_r0_f3_s0_pre_rerun1` | done | 14 / 22 | head + full | 20.70 | 21.03 | attention |
| `scr_labram_C_r0_f3_s0_rand_rerun1` | done | 7 / 15 | head + full | 13.70 | 14.02 | attention |

- **All 78 jobs:** machine PC1, GPU RTX 5070, commit `62a949d`, `dirty: false`, `resumed: false`, `cfg.pool` `attention`.

**Wall time per run** (`--parallel 2`; runner "26 job(s): 26 done or skipped, 0 not" for each run):

| Run | Wall time | Start - end (local) | Sum of job minutes, fold 2 / fold 3 | Mean pool, for comparison |
|---|---|---|---|---|
| A | 15.5 min | 6 Dec 20:27 - 20:42 | 9.4 / 10.9 | 36.9 min (PC1/18) |
| B | 68.3 min | 6 Dec 20:42 - 21:51 | 43.7 / 49.8 | about 101 min per fold (fold 4, PC1/17) |
| C | 223.0 min | 6 Dec 21:51 - 7 Dec 01:34 | 145.7 / 183.3 | about 210 min per fold (fold 4, PC1/17) |

Attention mode is about 2-3x faster per fold than the mean-pool round. Each epoch shows every training patient with up to 32 windows (8 patients per step; amendment 3), where window mode used 64 windows per patient.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs and aggregate counts only, no patient IDs, no scores, names only, password not in the diff |
| No validation / test number read, printed or written | yes: only status, epoch counters, minutes, pool, GPU, commit, GPU memory and the merge's completeness fields |
| `train.DEFAULTS['pool']` at `62a949d` | `attention` |
| Pool in the first job's `results.json` and in all 78 | `attention` (78 / 78) |
| One commit per unit (rule 11) | `62a949d` in all 78 jobs |
| Completeness merge of the 78 (`merge.py` at `62a949d`, no `--scores`) | finished 78 / 78; **problems: 0** (pool 0); superseded 49: the run A mean-pool originals (26) and the stopped run B ones (23). Each points to its `_rerun1` as used |
| Completeness merge of all PC1 screening (117: fold 4 A-C + folds 2-3 A-C) on `NS_RESULTS` | finished 117 / 117; 39 problems, all `pool` on fold 4 (`cfg.pool is 'mean'`). PC3 reruns fold 4 (PC3/06); as PC4/08 said, the list shrinks as the reruns land. Folds 2-3: 0 problems, same 49 superseded |
| Late fusion | 0 / 18 complete: it needs PC4's Level 0 jobs, which are not merged here. Expected |
| Package `--verify` | OK, 5,166 files, MANIFEST `b0148b498b50...` |
| Stage 1 checkpoints and template | all 6 SHA-256s match PC1/13-14; template loads with the pinned SHA-256 |
| Archive | 7-Zip "Everything is Ok"; `7z t` with the password: 390 files OK; listing without the password fails (exit 2), so headers are encrypted |
| Tests | no code changed (PC1 writes no code, 6 Dec) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Sent:** `NeuroState_Transfer/predictions/pred_PC1_scr_att_f23_2026-12-07.7z`.
  - One part, 916,961 bytes, SHA-256 `9708ce98d039ca476e85815535b6e08a08c11ed2a6a18a4352f7a85d4de3987c`. Written 7 Dec 01:36.
  - Contents: the 78 `_rerun1` job folders (`results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`); no `progress.pt*`; no mean-pool folder.
- **Packing:** `7z a -t7z -mhe=on -mx=1 -p<password>`. The password was given in the chat.

## Problems and deviations
- **Drive folder:** the prompt says `pred/`, but Drive and `shared/TRANSFER.md` use `predictions/`. PC1 used `predictions/`, as in PC1/16-18.
- **Merge "on the 78 `_rerun1` jobs".** `merge.py` reads every job folder under `--results`, and PC1's `NS_RESULTS` also holds the 39 fold 4 mean-pool jobs (PC1/16-17). So two merges were run:
  - **The 78 alone:** `--results` was a staged copy of the folds 2-3 job folders, `NS_WORKSPACE\epilepsy\merge\stage_pc1_att_f23\`. It holds the 78 `_rerun1` plus the 49 finished mean-pool originals, the same five files per job, no weights. Result: 0 problems.
  - **The whole of `NS_RESULTS`**, with all 117 PC1 screening jobs: its 39 problems are the fold 4 mean-pool jobs only.
- **Step 4 memory** is `nvidia-smi` for the whole GPU. `torch.cuda.max_memory_allocated` isn't in the job log. Other programs held 3.9 GB before the job, so the job's own share is about 5.6 GB (peak 9.5 of 12.2 GB).
- **Stopped mean-pool prompt 19:** 23 finished run B folders of folds 2-3 and 1 cut-off folder stay in `NS_RESULTS`, unused, as the prompt says. The cut-off one has no `results.json`, so the merge doesn't see it.

## Questions for the director
none

## Next
- No PC1 prompt is left without a checkpoint.
- PC1 waits for:
  - the attention reruns of PC2 (folds 0-1) and PC3 (fold 4);
  - the release of the screening merge (rule 14a);
  - the dated Study 2 preregistration (Study 2 jobs run on PC1; `labram_ms` needs more than 6 GB).
