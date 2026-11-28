# PC1 / 01: code for labels, splits, preprocessing and the data package

Phase: 0
Depends on: `PC1/checkpoints/00_setup_and_benchmark.md`
Writes code to: NeuroState_V2 `experiments/epilepsy/` `labels.py`, `splits.py`, `preprocess.py`, `seizure_cut.py`, `package.py`, `tests/`

## Goal

Write and test the code that turns the raw TUH files into the data package of `shared/INTERFACES.md`. **This prompt writes and tests code only.** It does not build the real package: that is prompts 02-04, after the team's decisions.

## Steps

1. Pull NeuroState_V2 (`claude/zealous-hawking-8ht0u0`). Read the existing code you can reuse: `experiments/prep.py` (filters, reference, resampling), `experiments/edf_pipeline_check.py` (EDF reading), `experiments/external/cohorts.py` (Nigeria / Guinea-Bissau readers), the report pipeline from 23-24 Nov, and the 24 Nov GPU-test code (`a52ef21`) that cleaned 164 TUEP patients. Reuse rather than rewrite.
2. **`labels.py`**: builds `labels.csv` and `meta.csv` (format in `shared/INTERFACES.md`) from:
   - TUEP `00_epilepsy` / `01_no_epilepsy` folders (v3.1.0);
   - TUEG Epilepsy = Y (metadata v12 / v19), TUSZ Epilepsy = Y (`metadata_v06r`);
   - the TUAB normal manifest in `Claude_Workspace\inventory` (train / eval split);
   - TUSZ `.csv_bi` seizure times;
   - Nigeria and Guinea-Bissau metadata.
   Rules: each patient once; a patient in an epilepsy group is never `normal_eeg`; free text alone is never a label; every label conflict goes in a local file `label_conflicts.csv` and is **excluded** from `labels.csv` (decided 28 Nov, `shared/DECISIONS.md`), with the count per group printed.
   Age, sex and year come from the EDF headers and folder names; montage from the folder; original sampling rate from the header.
3. **`splits.py`**: writes every file in `splits/` (`shared/INTERFACES.md`):
   - T1: `StratifiedGroupKFold(5)` over TUEP patients, `shuffle=True`, `random_state=100*repeat` for repeats 0, 1, 2 (as in `fake_data.py`). Each test fold = 20 epilepsy + 20 controls. Validation: 15% of the training patients, stratified, seed `100*repeat+fold`.
   - T2: TUAB eval normals. T3: the held-out epilepsy patients with a normal TUAB recording, plus the TUEP ones (tested inside their T1 fold).
   - TUSZ train / dev / eval: official splits, minus every TUEP patient.
   - `run_B_extra.csv` (TUSZ Y + TUEG Y minus T3 held-out) and `run_C_extra.csv` (run B extra + TUAB train).
   - Assertions that stop with an error if: any test patient (T1 fold, T2, T3 held-out, T4) appears in any training, validation or stage 1 list; any patient appears in two groups.
   - `--expect` option: compare the counts with `shared/PLAN.md` (e.g. 273 TUSZ Y and 305 TUEG Y in run B, 562 / 50 TUSZ train / dev) and print every mismatch.
4. **`preprocess.py`**: one function for every recording, settings from `shared/PLAN.md`:
   - map channel names (strip `EEG `, `-REF`, `-LE`), keep the 19 standard electrodes in the fixed order, drop all others;
   - average reference, resample to 128 Hz, 4-s windows (19 x 512), no overlap;
   - two bands from the same cleaned signal, as in `experiments/prep.py`: `x` (1-40 Hz, deep models) and `x_ms` (2-20 Hz, microstates);
   - drop recordings under 1 minute; drop windows with extreme amplitude (threshold as a parameter, default from the 24 Nov cleaning code);
   - keep the first 5 clean minutes per patient (`--minutes 5`, decided 28 Nov), from the start of each session; patients with fewer keep what they have;
   - files missing electrodes: interpolate 1-2 missing electrodes (spherical spline, `mne` `interpolate_bads`, on the cleaned signal before windowing), drop the recording if 3 or more are missing (`shared/DECISIONS.md`, 28 Nov); make the limit a setting `--max-missing 2`;
   - a 10-channel version (`F7 F3 F4 F8 T3 T4 T5 T6 O1 O2`) from the same cleaned signal;
   - store float16; write `start_s` per window.
   - A CSV reader for Nigeria / Guinea-Bissau (14 channels to the 10 shared ones, resampled to 128 Hz).
5. **`seizure_cut.py`**: given seizure intervals (from `.csv_bi`, or later from the stage 1 detector), drop every window overlapping a seizure +/- 60 s. Report windows and minutes removed per group (aggregate).
6. **`package.py`**: runs 2-5 in order with `--groups`, writes `PACKAGE_INFO.json` (commit, date, settings, counts per group) and `MANIFEST.sha256`; `--verify <folder>` re-checks a copied package against its manifest (this is what the other PCs run after the SSD arrives). Uses all CPU cores (one recording per process), with the `__main__` guard.
7. **Tests** on the fake package from `fake_data.py`: channel mapping (including `-LE` files and a file with an extra channel), window shapes and dtypes, minute cap, seizure cut, split assertions (inject a leak and check that it's caught), manifest verify (change one byte and check that it fails).
8. **Check by eye on real data, locally:** run `preprocess.py` on 2 recordings from each source (TUEP epi, TUEP ctrl, TUEG Y, TUSZ Y, TUAB normal) and save before/after plots to `NS_WORKSPACE\epilepsy\qc\`. Look at them: channels in the right order, no flat or exploding channels, sensible amplitudes. **Never commit these plots**: they show patient recordings. In the checkpoint, describe what you saw in words.
9. Commit and push to NeuroState_V2 in small commits.

## Done when

- All tests pass on the fake package.
- The eye check shows clean, correctly ordered 19-channel windows for all five sources.
- Code pushed; commit hash recorded.

## Checkpoint must include

- Commit hash and the list of files added.
- Test results.
- Eye-check summary in words (per source: OK / problem).
- Timing: seconds per recording for `preprocess.py`, and an estimate for the whole package at 10 processes.
- Any place where the code needed a choice not covered by `shared/PLAN.md` (put it under *Questions for the director*).

Then write the checkpoint as in the root `CLAUDE.md` and stop.
