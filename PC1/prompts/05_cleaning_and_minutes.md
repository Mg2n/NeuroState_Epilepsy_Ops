# PC1 / 05: cleaning updates and how many clean minutes each patient has

Phase: 1
Depends on: `PC1/checkpoints/04_split_files.md`
Writes code to: NeuroState_V2 `preprocess.py`, `package.py`, `fake_data.py`, their tests, and a new `experiments/epilepsy/minutes_report.py` (own files only)

## Goal

1. Change the cleaning to the 29 Nov decisions (in line with the standard TUH deep-learning preprocessing).
2. Measure, with those settings, how many **clean** minutes every diagnosis patient really has, and **propose the cap** by the rule below. The director records the cap; prompt 06 then builds the package once.

Nothing is trained, nothing is uploaded, the split files are not touched.

## Why (director, 29 Nov)

- Clinical studies find most interictal epileptiform activity only within the first 20 minutes, and guidelines ask for at least 20 minutes for a routine EEG, so 5 clean minutes would miss much of the signal.
- The standard TUH preprocessing (Schirrmeister et al. 2017; later work on TUAB) skips the first minute of each recording, uses up to 20 minutes, and **clips** at +/- 800 µV instead of rejecting windows. Clipping treats every group the same; rejecting high-amplitude windows could remove more epilepsy windows (spikes, sharp waves) than control windows.

## Changes to the cleaning

| Setting | Before (28 Nov) | Now (29 Nov) |
|---|---|---|
| Start of each recording | used from 0 s | **skip the first 60 s** |
| Amplitude | drop windows over 300 µV peak-to-peak (stage 1: 1,000 µV) | **clip every sample at +/- 800 µV**; no window is dropped for amplitude (diagnosis and stage 1) |
| Flat channels and flat stretches | as checkpoint 02 | unchanged |
| Photic stimulation windows | removed (+/- 10 s) | unchanged |
| Missing / whole-recording-flat electrodes | 1-2 interpolated, 3+ dropped | unchanged |
| Minutes per patient | 5 | **set from this prompt's measurement** (below) |
| Reading cap per recording | 3 x minutes + 2 | 3 x 20 + 2 = 62 minutes, so the measurement can reach the 20-minute ceiling |

Make every value a setting with these defaults, written into `PACKAGE_INFO.json`.

## Steps

1. Pull both repos.
2. Implement the table above. Tests: the first 60 s is never used; a 1,200 µV sample is clipped to 800 and the window kept; flat and photic rules still behave as in checkpoint 02; the fake package still passes its interface tests. Push in small commits.
3. **`minutes_report.py`**: for every patient in the locked diagnosis groups (`tuep_epi`, `tuep_ctrl`, `tueg_y`, `tusz_y`, `tuab_train`, `tuab_eval`; read the patient lists from the locked `NS_DATA` tables, check `LOCK.sha256` first), run the cleaning **without** a minute cap (up to the reading cap) and count clean minutes. Timed seizures +/- 60 s are cut first for TUEP and TUSZ Y; for TUEG Y (no seizure times yet) count as is and say so. Write nothing to `NS_DATA`; per-patient counts stay in a local file under `NS_WORKSPACE\epilepsy\work`.
4. **Proposal, by this rule (fixed in advance):** the cap M is the **largest whole number of clean minutes from 5 to 20** such that **at least 90% of patients in every one of the six groups** have at least M clean minutes. Patients with fewer keep what they have.
5. Report (aggregate only): per group, clean minutes min / 10th percentile / median / 90th percentile / max; the share of patients reaching 5, 10, 15 and 20 minutes; the proposed M; how many patients per group would fall below M and their median minutes; windows removed per group by the start skip, flat rules and photic rule; share of samples clipped per group.
6. Rough cost for prompt 06 at the proposed M: package size (diagnosis windows, both bands, 19 and 10 channels, plus stage 1) and build time.

## Done when

- The cleaning changes are pushed and tested.
- The minutes table and the proposed M are in the checkpoint.

## Checkpoint must include

- Commit hashes and test results.
- The minutes table (step 5), the proposed M with the rule applied, and the cost estimate.
- Under *Questions for the director*: "Confirm M = <value>". The director records it in `shared/DECISIONS.md`; prompt 06 waits for that.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
