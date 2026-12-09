# PC1 status

Phase: 5 (final tests): T4 10-channel copies done
**6 Dec 2026: PC1 writes no code** (DECISIONS 6 Dec). PC1 runs jobs and data steps only; code faults go to PC4.

Last checkpoint: `25_t4_copies` DONE (10 Dec 2026).
- **10-channel copies for T4** (DECISIONS 10 Dec), at NeuroState_V2 `ff792f4`: `labram` and `labram_ms` A `pre`, repeat 0, folds 0-4, seeds 0-4 (units `t4_r0_f{0-4}_s{0-4}`, claimed in ops `f435535`). 50 / 50 jobs done in 77 min, one at a time. No validation or T4 number read.
- **Completeness merge** (staged copy of the 50 t4 folders, `--final`, no scores): 50 / 50, 0 problems.
- **Predictions:** `predictions/t4/pred_PC1_t4_2026-12-10.7z`, 1 part, SHA-256 `d736709c510e...`.

Before that: `24_followup_jobs` DONE (9 Dec 2026).
- **Follow-up jobs for PC1's two 9 Dec proposals** (DECISIONS 9 Dec), at NeuroState_V2 `c5a4fbb`. No metric computed or read.
- **`s1_labram_ms_s0` to `s4`** trained on PC1: all done, no eval scoring, 425 min in total (79-90 min each). Uploaded encrypted to `stage1/s1_labram_ms_s{0..4}_2026-12-09.7z`.
- **TUSZ eval predictions** for 20 checkpoints (`eegnet`, `hybrid`, `labram`, `labram_ms`, seeds 0-4); every input `.pt` equals its trainer's SHA-256.
- **Ablation** (`_msoff`) for PC1's 30 `hybrid` B `pre` jobs, seeds 0-1: 28 on the GPU, 2 on the CPU after the GPU self-check refused them (1.35e-04 and 2.43e-04 > 1e-04). Question to the director in the checkpoint.
- **Predictions:** `predictions/explore_followups/pred_PC1_xfu_2026-12-09.7z`, 1 part, SHA-256 `cbb0d6b44b09...`.

Before that: `23_study2_confirmation` DONE (9 Dec 2026).
- **Study 2 confirmation, seeds 0-2:** 45 units (`s2conf_r{0-2}_f{0-4}_s{0,1,2}`, claimed in ops `59dbc42`), `labram` and `labram_ms`, run A, `pre`. 90 / 90 jobs done at `62a949d` in 236.3 min.
- **Completeness merge (Study 2 mode):** 90 / 90, 0 problems. No validation or test number read (rule 14a).
- **Predictions:** `predictions/pred_PC1_s2conf_2026-12-09.7z`, 1 part, SHA-256 `2197fbb66787...`.

Before that: `22_explore_eegnet_seeds01` DONE (8 Dec 2026).
- **Exploratory EEGNet pair, seeds 0-1** (Study 1 paper, added after unblinding): 30 units (`xeeg_r{0-2}_f{0-4}_s{0,1}`, claimed in ops `2eeb4ca`), 60 / 60 `eegnet` run B jobs done at `62a949d` in 68.2 min.
- **Separate folder:** `NS_WORKSPACE\epilepsy\results_explore_eegnet`. The 180 Study 1 `conf_` folders are unchanged.
- **Completeness merge:** 60 / 60, 0 problems. No validation or test number read (rule 14a).
- **Predictions:** `predictions/explore_eegnet/pred_PC1_xeeg_2026-12-08.7z`, 1 part, SHA-256 `1879d5281c66...`.

Before that: `21_confirmation_seeds01` DONE (7 Dec 2026).
- **Study 1 confirmation, seeds 0-1:** 30 units (`conf_r{0-2}_f{0-4}_s{0,1}`, claimed in ops `ba33eb8`), 180 / 180 jobs done at `62a949d`, all with attention pooling.
  - Level 1 `shallow` A: 16.7 min.
  - Level 2 `hybrid` B: 112.3 min.
  - Level 3 `labram` A: 98.4 min.
  - Every `pre` job starts from stage 1 seed k of its model; the seed 1 files from PC3 and PC2 match their SHA-256s.
- **Completeness merge:** 180 / 180, 0 problems. No validation or test number read (rule 14a).
- **Predictions:** `predictions/pred_PC1_conf_L{1,2,3}_2026-12-07.7z`, 1 part each. The SHA-256s are in the checkpoint.

