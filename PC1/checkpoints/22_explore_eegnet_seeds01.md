# Checkpoint: PC1 / 22_explore_eegnet_seeds01

Status: DONE
Date and time: 2026-12-08 21:59
Machine: PC1 (RTX 5070, 12 GB)
Who ran it: Mohammed
NeuroState_V2 commit used: 62a949dd288a06b5516c199418c777c286b813c1 (detached) for the jobs; `merge.py` from 7ac01bd17568786693a1dc870184615107cbce36 (head of `claude/zealous-hawking-8ht0u0`) for the completeness merge only
Ops repo commit at start: 7844af3 (units claimed in 2eeb4ca)

## What was done
- Dependencies: PC1/21 DONE; `shared/DECISIONS.md` has the 8 Dec entry "Exploratory EEGNet pair approved".
- `62a949d`, clean tree, `train.DEFAULTS['pool']` = `attention`.
- **Separate results folder:** `NS_RESULTS` was set to the new folder `results_explore_eegnet` in this prompt's shell only. It was empty before the first job. The Study 1 `conf_` folders are unchanged (see *Checks run*).
- **Stage 1:** seed 0 was on PC1; seed 1 was downloaded from `stage1/` (PC3) and unpacked into `NS_CKPT`. All hashes match.
- **Claimed** the 30 units `xeeg_r{0-2}_f{0-4}_s{0,1}` in `PC1/units/claims.md`, pushed before the first job. No other PC had an `xeeg` claim.
- **Jobs:** 60 `eegnet` run B jobs (30 `scratch`, 30 `pre`), two side by side. All 60 done: no failures, no resumes.
- **Completeness merge** (no `--scores`): 60 / 60 finished, 0 problems.
- **Sent** the 60 job folders, encrypted, to `predictions/explore_eegnet/`.
- **Rule 14a:** no validation or test number was read, printed or written. The table script reads only status, settings, patient / window counts, epoch counters and minutes.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Stage 1 seed 1 checkpoint received | `NS_CKPT\s1_eegnet_s1.pt` | 1 | `896eaee5d2fe` |
| Job list | `NS_WORKSPACE\epilepsy\joblists\pc1_xeeg_s01.csv` | 60 jobs | – |
| Job folders (not in git) | `NS_WORKSPACE\epilepsy\results_explore_eegnet\conf_eegnet_B_r<r>_f<f>_s<k>_<arm>\` | 60 | – |
| Logs and table script | `NS_WORKSPACE\epilepsy\logs\pc1_xeeg_*` | – | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc1_xeeg_s01_completeness\` | 2 files | – |
| Prediction archive | `NS_WORKSPACE\epilepsy\pred_out\` and Drive | 1 | `1879d5281c66` |

## Numbers that matter

From the job `results.json` and `progress.pt` (epoch counters), and the run log. No scores.

- **Wall time:** 68.2 min (20:49-21:57, 8 Dec). Sum of job minutes: 130.2. Longest job: 5.11 min.
- **Every job:** `status` done, `cfg.pool` attention, commit `62a949d`, `dirty` false, `resumed` false, machine PC1, RTX 5070, package MANIFEST `b0148b498b50...`, network seed = 100 r + f + 1000 k.
- **Start weights:** every `pre` job of seed k starts from `s1_eegnet_s<k>.pt`; no `scratch` job has an `init_ckpt`.
- **Pairing with `hybrid` (PC1/21):** for all 60, the `hybrid` B job with the same repeat, fold, seed and arm has the same machine, commit, seeds, split lock, package hashes and `counts`.

Epoch ranges per arm (30 jobs each; max 40 epochs, patience 8):

| Arm | Best epoch | Epochs run | Job minutes | Jobs with best epoch 1 |
|---|---|---|---|---|
| scratch | 1-28 | 9-36 | 1.42-5.11 | 11 |
| pre | 1-23 | 13-31 | 1.76-4.34 | 6 |

### Job table (`eegnet` B)
| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool | Start checkpoint |
|---|---|---|---|---|---|---|
| `conf_eegnet_B_r0_f0_s0_scratch` | done | 13 / 21 | 3.34 | 3.47 | attention | - |
| `conf_eegnet_B_r0_f0_s0_pre` | done | 6 / 14 | 2.29 | 2.44 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r0_f1_s0_scratch` | done | 2 / 10 | 1.57 | 1.69 | attention | - |
| `conf_eegnet_B_r0_f1_s0_pre` | done | 1 / 13 | 1.91 | 2.05 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r0_f2_s0_scratch` | done | 1 / 9 | 1.37 | 1.48 | attention | - |
| `conf_eegnet_B_r0_f2_s0_pre` | done | 8 / 16 | 2.24 | 2.35 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r0_f3_s0_scratch` | done | 5 / 13 | 1.90 | 2.02 | attention | - |
| `conf_eegnet_B_r0_f3_s0_pre` | done | 6 / 14 | 1.94 | 2.06 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r0_f4_s0_scratch` | done | 3 / 11 | 1.59 | 1.71 | attention | - |
| `conf_eegnet_B_r0_f4_s0_pre` | done | 4 / 13 | 1.79 | 1.91 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r1_f0_s0_scratch` | done | 1 / 9 | 1.31 | 1.44 | attention | - |
| `conf_eegnet_B_r1_f0_s0_pre` | done | 5 / 13 | 1.72 | 1.83 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r1_f1_s0_scratch` | done | 9 / 17 | 2.27 | 2.38 | attention | - |
| `conf_eegnet_B_r1_f1_s0_pre` | done | 5 / 13 | 1.82 | 1.94 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r1_f2_s0_scratch` | done | 1 / 9 | 1.32 | 1.43 | attention | - |
| `conf_eegnet_B_r1_f2_s0_pre` | done | 6 / 14 | 1.91 | 2.02 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r1_f3_s0_scratch` | done | 1 / 9 | 1.31 | 1.43 | attention | - |
| `conf_eegnet_B_r1_f3_s0_pre` | done | 5 / 13 | 1.78 | 1.91 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r1_f4_s0_scratch` | done | 10 / 18 | 2.55 | 2.68 | attention | - |
| `conf_eegnet_B_r1_f4_s0_pre` | done | 7 / 15 | 1.95 | 2.07 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r2_f0_s0_scratch` | done | 10 / 18 | 2.55 | 2.67 | attention | - |
| `conf_eegnet_B_r2_f0_s0_pre` | done | 17 / 25 | 3.39 | 3.52 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r2_f1_s0_scratch` | done | 1 / 9 | 1.31 | 1.44 | attention | - |
| `conf_eegnet_B_r2_f1_s0_pre` | done | 1 / 13 | 1.81 | 1.93 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r2_f2_s0_scratch` | done | 4 / 12 | 1.72 | 1.84 | attention | - |
| `conf_eegnet_B_r2_f2_s0_pre` | done | 6 / 14 | 1.82 | 1.93 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r2_f3_s0_scratch` | done | 2 / 10 | 1.50 | 1.61 | attention | - |
| `conf_eegnet_B_r2_f3_s0_pre` | done | 6 / 14 | 1.93 | 2.05 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r2_f4_s0_scratch` | done | 9 / 17 | 2.38 | 2.49 | attention | - |
| `conf_eegnet_B_r2_f4_s0_pre` | done | 4 / 13 | 1.79 | 1.91 | attention | s1_eegnet_s0.pt |
| `conf_eegnet_B_r0_f0_s1_scratch` | done | 3 / 11 | 1.58 | 1.70 | attention | - |
| `conf_eegnet_B_r0_f0_s1_pre` | done | 5 / 13 | 1.79 | 1.90 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r0_f1_s1_scratch` | done | 1 / 9 | 1.31 | 1.43 | attention | - |
| `conf_eegnet_B_r0_f1_s1_pre` | done | 4 / 13 | 1.81 | 1.93 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r0_f2_s1_scratch` | done | 7 / 15 | 2.14 | 2.26 | attention | - |
| `conf_eegnet_B_r0_f2_s1_pre` | done | 23 / 31 | 4.22 | 4.34 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r0_f3_s1_scratch` | done | 3 / 11 | 1.60 | 1.72 | attention | - |
| `conf_eegnet_B_r0_f3_s1_pre` | done | 13 / 21 | 2.87 | 2.99 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r0_f4_s1_scratch` | done | 9 / 17 | 2.38 | 2.50 | attention | - |
| `conf_eegnet_B_r0_f4_s1_pre` | done | 10 / 18 | 2.46 | 2.58 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r1_f0_s1_scratch` | done | 1 / 9 | 1.31 | 1.44 | attention | - |
| `conf_eegnet_B_r1_f0_s1_pre` | done | 1 / 13 | 1.81 | 1.93 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r1_f1_s1_scratch` | done | 28 / 36 | 4.99 | 5.11 | attention | - |
| `conf_eegnet_B_r1_f1_s1_pre` | done | 10 / 18 | 2.48 | 2.60 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r1_f2_s1_scratch` | done | 6 / 14 | 2.00 | 2.13 | attention | - |
| `conf_eegnet_B_r1_f2_s1_pre` | done | 1 / 13 | 1.80 | 1.93 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r1_f3_s1_scratch` | done | 9 / 17 | 2.43 | 2.55 | attention | - |
| `conf_eegnet_B_r1_f3_s1_pre` | done | 4 / 13 | 1.83 | 1.94 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r1_f4_s1_scratch` | done | 1 / 9 | 1.32 | 1.44 | attention | - |
| `conf_eegnet_B_r1_f4_s1_pre` | done | 11 / 19 | 2.62 | 2.74 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r2_f0_s1_scratch` | done | 10 / 18 | 2.53 | 2.65 | attention | - |
| `conf_eegnet_B_r2_f0_s1_pre` | done | 15 / 23 | 3.15 | 3.26 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r2_f1_s1_scratch` | done | 1 / 9 | 1.32 | 1.44 | attention | - |
| `conf_eegnet_B_r2_f1_s1_pre` | done | 1 / 13 | 1.79 | 1.91 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r2_f2_s1_scratch` | done | 11 / 19 | 2.66 | 2.78 | attention | - |
| `conf_eegnet_B_r2_f2_s1_pre` | done | 10 / 18 | 2.47 | 2.59 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r2_f3_s1_scratch` | done | 1 / 9 | 1.30 | 1.42 | attention | - |
| `conf_eegnet_B_r2_f3_s1_pre` | done | 6 / 14 | 1.94 | 2.06 | attention | s1_eegnet_s1.pt |
| `conf_eegnet_B_r2_f4_s1_scratch` | done | 1 / 9 | 1.33 | 1.46 | attention | - |
| `conf_eegnet_B_r2_f4_s1_pre` | done | 1 / 13 | 1.65 | 1.76 | attention | s1_eegnet_s1.pt |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate counts, job IDs and timings only; no patient IDs, no password, no score |
| Tests | not run (PC1 writes no code; no code changed) |
| Commit `62a949d`, clean tree, pool `attention` before the jobs; same commit and clean after | yes |
| Stage 1 seed 0 `s1_eegnet_s0.pt` | `128b81c98f50675f59d8c6d4d87eaa36c7f10d8547e4da5e23b6ebf735315c44` = PC1/13 |
| Stage 1 seed 1 archive `s1_eegnet_s1_2026-12-06.7z` (1 part, 9,712 bytes) | `c28868eeed7a2cfc7979aa39c9905570d84d27e497e26f525470f1e608d96f8d` = PC3/04 |
| Stage 1 seed 1 `s1_eegnet_s1.pt` | `896eaee5d2fe3ebbb3a3a5e2675bf699f816dc7aa7fd7301ee8c44c1c38ec222` = PC3/04 |
| Package | `--verify` OK, 5166 files (run on 8 Dec, shortly before this prompt); MANIFEST hashed again in this prompt: `b0148b498b50...` = PC1/15 |
| Study template | loads with the pinned SHA-256 `7c321de26a05...`, shape (4, 19) |
| `results_explore_eegnet` empty before the first job; afterwards holds exactly the 60 listed jobs | yes |
| Study 1 `conf_` folders in `results`, before / after | 180 / 180; 1,260 / 1,260 files, with identical paths, sizes and modification times; no `conf_eegnet` folder there |
| All job IDs parse (`jobs.parse_job_id`) | 60 / 60 |
| First finished jobs: pool, commit, start weights | attention, `62a949d`, `pre` from `s1_eegnet_s0.pt`, `scratch` none |
| Completeness merge (`merge.py` at `7ac01bd`, no `--scores`) | finished 60 / 60, **0 problems** |
| Archive: `7z t`; 60 folders / 300 files; no `progress.pt` inside | OK |
| Archive: `7z l -p-` (no password) | refused, exit 2 |
| Drive copy hash = local hash | yes |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Received** from `NeuroState_Transfer/stage1/`: `s1_eegnet_s1_2026-12-06.7z`, 1 part (hash above).

