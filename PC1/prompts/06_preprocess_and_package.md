# PC1 / 06: preprocessing and the data package for the shared Drive

Phase: 1
Depends on: `PC1/checkpoints/05_cleaning_and_minutes.md`; `shared/DECISIONS.md` records **M = 14** (done 30 Nov)
Writes code to: NeuroState_V2 `package.py` (reuse mode) and its tests; bug fixes in own files only

## Goal

Build the full data package (19 and 10 channels), cut the timed seizures, write the checksum list, and send it to PC2-PC5 as an encrypted archive through the shared Drive (`shared/TRANSFER.md`).

## Steps

1. Pull both repos; record the NeuroState_V2 commit. **Fast folder (decided 29 Nov):** ask the user whether the package may live in a folder on the C: NVMe drive (e.g. `C:\NeuroState_Fast\epilepsy\data`) instead of G: (hard disk). If yes, that folder becomes part of the workspace and `NS_DATA` points to it; record it in the checkpoint. The locked tables are copied there unchanged and checked against their hashes.
2. **Reuse the locked tables** (decided 28 Nov): add a `package.py` mode (e.g. `--reuse-tables`) that keeps the existing `labels.csv`, `meta.csv` and `splits/` in `NS_DATA`, checks them against the SHA-256 values in checkpoint 04 (labels, meta, `LOCK.sha256` `576f9795...`) and stops if any differs, then writes only the windows, `PACKAGE_INFO.json` and `MANIFEST.sha256`. Test it on the fake package; push.
   Also add (decided 30 Nov): in every `windows19/` and `windows10/` file a key `clip_frac` (float16, one value per window: the share of that window's samples clipped at +/- 800 µV), and a new file **`side_variables.csv`** (one row per patient: `pid`, raw recorded minutes before cleaning `duration_min`, number of recordings `n_recordings`, share of windows removed by the photic rule and by the flat rules). `meta.csv` stays locked and unchanged. Both new items are listed in `MANIFEST.sha256` and never go in git.
3. Run `package.py --reuse-tables` on every group except `tueg_y` seizure removal (TUEG has no seizure times: that happens after stage 1, in phase 2). Settings (`shared/DECISIONS.md`, 28-29 Nov): skip the first 60 s of every recording; clip at +/- 800 µV (no amplitude rejection, diagnosis and stage 1 alike); flat rules as before; photic-stimulation windows removed; missing or whole-recording-flat electrodes interpolated if 1-2, recording dropped if 3 or more; **M = 14 clean minutes per patient** (decided 30 Nov; patients with fewer keep what they have); the 60 s skip also applies to Nigeria and Guinea-Bissau; clipping after the band-pass filter, as in checkpoint 05. Use 10 processes; keep the PC awake.
4. Cut timed seizures +/- 60 s for TUEP (16 patients) and TUSZ Y (104 patients) with `seizure_cut.py`.
5. Build the stage 1 windows (`seizure/`) for TUSZ train / dev / eval.
6. **Checks** (aggregate, in the checkpoint):
   - patients and windows per group; minutes per patient (min / median / max): every patient should have the same minutes unless the recording is shorter;
   - windows and minutes removed by the start skip, the flat rules, the photic rule and the seizure cut, per group (the photic numbers matter: TUAB normals almost always have a photic channel); share of samples clipped at +/- 800 µV, per group;
   - recordings with interpolated electrodes and recordings dropped (too short, 3+ missing electrodes), per group; patients with fewer than the chosen clean minutes, per group;
   - seizure windows / background windows in TUSZ train, dev, eval;
   - total package size.
7. `package.py --verify NS_DATA` on the finished package.
8. **Upload** (follow `shared/TRANSFER.md` exactly), only if `NeuroState_Transfer` is shared with exactly the five authorized members' accounts (`shared/DECISIONS.md`, 29 Nov; ask the user to confirm and write it in the checkpoint; the TUH authorization itself is recorded):
   - Check that 7-Zip and Google Drive for desktop are installed and that `NS_TRANSFER` (`H:\My Drive\NeuroState_Transfer`, `PC1/CLAUDE.md`) is the `NeuroState_Transfer` folder. If not, ask the user to set them up (don't install system software yourself).
   - Check space: local free space for the archive, and the uploader's free Drive storage (the user reads it from drive.google.com; PC1's account has 2 TB) at least 1.2 x the archive size.
   - Write **two archive sets** into `%NS_TRANSFER%\package\` so Drive uploads them by itself: `package_core_<date>.7z` (labels, meta, splits, `windows19/`, `windows10/`, `PACKAGE_INFO.json`, `MANIFEST.sha256`) and `package_stage1_<date>.7z` (`seizure/`). PC4 downloads only the core set (decided 29 Nov).
   - Print the 7-Zip command for the user; **the user runs it and types the password**. Never ask for the password.
   - SHA-256 of every archive part into the checkpoint; wait until Drive shows the upload finished.
   If the folder sharing is not confirmed, stop after step 7 and say so.

## Done when

- The package verifies on PC1, and the archive is fully uploaded (if the upload was allowed).
- All counts are in the checkpoint and match the split files.

## Checkpoint must include

- The check tables from step 5.
- SHA-256 of `MANIFEST.sha256` and of `PACKAGE_INFO.json`. **PC2-PC5 compare against these after unpacking.**
- Total preprocessing time.
- Under *Transferred*: archive name, SHA-256 of every part, when the upload finished.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
