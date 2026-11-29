# PC1 / 07: upload the raw recordings the study uses (encrypted)

Phase: 1
Depends on: `PC1/checkpoints/06_preprocess_and_package.md` (the package is uploaded first); `shared/DECISIONS.md` records TUH's authorization for sharing within the team (recorded 29 Nov)
Writes code to: nothing (a local list of files to pack is fine, kept outside git)

## Goal

Upload, as encrypted archives, the raw EDF files of the patients and recordings the study uses, as insurance and for flexibility. **Training still uses only the checksummed data package from prompt 06.** Follow `shared/TRANSFER.md` exactly.

## What to upload

One archive set per dataset, into `%NS_TRANSFER%\raw\<dataset>\` (not one folder per PC: every upload counts against PC1's Drive storage):

| Dataset folder | Contents | Size (PC1, 29 Nov) |
|---|---|---|
| `raw/tuep` | TUEP epilepsy + TUEP control recordings of patients in `labels.csv` | about 37 GB |
| `raw/tusz` | TUSZ recordings used for stage 1 and TUSZ Y, with their `.csv` / `.csv_bi` files | about 80 GB (TUSZ Y overlaps stage 1) |
| `raw/tueg_y` | TUEG Y recordings of patients in `labels.csv` | about 167 GB |
| `raw/tuab` | TUAB normal train + eval recordings of patients in `labels.csv` | about 29 GB |

Only patients in the locked tables (excluded conflict patients are left out), only the recordings the study reads, keeping the original folder structure inside each archive. Upload in this order: `tuep`, `tuab`, `tusz`, `tueg_y` (smallest first, so a slow upload still delivers the most-used data early).

## Steps

1. Pull both repos. Check that `shared/DECISIONS.md` records TUH's authorization and that the Drive folder is shared with exactly the five authorized members.
2. Build the file list per dataset from the locked `labels.csv` / `meta.csv` / split files (check `LOCK.sha256`), and its size. Check free space: local disk for the archives, and PC1's Drive storage (2 TB) at least 1.2 x the total.
3. For each dataset in the order above: print the 7-Zip command for the user (`-t7z -mhe=on -mx=1 -v2g -p`, file list as input, output `%NS_TRANSFER%\raw\<dataset>\raw_<dataset>_<date>.7z`); **the user runs it and types the password**; compute the SHA-256 of every part; wait until Drive shows the upload finished. One dataset per session is fine: if the run stops part-way, the checkpoint says which datasets are done (status PARTIAL), and the next run continues.
4. Before packing each dataset, write `RAW_MANIFEST.sha256` (SHA-256 and relative path of every raw file in it) and pack it **inside** that dataset's archive. Its paths contain patient codes, so it never goes in git: record only its own SHA-256 in the checkpoint.

## Done when

- Every dataset's archive set is uploaded, or the checkpoint is PARTIAL and lists which are.

## Checkpoint must include

- Per dataset: number of files, total size, archive part names and SHA-256 of every part, upload finished at.
- SHA-256 of each `RAW_MANIFEST.sha256`.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
