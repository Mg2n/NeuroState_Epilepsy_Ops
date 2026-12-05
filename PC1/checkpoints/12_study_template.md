# Checkpoint: PC1 / 12_study_template

Status: DONE
Date and time: 2026-12-05 05:16
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: 450acf3 (branch claude/zealous-hawking-8ht0u0). The template was fitted from the working copy on top of 1f44b4a, before the module was committed; the code is the same.
Ops repo commit at start: 56f98df

**Headline: steps 2-6 have numbers and the tests pass ("Done when" is met). But the template as the prompt specifies it FAILS both 4 Dec rules: stability and fit to T1. A follow-up test (below) found the cause: loud artifact peaks. It also found two fixed versions that pass both rules by a wide margin. Choosing between them needs the director (see Questions).**

## What was done
- **Step 1:** `NS_DATA` user variable set to `C:\NeuroState_Fast\epilepsy\data`, with the PC1 user's OK on 5 Dec. A new shell finds `seizure/`, `windows19/` and `MANIFEST.sha256`. `NS_CKPT` is empty: 0 files, so no stray `s1_*.pt`.
- **Step 2:** overlap check of TUSZ train against T1 (all repeats, plus the run B/C extras), T2, T3 and T4, by patient ID and by TUH subject code.
- **Step 3:** `study_template.py` and 6 tests written and pushed.
  - Numbering rule: descending GEV contribution on the fitting peaks.
  - Sign rule: the electrode with the largest absolute value is positive.
- **Steps 4-6:** the template was fitted on the 300 fully independent patients, then the 5 half-splits and all 10 folds were run (runs A and C, folds 0-4). The whole run took 118 min, so nothing was cut.
- **Sensitivity:** the same fit on all 541 TUSZ train patients.
- **Follow-up, done on the PC1 user's request after the rules failed:** two fixes were tested on the same 300 patients and the same peaks:
  1. cleaner peaks;
  2. two-step fitting (per-patient maps, then group maps).

  The two best versions were then put through the fold rule. These runs only read data and compute no scores.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Study template, as specified (not committed) | `NS_WORKSPACE\epilepsy\templates\study_template.json` | 2,840 bytes, [4, 19] | `3ef3968483f8` (full: `3ef3968483f810c17a4262a3af9c5d3279ea758036f3741a84e0ecd339169021`) |
| Candidate V1 clean (not committed) | `NS_WORKSPACE\epilepsy\templates\candidates\study_template_V1_clean.json` | [4, 19] | `66eb00eba709` (full: `66eb00eba709185fc47ad7781f8bf40f919df11e5018d4abfa9c4d78d93af0e2`) |
| Candidate V3 clean + two-step (not committed) | `NS_WORKSPACE\epilepsy\templates\candidates\study_template_V3_clean_two_step.json` | [4, 19] | `97b3487dc4d1` (full: `97b3487dc4d152809d340a5c478bbfa540c7948bfa972d0be22b6cfc22f207ec`) |
| `study_template.py`, `tests/test_study_template.py` | NeuroState_V2 `experiments/epilepsy/` | 2 files | commit `450acf3` |

The template patient list stays in PC1's scratch folder and is never committed.

## Numbers that matter

All numbers come from PC1's run logs: `run12.json` (steps 4-6), `fixtest.json` (fix stability) and `foldfix.json` (fix fold rule). Aggregate only.

### Step 2: overlap (counts)

TUSZ train has 541 patients. All of them have TUH subject codes. By source: TUSZ 528, TUAB 9, TUEG 4.

| Set | Overlap with TUSZ train (ID and subject) |
|---|---|
| T1 r0 / r1 / r2 (199 each) | 0 / 0 / 0 |
| T2 (148) | 0 |
| T3 held-out (23), T3 TUEP (29) | 0, 0 |
| T4 (317) | 0 |
| TUSZ dev, TUSZ eval | 0, 0 |
| run B extra (578: TUSZ Y + TUEG Y) | **232** |
| run C extra (1,727) | **241** (includes the 232) |

- Left out of the template: 241.
- **Template patients: 300.** 298 of them have background GFP peaks.

