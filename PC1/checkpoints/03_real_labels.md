# Checkpoint: PC1 / 03_real_labels.md

Status: DONE
Date and time: 2026-11-28 18:03 (local)
Machine: PC1 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC1 user, via Claude Code
NeuroState_V2 commit used: 3a9ec236d6facae60778c175fdeff41734860fea (branch claude/zealous-hawking-8ht0u0), no code changes needed
Ops repo commit at start: 491a950

## What was done
- Ran `labels.py` on the real drive: `labels.csv` and `meta.csv` written to `NS_DATA` (local only). The working files (`cohort.csv`, `recordings.csv`, `label_conflicts.csv`) went to `NS_WORKSPACE\epilepsy\work`; they contain patient codes and stay local.
- Checked every count against `shared/PLAN.md`, plus the overlaps between groups, the conflict exclusions and the group differences. I used a local summary script (`NS_WORKSPACE\epilepsy\qc\label_summary.py`) that prints aggregates only.
- The stage 1 and T3 counts were computed in memory with `splits.py`, and its leak check passed. **No split files were written**; that is prompt 04.
- No bug fix was needed, so there are no NeuroState_V2 commits in this prompt.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 |
|---|---|---|---|
| `labels.csv` | `NS_DATA` (local, never in git) | 71,920 B, 2,415 patients | 063c2eb837a14e137b70854bafa9485c539aad44e57607a07c8556127625df55 |
| `meta.csv` | `NS_DATA` (local, never in git) | 152,457 B, 2,757 patients (2,415 + 342 stage-1-only) | c318c841bc3a641e0d785a351b2ad56561ce92b7def51ba7adff2cfd317e1691 |
| `cohort.csv`, `recordings.csv`, `label_conflicts.csv` | `NS_WORKSPACE\epilepsy\work` (local) | - | - |

## Numbers that matter

**Expected / found.** Expected = `shared/PLAN.md` with the 28 Nov decisions; found = `labels.csv`, `cohort.csv`, `recordings.csv` and the in-memory splits.

| Item | Expected | Found | Difference, and why |
|---|---|---|---|
| tuep_epi patients | 100 | 100 | - |
| tueg_y patients | 306 | 306 | - |
| tusz_y patients | 295 | 295 | - |
| tuep_ctrl patients | 100 | **99** | -1: label conflict excluded |
| tuab_train patients | 1,151 | **1,150** | -1: label conflict excluded |
| tuab_eval patients | 148 | 148 | - |
| Stage-1-only TUSZ patients (tusz_seiz) | - | 342 | - |
| TUSZ stage 1 train / dev / eval | 542 / 47 / 43 | **541** / 47 / 43 | -1 train: the excluded TUAB-train patient is also in TUSZ train, so it leaves stage 1 too |
| TUSZ Y patients with timed seizures | 104 | 104 | - |
| TUEP epilepsy patients with timed seizures | 16 | 16 | (TUEP controls: 0) |
| T3 held-out (TUEG Y + TUSZ Y) | 23 (1 + 22) | 23 (1 + 22) | - |
| T3 TUEP | 29 | 29 | - |
| Nigeria epilepsy / control | 128 / 92 | 128 / 92 | - |
| Guinea-Bissau epilepsy / control | 51 / 46 | 51 / 46 | - |
| `labels.csv` rows | - | 2,415 (epilepsy 880, no_epilepsy 237, normal_eeg 1,298) | the epilepsy and no_epilepsy counts include the external patients |

**Overlaps.** Counts only, from `cohort.csv` and `recordings.csv`.

| Check | Expected | Found |
|---|---|---|
| Patients in two label groups | 0 | 0 |
| TUEP patients also in TUSZ | 20 | 20 (19 TUEP epilepsy, 1 TUEP control); they stay in TUEP and are kept out of stage 1 |
| Normal-EEG patients also in TUSZ | 12 | **11**: the 12th is the excluded TUAB-train conflict |
| ... of those with a TUSZ seizure annotation | 1 | 1 |
| TUEG Y patients also in TUSZ | - | 6, in group tueg_y; their TUSZ files are used for stage 1 |

**Label conflicts.** **2 patients excluded: tuep_ctrl 1, tuab_train 1.** Both are removed from labels, splits and stage 1. Their codes are only in the local `label_conflicts.csv`.

1. **Known conflict 1.** A TUEP control from the `01_no_epilepsy` folder (label no_epilepsy).
   - TUEP metadata sheet v00r: Epilepsy = Y.
   - TUSZ metadata sheet v06r: Epilepsy = Y.
   - Two sources disagree with the folder label. **Excluded.** It had 138 recordings.
2. **Known conflict 2.** A normal-EEG patient: TUAB v3.0.1 normal, train split (label normal_eeg).
   - TUEG metadata sheet v19: Epilepsy is not Y, but the free text mentions epilepsy.
   - **Excluded.** It was also in TUSZ train.
- **No new kinds of conflict.** The three sheets read are TUEP v00r, TUSZ v06r and TUEG v19. No normal-EEG or control patient is marked Epilepsy = Y in any of them, and no other control or normal-EEG patient has epilepsy words in the free text.
- **Not counted as a conflict:** the 1 normal-EEG patient with a TUSZ seizure annotation. A seizure annotation is not an epilepsy diagnosis under the rules (see questions).

