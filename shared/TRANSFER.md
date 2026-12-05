# TRANSFER: moving data, weights and predictions between PCs

The PCs are in different places. Everything that is not text (the data package, stage 1 checkpoints, per-patient predictions) moves through **one private Google Drive folder**, as **encrypted archives only**. The repo stays text only.

Team decision, 28 Nov 2026 (replaces the SSD plan). **Confirmed by NEDC on 29 Nov 2026** (`shared/DECISIONS.md`): sharing among the five authorized members and secure cloud storage restricted to them are allowed.

## The folder

- One Google Drive folder, `NeuroState_Transfer`, **owned by the PC1 user** in their own 2 TB Drive (decided 29 Nov: PC1 uploads almost everything, and uploads count against the uploader).
- In the share settings, turn **off** "Editors can change permissions and share".
- Shared **by name** only with the Google accounts of the five members authorized by NEDC (names in `shared/DECISIONS.md`; email addresses never go in the repo): **Editor** for PC1-PC3 and PC5 (they upload), **Viewer** for PC4 (2 Dec). General access: **Restricted**. Never "anyone with the link".
- **Storage counts against the uploader's account**, not the folder owner's: a file uploaded by PC1 uses PC1's Drive storage. PC1's account has 2 TB (29 Nov), enough for the package, the stage 1 checkpoints, the predictions and the raw archives (about 310 GB). Downloading uses no storage, so PC2-PC5 can use free accounts as long as they upload only small files (predictions, a few MB). Before every upload, check that the uploader's free Drive storage is at least 1.2 x the archive size.
- Subfolders:
  ```
  NeuroState_Transfer/
    package/        data package archives (from PC1)
    stage1/         stage 1 checkpoint archives (from the PC that trained each seed)
    templates/      the microstate study template (PC1; 4 x 19 numbers, SHA-256 in shared/DECISIONS.md)
    predictions/    per-patient prediction archives (from PC1-PC3, to PC4), one archive per PC per round
    raw/            optional raw EDF archives, one subfolder per dataset: tuep/, tusz/, tueg_y/, tuab/ (from PC1, after the package)
  ```
- Each PC reaches it with **Google Drive for desktop**, either synced into `%NS_WORKSPACE%\transfer` or in streaming mode (e.g. PC1: `H:\My Drive\NeuroState_Transfer`). `NS_TRANSFER` points to it; only encrypted archives are written there.

## What may go in it

| Allowed (encrypted archives only) | Never |
|---|---|
| The prepared data package (windows, labels, splits, meta) | Unencrypted raw EDF files, or raw files of patients outside the study |
| Raw EDF files of the study's patients, one archive set per dataset, **only once TUH's OK is recorded in `shared/DECISIONS.md`** | Raw files before that OK is recorded |
| Stage 1 checkpoints (`.pt`) | Unencrypted files of any kind |
| Per-patient predictions (`oof_predictions.csv`), packed per PC and round | Passwords, or notes with patient codes |

Other cloud uses stay forbidden: no Colab, Kaggle, RunPod or cloud GPUs for TUH data, no email, no other drives.

## Who does what

| Step | Claude Code | The person at the PC |
|---|---|---|
| Once per PC | Checks the tools and the sync folder; records them in the checkpoint | Installs 7-Zip and Google Drive for desktop, signs in, accepts the shared folder, syncs it to `%NS_TRANSFER%` |
| Sending | Prepares the files and their manifest, checks free space, runs the 7-Zip command (or prints it for the user), computes the SHA-256 of every part, waits for the upload, writes the checkpoint | Gives the password (in the chat or at the 7-Zip prompt, rule 5a); keeps the PC on until Drive shows the upload finished |
| Receiving | Checks every part against the sender's checksums, runs the extract command (or prints it for the user), verifies the contents, writes the checkpoint | Waits for Drive to download; gives the password (in the chat or at the 7-Zip prompt, rule 5a) |

## Packing (sender)

1. Claude Code prepares the folder to send and writes its manifest (for the data package: `MANIFEST.sha256`, made by `package.py`). It checks that the archive will fit: free space on the local disk under `NS_TRANSFER`, and the uploader's free Drive storage (ask the user to read it from drive.google.com, *Storage*).
2. **Claude Code runs the 7-Zip command** with the password the user gave in the chat, or prints it for the user to run and type the password (rule 5a, 5 Dec). For example:
   ```
   7z a -t7z -mhe=on -mx=1 -v2g -p "%NS_TRANSFER%\package\package_v1_2026-12-01.7z" "%NS_DATA%\*"
   ```
   `-p` asks for the password (`-p<password>` passes it directly); `-mhe=on` also hides the file names; `-v2g` splits into 2 GB parts that upload reliably.
3. Claude Code computes the SHA-256 of every part (`.7z.001`, `.7z.002`, ...) and writes them into the checkpoint under *Transferred*.
4. Wait until Google Drive for desktop shows the upload finished. Record that in the checkpoint.

Names: `package_core_<date>.7z` and `package_stage1_<date>.7z` (the package in two sets; PC4 needs only the core),  `s1_<model>_s<seed>_<date>.7z`, `pred_<PC>_<round>_<date>.7z`, `raw_<dataset>_<date>.7z`.

## Unpacking (receiver)

1. Wait until Drive has downloaded every part.
2. Claude Code checks every part against the SHA-256 list in the sender's checkpoint. Any mismatch: stop.
3. **Claude Code runs the 7-Zip extract command** with the password the user gave in the chat, or prints it for the user (e.g. `7z x "%NS_TRANSFER%\package\package_v1_2026-12-01.7z.001" -o"%NS_DATA%"`).
4. Claude Code verifies the contents (`package.py --verify %NS_DATA%` for the data package; SHA-256 of each `.pt` against the sender's checkpoint).
5. The checkpoint records what was received, when, and that the checks passed.

## Password

- One team password for the archives. Members share it with each other by phone or in person, and **may give it to their own Claude Code session in the chat** (rule 5a, 5 Dec 2026).
- Never in the repo, in a checkpoint, in `results.json` or logs, in email, in WhatsApp, in Drive names or in a file inside a git folder. Claude Code may ask for it when a step needs it, uses it only in the command, and never writes it down.
- If it was used on a command line, the PowerShell history keeps it: clearing the history is advised, not required.
- **Changed at project end** with every other password and key (rule 6b).
- Changed if someone leaves the team (and old archives deleted from Drive).

## Cleanup

- After every receiving PC has verified an archive (all their checkpoints say so), the sender deletes it from Drive. Local copies stay.
- At the end of the study, the folder owner deletes `NeuroState_Transfer` entirely (and empties the Drive trash), as NEDC requires.
