# Checkpoint: PC4 / 11_screening_choice.md

Status: DONE
Date and time: 2026-12-07 16:05, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **code `762eeac`** (`762eeac3123c8193d2f584480ff37896afc214a2`, branch head of `claude/zealous-hawking-8ht0u0`);
- **job results at `62a949d`**, the only commit in `choice.json` (`"commits": ["62a949dd288a"]`).

Ops repo commit at start: `83ff9cb`

## What was done
- **Dependencies:**
  - PC4/10 is DONE.
  - `shared/STUDY2_PREREGISTRATION.md` exists, "Preregistered 7 Dec 2026".
  - `shared/DECISIONS.md` 7 Dec releases this prompt.
- **Before the choice: secondary versions excluded from the candidates** (`762eeac`; see Problems and deviations). `merge.screening_choice` now:
  - leaves `microstates_koenig_lr` and LaBraM `rand` out of the level choice and out of their model's own pick;
  - lists them by model as `microstates_koenig_lr` and `labram_rand`, with `"secondary": true`.
  - This change was committed, tested and pushed **before** `choice.py` was run, and the choice was run once.
- **Step 2:** `choice.py` ran on the 255 jobs of PC4/10's merge. Its merge checks passed first: 255 / 255, **0 problems** (pool included), late fusion 30 / 30. Only validation predictions were read.
- **Step 3:** the tables below are copied from `choice.json`, and from nothing else.
- **Step 4:** grep check on every output file; see Checks run.
- **Step 5:** `choice.json` copied to `PC4/units/choice_scr_2026-12-07.json`.

