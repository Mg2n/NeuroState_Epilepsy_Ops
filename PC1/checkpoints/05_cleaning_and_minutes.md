# Checkpoint: PC1 / 05_cleaning_and_minutes.md

Status: DONE
Date and time: 2026-11-29 20:41
Machine: PC1 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC1 user, via Claude Code
NeuroState_V2 commit used: 0c6fba7 (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: 9027e48

## What was done
- Changed the cleaning to the 29 Nov decisions in `preprocess.py` / `package.py` / `fake_data.py`:
  - the first 60 s of every recording is skipped, including stage 1;
  - every stored sample is clipped at +/- 800 µV and no window is dropped for amplitude (diagnosis and stage 1);
  - each recording is read up to 62 minutes;
  - flat, photic and interpolation rules are unchanged.
  
  Every value is a setting and is written into `PACKAGE_INFO.json` (`skip_start_s`, `clip_uv`, `clip_applied`, `ptp_uv = null`, `max_load_min`). A package build now requires `--minutes` to be given explicitly.
- Added `experiments/epilepsy/minutes_report.py`:
  - first checks `splits/LOCK.sha256`, every split file it lists, and `labels.csv` against the checkpoint 04 hashes;
  - then runs the new cleaning with no minute cap over every patient in the six diagnosis groups, counting only (no windows kept or written);
  - applies the M rule and writes an aggregate-only report.
- Ran it on the real data: 2,097 diagnosis patients, 12,914 recordings, 10 worker processes, 1 h 16 min.
- Per-patient counts stay in a local file in `NS_WORKSPACE\epilepsy\work` (patient codes, not committed). `NS_DATA` was not written; the split files were not touched.
- Nothing was trained or uploaded.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Aggregate report | `NS_WORKSPACE\epilepsy\work\minutes_report.json` (local) | 10,470 bytes | a4f53985a872 |
| Clean minutes per patient | `NS_WORKSPACE\epilepsy\work\clean_minutes_per_patient.csv` (local only, contains patient codes) | 2,097 rows | not recorded |
| Run log | `NS_WORKSPACE\epilepsy\work\minutes_report.log` (local) | | |

## Numbers that matter
All numbers below come from `minutes_report.json`. One window is 4 s, so 15 windows make 1 minute. Minutes are clean minutes per patient, summed over all of that patient's diagnosis recordings, each recording read up to 62 min.

### Clean minutes per patient

| Group | Patients | Min | p10 | Median | p90 | Max | ≥ 5 min | ≥ 10 min | ≥ 15 min | ≥ 20 min |
|---|---|---|---|---|---|---|---|---|---|---|
| tuep_epi | 100 | 15.1 | 18.7 | 65.7 | 612.4 | 6594.7 | 100% | 100% | 100% | 86.0% |
| tuep_ctrl | 99 | 0.5 | 14.9 | 19.9 | 95.8 | 435.1 | 97.0% | 97.0% | 88.9% | 48.5% |
| tueg_y | 306 | 1.6 | 16.9 | 24.7 | 483.1 | 1926.9 | 99.3% | 99.3% | 99.3% | 73.5% |
| tusz_y | 295 | 0.0 | 14.8 | 24.5 | 298.1 | 6264.9 | 98.3% | 96.3% | 88.1% | 59.7% |
| tuab_train | 1149 | 0.9 | 15.0 | 17.2 | 24.1 | 127.9 | 99.9% | 99.8% | 90.2% | 24.7% |
| tuab_eval | 148 | 7.5 | 14.9 | 16.4 | 20.3 | 45.4 | 100% | 99.3% | 87.2% | 12.8% |

Patients with no clean window at all: 3 in tusz_y and none in the other groups.

### The rule applied: proposed M = 14

M is the largest whole m from 5 to 20 that at least 90% of the patients in every group reach. Share of patients reaching each candidate m:

| m | tuep_epi | tuep_ctrl | tueg_y | tusz_y | tuab_train | tuab_eval | All ≥ 90%? |
|---|---|---|---|---|---|---|---|
| 12 | 100% | 97.0% | 99.3% | 94.2% | 99.2% | 97.3% | yes |
| 13 | 100% | 97.0% | 99.3% | 93.2% | 98.0% | 97.3% | yes |
| **14** | 100% | 97.0% | 99.3% | **92.2%** | 97.0% | 97.3% | **yes** |
| 15 | 100% | **88.9%** | 99.3% | **88.1%** | 90.2% | **87.2%** | no (3 groups below) |
| 16 | 96.0% | 76.8% | 97.1% | 83.1% | 62.9% | 56.8% | no |

M = 15 fails in three groups:
- tuep_ctrl, 88.9%;
- tusz_y, 88.1%;
- tuab_eval, 87.2%.

At M = 14 the group closest to the limit is tusz_y, at 92.2%.

Patients below M = 14, who keep what they have:

| Group | Patients below 14 min | Their median minutes |
|---|---|---|
| tuep_epi | 0 | none |
| tuep_ctrl | 3 | 1.0 |
| tueg_y | 2 | 2.5 |
| tusz_y | 23 | 10.1 |
| tuab_train | 35 | 12.5 |
| tuab_eval | 4 | 11.6 |
| **Total** | **67 of 2,097 (3.2%)** | |

### What the cleaning removed (share of windows read)

| Group | Windows read | Start skip | Flat | Photic | Seizure ± 60 s | Clean | Samples clipped |
|---|---|---|---|---|---|---|---|
| tuep_epi | 471,835 | 6.7% | 0.25% | 3.7% | 2.0% | 412,399 | 0.42% |
| tuep_ctrl | 81,261 | 6.4% | 11.8% | 5.0% | 0 | 62,366 | 0.043% |
| tueg_y | 745,536 | 5.7% | 1.7% | 1.1% | 0 (no times yet) | 682,743 | 0.26% |
| tusz_y | 668,129 | 8.4% | 0.61% | 1.8% | 6.0% | 555,778 | 0.26% |
| tuab_train | 419,795 | 4.5% | 0.20% | 15.4% | 0 | 335,296 | 0.014% |
| tuab_eval | 49,856 | 4.5% | 0.36% | 15.7% | 0 | 39,605 | 0.005% |

Samples clipped are counted in the 1-40 Hz band, over clean windows.

| Group | Recordings listed | Read | Skipped: under 1 min | Interpolated (1-2 electrodes) | Patients with timed seizures cut |
|---|---|---|---|---|---|
| tuep_epi | 2,244 | 2,110 | 134 | 12 | 16 |
| tuep_ctrl | 426 | 348 | 78 | 2 | 0 |
| tueg_y | 4,660 | 2,816 | 1,844 | 0 | 0 |
| tusz_y | 4,178 | 3,726 | 452 | 321 | 104 |
| tuab_train | 1,256 | 1,256 | 0 | 0 | 0 |
| tuab_eval | 150 | 150 | 0 | 0 | 0 |

- No recording was skipped for too many missing electrodes, too few electrodes, or a read error.
- The under-1-minute rule is unchanged from checkpoint 02. It is measured on the full recording, before the 60 s skip.

### Cost for prompt 06 at M = 14

| Part | Estimate |
|---|---|
| Diagnosis windows | 436,379 windows, 25.9 GB (float16; 19 and 10 channels; both bands) |
| External sets (Nigeria, Guinea-Bissau) | about 0.4 GB (about 4 clean minutes each after the skip) |
| Stage 1 (TUSZ seizure windows) | at most 21.9 GB. This is an upper bound: it uses the header hours after the skip, before flat removal |
| **Package, uncompressed** | **about 48 GB** |
| Build time | This count read 2,707 h of EEG in 1.3 h with 10 workers. A build at M = 14 stops reading a patient once 14 minutes are reached, so the diagnosis part should take about 1.3 h at most. Stage 1 comes on top. |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed |
| Tests (`python -m pytest experiments/epilepsy/tests -q`) | 64 passed, 0 failed |
| New tests | first 60 s never used (diagnosis, stage 1, fake package, Emotiv); a 2,400 µV spike clipped to 800 µV and the window kept; no amplitude rejection by default; optional 300 µV limit still works; flat / photic / interpolation tests from checkpoint 02 unchanged and passing; M rule; lock check including an injected leak |
| Lock check before the real run | `LOCK.sha256`, every split file it lists, and `labels.csv` match checkpoint 04 |
| Every locked diagnosis patient counted | 2,097 tasks; 2,097 rows in the local per-patient file |

## Code pushed to NeuroState_V2
- `6f13842`: cleaning per the 29 Nov decisions: skip the first 60 s, clip at ±800 µV, no amplitude rejection, read up to 62 min. Settings are written into `PACKAGE_INFO.json`. Tests updated.
- `0c6fba7`: `minutes_report.py`, which counts clean minutes per patient with no cap and proposes M, with its tests.

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **TUEG Y counted without a seizure cut.** There are no seizure times for TUEG Y yet, as the prompt expected. After the phase 2 detector cuts its seizures, its minutes will drop a little. TUEG Y is at 99.3% at 14 minutes, so this should not change M.
- **The 60 s skip is applied to the external sets too** (Nigeria, Guinea-Bissau):
  - The decision says "every recording", so I applied it there as well.
  - Those recordings are about 5 minutes long, so each keeps about 4 minutes.
  - They are not in the M rule; they are scored on what they have.
- **Clipping is done after the 1-40 Hz band-pass filter** and is applied to the 2-20 Hz copy and to the 10-channel copies too. Clipping before the filter would let filter ringing bring values back above 800 µV, so the stored samples would no longer be within ±800 µV.

## Questions for the director
1. **Confirm M = 14** (by the 29 Nov rule; table above). Prompt 06 waits for it.
2. The 60 s skip on the external sets (Nigeria, Guinea-Bissau): keep it, as now, or use them from 0 s?
3. Clipping after the band-pass filter (as now), or before it?
4. **Something to watch: clipping touches the epilepsy groups more.**
   - Samples clipped: 0.26-0.42% in tuep_epi, tusz_y and tueg_y, against 0.005-0.04% in tuep_ctrl and TUAB.
   - That is expected from spikes and artefacts, and it is far fairer than dropping whole windows.
   - The risk: a model could learn "clipped at exactly 800" as a cue.
   - Option, not done: record the share of clipped samples per window in the package, so this can be checked later.
5. **Group differences in what the cleaning removes**, reported for the preregistration:
   - photic stimulation removes about 15% of the TUAB windows, against 1-5% in the other groups;
   - flat rules remove 11.8% of the tuep_ctrl windows, against at most 1.7% elsewhere.
   
   No action proposed. The cap evens out the minutes, but which part of a recording survives differs by group.
6. Prompt 06 step 8 still names `NS_TRANSFER` as `G:\NeuroState\Claude_Workspace\transfer`. `PC1/CLAUDE.md`, decided 29 Nov, says `H:\My Drive\NeuroState_Transfer`. I will use the `PC1/CLAUDE.md` path unless told otherwise.
7. Stage 1 balanced sampling (seizure vs background windows per batch) is not specified anywhere yet. It is not needed for the package, but it is needed before stage 1 training.

## Next
`06_preprocess_and_package`, once `shared/DECISIONS.md` records M. Before its upload step, the PC1 user must confirm that `NeuroState_Transfer` is shared with exactly the five authorized members (the TUH authorization is recorded, 29 Nov).
