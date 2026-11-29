# PC1 questions for the director (29 Nov 2026): raw-file upload and minutes per patient

Raised by the PC1 user after checkpoint 04. Both touch locked text in `shared/` (`TRANSFER.md`, `DECISIONS.md`), so only the director can change them. Prompt 05 is not blocked: PC1 can build the 5-minute package now, and a rebuild takes about an hour if the decision changes.

All numbers below are aggregates. They come from the EDF headers of every diagnosis recording, 12,915 recordings with 0 unreadable, read on 29 Nov with the local script `NS_WORKSPACE\epilepsy\qc\minutes_available.py`.

## A. Upload the raw TUH recordings as well

**What the PC1 user reports:**
- TUH says sharing the raw files is OK as long as they stay within the group.
- The PC1 user's Google account now has **2 TB** of Drive storage. `TRANSFER.md` still says 400 GB.
- A multi-day upload is acceptable to them.

**Raw size the study actually uses.** This is much less than the whole TUH folder (about 700 GB):

| Part | Raw EDF size |
|---|---|
| Diagnosis recordings: TUEP epilepsy 31.7, TUEP control 5.3, TUEG Y 167.0, TUSZ Y 41.5, TUAB train 25.7, TUAB eval 3.1 | 274.5 GB |
| TUSZ recordings for stage 1 (train / dev / eval; overlaps the 41.5 GB TUSZ Y above) | 78.5 GB |
| Together, without the overlap | about 310 GB |

**Questions:**
1. **Change `TRANSFER.md` / `DECISIONS.md` to allow encrypted raw EDF archives?** Same rules as the package: 7-Zip with hidden file names, the team password typed by a person, shared with named accounts only. If yes, please record the date and the form of TUH's OK.
2. **Raw files in addition to the package, or instead of it?** PC1's suggestion: in addition. Training stays on the one hashed package, so every PC uses identical windows. The raw files are for flexibility, for example a different preprocessing or the longer-window comparison in B.
3. **Which raw subsets does each PC need?** The PC1 user suggests one folder per PC with only what that PC uses, for example `raw/PC2/`, `raw/PC3/`, `raw/PC4/`. Or one shared `raw/` folder per dataset?
4. **Update `TRANSFER.md`:** PC1's storage is now 2 TB, and if needed add a `raw/` subfolder and naming such as `raw_<dataset>_<date>.7z`.
5. **Does the data-use agreement condition still apply as written?** That is: every PC2-PC4 user has signed, and the folder is shared with exactly those accounts. It is still open in `DECISIONS.md` and still blocks any upload.

## B. Minutes per patient (now 5 clean minutes, decided 28 Nov)

The PC1 user asks why the models don't use more of each recording. PC1 explained why the cap exists:
- equal minutes stop "long recording = epilepsy" shortcuts;
- they stop a few long-monitoring patients from dominating training;
- windows from one patient are highly correlated;
- the external T4 recordings are short;
- long recordings carry more risk of seizure contamination, and TUEG Y has no seizure times yet.

The user's counterpoint is valid: interictal spikes are occasional, and 5 minutes can miss them. The data show how far an **equal** cap could go.

Raw recorded minutes per patient, before cleaning, counting only recordings of at least 1 minute:

| Group | Patients | Median min / patient | 10th-90th percentile | ≥10 min | ≥20 min | ≥30 min | ≥60 min | Top 10% of patients hold … of the hours |
|---|---|---|---|---|---|---|---|---|
| TUEP epilepsy | 100 | 75 | 22-745 | 100% | 100% | 78% | 63% | 57% |
| TUEP control | 99 | 24 | 20-124 | 100% | 91% | 40% | 18% | 43% |
| TUEG Y | 306 | 28 | 22-1,273 | 100% | 100% | 47% | 39% | **75%** |
| TUSZ Y | 295 | 41 | 20-355 | 100% | 93% | 54% | 40% | 61% |
| TUAB train | 1,149 | 22 | 20-29 | 100% | 88% | **9%** | 2% | 19% |
| TUAB eval | 148 | 21 | 20-25 | 100% | 85% | **4%** | 0% | 14% |

What the table shows:
- **"Use everything" would be dominated by a few patients.** In TUEG Y, 10% of patients hold 75% of the hours. Epilepsy groups would have 2-10x more data per patient than normal EEG, which is exactly a length shortcut.
- **The highest equal cap the data allow is about 20 minutes.** At 30 minutes, only 4-9% of normal-EEG patients reach the cap, so length would again separate the groups. Cleaning removes a few minutes, so in practice about 15 clean minutes is the most that nearly every patient reaches.
- **Every patient has at least 10 raw minutes,** so 10 clean minutes is safe for almost everyone.

**Questions:**
6. **Keep 5 minutes as the main analysis?** PC1 recommends yes: it is decided, and changing the main analysis would affect the preregistration.
7. **Add a planned comparison with a longer equal cap?** For example 15 or 20 clean minutes per patient, every patient capped at the same number, with patients below the cap reported per group. If yes:
   - Which value: 10, 15 or 20?
   - A second package `package_v2_<N>min`? It would be about 3-4x larger for the diagnosis part, roughly 25-40 GB more.
   - Which models and folds run it, so it doesn't overrun the screening budget?
8. **Alternatively, use all minutes with per-patient balanced sampling?** For example the same number of windows drawn per patient per epoch. That uses more of the data without letting long recordings dominate, but it needs the TUEG Y seizure cut (phase 2) first and a training-code change. Worth planning for a later phase?
9. **Prompt 05 timing.** PC1 suggests building the 5-minute package now, as released. Any longer-cap package would be a new prompt.

## Not affected

Labels, the locked split files (checkpoint 04, `LOCK.sha256` 576f9795…) and stage 1 lists are the same under every option above.