**Sent** to `NeuroState_Transfer/predictions/explore_eegnet/` (subfolder created by PC1), with the **team** password (rule 5a; the password was given in the chat):

| Archive | Parts | Written | Bytes | SHA-256 |
|---|---|---|---|---|
| `pred_PC1_xeeg_2026-12-08.7z` | 1 | 21:58 | 698,161 | `1879d5281c66053d4e9374c5286f0f4876c9da58d673320f8fd1fc8c5922509d` |

- **Contents:** the 60 job folders with `results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`; `progress.pt*` left out.
- **Not checked:** nobody confirmed in the Drive web page that the cloud copy finished uploading (0.7 MB).

## Problems and deviations
- **Two code versions on disk:** the newest `merge.py` ran from an exported copy of `7ac01bd` (`NS_WORKSPACE\code\merge_7ac01bd\`), so the `62a949d` checkout stayed unchanged. The copy's `merge.py` equals the committed file apart from Windows line endings.
- **Merge report line "Late fusion folds complete: 0 / 30":** expected, because this job list has only `eegnet`. It is not counted as a problem.

## Questions for the director
none

## Next
- No PC1 prompt is left without a checkpoint. PC1's part of the EEGNet pair is done; the scores open in PC4/17, after PC2/09 and PC4/16.
- PC1 waits for the next release (Study 2 confirmation, after PC2/08).
