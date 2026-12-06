# Checkpoint: PC1 / 17_screening_BC

Status: DONE
Date and time: 2026-12-06 07:45
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: jobs at `faf2ac7` (the PC1/14 commit, same as run A; checked out detached, clean tree); patch check and merge at `eccd779` (newest)
Ops repo commit at start: 6d9550f

**Headline: screening runs B and C, fold 4 (unit `scr_r0_f4_s0`) are complete.**
- **Jobs:** 26 / 26 finished (13 run B, 13 run C), 0 failed. Run B took 101 min, run C 210 min. No validation or test numbers were read or written (rule 14a).
- **Completeness merge** of the whole unit (runs A, B, C: 39 jobs): 39 / 39 finished, 0 problems.
- **Predictions:** uploaded encrypted to `NeuroState_Transfer/predictions/`.

## What was done
- **Dependencies:**
  - PC1/16 and PC1/15 are DONE.
  - `shared/DECISIONS.md` 5 Dec, item (6): runs B and C use the same fold-to-PC map (PC1 fold 4) and the same job code commit as run A.
- **Step 1, patch:**
  - PC1 built the patch, and it was already applied here in PC1/15, so it was not downloaded again.
  - Both Drive parts were hashed again and match PC1/15.
  - `package.py --verify` at `eccd779` on `NS_DATA`: "verify OK: 5166 files match MANIFEST.sha256".
  - MANIFEST SHA-256 `b0148b498b50ae2dabee55058d4c105a7c5167885d4477b8c77237000ce32aae`, as PC1/15.
- **Step 2, code:** `faf2ac7` checked out (detached, `git status` clean). The runner script stops if HEAD is any other commit.
- **Step 3, claim:**
  - `scr_B_r0_f4` and `scr_C_r0_f4` were added to `PC1/units/claims.md` and pushed (ops `2eb3e81`) before any job started.
  - The runner names runs B / C of fold 4 with the same unit `scr_r0_f4_s0`, which PC1 has owned since PC1/16.
- **Step 4, jobs:**
  - Job lists come from `jobs.make_job_list("scr", [eegnet, deep4, shallow, hybrid, seqcnn, labram], [R], [0], [4], [0], assignment={scr_r0_f4_s0: PC1})`, for R = B, then C: 13 jobs each.
  - Each list ran through `python -m experiments.epilepsy.run_job --jobs <list> --machine PC1 --parallel 2`: up to 2 small-model jobs side by side, LaBraM alone.
  - Run B ran first; run C started after run B finished.