### Step 4: the template (as specified)
- 298 patients, 1,000,000 peaks, n_init 100, seed 0; 11.1 min.
- GEV 0.463 from k-means; backfit 0.424.
- Per-map GEV contribution: 0.151 / 0.129 / 0.098 / 0.045.

|Koenig similarity |r| | A | B | C | D | closest |
|---|---|---|---|---|---|
| map 1 | 0.605 | 0.609 | 0.077 | 0.054 | B (A almost tied) |
| map 2 | 0.260 | 0.128 | 0.514 | 0.047 | C |
| map 3 | 0.048 | 0.465 | 0.382 | 0.099 | B |
| map 4 | 0.283 | 0.162 | 0.084 | 0.222 | A |

### Step 5: half-splits (150 patients each, same settings), |r| to the template. Rule: all ≥ 0.90.
| Seed | map 1 | map 2 | map 3 | map 4 | GEV |
|---|---|---|---|---|---|
| 1 | 0.986 | **0.469** | 0.930 | 0.996 | 0.463 |
| 2 | 0.903 | **0.460** | **0.273** | **0.141** | 0.424 |
| 3 | 0.959 | **0.470** | 0.931 | 0.980 | 0.456 |
| 4 | 0.991 | 0.995 | 0.933 | **0.013** | 0.543 |
| 5 | 0.996 | **0.425** | 0.914 | **0.289** | 0.428 |

- **FAIL.** The minimum is 0.013. Only map 1 passes in all 5 splits.

### Step 6: fit to the T1 training EEG (T1 r0, each fold's training patients only)

Columns:
- (a) the template backfitted;
- (b) the fold's own maps (`fit_fold_maps`, 200k peaks).

Rule: (a) is at most 0.05 below (b).

| Fold | Patients | (a) template GEV | (b) fold-maps GEV | gap (b−a) | Rule | fold→template |r| maps 1-4 |
|---|---|---|---|---|---|---|
| A0 | 135 | 0.204 | 0.442 | 0.238 | FAIL | 0.829 / 0.337 / 0.096 / 0.988 |
| A1 | 135 | 0.131 | 0.592 | 0.460 | FAIL | 0.373 / 0.363 / 0.085 / 0.065 |
| A2 | 135 | 0.144 | 0.602 | 0.458 | FAIL | 0.812 / 0.358 / 0.106 / 0.067 |
| A3 | 135 | 0.239 | 0.451 | 0.212 | FAIL | 0.916 / 0.221 / 0.283 / 0.975 |
| A4 | 136 | 0.150 | 0.551 | 0.401 | FAIL | 0.345 / 0.351 / 0.085 / 0.098 |
| C0 | 1,859 | 0.268 | 0.502 | 0.234 | FAIL | 0.877 / 0.365 / 0.244 / 0.161 |
| C1 | 1,859 | 0.263 | 0.522 | 0.259 | FAIL | 0.865 / 0.368 / 0.238 / 0.167 |
| C2 | 1,859 | 0.263 | 0.494 | 0.231 | FAIL | 0.874 / 0.371 / 0.238 / 0.166 |
| C3 | 1,859 | 0.263 | 0.511 | 0.248 | FAIL | 0.859 / 0.373 / 0.250 / 0.144 |
| C4 | 1,860 | 0.251 | 0.481 | 0.230 | FAIL | 0.911 / 0.366 / 0.224 / 0.159 |

**FAIL in all 10 folds.**

### Sensitivity: all 541 TUSZ train patients
- 538 patients have peaks.
- GEV 0.379.
- |r| to the 300-patient template: 0.980 / 0.994 / 0.958 / **0.008**.
- Maps 1-3 agree; map 4, the unstable one, does not.

### Follow-up: why the template fails, and two fixes that pass

**Cause: loud artifact peaks.** The cleaning step scales each patient by its median GFP and drops peaks above 2.5 × the median. That removes only 5.4% of the 1M peaks, yet it reverses which maps explain the data:

| Maps | GEV on all peaks | GEV after dropping the loudest 5.4% |
|---|---|---|
| Template as specified | 0.424 | 0.271 |
| Koenig 2002 (fixed, nothing fitted) | 0.227 | 0.537 |

The specified template is mostly fitted to the loudest few percent of peaks (most likely blinks, muscle and electrode pops). Modified k-means weights each peak by its amplitude, so a few loud moments dominate.

