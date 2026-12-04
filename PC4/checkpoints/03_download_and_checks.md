# Checkpoint: PC4 / 03_download_and_checks.md

Status: DONE
Date and time: 2026-12-05 02:15, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: `cc707d8` (branch `claude/zealous-hawking-8ht0u0`)
Ops repo commit at start: `3595196`

## What was done
- **Dependencies:** PC1/07 is DONE. PC4/02 is DONE. PC2's and PC3's code is on the branch (tip `ffc58da` at start).
- **Space:** D: had 139.8 GB free (step 1 needs 60 GB).
- **Download:** the PC4 user downloaded the 11 `package_core_2026-12-01.7z.*` parts by browser into `NS_WORKSPACE\epilepsy\transfer_in\package`. Google Drive for desktop was not used.
  - All 11 SHA-256 values equal PC1/07's list.
  - The total, 22,681,483,685 bytes, is also equal.
- **Unpack:** the PC4 user ran 7-Zip in a terminal and typed the password; Claude never saw it.
  - 7-Zip reported "Everything is Ok": 4,536 files, 26,275,535,374 bytes, into `NS_DATA` (`NS_WORKSPACE\epilepsy\data`).
- **Verify:** `package.py --verify NS_DATA --core` reported 4,535 files matching `MANIFEST.sha256` (631 `seizure/` entries skipped).
  - `MANIFEST.sha256` = `db91187f7ddf...` and `PACKAGE_INFO.json` = `ba31768512af...`, the same as PC1 checkpoint 06.
  - `NS_DATA` was made read-only: all 4,536 files; a test write was refused.
- **Step 3 / 3a:**
  - No backup folders: Google Drive for desktop is not running on PC4, so it has no backup folders.
  - **Git on the PATH:** with the PC4 user's OK, GitHub Desktop's bundled `git\cmd` folder was appended to the user PATH. Python's `shutil.which("git")` finds it (git 2.47.3).
  - **Rule 19:** the PC4 user confirmed *Prefer No Sysmem Fallback* and sleep Never.
  - **Model fingerprints:** all six models match PC1/11 exactly (table below).
  - The map check was not run here, as the prompt says.
- **Two bug fixes in PC4's own check code** (each with a test):
  - the side-variable model now also uses `side_variables.csv` and the mean `clip_frac`, as step 4 asks;
  - the dataset detector now drops and counts patients without a windows file (it stopped on one at first).
- **Checks and Level 0:**
  - The side-variable model ran on runs A, B and C (3 repeats × 5 folds).
  - The dataset detector ran on 3 pairs.
  - Level 0 run A ran spectral LR and GBM on repeat 0, all 5 folds (10 jobs). Microstates + LR waits for the study template.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Core package | `NS_DATA` (read-only) | 4,536 files, 26.28 GB | MANIFEST `db91187f7ddf` |
