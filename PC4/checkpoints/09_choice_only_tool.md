# Checkpoint: PC4 / 09_choice_only_tool.md

Status: DONE
Date and time: 2026-12-07 14:30, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: **`f895f70`** (`f895f703410eb23c9a9caf2ecda79cca95bf846b`, branch `claude/zealous-hawking-8ht0u0`; started from `62a949d`)
Ops repo commit at start: `ee33278`

## What was done
- **Dependencies:** PC4/08, PC1/19, PC2/07 and PC3/06 are all DONE.
- **Choice-only mode (steps 2-3):** a new module, `choice.py`.
  - It merges with `merge.merge(..., val_only=True)`. Each job's predictions are read **only from `val_predictions.csv`**.
  - `oof_predictions.csv`, which holds T1-T3, is opened only for its `test` column, for the T4 check. No T1-T4 value is loaded.
  - All merge checks run first: completeness, duplicates, lock, machine and commit per unit, T4, labels, pool (PC4/08), and a new `val` check (a job without `val_predictions.csv`).
  - Late fusion is built from the validation predictions only (Study 1's rule: per EEGNet arm, 0.5 x the EEGNet seed ensemble + 0.5 x `microstates_lr`). Its checks run too, and nothing patient-level is written.
  - **Any problem stops the run.** Only the merge report is written then, and no choice.
  - Otherwise it builds the validation metric table and calls `merge.screening_choice` by level and by model.
  - It writes only `choice.json` (chosen model, run and arm, with `val_auc` and `n_folds`) and `val_table.csv` (validation rows, aggregate per job), plus the merge report.
  - It refuses `--scores`, `--final` and `--test`.
- **Tests (step 4):** on the fake two-machine results of `test_merge.py`.
- **Step 5:** whole suite, then commit and push `f895f70`.
- **Step 6, the screening results:**
  - The PC4 user downloaded the 3 attention archives by browser from `NeuroState_Transfer/predictions/` into `NS_WORKSPACE\epilepsy\transfer_in\screening\`.
  - Their sizes and SHA-256s were checked against the senders' checkpoints.
  - They were unpacked into `NS_WORKSPACE\epilepsy\screening_all\{PC1,PC2,PC3}\`.
    - PC1 and PC3: by Claude, with the password the PC4 user gave in the chat (rule 5a).
    - PC2: with a different password, which the PC4 user typed at the 7-Zip prompt.
  - Then the **completeness merge only** ran: no `--scores`, no choice.
- **The choice was not run.** It waits for the Study 2 date (`shared/DECISIONS.md`). No score of any kind was read.

**The choice-only command line** (for when the choice is released):
```
python -m experiments.epilepsy.choice --results <PC1 folder> <PC2 folder> <PC3 folder> <PC4 Level 0 folder> --jobs jobs.csv --out <dir>
```
- **Exit codes:** 0 and "choice written to ..." when a choice is made; 1 and "CHOICE REFUSED: n problem(s)" otherwise.
- **As run now:** it would refuse, because of the 30 late-fusion commit problems below.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Code commit | NeuroState_V2 `f895f70` | 3 files (`choice.py` new, `merge.py`, `tests/test_choice.py` new) | - |
| Screening archives (received) | `NS_WORKSPACE\epilepsy\transfer_in\screening\` | 3 files, 2,285,795 bytes | `9708ce98d039`, `d646f7823d7e`, `d6c5886c3b85` |
| Unpacked screening jobs | `NS_WORKSPACE\epilepsy\screening_all\PC1\`, `PC2\pred_PC2_scr_att_2026-12-07\`, `PC3\` | 195 job folders, 975 files | - |
| Jobs list (195 `scr` + 60 `l0`) | `NS_WORKSPACE\tools\tmp\pc4_09_merge\jobs.csv` | 255 rows | - |
| Completeness merge report (no scores) | `NS_WORKSPACE\tools\tmp\pc4_09_merge\out\merge_report.md` / `.json` | 1 + 1 | - |

## Numbers that matter
**Downloads** (sizes from the files; SHA-256 by `Get-FileHash`):

| Archive | Bytes | SHA-256 vs sender | Unpacked |
|---|---|---|---|
| `pred_PC1_scr_att_f23_2026-12-07.7z` | 916,961 | equal to PC1/19 | "Everything is Ok": 78 folders, 390 files, 2,695,169 bytes, all `_rerun1` |
| `pred_PC2_scr_att_2026-12-07.7z` | 907,969 | equal to PC2/07 | "Everything is Ok": 78 job folders (inside one top folder), 390 files, 2,670,959 bytes, all `_rerun1` |
| `pred_PC3_scr_att_2026-12-07.7z.001` | 460,865 | equal to PC3/06 | "Everything is Ok": 39 folders, 195 files, 1,351,009 bytes, all `_rerun1` |

**Completeness merge.** Source: `merge_report.md` / `.json`, from `python -m experiments.epilepsy.merge --results screening_all\PC1 screening_all\PC2\pred_PC2_scr_att_2026-12-07 screening_all\PC3 NS_RESULTS --jobs jobs.csv --out ...`, without `--scores`, at `f895f70`:
- **Jobs finished: 255 / 255.**
  - Round `scr`: 195 / 195, all `_rerun1`.
  - Round `l0`: 60 / 60.
- **0 pool problems.** 0 missing, duplicate, unexpected, lock, machine, unit-commit, T4 or label problems.
- 10 superseded: PC4's own Level 0 run A spectral originals, as at PC4/05-06.
- **30 problems, all `commit`, all in late fusion:** `scr_late_fusion_{A,B,C}_r0_f{0-4}_{scratch,pre}`, with the detail "late fusion parts use different commits: `47f7f23bcbfb`, `62a949dd288a`".
  - The EEGNet parts are the attention rerun at `62a949d`.
  - The `microstates_lr` part is Level 0 at `47f7f23` (PC4/05-06), not rerun because Level 0 has no pooling (DECISIONS 6 Dec).
  - Hence "Late fusion folds complete: 0 / 30".
- **Level 0 code is identical in `47f7f23` and `62a949d`** (`git diff --stat`): no change in `experiments/epilepsy/level0/`, `experiments/microstates.py` or `experiments/epilepsy/study_template.py`.
  - The files changed between the two commits are `jobs.py`, `merge.py`, `models/`, `package.py`, `preprocess.py`, `run_job.py`, `seizure_cut.py`, `stage1.py`, `train.py` and tests.
  - In `jobs.py`, the changes add Study 2 IDs and `labram_ms` entries and don't touch splits or assembly.

**Tests:**
- `test_choice.py`: 11 passed.
- Whole suite: **391 passed, 4 failed, 8 skipped** in 7.6 min. PC4/08 had 380 passed.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`), NeuroState_V2 commit | passed (3 code / test files staged; pattern: no hits) |
| Privacy check (`shared/RULES.md`), this ops commit | passed (only `PC4/` text files staged; pattern: no hits) |
| Whole suite (`pytest experiments/epilepsy/tests --basetemp NS_WORKSPACE\tools\tmp\pc4_09_pytest`; `NS_RESULTS` / `NS_CKPT` / `NS_DATA` / `NS_STUDY_TEMPLATE` / `NS_FM_WEIGHTS` unset) | 391 passed, 4 failed, 8 skipped. The 4 failures are the known cbramod cuDNN "unable to find an engine" error (4 lines in the log). |
| Choice equals `merge.screening_choice` on the full long table (by level and by model) | passed |
| Late fusion chosen on validation: 4 fused versions in `val_table.csv` (level 2, `val` only), `late_fusion` in `by_model`, no patient-level file | passed |
| Outputs hold no T1-T4 row, column or text (every output file searched for "T1" to "T4") | passed |
| T1 predictions of 2 jobs set to the label (a perfect T1 AUC) plus a planted value: choice unchanged; the value is in no output; every read of `oof_predictions.csv` used `usecols=["test"]` (spy on `pandas.read_csv`) | passed |
| Problems stop the run (missing job, `mean` pool, no `val_predictions.csv`, T4 rows in `oof`, mixed commits): `ChoiceRefused`, no `choice.json` or `val_table.csv`, the problem named in `merge_report.json` | passed (5 / 5) |
| CLI: exit 0 with a choice; `--scores`, `--final`, `--test T1` refused; exit 1 with "CHOICE REFUSED" on a problem | passed |
| Archive sizes and SHA-256 vs PC1/19, PC2/07, PC3/06 | all 3 equal |
| 7-Zip extract | "Everything is Ok" for all 3 |
| Completeness merge | 255 / 255; 0 pool problems; **30 late-fusion commit problems** (see above) |

