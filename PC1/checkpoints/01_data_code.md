# Checkpoint: PC1 / 01_data_code.md

Status: DONE
Date and time: 2026-11-28 17:21 (local)
Machine: PC1 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC1 user, via Claude Code
NeuroState_V2 commit used: de7fd2c1108481e0be773c275fd49d12a60eebe7 (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: b0967c2

## What was done
- Wrote `labels.py`, `splits.py`, `preprocess.py`, `seizure_cut.py` and `package.py` in `experiments/epilepsy/`. They reuse the 24 Nov cleaning thresholds, the data-report readers (TUAB listing, metadata sheets, EDF header) and the Emotiv column layout.
- Wrote 40 new tests: synthetic EDF and Emotiv files, a fake drive with metadata workbooks, the fake package, and injected leaks. 50 tests pass in total, including the 10 from prompt 00.
- **Dry run of `labels.py` + `splits.py --expect` on the real drive.** This was a code check, written to a local scratch folder (`epilepsy\dryrun_01`) and not to `NS_DATA`. The package itself is still prompts 02-04. Counts are below.
- **Checked real data by eye:** 2 patients from each of the five sources, with before/after plots kept local in `NS_WORKSPACE\epilepsy\qc\`. This found two problems with the flat-channel check, now fixed and covered by tests (see deviations).
- Timed the preprocessing on those 10 patients and on 5 full TUSZ recordings.
- Changed `fake_data.py` so its 10-channel copy uses the same reference as `preprocess.py` (question 6).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `labels.py` | NeuroState_V2 `experiments/epilepsy/` | 19,197 B | 24afd4926408 |
| `splits.py` | NeuroState_V2 `experiments/epilepsy/` | 9,488 B | 9621b049f898 |
| `preprocess.py` | NeuroState_V2 `experiments/epilepsy/` | 15,546 B | c878793022a7 |
| `seizure_cut.py` | NeuroState_V2 `experiments/epilepsy/` | 6,142 B | 5bb3305171c5 |
| `package.py` | NeuroState_V2 `experiments/epilepsy/` | 13,061 B | 7e321312537c |
| tests: `conftest.py`, `_fakes.py`, `test_preprocess.py`, `test_labels.py`, `test_splits.py`, `test_package.py` | NeuroState_V2 `experiments/epilepsy/tests/` | 6 files | - |
| Dry-run label tables, splits, cohort, recordings list, conflicts | `NS_WORKSPACE\epilepsy\dryrun_01\` (local, patient codes, never in git) | - | - |
| Eye-check plots, summary, timing, script | `NS_WORKSPACE\epilepsy\qc\` (local, never in git) | 10 plots | - |

## Numbers that matter

**Dry run on the real drive.** From `labels.py` and `splits.py --expect`, counted in `dryrun_01\work\cohort.csv` and `dryrun_01\pkg\splits\`; 57 s for labels including about 2,600 EDF headers.

| Group | Patients | Recordings | Plan |
|---|---|---|---|
| tuep_epi | 100 | 2,244 | 100 |
| tuep_ctrl | 100 | 564 | 100 |
| tueg_y | 306 | 4,660 | 306 |
| tusz_y | 295 | 4,178 | 295 |
| tuab_train | 1,151 | 1,258 | 1,151 |
| tuab_eval | 148 | 150 | 148 |
| tusz_seiz (stage 1 only) | 342 | (7,588 TUSZ files in stage 1, all groups) | - |
| nigeria | 220 (128 epilepsy / 92 control) | 220 | 225 (128 / 97) |
| guinea_bissau | 97 (51 / 46) | 97 | 97 (51 / 46) |

Splits:

| Split | Found | Plan |
|---|---|---|
| T1 test patients per fold | 20 + 20 in every fold, all 3 repeats | 20 + 20 |
| Validation patients per fold | 24 | 15% |
| T2 | 148 | 148 |
| T3 held-out | 23 (1 TUEG Y, 22 TUSZ Y) | 23 (1, 22) |
| T3 TUEP | 29 | 29 |
| run_B_extra | 578 (273 TUSZ Y + 305 TUEG Y) | 578 (273 + 305) |
| run_C_extra | 1,729 (+ 1,151 TUAB train) | 1,729 |
| tusz_train / dev / eval | 542 / 47 / 43 | 562 / 50 / 43 |

`--expect` reported 3 mismatches, all explained in questions 1 and 2: tusz_train, tusz_dev, and the Nigeria controls.

Other checks from the dry run:
- 0 patients in two TUSZ splits.
- 0 TUSZ Y patients also in TUEG Y.
- 14 TUSZ Y patients in TUEP, who stay in their TUEP group.
- 0 TUAB-manifest patients already in another group.
- 0 patients without recordings.
- **Label conflicts flagged: 1 patient, a TUEP control.** That patient is marked Epilepsy = Y in both TUEP `metadata_v00r` and TUSZ `metadata_v06r`, so it shows up as 2 flags (question 3).

**Eye check.** From `qc\eye_check_summary.csv`, run with `--minutes 5 --missing drop` for this check only.

| Source | Patient 1 | Patient 2 |
|---|---|---|
| TUEP epilepsy | OK, 75 windows | OK, 75 |
| TUEP control | OK, 75 | OK, 75 (2 recordings) |
| TUEG Y | OK, 75 (2 recordings) | OK, 75 |
| TUSZ Y | OK, 75 (file at 1,000 Hz, resampled) | 0 windows: electrode F4 flat for the whole recording, correctly rejected (question 5) |
| TUAB normal | OK, 75 | OK, 75 |

What the plots showed:
- **Channel order is right.** The alpha rhythm is strongest at O1/O2/T5/T6, and eye blinks show at FP1/FP2.
- **No flat or exploding channels remain.**
- **Amplitudes look sensible.** Window peak-to-peak median 20-51 µV per patient, maximum below 150 µV, lowest channel SD at least 1.5 µV.
- **x and x_ms are the same 4 seconds in different bands.**
- **Some artefacts stay.** Small eye movements and muscle bursts under 150 µV remain, because the plan has no artefact removal beyond amplitude.

Windows dropped for amplitude: 0 to 39 of 225-292 per recording, about 3-15%.

**Timing.** From `qc\timing.json`.

| Item | Measured |
|---|---|
| `preprocess.py`, diagnosis windows (5 min per patient) | 0.43 s per recording read, 0.51 s per patient (10 patients, 12 recordings) |
| Stage 1 windows, whole TUSZ recordings | 1.4 s per recording-hour (5 recordings) |

Estimate for the whole package at 10 processes:
- **CPU time:** about 2,620 diagnosis patients x 0.5 s ≈ 22 CPU-minutes, plus 7,588 TUSZ recordings for stage 1. Those are 79 GB on disk, roughly 1,300 hours (my estimate from the file size), so about 30 CPU-minutes.
- **The G: hard disk sets the pace, not the CPU.** It reads about 79 GB for stage 1 plus up to about 40 GB for the diagnosis windows.
- **Estimate: 20-40 minutes for the whole package.**
- **Disk space:** about 12 GB of windows and about 23 GB of stage 1 windows (uncompressed float16). G: has 160 GB free.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC1/` text files; patient-code pattern search printed nothing; no per-patient table |
| Privacy check on the 4 NeuroState_V2 commits | passed: 13 code/test files; pattern search over the whole diff `8c6824e..de7fd2c` printed nothing; test patient codes are generated at run time |
| Tests (`python -m pytest experiments/epilepsy/tests -q`) at `de7fd2c` | 50 passed, 0 failed (26 s) |
| Channel mapping incl. `-LE` and `-REF` files and extra channels (EKG1, T1, PHOTIC) | test passes; output order checked by frequency tags |
| Window shapes and dtypes; minute cap across recordings; recordings under 1 minute skipped | tests pass |
| Missing electrode: drop vs interpolate | tests pass |
| Flat electrode (caught before the average reference), zero-padded start, all-electrodes-same stretch | tests pass |
| Seizure cut ± 60 s before the minute cap; stage 1 labels | tests pass |
| Split leaks injected (T1 in validation, T1 in run B, T2 in run C, T3 in TUSZ train, T4 in run C, patient in two groups) | every one caught (LeakError) |
| Manifest verify: one changed byte, missing file, extra file, no manifest | every one caught |
| End-to-end `package.run` on synthetic EDFs, then `--verify` | passes |
| Eye check, 5 sources x 2 patients | OK (one patient with a flat electrode correctly yields 0 windows) |

## Code pushed to NeuroState_V2
- `b91a40b` epilepsy: preprocessing and seizure removal
- `23a23f7` epilepsy: label tables and split files
- `a0a1ad8` epilepsy: data package builder and verify
- `de7fd2c` epilepsy: fake package 10-channel copy uses its own average reference

## Handed over on the SSD
none

## Problems and deviations
- **The eye check found two problems with the flat-channel check, both fixed.** Both now run in 1-second pieces, before and after the reference (tests added):
  1. Checking flatness after the average reference hid a flat electrode, because the reference copies the other channels into it.
  2. Stretches where every electrode carries the same signal (a file's first seconds) cancel to almost nothing after the reference but passed the "before" check.
- **Dry run outside `NS_DATA`.** I ran `labels.py` and `splits.py` on the real drive as a code check. The files are in `NS_WORKSPACE\epilepsy\dryrun_01` (local, with patient codes), not in `NS_DATA`. Prompt 02 rebuilds the label tables properly.
- **The eye-check script is local and not committed.** It is `NS_WORKSPACE\epilepsy\qc\eye_check.py`, because the prompt lists the files PC1 writes in NeuroState_V2.
- **24 Nov steps not carried over.** From the 24 Nov cleaning code I kept only the peak-to-peak (150 µV) and flat (0.5 µV) thresholds. I did not carry over the following, because the plan doesn't name them (question 8):
  - the 60-s skip at the start and 30-s skip at the end of each recording;
  - the notch filter;
  - photic removal;
  - muscle rejection;
  - the eyes-closed selection.
- **Reading cap per recording.** At most 3 x minutes + 2 minutes of each recording is read (17 minutes for 5). Without a cap, the 24-hour TUEG files would fill memory. If a recording runs out of clean windows, the code moves on to the next recording.

## Questions for the director
1. **TUSZ stage 1 lists without test patients.** I removed the T2 and T3 held-out patients from `tusz_train` / `tusz_dev` / `tusz_eval`, because RULES 7 says test patients are never used for pretraining. That gives 542 / 47 / 43 instead of 562 / 50 / 43: 20 and 3 patients removed, all T3 held-out or T2. Confirm, or say if the plan counts should stand.
2. **Nigeria.** 220 people have a signal file (128 epilepsy / 92 control). The plan's 225 (128 / 97) counted metadata rows. 4 control rows have no signal file, and 3 control subjects have 2 sessions (I use the first). T4 would be 179 epilepsy / 138 controls = 317, not 322. Please confirm.
3. **Label conflicts.** The only patient flagged is a TUEP control marked Epilepsy = Y in both TUEP `metadata_v00r` and TUSZ `metadata_v06r`; this matches the plan's first conflict. The plan's second conflict (a normal-EEG patient whose free text mentions epilepsy) is not in the metadata sheets on the drive. It probably came from TUEG metadata v12, which is not in the drive's DOCS folders. Prompt 02 should name its source, or the team can accept that it isn't checked here.
4. **Peak-to-peak threshold, 150 µV, the 24 Nov default.** Epileptiform discharges can exceed 150 µV, so this threshold may remove some of the signal we want. Please decide together with the clean minutes: keep 150, or use something like 250-300 µV.
5. **An electrode flat for a whole recording.** Today its windows are all rejected, so the patient may lose that recording entirely, as one of the 10 eye-check patients did. Alternative: treat it as a missing electrode and interpolate it when `--missing interpolate` is chosen. Please decide together with the missing-electrode question.
6. **10-channel copy.** It is re-referenced to the average of its own 10 channels, so it matches the Nigeria / Guinea-Bissau data, which only have those 10. I updated `fake_data.py` to match. The interface could note this in `shared/INTERFACES.md`.
7. **Stage 1 windows (`seizure/`).**
   - **Content:** every window of each TUSZ recording, no minute cap.
   - **Artefact limit:** 1,000 µV peak-to-peak; 150 µV would remove seizures.
   - **Labels:** `y = 1` when at least half the window is inside a seizure; windows with a smaller, non-zero overlap are dropped.
   - **`start_s` restarts at 0 for each recording,** in both `seizure/` and `windows19/`.
   - **Phase 2 needs a decision.** If the detector has to know which recording a window came from, the package needs an extra key such as `rec`, which is an interface change. Otherwise the detector runs on the raw TUEG Y recordings and feeds intervals back through `--intervals`; the code supports this now.
8. **Cleaning steps not in the plan.** These are left out:
   - a skip at the start of each recording;
   - a notch filter;
   - photic-stimulation removal (the TUAB normals almost always have photic, a possible shortcut);
   - muscle rejection.

   Should any of them go in before prompt 04?

## Next
PC1 / `02_real_labels`: the real label tables and the conflict summary. Prompts 03 and 04 also wait for the team decisions above and in `shared/DECISIONS.md`.
