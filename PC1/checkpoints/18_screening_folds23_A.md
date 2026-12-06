# Checkpoint: PC1 / 18_screening_folds23_A

Status: DONE
Date and time: 2026-12-06 18:15
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: jobs at `faf2ac7` (PC1/14, detached, clean tree); merge at `f4821a5` (newest branch head)
Ops repo commit at start: 8287adb

**Headline: screening run A, folds 2 and 3 (moved from PC5) are complete.**
- **Jobs:** 26 / 26 finished, 0 failed, in 36.9 min.
- **Completeness merge** of all 65 screening jobs on PC1: 65 / 65, 0 problems.
- **Scores:** no validation or test number was read, printed or written (rule restated 6 Dec).
- **Predictions:** uploaded encrypted to `NeuroState_Transfer/predictions/`.

## What was done
- **Dependencies:**
  - PC1/17 is DONE.
  - `shared/DECISIONS.md` has the 6 Dec entry "PC5's remaining work moves to PC1".
- **Code:**
  - `faf2ac7` checked out; the run script stops on any other commit or on a dirty tree.
  - The package has the TUEG Y patch (PC1/15, MANIFEST `b0148b498b50...`). Run A doesn't use the changed patients.
- **Claim:**
  - `scr_r0_f2_s0` and `scr_r0_f3_s0` (runner format) were added to `PC1/units/claims.md` and pushed (ops `c7cf685`) before any job started.
  - Before claiming, PC1 checked that no other PC had claimed them. After, `run_job.read_claims` / `owner` read PC1 as owner of both.
  - The claims cover runs B and C too (rule 11; PC1/19).
- **Jobs:**
  - The job list comes from `jobs.make_job_list("scr", [eegnet, deep4, shallow, hybrid, seqcnn, labram], ["A"], [0], [2, 3], [0], assignment={scr_r0_f2_s0: PC1, scr_r0_f3_s0: PC1})`: 26 jobs, fold 2 first.
  - It ran through `python -m experiments.epilepsy.run_job --jobs <list> --machine PC1 --parallel 2`.
