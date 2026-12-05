# Checkpoint: PC1 / 15_tuegy_seizure_cut

Status: DONE
Date and time: 2026-12-05 23:00
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: eccd779 (branch claude/zealous-hawking-8ht0u0); see *Problems* for the commit recorded inside PACKAGE_INFO
Ops repo commit at start: 56c773c

**Headline: the TUEG Y seizure cut (amendment 2) passes the stop rule.**
- **Threshold:** 0.95 (TUSZ dev: 10.5 false alarms per 24 h, event sensitivity 0.342).
- **Removed:** 1.1% of the TUEG Y clean minutes looked at (rule: at most 15%).
- **Patients:** 295 of 306 kept identical windows; 11 changed; 3 are now below 14 minutes (was 2); none is left without a window.
- **Patch:** built, applied on PC1, `package.py --verify` OK; uploaded encrypted to `NeuroState_Transfer/package/`.

## What was done
- **Dependencies:** PC1/14 is DONE; `shared/PREREGISTRATION.md` has *Amendment 2*.
- **Code** (`eccd779`):
  - `seizure_cut.py`: the amendment 2 rule.
    - `smooth_probs`: centred mean of 3 consecutive windows, over back-to-back windows of one recording only; at a run edge, the mean of the windows there.
    - `detected_intervals`: smoothed p ≥ thr, events ≥ 8 s, no merging; the same event definition as `scoring.seizure_events`.
    - `threshold_table` and `choose_threshold`.
    - `Detector`: sees the windows after the 60 s skip, without flat windows, clipped at ± 800 µV and rounded to float16, like the stage 1 windows.
  - `preprocess.process_patient(seizure_fn=...)`: for every recording it reads, it calls the detector and cuts each event ± 60 s, exactly like a timed seizure, before the 14-minute cap.
  - `package.py`:
    - `run_reuse(seizure_fn, extra_info)`: with a detector it runs in one process;
    - `make_patch` / `apply_patch` and `--apply-patch PATCH --to FOLDER [--backup DIR]` for receivers.
  - `stage1.detect_recording`: uses the same rule; `--thr` is now required.
  - Tests on synthetic EDF files and the fake package.
- **Step 1, threshold on TUSZ dev only:**
  - LaBraM s1 seed 0 (`s1_labram_s0.pt`, SHA-256 `d00356df88bf...`) scored all 333,452 TUSZ dev windows of 47 patients.
  - The table was computed on the grid 0.30-0.95.
  - TUSZ eval was not used.
- **Step 2, the cut:**
  - TUEG Y only (306 patients) was rebuilt next to copies of the package's locked tables, in `NS_WORKSPACE\epilepsy\patch_tuegy\stage\`.
  - The build went through `package.run_reuse` and `process_patient`, the same path as the timed seizure cut, with the package's own settings (checked equal to its `PACKAGE_INFO.json`).
  - The detector saw every recording the build read, before the cap.