| Side-variable check | `NS_RESULTS\checks\side_variables_2026-12-05_0147\` (summary.json; oof never in git) | 3 runs × 3 repeats | - |
| Dataset detector | `NS_RESULTS\checks\dataset_detector_2026-12-05_0159\` | 3 pairs | - |
| Level 0 run A | `NS_RESULTS\l0_spectral_{lr,gbm}_A_r0_f{0-4}\` | 10 jobs | - |
| Spectral feature cache | `NS_RESULTS\features\` | 5 files, 32.5 MB | - |
| Check tables | ops `PC4/shortcut_checks/RESULTS.md` | aggregate | - |

## Numbers that matter
**Model fingerprints.** Source: a fingerprint script run on PC4, with torch 2.14.1+cu130.
- Recipe: `shared/DECISIONS.md`, 4 Dec. Models were built with `build_model(name, dropout=0.5)`; LaBraM with `pretrained=False, in_uv=1.0, amp=False`.

| Model | Parameters | State-dict entries | SHA-256 | vs PC1/11 |
|---|---|---|---|---|
| eegnet | 1,922 | 21 | `718f67b6f9f11e47...` | same |
| deep4 | 275,802 | 28 | `78e82fc855c966ef...` | same |
| shallow | 33,762 | 10 | `038f7f5cdd668333...` | same |
| hybrid | 8,370 | 36 | `850fea519e12529c...` | same |
| seqcnn | 6,450 | 17 | `7579cea0adbf336f...` | same |
| labram | 5,820,338 | 223 | `dae5e8cf6287549b...` | same |

**Side-variable model** (no EEG), epilepsy vs control, pooled T1 out-of-fold. 100 epilepsy and 99 control patients per repeat. AUC [95% CI]; source: summary.json above.

| Run | r0 | r1 | r2 | Mean |
|---|---|---|---|---|
| A | 0.755 [0.687, 0.818] | 0.753 [0.680, 0.817] | 0.761 [0.692, 0.823] | **0.756** |
| B | 0.708 [0.636, 0.775] | 0.751 [0.681, 0.818] | 0.715 [0.644, 0.782] | **0.725** |
| C | 0.709 [0.637, 0.777] | 0.708 [0.633, 0.777] | 0.709 [0.631, 0.780] | **0.709** |

**Dataset detector** (spectral features, patient-level 5-fold CV; T2 and T3 left out). Source: summary.json above.

| Pair | Patients | AUC [95% CI] |
|---|---|---|
| TUEG Y vs TUEP epilepsy | 305 / 100 | 0.561 [0.495, 0.624] |
| TUSZ Y vs TUEP epilepsy | 270 / 100 (3 without windows dropped) | 0.596 [0.527, 0.660] |
| TUAB normals (train) vs TUEP controls | 1,149 / 99 | **0.833 [0.790, 0.875]** |

**Level 0 run A** (repeat 0, folds 0-4). All 10 jobs finished; **no scores were read** (rule 14a). Run times are from each `results.json` (`minutes`, `feature_seconds`):
- `spectral_lr` fold 0: 19.1 s. This includes 16.8 s of spectral features for the T2 / T3 patients that the detector had not cached.
- The other 9 jobs took 0.3-0.5 s each.
- Total 28 s.
- The CPU feature step runs at about 12 patients/s on this hard disk: the detector run took 154 s for 1,923 patients, most of them uncached.
- A completeness-only merge (`merge.py` without `--scores`) on the 10 jobs gave 10 / 10 finished and **0 problems** (lock, machine, commit, labels).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (only PC4 text files staged; pattern: no hits) |
| Privacy pattern on the NeuroState_V2 diff `ffc58da..cc707d8` | 0 hits |
| Part hashes vs PC1/07 | 11 / 11 equal |
| `package.py --verify --core` | OK, 4,535 files |
| MANIFEST / PACKAGE_INFO vs PC1/06 | equal |
| `NS_DATA` read-only | 4,536 / 4,536 files; test write refused |
| Git on the PATH from Python | found (`git version 2.47.3.windows.1`) |
| `NS_CKPT` holds no `s1_*.pt` it didn't make | 0 files |
| Tests `test_checks.py` (2 new tests; pytest with `--basetemp` in the workspace, `NS_RESULTS` / `NS_CKPT` / `NS_DATA` unset) | 5 passed |
| Completeness merge of Level 0 run A | 10 / 10, 0 problems |

## Code pushed to NeuroState_V2
- `04f7239` The side-variable check also uses `side_variables.csv` (raw duration, recordings, photic / flat shares) and each patient's mean `clip_frac`; test.
- `cc707d8` The dataset detector drops and counts patients without a windows file, as `jobs.assemble` does; test.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- Received `package_core_2026-12-01.7z.001`-`.011` from `NeuroState_Transfer/package/`, downloaded by browser by the PC4 user on 5 Dec.
- All 11 SHA-256 values equal PC1/07, and the unpack, verify and hash comparison passed.
- The local parts (22.7 GB) are still in `NS_WORKSPACE\epilepsy\transfer_in\package`. They will be deleted once the PC4 user gives the OK (DECISIONS 4 Dec, item 9).

## Problems and deviations
- **Google Drive for desktop was not used.** The PC4 user downloaded the parts by browser instead, so step 3 (no backup folders) is met because Drive isn't running. The part hashes were checked as usual.
- **`side_variables.py` did not use `side_variables.csv` or `clip_frac`** before this prompt, contrary to step 4 and the 30 Nov decision. This was fixed before the real run (`04f7239`), so all reported numbers use the full input list.
- **The dataset detector stopped on a TUSZ Y patient with no windows file** (one of the 3 known since PC3/02). It was fixed to drop and count them (`cc707d8`) and then rerun. The first, failed run wrote no output.
- **The git PATH entry contains GitHub Desktop's version folder** (`app-3.5.3`). A GitHub Desktop update will move it, and the PATH entry must then be updated. Git for Windows would avoid this.
- The terminal tool's first 7-Zip start was cancelled at the password prompt before any file was written. The PC4 user then ran the same command and typed the password.

## Questions for the director
- **TUAB normals vs TUEP controls is 0.83 on spectral features alone.** Run C uses TUAB normals as negatives, and T2 is TUAB eval normals. So a run C model may learn "TUAB-style recording = negative", which flatters run C's T2 false-alarm share without being about epilepsy. Should T2 for run C carry a caveat in the report? Should the run C vs B comparison be read only on T1, which has TUEP controls only?
- **Side variables alone reach AUC 0.76 (run A), mainly from raw recording duration** (AUC 0.78 alone) and the number of recordings. Do you want this baseline as a row in the results table, so every EEG model is read against it?

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for:
  - the study template (PC1/12) and the code switch, before microstates + LR;
  - the release of the screening merge (rule 14a);
  - its phase 2 prompts.
- Open: the OK to delete the 22.7 GB of local archive parts.