- **Merge:** `merge.py` at the newest commit `f4821a5` without `--scores`. One job list holds all PC1 screening jobs: fold 4 runs A-C (39) plus folds 2-3 run A (26).
- **Send:** each job folder was packed without `progress.pt*` into one encrypted archive. The password was given in the chat earlier in this session (rule 5a).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Job folders | `NS_RESULTS\scr_<model>_A_r0_f<2|3>_s0_<arm>\` | 26 | – |
| Job list | `NS_WORKSPACE\epilepsy\joblists\pc1_scr_A_r0_f23.csv` (all PC1 screening jobs: `pc1_scr_all_2026-12-06.csv`) | 26 rows (65) | – |
| Run log | `NS_WORKSPACE\epilepsy\logs\pc1_scr_A_r0_f23.log` | 1 | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc1_scr_f23A_completeness\` | merge_report.json / .md | – |
| Upload copy (no weights) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC1_scr_f23_A_2026-12-06\` | 130 files, 886,467 bytes | – |
| Encrypted archive | `NeuroState_Transfer/predictions/pred_PC1_scr_f23_A_2026-12-06.7z` | 302,416 bytes, 1 part | `76a2f340ddb0` |

## Numbers that matter

**Sources:**
- each job's `results.json`: `status`, `minutes`, `fit_minutes`, `environment.gpu`, `code`, `machine`, `resumed`;
- the epoch counters in `progress.pt` (`st.best_epoch`, `st.epoch`, `st.phase_epoch`).

No validation or test value was read.

**Patients per job** (job logs):
- fold 2: fit 135 (68 epilepsy), val 24 (12), T1 40 (20), T2 148 (0), T3 29 (29);
- fold 3: fit 135 (68 epilepsy), val 24 (12), T1 40 (20), T2 148 (0), T3 30 (30).

| Job | Status | Best epoch / epochs run | Phases | Fit min | Job min |
|---|---|---|---|---|---|
| `scr_eegnet_A_r0_f2_s0_scratch` | done | 1 / 9 | full | 0.53 | 0.66 |
| `scr_eegnet_A_r0_f2_s0_pre` | done | 16 / 24 | head + full | 1.04 | 1.15 |
| `scr_deep4_A_r0_f2_s0_scratch` | done | 11 / 19 | full | 0.88 | 0.99 |
| `scr_deep4_A_r0_f2_s0_pre` | done | 22 / 30 | head + full | 1.21 | 1.33 |
| `scr_shallow_A_r0_f2_s0_scratch` | done | 6 / 14 | full | 0.58 | 0.71 |
| `scr_shallow_A_r0_f2_s0_pre` | done | 4 / 13 | head + full | 0.52 | 0.64 |
| `scr_hybrid_A_r0_f2_s0_scratch` | done | 1 / 9 | full | 0.67 | 0.93 |
| `scr_hybrid_A_r0_f2_s0_pre` | done | 30 / 38 | head + full | 2.10 | 2.27 |
| `scr_seqcnn_A_r0_f2_s0_scratch` | done | 1 / 9 | full | 0.37 | 0.49 |
| `scr_seqcnn_A_r0_f2_s0_pre` | done | 10 / 18 | head + full | 0.59 | 0.72 |
| `scr_labram_A_r0_f2_s0_scratch` | done | 11 / 19 | head + full | 3.47 | 3.73 |
| `scr_labram_A_r0_f2_s0_pre` | done | 11 / 19 | head + full | 3.40 | 3.65 |
| `scr_labram_A_r0_f2_s0_rand` | done | 5 / 13 | head + full | 2.21 | 2.48 |
| `scr_eegnet_A_r0_f3_s0_scratch` | done | 12 / 20 | full | 0.72 | 0.84 |
| `scr_eegnet_A_r0_f3_s0_pre` | done | 5 / 13 | head + full | 0.45 | 0.56 |
| `scr_deep4_A_r0_f3_s0_scratch` | done | 11 / 19 | full | 0.93 | 1.05 |
| `scr_deep4_A_r0_f3_s0_pre` | done | 10 / 18 | head + full | 0.79 | 0.90 |
| `scr_shallow_A_r0_f3_s0_scratch` | done | 3 / 11 | full | 0.50 | 0.64 |
| `scr_shallow_A_r0_f3_s0_pre` | done | 5 / 13 | head + full | 0.56 | 0.68 |
| `scr_hybrid_A_r0_f3_s0_scratch` | done | 20 / 28 | full | 1.79 | 2.05 |
| `scr_hybrid_A_r0_f3_s0_pre` | done | 31 / 39 | head + full | 2.34 | 2.54 |
| `scr_seqcnn_A_r0_f3_s0_scratch` | done | 14 / 22 | full | 0.80 | 0.94 |
| `scr_seqcnn_A_r0_f3_s0_pre` | done | 5 / 13 | head + full | 0.44 | 0.57 |
| `scr_labram_A_r0_f3_s0_scratch` | done | 16 / 24 | head + full | 4.76 | 5.04 |
| `scr_labram_A_r0_f3_s0_pre` | done | 12 / 20 | head + full | 4.02 | 4.29 |
| `scr_labram_A_r0_f3_s0_rand` | done | 19 / 27 | head + full | 5.33 | 5.60 |

- **All 26 jobs:** machine PC1, GPU RTX 5070, commit `faf2ac7`, `dirty: false`, `resumed: false`.
- **Wall time:** 36.9 min (17:31-18:08) with `--parallel 2`.
  - Sum of job minutes: fold 2 19.8, fold 3 25.7.
  - Runner: "26 job(s): 26 done or skipped, 0 not".

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs and aggregate counts only, no patient IDs, no scores, names only, password not in the diff |
| No validation / test number read, printed or written | yes: only status, epoch counters, minutes, GPU, commit, patient counts and the merge's completeness fields |
| Claim before the jobs | yes: claim time 14:30:56 UTC (17:30:56 local), pushed as ops `c7cf685`; the run started at 17:31:30 local |
| One commit per unit (rule 11) | `faf2ac7` in all 26 jobs; merge commit check clean |
| Completeness merge (`merge.py` at `f4821a5`, no `--scores`, 65 jobs) | finished 65 / 65; problems: none |
| Late fusion | 0 / 10 complete: it needs PC4's Level 0 `microstates_lr` jobs, which are not merged here. Expected |
| Archive | 7-Zip "Everything is Ok"; `7z t` with the password: 130 files OK; listing without the password fails, so headers are encrypted |
| Tests | no code changed in this prompt |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Sent:** `NeuroState_Transfer/predictions/pred_PC1_scr_f23_A_2026-12-06.7z`.
  - One part, 302,416 bytes, SHA-256 `76a2f340ddb04dc1054dcf1c627c9bcba1eab77d958369d850bf7b7bdf5d477f`. Written at 18:09.
  - Contents: the 26 job folders (`results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`); `progress.pt*` left out.
- **Packing:** `7z a -t7z -mhe=on -mx=1 -p<password>`. The password was given in the chat.

## Problems and deviations
- **Drive folder:** the prompt says `pred/`, but Drive and `shared/TRANSFER.md` use `predictions/`. PC1 used `predictions/`, as in PC1/16 and 17.
- **Correction to PC1/17.** It called `eccd779` the newest commit. The branch head was in fact `643fb6b` (PC4/05's `merge.py` "superseded" rule, on top of `eccd779`).
  - The PC1/17 merge and patch verify therefore ran at `eccd779`, one commit behind.
  - No effect: none of the 39 fold 4 jobs has a `_rerun` ID, and `package.py` is the same in both.
  - The merge above, at `f4821a5`, covers those 39 jobs again: 0 problems.
- **Fold 2 T3:** fold 2 has 29 T3 patients (fold 3 and fold 4 have 30). This comes from the locked split, read from the job log; it is not a fault of this run.

## Questions for the director
none

## Next
- `19_screening_folds23_BC`: runs B and C for folds 2-3, 52 jobs.
  - Estimated from fold 4 on PC1 (B 101 min, C 210 min per fold): about 10-11 h.
