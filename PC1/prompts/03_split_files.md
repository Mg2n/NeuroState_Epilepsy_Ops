# PC1 / 03: lock the split files

Phase: 1
Depends on: `PC1/checkpoints/02_real_labels.md`; `shared/DECISIONS.md` shows the two label conflicts as **decided** (if it still lists them under *Open*, stop)
Writes code to: NeuroState_V2 only if a bug fix is needed (own files only)

## Goal

Write every split file once, before any training, and lock it. After this prompt the split files are never changed.

## Steps

1. Pull both repos. Apply the label-conflict decisions from `shared/DECISIONS.md` to `labels.csv` (local) and record what changed (counts only).
2. Run `splits.py --expect` on the real labels. Every assertion must pass; every count must match `shared/PLAN.md` (T1 folds of 20 + 20, T2 148, T3 52, run B extra 578, run C extra 1,729, TUSZ train 562 / dev 50 / eval 43 after removing TUEP patients). If a count differs, stop and report it: don't adjust the code to make it match.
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
