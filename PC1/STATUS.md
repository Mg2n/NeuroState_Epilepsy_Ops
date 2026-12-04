# PC1 status

Phase: 1
Last checkpoint: `11_koenig_template` DONE (4 Dec 2026).
- **Koenig template:** fetched and checked locally, SHA-256 `56244c30...0f8c` (matches the pinned value). The JSON is in `NS_WORKSPACE\epilepsy\templates\`.
- **Model fingerprints** (random weights; LaBraM `pretrained=False`) for eegnet, deep4, shallow, hybrid, seqcnn and labram. The table is in the checkpoint.
  - Deep4 GPU-only at batch 64 with `train.py` settings: 8,284 w/s, 0.11 GB.
  - With cuDNN benchmark on: 13,239 w/s, 1.78 GB.
- **Stage 1 maps:** 541 TUSZ training patients, 7 windows each. GEV 0.491; Koenig match |r| A/B/C/D = 0.71/0.47/0.49/0.54.
  - Cached in `NS_RESULTS\maps\`.
  - The derived `x_ms` cache is filled: 541 files, 11 GB, on C:.
- **Rule 19:** *Prefer No Sysmem Fallback* is set (the PC1 user confirmed).

Before that: `10_stage1_checks` DONE (3 Dec 2026).
- **Derived stage 1 `x_ms` vs stored:** compared on 159 T1 run A training patients (33,187 windows).
  - Median correlation 0.9991 (p5 0.9905, p1 0.968); median RMS ratio 0.995.
  - That is above the 0.98 rule, so the derived band is used.
- **Environment:**
  - braindecode 2.1.0 (+5 helpers) and lightgbm 4.7.0 are installed; torch and numpy are unchanged.
  - Git is on the user PATH.
  - `NS_S1_MS_CACHE` = `C:\NeuroState_Fast\epilepsy\seizure_ms_cache` (fast SSD, chosen by the PC1 user; empty).
- **Whole suite:** 264 passed, 5 failed (all PC4: LOCK in fixtures, side-variable job ID; fixed by PC4/02 step 1b), 3 skipped.

Before that: `09_stage1_code` DONE (3 Dec 2026).
- `stage1.py` is on NeuroState_V2 (`9336384`). The director accepted:
  - `s1_` routing (PC3/03);
  - the derived `x_ms`;
  - early stopping on TUSZ dev window AUC.

Before that: `08_raw_upload` DONE (2 Dec 2026). All four raw sets are on Drive, 88 encrypted parts, and Drive's MD5 matches for every part:
- TUEP: 11 parts;
- TUAB: 8;
- TUSZ: 21;
- TUEG Y: 48.

Before that: `07_core_verify_and_upload` DONE (2 Dec 2026).
- The data package is on Drive in `NeuroState_Transfer/package/`: core in 11 parts, stage 1 in 8.
- The folder is shared with exactly the five authorized members.

Next: no PC1 prompt is left without a checkpoint. PC1 waits for the director's phase 2 prompt (stage 1 runs).
- EEGNet, Deep4 and Shallow stage 1 can run now.
- LaBraM needs its published weights downloaded (PC1 user's OK).
- Hybrid / seqcnn: the PC4 map function is merged and the stage 1 maps are cached. The low B/C match is a question for the director.

Waiting for:
- The PC1 user's OK to delete the old `*_2026-11-30.7z.*` parts, which used the dropped password, from the workspace.

Open problems / questions:
- **Checkpoint 11:**
  - **Microstate maps aren't stable** (follow-up check in checkpoint 11):
    - In every fit 2 of 4 maps match Koenig well and 2 poorly, and which two changes from fit to fit.
    - Main-study fold 0: "A" matches Koenig A at only 0.20 (B 0.81, C 0.90).
    - Not caused by recording length or by seizure windows.
    - PC1 recommends a study template from independent patients, a stability test before phase 2 and Koenig as a secondary analysis.
    - This needs a director / team decision.
  - Same fingerprint hash recipe on every PC?
  - Point the PC1 `NS_DATA` user variable at `C:\NeuroState_Fast\epilepsy\data`? The G: folder has only `splits/`. Changing it needs the user's OK.
- **Incident (2 Dec):** Drive for desktop backed up the G: drive, raw TUH files included, unencrypted, into the PC1 user's private Drive. The backup was stopped and deleted. The director is asked whether to report it to NEDC (checkpoint 07).