## Code pushed to NeuroState_V2
- `f895f70` epilepsy: validation-only screening choice (`choice.py`), `merge.merge(val_only=)`, 11 tests.

**Changed functions, for review:**
- **PC4 (own):** `merge.py`
  - New `_norm_test`, `_oof_tests`, field `Entry.oof_tests`.
  - `_read_preds(folder, val_only)`.
  - `_entry(..., val_only)`.
  - `merge(..., val_only)`: the new `val` problem.
  - `_check_t4`: also sees the `oof` test names.
  - Module docstring updated.
- **PC4 (new):** `choice.py`: `ChoiceRefused`, `val_table`, `run`, `main`.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Received**, downloaded by browser by the PC4 user on 7 Dec from `NeuroState_Transfer/predictions/`:
  - `pred_PC1_scr_att_f23_2026-12-07.7z`: 916,961 bytes, SHA-256 `9708ce98d039ca476e85815535b6e08a08c11ed2a6a18a4352f7a85d4de3987c`.
  - `pred_PC2_scr_att_2026-12-07.7z`: 907,969 bytes, SHA-256 `d646f7823d7edf965c8dd39b7c34c877f9d2b2949f07966459f9932fe9e06b98`.
  - `pred_PC3_scr_att_2026-12-07.7z.001`: 460,865 bytes, SHA-256 `d6c5886c3b85b5c3ecb82a809087f3e17eba3fe0214500ae840b01c2b919b92b`.
  - All equal to their senders' checkpoints, and all unpacked with "Everything is Ok".
