# Checkpoint: PC2 / 08_study2_screening.md

Status: DONE (updated 8 Dec; first written as BLOCKED the same evening, ops `1dcca83`)
Date and time: 2026-12-08 22:14 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: `62a949d` (`62a949dd288a06b5516c199418c777c286b813c1`, detached, clean tree) for all jobs; `merge.py` from `27c9e5f`, the newest at the time
Ops repo commit at start: 83ff9cb

**Headline:** Study 2 screening is complete: 60 / 60 jobs done, all `attention`, completeness checks 60 / 60 with 0 problems, predictions uploaded with the team password.

## What was done
- **Dependencies:** PC2/07 DONE, PC4/07 DONE, `shared/STUDY2_PREREGISTRATION.md` dated 7 Dec 2026.
- **Code:** `62a949d`; `train.DEFAULTS['pool']` prints `attention`.
- **Inputs:** package, LaBraM stage 1 seed 0, published LaBraM weights and study template checked (see *Checks run*).
- **First job alone:** `s2scr_labram_ms_A_r0_f0_s0_scratch`, then the rest.
- **Runs:** `run_job --jobs <list> --machine PC2 --parallel 1`, run A, then B, then C, one job at a time. The script checked the commit and clean tree before each run.
- **Merge:** completeness only, no `--scores` (see *Problems and deviations*).
- **Send:** the 60 folders without `progress.pt*`, packed as one archive with the team password, tested and copied to `NeuroState_Transfer/predictions/`. The password was given in the chat (rule 5a).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Job folders | `NS_RESULTS\s2scr_<model>_<A,B,C>_r0_f<0-4>_s0_<arm>\` | 60 | – |
| Job lists | `NS_WORKSPACE\epilepsy\joblists\pc2_s2scr_<A,B,C>_r0_f04.csv` | 20 rows each | – |
| Completeness merge | `NS_WORKSPACE\epilepsy\merge\pc2_s2scr_completeness\` | merge_report.json / .md | – |
| Unchanged merge tool's report | `NS_WORKSPACE\epilepsy\merge\pc2_s2scr_asis\` | merge_report.json / .md | – |
| Upload copy (no `progress.pt*`) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC2_s2scr_2026-12-08\` | 60 folders, 300 files, 2,103,480 bytes | – |
| Encrypted archive | `NeuroState_Transfer/predictions/pred_PC2_s2scr_2026-12-08.7z` | 703,681 bytes, 1 part | 1628c1f0bb09 |

## Numbers that matter
**Source:** each job's `results.json` (`status`, `machine`, `code`, `resumed`, `fit_minutes`, `minutes`, `cfg.pool`, `environment.gpu`) and the epoch counters in its `progress.pt`. No validation or test number was read, printed or written.

**First job (step 3), `s2scr_labram_ms_A_r0_f0_s0_scratch`:**

| Status | `cfg.pool` | Minutes (fit) | Peak GPU memory, PyTorch |
|---|---|---|---|
| done | attention | 2.54 (2.03) | 4.90 GiB allocated, 5.35 GiB reserved |

**Wall time per run** (the runner reported "20 job(s): 20 done or skipped, 0 not" for each):

| Run | Wall time | Start - end (local) | Sum of job minutes |
|---|---|---|---|
| A | 2,029 s (33.8 min) for 19 jobs; the first job ran before, 16:47 - 16:50 | 7 Dec 16:50 - 17:24 | 36.2 |
| B | 9,066 s (151.1 min) | 7 Dec 17:24 - 19:55 | 150.9 |
| C | 20,896 s (348.3 min) | 7 Dec 19:55 - 8 Dec 01:43 | 348.1 |

**Job table:**

| Job | Status | Best epoch / epochs run | Fit min | Job min | Pool |
|---|---|---|---|---|---|
| `s2scr_labram_A_r0_f0_s0_scratch` | done | 14 / 22 | 1.24 | 1.46 | attention |
| `s2scr_labram_A_r0_f0_s0_pre` | done | 11 / 19 | 1.03 | 1.25 | attention |
| `s2scr_labram_ms_A_r0_f0_s0_scratch` | done | 13 / 21 | 2.03 | 2.54 | attention |
| `s2scr_labram_ms_A_r0_f0_s0_pre` | done | 6 / 14 | 1.28 | 1.77 | attention |
| `s2scr_labram_A_r0_f1_s0_scratch` | done | 3 / 13 | 0.67 | 0.89 | attention |
| `s2scr_labram_A_r0_f1_s0_pre` | done | 23 / 31 | 1.77 | 1.98 | attention |
| `s2scr_labram_ms_A_r0_f1_s0_scratch` | done | 3 / 13 | 1.20 | 1.68 | attention |
| `s2scr_labram_ms_A_r0_f1_s0_pre` | done | 10 / 18 | 1.68 | 2.16 | attention |
| `s2scr_labram_A_r0_f2_s0_scratch` | done | 6 / 14 | 0.72 | 0.94 | attention |
| `s2scr_labram_A_r0_f2_s0_pre` | done | 17 / 25 | 1.39 | 1.60 | attention |
| `s2scr_labram_ms_A_r0_f2_s0_scratch` | done | 8 / 16 | 1.47 | 1.95 | attention |
| `s2scr_labram_ms_A_r0_f2_s0_pre` | done | 8 / 16 | 1.46 | 1.94 | attention |
| `s2scr_labram_A_r0_f3_s0_scratch` | done | 24 / 32 | 1.80 | 2.01 | attention |
| `s2scr_labram_A_r0_f3_s0_pre` | done | 11 / 19 | 1.01 | 1.23 | attention |
| `s2scr_labram_ms_A_r0_f3_s0_scratch` | done | 14 / 22 | 2.02 | 2.50 | attention |
| `s2scr_labram_ms_A_r0_f3_s0_pre` | done | 11 / 19 | 1.72 | 2.21 | attention |
| `s2scr_labram_A_r0_f4_s0_scratch` | done | 14 / 22 | 1.22 | 1.43 | attention |
| `s2scr_labram_A_r0_f4_s0_pre` | done | 10 / 18 | 0.97 | 1.19 | attention |
| `s2scr_labram_ms_A_r0_f4_s0_scratch` | done | 22 / 30 | 2.85 | 3.33 | attention |
| `s2scr_labram_ms_A_r0_f4_s0_pre` | done | 10 / 18 | 1.68 | 2.16 | attention |
| `s2scr_labram_B_r0_f0_s0_scratch` | done | 6 / 14 | 4.46 | 4.68 | attention |
| `s2scr_labram_B_r0_f0_s0_pre` | done | 7 / 15 | 4.83 | 5.05 | attention |
| `s2scr_labram_ms_B_r0_f0_s0_scratch` | done | 8 / 16 | 8.79 | 9.27 | attention |
| `s2scr_labram_ms_B_r0_f0_s0_pre` | done | 11 / 19 | 10.54 | 11.03 | attention |
| `s2scr_labram_B_r0_f1_s0_scratch` | done | 7 / 15 | 4.84 | 5.06 | attention |
| `s2scr_labram_B_r0_f1_s0_pre` | done | 6 / 14 | 4.44 | 4.66 | attention |
| `s2scr_labram_ms_B_r0_f1_s0_scratch` | done | 4 / 13 | 7.05 | 7.53 | attention |
| `s2scr_labram_ms_B_r0_f1_s0_pre` | done | 7 / 15 | 8.20 | 8.68 | attention |
| `s2scr_labram_B_r0_f2_s0_scratch` | done | 5 / 13 | 4.03 | 4.24 | attention |
| `s2scr_labram_B_r0_f2_s0_pre` | done | 5 / 13 | 4.02 | 4.24 | attention |
| `s2scr_labram_ms_B_r0_f2_s0_scratch` | done | 5 / 13 | 7.00 | 7.49 | attention |
| `s2scr_labram_ms_B_r0_f2_s0_pre` | done | 1 / 13 | 6.96 | 7.45 | attention |
| `s2scr_labram_B_r0_f3_s0_scratch` | done | 6 / 14 | 4.42 | 4.64 | attention |
| `s2scr_labram_B_r0_f3_s0_pre` | done | 12 / 20 | 6.84 | 7.06 | attention |
| `s2scr_labram_ms_B_r0_f3_s0_scratch` | done | 17 / 25 | 14.09 | 14.57 | attention |
| `s2scr_labram_ms_B_r0_f3_s0_pre` | done | 11 / 19 | 10.51 | 10.99 | attention |
| `s2scr_labram_B_r0_f4_s0_scratch` | done | 11 / 19 | 6.43 | 6.64 | attention |
| `s2scr_labram_B_r0_f4_s0_pre` | done | 7 / 15 | 4.82 | 5.04 | attention |
| `s2scr_labram_ms_B_r0_f4_s0_scratch` | done | 10 / 18 | 9.96 | 10.44 | attention |
| `s2scr_labram_ms_B_r0_f4_s0_pre` | done | 13 / 21 | 11.69 | 12.18 | attention |
| `s2scr_labram_C_r0_f0_s0_scratch` | done | 9 / 17 | 10.50 | 10.72 | attention |
| `s2scr_labram_C_r0_f0_s0_pre` | done | 9 / 17 | 10.43 | 10.64 | attention |
| `s2scr_labram_ms_C_r0_f0_s0_scratch` | done | 12 / 20 | 22.39 | 22.88 | attention |
| `s2scr_labram_ms_C_r0_f0_s0_pre` | done | 9 / 17 | 18.25 | 18.73 | attention |
| `s2scr_labram_C_r0_f1_s0_scratch` | done | 1 / 13 | 7.43 | 7.65 | attention |
| `s2scr_labram_C_r0_f1_s0_pre` | done | 4 / 13 | 7.43 | 7.65 | attention |
| `s2scr_labram_ms_C_r0_f1_s0_scratch` | done | 4 / 13 | 13.74 | 14.22 | attention |
| `s2scr_labram_ms_C_r0_f1_s0_pre` | done | 8 / 16 | 17.11 | 17.59 | attention |
| `s2scr_labram_C_r0_f2_s0_scratch` | done | 5 / 13 | 7.42 | 7.64 | attention |
| `s2scr_labram_C_r0_f2_s0_pre` | done | 18 / 26 | 17.18 | 17.40 | attention |
| `s2scr_labram_ms_C_r0_f2_s0_scratch` | done | 21 / 29 | 32.13 | 32.62 | attention |
| `s2scr_labram_ms_C_r0_f2_s0_pre` | done | 25 / 33 | 36.68 | 37.17 | attention |
| `s2scr_labram_C_r0_f3_s0_scratch` | done | 8 / 16 | 9.66 | 9.88 | attention |
| `s2scr_labram_C_r0_f3_s0_pre` | done | 14 / 22 | 14.15 | 14.37 | attention |
| `s2scr_labram_ms_C_r0_f3_s0_scratch` | done | 2 / 13 | 13.69 | 14.18 | attention |
| `s2scr_labram_ms_C_r0_f3_s0_pre` | done | 11 / 19 | 20.56 | 21.05 | attention |
| `s2scr_labram_C_r0_f4_s0_scratch` | done | 13 / 21 | 13.46 | 13.68 | attention |
| `s2scr_labram_C_r0_f4_s0_pre` | done | 24 / 32 | 21.73 | 21.95 | attention |
| `s2scr_labram_ms_C_r0_f4_s0_scratch` | done | 13 / 21 | 23.03 | 23.52 | attention |
| `s2scr_labram_ms_C_r0_f4_s0_pre` | done | 14 / 22 | 24.10 | 24.59 | attention |

- The epoch counts include the 5 head-only epochs.
- **All 60 jobs:** machine PC2, RTX 5070, commit `62a949d`, `dirty: false`, `resumed: false`.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC2/` text files; pattern search finds nothing; job IDs and timings only |
| No validation / test number read, printed or written | yes |
| `package.py --verify` | "verify OK: 5166 files match MANIFEST.sha256"; MANIFEST `b0148b498b50` = PC1/15 |
| `s1_labram_s0.pt` vs PC1/13 | match, `d00356df88bf` |
| Published LaBraM weights vs PC1/13 | match, `7c50583826af` |
| Study template, pinned SHA-256 | loads as (4, 19) |
| Pool and commit | `attention` and `62a949d` in 60 / 60 |
| `merge.py` at `27c9e5f`, unchanged | 0 / 60, 60 "missing": it skips Study 2 folders by design (`study2_ignored` 60) |
| Same `merge.py` checks with only the Study 2 skip turned off | **60 / 60, 0 problems** |
| Password is the team one | yes: it opens `pred_PC1_scr_att_f23_2026-12-07.7z` and `study_template_2026-12-05.7z` |
| Archive | `7z t`: 300 files, "Everything is Ok"; a wrong password gives "Cannot open encrypted archive" |
| SHA-256 on the Drive mount = local | yes |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
**Sent** to `NeuroState_Transfer/predictions/` on 8 Dec 2026 at 22:12, through the Drive for desktop mount:
- `pred_PC2_s2scr_2026-12-08.7z`: 1 part, 703,681 bytes, SHA-256 `1628c1f0bb0976600fae81bcff4caf6776289eb69fed77e22ecb244362d8cdd6`
- Contents: the 60 job folders (`results.json`, `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `log.txt`).
- Packed with `7z a -t7z -mhe=on -mx=1 -p<password>`. The password was given in the chat.
- Upload finished: Drive lists the file at 703,681 bytes, the same as local (checked with the Drive connector).

## Problems and deviations
- **Password.** `pred_PC2_scr_att_2026-12-07.7z` (PC2/07) was packed with a different password, which opens none of the three PC1 archives tried. This agrees with PC4/09. This archive uses the team password, and so do PC2's `s1_labram_s1` and `s1_labram_s2` archives (both tested).
- **Merge tool skips Study 2.** Step 5's "60 / 60, 0 problems" cannot come from `merge.py` as it is. A small wrapper outside the repo (`NS_WORKSPACE\epilepsy\merge\s2_merge.py`) turns off only that skip and refuses `--scores`; it ran on the upload copy.
- **Late checkpoint.** Training ended on 8 Dec at 01:43; the upload and this checkpoint waited for the team password until that evening.

## Questions for the director
1. Does the Study 2 choice need a merge / choice tool that accepts `s2scr_` jobs? `merge.py` at `27c9e5f` skips them.

## Next
PC2/09 (`09_explore_eegnet_seeds234`), when the user asks.
