# PC1 / 04: preprocessing and the data package for the SSD

Phase: 1
Depends on: `PC1/checkpoints/03_split_files.md`; `shared/DECISIONS.md` records **clean minutes per patient** and **drop or interpolate missing electrodes** (if either is still *Open*, stop)
Writes code to: NeuroState_V2 only if a bug fix is needed (own files only)

## Goal

Build the full data package (19 and 10 channels), cut the timed seizures, write the checksum list, and copy it to the encrypted SSD for PC2-PC4.

## Steps

1. Pull both repos; record the NeuroState_V2 commit.
2. Run `package.py` on every group except `tueg_y` seizure removal (TUEG has no seizure times: that happens after stage 1, in phase 2). Use the minutes and missing-electrode settings from `shared/DECISIONS.md`. Use 10 processes; keep the PC awake.
3. Cut timed seizures +/- 60 s for TUEP (16 patients) and TUSZ Y (104 patients) with `seizure_cut.py`.
4. Build the stage 1 windows (`seizure/`) for TUSZ train / dev / eval.
5. **Checks** (aggregate, in the checkpoint):
   - patients and windows per group; minutes per patient (min / median / max): every patient should have the same minutes unless the recording is shorter;
   - windows and minutes removed by the amplitude rule and by the seizure cut, per group;
   - patients dropped (too short, missing electrodes), per group;
   - seizure windows / background windows in TUSZ train, dev, eval;
   - total package size.
6. `package.py --verify NS_DATA` on the finished package.
7. **SSD:** only if `shared/DECISIONS.md` confirms that the TUH data-use agreement covers PC2-PC4 and their users. Ask the user to plug in the encrypted SSD, copy `NS_DATA` to it, and run `package.py --verify` on the SSD copy. Also copy `NeuroState_V2` commit hash and the package's `PACKAGE_INFO.json` path into the checkpoint. If the agreement is not confirmed, stop after step 6 and say so.

## Done when

- The package verifies on PC1 (and on the SSD, if copied).
- All counts are in the checkpoint and match the split files.

## Checkpoint must include

- The check tables from step 5.
- SHA-256 of `MANIFEST.sha256` and of `PACKAGE_INFO.json`. **PC2-PC4 compare against these after the SSD arrives.**
- Total preprocessing time.
- Under *Handed over on the SSD*: what was copied, verified when, and who carries it to which PC.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