Before that: `20_stage1_hybrid_seeds` DONE (7 Dec 2026).
- **Hybrid stage 1 seeds 1-4** at `62a949d`, needed for hybrid's `pre` arm in confirmation (Level 2 winner). TUSZ dev only, no eval.
  - All 4 jobs done; 85.8 min in total.
  - TUSZ dev window AUC 0.914 / 0.920 / 0.914 / 0.918 (seed 0: 0.920).
  - The template SHA-256 `7c321de26a05...` is recorded in all four; the `.pt` hashes match results.json.
- **Uploaded encrypted:** `stage1/s1_hybrid_s{1..4}_2026-12-07.7z`, 1 part each. The SHA-256s are in the checkpoint.

Before that: `19_screening_folds23_BC` DONE (7 Dec 2026). This is the **attention rerun**, replacing the mean-pool prompt 19 that was stopped on 6 Dec.
- **Folds 2-3, runs A, B, C:** 78 / 78 `_rerun1` jobs done at `62a949d` (PC4/08), all with `cfg.pool` = `attention`. Wall time: A 15.5 min, B 68.3 min, C 223 min.
- **Step 4 check:** first LaBraM job alone, attention, 1.6 min, about 5.6 GB of GPU memory.
- **Completeness merge** of the 78: 0 problems, 0 pool problems. The 49 mean-pool originals are superseded.
  - Merge of all PC1 screening (117): 39 `pool` problems, all fold 4 mean-pool jobs (PC3 reruns fold 4).
  - No validation or test number read.
- **Predictions:** `predictions/pred_PC1_scr_att_f23_2026-12-07.7z`, 1 part, SHA-256 `9708ce98d039...`.
- **The stopped mean-pool prompt 19** (23 run B jobs + 1 cut off) stays in `NS_RESULTS`, unused. It has no checkpoint.

Before that: `18_screening_folds23_A` DONE (6 Dec 2026). Mean pooling, superseded by the 19 rerun.
- **Screening run A, folds 2-3** (moved from PC5; units `scr_r0_f2_s0`, `scr_r0_f3_s0` claimed first, ops `c7cf685`): 26 / 26 jobs done at `faf2ac7` in 36.9 min.
- **Completeness merge** of all 65 PC1 screening jobs (at `f4821a5`): 0 problems. No validation or test number read.
- **Predictions:** `predictions/pred_PC1_scr_f23_A_2026-12-06.7z`, 1 part, SHA-256 `76a2f340ddb0...`.

Before that: `17_screening_BC` DONE (6 Dec 2026).
- **Screening runs B and C, fold 4** (unit `scr_r0_f4_s0`; `scr_B_r0_f4` / `scr_C_r0_f4` claimed first): 26 / 26 jobs done at `faf2ac7`, the run A commit. Run B took 101 min, run C 210 min.
- **Completeness merge** of all 39 fold 4 jobs (A, B, C): 0 problems, one commit. No scores read.
- **Patch:** Drive parts and `--verify` (MANIFEST `b0148b498b50...`) re-checked.
- **Predictions:** `predictions/pred_PC1_scr_BC_2026-12-06.7z`, 1 part, SHA-256 `3941f8510053...`.

Before that: `16_screening_A` DONE (5 Dec 2026).
- **Screening run A, fold 4** (unit `scr_r0_f4_s0`, claimed in `PC1/units/claims.md`): 13 / 13 jobs done at `faf2ac7` in 14 min.
- **Completeness merge:** 0 problems. No scores read.
- **Predictions:** `predictions/pred_PC1_scr_A_2026-12-05.7z`, 1 part.

Before that: `15_tuegy_seizure_cut` DONE (5 Dec 2026).
- **TUEG Y seizure cut, amendment 2** (NeuroState_V2 `eccd779`).
  - Threshold 0.95: TUSZ dev FA 10.5 per 24 h, sensitivity 0.342. It is the only grid value with FA ≤ 24.
  - Cut: 1.1% of TUEG Y clean minutes (92 of 8,470), so the stop rule passes.
  - Patients: 295 of 306 unchanged; 3 below 14 min (was 2); 0 without a window.
