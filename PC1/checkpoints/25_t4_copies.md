# Checkpoint: PC1 / 25_t4_copies.md

Status: DONE
Date and time: 2026-12-10 02:45, local
Machine: PC1 (RTX 5070, 12 GB)
Who ran it: Mohammed
NeuroState_V2 commit used: `ff792f486330d10b02a693babd2c3936de7af3fb` (detached at the head of `claude/zealous-hawking-8ht0u0`; the commit recorded in PC4/23 and DECISIONS 10 Dec)
Ops repo commit at start: `cc7835f`

**No validation or T4 number was read, printed or written** (rule 14a). Only status, epochs, minutes, counts and hashes were read. `threshold_val90` in results.json was not opened.

## What was done
- **Dependencies:** `PC4/checkpoints/23_t4_code.md` is DONE; `shared/DECISIONS.md` has the 10 Dec entry "10-channel copies for T4" and the answer to PC4/23 (T4 = 316, commit `ff792f4`, 10-channel template `d8801265960c...`).
- **Commit:** checked out `ff792f4`: clean tree, `train.DEFAULTS['pool']` = `attention`.
- **Inputs, check only:**
  - package `--verify`: "verify OK: 5166 files match MANIFEST.sha256", and MANIFEST = `b0148b498b50...` as in PC4/23;
  - `study_template.load_template10()` accepted the pinned `TEMPLATE10_SHA256` `d8801265960c...`;
  - `s1_labram_s0..s4.pt` on disk = their trainers' SHA-256s (PC1/13, PC2/04, PC5/03).
- **Claims:** claimed `t4_r0_f{0-4}_s{0-4}` (25) in `PC1/units/claims.md` and pushed (ops `f435535`) before the first job.
- **Job list:** `python -m experiments.epilepsy.jobs --t4-list pc1_t4.csv --machine PC1`: 50 jobs (25 `labram`, 25 `labram_ms`), 25 units `t4_s2_r0_f<f>_s<k>`, all machine PC1.
- **Jobs:** `python -m experiments.epilepsy.run_job --jobs pc1_t4.csv --machine PC1`, one job at a time (labram and labram_ms alternate per unit; never side by side). Exit code 0; 50 / 50 done, no resume.
- **First job of each model checked:** 10 channels `F7 F3 F4 F8 T3 T4 T5 T6 O1 O2` (`windows10`), commit `ff792f4`, start from `s1_labram_s0.pt` (`d00356df88bf`); `labram_ms` maps = the 10-channel template (`sha256_10` `d8801265960c...`). Then checked for all 50 (table below).
- **Completeness merge** without scores (`merge.py --final`, no `--scores`) on a staged copy holding only the 50 t4 folders: **50 / 50, 0 problems.**
- **Sent:** the 50 folders without `progress.pt*` as one encrypted archive, tested first.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| t4 job folders (not in git) | `NS_RESULTS\t4_{labram,labram_ms}_A_r0_f<f>_s<k>_pre\` | 50 | – |
| Job list | `NS_WORKSPACE\epilepsy\joblists\pc1_t4.csv` | 50 jobs | – |
| Job table (no scores) | `NS_WORKSPACE\epilepsy\logs\pc1_t4_table.csv` / `.md` | 50 rows | – |
| Run log, wall time | `NS_WORKSPACE\epilepsy\logs\pc1_t4.log`, `pc1_t4_wall.txt` | – | – |
| Completeness merge (staged) | `NS_WORKSPACE\epilepsy\merge\pc1_t4_completeness_staged\` (staged copy `merge\stage_pc1_t4\`) | 2 files | – |
| Prediction archive (local copy) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC1_t4_2026-12-10.7z` | 600,929 bytes | `d736709c510e` |

## Numbers that matter

From the 50 `results.json` and `progress.pt` (`st` only); no score.
- **Wall time** (`pc1_t4_wall.txt`): 01:20:37 to 02:38:12, **77 min** for 50 jobs.
- **Per model:**

| Model | Jobs done | Minutes (min / median / max; sum) | Best epoch (min / median / max) | Epochs run (min / median / max) |
|---|---|---|---|---|
| `labram` A `pre` | 25 / 25 | 0.64 / 1.10 / 1.71; 27.0 | 2 / 13 / 26 | 14 / 22 / 35 |
| `labram_ms` A `pre` | 25 / 25 | 1.23 / 1.84 / 3.07; 50.0 | 4 / 12 / 24 | 14 / 21 / 33 |

