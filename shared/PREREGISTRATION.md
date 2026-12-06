# NeuroState Epilepsy: Preregistration

Preregistered 4 Dec 2026. Copy of the team's doc (https://claude.ai/artifact/YUstDanot31ViCbkRq2T3e). If the two differ, the doc wins only for changes dated as deviations in `shared/DECISIONS.md`.

## Status

**Preregistered on 4 December 2026.** All five authorized members read and approved this text on that date. From then on every rule here is fixed: a change is a dated deviation (see *Rules against peeking*), never a silent edit. One fact is added after the date without changing any rule: the study template's SHA-256, once the template passes its preregistered stability and fit tests.

No model has been trained on diagnosis data and no test score exists. The data package is locked (MANIFEST `db91187f...`, split lock `576f9795...`). The source of every rule is the plan (*Final Epilepsy Plan on the TUH Data*, 24 Nov 2026) and the dated decisions in the ops repo (`shared/DECISIONS.md`, 24 Nov to 4 Dec 2026).

## Question and hypotheses

**Question:** does this person have epilepsy, judged from a routine scalp EEG that usually shows no seizure? The task is two-class (epilepsy vs not), at the patient level. Seizure detection is used only as pretraining. There is no three-class model.

**Primary hypothesis:** a model trained on TUH data separates epilepsy from non-epilepsy patients in T1 with a patient-level AUC above 0.5 (the 95% interval excludes 0.5).

**Secondary hypotheses** (each tested as a preregistered comparison, below):

1. Adding more epilepsy patients (run B) and normal EEGs (run C) to training improves T1 AUC over TUEP alone (run A).
2. Seizure pretraining (stage 1) improves each deep model over training from scratch.
3. Each model level improves on the level below it.
4. Adding microstate information to EEGNet (hybrid) improves on EEGNet alone.

A comparison that is not supported is reported as such, with its interval. No other comparison is presented as a finding.

## Data and patient groups

All data come from the Temple University Hospital EEG corpus (TUH; NEDC authorization for the five named members, 29 Nov 2026), plus two public external sets used only in T4.

| Group | Source | Patients | Label | Used for |
| --- | --- | --- | --- | --- |
| Epilepsy | TUEP `00_epilepsy` | 100 | epilepsy | Training and test T1 |
| No epilepsy | TUEP `01_no_epilepsy` | 100 | no_epilepsy | Training and test T1 |
| Epilepsy | TUEG, Epilepsy = Y | 306 | epilepsy | Training (runs B, C) |
| Epilepsy | TUSZ, Epilepsy = Y | 295 | epilepsy | Training (runs B, C) |
| Normal EEG | TUAB normal, train split | 1,151 | normal_eeg | Training negatives (run C) |
| Normal EEG | TUAB normal, eval split | 148 | normal_eeg | Test T2 only |
| Seizure times | TUSZ train / dev / eval | 542 / 47 / 43 | seizure / background windows | Stage 1 pretraining only |
| External | Nigeria | 128 / 92 | epilepsy / control | Test T4, once |
| External | Guinea-Bissau | 51 / 46 | epilepsy / control | Test T4, once |

**Label rules.** Epilepsy = Y in the TUH metadata means diagnosed epilepsy (confirmed by a clinician). Epilepsy = N carries no meaning and is never a label. Free text is never a label. Any patient whose labels disagree between sources is excluded everywhere; the count per group is reported. The one normal-EEG patient with a TUSZ seizure annotation is excluded from the normal group. Stage 1 lists exclude every TUEP patient and every T2 / T3 test patient.

## Test sets and locked splits

Every test patient was fixed before any training (split lock `576f9795...`, 28 Nov 2026). T1 is the primary result; T2-T4 are independent checks.