**Group differences.** Per recording from the EDF headers of every diagnosis recording (0 unreadable); age and sex per patient from `meta.csv`. The Final Plan's section 2 values are in brackets where they differ.

| | TUEP epilepsy | TUEG Y | TUSZ Y | TUEP control | TUAB train | TUAB eval |
|---|---|---|---|---|---|---|
| Patients | 100 | 306 | 295 | 99 (100) | 1,150 | 148 |
| Recordings | 2,244 | 4,660 | 4,178 | 426 (564) | 1,257 | 150 |
| Hours | 525 | 2,608 | 745 | 91 (102) | 467 | 55 |
| Median recording length | 10.0 min | 5.0 min | 10.0 min | 10.0 min (5.1) | 21.3 min | 21.0 min |
| Recordings under 1 min | 134 | 1,844 | 452 | 78 (124) | 0 | 0 |
| Recordings over 1 h | 0 | 428 | 0 | 0 | 0 | 0 |
| Year, median (range) | 2013 (2003-16) | 2016 (2007-17) (1985-2017) | 2013 (2003-16) (1985-2016) | 2012 (2006-16) (2013) | 2012 (2009-13) | 2010 (2009-13) |
| LE reference | 5% | 0% | 7% | 10% (8%) | 0% | 0% |
| Main sampling rate | 256 Hz (69%) | 256 Hz (91%) | 256 Hz (74%) | 250 Hz (78%) (60%) | 250 Hz (95%) | 250 Hz (99%) |
| Photic channel present | 34% | 51% | 26% | 79% (84%) | 97% | 99% |
| Age, median (middle half) | 52 (43-63) | 47 (33-60) | 49 (30-60) | 59 (47.5-76) | 44 (31-55) | 42.5 (31-55.5) |
| Female | 59% | 48% (49%) | 51% | 51% (50%) | 55% | 57% |

How to read the differences:
- **TUEP control column.** The excluded control had 138 recordings, mostly short ones, which explains why this column moved (recordings, hours, median length, under 1 min, main sampling rate, photic).
- **Year ranges.** These come from the session folders; the plan's lower limit of 1985 came from anonymised EDF header dates.
- **TUAB year.** The downloaded TUAB recordings have no year folder, so their year comes from the EDF header via `meta.csv`. The plan's 2012 for all TUAB is the same as train here; eval is 2010.
- **Everything else** matches the plan's table within one unit.
- **Shortcuts:** the normal-EEG group still differs on sampling rate (250 Hz), length (21 min), year (2009-13), age (about 43) and photic channel (97-99%). These are shortcuts for the PC4 checks. The photic windows themselves are now removed in preprocessing.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC1/` text files; patient-code pattern search printed nothing; no per-patient table |
| `labels.csv` / `meta.csv` exist locally | yes (hashes above) |
| Leak check of `splits.py` on the real cohort (in memory, nothing written) | passed |
| Patients in two groups | 0 |
| EDF headers read for the group table | 12,915 recordings, 0 unreadable |

## Code pushed to NeuroState_V2
none (no bug found)

## Handed over on the SSD / Drive
none

## Problems and deviations
- **The dry-run folders are kept for now.** `NS_WORKSPACE\epilepsy\dryrun_01` and `dryrun_02` hold earlier label tables and splits, with patient codes, local only. The prompt allows deleting `dryrun_01`. I kept both until the director has compared prompt 04's splits with the dry runs; they can be deleted then.
- **Year in `recordings.csv`** is only the folder year, so it is missing for the 937 downloaded TUAB recordings and for the external sets. `meta.csv` falls back to the EDF header year. Recordings with no year at all are left out of the year median.

## Questions for the director
1. **`package.py` and `NS_DATA`.** `package.py` (prompt 05) refuses to write into a folder that isn't empty, but `NS_DATA` now holds `labels.csv` and `meta.csv` from this prompt, and prompt 04 will add `splits/`. Two options:
   - Prompt 05 rebuilds labels and splits from the same code commit. Same inputs give identical files, which can be checked against the hashes above.
   - Prompt 05 gets a mode that reuses the existing `labels.csv` / `meta.csv` / `splits/` and only adds the windows.

   Which one? The second keeps the locked splits byte-identical without relying on a rebuild.
2. **Normal-EEG patient with a TUSZ seizure annotation.** One normal-EEG patient (TUAB, in TUSZ, not Epilepsy = Y anywhere) has a TUSZ seizure annotation. It is not excluded, because the rules count only label disagreements and a seizure isn't a diagnosis. Keep it, or treat it as a conflict too?
3. **Refresh `EXPECT` in `splits.py`?** Same as checkpoint 02, question 1: update it to the accepted numbers (99 / 1,150 / 541 / 1,728 / Nigeria 92) before prompt 04, so `--expect` there shows only new differences.

## Next
PC1 / `04_split_files`, after the director has reviewed this checkpoint and released 04 in `shared/STATUS_LOG.md`.
