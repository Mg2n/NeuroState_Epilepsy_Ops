# Checkpoint: PC1 / 16_screening_A

Status: DONE
Date and time: 2026-12-05 23:15
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: faf2ac7 (the PC1/14 commit, checked out detached; every job records `faf2ac7`, `dirty: false`)
Ops repo commit at start: d730564

**Headline: screening run A, fold 4 (unit `scr_r0_f4_s0`) is complete.**
- **Jobs:** 13 / 13 finished, 0 failed, in 14.3 min. No validation or test numbers were read or written (rule 14a).
- **Completeness merge:** 13 / 13 finished, 0 problems.
- **Predictions:** uploaded encrypted to `NeuroState_Transfer/predictions/`.

## What was done
- **Dependencies:**
  - PC1/14 DONE, PC1/15 DONE.
  - `shared/DECISIONS.md` has the 5 Dec "Screening run A" entry: PC1 runs fold 4, at the PC1/14 commit.
- **Code:** NeuroState_V2 checked out at `faf2ac7`, detached, with a clean tree.
- **Stage 1 seed 0 checkpoints:** PC1 made all six itself, so they were already in `NS_CKPT` and were not downloaded.
  - Each `.pt` SHA-256 matches PC1/13 or PC1/14.
  - Each Drive archive in `stage1/` matches the part SHA-256 in those checkpoints.
