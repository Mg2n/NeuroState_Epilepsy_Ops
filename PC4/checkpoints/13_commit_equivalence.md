# Checkpoint: PC4 / 13_commit_equivalence.md

Status: DONE
Date and time: 2026-12-08 17:25, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **code and merge at `27c9e5f`** (`27c9e5f71da5793bd76da1c817f1c16ce9765982`, branch `claude/zealous-hawking-8ht0u0`, pushed). The merged jobs themselves are at `e4ea966` (Level 0) and `62a949d` (deep); no job was run.

Ops repo commit at start: `564de18`

## What was done
- **Dependencies:**
  - PC4/12 is DONE.
  - `shared/DECISIONS.md` has the 7 Dec entry "PC4/12 question, option (a)".
- **Step 1: explicit list of equivalent commits** in `merge.py`, `EQUIVALENT_COMMITS`. It has one entry:
  - `e4ea966c9f4f...` (Level 0 confirmation) = `62a949dd288a...` (deep confirmation);
  - scope: Level 0 jobs only (`levels: (0,)`);
  - decided 2026-12-07;
  - reason: `level0/` changed only job ID, seed and unit handling in `run_l0.py`, and seed 0 reproduces screening.
  - Full hashes only. Any other pair, and a deep job at `e4ea966`, stays a `commit` problem.
  - Changed functions in `experiments/epilepsy/merge.py` (PC4's file):
    - New `EQUIVALENT_COMMITS`, `rule12_commit`, `_rule12_commits` and `_check_commits`.
    - `Entry`: new field `rule12`, the counted commits of a late fusion.
    - `Merge`: new field `equivalent`, which records where the list was used.
    - `_check_units`, `late_fusion` and `run_comparison` count commits through `_check_commits`. A late fusion is `complete` if its counted commits are one.
    - When the raw commits differ but count as one, a comparison records `commits_equivalent`.
    - `write_report`: `merge_report.json` has a new key, `equivalent_commits`. `merge_report.md` gets the section "Commits counted as one" when the list was used.
    - The long table keeps each job's raw commit.
    - The module docstring describes the exception.
- **Step 2: tests**, new file `tests/test_commit_equivalence.py`, 20 tests on fake predictions. They cover:
  - The list holds only the decided pair.
  - `rule12_commit`: Level 0 at `e4ea966` counts as `62a949d`. Levels 1, 2 and 3 at `e4ea966` stay `e4ea966`. Other commits, short hashes and `unknown` are unchanged.
  - **Level 1 at `62a949d` vs Level 0 at `e4ea966`:** the comparison is `complete`, with 0 problems.
  - Everything at one commit: no equivalence is recorded.
  - **Still `mixed_commits` with one `commit` problem:**
    - deep at `e4ea966` with Level 0 at `62a949d`;
    - deep at `e4ea966` with Level 0 at `e4ea966`;
    - Level 0 at another commit;
    - deep at another commit.
  - Unit check: Level 0 at `e4ea966` with deep at `62a949d` in one unit gives no problem. Deep at `e4ea966` with deep at `62a949d`, or Level 0 at another commit with Level 0 at `e4ea966`, is a problem.
  - Late fusion with `microstates_lr` at `e4ea966` and EEGNet at `62a949d`: complete. EEGNet at `e4ea966`, or `microstates_lr` at another commit: a `commit` problem.
  - Report: lists the equivalence, both in `.md` and `.json`.
- **Step 3:** whole suite with `--basetemp`, then commit and push (`27c9e5f`).
- **Step 4: completeness-only merge** (no `--scores`) at `27c9e5f`.
  - It covers PC4's 75 Level 0 confirmation jobs and PC1's 180 deep confirmation jobs (seeds 0-1).
  - PC1's archives are three, one per level: `pred_PC1_conf_L1/L2/L3_2026-12-07.7z`.
  - **Download:** the PC4 user downloaded them by browser into `NS_WORKSPACE\tools\tmp\`.
  - **Checks:** the SHA-256s and sizes equal PC1/21's; `7z t` passed with the team password (given in the chat).
  - **Unpacked** into three new folders, `NS_WORKSPACE\tools\tmp\pc4_13_merge\pc1_L1`, `pc1_L2` and `pc1_L3`.
  - **Jobs list:** `jobs.make_job_list`, conf round. It has `spectral_gbm` A, seeds 0-4 (75 jobs), and `shallow` A, `hybrid` B and `labram` A, seeds 0-1, both arms (180 jobs).
  - **Merge inputs:** the Level 0 folders from PC4/12 (`pc4_12_merge\conf_l0`) and the three PC1 folders.
  - **No scores read:** only the merge's completeness checks and `results.json` metadata (commit, machine, pool, lock, status).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| PC1 archives (downloaded) | `NS_WORKSPACE\tools\tmp\pred_PC1_conf_L{1,2,3}_2026-12-07.7z` | 3 files | `3f70057a83f2` / `ceacccb1a588` / `5c34587b843e` |
| PC1 job folders (unpacked) | `NS_WORKSPACE\tools\tmp\pc4_13_merge\pc1_L{1,2,3}\` | 3 x 60 folders, 3 x 300 files | - |
| Jobs list | `NS_WORKSPACE\tools\tmp\pc4_13_merge\jobs.csv` | 255 rows | `d23335d5cf91` |
| Completeness merge report (no scores) | `NS_WORKSPACE\tools\tmp\pc4_13_merge\out\merge_report.md` / `.json` | 1 + 1 | - |
| Helper scripts (jobs list; metadata counts) | `NS_WORKSPACE\tools\tmp\pc4_13\make_jobs.py`, `meta.py` | 2 | - |

## Numbers that matter
**Tests:**
- new: 20 passed;
- whole suite at `27c9e5f`: **426 passed, 4 failed (known cbramod cuDNN), 8 skipped**. At PC4/12 it was 406 passed, so this adds exactly the 20 new tests.

**Completeness merge:** source `merge_report.md` / `.json`, from `python -m experiments.epilepsy.merge --results <4 folders> --jobs jobs.csv --out ...`, no `--scores`.
- **Jobs finished: 255 / 255** (round `conf`): Level 0 75 / 75, PC1 deep 180 / 180.
- **Problems: 0.**
- Late fusion: 0 / 0 (none in confirmation).
- Superseded: none.
- Commits counted as one: none used. Without `--scores` no comparison runs, and the Level 0 units are PC4's own. The list first matters in the scored confirmation merge, after rule 14a allows it.

**Metadata** (`results.json` only):

| Model | Commit | Machine | Pool | Status | Jobs |
|---|---|---|---|---|---|
| `spectral_gbm` | `e4ea966` | PC4 | - | done | 75 |
| `shallow` | `62a949d` | PC1 | attention | done | 60 |
| `hybrid` | `62a949d` | PC1 | attention | done | 60 |
| `labram` | `62a949d` | PC1 | attention | done | 60 |

- Split lock: one value in all 255, `576f979556c2`, the same as screening.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on the NeuroState_V2 commit | passed (2 code / test files staged; pattern: no hits) |
| Privacy check on this ops commit | passed (only `PC4/` text files staged; pattern: no hits) |
| Password not in any staged file (diff checked) | yes, both commits |
| New tests `test_commit_equivalence.py` | 20 passed |
| Whole suite at `27c9e5f` (`--basetemp NS_WORKSPACE\tools\tmp\pc4_13_pytest_full`) | 426 passed, 4 failed (known cbramod cuDNN "unable to find an engine"; one rerun alone, same error), 8 skipped |
| Pushed; branch in sync with origin | yes |
| PC1 archives: size and SHA-256 = PC1/21 | 3 / 3 equal (705,505 / 702,769 / 695,873 bytes) |
| PC1 archives: `7z t` with the team password | OK, 3 / 3 |
| PC1 archives: 60 folders, 300 files, no `progress.pt` | yes, 3 / 3 |
| Completeness merge | 255 / 255, **0 problems** |

## Code pushed to NeuroState_V2
- `27c9e5f` (branch `claude/zealous-hawking-8ht0u0`): the equivalent commits for Level 0. Changed functions are listed under *What was done*, step 1; the tests under step 2.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Received** from `NeuroState_Transfer/predictions/`: `pred_PC1_conf_L1_2026-12-07.7z`, `pred_PC1_conf_L2_2026-12-07.7z` and `pred_PC1_conf_L3_2026-12-07.7z`, 1 part each, by browser. The SHA-256s equal PC1/21's.
- Sent: nothing.
- PC4/12's archive part (`pred_PC4_conf_L0_2026-12-07.7z.001`) was left for the PC4 user to upload by browser. The upload has not been confirmed in the chat yet.

## Problems and deviations
- **PC1 sent three archives (one per level), not one `pred_PC1_conf_*`.** All three were used.
- **The merge covers PC1 only.** PC3/07 (seeds 2-4, 270 deep jobs) is still running, so the jobs list holds the 255 jobs present, not the full 525-job confirmation.
- **D: is down to 12.7 GB free** (18.0 GB at PC4/12). Most of the drop is this prompt's pytest temp folders (`pc4_13_pytest`, `pc4_13_pytest_full`, `pc4_13_pytest_cb`).
  - The PC4 user chose to keep the pytest temp folders (7 Dec). They are throw-away (fake packages).
  - C: has 113.9 GB free.
  - The full confirmation merge with PC3's archives will need little space (a few MB). Later whole-suite runs add about 5 GB each.

## Questions for the director
- None.

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for PC3/07's archives (seeds 2-4) and for the next prompt (the full confirmation merge, then the scored merge once rule 14a allows).