| Test | Patients | Measures |
| --- | --- | --- |
| **T1 (primary)** | TUEP, 5 folds x 3 repeats, `StratifiedGroupKFold` by patient, `random_state = 100 x repeat`; 20 epilepsy + 20 controls per test fold | Patient-level AUC (primary), balanced accuracy, sensitivity at 90% specificity, calibration |
| T2 | 148 TUAB eval normals, never trained on | Share wrongly flagged as epilepsy |
| T3 | 52 epilepsy patients with an EEG read as normal: 23 held out of all training (1 TUEG Y, 22 TUSZ Y) + 29 TUEP tested in their T1 fold | Share correctly flagged |
| T4 | Nigeria + Guinea-Bissau, 179 epilepsy / 138 controls (317), 10-channel models | AUC, balanced accuracy; opened once, at the end |

**Training runs** (per T1 fold; validation patients for early stopping come from the TUEP training folds only):

| Run | Epilepsy in training | Negatives in training |
| --- | --- | --- |
| A | TUEP (80) | TUEP (80) |
| B | TUEP 80 + TUSZ Y 273 + TUEG Y 305 | TUEP (80) |
| C | as B | TUEP 80 + TUAB train 1,151 |

A training patient with no clean window is dropped and counted in `results.json`; a validation or test patient with no window stops the job.

## Preprocessing

Every recording goes through the same steps, in line with standard TUH deep-learning preprocessing (Schirrmeister et al. 2017 and later TUAB work):

1. 19 standard electrodes, average reference, resampled to 128 Hz. 1-2 missing or flat electrodes are interpolated (spherical spline); recordings missing 3 or more are dropped. Counts per group are reported.
2. The first 60 s of each recording are skipped. Recordings under 1 minute are dropped.
3. Two bands from the same cleaned signal: 1-40 Hz (`x`, for every model) and 2-20 Hz (`x_ms`, for microstates).
4. Every sample is clipped at ±800 µV after filtering (no window rejection, so every group is treated the same). Flat stretches (0.5 µV) and photic-stimulation windows (±10 s) are removed. No notch filter, no muscle rejection.
5. 4-s windows without overlap (19 x 512).
6. **An equal cap of M = 14 clean minutes per patient**, set by a rule fixed in advance (the largest whole number from 5 to 20 that at least 90% of every group reaches). 67 of 2,097 patients (3.2%) have fewer and keep what they have.
7. Timed seizures are cut with 1 minute either side. TUEG Y seizures are removed with the stage 1 detector (threshold 0.3, ±60 s).
8. A 10-channel copy is made for T4.

Differing effects between groups are reported, not corrected: clipping touches 0.26-0.42% of samples in the epilepsy groups vs 0.005-0.04% elsewhere, and photic removal takes about 15% of TUAB windows vs 1-5% elsewhere. Both enter the shortcut checks.

Stage 1 windows store only `x`; their 2-20 Hz band is derived from `x` with the same filter (median correlation 0.999 with the stored band on 33,187 T1 windows).

## Microstate study template

All microstate work uses **one fixed study template of K = 4 maps**, fitted once and never refitted per fold. Reason: maps fitted per fold were unstable (in every fit 2 of 4 matched the Koenig 2002 maps well and 2 poorly, and which two changed with the random draw), so a label like "map A" would not mean the same state in every fold.

- **Patients:** background (non-seizure) windows of TUSZ train patients who are in none of T1-T4 (overlap checked first). No labels are used.
- **Fit:** modified k-means, polarity ignored, up to 1,000,000 GFP peaks drawn equally per patient, 100 initialisations. Maps numbered 1-4 by a fixed rule; each map's closest Koenig 2002 map and |r| are reported.
- **Stability rule:** 5 random half-splits of the template patients; each half's maps must match the template at **|r| ≥ 0.90 for all 4 maps in all 5 splits**. If a map fails, the team decides K (3-6, by the same test) before phase 2.
- **Fit rule:** on the training patients of each T1 fold (repeat 0, runs A and C), the template's GEV must be no more than **0.05 below** the GEV of maps fitted to that fold. If it fails, the fallback is per-fold maps ordered by the template, each needing |r| ≥ 0.80.
- **Use:** the same 4 maps everywhere: Level 0 microstate features (backfitting), the hybrid, the sequence CNN, stage 1 and fine-tuning.
- The template file (4 x 19 numbers) is kept out of git and shared encrypted; it passed both rules on 5 Dec 2026 (stability minimum 0.975; largest fold gap 0.008); SHA-256 `7c321de26a05aac537019f28db895e093ca5ce0df33611a4bdb43d5a5ffbae5b`.