**Stability of the fixes.** Same 300 patients, same peaks, same 5 half-split seeds, n_init 100. V0 is the method as specified, re-run under the same setup as a control. It reproduces the study template exactly (|r| 1.000 for every map).

| Version | Lowest |r| over 5 × 4 | Maps passing in all splits | Rule (all ≥ 0.90) | GEV on clean peaks | Koenig |r| A / B / C / D |
|---|---|---|---|---|---|---|
| V0 as specified (control) | 0.054 | 1 / 4 | FAIL | 0.271 | 0.61 / 0.51 / 0.47 / 0.22 |
| V1 clean peaks | 0.964 | 4 / 4 | PASS | 0.585 | 0.93 / 0.90 / 0.62 / 0.82 |
| V2 two-step (raw peaks) | 0.987 | 4 / 4 | PASS | 0.582 | 0.91 / 0.88 / 0.46 / 0.87 |
| V3 clean + two-step | 0.968 | 4 / 4 | PASS | 0.584 | 0.88 / 0.91 / 0.87 / 0.50 |

Methods:
- **Clean:** per patient, divide by the median GFP and drop peaks with GFP above 2.5 × the median.
- **Two-step:** 4 maps per patient (n_init 10, patients with at least 200 peaks), then 4 group maps from the 298 × 4 patient maps (n_init 100).
- In this test each half reuses its patients' ~3.3k peaks each, about 0.5M per half, where step 5 used up to 1M per half. The control shows the same failure pattern as step 5 either way.

**Fold rule for V1 and V3.** The setup is the same as step 6, except each fold's 200k peaks are cleaned the same way. The fold maps are pooled modified k-means on them (n_init 20, as in `fit_fold_maps`). All GEVs are measured on the cleaned fold peaks.

| Fold | Fold-maps GEV | V1 GEV (gap) | V3 GEV (gap) | Koenig GEV (gap) | V3 fold→template |r| maps 1-4 |
|---|---|---|---|---|---|
| A0 | 0.609 | 0.608 (0.001) | 0.607 (0.002) | 0.564 (0.045) | 0.934 / 0.888 / 0.808 / 0.915 |
| A1 | 0.607 | 0.605 (0.002) | 0.605 (0.002) | 0.564 (0.043) | 0.978 / 0.977 / 0.984 / 0.733 |
| A2 | 0.598 | 0.597 (0.001) | 0.596 (0.002) | 0.556 (0.042) | 0.990 / 0.959 / 0.983 / 0.934 |
| A3 | 0.604 | 0.603 (0.001) | 0.602 (0.002) | 0.558 (0.046) | 0.990 / 0.959 / 0.981 / 0.976 |
| A4 | 0.599 | 0.598 (0.001) | 0.598 (0.002) | 0.553 (0.046) | 0.988 / 0.993 / 0.997 / 0.843 |
| C0 | 0.631 | 0.625 (0.006) | 0.623 (0.008) | 0.603 (0.027) | 0.982 / 0.979 / 0.990 / 0.614 |
| C1 | 0.630 | 0.625 (0.005) | 0.623 (0.008) | 0.604 (0.027) | 0.984 / 0.995 / 0.973 / 0.632 |
| C2 | 0.630 | 0.624 (0.006) | 0.622 (0.008) | 0.603 (0.027) | 0.979 / 0.978 / 0.993 / 0.608 |
| C3 | 0.630 | 0.624 (0.006) | 0.622 (0.008) | 0.603 (0.027) | 0.980 / 0.964 / 0.990 / 0.637 |
| C4 | 0.630 | 0.625 (0.005) | 0.622 (0.008) | 0.603 (0.027) | 0.988 / 0.995 / 0.960 / 0.682 |

- **V1 and V3 PASS the fold rule in all 10 folds,** with gaps of 0.008 or less against the 0.05 limit.
- The fixed Koenig maps would also pass, but only just in run A (gaps 0.042-0.046).
- V1's fold→template |r| for map 4 is lower than V3's: 0.57 / 0.71 in A1 / A4, and 0.43-0.52 in run C.
- The fold maps' map 4 is the part that moves. Those are single pooled fits with n_init 20, the method that just failed stability. The templates themselves passed stability.

