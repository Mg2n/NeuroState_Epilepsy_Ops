# Checkpoint: PC4 / 01_level0_and_checks.md

Status: DONE
Date and time: 2026-11-29 23:10 (local); push completed 2026-12-03
Machine: PC4 (NVIDIA GeForce RTX 2060, 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: a14d6ab72f7896cd5ae1da27220d48b899edc662 (branch claude/zealous-hawking-8ht0u0, pushed 3 Dec on top of 15e4510). Originally committed locally as bd2b6b2 on top of 0c6fba7.
Ops repo commit at start: 354fd91

**Update 3 Dec 2026: pushed, status PARTIAL -> DONE.** `Mg2n` now has write access to NeuroState_V2. The two local commits were rebased onto the branch tip `15e4510` (PC1/06-07 code) without conflicts. The full test suite then passed (**90 passed, 0 failed**, 125.4 s), and the privacy check on the two commits passed (12 code / text files; the pattern search printed nothing). Pushed `15e4510..a14d6ab`. The code is the same as before; only the commit hashes changed with the rebase: `e6a212e` (was `bdb9e59`) and `a14d6ab` (was `bd2b6b2`). The text below is the original report of 29 Nov.

**Why PARTIAL:** everything in *Done when* is met (all tests pass; one Level 0 job and both checks ran end to end on the fake package). Step 9 failed: the GitHub account on PC4 (`Mg2n`) has no write access to `Mohammed-T-AlQarni/NeuroState_V2` (HTTP 403). The two commits exist only on PC4. Once access is granted, PC4 only needs to `git pull --rebase` and push; nothing has to be rerun.

**PC4 user's decision (29 Nov, after the 403):** the push is **skipped for now**. The PC4 user will not request collaborator access or fork the repo at this time. The code stays as local commits on PC4 until the director sets a way to deliver it (question 1). Per root `CLAUDE.md`, PARTIAL doesn't make this prompt the next one to run, so PC4 continues with `02_merge_code` when its dependencies are met. The code is not copied into this ops repo: that repo carries text only (`CLAUDE.md`, *Where you may write*).

## What was done
- Pulled NeuroState_V2 (`0c6fba7`). Read `experiments/microstates.py` and the baselines in `experiments/run_experiment.py`, and reused them: GFP peaks, modified k-means, 24 features, `LogisticRegression(C=0.5, balanced)` after `StandardScaler`.
- `level0/spectral.py`: 179 features per patient (relative band power, spectral entropy, coherence of 13 channel pairs), `spectral_lr` and `spectral_gbm` (LightGBM 4.7.0, installed in the venv). Features are cached per package in `NS_RESULTS/features/` (local only).
- `level0/microstate_lr.py`: maps from the training patients of the fold only (K = 4, n_init 20, at most 1500 GFP peaks per patient), backfitting, the 24 features, LR.
- `level0/run_l0.py`: `python -m experiments.epilepsy.level0.run_l0 --job l0_<model>_<run>_r<r>_f<f>`. It checks the split lock, assembles patients (local stand-in for PC3's `jobs.py`), predicts validation, T1, T2 and T3 patients (`prob`, `prob_1m` ... `prob_10m`) and writes the standard results folder. It never prints metrics (rule 14a) and refuses an existing job folder (rule 15).
- `checks/side_variables.py` (no EEG; runs A-C x 3 repeats x 5 folds) and `checks/dataset_detector.py` (3 pairs, spectral features + LightGBM, patient-level 5-fold CV). Both report AUC with a stratified bootstrap 95% interval.
- `tests/_jobs_local.py`: the local stand-in for PC3's `jobs.py` and `scoring.py`, in `tests/` only as the prompt says. Level 0 switches to PC3's modules automatically once they exist and records which one it used in `results.json`.
- 20 new tests (`test_level0.py`, `test_checks.py`). The full suite passes. Timing measured on the fake package and extrapolated.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `level0/__init__.py` | NeuroState_V2 `experiments/epilepsy/` | 106 B | 581528db4683 |
| `level0/common.py` | same | 6,028 B | ecd3c90d2906 |
| `level0/spectral.py` | same | 6,717 B | e135df2b9555 |
| `level0/microstate_lr.py` | same | 4,833 B | c4fb259ba52f |
| `level0/run_l0.py` | same | 7,589 B | a6bd1394523f |
| `level0/requirements_level0.txt` | same | 202 B (`lightgbm==4.7.0`) | 507936fa006d |
| `checks/__init__.py` | same | 71 B | 8669d68d96fe |
| `checks/side_variables.py` | same | 5,167 B | 7c057e1b1858 |
| `checks/dataset_detector.py` | same | 4,279 B | d86752aff38f |
| `tests/_jobs_local.py` | same | 5,703 B | f1947d743c07 |
| `tests/test_level0.py` | same | 8,657 B, 17 tests | b9be1b9de603 |
| `tests/test_checks.py` | same | 1,902 B, 3 tests | 103327b56618 |
| Fake-package runs (jobs, checks, timing) | `%NS_WORKSPACE%\tools\` (local, not in git, fake data only) | - | - |

(12 files, 1,120 lines added. Checksums are of the Windows working copy.)

## Numbers that matter

**Tests** (`python -m pytest experiments/epilepsy/tests -q`): **84 passed, 0 failed** (62.2 s). That is 64 existing and 20 new.

**Timing on the fake package** (one fold job per run, full settings; from the timing run's output, `%NS_WORKSPACE%\tools\timing_l0.txt`). The fake package has 30-60 windows per patient; fit = training patients of the fold.

| Job (fake data) | Fit patients | All patients in job | Wall s | Features s | Map fit s | Model fit s |
|---|---|---|---|---|---|---|
| spectral_lr A (feature cache cold, incl. imports) | 16 | 31 | 19.3 | 2.05 | - | 0.27 |
| spectral_lr B / C | 26 / 36 | 41 / 51 | 0.9 / 0.9 | 0.75 / 0.80 | - | 0.03 / 0.01 |
| spectral_gbm A / B / C | 16 / 26 / 36 | 31 / 41 / 51 | 0.5 / 0.2 / 0.2 | 0.05 / 0.05 / 0.03 | - | 0.35 / 0.02 / 0.02 |
| microstates_lr A / B / C | 16 / 26 / 36 | 31 / 41 / 51 | 15.8 / 36.3 / 49.1 | 0.93 / 0.74 / 0.92 | 14.8 / 35.5 / 48.1 | 0.01 |
| side_variables (3 runs x 3 repeats x 5 folds) | | | 29.3 | | | |
| dataset_detector (3 pairs) | | | 11.5 | | | |

Unit costs on the i7-10700 (same output): spectral features 0.25 ms per window; microstate backfit 0.36 ms per window; GFP peaks 0.057 ms per window. Modified k-means (K 4, n_init 20) on pooled peaks: 30,000 peaks 18.3 s, 60,000 peaks 53.5 s, 120,000 peaks 111.9 s, so about **0.93 ms per peak** and roughly linear above 60,000.

**Extrapolation to the real package** (M = 14 proposed in PC1/05, so 210 windows per patient; every patient reaches the 1,500-peak cap; fit about 135 / 713 / 1,864 patients for runs A / B / C, from TUEP 199, run B extra 578, run C extra 1,729; plus about 24 val, 40 T1, 148 T2, 29 T3 per job). Estimates only:

| Model | Run A per job | Run B per job | Run C per job | All 45 jobs (3 runs x 3 repeats x 5 folds) |
|---|---|---|---|---|
| spectral features (once per package, cached) | about 3-4 min in total: 2,414 patients x 210 windows x 0.25 ms = 2 min CPU, plus about 10 GB read from the HDD | | | |
| spectral_lr / spectral_gbm | seconds | seconds | under 1 min | well under 1 h per model |
| microstates_lr | about 4 min (map fit 3.1 min) | about 18.5 min (map fit 16.6 min) | about 48 min (map fit 43 min, 2.8 M peaks) | **about 17-18 h** (screening r0 only: about 6 h) |

## Choices the plan didn't specify (details under *Questions*)
- **Coherence pairs (13):** 8 left-right homologous pairs FP1-FP2, F7-F8, F3-F4, T3-T4, C3-C4, T5-T6, P3-P4, O1-O2; 5 front-back pairs F3-P3, F4-P4, FZ-PZ, T3-T5, T4-T6.
- **Spectra:** 2-s Hann segments, 50% overlap inside each 4-s window (0.5 Hz bins), auto- and cross-spectra averaged over the patient's segments. Bands delta 1-4, theta 4-8, alpha 8-13, beta 13-30, gamma 30-40 Hz (half-open, gamma includes 40 Hz). Relative power is the share of 1-40 Hz power. Entropy is normalised by log(number of 1-40 Hz bins).
- **spectral_lr:** `StandardScaler` + `LogisticRegression(C=0.5, class_weight="balanced", max_iter=5000)`; C 0.5 copied from the microstate LR.
- **spectral_gbm (and the dataset detector):** LightGBM `n_estimators 300, learning_rate 0.05, num_leaves 15, min_child_samples 10, subsample 0.8 (freq 1), colsample_bytree 0.8, class_weight balanced, deterministic, n_jobs 4, random_state = fold seed`.
- **Microstates on windows:** windows whose `start_s` follow each other by 4 s are joined into one continuous run. Segments and transitions never cross a gap. GFP peaks are found window by window, then a random 1,500 per patient is kept (fold seed).
- **Fit vs validation:** Level 0 fits on the training folds minus the validation patients (like the deep models), and writes the validation predictions to `val_predictions.csv` for threshold choice. The microstate maps are fitted on the same fit set, so no validation, T1, T2 or T3 patient is used (tested).
- **T3 rows:** each job writes T3 rows for all T3 held-out patients plus the T3-TUEP patients in its own T1 test fold (those also have a T1 row).
- **Side variables:** LightGBM (`200 trees, lr 0.05, 7 leaves, min_child_samples 5, balanced`). It is fitted on fit + validation patients and scored on the T1 test patients, with out-of-fold scores pooled per repeat.
- **Dataset detector:** the T2 (TUAB eval) and T3 held-out patients are left out, so the TUAB side is the TUAB train normals only. TUEP patients are used in its CV; it is a check and is never used for any model choice.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC4/` text files staged; the patient-code pattern search printed nothing; no per-patient table |
| Privacy check on both NeuroState_V2 commits | passed: 12 code / text files only; the pattern search printed nothing; no data file types |
| Tests (`pytest experiments/epilepsy/tests -q`) | 84 passed, 0 failed |
| One Level 0 job end to end on the fake package (CLI) | yes: `l0_spectral_lr_A_r0_f0`, `l0_spectral_gbm_B_r0_f0`, `l0_microstates_lr_C_r0_f0`; each wrote `results.json`, `fold_metrics.csv`, `oof_predictions.csv`, `val_predictions.csv`, `log.txt` |
| Both checks end to end on the fake package (CLI) | yes: `side_variables` (7 side variables; `duration_min` and `n_recordings` not in `meta.csv`) and `dataset_detector` (3 pairs), each wrote `summary.json` |
| Maps fitted without validation / test patients (asserted on the pid lists) | yes (test) |
| No test or validation patient in a training set, runs A-C | yes (test) |
| Same job twice gives identical predictions | yes (test, `spectral_gbm`) |
| A changed split file stops the job (lock check) | yes (test) |
| An existing job folder is never overwritten | yes (test) |
| Side-variable pipeline on fake data against a permutation null (rows shuffled across patients, 20 times, run C r0) | null AUC mean 0.486 (sd 0.148). The unshuffled fake run gave 0.69 / 0.67 / 0.84 (runs A / B / C, mean of 3 repeats), from chance associations among the 24 fake TUEP patients (single fake variables reach AUC 0.29-0.71). **Fake-data AUCs mean nothing**; this only shows the pipeline doesn't leak. |

## Code pushed to NeuroState_V2
**Pushed 3 Dec 2026** to `claude/zealous-hawking-8ht0u0` (`15e4510..a14d6ab`):
- `e6a212e995d6b41683860918e632abfca05b5565` epilepsy: Level 0 models (spectral LR / LightGBM, microstates LR), run_l0 job runner, tests (PC4/01)
- `a14d6ab72f7896cd5ae1da27220d48b899edc662` epilepsy: shortcut checks (side-variable model, dataset detector) and tests (PC4/01)

(On 29 Nov these were local commits `bdb9e59` / `bd2b6b2`; the push was refused with HTTP 403 until write access was granted.)

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **Push to NeuroState_V2 refused:** `Permission to Mohammed-T-AlQarni/NeuroState_V2.git denied to Mg2n` (403). The PC4 user's GitHub account needs write access (collaborator) to that repo. Until then, PC4's code is on PC4 only.
- LightGBM 4.7.0 was added to the PC4 venv (`pip install lightgbm`; nothing else changed). It isn't in `requirements_reference.txt` (owned by PC1). I listed it in a new `level0/requirements_level0.txt`, owned by PC4.
- PC3's `jobs.py` and `scoring.py` don't exist yet. The local stand-in's interface (`parse_job_id`, `assemble(job, data)` -> `fit / val / t1 / t2 / t3` PatientSets, `patient_metrics`, `bootstrap_ci`) is my guess at PC3's. If PC3's differs, `level0/common.py: job_api()` is the one place to adapt.
- `meta.csv` (interface of 28 Nov) has no raw recording duration and no number of recordings. The side-variable model uses `minutes` and `n_windows`, which are capped at M, so they're only a partial stand-in. The code picks up `duration_min` and `n_recordings` automatically if the package has them.
- Git isn't on PATH on PC4, so `code_commit()` reads `.git` directly when `git` is missing (`results.json` still gets the hash).
- The timing script and fake-package runs live outside the repo (scratch script; outputs in `%NS_WORKSPACE%\tools\`).

## Questions for the director
1. **How should PC4's code reach NeuroState_V2?** The PC4 account (`Mg2n`) can't push to `Mohammed-T-AlQarni/NeuroState_V2`, and the PC4 user has chosen not to request access or fork for now. Options: the repo owner adds `Mg2n` as a collaborator, or the director names another route. Until then, `bdb9e59` and `bd2b6b2` stay on PC4 only, and other PCs can't import `level0/` or `checks/`.
2. **Microstate map fitting for runs B and C is slow** with the plan's settings (1,500 peaks per patient pooled over all training patients): about 43 min per run C job, about 17-18 h for all 45 microstate jobs on PC4's CPU. Options, to be decided before any result: (a) keep as is; (b) cap the pooled peaks per fold (e.g. 200,000, drawn equally per patient: about 3 min per job); (c) fit maps on the TUEP training patients only and backfit everyone. (b) or (c) also stop run C's 1,151 TUAB normals from dominating the maps.
3. Please confirm or change the choices listed above: coherence pairs, spectral method and bands, `C = 0.5` for `spectral_lr`, LightGBM settings, joining windows into runs for microstates, Level 0 fitted on training folds minus validation.
4. **Side variables:** can PC1 add the raw recording duration (`duration_min`) and the number of recordings per patient (`n_recordings`) to `meta.csv` in the package (prompt 06)? The prompt asks for both, and the code uses them as soon as they're there.
5. **Dataset detector:** OK to use TUEP patients in its cross-validation (it's a check only), and to leave out T2 / T3 held-out patients so the TUAB side is TUAB train only?
6. **PC3:** please align `jobs.py` / `scoring.py` with the stand-in's calls above, or tell PC4 the real interface so `job_api()` can be adapted.

## Next
- Push of the two NeuroState_V2 commits: done on 3 Dec (`e6a212e`, `a14d6ab`). Not done yet: the 200,000-peak cap for microstate maps (director's answer, 30 Nov), which is left for the next PC4 prompt that changes Level 0 code.
- `PC4/02_merge_code` waits for PC3 checkpoint 01 (and this checkpoint).
- Before the package arrives: free D: to at least 60 GB; install 7-Zip and Google Drive for desktop; accept and sync `NeuroState_Transfer`.
