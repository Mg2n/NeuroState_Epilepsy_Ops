# Checkpoint: PC4 / 05_l0_rerun_same_commit.md

Status: DONE
Date and time: 2026-12-05 23:10, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: **jobs at `47f7f23`**; merge code `643fb6b` (branch `claude/zealous-hawking-8ht0u0`)
Ops repo commit at start: `d730564`

## What was done
- **Dependencies:** PC4/04 is DONE. `shared/DECISIONS.md` 5 Dec (3): rerun the spectral jobs at `47f7f23` as `_rerun1`; the merge uses the latest run of each job.
- **Step 1, reruns:**
  - The 10 spectral Level 0 run A r0 jobs (`spectral_lr`, `spectral_gbm`, folds 0-4) were rerun as `<job id>_rerun1`.
  - They ran with the checkout at exactly `47f7f23`, the commit of the microstates jobs. The 2 newer branch commits (`faf2ac7`, `eccd779`, PC1) do not touch Level 0, but running at the same commit string is what clears the unit check.
  - The spectral feature code is unchanged between `cc707d8` and `47f7f23`. The features were still computed again into a fresh cache (`NS_WORKSPACE\tools\tmp\pc4_05_features`), not taken from the PC4/03 cache.
  - The original jobs were left untouched (rule 15).
  - **No scores were read** (rule 14a).
- **Step 2, merge:**
  - `merge.py` already used the latest `_rerun<k>`, and its commit check sees only the run used. So the 5 commit problems were gone.
  - It still reported each original next to its `_rerun1` as a **"duplicate" problem** (10 problems).
  - That no longer fits the 5 Dec decision, so `merge.py` was changed (`643fb6b`, PC4's own file):
    - An original or earlier `_rerun<k>` next to a later `_rerun<k>` is listed under **"Superseded by a later rerun"** in `merge_report.md` / `.json`. It is not merged and is not a problem.
    - The same job ID twice, for example in two results folders, is still a "duplicate" problem.
    - Rule 11's unit commit check is unchanged.
- **Step 3:** code pushed (`643fb6b`); merge result below.
- **Step 4:** the archive parts were not deleted. The PC4 user chose on 5 Dec (PC4/04) to keep them. They are asked again at the end of this prompt, and STATUS records the answer.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Level 0 spectral reruns, run A r0 | `NS_RESULTS\l0_spectral_{lr,gbm}_A_r0_f{0-4}_rerun1\` | 10 jobs | - |
| Run log (no scores) | `NS_RESULTS\pc4_05_l0_spectral_rerun1.log` | 1 | - |
| Merge report (completeness only) | `NS_WORKSPACE\tools\tmp\pc4_05_merge2\merge_report.md` | 1 | - |

## Numbers that matter
**Reruns:**
- **10 / 10 finished**, all at commit `47f7f23`, machine PC4.
- Total 0.69 min. Most of that is the first job: 34.3 s, including spectral features for all 370 patients. The other 9 jobs took 0.2-0.5 s each, from the fresh cache.

**Completeness merge** (`merge.py` at `643fb6b`, no `--scores`) on all 20 Level 0 run A r0 jobs:
- **20 / 20 finished, 0 problems.**
- Units `l0_r0_f0`-`f4` each hold a single commit, `47f7f23`.
- The 10 originals at `cc707d8` are listed as superseded and not used.
- With the old `merge.py`, the same merge gave 0 commit problems but 10 "duplicate" problems.

**Free space on D:** 86.8 GB. The archive parts, 11 files of 22.7 GB (21.1 GiB), are still there.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (only PC4 text files staged; pattern: no hits) |
| Privacy pattern on the NeuroState_V2 diff of `643fb6b` | 0 hits |
| Commit in every rerun's `results.json` | `47f7f23` (10 / 10) |
| New / changed tests (`test_merge.py`) | the old test "rerun next to original is a duplicate" is replaced by 4 tests: a rerun supersedes an original at another commit (0 problems, report and JSON list it); the latest of several reruns is used; with no rerun, an old commit is still flagged; the same rerun ID twice is still a duplicate |
| `test_merge.py` + `test_runner.py` + `test_level0.py` | 126 passed |
| Whole suite (`--basetemp` in the workspace; `NS_RESULTS` / `NS_CKPT` / `NS_DATA` / `NS_STUDY_TEMPLATE` unset) | 336 passed, 4 failed, 7 skipped |
| The 4 failures | the known cbramod cuDNN "unable to find an engine" error on this PC (STATUS since PC4/02); not PC4's code |

## Code pushed to NeuroState_V2
- `643fb6b`: `merge.py` uses the latest run of each job without a problem. Earlier runs are listed as superseded, and the same job ID twice stays a duplicate. Tests included.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- Nothing received, nothing sent.

## Problems and deviations
- **The "duplicate" rule in `merge.py` changed.** The prompt allows a `merge.py` change only if the merge can't handle `_rerun1`. It already used the rerun, but it counted the original as a problem, so "0 problems" could not be reached. Any other PC that merges after a planned rerun now gets a "superseded" list instead of "duplicate" problems.
- The jobs ran at `47f7f23`, 2 commits behind the branch tip at the time. The merge code is at the newer `643fb6b`, which does not affect the job outputs.

## Questions for the director
- None new. The open question on `INTERFACES.md` from PC4/04 was answered by its 5 Dec update.

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for:
  - the release of the screening merge (rule 14a);
  - further phase 2 prompts.