- **Patch:** `package/package_patch_tuegy_2026-12-05.7z`, 2 parts, applied on PC1. Package MANIFEST is now `b0148b498b50...` (was `db91187f7ddf...`), and verify is OK.
  - Receivers apply it with `package.py --apply-patch`.
  - Backup of the replaced files: `NS_WORKSPACE\epilepsy\patch_tuegy\backup_before_patch\`.
- **Suite:** 340 passed, 4 skipped.

Before that: `14_stage1_maps_models` DONE (5 Dec 2026).
- **Stage 1 uses the study template** (NeuroState_V2 `faf2ac7`). A wrong or missing template stops the job. Every s1 checkpoint and `results.json` records its SHA-256.
- **Suite:** 333 passed, 5 skipped.
- **Hybrid:** TUSZ dev AUC 0.920, eval 0.922 (event sensitivity 0.65, 68 FA/24h).
- **Seqcnn:** dev 0.548, eval 0.555. Near chance; a check found no bug. The unsmoothed labels carry little seizure information (simple label features: dev AUC 0.575).
- **Old map cache deleted** with the PC1 user's OK.
- **Uploaded encrypted:** `stage1/s1_{hybrid,seqcnn}_s0_2026-12-05.7z`, 1 part each.

Before that: `13_stage1_seed0` DONE (5 Dec 2026).
- **Stage 1 seed 0:** all four jobs done (code `4819e13`).

  | Model | TUSZ dev AUC | TUSZ eval AUC | Eval event sensitivity | Eval FA/24h |
  |---|---|---|---|---|
  | eegnet | 0.913 | 0.907 | 0.70 | 165 |
  | shallow | 0.914 | 0.923 | 0.79 | 409 |
  | deep4 | 0.914 | 0.901 | 0.65 | 85 |
  | labram | 0.936 | 0.936 | 0.75 | 283 |

  Eval scoring used threshold 0.5, 8 s, any-overlap.
- **Detector for TUEG Y: `labram`** (highest dev AUC). It has not been run yet.
- **LaBraM published weights:** downloaded; SHA-256 matches the pinned value.
- **Uploaded encrypted:** `NeuroState_Transfer/stage1/s1_<model>_s0_2026-12-05.7z`, 4 archives of 1 part each. The SHA-256s are in the checkpoint.

Before that: `12a_study_template_v3` DONE (5 Dec 2026).
- **Final study template** (amendment 1: cleaned peaks + two-step, 300 patients, 298 used): SHA-256 `7c321de26a05aac537019f28db895e093ca5ce0df33611a4bdb43d5a5ffbae5b`.
  - Its maps are identical to the 12 trial candidate.
  - GEV 0.584 on cleaned peaks.
  - Closest Koenig map per template map: C 0.87, A 0.88, B 0.91, D 0.50.
- **Both preregistered rules PASS:**
  - stability minimum |r| 0.975;
  - fold gap at most 0.0083 in all 10 folds.
- **Uploaded encrypted:** `NeuroState_Transfer/templates/study_template_2026-12-05.7z`, 1 part, SHA-256 `2acfb7ef…9ce9c13`.
- **Code:** NeuroState_V2 `4819e13`.
  - `study_template.py`: amendment 1 method by default.
  - `stage1.py`: records the start weights.
  - Suite: 318 passed, 7 skipped.

Before that: `12_study_template` DONE (5 Dec 2026). Steps 2-6 have numbers, but **the template as specified fails both 4 Dec rules**.
- **Overlap:** TUSZ train has 541 patients. 0 overlap with T1 r0-r2, T2, T3, T4, TUSZ dev and TUSZ eval. 241 are run B/C extras and were left out, so the template used 300 patients (298 with peaks).
- **Template as specified** (`3ef39684…9021`): GEV 0.463. Half-split minimum |r| 0.013, so stability FAILS. The fold gap is 0.21-0.46 in all 10 folds, so the fold rule FAILS.
- **Cause:** loud artifact peaks dominate the fit. Dropping the loudest 5.4% of peaks takes Koenig's GEV from 0.23 to 0.54.
- **Fixes:** V1 clean (`66eb00eb…`) and V3 clean + two-step (`97b3487d…`) pass both rules (stability minimum 0.964 / 0.968; fold gap ≤ 0.008). PC1 recommends V3. The director's choice is pending.
- **Code:** `study_template.py` + tests on NeuroState_V2 `450acf3`. The suite has 306 passed, 7 skipped.
- **`NS_DATA`** now points at `C:\NeuroState_Fast\epilepsy\data` (the PC1 user's OK). `NS_CKPT` is empty.

Before that: `11_koenig_template` DONE (4 Dec 2026).
- **Koenig template:** fetched and checked locally, SHA-256 `56244c30...0f8c` (matches the pinned value). The JSON is in `NS_WORKSPACE\epilepsy\templates\`.
- **Model fingerprints** (random weights; LaBraM `pretrained=False`) for eegnet, deep4, shallow, hybrid, seqcnn and labram. The table is in the checkpoint.
  - Deep4 GPU-only at batch 64 with `train.py` settings: 8,284 w/s, 0.11 GB.
  - With cuDNN benchmark on: 13,239 w/s, 1.78 GB.
- **Stage 1 maps:** 541 TUSZ training patients, 7 windows each. GEV 0.491; Koenig match |r| A/B/C/D = 0.71/0.47/0.49/0.54.
  - Cached in `NS_RESULTS\maps\`.
  - The derived `x_ms` cache is filled: 541 files, 11 GB, on C:.
- **Rule 19:** *Prefer No Sysmem Fallback* is set (the PC1 user confirmed).

Before that: `10_stage1_checks` DONE (3 Dec 2026).
- **Derived stage 1 `x_ms` vs stored:** compared on 159 T1 run A training patients (33,187 windows).
  - Median correlation 0.9991 (p5 0.9905, p1 0.968); median RMS ratio 0.995.
  - That is above the 0.98 rule, so the derived band is used.
- **Environment:**
  - braindecode 2.1.0 (+5 helpers) and lightgbm 4.7.0 are installed; torch and numpy are unchanged.
  - Git is on the user PATH.
  - `NS_S1_MS_CACHE` = `C:\NeuroState_Fast\epilepsy\seizure_ms_cache` (fast SSD, chosen by the PC1 user; empty).
- **Whole suite:** 264 passed, 5 failed (all PC4: LOCK in fixtures, side-variable job ID; fixed by PC4/02 step 1b), 3 skipped.

Before that: `09_stage1_code` DONE (3 Dec 2026).
- `stage1.py` is on NeuroState_V2 (`9336384`). The director accepted:
  - `s1_` routing (PC3/03);
  - the derived `x_ms`;
  - early stopping on TUSZ dev window AUC.

Before that: `08_raw_upload` DONE (2 Dec 2026). All four raw sets are on Drive, 88 encrypted parts, and Drive's MD5 matches for every part:
- TUEP: 11 parts;
- TUAB: 8;
- TUSZ: 21;
- TUEG Y: 48.

Before that: `07_core_verify_and_upload` DONE (2 Dec 2026).
- The data package is on Drive in `NeuroState_Transfer/package/`: core in 11 parts, stage 1 in 8.
- The folder is shared with exactly the five authorized members.

Next:
- No PC1 prompt is left without a checkpoint. PC1 is free for the next release.
- T4: PC2/11 (`shallow`, `hybrid` copies), PC4/24 (Level 0 + gather), then PC4/25 opens T4 once.
- 9 Dec follow-ups: PC1/24 accepted by the director (DECISIONS 9 Dec answers); scored in PC4/22.

Waiting for:
- The next PC1 prompt.

Kept: the old `*_2026-11-30.7z.*` parts stay in the workspace (the PC1 user's decision, 8 Dec).

Open problems / questions:
- **Mean pooling (6 Dec, found by PC4/07):** all mean-pool screening jobs (PC1 fold 4 and folds 2-3 run A) are kept, never analysed. PC1's folds 2-3 are rerun with attention (PC1/19); fold 4 is PC3's rerun (PC3/06).
- **Study 2:** accepted 6 Dec, preregistration dated 7 Dec. The code is done by PC4 (PC4/07).
- **Screening choice (7 Dec):** recorded by the director (validation only); confirmation released.
- **Fold 4 validation look (6 Dec):** recorded by the director as a Study 1 deviation, with no effect on the screening choice.
  - Rule restated: no validation or test number before the director's merge, whatever is relayed. PC1 follows it.
- **Checkpoint 17:** answered. PC5's folds 2-3 moved to PC1 (PC1/18, 19).
- **Checkpoints 14-16:** answered on 5 Dec:
  - same commit for runs B / C;
  - detector limitation added;
  - `--core` option to PC1;
  - seqcnn screened as preregistered;
  - `_pc4_map_fitter` to be removed by PC3.
- **Checkpoint 13:** answered by amendment 2 (the TUEG Y cut threshold is set on TUSZ dev).
- **Checkpoint 12a:** answered (SHA in DECISIONS, `templates/` in TRANSFER, the switch is PC4/04).
- **Checkpoint 12:** answered by amendment 1 (5 Dec).
- **Checkpoint 11** (superseded by 12):
  - **Microstate maps aren't stable** (follow-up check in checkpoint 11):
    - In every fit 2 of 4 maps match Koenig well and 2 poorly, and which two changes from fit to fit.
    - Main-study fold 0: "A" matches Koenig A at only 0.20 (B 0.81, C 0.90).
    - Not caused by recording length or by seizure windows.
    - PC1 recommends a study template from independent patients, a stability test before phase 2 and Koenig as a secondary analysis.
    - This needs a director / team decision.
- **Incident (2 Dec):** Drive for desktop backed up the G: drive, raw TUH files included, unencrypted, into the PC1 user's private Drive. The backup was stopped and deleted. The director is asked whether to report it to NEDC (checkpoint 07).
