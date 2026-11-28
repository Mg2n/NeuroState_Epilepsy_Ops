# PC1 status

Phase: 0 (code done; phase 1 next)
Last checkpoint: `02_code_updates` DONE (28 Nov 2026). NeuroState_V2 `3a9ec23`: 28 Nov decisions in the code (conflicts excluded, 300 uV, flat electrode = missing, photic removal, 5-minute / interpolate defaults); 53 tests pass.
Next prompt: `03_real_labels`
Waiting for: nothing for 03.
Open problems:
- Dry run 02: 2 conflict patients excluded (1 TUEP control, 1 TUAB train; second conflict found in TUEG metadata_v19). tuep_ctrl 99, tuab_train 1,150, run C 1,728, TUSZ 541 / 47 / 43.
- `splits.py` EXPECT still holds the original plan numbers (checkpoint 02, question 1).
- Transfers: the switch to an encrypted Google Drive folder needs the PC1 user's own OK before PC1 uploads anything.
