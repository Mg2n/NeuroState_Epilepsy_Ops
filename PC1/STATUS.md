# PC1 status

Phase: 1
Last checkpoint: `03_real_labels` DONE (28 Nov 2026). Real `labels.csv` (2,415 patients) and `meta.csv` (2,757) in NS_DATA, local only; NeuroState_V2 `3a9ec23`.
Next prompt: `04_split_files`
Waiting for: the director's review of checkpoint 03 and the release of 04 in `shared/STATUS_LOG.md`.
Open problems / questions (checkpoint 03):
- package.py needs an empty NS_DATA, which already holds labels / meta (and splits after 04): rebuild or reuse mode?
- 1 normal-EEG patient with a TUSZ seizure annotation: kept (not a label conflict under the rules). Confirm.
- splits.py EXPECT still holds the original plan numbers.
- Transfers: the PC1 user confirmed (28 Nov) that the team agreed to the encrypted Drive folder and that TUH said it is OK for now; upload in prompt 05 once its conditions are met.
