# Checkpoint: PC1 / 04_split_files.md

Status: DONE
Date and time: 2026-11-28 22:18 (local)
Machine: PC1 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC1 user, via Claude Code
NeuroState_V2 commit used: a8a32e451d5948ed961b8d77523216e74c0a11e1 (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: ecc1a43

## What was done
- **Code (`a8a32e4`).**
  - **`labels.py`:** a normal-EEG patient with a seizure annotation (`.csv_bi`) in any of its TUSZ files is now a counted conflict, listed in the local `label_conflicts.csv`. It leaves the normal-EEG group but keeps its TUSZ files for stage 1, as group `tusz_seiz`, under the usual TUSZ split rules (decision 28 Nov). A patient with any other conflict as well is still excluded from everything.
  - **`splits.py`:**
    - `EXPECT` holds the accepted numbers below. It accepts per-fold lists, so T1 controls can be 19-20.
    - `check()` reads `label_conflicts.csv` and fails if a conflict patient is in any list. The one stage-1-only patient may appear only in the TUSZ stage 1 lists.
    - T2 / T3 / T4 are now also checked against `tusz_eval`.
    - `write()` refuses to write into a `splits/` folder that has `LOCK.sha256`.
  - Tests added for all of this: 56 pass.
- **Which group the patient is in.** It is in **TUAB train**, and its TUSZ files are in TUSZ train. So:
  - tuab_train goes from 1,150 to 1,149 and run C from 1,728 to 1,727.
  - Stage 1 is unchanged: the patient was already in TUSZ train, now as `tusz_seiz` instead of `tuab_train`.
- **Labels rebuilt.** Rebuilt `labels.csv` / `meta.csv` in `NS_DATA` with `a8a32e4` (45 s).
- **Split files written** with `splits.py --expect`: all assertions passed, **0 mismatches**.
- **Leak checks re-run independently** from the files on disk, with a local script (`NS_WORKSPACE\epilepsy\qc\split_checks.py`, aggregates only): all zero.
- **Compared with dry run 02,** then deleted `dryrun_01` and `dryrun_02`. The PC1 user confirmed the deletion first.
- **Locked:** wrote `splits/LOCK.sha256` and made all 26 split files, `LOCK.sha256`, `labels.csv` and `meta.csv` read-only.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 |
|---|---|---|---|
| `labels.csv` | `NS_DATA` (local, read-only) | 71,888 B, 2,414 patients | e0e27eb5fc0682a57bab864d308e8c41f52bae808a72bd0743c7b78fba5692d2 |
| `meta.csv` | `NS_DATA` (local, read-only) | 152,456 B, 2,757 patients (2,414 + 343 stage-1-only) | 6f42157c4992b405f25445bbce7c1888886adfffb05b7b73b0d62425512c0aa6 |
| `splits/` | `NS_DATA\splits` (local, read-only) | 26 CSV + `LOCK.sha256` | see below |
| `splits/LOCK.sha256` | `NS_DATA\splits` | 2,109 B, 26 lines (`<sha256>  <file>`) | 576f979556c24cf2554b748569f7970df2ae692bf5f3563e8e5efd1b91ae08d9 |
| `cohort.csv`, `recordings.csv`, `label_conflicts.csv` | `NS_WORKSPACE\epilepsy\work` (local) | - | - |

## Numbers that matter

**What changed in the label tables** (compared with checkpoint 03; the dry run 02 copies had exactly the checkpoint 03 hashes `063c2eb8…` / `c318c841…`):

| | Checkpoint 03 | Now | Change |
|---|---|---|---|
| tuab_train patients / recordings | 1,150 / 1,257 | **1,149 / 1,256** | -1 patient (the normal EEG with a TUSZ seizure annotation; it had 1 TUAB recording) |
| tusz_seiz (stage 1 only) | 342 | **343** | +1, the same patient |
| `labels.csv` rows | 2,415 (normal_eeg 1,298) | **2,414 (normal_eeg 1,297)** | 1 row removed, nothing else changed |
| `meta.csv` rows | 2,757 | 2,757 | 1 row changed (that patient's group); nothing else changed |
| Conflicts | 2 patients | **3 patients** (tuep_ctrl 1, tuab_train 2) | 2 excluded from everything; 1 kept for stage 1 only |
| Stage 1 train / dev / eval | 541 / 47 / 43 | 541 / 47 / 43 | none (the patient was already in TUSZ train) |

- **The one TUEP control in TUSZ** has no TUSZ seizure annotation, so nothing changes there.
- **The four conflict issues:**
  - Epilepsy = Y in TUEP v00r: 1;
  - Epilepsy = Y in TUSZ v06r: 1 (the same TUEP control);
  - TUEG v19 free text mentions epilepsy: 1;
  - normal EEG with a TUSZ seizure annotation: 1.

**Count table** (from the split files; `--expect` printed 0 mismatches):

| Item | Count |
|---|---|
| tuep_epi / tuep_ctrl | 100 / 99 |
| tueg_y / tusz_y | 306 / 295 |
| tuab_train / tuab_eval | 1,149 / 148 |
| T1 test per fold: epilepsy (min / max) | 20 / 20 |
| T1 test per fold: control (min / max) | 19 / 20 |
| T1 training per fold, without validation (min / max) | 135 / 136 |
| T1 validation per fold (min / max) | 24 / 24 (12 epilepsy) |
| T3 TUEP patients inside a fold's test set (min / max) | 2 / 8 (29 in total, each tested in its own fold) |
| T2 | 148 |
| T3 held-out | 23 (TUEG Y 1 + TUSZ Y 22) |
| T3 TUEP | 29 |
| run_B_extra | 578 (TUSZ Y 273 + TUEG Y 305) |
| run_C_extra | 1,727 (run B 578 + TUAB train 1,149) |
| TUSZ stage 1 train / dev / eval | 541 / 47 / 43 |
| T4 Nigeria epilepsy / control | 128 / 92 |
| T4 Guinea-Bissau epilepsy / control | 51 / 46 |

The T1 numbers cover 3 repeats x 5 folds = 15 folds.

**Leak checks.** Re-run from the files on disk; every one printed 0.

| Check | Result |
|---|---|
| T1 test patients in their fold's training lists (other folds, run B / C, stage 1) or validation list, 15 folds | 0 |
| T2 patients in any training / validation / stage 1 list | 0 |
| T3 held-out patients in any training / validation / stage 1 list | 0 |
| T4 patients in any training / validation / stage 1 list | 0 |
| TUEP patients in TUSZ stage 1 | 0 |
| Fully excluded conflict patients in `labels.csv`, `meta.csv` or any split file | 0 |
| Stage-1-only conflict patient in `labels.csv` or any non-stage-1 split file | 0 (it is in `tusz_train` only, as decided) |
| Patients in two TUSZ splits | 0 |
| Patients in two label groups | 0 |

**Comparison with dry run 02.** Rows in one file but not the other:
- **25 of 26 split files** are identical.
- **`run_C_extra`:** 1 row in the dry run only, none new. That row is the patient moved to stage 1 only.
- **`labels.csv`:** 1 row in the dry run only, the same patient.
- **`meta.csv`:** 1 row differs, that patient's group.
- **Dry-run folders:** both deleted after the comparison. `dryrun_01` and `dryrun_02` held 31 files each, and neither folder exists now.

**SHA-256 of every split file.** This is also the content of `LOCK.sha256`.

| File | SHA-256 |
|---|---|
| run_B_extra.csv | e997d83132fa13487c6845f328d650a6b20de695fd75f9a8774c708a2b805e5e |
| run_C_extra.csv | 0c403bb638b82be2d97b80206a685495999c14a42bf5ba72bfbd90ffdadc463e |
| t1_r0.csv | 1fbe90fdb40418fe91b17411b853bb12984f6fcc01a849e98b6c2292cba37e6e |
| t1_r0_f0_val.csv | 6fe5760f2c9257525f1faea1e5e20b3109895e4f10bf5128d110fca75ac25df4 |
| t1_r0_f1_val.csv | b0fedeede16232110fa0ff862fdf78d057a439ffdf2519ebc576dc4bdf3aacb9 |
| t1_r0_f2_val.csv | 331c74b758ccc27183a2198bac480c29fc3ed180198573a9c0f072fa6018e277 |
| t1_r0_f3_val.csv | 516922031d0e3ce31417bf7b5d708bfe7a904bbaf4acbcc3591f6688aa7206e8 |
| t1_r0_f4_val.csv | 750aa8acf15bc139f72966ddfcb96c655089d3d1a7b006c05add0031b52746c5 |
| t1_r1.csv | c651bbee5270f64fb439c7b275cd6c73097f1796e63390d8633f850ca94a63fc |
| t1_r1_f0_val.csv | a0c112e2cb75c62d9db912d53b8e721960b7375975a9cd09e17585ae4ef4177d |
| t1_r1_f1_val.csv | 98b0879dae796fda188afda06e33c0d0c7e8ad6d1ea61f4f9d8327b293df598b |
| t1_r1_f2_val.csv | e8daff6886392cc4697181730d1660058d939130b04eb107390e739b5ab90794 |
| t1_r1_f3_val.csv | 1a29a9ac89d75c7fe41f9ecfa400b23396f8b38c7bfcee373c954b0c9345a5cb |
| t1_r1_f4_val.csv | baf13c01382b295d1386a7bb28e524fe984981bd7b827c9943daa38adc906118 |
| t1_r2.csv | 16cc77d08b0cd0d19a927e89d3412d51596fa72e9c15e75c3e3a19b911abfcad |
| t1_r2_f0_val.csv | 87a7c7b39fe3ff5631492338af254c95d396df640a25a85d81ef7eeb2f2b7144 |
| t1_r2_f1_val.csv | c2d91a7371d6d2e443531304f05b5e5741459a52f2a4eb0ab56004aba230d011 |
| t1_r2_f2_val.csv | f0ec8874aa62af1b2817a91b6824ce2f9a5fd001d49944187e8879a9b1bdb905 |
| t1_r2_f3_val.csv | de7b52ce05f71552e2995897c2362c4d721197c0b01bdab60e9b9cdbbd54b661 |
| t1_r2_f4_val.csv | d47d7418fa7ba53679c81f757f356d611e2072da8cf92f32b837a2137ddb77bb |
| t2.csv | 3dd19feb0a17e20c223fc9c37b20b7b6d2875fbca9bdb908b8d4c392f8b0b55a |
| t3_heldout.csv | f157a41cdbe111bd4aa0e86635ba3695bc4a5a9a38aeeb0bc8febda32ba910b3 |
| t3_tuep.csv | 62e0f1a7dfb17eb5e474dac0dfc9ec65d67dcd6811b9df2ac1caf2e586a38bdc |
| tusz_dev.csv | 804510e330f28551d225e93291a735cabec7b2dbaef6490bb2cfe227ea807525 |
| tusz_eval.csv | ee70fc272c0fdaecb66c4c4ed6f7fbcac1e2c30de614107ebfd6189a973d0466 |
| tusz_train.csv | a2eab4f1d738628e1e906ec1e47d6a75ba4ef6f7ea0d78d376c6b7263a565c18 |
| **LOCK.sha256** | **576f979556c24cf2554b748569f7970df2ae692bf5f3563e8e5efd1b91ae08d9** |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC1/` text files; patient-code pattern search printed nothing; no per-patient table |
| Privacy check on the NeuroState_V2 commit `a8a32e4` | passed: pattern search on the staged diff printed nothing |
| Tests (`python -m pytest experiments/epilepsy/tests -q`) at `a8a32e4` | 56 passed, 0 failed (30 s) |
| `splits.py --expect` on the real labels (conflict check on, 3 patients) | all assertions passed; 0 mismatches |
| Independent leak checks (table above) | all 0 |
| Read-only flags | all 26 split files, `LOCK.sha256`, `labels.csv`, `meta.csv`: read-only (0 files writable) |

## Code pushed to NeuroState_V2
- `a8a32e4` epilepsy: normal EEG with a TUSZ seizure annotation is a conflict; accepted EXPECT; conflict leak check

## Handed over on the SSD / Drive
none

## Problems and deviations
- **The read-only lock is the Windows file attribute.** It stops accidental overwrites, and `splits.py` also refuses to write while `LOCK.sha256` exists. It does not stop a deliberate change, so prompt 05's `--reuse-tables` check against these hashes is the real guard.
- **`tusz_eval` was not in `check()`'s training lists before.** The T2 / T3 / T4 checks now include it. `make_splits` already kept test patients out of `tusz_eval`, so nothing moved.

## Questions for the director
none

## Next
PC1 / `05_preprocess_and_package`. It is released, and its only dependency is this checkpoint. The upload in its step 8 still needs the `shared/DECISIONS.md` entries on the PC2-PC4 data-use agreements and the folder sharing.