- **Step 5, merge:** `merge.py` at `eccd779` without `--scores`, on one job list holding all 39 jobs of the unit (runs A, B, C).
- **Step 6, send:**
  - Each run B / C job folder was packed without `progress.pt` and `progress.pt.prev` (model weights): `results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv` and `log.txt`.
  - It went into one encrypted archive. The password was given in the chat.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Job folders | `NS_RESULTS\scr_<model>_<B|C>_r0_f4_s0_<arm>\` | 26 | – |
| Job lists | `NS_WORKSPACE\epilepsy\joblists\pc1_scr_{B,C}_r0_f4.csv`; all three runs in `pc1_scr_ABC_r0_f4.csv` | 13 + 13 rows; 39 rows | – |
| Run logs | `NS_WORKSPACE\epilepsy\logs\pc1_scr_{B,C}_r0_f4.log` | 2 | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc1_scr_ABC_f4_completeness\` | merge_report.json / .md | – |
| Upload copy (no weights) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC1_scr_BC_2026-12-06\` | 130 files, 889,204 bytes | – |
| Encrypted archive | `NeuroState_Transfer/predictions/pred_PC1_scr_BC_2026-12-06.7z` | 302,368 bytes, 1 part | `3941f8510053` |

## Numbers that matter

**Sources:**
- each job's `results.json`: `status`, `minutes`, `fit_minutes`, `environment.gpu`, `code`, `machine`, `resumed`;
- the epoch counters in `progress.pt` (`st.best_epoch`, `st.epoch`, `st.phase_epoch`).

No validation or test value was read.

**Patients per job** (from the job logs):

| Run | Fit | Val | T1 | T2 | T3 |
|---|---|---|---|---|---|
| B | 711 (643 epilepsy) | 24 (12) | 39 (20) | 148 (0) | 30 (30) |
| C | 1,860 (643 epilepsy) | 24 (12) | 39 (20) | 148 (0) | 30 (30) |

| Job | Status | Best epoch / epochs run | Phases | Fit min | Job min |
|---|---|---|---|---|---|
| `scr_eegnet_B_r0_f4_s0_scratch` | done | 3 / 11 | full | 3.24 | 3.38 |
| `scr_eegnet_B_r0_f4_s0_pre` | done | 1 / 13 | head + full | 3.71 | 3.83 |
| `scr_deep4_B_r0_f4_s0_scratch` | done | 3 / 11 | full | 3.11 | 3.23 |
| `scr_deep4_B_r0_f4_s0_pre` | done | 7 / 15 | head + full | 3.90 | 4.02 |
| `scr_shallow_B_r0_f4_s0_scratch` | done | 2 / 10 | full | 2.61 | 2.74 |
| `scr_shallow_B_r0_f4_s0_pre` | done | 1 / 13 | head + full | 3.30 | 3.44 |
| `scr_hybrid_B_r0_f4_s0_scratch` | done | 2 / 10 | full | 4.36 | 4.66 |
| `scr_hybrid_B_r0_f4_s0_pre` | done | 33 / 41 | head + full | 15.33 | 15.57 |
| `scr_seqcnn_B_r0_f4_s0_scratch` | done | 6 / 14 | full | 3.55 | 3.76 |
| `scr_seqcnn_B_r0_f4_s0_pre` | done | 5 / 13 | head + full | 3.13 | 3.34 |
| `scr_labram_B_r0_f4_s0_scratch` | done | 18 / 26 | head + full | 23.26 | 23.52 |
| `scr_labram_B_r0_f4_s0_pre` | done | 23 / 31 | head + full | 28.22 | 28.48 |
| `scr_labram_B_r0_f4_s0_rand` | done | 15 / 23 | head + full | 20.14 | 20.40 |
| `scr_eegnet_C_r0_f4_s0_scratch` | done | 1 / 9 | full | 7.10 | 7.24 |
| `scr_eegnet_C_r0_f4_s0_pre` | done | 4 / 13 | head + full | 10.39 | 10.53 |
| `scr_deep4_C_r0_f4_s0_scratch` | done | 1 / 9 | full | 8.00 | 8.15 |
| `scr_deep4_C_r0_f4_s0_pre` | done | 2 / 13 | head + full | 10.57 | 10.71 |
| `scr_shallow_C_r0_f4_s0_scratch` | done | 1 / 9 | full | 7.64 | 7.79 |
| `scr_shallow_C_r0_f4_s0_pre` | done | 4 / 13 | head + full | 10.79 | 10.96 |
| `scr_hybrid_C_r0_f4_s0_scratch` | done | 4 / 12 | full | 16.69 | 17.00 |
| `scr_hybrid_C_r0_f4_s0_pre` | done | 4 / 13 | head + full | 16.96 | 17.26 |
| `scr_seqcnn_C_r0_f4_s0_scratch` | done | 11 / 19 | full | 14.21 | 14.44 |
| `scr_seqcnn_C_r0_f4_s0_pre` | done | 11 / 19 | head + full | 11.44 | 11.62 |
| `scr_labram_C_r0_f4_s0_scratch` | done | 6 / 14 | head + full | 29.30 | 29.59 |
| `scr_labram_C_r0_f4_s0_pre` | done | 19 / 27 | head + full | 62.90 | 63.20 |
| `scr_labram_C_r0_f4_s0_rand` | done | 15 / 23 | head + full | 53.57 | 53.86 |

- **All 26 jobs:** machine PC1, GPU RTX 5070, commit `faf2ac7`, `dirty: false`, `resumed: false`.
- **Wall time with `--parallel 2`:**

  | Run | Wall time | Sum of job minutes | Runner summary |
  |---|---|---|---|
  | B | 100.8 min | 120.4 | "13 job(s): 13 done or skipped, 0 not" |
  | C | 210.2 min | 262.4 | "13 job(s): 13 done or skipped, 0 not" |

- **Timing per fold unit on PC1:** run A 14 min, run B 101 min, run C 210 min, so about 5.4 h for all three runs.
  - LaBraM takes 70% of run B and 70% of run C (sum of job minutes).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs and aggregate counts only, no patient IDs, no scores, names only, password not in the diff |
| Rule 14a: no validation / test number read or reported | yes: only status, epoch counters, minutes, GPU, commit, patient counts and the merge's completeness fields were read |
| Patch parts on Drive (2) vs PC1/15 SHA-256 | both match (`ba4b2235f121…`, `79fabb0170e7…`) |
| `package.py --verify` (newest code `eccd779`) | "verify OK: 5166 files match MANIFEST.sha256"; MANIFEST `b0148b498b50…` = PC1/15 |
| One commit for the whole unit (rule 11) | yes: `faf2ac7` in all 39 jobs of runs A, B, C (merge commit check clean) |
| Claim before the jobs | yes: ops `2eb3e81` pushed at 00:29 local time; the first run B job started at 00:31 |
| Completeness merge (`merge.py` without `--scores`, 39 jobs) | finished 39 / 39; problems: none |
| Late fusion | 0 / 6 complete: it needs PC4's Level 0 `microstates_lr` jobs for fold 4, which are not merged here. Expected |
| Archive | 7-Zip "Everything is Ok"; `7z t` with the password: 130 files OK; listing without the password fails ("Cannot open encrypted archive"), so headers are encrypted |
| Tests | no code changed in this prompt |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Sent:** `NeuroState_Transfer/predictions/pred_PC1_scr_BC_2026-12-06.7z`.
  - One part, 302,368 bytes, SHA-256 `3941f85100532788bba5ede9d85010ce798a99603771b9f43fb84b50dac30b8f`. Written at 07:39.
  - Contents: the 26 run B / C job folders (`results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`); `progress.pt` and `progress.pt.prev` left out.
- **Packing:** `7z a -t7z -mhe=on -mx=1 -p<password>`. The password was given in the chat (rule 5a).

## Problems and deviations
- **Patch not downloaded.** PC1 made the patch and applied it in PC1/15. It was checked instead: the Drive parts by SHA-256, the package by `--verify` at the newest commit and the MANIFEST SHA-256.
- **Drive folder:** the prompt says `pred/`, but `shared/TRANSFER.md` and Drive use `predictions/`. PC1 used `predictions/`, as in PC1/16.
- **`progress.pt.prev`.** The run B / C job folders also hold a `progress.pt.prev` (the previous weights file), which run A's didn't. It was left out of the upload like `progress.pt`.
- **Claim names.** The prompt's `scr_B_r0_f4` / `scr_C_r0_f4` were claimed as written. The runner's unit for them is `scr_r0_f4_s0`, already PC1's.
- **NeuroState_V2** is now checked out detached at `eccd779` (the branch head) after the merge. No job is pending at `faf2ac7`.

## Questions for the director
1. **Run C time.** Run C took 210 min per fold unit on PC1, the fastest PC. It will be much longer on PC2 / PC5 (speed 0.5-0.7, and deep4 is slow under deterministic cuDNN on PC5). LaBraM `pre` alone took 63 min here. PC1 is free and can take run C units of other folds if that helps (it would need a claim and the unit's whole set of runs, by rule 11).

## Next
- No PC1 prompt is left without a checkpoint.
- PC1 waits for the director's screening merge, which needs PC2 folds 0-1 and PC5 folds 2-3, and for further prompts.