- **Patients per job** (counts only): fit 135-136, validation 24, T4 316 in every job; `t4_without_windows` = 1 (the Nigeria patient left out, DECISIONS 10 Dec answer to PC4/23).
- **Stage 1 start:** each seed k uses `s1_labram_s<k>.pt`, 10 jobs per file: `d00356df88bf`, `66d786c0147b`, `e40675cf7528`, `08653fa56faf`, `917163a94b41`.

**Job table** (status, best epoch, epochs run, minutes; epochs counted from 0 for best):

| Job | Status | Best epoch | Epochs | Minutes |
|---|---|---|---|---|
| `t4_labram_A_r0_f0_s0_pre` | done | 6 | 15 | 0.96 |
| `t4_labram_ms_A_r0_f0_s0_pre` | done | 8 | 17 | 1.64 |
| `t4_labram_A_r0_f0_s1_pre` | done | 18 | 27 | 1.30 |
| `t4_labram_ms_A_r0_f0_s1_pre` | done | 10 | 19 | 1.72 |
| `t4_labram_A_r0_f0_s2_pre` | done | 21 | 30 | 1.41 |
| `t4_labram_ms_A_r0_f0_s2_pre` | done | 18 | 27 | 2.50 |
| `t4_labram_A_r0_f0_s3_pre` | done | 9 | 18 | 0.86 |
| `t4_labram_ms_A_r0_f0_s3_pre` | done | 19 | 28 | 2.61 |
| `t4_labram_A_r0_f0_s4_pre` | done | 16 | 25 | 1.22 |
| `t4_labram_ms_A_r0_f0_s4_pre` | done | 8 | 17 | 1.55 |
| `t4_labram_A_r0_f1_s0_pre` | done | 6 | 15 | 0.67 |
| `t4_labram_ms_A_r0_f1_s0_pre` | done | 14 | 23 | 2.05 |
| `t4_labram_A_r0_f1_s1_pre` | done | 6 | 15 | 0.67 |
| `t4_labram_ms_A_r0_f1_s1_pre` | done | 9 | 18 | 1.67 |
| `t4_labram_A_r0_f1_s2_pre` | done | 19 | 28 | 1.36 |
| `t4_labram_ms_A_r0_f1_s2_pre` | done | 24 | 33 | 3.07 |
| `t4_labram_A_r0_f1_s3_pre` | done | 17 | 26 | 1.27 |
| `t4_labram_ms_A_r0_f1_s3_pre` | done | 12 | 21 | 1.97 |
| `t4_labram_A_r0_f1_s4_pre` | done | 15 | 24 | 1.17 |
| `t4_labram_ms_A_r0_f1_s4_pre` | done | 9 | 18 | 1.59 |
| `t4_labram_A_r0_f2_s0_pre` | done | 12 | 21 | 0.99 |
| `t4_labram_ms_A_r0_f2_s0_pre` | done | 6 | 15 | 1.30 |
| `t4_labram_A_r0_f2_s1_pre` | done | 6 | 15 | 0.69 |
| `t4_labram_ms_A_r0_f2_s1_pre` | done | 6 | 15 | 1.31 |
| `t4_labram_A_r0_f2_s2_pre` | done | 6 | 15 | 0.69 |
| `t4_labram_ms_A_r0_f2_s2_pre` | done | 9 | 18 | 1.57 |
| `t4_labram_A_r0_f2_s3_pre` | done | 14 | 23 | 1.14 |
| `t4_labram_ms_A_r0_f2_s3_pre` | done | 10 | 19 | 1.70 |
| `t4_labram_A_r0_f2_s4_pre` | done | 8 | 17 | 0.77 |
| `t4_labram_ms_A_r0_f2_s4_pre` | done | 11 | 20 | 1.74 |
| `t4_labram_A_r0_f3_s0_pre` | done | 13 | 22 | 1.07 |
| `t4_labram_ms_A_r0_f3_s0_pre` | done | 18 | 27 | 2.32 |
| `t4_labram_A_r0_f3_s1_pre` | done | 19 | 28 | 1.38 |
| `t4_labram_ms_A_r0_f3_s1_pre` | done | 12 | 21 | 1.84 |
| `t4_labram_A_r0_f3_s2_pre` | done | 26 | 35 | 1.71 |
| `t4_labram_ms_A_r0_f3_s2_pre` | done | 23 | 32 | 2.75 |
| `t4_labram_A_r0_f3_s3_pre` | done | 18 | 27 | 1.29 |
| `t4_labram_ms_A_r0_f3_s3_pre` | done | 23 | 32 | 2.78 |
| `t4_labram_A_r0_f3_s4_pre` | done | 23 | 32 | 1.58 |
| `t4_labram_ms_A_r0_f3_s4_pre` | done | 16 | 25 | 2.18 |
| `t4_labram_A_r0_f4_s0_pre` | done | 21 | 30 | 1.47 |
| `t4_labram_ms_A_r0_f4_s0_pre` | done | 23 | 32 | 2.81 |
| `t4_labram_A_r0_f4_s1_pre` | done | 2 | 14 | 0.64 |
| `t4_labram_ms_A_r0_f4_s1_pre` | done | 8 | 17 | 1.51 |
| `t4_labram_A_r0_f4_s2_pre` | done | 13 | 22 | 1.10 |
| `t4_labram_ms_A_r0_f4_s2_pre` | done | 19 | 28 | 2.47 |
| `t4_labram_A_r0_f4_s3_pre` | done | 5 | 14 | 0.64 |
| `t4_labram_ms_A_r0_f4_s3_pre` | done | 4 | 14 | 1.23 |
| `t4_labram_A_r0_f4_s4_pre` | done | 11 | 20 | 0.93 |
| `t4_labram_ms_A_r0_f4_s4_pre` | done | 15 | 24 | 2.11 |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate numbers only, no patient IDs, no password |
| Tests | not run (PC1 writes no code; no code changed) |
| Commit `ff792f4`, `code.dirty` false | 50 / 50 |
| `status: done`, `resumed: false`, `machine: PC1`, `progress st.done` true | 50 / 50 |
| `cfg.pool` = `attention` | 50 / 50 |
| 10 channels (`t4.channels`), `windows10`, `scored_by_job: false` | 50 / 50 |
| Matching job (`t4.matching_job`) | `conf_labram_A_r0_f<f>_s<k>_pre` / `s2conf_labram_ms_A_r0_f<f>_s<k>_pre`, as PC4/23 defines |
| `labram_ms` maps `sha256_10` = `d8801265960c...` | 25 / 25 (`labram` has no maps) |
| Stage 1 start SHA-256 = trainer's | 50 / 50 |
| T4 patients per job | 316 in all 50 |
| Package `--verify` | OK, 5166 files; MANIFEST `b0148b498b50...` |
| Completeness merge on all of `NS_RESULTS` | 50 / 50 finished; 336 problems, none about a t4 job: 297 `unexpected` (older folders not on the t4 list) and 39 `pool` (the old mean-pool screening jobs). Hence the staged merge |
| Staged copy = originals | SHA-256 over every results.json + both csv of the 50 folders: equal (`9225e11edbb0...`) |
| Completeness merge on the staged copy (`--final`, no `--scores`) | **50 / 50, 0 problems** |
| No `progress.pt*` in the archive | 0 entries (50 folders, 200 files) |
| `7z t` with the password | "Everything is Ok" |
| `7z l -p-` (no password) | refused, exit 2 |
| Drive copy hash = local | yes |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Sent** to `NeuroState_Transfer/predictions/t4/` (the folder did not exist; PC1 created it) on 10 Dec, 02:40. One part. **Team** password (rule 5a); the password was given in the chat. Packing: `7z a -t7z -mhe=on -mx=1 -p<password> -xr!progress.pt*`.

| Archive | Contents | Bytes | SHA-256 |
|---|---|---|---|
| `pred_PC1_t4_2026-12-10.7z` | 50 t4 folders (`results.json`, `oof_predictions.csv` (T4 rows), `val_predictions.csv`, `log.txt`) | 600,929 | `d736709c510ea4e9cbda447afeaec94ce7362c9c744e08479743202bfe1cbb0b` |

**Not checked:** nobody has yet confirmed in the Drive web page that the cloud copy finished (0.6 MB).

## Problems and deviations
- The completeness merge over the whole `NS_RESULTS` folder lists PC1's older folders as problems (see *Checks run*). As for Study 2 (PC1/23), it was run again on a staged copy of the 50 t4 folders only: 0 problems. Nothing was changed in `NS_RESULTS`.
- The job log prints the T4 patient count with its label split (code's own line, as in every job). Only the total, 316, is reported here.

## Questions for the director
none

## Next
- No PC1 prompt is left without a checkpoint.
- PC2/11 (`shallow`, `hybrid` t4 copies) and PC4/24 (Level 0 t4 + gather without scores); T4 is opened once by PC4/25.
- PC1 is free for the next release.
