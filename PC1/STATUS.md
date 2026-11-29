# PC1 status

Phase: 1
Last checkpoint: `04_split_files` DONE (28 Nov 2026). The split files are written, hashed (`LOCK.sha256` 576f9795…) and read-only. `labels.csv` (2,414 patients) and `meta.csv` (2,757) were rebuilt and made read-only. NeuroState_V2 `a8a32e4`.
Next prompt: `05_preprocess_and_package` (released)
Waiting for: nothing to start 05. Its upload step also needs the `shared/DECISIONS.md` entries on the PC2-PC4 data-use agreements and the Drive folder sharing.
Open problems / questions:
- **New questions for the director (29 Nov):** `PC1/data_prep/questions_2026-11-29_raw_upload_and_minutes.md`.
  - A. Upload encrypted raw TUH files as well: the PC1 user reports TUH says OK within the group; about 310 GB; PC1 now has 2 TB of Drive storage.
  - B. A longer equal cap per patient as a planned comparison: 20 minutes is the highest the data allow.
  - Prompt 05 is not blocked by these.
- **Drive folder (29 Nov):** `NeuroState_Transfer` had not been shared with PC1. The PC1 user proposes owning it in their own 2 TB Drive (question sent to the director). An empty folder with `package/`, `stage1/`, `predictions/`, `raw/` is created in PC1's Drive and is **not shared with anyone** yet. Google Drive for desktop runs in streaming mode as drive `H:` (cache on C:), so the folder is at `H:\My Drive\NeuroState_Transfer`; `TRANSFER.md` expects `%NS_WORKSPACE%\transfer`, to be confirmed by the director.
- Transfers: the PC1 user confirmed (28 Nov) that the team agreed to the encrypted Drive folder and that TUH said it is OK for now. The upload happens in prompt 05, once its conditions are met.
