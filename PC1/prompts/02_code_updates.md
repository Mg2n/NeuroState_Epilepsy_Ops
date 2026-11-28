# PC1 / 02: code updates from the 28 Nov decisions

Phase: 0
Depends on: `PC1/checkpoints/01_data_code.md`
Writes code to: NeuroState_V2 `experiments/epilepsy/` `labels.py`, `preprocess.py`, `package.py`, `fake_data.py`, their tests (own files only)

## Goal

Bring the data code in line with the decisions taken on 28 Nov after checkpoint 01 (`shared/DECISIONS.md`), test them, and repeat the dry run so prompt 03 can build the real tables.

## Decisions to implement

Answers to the questions in checkpoint 01:

| Q | Decision |
|---|---|
| 1 | Stage 1 lists exclude every T2 / T3 test patient: **542 / 47 / 43** is correct. Keep it. |
| 2 | Nigeria: the 220 people with a signal file (128 / 92), first session only. T4 = 179 epilepsy / 138 controls = 317. Keep it. |
| 3 | **Every label conflict is excluded** from `labels.csv` (not only flagged). For the plan's second conflict (a normal-EEG patient whose free text mentions epilepsy): look for the earlier TUH search's record of it in `Claude_Workspace\inventory` and `Claude_Workspace\reports` (the 23-24 Nov search). If you find the patient there, exclude it too and name the source file (no code, no free text) in the checkpoint. If you can't find it, say so; don't search the internet for metadata. |
| 4 | Peak-to-peak limit for diagnosis windows: **300 µV** (about +/- 150 µV), so epileptiform discharges aren't cut. Stage 1 keeps 1,000 µV. Flat limit stays 0.5 µV. |
| 5 | An electrode that is flat for a whole recording counts as **missing**. Total missing + flat 1-2: interpolate (spherical spline, `mne` `interpolate_bads`, on the cleaned signal before windowing). 3 or more: drop the recording. |
| 6 | 10-channel copy re-referenced to the average of its own 10 channels: accepted (now in `shared/INTERFACES.md`). |
| 7 | Stage 1 windows as you built them (every window, 1,000 µV, `y = 1` if at least half the window is seizure, partial overlaps dropped, `start_s` per recording): accepted. For TUEG Y in phase 2, the detector runs on the **raw** TUEG Y recordings on PC1 and passes intervals to `seizure_cut.py --intervals`: no interface change. |
| 8 | Extra cleaning: **photic stimulation windows are removed**: where a photic channel exists, drop every window during which it shows stimulation (+/- 10 s), before the 5-minute cap. Report the share removed per group. No start skip, no notch filter (60 Hz is outside both bands), no muscle rejection. |

## Steps

1. Pull NeuroState_V2.
2. Implement rows 3, 4, 5 and 8 in your files. Make the photic rule and both amplitude limits settings with these values as defaults, written into `PACKAGE_INFO.json`.
3. Tests: a conflict is excluded and counted; a 200 µV spike window is kept in diagnosis windows and a 400 µV one dropped; a whole-recording flat electrode is interpolated when it's the only problem and the recording is dropped with 3; photic windows are dropped only where the photic channel is active; the fake package still passes its interface tests.
4. Repeat the dry run (`labels.py` + `splits.py --expect`, local `dryrun_02`, not `NS_DATA`) and the eye check on the same 10 patients with the new settings.
5. Commit and push in small commits.

## Done when

- All tests pass.
- The dry-run counts match checkpoint 01 except for the conflict exclusions, and every difference is explained.

## Checkpoint must include

- Commit hashes.
- Test results.
- The dry-run count table and the number excluded for conflicts per group (with the second conflict found / not found).
- Eye check with the new settings: windows per patient, windows removed by amplitude and by photic per source.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
