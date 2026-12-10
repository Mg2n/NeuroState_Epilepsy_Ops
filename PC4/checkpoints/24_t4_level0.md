# Checkpoint: PC4 / 24_t4_level0.md

Status: DONE
Date and time: 2026-12-10 15:01, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: **`ff792f4`** (`ff792f486330d10b02a693babd2c3936de7af3fb`, branch `claude/zealous-hawking-8ht0u0`, clean tree): the PC4/23 commit, for the jobs and the gather.

Ops repo commit at start: `619f397`

**No T4 number and no validation number.** The jobs write T4 and validation predictions but score nothing. The gather reads only results.json, the validation rows and the `pid` / `test` columns of the T4 rows. `--scores` was not run.

## What was done
- **Dependencies:** PC4/23, PC1/25 and PC2/11 are DONE. `shared/DECISIONS.md` has the answer to PC4/23: T4 = 316 (Nigeria 219 + Guinea-Bissau 97), 1 of 317 not scorable; commit `ff792f4`.
- **Step 1, the 25 Level 0 jobs (machine PC4):**
  - job list: `python -m experiments.epilepsy.jobs --t4-list t4_jobs_PC4.csv --machine PC4`;
  - run: `python -m experiments.epilepsy.level0.run_l0 --job <25 IDs> --machine PC4`, into the new folder `NS_WORKSPACE\epilepsy\t4\pc4\`;
  - 10-channel spectral features cache: `NS_RESULTS\features\spectral10_<fingerprint>\` (local only);
  - wall time 14:59:43 - 15:00:36 (53 s); the first job computed the features of the 475 patients (18 s).
- **Step 2, archives:** both were downloaded by the PC4 user into `NS_WORKSPACE\tools\tmp`. Size and SHA-256 equal PC1/25 and PC2/11; `7z t` with the team password: "Everything is Ok", 200 files each (the password was given in the chat). They were unpacked into `NS_WORKSPACE\epilepsy\t4\pc1\` and `t4\pc2\` (the PC2 archive has one top folder, `pred_PC2_t4_2026-12-10\`).
- **Step 3, gather without scores:** `t4_analysis --results t4\pc1 t4\pc2\pred_PC2_t4_2026-12-10 t4\pc4 --data NS_DATA --jobs t4_jobs_all.csv --commit ff792f486330d10b02a693babd2c3936de7af3fb --out t4\gather_2026-12-10`.
  - **Result: 125 / 125 jobs, 0 refusals.** One commit (`ff792f4`), no dirty checkout, one split lock (`576f979556c2…`), 100 units with none split over machines (the Study 2 pair labram + labram_ms together on PC1).
  - Matching job right for all 125; `hybrid` and `labram_ms` maps = the pinned 10-channel template (`d8801265960c…`).
  - Only T4 rows in `oof_predictions.csv` and only validation rows in `val_predictions.csv`; the same 316 T4 patients in every job (Nigeria 219, Guinea-Bissau 97); the same validation patients within each fold.
  - Every job records 1 T4 patient without windows (317 in the package).
- **Cross-check:** `merge.merge` over the same three folders with the 125-job list and `--final` (completeness, no scores): 125 entries, 0 problems.
- `gather_report.md / .json` copied to `PC4/units/t4_gather_2026-12-10/`. They hold counts, machines, commit and hashes only; no patient ID and no number from T4.

## Level 0 job table (no scores)
All at `ff792f4`, `dirty` false, machine PC4; 95 features from the 10 channels; matching job `conf_spectral_gbm_A_r0_f<f>_s<k>`; model seed = 100r + f + 1000k (= the matching job's); no `fold_metrics.csv`.

| fold | seeds | status | fit | val | T4 | minutes per job |
|---|---|---|---|---|---|---|
| 0 | 0-4 | done x 5 | 135 | 24 | 316 | 0.691 (features), then 0.006-0.008 |
| 1 | 0-4 | done x 5 | 135 | 24 | 316 | 0.006-0.056 |
| 2 | 0-4 | done x 5 | 135 | 24 | 316 | 0.006 |
| 3 | 0-4 | done x 5 | 135 | 24 | 316 | 0.006 |
| 4 | 0-4 | done x 5 | 136 | 24 | 316 | 0.006-0.009 |

## Files and outputs

| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| PC1 archive | `NS_WORKSPACE\tools\tmp\pred_PC1_t4_2026-12-10.7z` | 600,929 bytes | `d736709c510e` (= PC1/25) |
| PC2 archive | `NS_WORKSPACE\tools\tmp\pred_PC2_t4_2026-12-10.7z` | 577,537 bytes | `8a9e232c8bb6` (= PC2/11) |
| Level 0 t4 jobs | `NS_WORKSPACE\epilepsy\t4\pc4\` | 25 folders | - |
| Job lists | `NS_WORKSPACE\epilepsy\t4\t4_jobs_PC4.csv`, `t4_jobs_all.csv` | 25 / 125 jobs | - |
| Gather | `NS_WORKSPACE\epilepsy\t4\gather_2026-12-10\` and `PC4/units/t4_gather_2026-12-10/` | 2 files | json `0cdc8e8d7373`, md `51a5856e0161` |
| Run log | `NS_RESULTS\pc4_24_t4_l0.log` | 1 | - |

## Checks

| Check | Result |
|---|---|
| Code at `ff792f4`, clean tree | yes |
| Archive SHA-256 and size = PC1/25, PC2/11 | equal, both |
| `7z t` | Everything is Ok (200 files each) |
| Level 0 jobs done | 25 / 25 |
| Gather without scores | 125 / 125, 0 refusals |
| Completeness merge `--final` | 125 entries, 0 problems |
| No T4 or validation number computed or printed | yes |
| Privacy check (`shared/RULES.md`) on this commit | passed: counts, hashes and job IDs only |

## Problems
- None.

## Next
- PC4/25 (open T4 once, `--scores`) waits for the T1-T3 paper drafts and a "Team go for T4" entry in `shared/DECISIONS.md`. The folders above are its input; it reruns this gather first.
