# PC4 status

Phase: 5 (final tests): T4 opened once (PC4/25); two missing Study 1 secondaries scored (PC4/26); all PC4 prompts done
Last checkpoint: `26_study1_missing_secondaries` (DONE, 11 Dec). **Preregistered secondaries, descriptive, no test; scored after T1-T4 were opened; screening jobs (1 repeat, 1 seed).** At `96dd725`; 75 / 75 jobs match the PC4/10 merge; one `--scores` run; earlier units 48 / 48 unchanged.
- T1 AUC runs A / B / C: `labram` `rand` 0.552 / 0.581 / 0.554 (beside: `scratch` 0.607 / 0.626 / 0.566, `pre` 0.629 / 0.643 / 0.577); `microstates_koenig_lr` 0.563 / 0.590 / 0.497 (beside: `microstates_lr` 0.537 / 0.581 / 0.482).
- Tables with intervals, T2 and T3 in `PC4/units/study1_secondaries_2026-12-11/`.
Earlier: `25_t4_scores` (DONE, 10 Dec). **T4 opened once** (team go 10 Dec 15:20, before the T1-T3 drafts: recorded deviation) at `ff792f4`; gather 125 / 125, 0 refusals; one `--scores` run; 0 unscored (316; 1 of 317 not scorable); earlier units 42 / 42 unchanged.
- T4 AUC both sites [95% CI]: spectral_gbm 0.627 [0.567, 0.688]; shallow 0.624 [0.563, 0.684]; hybrid 0.646 [0.585, 0.706]; labram 0.582 [0.513, 0.643]; labram_ms 0.547 [0.477, 0.611]. Nigeria higher than Guinea-Bissau for every model; balanced accuracy 0.50-0.58 (thresholds from TUEP validation transfer poorly; hybrid's operating point differs by site).
- Study 2 pair (secondary, no test): labram_ms - labram -0.034 [-0.059, -0.011] both; Nigeria -0.051 [-0.079, -0.027]; Guinea-Bissau +0.003 [-0.033, +0.038].
- Tables in `PC4/units/t4_final_2026-12-10/`.
Earlier: `24_t4_level0` (DONE, 10 Dec). **No T4 or validation number.** At `ff792f4`:
- 25 Level 0 `t4_spectral_gbm_A_r0_f<f>_s<k>_scratch` jobs done on PC4 (53 s wall; fit 135-136, val 24, T4 316) in `NS_WORKSPACE\epilepsy\t4\pc4\`.
- Archives PC1/25 (`d736709c510e`) and PC2/11 (`8a9e232c8bb6`) SHA-256 equal; unpacked into `t4\pc1\`, `t4\pc2\`.
- `t4_analysis` without scores: **125 / 125, 0 refusals**, one commit, 100 units (none split), T4 316 (Nigeria 219, Guinea-Bissau 97; 1 of 317 not scorable); completeness merge `--final` 0 problems. Report in `PC4/units/t4_gather_2026-12-10/`.
Earlier: `23_t4_code` (DONE, 10 Dec). **No real T4 row read, no T4 or validation number.** NeuroState_V2 **`ff792f4`** (`ff792f486330d10b02a693babd2c3936de7af3fb`) = **the commit for every t4 job (PC1/25, PC2/11, PC4/24) and for t4_analysis in PC4/24-25**:
- Step 1 passed: windows10 for every fit / val / T1 patient of runs A and B (same as windows19); T4 = 317 patients, 316 with windows10 (1 Nigeria patient without windows, PC1/06: left out and counted; director question in the checkpoint).
- 10-channel template: study template restricted to F7 F3 F4 F8 T3 T4 T5 T6 O1 O2, mean-referenced, unit norm, rounded to 10 decimals; **TEMPLATE10_SHA256 `d8801265960c862097e2b20c112aceffede17fda723f5591923d3416c20901d5`**.
- pre start: the 19-channel `s1_labram_s<k>.pt` loads unchanged (one position-embedding table for all electrodes; the 10 channels use their own rows); head, attention pool and labram_ms's microstate branch fresh.
- t4 IDs: only the five versions (repeat 0); job list `python -m experiments.epilepsy.jobs --t4-list <csv> [--machine PCn]`; t4 jobs predict val + T4 only, no fold_metrics, no metric; Level 0 spectral_gbm on 10 channels (95 features). New `t4_analysis.py` (gather with refusals; `--scores` only in PC4/25). PC1 / PC2 completeness merge: `merge.py ... --final` (0 problems on t4 folders).
- 62 new tests (hand values); suite 640 passed (4 known cbramod failures); 91 / 91 files byte-identical to `c5a4fbb` (Study 1, Study 2, follow-up tools, 9 real fake-package jobs). Timing (fake, 1 epoch): gbm 0.9 s, shallow 12.6 s, hybrid 2.1 s, labram 3.1 s, labram_ms 2.1 s.
Earlier: `22_followups_scores` (DONE, 10 Dec). **Exploratory, added after unblinding (DECISIONS 9 Dec)**; one scored run each at `c5a4fbb`; archives PC1/24 and PC3/08 SHA-256 equal; gather 780 / 780 Study 1 jobs, 0 problems, ablation 75 / 75 (PC1 28 cuda + 2 cpu, PC3 45 cuda); seizure 20 / 20 folders. T4 not computed.
- hybrid vs LaBraM (T1, Holm over 4): (1) hybrid B pre - labram A pre -0.024 (bootstrap -0.012 [-0.067, +0.046]), Holm p 1.000; (2) side + hybrid vs side, run B +0.010, Holm 1.000; (3) side + labram vs side, run A +0.026 (+0.018 [-0.009, +0.047]), Holm 0.731; (4) microstate input zero vs as trained -0.014 (pooled bootstrap -0.057 [-0.112, -0.004]), t p 0.389, Holm 1.000. **None survives Holm.**
- T1 AUC: hybrid B pre 0.632, labram A pre 0.643, two-model average 0.648, side A + labram 0.774, hybrid with microstates zero 0.575. Cost: hybrid 83k parameters / 0.35 MB / 0.09 s CPU per recording; labram 5.87M / 23.6 MB / 1.28 s.
- Seizure detection (TUSZ eval window AUC, mean of 5 seeds, Holm over 2): hybrid 0.915 vs eegnet 0.913 (+0.002 [-0.005, +0.012], Holm 1.000); labram_ms 0.930 vs labram 0.933 (-0.003 [-0.010, +0.004], Holm 1.000). **Microstates do not improve seizure detection**; matched operating points practically equal.
- Tables in `PC4/units/followups_2026-12-10/`; earlier units unchanged (23 / 23 SHA-256).
Earlier: `21_followups_code` (DONE, 9 Dec). **No score, no real data read.** NeuroState_V2 **`c5a4fbb`** (the commit for PC1/24, PC3/08, PC4/22):
- Step 1: the trained weights are kept: `progress.pt` -> `best` (model + attention pool) in every finished job folder at `62a949d`. **Comparison 4 is possible; Holm over 4** (over 3 if any of the 75 jobs is refused).
- New: `hybrid_vs_labram.py` (comparisons 1-4 + descriptive tables), `ablation_msoff.py` (x_ms = 0, predictions only, run by PC1 / PC3), `cost_table.py`, `s1_labram_ms_s<k>` in `jobs.py` / `stage1.py` (scores nothing), `stage1_eval_predictions.py` (no metric), `seizure_followup.py` (Holm over 2).
- 56 new tests (hand values); suite 579 passed (4 known cbramod failures); Study 1, Study 2, exploratory tools and stage 1 of eegnet / hybrid / labram byte-identical to `01781ba` (34 / 34 files).
Earlier: `20_study2_scores` (DONE, 9 Dec). **Study 2 T1-T3 opened once** (team go, DECISIONS 9 Dec) at `01781ba`; gather 210 / 210, 0 problems; one `--scores` run (5.4 min). T4 not computed.
- **Primary:** T1 AUC `labram_ms` minus `labram`, run A `pre`: **-0.003** (bootstrap -0.007 [-0.033, +0.019]), corrected t -0.11, **p 0.915**, folds better / worse 6 / 8. **LaBraM-MS is not better than LaBraM.**
- T1 AUC: `labram_ms` 0.641 [0.575, 0.705], `labram` 0.648 [0.581, 0.715]; side variables run A 0.756 [0.692, 0.818].
- T2 flagged: 0.171 / 0.164; T3 combined: 0.292 / 0.310.
- Tables in `PC4/units/study2_final_2026-12-09/`; Study 1 and exploratory units unchanged (12 / 12 SHA-256).
Earlier: `19_study2_analysis_code` (DONE, 9 Dec). **No score.** NeuroState_V2 **`01781ba`** (the commit for PC4/20):
- New `study2_analysis.py`: gather = `merge --study 2`, refused on any problem or a wrong jobs list (150 confirmation jobs of run A `pre`, optionally + 60 screening); `--scores`: the primary test (`labram_ms` minus `labram`, T1 AUC, corrected t-test, paired bootstrap; one test), T1 rows, T2 / T3, short recordings, screening table, side-variable row run A; T4 not computed.
- 31 new tests (hand values); suite 524 passed (4 known cbramod failures); Study 1 tools byte-identical to `4963f98` (19 / 19).
- Archives PC1/23 and PC2/10 received (SHA-256 equal), unpacked into `NS_WORKSPACE\epilepsy\study2_confirmation\` (`pc1\`, `pc2\pred_PC2_s2conf_2026-12-09\`). Gather: **150 / 150, 75 units, one machine per unit, `62a949d`, attention, 0 problems**; with screening 210 / 210.
Earlier: `17_explore_eegnet_scores` (DONE, 9 Dec). **Exploratory, added after unblinding (DECISIONS 8 Dec)**; run once at `2aec105` (worktree), gather 300 / 300, 75 units, 0 problems.
- T1 AUC [95% CI]: hybrid scratch 0.569 [0.500, 0.637], eegnet scratch 0.569 [0.504, 0.633]; hybrid pre 0.626 [0.554, 0.697], eegnet pre 0.637 [0.565, 0.705]; side variables run B 0.725.
- hybrid vs eegnet: scratch diff -0.007 (bootstrap -0.001 [-0.054, +0.053]), p 0.768; pre -0.013 (-0.011 [-0.044, +0.022]), p 0.432; Holm p 0.863 both. **No benefit from microstates in EEGNet.**
- Machine check PC2 vs PC3 hybrid (90 jobs, no labels): 0 identical, median r 0.91 (min 0.47); 21 / 90 jobs r < 0.8.
- Tables in `PC4/units/explore_eegnet_2026-12-09/`; Study 1 outputs unchanged (8 / 8 SHA-256).
Earlier: `18_study2_choice` (DONE, 8 Dec). **Validation numbers only; no T1-T4.** NeuroState_V2 **`4963f98`**:
- `merge.py --study 2`: merges only Study 2 jobs with the same checks, every job at `62a949d`; refuses Study 1 and exploratory jobs; completeness only.
- `choice.py --study 2`: implements the preregistered rule.
- Study 1 outputs byte-identical to `2aec105` (19 / 19 files). 20 new tests; suite 493 passed (4 known cbramod failures).
- PC2/08's archive was received (SHA-256 equal) and unpacked into `NS_WORKSPACE\epilepsy\study2_screening\`. Completeness merge: **60 / 60, 0 problems**.
- **Study 2 choice: run A, `pre`** (`labram_ms` mean validation AUC 0.7028; baseline `labram` A pre 0.7125); no tie. `PC4/units/choice_s2scr_2026-12-08.json`.
Earlier: `16_explore_eegnet_code` (DONE, 8 Dec). **No real job read, no real score.** NeuroState_V2 **`2aec105`**:
- `final_analysis.py` guard (`refuse_exploratory`): refuses `results_explore_eegnet` folders, `conf_eegnet_*` folders and confirmation `eegnet` jobs in `jobs.csv`.
  - Study 1 outputs are byte-identical to `7ac01bd` (8 / 8 files, planted world).
  - The guard passes on the real Study 1 folder list (names only).
- New `explore_eegnet.py`:
  - pairs `hybrid` vs `eegnet` B over 75 units x 2 arms (seeds 0-1 PC1, seeds 2-4 PC2) and refuses on missing / machine / commit / pool / run / unexpected and other problems;
  - `--scores`: T1 rows (reusing `final_analysis.t1_row`), 2 comparisons with Holm over 2, the side-variable row for run B;
  - machine check PC2 vs PC3 `hybrid`, with no labels read;
  - every table is labelled "Exploratory, added after unblinding".
- Tests: 25 + 4 new; suite 473 passed (4 known cbramod failures); pytest temp on C:.
Earlier: `15_study1_unblinding` (DONE, 8 Dec). **Study 1 T1-T3 opened once** (team go, DECISIONS 8 Dec), at analysis commit **`7ac01bd`**.
- Run: one, exit 0, 19.7 min; 780 / 780 jobs, 0 problems. T4 stays closed; Study 2 out.
- **T1 AUC [95% CI]** of the level winners:

  | Level | Version | AUC [95% CI] |
  |---|---|---|
  | 0 | `spectral_gbm` A | 0.487 [0.422, 0.552] |
  | 1 | `shallow` A scratch | 0.585 [0.528, 0.643] |
  | 2 | `hybrid` B scratch | 0.565 [0.497, 0.632] |
  | 3 | `labram` A pre | 0.643 [0.577, 0.710] |

  - The interval excludes 0.5 for levels 1 and 3 only.
  - The side-variable reference (no EEG) is 0.709-0.756, above every EEG model.
- **Comparisons:** 41, all complete; none survives Holm (all adjusted p = 1.00).
- T2, T3 and short-recording tables are in the checkpoint. The aggregate tables are in `PC4/units/study1_final_2026-12-08/`.
Earlier:
- `14_final_analysis_code` (DONE, 8 Dec). **No score computed or read.**
- NeuroState_V2 **`ae732dc`**:
  - `final_analysis.py`, the preregistered Study 1 analysis from saved predictions. It covers: seed ensemble; pooled T1 AUC with patient bootstrap; validation threshold; T1 secondary metrics; side-variable reference rows; short recordings; T2 / T3; comparisons 1-5 with Holm.
  - It refuses T4, Study 2, mean-pool, other commits and any merge problem. Without `--scores` it only gathers.
  - Also `stats.holm`.
  - 17 new tests on planted fake folders, checked against hand computations; suite 443 passed (4 known cbramod failures).
- PC3/07's three archives received (SHA-256 = PC3's).
- **Gathering (no scores): 780 / 780 Study 1 jobs, 0 problems**: 525 confirmation (450 deep + 75 Level 0) + 255 screening.
- Ready: 41 comparisons in the Holm family and 7 confirmation versions. The exact `--scores` command is in the checkpoint.
- Director questions:
  - comparison 5's EEGNet (own choice C vs same run B);
  - the comparisons 1-2 family (late fusion in, secondary out);
  - T2 / T3 aggregation.
Earlier:
- `13_commit_equivalence` (DONE, 8 Dec).
- NeuroState_V2 **`27c9e5f`**: `merge.EQUIVALENT_COMMITS`, one entry. A Level 0 job at `e4ea966` counts as `62a949d` (DECISIONS 7 Dec, option (a)).
  - Any other pair, and a deep job at `e4ea966`, stays a commit problem.
  - The report lists where the list was used.
  - 20 new tests; suite 426 passed (4 known cbramod failures).
- PC1/21's three archives (L1, L2, L3) were received; their SHA-256s equal PC1's.
- Completeness merge (no scores), Level 0 75 + PC1 deep 180: **255 / 255, 0 problems**, one split lock. Deep jobs at `62a949d` with `attention`; Level 0 at `e4ea966`.
Earlier:
- `12_level0_confirmation` (DONE, 7 Dec):
- **Level 0 confirmation:** `spectral_gbm` run A x r0-2 x f0-4 x s0-4. **75 / 75 done** on PC4 in 1.0 min, at NeuroState_V2 **`e4ea966`**. No scores read.
- `e4ea966` adds the ID form `conf_spectral_gbm_A_r<r>_f<f>_s<k>`, with unit `conf_l0_r<r>_f<f>_s<k>`; the LightGBM seed is 100 r + f + 1000 k. The Level 0 model and feature code is unchanged. 14 new tests; suite 406 passed (4 known cbramod failures).
- Completeness merge (no scores): **75 / 75, 0 problems**.
- Archive `pred_PC4_conf_L0_2026-12-07.7z.001` (1 part, SHA-256 `79a7802ca119`), tested OK. The PC4 user uploads it by browser to `NeuroState_Transfer/predictions/`.
- Director question: Level 0 at `e4ea966` vs deep at `62a949d`. Answered 7 Dec with option (a), done in PC4/13.
Earlier:
- `11_screening_choice` (DONE, 7 Dec):
- **Study 1 screening choice**, validation AUC only, code `762eeac`, jobs at `62a949d`, 255 jobs + 30 late fusions, 0 problems:

  | Level | Choice | Validation AUC |
  |---|---|---|
  | 0 | `spectral_gbm` run A | 0.6236 |
  | 1 | `shallow` run A scratch | 0.7181 |
  | 2 | `hybrid` run B scratch | 0.7125 |
  | 3 | `labram` run A pre | 0.7111 |

  Copied to `PC4/units/choice_scr_2026-12-07.json`.
- Secondary versions (Koenig, LaBraM `rand`) are excluded from candidates (`762eeac`, fixed before the run); it changed nothing.
- Grep: no T1-T4 in any output.
Earlier:
- `10_level0_one_commit` (DONE, 7 Dec):
  - All 60 Level 0 screening jobs rerun at **`62a949d`**: 10 `_rerun2` (run A spectral), 50 `_rerun1`; 60 / 60 done on PC4 in 48.8 min; no scores read.
  - Completeness merge (no scores) over `screening_all` + `NS_RESULTS`: **255 / 255, 0 problems, late fusion 30 / 30**; 70 earlier Level 0 runs superseded.
Earlier:
- `09_choice_only_tool` (DONE, 7 Dec): NeuroState_V2 **`f895f70`**: `choice.py`, a screening choice from validation predictions only (T1-T4 never read); it refuses on any merge problem. 391 tests passed (4 known cbramod failures).
- The 3 attention screening archives were received, SHA-256 equal to their senders', and unpacked into `NS_WORKSPACE\epilepsy\screening_all\`.
- Completeness merge (no scores): **255 / 255 jobs, 0 pool problems**, but **30 late-fusion commit problems**: EEGNet at `62a949d`, `microstates_lr` at `47f7f23`. Director question 1: PC4 recommends rerunning the 15 `microstates_lr` jobs at `62a949d`.
- The choice was not run: it waits for the Study 2 date and question 1.
Earlier:
- `08_attention_default` (DONE, 6 Dec): NeuroState_V2 **`62a949d`** (the job commit of the attention rerun):
  - gated attention is the default pool;
  - `results.json` records the pool the model used;
  - `merge.py` flags any deep Study 1 / Study 2 job not on attention (superseded originals excepted);
  - `package.py --apply-patch --core`.
- Real core package, run A fold 0, fit set (135 patients), one attention epoch per model; no scores read.
  - EEGNet 0.8 s, Deep4 1.2 s, Shallow 0.9 s, hybrid 7.3 s, seqcnn 1.0 s, LaBraM 7.0 s at 4.83 GB.
  - **LaBraM-MS does not fit in 6 GB.**
- Tests: 380 passed, 4 failed (known cbramod cuDNN), 8 skipped.
Earlier:
- `07_labram_ms_code` (DONE, 6 Dec):
  - Study 2 model `labram_ms` pushed to NeuroState_V2 at `942d77b`. It is LaBraM plus a microstate branch (24 template-backfit features, then 32 values), with a 232-value window embedding.
  - Parameters: `labram_ms` has 5,821,250 and `labram` has 5,820,338 (+912). With the attention pool it is +9,168.
  - `s2scr_` / `s2conf_` job IDs added; Study 1 merges ignore them. Whole suite then: 362 passed.
  - Found that the Study 1 screening trained with mean pooling; the director decided the attention rerun (6 Dec).
- `06_level0_BC` (DONE, 6 Dec):
  - TUEG Y patch (PC1/15) applied to the local core package: `--verify --core` OK; MANIFEST `b0148b498b50`. The 615 replaced files are backed up in `NS_WORKSPACE\epilepsy\patch_tuegy_backup\`.
  - Level 0 runs B and C, r0, folds 0-4, all 4 models: 40 / 40 at `47f7f23`, 45.9 min; no scores read.
  - Completeness merge of all 60 Level 0 r0 jobs (A, B, C): **60 / 60, 0 problems**; one commit per unit.
  - The patch changed 11 patients, all in the run B / C extras; none are in any test set, so run A's inputs are unchanged.
- `05_l0_rerun_same_commit` (DONE, 5 Dec): run A spectral `_rerun1` at `47f7f23`; `merge.py` "superseded" rule (`643fb6b`)
- `04_template_switch` (DONE, 5 Dec): study template in `jobs.py` map step and Level 0; `microstates_koenig_lr`
- `03_download_and_checks` (DONE, 5 Dec): core package verified, shortcut checks, Level 0 run A spectral
- `02_merge_code` (DONE, 4 Dec)
- `01_level0_and_checks` (DONE)
- `00_setup` (DONE): RTX 2060 6 GB, speed 0.53 of PC1.
Next prompt: none released after 26 (waiting for the director).
Waiting for:
- the director's next release.
- The upload of `pred_PC4_conf_L0_2026-12-07.7z.001` (PC4/12) is not confirmed in the chat yet.
NeuroState_V2 checkout: `dc699a1` (branch `claude/zealous-hawking-8ht0u0`).
Open problems:
- Local archive parts (core: 11 files, 22.7 GB, in `NS_WORKSPACE\epilepsy\transfer_in\package`; patch: 2 files, 3.4 GB, in `transfer_in\patch`): the PC4 user chose to keep the core parts (5 Dec twice, and again at PC4/06 on 6 Dec).
- D: had 2.3 GB free at PC4/15-18; **158 GB free at PC4/17 (9 Dec)** after the PC4 user freed space. Pytest temp folders go to C:.
- Worktree `NS_WORKSPACE\tools\tmp\pc4_17_code` (detached at `2aec105`, PC4/17): remove with `git worktree remove` when no longer needed.
- Git is on the user PATH from GitHub Desktop's versioned folder (`app-3.5.3`); a GitHub Desktop update moves it.
- LaBraM-MS runs out of GPU memory on PC4's 6 GB card (PC4/08); LaBraM fits at 4.83 GB. Neither runs here for real.
- 4 cbramod tests fail here with a cuDNN "unable to find an engine" error (cbramod is not run).
- Rule 19 confirmed by the PC4 user on 5 Dec.
- C: filled up completely on 6 Dec (not from PC4 work; all workspace writes go to D:). Python then ran out of memory, because Windows could not grow the page file. The PC4 user freed space; C: had 114.8 GB free at PC4/07. Check free space on C: before long runs.
