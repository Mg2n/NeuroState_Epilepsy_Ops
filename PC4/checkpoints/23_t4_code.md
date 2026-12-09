# Checkpoint: PC4 / 23_t4_code.md

Status: DONE
Date and time: 2026-12-10 01:06, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **code at `ff792f4`** (`ff792f486330d10b02a693babd2c3936de7af3fb`, branch `claude/zealous-hawking-8ht0u0`, pushed), on top of `c5a4fbb`. **This is the commit for every `t4` job (PC1/25, PC2/11, PC4/24) and for `t4_analysis.py` in PC4/24 and PC4/25** (DECISIONS 10 Dec (5)).

Ops repo commit at start: `43a9e39`

**No real T4 row was read. No T4 number, no validation number.** All jobs and analyses ran on the fake package and planted folders. On the real package only file lists, manifest hashes and patient counts were read (step 1).

## Step 1: check first (passed)
- **windows10 for runs A and B.** For every repeat-0 fold (0-4), the fit, validation and T1 patients in `windows10/` are the same as in `windows19/`:
  - run A: fit 135-136, validation 24, T1 39-40;
  - run B: fit 713-714 listed, 710-711 with windows; the same 3 TUSZ extras have no windows in either folder (PC1/06, already dropped from every run B job).
- **T4 patients:** labels.csv groups `nigeria` and `guinea_bissau` hold 317 patients, and **316 have a `windows10` file**.
  - The one Nigeria patient without windows is the one PC1/06 documents: its only recording is under 1 minute after the 60 s skip.
  - `assemble` drops it from the T4 set and counts it (`t4_without_windows = 1` in every job's results.json). So T4 is scored on 316 / 317. See "Question for the director".
- **Package:** `MANIFEST.sha256` = `b0148b498b50…` (the PC1/15 patch, as before), `splits/LOCK.sha256` = `576f979556c2…`. The `MANIFEST.sha256` file lists 2,410 `windows10/` entries.
- **`jobs.py` before the change:** shallow, hybrid and labram t4 IDs parsed; **labram_ms and spectral_gbm did not**, and t4 jobs were refused by `run_job`. Fixed here (below).
- **Real package with the new code, counts only:**
  - every version has fit / val / T4 = 135 / 24 / 316 (run A) or 711 / 24 / 316 (hybrid B, f4);
  - the fit and validation patients equal the matching `conf_` / `s2conf_` job's in all 5 versions checked.

## Step 2: 10-channel template
- `study_template.restrict_maps`: the study template (`7c321de2…`, loaded with its pinned SHA-256) is restricted to `F7 F3 F4 F8 T3 T4 T5 T6 O1 O2`. Each map is re-referenced to the mean of those 10 channels, scaled to unit L2 norm, then rounded to 10 decimals so every machine gets the same values. It is not refitted. Map order and sign are the template's.
- **`TEMPLATE10_SHA256 = d8801265960c862097e2b20c112aceffede17fda723f5591923d3416c20901d5`**: the SHA-256 of `json.dumps` of the rounded [4, 10] list, pinned in `study_template.py`. `load_template10()` refuses any other value.
- Check on the real template: every 10-channel map has mean 0 and norm 1, and |r| = 1.000000 with the 19-channel map on the same channels.
- **Used only in t4 jobs**, by `hybrid` and `labram_ms` (`jobs.fold_maps_with_record` when `job.channels == 10`). Every 19-channel job still loads the 19-channel template exactly as before (byte check below).

## Step 3: `pre` start for 10 channels (labram, labram_ms)
- **Checkpoint:** the 19-channel `s1_labram_s<k>.pt` (labram_ms via `STAGE1_MODEL`), loaded as it is by `train.load_encoder` (strict on names and shapes). There is no new stage 1.
- **Why it loads unchanged:** LaBraM's channel position embedding is one table for all electrodes of its list: `pos_embed` [1, 129, 200], row 0 = class token. A model reads rows by electrode index (`_chan_index`, a non-saved buffer). So the 10- and 19-channel models have identical parameter names and shapes.
- **Kept, as in stage 1:**
  - temporal patch convolution (`patch_embed`), `cls_token`, `time_embed`, the 12 transformer blocks and `fc_norm`;
  - the position-embedding rows of the 10 channels F7 F3 F4 F8 T3 T4 T5 T6 O1 O2 (the same rows they used in stage 1) and of the class token.
- **Loaded but unused:** the rows of FP1 FP2 FZ C3 CZ C4 P3 PZ P4 (and of every other electrode). A 10-channel model never reads them.
- **Fresh:**
  - the output layer (`head`) and the attention pool, as in every `pre` arm;
  - labram_ms also: its microstate branch (24 features -> 32; it does not depend on the channel count) and its 10-channel maps buffer (4 x 10, set from the 10-channel template).
- This text is in `run_job.T4_PRE_START` and is written into every `pre` t4 job's results.json (`t4.pre_start`). Test: every encoder weight of the loaded 10-channel model equals the stage 1 checkpoint's; the head (labram) and the microstate branch (labram_ms) are untouched; `_chan_index` = the 10 channels' own rows.

## Steps 4 and 6: t4 jobs
- **IDs (`jobs.py`)**: only the five versions of DECISIONS 10 Dec (1), repeat 0, folds 0-4, seeds 0-4. Everything else is refused (other run, arm, repeat or model; Level 0 without its arm):
  - `t4_spectral_gbm_A_r0_f<f>_s<k>_scratch` (the PC4/24 name);
  - `t4_shallow_A_…_scratch`;
  - `t4_hybrid_B_…_scratch`;
  - `t4_labram_A_…_pre`;
  - `t4_labram_ms_A_…_pre`.
- **Units (rule 11, DECISIONS 10 Dec (5)):** `t4_s2_r0_f<f>_s<k>` (labram + labram_ms together), `t4_shallow_r0_…`, `t4_hybrid_r0_…`, `t4_l0_r0_…`. That makes 100 units, each on one machine.
  - The claim labels `t4_r0_f<f>_s<k>` in PC1/25 and PC2/11 are per-PC bookkeeping in each PC's own `claims.md`. The `unit` column of the job list is what the code checks.
- **Job list:** `python -m experiments.epilepsy.jobs --t4-list t4_jobs.csv [--machine PC1|PC2|PC4]` writes all 125 jobs, or one machine's 50 / 50 / 25, with the machine column of DECISIONS 10 Dec (5). Use it with `run_job --jobs t4_jobs.csv --machine PC1`.
- **Matching job (`jobs.matching_job`):**
  - `conf_` of the same model, run, fold, seed and arm; Level 0 without the arm;
  - labram_ms: `s2conf_labram_ms_A_r0_f<f>_s<k>_pre`.
- **Assembly (`jobs.assemble` -> `T4Assembly` fit / val / t4):**
  - fit and validation come from the same code path as every Study 1 job (`_fit_val_pids`), read from `windows10/`;
  - T4 = every Nigeria / Guinea-Bissau patient with a windows10 file;
  - leak checks: no T1-T3 test patient in fit or validation, and no T4 patient in any TUH set.
- **Seeds:** fold seed `100r + f` and network seed `fold seed + 1000k`, the same as the matching job; Level 0 model seed `fold seed + 1000k`, the same as `conf_spectral_gbm`.
- **Settings:** `run_job.build_cfg(t4 job) == build_cfg(matching job)` (test).
- **Deep jobs (`run_job.py`):**
  - predict the validation and T4 patients only;
  - `oof_predictions.csv` = T4 rows (`test` = `T4`), `val_predictions.csv` = validation rows;
  - **no `fold_metrics.csv`, no T1 / T2 / T3, no metric on T4**; the validation threshold is fixed as for every job;
  - results.json `t4` = matching job, channels, `t4_without_windows`, `scored_by_job: false`, `pre_start`.
- **Level 0 (`level0/run_l0.py`, `level0/spectral.py`)**: `t4_spectral_gbm` fits LightGBM (the same `GBM_PARAMS`, the same model seed) on spectral features from the 10 channels of `windows10/` only:
  - relative band power 10 x 5;
  - entropy 10;
  - coherence for the 7 `COH_PAIRS` with both channels among the 10 (F7-F8, F3-F4, T3-T4, T5-T6, O1-O2, T3-T5, T4-T6) x 5;
  - = 95 features, own cache folder `spectral10_<fingerprint>`.
  - Test: the 10-channel features equal the 19-channel code's features for the same 10 channels (to 1e-12).
  - It predicts val and T4 only, writes no `fold_metrics.csv`, and records the full code record (commit, dirty).
- **Completeness merge for PC1/25 and PC2/11:** `merge.py --results <folder> --jobs <that PC's t4 list> --out <dir> --final` (no `--scores`) gives 0 problems; without `--final`, every t4 job is `t4_early` (test).

## Step 5: `t4_analysis.py`
- **Gather (always):**
  - reads results.json, the validation rows and **only the `pid` and `test` columns of the T4 rows**; a test plants unreadable T4 labels and probabilities, and the gather still passes;
  - refuses: any non-t4 job folder or job-list entry, a missing or unfinished job, a t4 job not on the list, a job in two folders, mixed commits, a commit other than `--commit`, a dirty checkout, a unit split over machines, a results.json that does not match its folder, a different split lock, a wrong matching job, maps other than the pinned 10-channel template (hybrid, labram_ms), rows other than T4 / validation, a T4 set that differs between jobs, a T4 patient among the validation rows, and validation patients that differ within a fold;
  - `_rerun<k>` replaces lower reruns (listed);
  - writes `gather_report.md / .json`: counts, machines, commit; no number.
- **`--scores` (PC4/25 only):** per model, as DECISIONS 10 Dec (4):
  - patient probability = mean over the 25 jobs (jobs without a value left out);
  - threshold = mean of the 25 validation thresholds, each at 90% specificity on that job's own 10-channel validation predictions;
  - AUC with a stratified patient bootstrap 95% CI, balanced accuracy, sensitivity and specificity, for nigeria, guinea_bissau and both;
  - Study 2 pair: AUC(labram_ms) − AUC(labram), with a paired patient bootstrap CI and no p value;
  - outputs `t4_scores.csv`, `t4_pair.csv`, `t4_report.md`, `t4_analysis.json`.
- CLI: `python -m experiments.epilepsy.t4_analysis --results <folders> --data <package> --out <new dir> --commit ff792f486330d10b02a693babd2c3936de7af3fb [--scores]`; the job list defaults to the 125.

## Changed functions per file (`experiments/epilepsy/`)
- `study_template.py`: new `CH10`, `ROUND10`, `TEMPLATE10_SHA256`, `restrict_maps`, `maps10_sha256`, `load_template10`.
- `jobs.py`:
  - new `T4_VERSIONS`, `T4_PAIR`, `T4_GROUPS`, `T4_CHANNELS`, `T4_MACHINE`, `_RE_T4`, `T4Assembly`, `matching_job`, `t4_patients`, `_fit_val_pids` (factored out of `assemble`, unchanged logic), `assemble_t4`, `t4_job_list`, `main` (`--t4-list`);
  - changed: `_RE_MAIN` (no t4), `parse_job_id`, `build_job_id` (Level 0 t4 has its arm), `Job.unit` (t4 units), `assemble` (t4 -> `assemble_t4`), `fold_maps_with_record` (10-channel template for t4), `make_job_list` (t4 only for the five versions).
- `run_job.py`: new `T4_PRE_START`; changed `check_runnable` (t4 no longer refused) and `run_one` (t4: val + T4 rows, no `fold_metrics.csv`, results `t4`).
- `level0/spectral.py`: new `CH10`, `pairs_for`, `_pair_index`; changed `feature_names(channels)`, `window_spectra(x, pi, pj)`, `features_from_sums(…, pi, pj)`, `patient_features(x, channels)`, `_load_x(…, folder)`, `spectral_table(…, channels)`. The defaults are the old 19-channel behaviour.
- `level0/run_l0.py`: changed `_sets_features(…, channels)` and `run_job` (accepts `t4_spectral_gbm`; val + T4 only; no metric).
- New `t4_analysis.py`.
- Tests:
  - new `tests/test_t4.py` (62 tests);
  - `tests/_planted_template.py`: `plant` also pins the planted template's 10-channel SHA-256;
  - `tests/test_runner.py`: the t4 IDs it used are replaced by valid ones (`t4_hybrid_B_r0_f0_s2_scratch`, `t4_shallow_…`); the round-trip loop covers t4 through `t4_job_list`; the "refused" check now uses the Level 0 t4 job.

## Tests
- New: **62** in `test_t4.py`, on fake data and planted folders against hand values:
  - two validation sets with thresholds 0.95 / 0.9 by hand, so the mean threshold is 0.925;
  - T4 AUC 0.75 / 0.75 / 13/16 (labram) and 1 / 1 / 1 (labram_ms) for nigeria / guinea_bissau / both;
  - balanced accuracy 0.5 / 0.75 / 0.625 and 0.75 / 0.75 / 0.75;
  - pair differences 0.25 / 0.25 / 0.1875;
  - plus 13 refusals.
- Whole suite: **640 passed, 4 failed (the 4 known cbramod tests in `test_foundation.py`, as before), 8 skipped** (13 min 46 s). The suite ran with 61 of the 62 t4 tests. The 62nd (job-list CLI + completeness merge) was added afterwards with `jobs.main`; it passed in the `test_t4.py` run (62 / 62)..
- **Timing check, one fake t4 job per model** (fake package, 1 epoch, GPU): spectral_gbm 0.9 s, shallow 12.6 s, hybrid 2.1 s, labram pre 3.1 s, labram_ms pre 2.1 s. Every job is `done`, with only T4 and val rows, no `fold_metrics.csv`, and the right matching job.

## Byte identity (old tree `c5a4fbb` vs new, same planted world, CPU)
**91 / 91 files byte-identical.** The world was planted with the old tree's test helpers; the same scripts ran on the old tree (`git archive c5a4fbb`) and on the new code:
- Study 1: `final_analysis --scores` (8 files), `merge` with scores (5) and completeness only (2), `choice` (4).
- Study 2: `study2_analysis --scores` (9).
- Exploratory and follow-up: `explore_eegnet --scores` (5), `hybrid_vs_labram --scores` with ablation (8), `seizure_followup --scores` (8).
- **Real jobs on the fake package (CPU, 2 epochs):**
  - jobs: `conf_shallow_A`, `conf_hybrid_B` (19-channel template), `conf_labram_A_pre` (stage 1 start), `s2conf_labram_ms_A_pre`, `scr_eegnet_A`, `l0_spectral_gbm_A`, `conf_spectral_gbm_A`, `l0_spectral_lr_B`, `l0_microstates_lr_A`;
  - compared: `oof_predictions.csv`, `val_predictions.csv`, `fold_metrics.csv`, `progress.pt.prev` and results.json without times, commit and versions (41 files).
- `assemble` patient lists for 7 Study 1 / Study 2 job forms (1 file).
- So the 19-channel spectral features, the run_job / run_l0 paths and the 19-channel template use are unchanged. `stage1.py`, `train.py` and `models/` are not touched by this commit.

## Question for the director
- One T4 patient (Nigeria) has no `windows10` file: its only recording is under 1 minute after the 60 s skip (PC1/06). The code leaves it out of the T4 set and counts it (316 / 317 scored), as `fit_without_windows` does for run B. DECISIONS 30 Nov says "each patient scored on what it has"; this patient has nothing to score. **Is leaving it out (reported as 1 unscored) correct, or should it get a fixed probability?** The code needs no change if leaving it out is right.

## Next
- PC1/25 (labram, labram_ms) and PC2/11 (shallow, hybrid) at `ff792f4`; then PC4/24 (25 Level 0 t4 jobs + gather without scores); then PC4/25 only after the T1-T3 drafts and the team's go.
