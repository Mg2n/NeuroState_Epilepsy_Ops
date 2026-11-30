# PC1 status

Phase: 1
Last checkpoint: `07_core_verify_and_upload` PARTIAL (30 Nov 2026).
- `package.py --verify --core` added (NeuroState_V2 `15e4510`, 70 tests pass).
- Both checks pass on the package: core 4,535 files, with the 631 `seizure/` entries skipped; full 5,166.

Before that: `06_preprocess_and_package` PARTIAL (30 Nov 2026). The full package (M = 14) is built in the fast folder `C:\NeuroState_Fast\epilepsy\data`:
- 43.42 GB, 5,166 files; `--verify` OK;
- `MANIFEST.sha256` db91187f7ddf..., `PACKAGE_INFO.json` ba31768512af...;
- 2,094 of 2,097 diagnosis patients have windows (436,379 windows);
- stage 1: 1,045,396 windows, 36,094 of them seizure;
- NeuroState_V2 `e0e68f8`, 68 tests pass.

Only the upload (step 8) is left.
Next prompt: finish `07_core_verify_and_upload` step 3 (upload), then `08_raw_upload`. The archives are made first in `NS_WORKSPACE\epilepsy\transfer_out\package` (empty so far).
Waiting for:
- The PC1 user to share `NeuroState_Transfer` with exactly the five authorized members and confirm it. Today it is shared with no one.
- The PC1 user to run the 7-Zip command and type the password (Claude never sees it).

Open problems / questions:
- Checkpoint 06's six questions were answered by the director on 30 Nov (`shared/DECISIONS.md`). None are open.
- For the PC1 user: add the PC2-PC5 GitHub accounts as collaborators on NeuroState_V2.
