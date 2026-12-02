# PC1 status

Phase: 1
Last checkpoint: `08_raw_upload` DONE (2 Dec 2026, 23:20). All four raw sets are on Drive in `NeuroState_Transfer/raw/`, encrypted with the same team password; every part is hashed and Drive's MD5 matches for all 88 parts:
- TUEP: 11 parts, 20.78 GB, 2,670 files;
- TUAB: 8 parts, 14.98 GB, 1,406 files;
- TUSZ: 21 parts, 41.74 GB, 22,650 files;
- TUEG Y: 48 parts, 95.38 GB, 4,660 files.
A `PARTS_raw_<dataset>_2026-12-02.sha256` list sits next to each set.

Before that: `07_core_verify_and_upload` DONE (2 Dec 2026). `NeuroState_Transfer` is shared with exactly the five authorized members (Restricted, resharing off), and the password was given by phone or in person. PC2-PC5 can download.
- The data package is on Drive in `NeuroState_Transfer/package/`, uploaded 2 Dec, 01:16:
  - `package_core_2026-12-01.7z`, 11 parts, 22.68 GB;
  - `package_stage1_2026-12-01.7z`, 8 parts, 17.12 GB;
  - the SHA-256 of every part is in the checkpoint and in `PARTS_2026-12-01.sha256` next to the parts;
  - Drive's MD5 equals the local MD5 for all 20 files.
- `package.py --verify --core` was added (NeuroState_V2 `15e4510`, 70 tests pass).

Before that: `06_preprocess_and_package` PARTIAL (30 Nov 2026). The full package (M = 14) is in `C:\NeuroState_Fast\epilepsy\data`:
- 43.42 GB, 5,166 files;
- `MANIFEST.sha256` db91187f7ddf..., `PACKAGE_INFO.json` ba31768512af....

Next: no PC1 prompt is left without a checkpoint. PC1 waits for the director's next prompt (Phase 2, stage 1 seizure pretraining).
Waiting for:
- The PC1 user's OK to delete the old `*_2026-11-30.7z.*` parts, which used the dropped password, from the workspace.

Open problems / questions:
- **Incident (2 Dec):** Drive for desktop had been backing up the whole G: drive, raw TUH files included, unencrypted, into the PC1 user's private Drive. The backup was stopped and deleted on 2 Dec. The director is asked whether to report it to NEDC (checkpoint 07, *Questions for the director*).
- For the PC1 user: add the PC2-PC5 GitHub accounts as collaborators on NeuroState_V2.
