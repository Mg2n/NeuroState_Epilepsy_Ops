# Checkpoint: PC2 / 05_screening_A.md

Status: DONE
Date and time: 2026-12-06 02:00 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: faf2ac7 (detached; the commit recorded in PC1/14; `dirty: false` in all 26 results.json)
Ops repo commit at start: 66956b1

## What was done
- **Dependencies:** PC1/14 DONE, PC2/04 DONE. `shared/DECISIONS.md` has the 5 Dec "Screening run A" entry: PC2 runs folds 0-1 at the PC1/14 commit.
- **Code:** NeuroState_V2 checked out at `faf2ac7`, detached, with a clean tree. It contains `498585f` (map step) and `47f7f23` (Level 0).
- **Stage 1 seed 0 checkpoints:** the six archives were copied from `NeuroState_Transfer/stage1/`, and each matches the part SHA-256 in PC1/13 or PC1/14. They were unpacked into `NS_CKPT`, and each `.pt` matches PC1's SHA-256.
- **Study template:** copied `templates/study_template_2026-12-05.7z` (its SHA-256 matches PC1/12a) and unpacked it into `NS_WORKSPACE\epilepsy\templates\`. `study_template.json` is `7c321de2...` (pinned), and `load_template(sha256=TEMPLATE_SHA256)` loads it as (4, 19).
- **Claim:** `PC2/units/claims.md` (ops `6ce8f4c`) claims `scr_r0_f0_s0` and `scr_r0_f1_s0`, the runner's names for `scr_A_r0_f0` and `scr_A_r0_f1`. They were pushed before any job started, and `run_job.read_claims` reads PC2 as the owner.
- **Jobs:** the job list is `jobs.make_job_list("scr", 6 models, ["A"], [0], [0, 1], [0])` with both units assigned to PC2: 26 jobs. They ran through `python -m experiments.epilepsy.run_job --jobs <list> --machine PC2 --parallel 3`, with up to 3 small-model jobs side by side and LaBraM alone (4 Dec decision).
- **Merge:** completeness only (`merge.py` without `--scores`).
- **Send:** each job folder without `progress.pt` (results.json, oof / val predictions, fold_metrics.csv, log.txt) was packed as one encrypted archive and copied to `NeuroState_Transfer/predictions/`. The PC2 user typed the password at the 7-Zip prompt.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Stage 1 seed 0 checkpoints | `NS_CKPT\s1_<model>_s0.pt` | 6 | see *Checks* |
| Study template | `NS_WORKSPACE\epilepsy\templates\study_template.json` | (4, 19) | 7c321de26a05 |
| Job folders | `NS_RESULTS\scr_<model>_A_r0_f<0,1>_s0_<arm>\` | 26 | – |
| Job list | `NS_WORKSPACE\epilepsy\joblists\pc2_scr_A_r0_f01.csv` | 26 rows | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc2_scr_A_f01_completeness\` | merge_report.json / .md | – |
| Upload copy (no `progress.pt`) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC2_scr_A_2026-12-06\` | 130 files, 878,687 bytes | – |
| Encrypted archive | `NeuroState_Transfer/predictions/pred_PC2_scr_A_2026-12-06.7z` | 299,777 bytes, 1 part | e11b76b86d20 |

## Numbers that matter
**Source:** each job's `results.json` (`status`, `machine`, `code`, `resumed`, `fit_minutes`, `minutes`, `environment.gpu`) and the epoch counters (`best_epoch`, `epoch`) in its `progress.pt`. No validation or test value was read or printed (rule 14a).

**Patients per job** (from the job log; same in every job of a fold):
- Fold 0: fit 135 (68 epilepsy), val 24 (12), T1 40 (20), T2 148 (0), T3 28 (28).
- Fold 1: fit 135 (68 epilepsy), val 24 (12), T1 40 (20), T2 148 (0), T3 27 (27).

| Job | Status | Best epoch / epochs run | Fit min | Job min |
|---|---|---|---|---|
| `scr_eegnet_A_r0_f0_s0_scratch` | done | 1 / 9 | 0.31 | 0.40 |
| `scr_eegnet_A_r0_f0_s0_pre` | done | 1 / 13 | 0.39 | 0.47 |
| `scr_deep4_A_r0_f0_s0_scratch` | done | 2 / 10 | 0.36 | 0.44 |
| `scr_deep4_A_r0_f0_s0_pre` | done | 1 / 13 | 0.40 | 0.49 |
| `scr_shallow_A_r0_f0_s0_scratch` | done | 1 / 9 | 0.31 | 0.41 |
| `scr_shallow_A_r0_f0_s0_pre` | done | 17 / 25 | 0.71 | 0.82 |
| `scr_hybrid_A_r0_f0_s0_scratch` | done | 15 / 23 | 1.04 | 1.19 |
| `scr_hybrid_A_r0_f0_s0_pre` | done | 6 / 14 | 0.61 | 0.78 |
| `scr_seqcnn_A_r0_f0_s0_scratch` | done | 15 / 23 | 0.52 | 0.61 |
| `scr_seqcnn_A_r0_f0_s0_pre` | done | 2 / 13 | 0.28 | 0.35 |
| `scr_labram_A_r0_f0_s0_scratch` | done | 7 / 15 | 1.60 | 1.81 |
| `scr_labram_A_r0_f0_s0_pre` | done | 11 / 19 | 2.12 | 2.33 |
| `scr_labram_A_r0_f0_s0_rand` | done | 13 / 21 | 2.37 | 2.58 |
| `scr_eegnet_A_r0_f1_s0_scratch` | done | 9 / 17 | 0.52 | 0.60 |
| `scr_eegnet_A_r0_f1_s0_pre` | done | 18 / 26 | 0.72 | 0.81 |
| `scr_deep4_A_r0_f1_s0_scratch` | done | 1 / 9 | 0.31 | 0.41 |
| `scr_deep4_A_r0_f1_s0_pre` | done | 21 / 29 | 0.75 | 0.84 |
| `scr_shallow_A_r0_f1_s0_scratch` | done | 4 / 12 | 0.35 | 0.46 |
| `scr_shallow_A_r0_f1_s0_pre` | done | 19 / 27 | 0.73 | 0.85 |
| `scr_hybrid_A_r0_f1_s0_scratch` | done | 4 / 12 | 0.58 | 0.73 |
| `scr_hybrid_A_r0_f1_s0_pre` | done | 4 / 13 | 0.56 | 0.71 |
| `scr_seqcnn_A_r0_f1_s0_scratch` | done | 4 / 12 | 0.27 | 0.36 |
| `scr_seqcnn_A_r0_f1_s0_pre` | done | 1 / 13 | 0.24 | 0.31 |
| `scr_labram_A_r0_f1_s0_scratch` | done | 5 / 13 | 1.34 | 1.55 |
| `scr_labram_A_r0_f1_s0_pre` | done | 9 / 17 | 1.85 | 2.06 |
| `scr_labram_A_r0_f1_s0_rand` | done | 31 / 39 | 4.65 | 4.86 |

- The epoch counts include the 5 head epochs of the `pre` arms and of every LaBraM arm. All runs ended in the `full` phase.
- **All jobs:** machine PC2, GPU NVIDIA GeForce RTX 5070, commit `faf2ac7`, `dirty: false`, `resumed: false`.
- **Whole run:** 1,226 s (20.4 min) wall time with `--parallel 3`. The runner reported "26 job(s): 26 done or skipped, 0 not".

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs and aggregate counts only; no patient IDs, scores or password |
| Rule 14a: no validation / test number read or reported | yes: only status, epochs, minutes, GPU, commit and the merge's completeness fields were read |
| Stage 1 archives (Drive) vs PC1/13, PC1/14 | 6 / 6 match (`dc2210…` eegnet, `f43dc6…` deep4, `c534dd…` shallow, `9b780e…` labram, `48cda7…` hybrid, `a82c16…` seqcnn) |
| Stage 1 `.pt` vs PC1/13, PC1/14 | 6 / 6 match (`128b81c98f50` eegnet, `e2a45f2f2b05` deep4, `09fd9cd19be3` shallow, `d00356df88bf` labram, `7fe3e7943c1f` hybrid, `13b18a78052a` seqcnn) |
| Template archive vs PC1/12a | match (`2acfb7efa712`) |
| `study_template.json` SHA-256 = pinned, `load_template` | `7c321de26a05...`; loads (4, 19) |
| One commit for both units (rule 11) | yes, `faf2ac7` in all 26 |
| Completeness merge (`merge.py` without `--scores`) | finished 26 / 26; problems: 0 |
| Late fusion | 0 / 4 complete: it needs PC4's Level 0 run A jobs for folds 0-1, which are not merged here. Expected |
| Archive encrypted (`-mhe=on`) | yes: `7z l` with a wrong password gives "Cannot open encrypted archive" |
| SHA-256 on the Drive mount = local | yes |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
**Received** from `NeuroState_Transfer/stage1/`: the 6 seed 0 archives. From `NeuroState_Transfer/templates/`: `study_template_2026-12-05.7z`. All of them match the hashes in PC1's checkpoints, both before and after unpacking.

**Sent** to `NeuroState_Transfer/predictions/` on 6 Dec 2026 at 01:54, through the Drive for desktop mount:
- `pred_PC2_scr_A_2026-12-06.7z`: 1 part, 299,777 bytes, SHA-256 `e11b76b86d20c66920895239de6176aba4359a3b52398d257deab89249395896`
- Packed with `7z a -t7z -mhe=on -mx=1 -p`. The PC2 user typed the password at the 7-Zip prompt.
- Upload finished: Drive lists the file in `predictions/` at 299,777 bytes, the same as local (checked with the Drive connector).

## Problems and deviations
- The prompt says `NeuroState_Transfer/pred/`, but the Drive folder is `predictions/`, the one `shared/TRANSFER.md` lists and PC1/16 used. The archive went there.
- The first three unpack attempts failed because my command had `-p` with no value, which made 7-Zip try an empty password without asking. Removing `-p` fixed it. Nothing was extracted wrongly. All hashes were checked after the fix.
- Seven jobs had their best epoch at 1 or 2 (several small `scratch` arms and two `pre` arms). This note is only about when early stopping happened; no score was looked at.

## Questions for the director
none

## Next
Waiting for the next PC2 prompt (`06_screening_BC` is released; run it when the user asks).