- **Study template:** already in `NS_WORKSPACE\epilepsy\templates\`, SHA-256 `7c321de26a05...` (pinned).
- **Claim:**
  - `PC1/units/claims.md` (ops `0a3324f`, then in the runner's format in `76f5fc9`) claims `scr_r0_f4_s0`, the runner's name for the prompt's `scr_A_r0_f4`.
  - It was claimed before any job started. `run_job.read_claims` reads PC1 as the owner.
  - By rule 11, the unit's runs B and C are PC1's too.
- **The jobs:**
  - Job list from `jobs.make_job_list("scr", 6 models, ["A"], [0], [4], [0])`, unit assigned to PC1: 13 jobs (5 CNN models × scratch / pre, plus labram × scratch / pre / rand).
  - Ran through `python -m experiments.epilepsy.run_job --jobs <list> --machine PC1 --parallel 2`: up to 2 small-model jobs side by side, LaBraM alone.
- **Merge:** completeness only (`merge.py` without `--scores`).
- **Send:** each job folder without `progress.pt` (results.json, oof / val predictions, fold_metrics.csv, log.txt) was packed as one encrypted archive. The PC1 user ran the command and typed the password.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Job folders | `NS_RESULTS\scr_<model>_A_r0_f4_s0_<arm>\` | 13 | – |
| Upload copy (no `progress.pt`) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC1_scr_A_2026-12-05\` | 65 files, 444,564 bytes | – |
| Job list | `NS_WORKSPACE\epilepsy\joblists\pc1_scr_A_r0_f4.csv` | 13 rows | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc1_scr_A_f4_completeness\` | merge_report.json / .md | – |
| Encrypted archive | `NeuroState_Transfer/predictions/pred_PC1_scr_A_2026-12-05.7z` | 154,208 bytes, 1 part | `55a08406e14e` |

## Numbers that matter

**Source:** each job's `results.json` (`minutes`, `fit_minutes`, `environment.gpu`, `code`) and the epoch counters (`best_epoch`, `epoch`) in its `progress.pt`. No validation or test value was read.

**Patients per job** (from the job log):
- fit 136 (68 epilepsy), val 24 (12 epilepsy);
- T1 39 (20 epilepsy), T2 148 (0), T3 30 (30).

| Job | Status | Best epoch / epochs run | Phases | Fit min | Job min | GPU |
|---|---|---|---|---|---|---|
| `scr_eegnet_A_r0_f4_s0_scratch` | done | 15 / 23 | full | 0.97 | 1.08 | RTX 5070 |
| `scr_eegnet_A_r0_f4_s0_pre` | done | 2 / 13 | head + full | 0.64 | 0.77 | RTX 5070 |
| `scr_deep4_A_r0_f4_s0_scratch` | done | 4 / 12 | full | 0.58 | 0.70 | RTX 5070 |
| `scr_deep4_A_r0_f4_s0_pre` | done | 17 / 25 | head + full | 1.06 | 1.17 | RTX 5070 |
| `scr_shallow_A_r0_f4_s0_scratch` | done | 9 / 17 | full | 0.71 | 0.83 | RTX 5070 |
| `scr_shallow_A_r0_f4_s0_pre` | done | 2 / 13 | head + full | 0.51 | 0.64 | RTX 5070 |
| `scr_hybrid_A_r0_f4_s0_scratch` | done | 4 / 12 | full | 0.82 | 1.08 | RTX 5070 |
| `scr_hybrid_A_r0_f4_s0_pre` | done | 8 / 16 | head + full | 0.93 | 1.11 | RTX 5070 |
| `scr_seqcnn_A_r0_f4_s0_scratch` | done | 1 / 9 | full | 0.36 | 0.48 | RTX 5070 |
| `scr_seqcnn_A_r0_f4_s0_pre` | done | 19 / 27 | head + full | 0.81 | 0.92 | RTX 5070 |
| `scr_labram_A_r0_f4_s0_scratch` | done | 9 / 17 | head + full | 3.18 | 3.44 | RTX 5070 |
| `scr_labram_A_r0_f4_s0_pre` | done | 7 / 15 | head + full | 2.61 | 2.86 | RTX 5070 |
| `scr_labram_A_r0_f4_s0_rand` | done | 1 / 13 | head + full | 2.18 | 2.44 | RTX 5070 |

- **All jobs:** machine PC1, commit `faf2ac7`, `dirty: false`, `resumed: false`.
- **Whole run:** 14.3 min wall time with `--parallel 2`; the runner reported "13 job(s): 13 done or skipped, 0 not".

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs and aggregate counts only, no patient IDs, no scores, names only, no password |
| Rule 14a: no validation / test number read or reported | yes: only status, epochs, minutes, GPU, commit and the merge's completeness fields were read |
| Stage 1 `.pt` SHA-256 (6) and Drive archive SHA-256 (6) | all match PC1/13 and PC1/14 |
| Study template SHA-256 | `7c321de26a05...` = pinned |
| One commit for the whole unit (rule 11) | yes, `faf2ac7` in all 13 |
| Completeness merge (`merge.py` without `--scores`) | finished 13 / 13; problems: none (lock, machine, commit, label, duplicate, missing all clean) |
| Late fusion | 0 / 2 complete: it needs PC4's Level 0 `microstates_lr` run A fold 4 job, which is not merged here. Expected |
| Archive encrypted (`-mhe=on`) | yes: 7-Zip can't list it without the password (exit 2) |
| Tests | no code changed in this prompt; the suite at `faf2ac7` passed in PC1/14 (333 passed, 5 skipped) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Sent:** `NeuroState_Transfer/predictions/pred_PC1_scr_A_2026-12-05.7z`.
  - One part, 154,208 bytes, SHA-256 `55a08406e14e6ce19c8037f6a4d1d3b92d2c50b37214887323f6c74fbf011a78`. Written at 23:08.
  - Contents: the 13 job folders (`results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`); `progress.pt` left out.
- **Packing:** `7z a -t7z -mhe=on -mx=1 -p`. The PC1 user typed the password; 7-Zip reported "Everything is Ok".
- **Space:** about 533 GB free on the Drive volume.

## Problems and deviations
- **Drive folder:** the prompt says `pred/`, but `shared/TRANSFER.md` and the Drive folder use `predictions/`. PC1 used the existing `predictions/` and created no new folder.
- **Stage 1 checkpoints were not downloaded.** PC1 made them, so the local originals were checked by SHA-256 against the checkpoints, and the Drive archives were checked too. They were not extracted again.
- **The claim's unit name:** the runner names the unit `scr_r0_f4_s0`, which is the one claimed. The prompt calls it `scr_A_r0_f4`.
- **The code is still at `faf2ac7`, detached.** It stays there until the director fixes the commit for runs B and C. The TUEG Y patch code (`eccd779`) is on the branch, not checked out.

## Questions for the director
1. **Commit for runs B and C of this unit.** Rule 11 requires one commit per unit. Does fold 4's runs B / C stay at `faf2ac7`? It can read the patched package, since only data files changed. Or will a new commit be fixed for all screening units?

## Next
- No PC1 prompt is left without a checkpoint.
- PC1 waits for:
  - the director's merge of screening run A (all 5 folds);
  - the release of runs B and C (the TUEG Y patch is on Drive).
