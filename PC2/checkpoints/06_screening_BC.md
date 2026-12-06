# Checkpoint: PC2 / 06_screening_BC.md

Status: DONE
Date and time: 2026-12-06 08:00 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: jobs at faf2ac7 (detached; same as run A and PC1/14; `dirty: false` in all 52 results.json). Patch and merge at 643fb6b (newest on branch claude/zealous-hawking-8ht0u0; contains eccd779)
Ops repo commit at start: 8d4bc14 (claims pushed in 910016e)

## What was done
- **Dependencies:** PC2/05 DONE, PC1/15 DONE, `shared/DECISIONS.md` has the 5 Dec "Screening runs B and C" entry.
- **Patch:** copied `package/package_patch_tuegy_2026-12-05.7z.001` and `.002` from the shared Drive (124 s). Both match PC1/15. The PC2 user extracted them at the 7-Zip prompt into `NS_WORKSPACE\epilepsy\patch_in` (616 files, 3,793,487,733 bytes). Applied with `python -m experiments.epilepsy.package --apply-patch` at 643fb6b, with a backup of the replaced files. Result: "patch applied, verify OK: 5166 files match MANIFEST.sha256" (85 s). `NS_DATA` was locked read-only again (0 writable files).
- **Code for the jobs:** NeuroState_V2 checked out at `faf2ac7`, detached, clean: the PC1/14 commit, the same as run A (rule 11).
- **Claims:** `scr_B_r0_f0`, `scr_B_r0_f1`, `scr_C_r0_f0`, `scr_C_r0_f1` in `PC2/units/claims.md`, pushed in ops `910016e` before any job started. The runner names these units `scr_r0_f<f>_s0`, which PC2 already claimed in 05.
- **Jobs:** job lists from `jobs.make_job_list("scr", 6 models, [R], [0], [0, 1], [0])` for R = B, then R = C, both units assigned to PC2: 26 jobs per run. Run with `python -m experiments.epilepsy.run_job --jobs <list> --machine PC2 --parallel 3`: up to 3 small-model jobs side by side, LaBraM alone. Run B finished before run C started.
- **Merge:** completeness only (`merge.py` at 643fb6b without `--scores`), over one job list holding runs A, B and C of folds 0-1.
- **Send:** each B and C job folder without `progress.pt*` was packed as one encrypted archive and copied to `NeuroState_Transfer/predictions/`. The PC2 user typed the password at the 7-Zip prompt.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Patched package | `NS_DATA` | 5,166 files in MANIFEST | MANIFEST b0148b498b50 |
| Backup of replaced files | `NS_WORKSPACE\epilepsy\patch_backup\` | 615 files | – |
| Job folders | `NS_RESULTS\scr_<model>_<B,C>_r0_f<0,1>_s0_<arm>\` | 52 | – |
| Job lists | `NS_WORKSPACE\epilepsy\joblists\pc2_scr_<B,C>_r0_f01.csv`, combined `pc2_scr_ABC_r0_f01.csv` | 26, 26, 78 rows | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc2_scr_ABC_f01_completeness\` | merge_report.json / .md | – |
| Upload copy (no `progress.pt`) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC2_scr_BC_2026-12-06\` | 52 folders, 260 files, 1,761,652 bytes | – |
| Encrypted archive | `NeuroState_Transfer/predictions/pred_PC2_scr_BC_2026-12-06.7z` | 602,561 bytes, 1 part | bb679c00e290 |

## Numbers that matter
**Source:** each job's `results.json` (`status`, `machine`, `code`, `resumed`, `fit_minutes`, `minutes`, `environment.gpu`) and the epoch counters (`st.best_epoch`, `st.epoch`) in its `progress.pt`. No validation or test value was read or printed (rule 14a).

**Patients per job** (from the job log; same in every job of a fold and run):
- Run B: fit 710 (643 epilepsy); val 24 (12), T1 40 (20), T2 148 (0), T3 28 (28) in fold 0 and 27 (27) in fold 1.
- Run C: fit 1,859 (643 epilepsy); val, T1, T2, T3 as in run B.

| Job | Status | Best epoch / epochs run | Fit min | Job min |
|---|---|---|---|---|
| `scr_eegnet_B_r0_f0_s0_scratch` | done | 9 / 17 | 2.71 | 2.80 |
| `scr_eegnet_B_r0_f0_s0_pre` | done | 20 / 28 | 4.16 | 4.24 |
| `scr_deep4_B_r0_f0_s0_scratch` | done | 1 / 9 | 1.50 | 1.59 |
| `scr_deep4_B_r0_f0_s0_pre` | done | 8 / 16 | 2.45 | 2.54 |
| `scr_shallow_B_r0_f0_s0_scratch` | done | 2 / 10 | 1.60 | 1.70 |
| `scr_shallow_B_r0_f0_s0_pre` | done | 9 / 17 | 2.51 | 2.62 |
| `scr_hybrid_B_r0_f0_s0_scratch` | done | 4 / 12 | 3.00 | 3.16 |
| `scr_hybrid_B_r0_f0_s0_pre` | done | 35 / 43 | 8.77 | 8.89 |
| `scr_seqcnn_B_r0_f0_s0_scratch` | done | 3 / 11 | 1.50 | 1.59 |
| `scr_seqcnn_B_r0_f0_s0_pre` | done | 1 / 13 | 1.69 | 1.78 |
| `scr_labram_B_r0_f0_s0_scratch` | done | 11 / 19 | 9.82 | 10.03 |
| `scr_labram_B_r0_f0_s0_pre` | done | 23 / 31 | 17.14 | 17.36 |
| `scr_labram_B_r0_f0_s0_rand` | done | 8 / 16 | 7.97 | 8.18 |
| `scr_eegnet_B_r0_f1_s0_scratch` | done | 8 / 16 | 2.59 | 2.68 |
| `scr_eegnet_B_r0_f1_s0_pre` | done | 14 / 22 | 3.22 | 3.31 |
| `scr_deep4_B_r0_f1_s0_scratch` | done | 1 / 9 | 1.57 | 1.67 |
| `scr_deep4_B_r0_f1_s0_pre` | done | 6 / 14 | 2.17 | 2.26 |
| `scr_shallow_B_r0_f1_s0_scratch` | done | 18 / 26 | 3.83 | 3.93 |
| `scr_shallow_B_r0_f1_s0_pre` | done | 7 / 15 | 2.24 | 2.35 |
| `scr_hybrid_B_r0_f1_s0_scratch` | done | 8 / 16 | 4.04 | 4.21 |
| `scr_hybrid_B_r0_f1_s0_pre` | done | 9 / 17 | 3.91 | 4.07 |
| `scr_seqcnn_B_r0_f1_s0_scratch` | done | 1 / 9 | 1.22 | 1.32 |
| `scr_seqcnn_B_r0_f1_s0_pre` | done | 18 / 26 | 2.94 | 3.00 |
| `scr_labram_B_r0_f1_s0_scratch` | done | 10 / 18 | 9.21 | 9.43 |
| `scr_labram_B_r0_f1_s0_pre` | done | 10 / 18 | 9.22 | 9.43 |
| `scr_labram_B_r0_f1_s0_rand` | done | 14 / 22 | 11.62 | 11.83 |
| `scr_eegnet_C_r0_f0_s0_scratch` | done | 2 / 10 | 4.35 | 4.44 |
| `scr_eegnet_C_r0_f0_s0_pre` | done | 1 / 13 | 5.47 | 5.56 |
| `scr_deep4_C_r0_f0_s0_scratch` | done | 7 / 15 | 6.67 | 6.75 |
| `scr_deep4_C_r0_f0_s0_pre` | done | 1 / 13 | 5.42 | 5.51 |
| `scr_shallow_C_r0_f0_s0_scratch` | done | 11 / 19 | 7.85 | 7.96 |
| `scr_shallow_C_r0_f0_s0_pre` | done | 5 / 13 | 5.09 | 5.20 |
| `scr_hybrid_C_r0_f0_s0_scratch` | done | 3 / 11 | 8.98 | 9.16 |
| `scr_hybrid_C_r0_f0_s0_pre` | done | 14 / 22 | 14.80 | 14.92 |
| `scr_seqcnn_C_r0_f0_s0_scratch` | done | 2 / 10 | 4.18 | 4.30 |
| `scr_seqcnn_C_r0_f0_s0_pre` | done | 7 / 15 | 5.52 | 5.63 |
| `scr_labram_C_r0_f0_s0_scratch` | done | 11 / 19 | 25.12 | 25.34 |
| `scr_labram_C_r0_f0_s0_pre` | done | 8 / 16 | 20.44 | 20.65 |
| `scr_labram_C_r0_f0_s0_rand` | done | 1 / 13 | 15.73 | 15.95 |
| `scr_eegnet_C_r0_f1_s0_scratch` | done | 10 / 18 | 7.72 | 7.81 |
| `scr_eegnet_C_r0_f1_s0_pre` | done | 9 / 17 | 6.83 | 6.93 |
| `scr_deep4_C_r0_f1_s0_scratch` | done | 13 / 21 | 9.02 | 9.12 |
| `scr_deep4_C_r0_f1_s0_pre` | done | 5 / 13 | 5.16 | 5.25 |
| `scr_shallow_C_r0_f1_s0_scratch` | done | 14 / 22 | 8.88 | 8.99 |
| `scr_shallow_C_r0_f1_s0_pre` | done | 3 / 13 | 5.09 | 5.20 |
| `scr_hybrid_C_r0_f1_s0_scratch` | done | 7 / 15 | 13.05 | 13.22 |
| `scr_hybrid_C_r0_f1_s0_pre` | done | 17 / 25 | 17.79 | 17.91 |
| `scr_seqcnn_C_r0_f1_s0_scratch` | done | 3 / 11 | 4.91 | 5.02 |
| `scr_seqcnn_C_r0_f1_s0_pre` | done | 3 / 13 | 5.48 | 5.59 |
| `scr_labram_C_r0_f1_s0_scratch` | done | 2 / 13 | 15.76 | 15.99 |
| `scr_labram_C_r0_f1_s0_pre` | done | 2 / 13 | 16.11 | 16.33 |
| `scr_labram_C_r0_f1_s0_rand` | done | 2 / 13 | 15.64 | 15.86 |

- The epoch counts include the 5 head epochs of the `pre` arms and of every LaBraM arm.
- **All 52 jobs:** machine PC2, GPU NVIDIA GeForce RTX 5070, commit `faf2ac7`, `dirty: false`, `resumed: false`.
- **Run B:** 5,502 s (91.7 min) wall time, 02:01-03:33; sum of job minutes 126.0. The runner reported "26 job(s): 26 done or skipped, 0 not".
- **Run C:** 10,215 s (170.3 min) wall time, 03:33-06:23; sum of job minutes 264.6. The runner reported "26 job(s): 26 done or skipped, 0 not".

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: job IDs and aggregate counts only; no patient IDs, scores or password |
| Rule 14a: no validation / test number read or reported | yes: only status, epochs, minutes, GPU, commit and the merge's completeness fields were read |
| Patch parts vs PC1/15 | 2 / 2 match: `.001` 2,147,483,648 B `ba4b2235f12120fbfc2e55e1d71acc4dc962ae213d61024233f9808bdef5ccd7`; `.002` 1,279,659,043 B `79fabb0170e7255afb59c7fb296fe9128feaf0382af6becca115ec351815c7d1` |
| Package verify after patch | "verify OK: 5166 files match MANIFEST.sha256" |
| New MANIFEST SHA-256 = PC1/15 | yes, `b0148b498b50ae2dabee55058d4c105a7c5167885d4477b8c77237000ce32aae` |
| One commit for all units (rule 11) | yes, `faf2ac7` in all 52, the same as run A's 26 |
| Completeness merge (newest `merge.py`, no `--scores`), runs A+B+C | finished 78 / 78; problems: 0 |
| Late fusion | 0 / 12 complete: it needs PC4's Level 0 jobs, which are not merged here. Expected |
| Archive encrypted (`-mhe=on`) | yes: `7z l` with a wrong password gives "Cannot open encrypted archive" |
| SHA-256 on the Drive mount = local | yes |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
**Received** from `NeuroState_Transfer/package/`: `package_patch_tuegy_2026-12-05.7z.001`, `.002`, both matching PC1/15.

**Sent** to `NeuroState_Transfer/predictions/` on 6 Dec 2026 at 07:57, through the Drive for desktop mount:
- `pred_PC2_scr_BC_2026-12-06.7z`: 1 part, 602,561 bytes, SHA-256 `bb679c00e290edbf17186a9a819d956d3aec368d97e1773e4b822c6c408934b4`
- Packed with `7z a -t7z -mhe=on -mx=1 -p`. The PC2 user typed the password at the 7-Zip prompt.
- Upload finished: Drive lists the file in `predictions/` at 602,561 bytes, the same as local (checked with the Drive connector).

## Problems and deviations
- The prompt says `NeuroState_Transfer/pred/`, but the Drive folder is `predictions/`, the one `shared/TRANSFER.md` lists and used in 05. The archive went there.
- A merge per run (B alone, C alone) reports each other run's folders in `NS_RESULTS` as "unexpected" (52 per run). They are not problems with the jobs. One merge over the combined A+B+C job list has 0 problems, and that is the result reported.
- Code: the patch and merge ran at 643fb6b (newest), the jobs at faf2ac7, as the prompt asks. The checkout is back at faf2ac7.
- Several jobs had their best epoch at 1 or 2, including all three LaBraM arms of run C fold 1. This note is only about when early stopping happened; no score was looked at.

## Questions for the director
none

## Next
Waiting for the next PC2 prompt.
