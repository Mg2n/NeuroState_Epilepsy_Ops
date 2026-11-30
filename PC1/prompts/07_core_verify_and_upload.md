# PC1 / 07: core-only verify, then upload the package

Phase: 1
Depends on: `PC1/checkpoints/06_preprocess_and_package.md` (PARTIAL is fine: steps 1-7 done)
Writes code to: NeuroState_V2 `package.py` and its tests (own files only)

## Goal

Answer the questions of checkpoint 06 in code, then finish the upload that checkpoint 06 left open. The package itself does **not** change: its hashes stay `MANIFEST.sha256` `db91187f...` and `PACKAGE_INFO.json` `ba31768...`.

## Director's answers to checkpoint 06 (30 Nov)

1. `side_variables.csv` belongs in the **core** archive: yes.
2. Option **(a)**: add `package.py --verify <folder> --core`, which checks every manifest entry except `seizure/` and reports how many entries it skipped. No new manifest, no package change.
3. and 4. `shared/INTERFACES.md` now says it: the window count is `len(start_s)` (the `n_windows` / `minutes` columns of the locked `meta.csv` stay empty), and window files have four keys (`x`, `x_ms`, `start_s`, `clip_frac`), read by name.
5. External sets: nothing to change in the package. T4 is scored on what each patient has; the comparison with T1 uses T1's short-duration scores (decision of 30 Nov).
6. Clipping: accepted as is. `clip_frac` becomes a side variable in PC4's shortcut checks; no filter, no covariate in the models.
- `PACKAGE_INFO.json` with `code_commit: unknown`: leave it (it is hashed). The build commit `e0e68f8` is recorded in checkpoint 06 and in `shared/STATUS_LOG.md`.

## Steps

1. Pull both repos.
2. Add `--core` to `package.py --verify`, with a test (a package with `seizure/` removed passes with `--core` and fails without it). Push. Run `package.py --verify <package> --core` and the full `--verify` on the package in `C:\NeuroState_Fast\epilepsy\data`; both must pass.
3. **Upload** (follow `shared/TRANSFER.md` exactly), only after the PC1 user confirms that `NeuroState_Transfer` is shared with exactly the five authorized members (write the confirmation in the checkpoint):
   - the archives `package_core_2026-11-30.7z` (core, including `side_variables.csv`) and `package_stage1_2026-11-30.7z` (`seizure/`) made in prompt 06, or new ones if they were not finished; the user types the password;
   - SHA-256 of every part; wait until Drive shows both sets uploaded.
4. If the sharing is not confirmed yet, do steps 1-2 only and end with status PARTIAL; the next run does step 3.

## Checkpoint must include

- Commit hash of the `--core` change and test results; both verify results.
- Per archive set: part names, SHA-256 of every part, total size, upload finished at.
- The sharing confirmation (names of the five members, no email addresses).

Then write the checkpoint as in the root `CLAUDE.md` and stop.