## Models

Four levels, each built and checked before any test result (parameter counts and fingerprints identical on every PC):

| Level | Model | Name in code | Parameters |
| --- | --- | --- | --- |
| 0 | Spectral features + logistic regression (C = 0.5) | `spectral_lr` | CPU |
| 0 | Spectral features + gradient boosting (LightGBM 4.7.0) | `spectral_gbm` | CPU |
| 0 | 24 microstate features (coverage, duration, occurrence, 12 transitions) + logistic regression | `microstates_lr` | CPU |
| 1 | EEGNet | `eegnet` | 1,922 |
| 1 | Deep4 ConvNet (braindecode 2.1.0) | `deep4` | 275,802 |
| 1 | Shallow ConvNet (braindecode 2.1.0) | `shallow` | 33,762 |
| 2 | EEGNet + microstate hybrid | `hybrid` | 8,370 |
| 2 | Microstate sequence CNN | `seqcnn` | 6,450 |
| 2 | Late fusion: 0.5 EEGNet seed ensemble + 0.5 `microstates_lr`, from saved predictions | `late_fusion` | none |
| 3 | LaBraM (published weights; chosen 3 Dec, before any result) | `labram` | 5,820,338 |

Every deep model turns window predictions into one patient prediction with gated attention pooling. LaBraM was chosen over CBraMod because its pretraining did not include TUAB, so T2 has no overlap with it; its pretraining did include TUEP and TUSZ EEG without labels, which is disclosed.

## Training procedure and defaults

One recipe for every deep model, LaBraM included, so the comparison is fair. The authors' own recipes are noted as a limitation.