Timings:
- Fix stability test: 134 min. V1 fits take about 13-25 min each; two-step fits take about 1 min.
- Fold-rule test: 54 min.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate counts and summary numbers only, no patient IDs, no per-patient values, names only |
| Tests (`pytest experiments/epilepsy/tests --basetemp` in the workspace) | 306 passed, 0 failed, 7 skipped (details below) |
| New tests `test_study_template.py` | 6 passed |
| Overlap of the template patients with T1-T4 | 0 (241 run B/C extras left out) |
| Seizure windows in the template fit | none (only `y == 0` windows are read; tested with a spy loader) |
| Rule 1: stability, all ≥ 0.90 (template as specified) | **FAIL** (minimum 0.013) |
| Rule 2: fold gap ≤ 0.05 (template as specified) | **FAIL** (10 / 10 folds, gaps 0.21-0.46) |
| Rules 1 and 2 for V1 clean / V3 clean + two-step | **PASS / PASS** (minimum 0.964 / 0.968; largest gap 0.006 / 0.008) |

Test details:
- The first full run had 1 failure, `test_runner.py::test_pool_claims_earliest_wins`. That shell did not have git on its PATH. With git on the PATH the test passes, so the total is 305 + 1.

## Code pushed to NeuroState_V2
- `450acf3`: `study_template.py`, the study microstate template. It provides:
  - fit (background windows only, up to 1M peaks, n_init 100, fixed numbering and sign rules);
  - save/load with a SHA-256 check;
  - `match`;
  - `backfit_gev`;
  - `tests/test_study_template.py`.

  The template file is not committed.
- The cleaning and two-step variants exist only in PC1's scratch scripts. They are not in `study_template.py` until the director decides.

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **Both 4 Dec rules fail for the template as specified** (tables above).
- **Template patients.** PC1 used the 300 TUSZ train patients who are in no T1-T4 set, including the run B/C training extras. Step 2 says "every patient in T1 (all repeats)", and the run B/C extras are T1 training patients for runs B and C. The 541-patient fit is reported as a sensitivity analysis.
- **The follow-up test is extra work beyond the prompt,** done at the PC1 user's request. It is a diagnostic only: no labels, no scores. Its half-splits used about 0.5M peaks per half instead of up to 1M (noted above).
- **2 of the 300 template patients have no background GFP peaks,** so the fit used 298.

## Questions for the director
1. **Which template should the study use?** The specified version fails both rules. PC1 recommends **V3 (clean + two-step)**, SHA-256 `97b3487d…07ec`:
   - it passes both rules;
   - it is the most stable fit of the fold maps in run C (map 4 |r| 0.61-0.68 vs 0.43-0.52 for V1);
   - two-step (individual, then group) is the usual method in microstate papers;
   - it takes about 1 min to fit.

   **V1 (clean only)**, SHA-256 `66eb00eb…f0e2`, is the simpler alternative. Its Koenig likeness differs: weakest B 0.62, against weakest D 0.50 for V3.

   If one is approved, PC1 will add it to `study_template.py` with a test, refit, and send the final SHA-256. This is a change to the preregistered template method, so it may need an amendment note.
2. **Does the cleaning rule apply anywhere else?** If the template is fitted on cleaned peaks, should backfitting for features (PC4's `microstate_lr`, hybrid / seqcnn inputs) also skip samples with GFP above 2.5 × the patient's median, or label every sample? Labels are correlation-based, so scale doesn't matter; the question is only about very loud samples. This would be a PC4 / PC5 change; PC1 has not touched their files.
3. **300 vs 541 patients:** confirm leaving out the 241 run B/C extras (the primary choice above), or use all 541.
4. **Koenig as a secondary analysis:** the fixed Koenig maps explain 0.027-0.046 less than the fold maps on cleaned peaks, inside the 0.05 limit. Is this still wanted as the secondary analysis?

## Next
- PC1/13 (stage 1 seed 0: EEGNet, Deep4, Shallow, LaBraM) does not use microstate maps and can run. It needs the PC1 user's OK for the LaBraM weights download.
- The template choice (Question 1) blocks only the microstate-based models (microstates_lr, hybrid, seqcnn).
