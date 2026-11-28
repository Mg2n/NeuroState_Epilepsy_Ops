# PC1 / 04: lock the split files

Phase: 1
Depends on: `PC1/checkpoints/03_real_labels.md`; `shared/STATUS_LOG.md` says the director reviewed PC1 checkpoint 03 and released 04 (if not, stop)
Writes code to: NeuroState_V2 only if a bug fix is needed (own files only)

## Goal

Write every split file once, before any training, and lock it. After this prompt the split files are never changed.

## Steps

1. Pull both repos. Confirm `labels.csv` excludes every conflict (decided 28 Nov) and matches the hash in checkpoint 03.
2. Run `splits.py --expect` on the real labels. Every assertion must pass; every count must match `shared/PLAN.md` (T1 folds of 20 + 20, T2 148, T3 52, run B extra 578, run C extra 1,729, TUSZ stage 1 train 542 / dev 47 / eval 43 after removing TUEP and test patients). The only allowed differences are the patients excluded for label conflicts (one TUEP fold then has 19 controls; the normal-EEG counts drop by the excluded number); they must match checkpoint 03 exactly. Any other difference: stop and report it, don't adjust the code to make it match.
3. **Leak checks** (all must print zero): any T1 test patient in its fold's training or validation list; any T2, T3 held-out or T4 patient in any training, validation or stage 1 list; any patient in TUSZ stage 1 who is in TUEP.
4. **Lock:** write `splits/LOCK.sha256` (one hash per split file) and copy it into `PACKAGE_INFO.json`. Make the `splits/` folder read-only.
5. **Record the hashes in git:** the split-file hashes (not the files) go in the checkpoint. From now on, every job checks its split files against these hashes before training.

## Done when

- All assertions and leak checks pass.
- The split files are written, hashed and read-only.

## Checkpoint must include

- The count table (per test, per run, per fold: min / max patients).
- The leak-check results (all zero).
- The SHA-256 of every split file and of `LOCK.sha256`.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