- **Step 3, report and stop rule:** see *Numbers*. The stop rule passes.
- **Step 4, the patch:**
  - `make_patch` built `package_patch_tuegy_2026-12-05` (616 files, 3,793,487,733 bytes).
  - Contents:
    - `windows19/tueg_y/` and `windows10/tueg_y/` (612 files);
    - `side_variables.csv` (the TUEG Y rows rebuilt, all other rows unchanged);
    - `PACKAGE_INFO.json`: the TUEG Y stats replaced, and a `patches` entry recording the detector, the threshold table, the share removed and the stop rule;
    - the new `MANIFEST.sha256`;
    - `PATCH_DELETED.txt` (empty: no file is deleted).
  - PC1 applied it to its own package (`NS_DATA`), after backing up the 615 files it replaced into `NS_WORKSPACE\epilepsy\patch_tuegy\backup_before_patch\`.
  - Then `package.py --verify` on `NS_DATA` gave "verify OK: 5166 files match MANIFEST.sha256".
- **Step 5:** code committed and pushed; whole suite run.
- **Upload:** the PC1 user ran the 7-Zip command and typed the password.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Patch folder (not in git) | `NS_WORKSPACE\epilepsy\patch_tuegy\package_patch_tuegy_2026-12-05\` | 616 files, 3.79 GB | MANIFEST `b0148b498b50` |
| Patched package | `NS_DATA` (`C:\NeuroState_Fast\epilepsy\data`) | 5,166 files in MANIFEST | MANIFEST `b0148b498b50` (was `db91187f7ddf`) |
| Backup of the replaced files | `NS_WORKSPACE\epilepsy\patch_tuegy\backup_before_patch\` | 615 files | – |
| Stage build (TUEG Y only) | `NS_WORKSPACE\epilepsy\patch_tuegy\stage\` | 643 files | – |
| Code | NeuroState_V2 `experiments/epilepsy/` | 7 files | commit `eccd779` |

Full MANIFEST SHA-256s:
- new: `b0148b498b50ae2dabee55058d4c105a7c5167885d4477b8c77237000ce32aae`
- before: `db91187f7ddf090424359025289cff3aaf98ca9efd00a37736a6ce82e6136384`

## Numbers that matter

All numbers come from PC1's run logs (`p15_step1.json`, `p15_step2.json`, `p15_step4.json`). Aggregate only.

### Step 1: threshold table, TUSZ dev (47 patients, 430 seizure events, 364.0 background hours)

Smoothing: mean of 3 windows. Events ≥ 8 s, any-overlap.

| thr | Event sensitivity (detected / 430) | False alarms | FA / 24 h |
|---|---|---|---|
| 0.30 | 0.947 (407) | 4,083 | 269.2 |
| 0.35 | 0.930 (400) | 3,472 | 228.9 |
| 0.40 | 0.923 (397) | 3,008 | 198.3 |
| 0.45 | 0.905 (389) | 2,567 | 169.3 |
| 0.50 | 0.881 (379) | 2,193 | 144.6 |
| 0.55 | 0.874 (376) | 1,871 | 123.4 |
| 0.60 | 0.853 (367) | 1,671 | 110.2 |
| 0.65 | 0.828 (356) | 1,472 | 97.1 |
| 0.70 | 0.777 (334) | 1,341 | 88.4 |
| 0.75 | 0.712 (306) | 1,160 | 76.5 |
| 0.80 | 0.651 (280) | 998 | 65.8 |
| 0.85 | 0.574 (247) | 748 | 49.3 |
| 0.90 | 0.479 (206) | 477 | 31.5 |
| **0.95** | **0.342 (147)** | **160** | **10.5** |

- **Chosen: 0.95.** It is the only grid value with FA ≤ 24 per 24 h.
- **Cross-check:** unsmoothed at 0.5 gives 382 / 430 detected and 3,477 false alarms (229.3 per 24 h), exactly PC1/13's dev numbers.

### Steps 2-3: TUEG Y (306 patients, cap M = 14 min)

| | Before (package) | After the cut |
|---|---|---|
| Recordings read | 394 | 397 (all 397 scanned by the detector) |
| Clean windows looked at (before the cap) | 125,676 | 125,669 left after the cut, plus 1,380 cut |
| Kept minutes (cap) | 4,261.0 | 4,255.9 |
| Patients below 14 min | 2 | 3 |
| Patients with no window | 0 | 0 |

**What the detector did:**
- 134,337 windows scored.
- 70 events in 15 recordings; 1,412 s of events (about 23.5 min) before the 60 s margin.

**Share removed:**
- 1,380 of 127,049 clean windows looked at = **1.09%**, i.e. 92.0 of 8,469.9 clean minutes.
- **Stop rule (> 15%): pass.**

**Patients:**
- **295 identical:** windows19 files identical in `x`, `x_ms`, `start_s` and `clip_frac`. This shows the rebuild reproduces the package exactly wherever the detector found nothing.
- **11 changed:** their windows now come from other stretches of the recordings.
- **1 has fewer windows** than before.

**Run time:** the stage build took 12.6 min (one process: reading, cleaning and the GPU detector).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate counts only, no patient IDs or paths, names only, no password |
| Tests: whole suite (`pytest experiments/epilepsy/tests`, `--basetemp` in the workspace, git on PATH) at `eccd779` | 340 passed, 0 failed, 4 skipped |
| New tests | smoothing (runs, gaps, new recording, short runs); events ≥ 8 s; threshold table and choice (lowest with FA ≤ target, None if none); the detector inside `process_patient` (sees only windows after the skip, clipped; cut ± 60 s before the cap); `detect_recording` uses the rule; a one-group rebuild with a detector, `make_patch` (replaced / deleted lists), `apply_patch` + verify, other groups and the locked tables unchanged |
| Settings of the rebuild = package's `PACKAGE_INFO.json` preprocessing | yes (asserted) |
| Unsmoothed dev numbers at 0.5 = PC1/13 | yes (382 / 3,477) |
| Patched package `package.py --verify` | "verify OK: 5166 files match MANIFEST.sha256" |
| `labels.csv`, `meta.csv`, `splits/` unchanged | yes: the locked hashes are checked by `run_reuse` and `make_patch`; the split lock is still `576f9795...` |

## Code pushed to NeuroState_V2
- `eccd779`: TUEG Y seizure cut by amendment 2.
  - `seizure_cut`: smoothing, events, threshold table / choice, `Detector`.
  - `process_patient(seizure_fn)`.
  - `package.run_reuse(seizure_fn, extra_info)`, `make_patch` / `apply_patch` / `--apply-patch`.
  - `stage1.detect_recording` uses the amended rule.
  - Tests.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Sent:** `NeuroState_Transfer/package/package_patch_tuegy_2026-12-05.7z.001`, `.002` (`-v2g`).
  - Written by Drive for desktop at 22:29. Total 3,427,142,691 bytes.

  | Part | Bytes | SHA-256 |
  |---|---|---|
  | `package_patch_tuegy_2026-12-05.7z.001` | 2,147,483,648 | `ba4b2235f12120fbfc2e55e1d71acc4dc962ae213d61024233f9808bdef5ccd7` |
  | `package_patch_tuegy_2026-12-05.7z.002` | 1,279,659,043 | `79fabb0170e7255afb59c7fb296fe9128feaf0382af6becca115ec351815c7d1` |

  - 7-Zip reported "Everything is Ok". The archive can't be listed without the password (exit 2), so the names are hidden.
  - **Not checked:** nobody confirmed in the Drive web page that the cloud copy finished (3.4 GB may take a while). Keep PC1 on until Drive shows both parts uploaded.
- **Packing:** `7z a -t7z -mhe=on -mx=1 -v2g -p`. The PC1 user ran it and typed the password.
- **Space:** about 527 GB free on the Drive volume.
- **For receivers (runs B and C need this):**
  1. Check every part against the SHA-256s above.
  2. Extract into an empty folder.
  3. Run `python -m experiments.epilepsy.package --apply-patch <that folder> --to %NS_DATA% --backup <folder in your workspace>` (code `eccd779` or later). It copies the 612 TUEG Y files, `side_variables.csv`, `PACKAGE_INFO.json` and `MANIFEST.sha256` over the package, deletes nothing (`PATCH_DELETED.txt` is empty), and verifies.
  4. The new MANIFEST SHA-256 must be `b0148b498b50...`.
  - PC4 holds only the core package (no `seizure/`), so it runs `--verify --core` afterwards: `apply_patch` reports the missing `seizure/` files as problems there.

## Problems and deviations
- **The commit recorded inside the patch** (`PACKAGE_INFO.json`, `patches[0].code_commit` and the stage `code_commit`) is `faf2ac7`, git HEAD at build time. The code that ran was the `eccd779` code, not yet committed: no line changed between the build and the commit. The windows don't depend on it (295 patients reproduce the old files exactly).
- **PC4 and `--apply-patch`.** On a core-only package, the verify step inside `--apply-patch` lists the missing `seizure/` files. The files are applied correctly anyway; PC4 should check with `--verify --core`.
- **meta.csv** is the locked table and carries no window counts, so no row of it changes. Only `side_variables.csv`, `PACKAGE_INFO.json` and `MANIFEST.sha256` change besides the TUEG Y windows files.

## Questions for the director
1. **The detector is very strict.** The amended rule leaves only 0.95, where TUSZ dev event sensitivity is 0.342. Most real seizures in TUEG Y recordings probably stay in, while the share removed is small (1.1%).
   - This follows the preregistered amendment, so PC1 changed nothing.
   - Should this be listed as a limitation (some ictal EEG may remain in TUEG Y), or checked in a secondary analysis?
2. **Should `--apply-patch` get a `--core` option** for PC4 (owner PC1)? For now PC4 applies the patch and checks with `--verify --core`.

## Next
- `PC1/16_screening_A` (run A, fold 4; 13 jobs).
