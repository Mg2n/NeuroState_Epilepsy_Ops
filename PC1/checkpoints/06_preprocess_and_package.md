# Checkpoint: PC1 / 06_preprocess_and_package

Status: PARTIAL (steps 1-7 done; step 8, the upload, waits for the PC1 user)
Date and time: 2026-11-30 04:46
Machine: PC1 (RTX 5070)
Who ran it: PC1 user, via Claude Code
NeuroState_V2 commit used: e0e68f8 (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: 354fd91 (pulled HEAD before writing: ac7823f)

## What was done
- **Fast folder:** the user approved `C:\NeuroState_Fast\epilepsy\data` (NVMe) as `NS_DATA` for this prompt; it is part of PC1's workspace from now on. The locked `labels.csv`, `meta.csv` and `splits/` were copied there unchanged. All three hashes match checkpoint 04, and 0 of the 26 split files differ from `LOCK.sha256`.
- `package.py --reuse-tables`:
  - checks the locked tables against the checkpoint 04 hashes before and after the build, and stops if any differs or if any unlocked file sits next to them;
  - writes only the windows, `seizure/`, `side_variables.csv`, `PACKAGE_INFO.json` and `MANIFEST.sha256`.
- Added the per-window key `clip_frac` (float16, `windows19/` and `windows10/`) and `side_variables.csv` (pid, duration_min, n_recordings, photic_removed_frac, flat_removed_frac). `meta.csv` is unchanged.
- Tested on the fake package (68 tests pass), pushed, then ran the full build on the real data:
  - M = 14, skip the first 60 s (external sets too), clip at ±800 µV after the band-pass filter, no amplitude rejection, the flat and photic rules;
  - interpolate 1-2 bad electrodes, drop the recording at 3 or more;
  - 10 processes, PC held awake by a helper that changes no settings (released when the build ended).
- Timed seizures ±60 s were cut for `tuep_epi` and `tusz_y` inside the same build. TUEG seizure removal waits for phase 2, as the prompt says.
- Built the stage 1 `seizure/` windows for TUSZ train, dev and eval.
- `package.py --verify` passed on the finished package.
- Stopped before the upload: `NeuroState_Transfer` is not yet confirmed as shared with exactly the five authorized members, and the user must run 7-Zip and type the password.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Data package | `C:\NeuroState_Fast\epilepsy\data` | 43.42 GB, 5,166 files in the manifest | n/a |
| `MANIFEST.sha256` | package root | 5,166 entries | db91187f7ddf |
| `PACKAGE_INFO.json` | package root | 1 | ba31768512af |
| `side_variables.csv` | package root | 2,414 rows | 57fe905a3e6b |
| `windows19/` | package root | 2,094 files, 15.82 GB | listed in manifest |
| `windows10/` | package root | 2,410 files, 8.65 GB | listed in manifest |
| `seizure/` (stage 1) | package root | 631 files, 18.95 GB | listed in manifest |
| `labels.csv`, `meta.csv`, `splits/` | package root (locked copies) | unchanged | e0e27eb5fc06, 6f42157c4992, LOCK 576f979556c2 |
| Build log | `NS_WORKSPACE\epilepsy\work\package_build.log` (local only) | 1 | not committed |

**Full hashes. PC2-PC5 compare against these after unpacking:**
- `MANIFEST.sha256`: `db91187f7ddf090424359025289cff3aaf98ca9efd00a37736a6ce82e6136384`
- `PACKAGE_INFO.json`: `ba31768512af30fba6a4219508b07c779b86e8be8fb1889f4426e17075e0dcd0`

## Numbers that matter
All numbers come from `PACKAGE_INFO.json` (`stats`, `stage1_splits`, `seconds`) unless another file is named. Each window is 4 s, so 15 windows = 1 minute.

**Patients, windows and minutes per patient**
| Group | Patients (meta.csv) | With windows | Windows kept | Minutes per patient min / median / max | Under 14 min |
|---|---|---|---|---|---|
| tuep_epi | 100 | 100 | 21,000 | 14.0 / 14.0 / 14.0 | 0 |
| tuep_ctrl | 99 | 99 | 20,216 | 0.47 / 14.0 / 14.0 | 3 |
| tueg_y | 306 | 306 | 63,915 | 1.6 / 14.0 / 14.0 | 2 |
| tusz_y | 295 | 292 | 60,052 | 0.67 / 14.0 / 14.0 | 20 |
| tuab_train | 1,149 | 1,149 | 240,320 | 0.93 / 14.0 / 14.0 | 35 |
| tuab_eval | 148 | 148 | 30,876 | 7.53 / 14.0 / 14.0 | 4 |
| nigeria | 220 | 219 | 10,967 | 0.47 / 3.47 / 4.4 | 219 (short recordings) |
| guinea_bissau | 97 | 97 | 5,997 | 3.73 / 4.0 / 6.2 | 97 (short recordings) |
| **Diagnosis total** | 2,097 | 2,094 | 436,379 | | 64 |

- In the diagnosis groups, 64 patients with windows are under 14 min, and 3 `tusz_y` patients have no clean window at all: 67 in all, as checkpoint 05 predicted.
- 1 Nigeria patient has no window: its only recording is under 1 min after the 60 s skip.
- External recordings are short (about 4-6 min), so every external patient is under 14 min. This is expected.
- Minutes min/median/max are over patients with windows.

**Windows removed, per group** (removed windows of the windows looked at; reading stops once a patient reaches 14 min)
| Group | Windows looked at | Start skip | Flat | Photic | Seizure cut ±60 s | Share of samples clipped at ±800 µV |
|---|---|---|---|---|---|---|
| tuep_epi | 34,804 | 1,890 (5.4%) | 25 (0.07%) | 3,158 (9.1%) | 754 (2.2%) | 0.0034% |
| tuep_ctrl | 34,266 | 1,845 (5.4%) | 2,810 (8.2%) | 3,029 (8.8%) | 0 | 0.010% |
| tueg_y | 145,920 | 5,910 (4.1%) | 7,046 (4.8%) | 7,288 (5.0%) | not cut (phase 2) | 0.167% |
| tusz_y | 114,399 | 8,130 (7.1%) | 1,332 (1.2%) | 7,610 (6.7%) | 15,186 (13.3%) | 0.152% |
| tuab_train | 382,521 | 17,280 (4.5%) | 793 (0.2%) | 60,265 (15.8%) | 0 | 0.0088% |
| tuab_eval | 49,111 | 2,220 (4.5%) | 180 (0.4%) | 7,762 (15.8%) | 0 | 0.0051% |
| nigeria | 14,260 | 3,285 (23.0%) | 8 (0.06%) | 0 | 0 | 0.0098% |
| guinea_bissau | 7,479 | 1,455 (19.5%) | 27 (0.4%) | 0 | 0 | 0.058% |
| **Diagnosis total** | 761,021 | 37,275 | 12,186 | 89,112 | 15,940 | 0.061% |

- Amplitude rejection is off, so 0 windows were removed for amplitude in every group.
- Photic: TUAB normals lose about 16% of windows to the photic rule, the TUEP groups 9%, `tueg_y` and `tusz_y` 5-7%. Of TUAB's recordings, 1,131 of 1,152 read (train) and 148 of 148 (eval) have a photic channel.
- Clipping is again higher in `tueg_y` and `tusz_y` (0.15-0.17%) than in the other groups (at most 0.06%). It is lower than in checkpoint 05 (0.26-0.42%), because only the first 14 clean minutes are read now, not up to 62.

**Recordings: interpolated and dropped, per group**
| Group | Recordings read / used | Dropped: under 1 min | Dropped: 3+ missing electrodes or other | With interpolated electrodes (electrodes) |
|---|---|---|---|---|
| tuep_epi | 126 / 124 | 4 | 0 | 0 |
| tuep_ctrl | 123 / 117 | 15 | 0 | 0 |
| tueg_y | 394 / 387 | 154 | 0 | 0 |
| tusz_y | 542 / 483 | 25 | 0 | 4 (5) |
| tuab_train | 1,152 / 1,152 | 0 | 0 | 0 |
| tuab_eval | 148 / 148 | 0 | 0 | 0 |
| nigeria | 219 / 219 | 1 | 0 | 0 |
| guinea_bissau | 97 / 97 | 0 | 0 | 0 |

- "Dropped: under 1 min" recordings are skipped before reading, so they are not in "read". "Read" minus "used" is recordings that were read but gave no clean window (for example all flat, photic or seizure).
- The skip counters for missing electrodes, too many missing electrodes, too few electrodes and read errors are 0 in every group.

**Stage 1 (TUSZ), `seizure/`**
| Split | Patients (split file) | With windows | Windows | Seizure | Background |
|---|---|---|---|---|---|
| tusz_train | 541 | 540 | 609,794 | 24,544 | 585,250 |
| tusz_dev | 47 | 47 | 333,452 | 5,851 | 327,601 |
| tusz_eval | 43 | 43 | 102,150 | 5,699 | 96,451 |
| **Total** | 631 | 630 | 1,045,396 | 36,094 | 1,009,302 |

- The patient counts match `splits/tusz_train.csv`, `tusz_dev.csv` and `tusz_eval.csv` row for row (541 / 47 / 43).
- Also removed from stage 1: 96,585 start-skip windows, 14,859 flat windows, and 1,960 ambiguous windows (overlapping a seizure edge by less than half).
- 609 recordings were skipped (too short or unusable), and 0.28% of samples were clipped at ±800 µV.
- Stage 1 is all-recording (no minute cap), so it is 18.95 GB of the 43.42 GB.

**Time**
- Preprocessing: 4,577 s, about 76 min (diagnosis and external 2,040 s, stage 1 2,481 s; from `seconds`).
- The whole run, including the manifest: 77.6 min.
- Verify: 98 s.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (aggregate counts only; no patient codes, no per-patient values, no emails) |
| Tests (`pytest experiments/epilepsy/tests -q`) | 68 passed, 0 failed |
| Locked tables in the fast folder vs checkpoint 04 | labels, meta and LOCK hashes match; 0 / 26 split files differ |
| Locked tables after the build | unchanged (checked by `--reuse-tables` at the end) |
| `package.py --verify C:\NeuroState_Fast\epilepsy\data` | verify OK: 5,166 files match `MANIFEST.sha256` |
| Labelled patients without any recording | 0 |
| Stage 1 patients vs split files | 541 / 47 / 43, matching |
| `side_variables.csv` rows | 2,414 (2,097 diagnosis + 317 external) |

## Code pushed to NeuroState_V2
- `e0e68f8`: `package --reuse-tables`, `clip_frac` per window, `side_variables.csv` (PC1/06); `fake_data.py` and the tests updated to match.

## Transferred (shared Drive, `shared/TRANSFER.md`)
None yet. Step 8 waits for two things:
1. The PC1 user confirms that `NeuroState_Transfer` is shared with exactly the five authorized members' accounts. Today it is shared with no one.
2. The user runs the 7-Zip command for `package_core_<date>.7z` and `package_stage1_<date>.7z` and types the password.

## Problems and deviations
- **Fast folder:** the package lives in `C:\NeuroState_Fast\epilepsy\data`, not in `PC1/CLAUDE.md`'s `NS_DATA` on G:, as step 1 allows. The user approved it.
- **Seizure cut:** it ran inside `package.py`, using the timed intervals and the `seizure_margin_s` = 60 setting, not as a separate `seizure_cut.py` run.
  - The removed windows are counted (754 for `tuep_epi`, 15,186 for `tusz_y`).
  - The number of patients touched (16 / 104 expected) is not counted separately in `PACKAGE_INFO.json`, so it was not re-checked here.
- **`code_commit` is "unknown" in `PACKAGE_INFO.json`.** git is not on PATH for the build process, so it could not read the commit.
  - The commit used is `e0e68f8` (recorded here).
  - The file was not edited afterwards, because it is hashed in the manifest.
- The stay-awake request could not be confirmed with `powercfg /requests`, which needs admin. I checked instead that the helper process ran for the whole build and released the hold at the end.

## Questions for the director
1. **`meta.csv` window counts stay empty.** `meta.csv` is locked, so its `n_windows` and `minutes` columns stay empty.
   - `PACKAGE_INFO.json` (`meta_note`) says a patient's window count is the length of `start_s` in its windows file.
   - Code on other PCs that reads `n_windows` from `meta.csv` must use that instead.
   - Should `INTERFACES.md` say so?
2. **New key `clip_frac`.** Every `windows19/` and `windows10/` file now has a fourth key, `clip_frac`, as decided on 30 Nov.
   - Code on PC2-PC5 that asserts the exact key set `{x, x_ms, start_s}` will fail.
   - Please flag this to them, or confirm that `INTERFACES.md` already covers it.
3. **External sets under 14 min.** Every Nigeria and Guinea-Bissau patient has under 14 min (median 3.5 and 4.0 min), because their recordings are short. Any comparison with the TUH groups must allow for that.
4. **Clipping in `tueg_y` and `tusz_y`.** These two groups are still clipped more (0.15-0.17% of samples, against at most 0.06% elsewhere). Is that acceptable as is, or should `clip_frac` be used as a covariate or filter in phase 3?

## Next
- Prompt 06, step 8 (the upload), as soon as the PC1 user confirms the Drive folder is shared with exactly the five authorized members. The user will run 7-Zip and type the password.
- Then `07_raw_upload`.
