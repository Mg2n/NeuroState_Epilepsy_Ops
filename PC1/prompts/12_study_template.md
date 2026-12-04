# PC1 / 12: the study microstate template and its checks

Phase: 1
Depends on: `PC1/checkpoints/11_koenig_template.md`; `shared/DECISIONS.md` has the 4 Dec entry "Microstate maps: one study template"
Writes code to: NeuroState_V2 `experiments/epilepsy/study_template.py` and `tests/test_study_template.py` (new, PC1's). Don't change PC3's or PC4's files: describe any change they need under *Questions for the director*.

## Goal

Replace Koenig ordering with one study template (decided 4 Dec): fit it once on independent patients, show it is stable, and show it describes the T1 training EEG about as well as per-fold maps. No labels are used anywhere in this prompt, and no score is computed.

## Steps

1. **`NS_DATA`** (from the old 12): with the PC1 user's OK, set the user variable to `C:\NeuroState_Fast\epilepsy\data`; new shell; check `seizure/`, `windows19/`, `MANIFEST.sha256` are found. List `NS_CKPT` (names only) and confirm no stray `s1_*.pt`.
2. **Overlap check:** TUSZ train patients (stage 1 list) against every patient in T1 (all repeats), T2, T3 and T4, by patient ID and, where the package has it, by the TUH subject number. Report counts only. Any overlapping patient is left out of the template.
3. **`study_template.py`:**
   - `fit_template(pids, seed, max_peaks=1_000_000, n_init=100)`: background windows only (`y == 0`), derived `x_ms` (the stage 1 cache), equal peaks per patient (the same water-filling as PC4's `fit_fold_maps`; reuse its helpers, don't copy), modified k-means K = 4 with PC4's / the existing `msx.fit_maps`. Maps numbered 1-4 in a fixed rule (for example by descending GEV contribution), sign fixed by a rule (for example the largest Fp1-Oz difference positive): say which.
   - `save_template` / `load_template` (JSON: maps, channel order, GEV, n patients, n peaks, seed, code commit; SHA-256 printed). Path: `NS_WORKSPACE\epilepsy\templates\study_template.json`.
   - `match(maps, template)` → order and |r| (one-to-one, `linear_sum_assignment`, polarity ignored), and `backfit_gev(template, windows)`.
   - Tests on the fake package: no seizure window is used; same seed gives the same template; a shuffled, sign-flipped template comes back in order with |r| = 1.
4. **Fit** the template on the step 2 patients. Report GEV, n patients, n peaks, run time, and the 4x4 |r| against Koenig (closest Koenig map per template map).
5. **Stability:** 5 random half-splits of the same patients (seeds 1-5), fit each half with the same settings, match to the template: the 5 x 4 table of |r|. Rule (4 Dec): all >= 0.90.
6. **Fit to the T1 training EEG** (stored `x_ms`, repeat 0, folds 0-4, runs A and C, training patients of each fold only): (a) GEV of the template backfitted to those windows; (b) GEV of that fold's own maps from PC4's `fit_fold_maps` (current function, 200k cap); (c) |r| of each fold map to its matched template map. Rule (4 Dec): (a) no more than 0.05 below (b) in every fold. Run C fits take a few minutes each; if the whole step would take over 2 hours, do run A and folds 0-1 of run C and say so.
7. Commit and push `study_template.py` and its tests. **The template file is not committed** (decided 4 Dec); record its SHA-256 in the checkpoint.

## Done when

- Steps 2-6 have numbers; tests pass (`pytest ... --basetemp` inside the workspace).

## Checkpoint must include

- Overlap counts; template GEV and its Koenig |r| matrix; the half-split table; the fold table (GEV template vs fold maps, and fold-to-template |r|) with pass / fail against both rules; template SHA-256; commit hash; test counts.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