| Setting | Value |
| --- | --- |
| Optimiser | Adam, weight decay 1e-3, cosine schedule |
| From scratch | whole network at lr 1e-3 |
| From a pretrained start (stage 1, or LaBraM's published weights) | new output layer alone for 5 epochs at lr 1e-3, then the whole network at lr 1e-4 |
| Epochs | up to 40, early stopping on patient-level validation AUC (TUEP validation patients), patience 8, minimum gain 1e-4 |
| Batch | 64, for every model |
| Dropout | 0.5 |
| Augmentation | amplitude × U(0.9, 1.1), Gaussian noise N(0, 2.5 µV) |
| Sampling | 64 windows per patient in every epoch; runs B and C give each class the same total draws |
| Precision | full 32-bit; cuDNN deterministic, benchmark off |
| Seeds | fold seed = 100 x repeat + fold; network seed = fold seed + 1000 x k (k = 0-4) |

**Stage 1 (seizure pretraining).** TUSZ train only. Each epoch uses every seizure window plus the same number of randomly drawn background windows (new draw each epoch). Best epoch by window-level AUC on TUSZ dev. Stage 1 seed k uses network seed 1000 x k; the pretrained arm of seed k starts from stage 1 seed k (screening: seed 0). Only seed 0 is scored on TUSZ eval, once. The output layer is discarded before fine-tuning.

**Arms.** `scratch` and `pre` for every deep model. For LaBraM, `scratch` means fine-tuning the published weights directly; a randomly initialised LaBraM (`rand`) runs in screening only, as a secondary analysis.

## Rounds and selection rules

The study runs in this order, and no step looks at a later step's numbers:

1. **Stage 1:** seizure pretraining, seeds 0-4 per deep model.
2. **Screening:** every model x runs A-C x both arms, repeat 0, folds 0-4, seed 0.
3. **Choice:** for each level, the best setting (run, arm) by **mean validation AUC only**. The choice is written into `shared/DECISIONS.md`, dated, before any confirmation job starts. Software refuses test columns for this choice.
4. **Confirmation:** the chosen setting per level, both arms, 3 repeats x 5 folds x 5 seeds (75 units), released level by level. Nobody looks at confirmation T1, T2 or T3 numbers until every unit of every level is done.
5. **T2 and T3**, then **T4 once**, with the 10-channel copies.

**Units.** A unit is one fold of one repeat with one network seed, with every compared version on the same machine and the same code commit. A finished job is never rerun under the same ID; a rerun gets a new ID and a note.

**Patient prediction.** Each job gives one probability per test patient from all M clean minutes. Headline numbers, late fusion included, use the mean over the 5 seeds of each fold (seed ensemble).

## Outcomes and metrics

**Primary outcome:** patient-level AUC on T1, pooled over the 3 repeats x 5 folds, with a patient bootstrap 95% interval.

| Test | Metric | Threshold |
| --- | --- | --- |
| T1 | AUC (primary); balanced accuracy; sensitivity at 90% specificity; calibration | balanced accuracy uses the validation threshold below |
| T2 | share of the 148 normals flagged as epilepsy | validation threshold |
| T3 | share of the 52 normal-looking epilepsy EEGs flagged | validation threshold |
| T4 | AUC, balanced accuracy | validation threshold |
| Stage 1 | window AUC; event sensitivity and false alarms per 24 h (threshold 0.5, minimum event 8 s, any-overlap) on TUSZ eval, seed 0 only | 0.5 |

**Validation threshold:** the probability that gives 90% specificity on the TUEP validation patients of that fold, fixed before the test patients are scored.

**Secondary, no retraining:** the same models scored on the first 1, 2, 5, 10 and 14 clean minutes of each test patient. The 5-minute result is the fair comparison with T4, whose recordings are about 4-5 minutes.

## Preregistered comparisons and statistics

Only these comparisons are reported as findings, on T1 AUC, paired over the same units. Confirmation runs only the chosen setting of each level, so comparisons between runs come from the screening round (repeat 0, 5 folds, seed 0) and are labelled as such.

| # | Comparison | Round | Pairs |
| --- | --- | --- | --- |
| 1 | Run B vs run A | screening | per model, each arm |
| 2 | Run C vs run B | screening | per model, each arm |
| 3 | Pretrained (`pre`) vs from scratch | confirmation | the chosen model of each deep level |
| 4 | Each level vs the level below (1 vs 0, 2 vs 1, 3 vs 2) | confirmation | the chosen model of each level |
| 5 | Hybrid vs EEGNet | confirmation if both are chosen, else screening | chosen run and arm |

**Tests.** Corrected resampled t-test (Nadeau and Bengio) on the per-unit AUC differences, which accounts for overlapping training sets across folds and repeats. 95% intervals by a paired patient bootstrap (patients x repeats). Seeds are averaged within each fold and repeat first, so the test runs over the 15 fold-repeats (screening: 5 folds). Two-sided, α = 0.05. The primary hypothesis is one test and is not corrected; the comparisons in this table are reported with and without a Holm correction across them.

**Completeness.** A comparison with any missing unit is marked incomplete and is not reported as a result until it is complete. Every result is reported, including weak and negative ones.

## Shortcut checks and secondary analyses

These check whether a model could be using something other than epilepsy. They are reported in full whatever they show.

- **Side-variable model:** predicts the T1 label from age, sex, recording year, montage, original sampling rate, raw duration, number of recordings, photic and flat shares, and clipping share. Patient-level AUC with 95% interval, runs A-C. A high AUC means these variables alone carry label information, which is then discussed for every result.
- **Dataset detector:** can a model tell the source datasets apart (TUEG Y vs TUEP epilepsy, TUSZ Y vs TUEP epilepsy, TUAB normals vs TUEP controls)? AUC per pair. A high AUC warns that runs B and C may learn the dataset instead of the diagnosis.
- **Short recordings:** the 1, 2, 5, 10 and 14-minute scores (above).
- **LaBraM from random weights** (`rand`, screening only): shows what its published pretraining adds.
- **Koenig 2002 microstate features:** the 24 features computed with the published Koenig maps, for comparison with other studies.
- **Stage 1 detector** on TUSZ eval (seed 0, once).

## Rules against peeking

1. Test patients never enter training, validation, early stopping, tuning or the microstate template.
2. Every choice (run, arm, model per level, threshold) uses validation patients only.
3. Nobody looks at confirmation T1, T2 or T3 numbers until every unit of every level is done. Interim merges report completeness and errors only.
4. T4 is opened once, at the end, after T1-T3 are written up.
5. Nothing is rerun to make a result look better. Every job records its code commit, split-lock hash, machine, GPU, driver, CUDA and PyTorch versions.

**Deviations.** Any change after the date below is written into `shared/DECISIONS.md` with its date, its reason, and whether any result had been seen at that time. The paper lists every deviation.

## Known limitations

- **Small primary test:** T1 has 200 TUEP patients, 40 per test fold, so intervals will be wide.
- **One hospital:** all training data come from TUH. T4 is the only outside check, and it uses 10 channels and about 4-5 minutes per person.
- **Dataset differences:** epilepsy patients in runs B and C come from other TUH datasets than the controls; the dataset detector measures how much this could matter.
- **Group differences in cleaning:** clipping and photic removal affect the groups differently (see *Preprocessing*).
- **LaBraM saw TUEP and TUSZ EEG** in its unlabelled pretraining, including T1 patients' recordings. It did not see TUAB.
- **One recipe for every deep model:** LaBraM and the braindecode models are not trained with their authors' recipes.
- **Stage 1 microstate band** is derived from the stored 1-40 Hz signal (correlation 0.999 with the real band; weaker at segment edges and clipped windows, about 2% of windows).
- **Hardware:** results are deterministic per machine; a unit always runs whole on one PC, but different PCs may differ in the last digits.

## Open items and sign-off

Settled on 4 December 2026:

- [x] Validation threshold: 90% specificity on the TUEP validation patients of each fold.
- [x] Training defaults: 5 head-only epochs, batch 64, 64 windows per patient per epoch.
- [x] Holm correction on the secondary comparisons, reported beside the uncorrected values; the primary test is not corrected.
- [x] Headline numbers: mean over the 5 seeds per fold; statistics on seed-averaged fold-repeats.
- [x] Which member uses which PC (table below).
- [x] Study template passed its stability and fit tests on 5 Dec 2026 (PC1 prompt 12a); SHA-256 filled in under *Microstate study template*.

| Member | PC | Approved |
| --- | --- | --- |
| Mohammed Alqarni | PC1 | 4 Dec 2026 |
| Abdulrahman Sunni | PC2 | 4 Dec 2026 |
| Mohammed Alasad | PC3 | 4 Dec 2026 |
| Nawaf Alghamdi | PC4 | 4 Dec 2026 |
| Maan Alghamdi | PC5 | 4 Dec 2026 |

## Amendments

### Amendment 1, 5 December 2026: microstate template method and two reporting rules

Made before any model was trained on diagnosis data and before any model score existed. Its only inputs were the preregistered template tests and the shortcut checks.

**Why.** The template fitted exactly as specified failed both preregistered rules (PC1 checkpoint 12): half-split stability minimum |r| 0.013 (rule ≥ 0.90), and GEV 0.21-0.46 below the fold maps in all 10 folds (rule ≤ 0.05). The cause was loud artifact peaks: about 5% of GFP peaks pulled the fit toward artifacts.

| Change | Before | After |
| --- | --- | --- |
| Peaks used to fit maps | all GFP peaks | per patient, GFP scaled by the patient's median; peaks above 2.5 x the median are dropped (about 5% of peaks) |
| Fitting | one pooled modified k-means | two-step: 4 maps per patient (n_init 10, patients with ≥ 200 peaks), then 4 group maps from the patient maps (n_init 100) |
| Template patients | TUSZ train patients in none of T1-T4 | the same, read strictly: the 300 TUSZ train patients in no T1-T4 set and in no run B / C training set (241 left out) |
| Backfitting for features and model inputs | not stated | **every sample is labelled; no peak is dropped**. Cleaning is only for estimating the maps |
| Rules | stability ≥ 0.90; fold gap ≤ 0.05 | **unchanged**, rerun on the final template; the fold rule's GEVs are measured on cleaned fold peaks |

A trial of this method on the same patients passed both rules (stability minimum 0.968; largest fold gap 0.008). The 2.5 x median cut was chosen in that exploration, which is disclosed. Koenig 2002 stays a secondary analysis, backfitted to every sample the same way.

**Reporting rule 1, side-variable baseline.** Recording facts alone (mainly raw duration and number of recordings) separate T1 epilepsy from controls with AUC 0.71-0.76. This baseline is shown as a reference row in every T1 results table. It is not a preregistered comparison.

**Reporting rule 2, TUAB caveat.** Spectral features tell TUAB normals from TUEP controls with AUC 0.83. So run C (TUAB negatives) is judged against run B on T1 only, whose controls are all TUEP, and every run C result on T2 (TUAB eval normals) carries this caveat.

### Amendment 2, 5 December 2026: the seizure cut in TUEG Y

Made before any diagnosis model was trained or scored. Its only input was the stage 1 detector's score on TUSZ dev.

**Why.** The chosen detector (LaBraM, stage 1 seed 0, picked by TUSZ dev window AUC 0.936) gives about 230-280 false alarms per 24 h at window threshold 0.5. At the preregistered threshold 0.3 with ±60 s cut around each event, false alarms alone would remove a large share of normal EEG from TUEG Y patients, and only from that epilepsy group.

| Setting | Before | After |
| --- | --- | --- |
| Window probability | raw | mean of 3 consecutive windows (12 s) |
| Threshold | 0.3 | the lowest value on a 0.05 grid from 0.30 to 0.95 whose **TUSZ dev** false-alarm rate is ≤ 24 per 24 h (any-overlap, minimum event 8 s) |
| Cut | ±60 s around each event | unchanged |
| Stop rule | none | if the cut removes more than 15% of TUEG Y clean minutes, stop and report before any training |

TUSZ eval is not used. The dev sensitivity at the chosen threshold, the share of TUEG Y minutes removed and the number of TUEG Y patients left below 14 minutes are reported.

**Result of amendment 2 (5 Dec 2026, PC1 prompt 15).** Only the threshold 0.95 meets the rule (10.5 false alarms per 24 h on TUSZ dev), with dev event sensitivity 0.34. The cut removed 1.1% of TUEG Y clean minutes (92 of 8,470); 295 of 306 patients are unchanged and 3 are below 14 minutes. Added limitation: most seizures in TUEG Y recordings probably remain, so some TUEG Y windows in runs B and C may be ictal. Runs B and C are reported with this caveat; no further analysis is added.

### Amendment 3, 6 December 2026: pooling (a protocol error corrected) and the attention batch

Made before any score was merged; the only score seen at the time is the fold 4 validation look recorded on 6 Dec.

**Protocol error.** The first screening round (all folds, runs A-C) trained every deep model with mean pooling, because the training code's default was `mean` and no job asked for attention. PC4 found it on 6 Dec. The default is now gated attention, every job records its pool, and the merge flags any deep job without attention. **All deep screening units are rerun with attention.** The mean-pool jobs are kept, never analysed and never reported as results.

**Clarification of the batch (no change in behaviour).** "Batch 64" and "64 windows per patient per epoch" describe window training, which stage 1 uses. Diagnosis training with gated attention uses the settings fixed in the code on 30 Nov 2026, before this preregistration: each step holds 8 patients (4 per label) with up to 32 windows each, and each epoch shows every training patient.
