# PC1 / 04: lock the split files

Phase: 1
Depends on: `PC1/checkpoints/03_real_labels.md`; `shared/STATUS_LOG.md` says the director reviewed PC1 checkpoint 03 and released 04 (done 28 Nov)
Writes code to: NeuroState_V2 `labels.py`, `splits.py`, their tests (own files only)

## Goal

Write every split file once, before any training, and lock it. After this prompt the split files are never changed.

## Director's answers to checkpoint 03

1. `NS_DATA` already holds `labels.csv` / `meta.csv`: keep them. Prompt 05 gets a reuse mode (see that prompt); don't rebuild them there.
2. The normal-EEG patient with a TUSZ seizure annotation: **exclude it from the normal-EEG group** (decided 28 Nov, `shared/DECISIONS.md`). Its TUSZ recordings follow the normal TUSZ split rules for stage 1.
3. Update `EXPECT` in `splits.py` to the accepted numbers, including this exclusion.

## Steps

1. Pull both repos.
2. **Code** (own files): in `labels.py`, treat "normal-EEG patient with a TUSZ seizure annotation" as a conflict (excluded, counted). In `splits.py`, set `EXPECT` to the accepted numbers: tuep_ctrl 99, T1 controls 19-20 per fold, TUSZ Y 295, TUEG Y 306, tuab_eval 148 and tuab_train 1,150 **minus this patient in whichever group it is**, run B 578, run C 1,728 (minus 1 if it is TUAB train), stage 1 541 / 47 / 43 (adjusted if the patient moves in or out of stage 1), T3 23 + 29, Nigeria 128 / 92, Guinea-Bissau 51 / 46. Add a test; push.
3. **Rebuild `labels.csv` / `meta.csv`** in `NS_DATA` with that commit. Report the new SHA-256 and what changed (counts only: which group lost one patient, whether stage 1 changed).
4. Run `splits.py --expect` on the real labels. Every assertion must pass and `--expect` must print **no** mismatches. If it prints any, stop and report: don't adjust the code to make it match.
5. **Leak checks** (all must print zero): any T1 test patient in its fold's training or validation list; any T2, T3 held-out or T4 patient in any training, validation or stage 1 list; any patient in TUSZ stage 1 who is in TUEP; any excluded conflict patient anywhere.
6. **Compare with dry run 02:** the split files must be identical to `dryrun_02` except for the one newly excluded patient. Report the number of differing rows per file. Then delete `dryrun_01` and `dryrun_02` (they hold patient codes and are no longer needed).
7. **Lock:** write `splits/LOCK.sha256` (one hash per split file). Make `splits/`, `labels.csv` and `meta.csv` read-only.

## Done when

- All assertions and leak checks pass.
- The split files are written, hashed and read-only.

## Checkpoint must include

- The new SHA-256 of `labels.csv` and `meta.csv`, and what changed.
- The count table (per test, per run, per fold: min / max patients).
- The comparison with dry run 02, and confirmation that the dry-run folders were deleted.
- The leak-check results (all zero).
- The SHA-256 of every split file and of `LOCK.sha256`.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
