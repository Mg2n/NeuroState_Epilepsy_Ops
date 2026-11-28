# TRANSFER: moving data, weights and predictions between PCs

The PCs are in different places. Everything that is not text (the data package, stage 1 checkpoints, per-patient predictions) moves through **one private Google Drive folder**, as **encrypted archives only**. The repo stays text only.

Team decision, 28 Nov 2026 (replaces the SSD plan). Recommended: confirm with the TUH data team (help@nedcdata.org) that sharing preprocessed data among registered team members this way is fine.

## The folder

- One Google Drive folder, `NeuroState_Transfer`, owned by one team member.
- Shared **by name** only with the Google accounts of people who signed the TUH data-use agreement. **Link sharing off** ("Restricted").
- Subfolders:
  ```
  NeuroState_Transfer/
    package/        data package archives (from PC1)
    stage1/         stage 1 checkpoint archives (from PC1, or PC2 for seeds it trains)
    predictions/    per-patient prediction archives (from PC1-PC3, to PC4)
  ```
- Each PC syncs it with **Google Drive for desktop** into `%NS_WORKSPACE%\transfer` (set `NS_TRANSFER` to that path). Nothing else is synced.

## What may go in it

| Allowed (encrypted archives only) | Never |
|---|---|
| The prepared data package (windows, labels, splits, meta) | Raw EDF files or anything copied from `G:\NeuroState\TUH` |
| Stage 1 checkpoints (`.pt`) | Unencrypted files of any kind |
| Per-patient predictions (`oof_predictions.csv`), packed per PC and round | Passwords, or notes with patient codes |

Other cloud uses stay forbidden: no Colab, Kaggle, RunPod or cloud GPUs for TUH data, no email, no other drives.

## Packing (sender)

1. Claude Code prepares the folder to send and writes its manifest (for the data package: `MANIFEST.sha256`, made by `package.py`).
2. **The user, not Claude Code, runs the 7-Zip command**, so the password is typed only by a person. Claude Code prints the exact command, for example:
   ```
   7z a -t7z -mhe=on -mx=1 -v2g -p "%NS_TRANSFER%\package\package_v1_2026-12-01.7z" "%NS_DATA%\*"
   ```
   `-p` asks for the password; `-mhe=on` also hides the file names; `-v2g` splits into 2 GB parts that upload reliably.
3. Claude Code computes the SHA-256 of every part (`.7z.001`, `.7z.002`, ...) and writes them into the checkpoint under *Transferred*.
4. Wait until Google Drive for desktop shows the upload finished. Record that in the checkpoint.

Names: `package_v<k>_<date>.7z`, `s1_<model>_s<seed>_<date>.7z`, `pred_<PC>_<round>_<date>.7z`.

## Unpacking (receiver)

1. Wait until Drive has downloaded every part.
2. Claude Code checks every part against the SHA-256 list in the sender's checkpoint. Any mismatch: stop.
3. **The user runs the 7-Zip extract command** that Claude Code prints (e.g. `7z x "%NS_TRANSFER%\package\package_v1_2026-12-01.7z.001" -o"%NS_DATA%"`) and types the password.
4. Claude Code verifies the contents (`package.py --verify %NS_DATA%` for the data package; SHA-256 of each `.pt` against the sender's checkpoint).
5. The checkpoint records what was received, when, and that the checks passed.

## Password

- One team password for the archives, shared **only by phone or in person**.
- Never in the repo, in chat with Claude, in email, in Drive or in a file on disk. Claude Code never asks for it and never stores it.
- Changed if someone leaves the team (and old archives deleted from Drive).

## Cleanup

- After every receiving PC has verified an archive (all their checkpoints say so), the sender deletes it from Drive. Local copies stay.
- At the end of the study, the folder owner deletes `NeuroState_Transfer` entirely.