- **Passwords:** PC1's and PC3's archives opened with the password given in the chat; PC2's with a different password, which the PC4 user typed. PC2/08 was withdrawn on that basis.
- Nothing was sent.

## Problems and deviations
- **Completeness merge: 30 problems, not 0 as expected.** All are late-fusion commit problems: EEGNet at `62a949d`, `microstates_lr` at `47f7f23`. Every check of the 255 jobs themselves is clean. See question 1.
- **Jobs list built by PC4.** No 195-job list was recorded, so PC4 built `jobs.csv` with `jobs.make_job_list`:
  - `scr`: `eegnet`, `deep4`, `shallow`, `hybrid`, `seqcnn` x runs A-C x r0 x f0-4 x s0 x `scratch` / `pre`, which is 150;
  - plus `labram` with `scratch` / `pre` / `rand`, which is 45;
  - plus `l0`: 4 models x runs A-C x r0 x f0-4, which is 60.

  All 195 `_rerun1` jobs matched it, and none was unexpected.
- **PC2's archive has one top folder** (`pred_PC2_scr_att_2026-12-07\`) around its job folders; PC1's and PC3's don't. The merge reads that inner folder.
- **The PC2 user's password differs** from the one that opens PC1's and PC3's archives. The PC4 user found and typed it.

## Questions for the director
1. **Late fusion mixes two commits, so the merge flags it and `choice.py` would refuse.** Rule 12 asks for one commit per late fusion. After the attention rerun, EEGNet is at `62a949d` while Level 0 `microstates_lr` stayed at `47f7f23`, and nothing Level 0 runs changed between the two commits. Options:
   - **(a)** PC4 reruns the 15 `microstates_lr` jobs (runs A-C, r0, f0-4) at `62a949d` as `_rerun2` / `_rerun1`. At PC4/06 they took about 52 s (A, B) and 200 s (C) per fold, so about 25 min. The merge then uses them, and late fusion has one commit. No rule exception is needed, and it also gives Level 0 the same commit for later comparisons.
   - **(b)** A recorded exception: rule 12 allows `47f7f23` + `62a949d` in late fusion because Level 0 code is identical, and `merge.py` takes an allowed-commits list.

   PC4 recommends (a): it is quick, and the data stay under the rule unchanged. Should the 20 spectral and `koenig` Level 0 jobs be rerun too, for the same reason in later level comparisons?
2. **Review.** `merge.py` and `choice.py` are PC4's own files; nothing owned by another PC changed.

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for:
  - the answer to question 1, which must be settled before the choice can run;
  - the Study 2 date, which releases the screening choice;
  - further prompts.
