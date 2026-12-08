# Checkpoint: PC4 / 18_study2_choice.md

Status: DONE
Date and time: 2026-12-08 23:40, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **code, merge and choice at `4963f98`** (`4963f986d0e9f1fd341c6c6d91a0ecc168a9e29d`, branch `claude/zealous-hawking-8ht0u0`, pushed), on top of `2aec105`.
- The 60 Study 2 screening jobs are at `62a949d` (PC2/08). No job was run here.

Ops repo commit at start: `4ba51d5`

**Only validation numbers were computed.** No T1, T2, T3 or T4 number was computed, read or written: the choice reads `val_predictions.csv` only, and only the `test` column of `oof_predictions.csv` (for the T4 check).

## What was done
- **Dependencies:**
  - PC2/08 is DONE.
  - PC4/16 is DONE.
- **Step 1: code** (answers PC2/08's question 1):
  - **`merge.py`, Study 2 mode** (`merge(..., study=2)`, CLI `--study 2`):
    - It merges only `s2scr_` / `s2conf_` jobs, with the same checks as Study 1: `missing`, `duplicate`, `unexpected`, `lock`, unit `machine` and `commit`, `pool` (attention), `label`, `t4_early`.
    - Every job must be at `STUDY2_COMMIT` (`62a949d`); any other is a `commit` problem.
    - New check `study`: any Study 1 or exploratory job folder (`scr_`, `l0_`, `conf_`, `t4_`, `s1_`, so also `conf_eegnet` / `conf_hybrid`); a results folder in, or containing, `results_explore_eegnet`; a `jobs.csv` row that is not a Study 2 job.
    - Completeness only: `--scores` and `--final` are refused in Study 2 mode. Confirmation scores need their own prompt.
    - The report is titled "Merge report (Study 2 mode)" and `merge_report.json` gets `"study": 2`. Study 1 reports are unchanged.
  - **Study 1 mode unchanged (byte-identity check).** On the planted Study 1 world (265 jobs, plus Study 2 folders mixed in for merge and choice), the tools were run from the `2aec105` tree (`git archive`) and from the new code:
    - `final_analysis --scores`: 8 files;
    - `merge.run --scores` with the choice: 5 files;
    - completeness merge: 2 files;
    - `choice.run`: 4 files.

    **All 19 output files are byte-identical.**
  - **`choice.py`, Study 2 choice** (`study2_table`, `study2_choice`, `run_study2`, CLI `--study 2 [--date]`), following the preregistered rule (`STUDY2_PREREGISTRATION.md`, *Rounds*, step 2):
    - **Rule:** the run and arm with the highest mean validation AUC of `labram_ms` over the screening folds, with seeds averaged per fold first. The baseline `labram` uses the same run and arm.
    - **Ties:** means within 1e-9 go to the smaller run letter, then `scratch`. The tied settings are listed under `ties`.
    - The merge is `val_only` and `study=2`. `jobs.csv` must hold `s2scr_` jobs only; any problem stops the run (`ChoiceRefused`, exit 1).
    - **Outputs:** `choice_s2scr_<date>.json` (rule, choice, ties, the 12 mean validation AUCs, commits); `val_table_s2scr.csv` (validation rows per job, aggregate); the merge report.
    - Study 1 mode is unchanged.
- **Tests**, new `tests/test_study2.py` with **20 tests** on planted Study 2 folders. Each job's validation AUC is set by hand (q of 10 negatives below every positive, so AUC = q / 10):
  - **Study 2 mode:**
    - merges 60 / 60 with 0 problems; Study 1 mode still skips them all;
    - report title and keys;
    - **12 checks, one test each:** Study 1 job; exploratory `conf_eegnet` job; folder containing `results_explore_eegnet`; `jobs.csv` with a Study 1 row; missing; duplicate; machine; commit (whole unit); pool; lock; label; T4 row;
    - a results folder inside `results_explore_eegnet` is refused;
    - `--scores`, `--final` and a study other than 1 or 2 are refused.
  - **Choice:**
    - all 12 means match the hand values;
    - a planted tie (B scratch = C scratch = 0.84) goes to B and is reported;
    - the baseline is taken at the same setting, not at its own best;
    - the tie rule by hand: same run goes to `scratch`; the run letter is compared before the arm; no tie gives an empty list;
    - **no test number:** `oof_predictions.csv` is read only as its `test` column (spy on `read_csv`), a planted T1 value appears in no output, and no output contains "T1"-"T4";
    - refused on a missing job and on `s2conf` rows in `jobs.csv`;
    - CLI, including the refused flags.
- **Whole suite at `4963f98`** (`--basetemp` on C:): **493 passed, 4 failed (known cbramod cuDNN), 8 skipped.** At PC4/16 it was 473, so this adds exactly the 20 new tests. Committed and pushed.
- **Step 2: real data:**
  - **Download:** the PC4 user downloaded `pred_PC2_s2scr_2026-12-08.7z` by browser into `NS_WORKSPACE\tools\tmp\`.
  - **Check:** 703,681 bytes, SHA-256 `1628c1f0bb0976600fae81bcff4caf6776289eb69fed77e22ecb244362d8cdd6`, equal to PC2/08. `7z t` with the team password gave "Everything is Ok": 61 folders, 300 files, no `progress.pt`. The password was given in the chat (rule 5a).
  - **Unpacked** into the new folder `NS_WORKSPACE\epilepsy\study2_screening\` as `pred_PC2_s2scr_2026-12-08\`, 60 job folders.
  - **Jobs list:** `jobs.make_job_list("s2scr", S2_MODELS, A-C, repeat 0, folds 0-4, seed 0, both arms)`, 60 rows.
  - **Completeness merge, Study 2 mode, no scores: 60 / 60, 0 problems.**
- **Step 3:** ran the choice (validation only), then copied `choice_s2scr_2026-12-08.json` to `PC4/units/`.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| PC2 archive (downloaded) | `NS_WORKSPACE\tools\tmp\pred_PC2_s2scr_2026-12-08.7z` | 703,681 bytes | `1628c1f0bb09` |
| Study 2 screening job folders (unpacked) | `NS_WORKSPACE\epilepsy\study2_screening\pred_PC2_s2scr_2026-12-08\` | 60 folders, 300 files | - |
| Study 2 screening jobs list | `NS_WORKSPACE\tools\tmp\pc4_18\s2scr_jobs.csv` | 60 rows | `34f99e541922` |
| Completeness merge (Study 2 mode) | `NS_WORKSPACE\tools\tmp\pc4_18\merge_s2\merge_report.md` / `.json` | 2 | - |
| Choice output | `NS_WORKSPACE\tools\tmp\pc4_18\choice_s2\` (choice JSON, `val_table_s2scr.csv`, merge report) | 4 | JSON `e59cfab11c09` |
| **Study 2 choice (aggregate, in git)** | `PC4/units/choice_s2scr_2026-12-08.json` | 12 table rows | `e59cfab11c09` |

## Numbers that matter
**Completeness (Study 2 mode, no scores):** 60 / 60, 0 problems.
- Metadata from `results.json`: all 60 jobs are machine PC2, commit `62a949d`, pool `attention`, split lock `576f979556c2`, status done.

**Study 2 screening choice (validation AUC only; mean over the 5 folds of repeat 0, seed 0):**

| Model | Run | Arm | Mean validation AUC |
|---|---|---|---|
| `labram_ms` | A | scratch | 0.6875 |
| **`labram_ms`** | **A** | **pre** | **0.7028 (chosen)** |
| `labram_ms` | B | scratch | 0.6736 |
| `labram_ms` | B | pre | 0.6583 |
| `labram_ms` | C | scratch | 0.6014 |
| `labram_ms` | C | pre | 0.6236 |
| `labram` | A | scratch | 0.7056 |
| `labram` | A | pre | 0.7125 (baseline at the chosen setting) |
| `labram` | B | scratch | 0.6778 |
| `labram` | B | pre | 0.6514 |
| `labram` | C | scratch | 0.6125 |
| `labram` | C | pre | 0.6375 |

- **Chosen: run A, `pre`**, for both `labram_ms` and `labram`, by the preregistered rule. **No tie:** the next best `labram_ms` setting is A scratch, 0.6875.
- These are screening validation numbers only, over 5 folds and 1 seed. They are not the Study 2 outcome, which is the T1 AUC difference in confirmation.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on the NeuroState_V2 commit | passed (3 code / test files; pattern: no hits) |
| Privacy check on this ops commit | passed (only `PC4/` files staged; pattern: no hits; the JSON holds aggregate numbers only) |
| Password not in any staged file (diff checked) | yes, both commits |
| New tests `test_study2.py` | 20 passed |
| Whole suite at `4963f98` (`--basetemp` on C:) | 493 passed, 4 failed (known cbramod cuDNN "unable to find an engine"), 8 skipped |
| Study 1 mode byte-identical to `2aec105` (planted world) | yes, 19 / 19 files |
| Archive size and SHA-256 = PC2/08 | yes |
| `7z t` (team password) | OK, 300 files, no `progress.pt` |
| Completeness merge, Study 2 mode | 60 / 60, 0 problems |
| Choice outputs hold no T1-T4 (text search of every output file) | yes, 0 hits |
| Pushed; branch in sync with origin | yes |

## Code pushed to NeuroState_V2
- `4963f98` (branch `claude/zealous-hawking-8ht0u0`):
  - **`merge.py`:**
    - new: `STUDY2_COMMIT`, `EXPLORE_FOLDER`, `STUDIES`, the `Merge.study` field, `_check_study2_inputs`;
    - changed: `merge` (new `study` argument; Study 2 branch; Study 2 commit check), `write_report` (Study 2 title and key only in Study 2 mode), `run` (new `study` argument; completeness only), `main` (`--study`), docstring.
  - **`choice.py`:**
    - new: `S2_ROUND`, `S2_MODEL`, `S2_BASELINE`, `TIE_TOL`, `study2_table`, `study2_choice`, `run_study2`;
    - changed: `main` (`--study`, `--date`), docstring.
  - **`tests/test_study2.py`** (new, 20 tests).

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Received** from `NeuroState_Transfer/predictions/` by browser: `pred_PC2_s2scr_2026-12-08.7z`, SHA-256 equal to PC2/08's.
- Sent: nothing.

## Problems and deviations
- **Folder layout:** the archive unpacks into a top folder, so the job folders are in `study2_screening\pred_PC2_s2scr_2026-12-08\`, not directly in `study2_screening\`. This is the `--results` path used.
- **The choice's tie tolerance is 1e-9**, because a mean of 5 AUCs can differ in the last float bit. There was no tie on the real data.
- **D: has 2.3 GB free.** This prompt added about 3 MB on D:. The pytest temp folders went to C:. Nothing was deleted.

## Questions for the director
- None. The choice is ready for the DECISIONS entry "Study 2 screening choice" before PC1/23 and PC2/10 start confirmation.

## Next
- PC4/17 still waits for PC2/09.
- Study 2 confirmation (PC1/23, PC2/10) needs the director's DECISIONS entry with this choice: run A, `pre`.
