# PC1 / 15: seizure cut in TUEG Y (amendment 2) and the package patch

Phase: 2
Depends on: `PC1/checkpoints/14_stage1_maps_models.md`; `shared/PREREGISTRATION.md` has *Amendment 2*
Writes code to: NeuroState_V2 `experiments/epilepsy/seizure_cut.py` (yours) and its tests

## Goal

Remove seizures from the TUEG Y recordings with the LaBraM seed 0 detector, by the amended rule, and send the changed TUEG Y windows to the other PCs so runs B and C can start.

## Steps

1. **Threshold on TUSZ dev only:** LaBraM s1 seed 0, window probabilities smoothed by the mean of 3 consecutive windows; for each threshold 0.30, 0.35, ..., 0.95: dev FA / 24 h and event sensitivity (any-overlap, min 8 s). Pick the lowest threshold with FA <= 24 / 24 h. Report the whole table (aggregate).
2. **Apply** to every TUEG Y recording (all windows before the M cap, after the 60 s skip): cut +-60 s around each detected event, then re-take the M = 14 clean minutes the usual way. Same code path as the timed seizure cut; test it on the fake package.
3. **Report:** TUEG Y clean minutes before / after, share removed, patients below 14 minutes before / after, patients left with no window. **Stop rule:** more than 15% removed → stop, write the checkpoint as BLOCKED, don't build the patch.
4. **Patch:** rebuild only the TUEG Y windows files (19- and 10-channel) and the rows of `meta.csv` / `MANIFEST.sha256` they change; `package.py --verify` on the result. Pack them as `package_patch_tuegy_<date>.7z` into `NeuroState_Transfer/package/` (password as in rule 5a), with the part SHA-256s and the new MANIFEST SHA-256 in the checkpoint. Splits don't change (same patients).
5. Commit and push the code; suite with `--basetemp`.

## Checkpoint must include

- Threshold table and the chosen threshold; minutes and patients before / after; patch archive and MANIFEST SHA-256s; commit; test counts.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