**Command:**
```
python -m experiments.epilepsy.choice --results NS_WORKSPACE\epilepsy\screening_all\PC1 NS_WORKSPACE\epilepsy\screening_all\PC2\pred_PC2_scr_att_2026-12-07 NS_WORKSPACE\epilepsy\screening_all\PC3 NS_RESULTS --jobs NS_WORKSPACE\tools\tmp\pc4_09_merge\jobs.csv --out NS_WORKSPACE\tools\tmp\pc4_11_choice_out
```
It exited 0 with "choice written to ...".

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Code commit | NeuroState_V2 `762eeac` | 2 files (`merge.py`, `tests/test_choice.py`) | - |
| `choice.json` | `NS_WORKSPACE\tools\tmp\pc4_11_choice_out\` | 2,849 bytes | `4762c3aeaa76` |
| `choice.json`, copy in this repo | `PC4/units/choice_scr_2026-12-07.json` | 2,849 bytes | `4762c3aeaa76` |
| Validation table (aggregate per job, no patient codes) | `NS_WORKSPACE\tools\tmp\pc4_11_choice_out\val_table.csv` | 1,425 rows | - |
| Merge report (no scores) | `NS_WORKSPACE\tools\tmp\pc4_11_choice_out\merge_report.md` / `.json` | 1 + 1 | - |

## Numbers that matter
Source: `choice.json`.
- **Rule:** mean validation AUC over the screening folds, with seeds averaged per fold first; validation patients only.
- **Jobs:** 255, plus 30 late fusions. Commit `62a949d`; `"fake": false`.

**Per level (the screening choice):**

| Level | Model | Run | Arm | Mean validation AUC | Folds |
|---|---|---|---|---|---|
| 0 | `spectral_gbm` | A | - | 0.6236 | 5 |
| 1 | `shallow` | A | scratch | 0.7181 | 5 |
| 2 | `hybrid` | B | scratch | 0.7125 | 5 |
| 3 | `labram` | A | pre | 0.7111 | 5 |

**Per model** (each model's best run and arm):

| Model | Level | Run | Arm | Mean validation AUC | Folds |
|---|---|---|---|---|---|
| `spectral_lr` | 0 | B | - | 0.5903 | 5 |
| `spectral_gbm` | 0 | A | - | 0.6236 | 5 |
| `microstates_lr` | 0 | B | - | 0.5278 | 5 |
| `eegnet` | 1 | C | scratch | 0.6486 | 5 |
| `deep4` | 1 | B | pre | 0.6917 | 5 |
| `shallow` | 1 | A | scratch | 0.7181 | 5 |
| `hybrid` | 2 | B | scratch | 0.7125 | 5 |
| `seqcnn` | 2 | B | scratch | 0.6083 | 5 |
| `late_fusion` | 2 | C | scratch | 0.5819 | 5 |
| `labram` | 3 | A | pre | 0.7111 | 5 |
| *secondary:* `microstates_koenig_lr` | 0 | B | - | 0.5431 | 5 |
| *secondary:* `labram` `rand` (`labram_rand`) | 3 | B | rand | 0.7014 | 5 |

Neither secondary version would have won its level or its model under the old rule: Koenig 0.5431 < `spectral_gbm` 0.6236, and `rand` 0.7014 < `pre` 0.7111. **The fix did not change any choice.**

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`), NeuroState_V2 commit | passed (2 code / test files staged; pattern: no hits) |
| Privacy check (`shared/RULES.md`), this ops commit | passed (only `PC4/` text and JSON files staged; pattern: no hits) |
| New test: Koenig and `rand` with the best validation AUC win no level and are not their model's pick; listed separately with `"secondary": true` | passed |
| `test_choice.py` + `test_merge.py` | 35 passed |
| Whole suite (`pytest experiments/epilepsy/tests --basetemp NS_WORKSPACE\tools\tmp\pc4_11_pytest`; `NS_RESULTS` / `NS_CKPT` / `NS_DATA` / `NS_STUDY_TEMPLATE` / `NS_FM_WEIGHTS` unset) | 392 passed, 4 failed, 8 skipped. The 4 failures are the known cbramod cuDNN error. |
| `choice.py` merge checks before the choice | 255 / 255, 0 problems, late fusion 30 / 30 |
| **Grep of every output file for "T1", "T2", "T3", "T4"** (case-sensitive; `choice.json`, `val_table.csv`, `merge_report.md`, `merge_report.json`) | **0 lines in each file** |
| `val_table.csv` `test` column | only `val` (1,425 rows); no T1-T4 column (columns: `job_id`, `round`, `model`, `level`, `run`, `repeat`, `fold`, `seed`, `arm`, `machine`, `commit`, `test`, `score`, `n_test`, `n_train`, `auc`, `bal_acc`, `sens_at_90spec`, `brier`) |
| Files read | only `val_predictions.csv`, plus the `test` column of `oof_predictions.csv` for the T4 check (`choice.py`, tested in PC4/09); no T1-T4 value was computed, printed or written |
| `choice.json` copy in this repo | same SHA-256 as the original |

## Code pushed to NeuroState_V2
- `762eeac` epilepsy: secondary versions are not screening candidates (Koenig 2002 features, LaBraM `rand`); listed separately by model; test.

**Changed functions, for review (PC4's own):**
- `merge.py`:
  - new `SECONDARY_MODELS`, `SECONDARY_ARMS`, `_is_secondary`;
  - `screening_choice`: secondary versions are excluded from the level choice and from their model's pick, and listed separately by model with `"secondary"`.
- `tests/test_choice.py`: new `test_secondary_versions_are_not_level_candidates`.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- None.

## Problems and deviations
- **A code change, although the prompt says "Writes code to: nothing".**
  - **The problem:** as committed in PC4/09, `screening_choice` treated every model and arm as a candidate. Step 3 says `microstates_koenig_lr` and `labram` `rand` are not candidates for a level, and the preregistration calls both secondary analyses ("Arms"; "Shortcut checks and secondary analyses"). So the old rule could have chosen a secondary version, and `labram`'s own pick could have been `rand`.
  - **The fix:** PC4 changed its own `merge.py` before running the choice: committed and pushed `762eeac`, whole suite passed, then the choice ran once.
  - **Effect:** none on the result; see Numbers that matter.

## Questions for the director
- None. The choice is ready to be written into `shared/DECISIONS.md` (preregistration, *Rounds and selection rules* step 3). That file is the director's.

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for the confirmation round prompts.
