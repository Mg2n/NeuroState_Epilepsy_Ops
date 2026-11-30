# PC1 status

Phase: 1
Last checkpoint: `06_preprocess_and_package` PARTIAL (30 Nov 2026). The full package (M = 14) is built in the fast folder `C:\NeuroState_Fast\epilepsy\data`:
- 43.42 GB, 5,166 files; `--verify` OK;
- `MANIFEST.sha256` db91187f7ddf..., `PACKAGE_INFO.json` ba31768512af...;
- 2,094 of 2,097 diagnosis patients have windows (436,379 windows);
- stage 1: 1,045,396 windows, 36,094 of them seizure;
- NeuroState_V2 `e0e68f8`, 68 tests pass.

Only the upload (step 8) is left.
Next prompt: finish `06_preprocess_and_package` step 8 (upload), then `07_raw_upload`
Waiting for:
- The PC1 user to share `NeuroState_Transfer` with exactly the five authorized members and confirm it. Today it is shared with no one.
- The PC1 user to run the 7-Zip command and type the password (Claude never sees it).

Open problems / questions:
- Checkpoint 06 asks the director:
  - `meta.csv` `n_windows` stays empty (locked), so code should use `len(start_s)`;
  - the new `clip_frac` key may break exact-key asserts on PC2-PC5;
  - external sets are all under 14 min;
  - clipping is higher in `tueg_y` / `tusz_y`.
- `PACKAGE_INFO.json` says `code_commit: unknown` (git not on PATH for the build). The commit is `e0e68f8`, recorded in the checkpoint.
- For the PC1 user: add the PC2-PC5 GitHub accounts as collaborators on NeuroState_V2.
