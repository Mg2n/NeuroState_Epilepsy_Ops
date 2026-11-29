# PLAN (short version)

Sources: *NeuroState: Final Epilepsy Plan on the TUH Data* (24 Nov 2026) and *NeuroState: Project Status, Training Plan and GPU Work Split, v2* (27 Nov 2026). If this file and those documents disagree, the documents win: say so in your checkpoint.

## The question

Does this person have epilepsy, judged from a routine EEG that usually shows no seizure? Seizure detection (TUSZ) is only a stepping stone (pretraining). No three-class model.

## Data (TUH, plus two external sets)

| Group | Source | Patients | Label | Used for |
|---|---|---|---|---|
| Epilepsy | TUEP `00_epilepsy` | 100 | epilepsy | Training and test T1 |
| Epilepsy | TUEG, Epilepsy = Y | 306 | epilepsy | Training (runs B, C) |
| Epilepsy | TUSZ, Epilepsy = Y | 295 | epilepsy | Training (runs B, C); 104 have timed seizures |
| No epilepsy | TUEP `01_no_epilepsy` | 100 | no_epilepsy | Training and test T1 |
| Normal EEG | TUAB normal, train split | 1,151 | normal_eeg | Training negatives (run C) |
| Normal EEG | TUAB normal, eval split | 148 | normal_eeg | Test T2 only |
| Seizure times | TUSZ train / dev / eval | 579 / 53 / 43 | seiz / bckg | Stage 1 pretraining: 542 / 47 / 43 after removing TUEP and test patients |
| External | Nigeria | 128 / 92 with a signal file | epilepsy / control | Test T4, once |
| External | Guinea-Bissau | 51 / 46 | epilepsy / control | Test T4, once |

Epilepsy = N carries no meaning and is never used as a label.

## Locked tests

| Test | Patients | Measures |
|---|---|---|
| **T1 (primary)** | TUEP, 5 folds x 3 repeats, `StratifiedGroupKFold` by patient; 20 epilepsy + 20 controls per test fold | Patient-level AUC (primary), balanced accuracy, sensitivity at 90% specificity, calibration |
| T2 | 148 TUAB eval normals, never trained on | Share wrongly flagged as epilepsy |
| T3 | 52 epilepsy patients with an EEG read as normal: 23 held out of all training (1 TUEG Y, 22 TUSZ Y) + 29 TUEP tested in their T1 fold | Share correctly flagged |
| T4 | Nigeria + Guinea-Bissau, 179 epilepsy / 138 controls (317), 10-channel models | AUC, balanced accuracy. Opened once, at the end |

## Training runs (per T1 fold)

| Run | Epilepsy in training | Negatives in training |
|---|---|---|
| A | 80 (TUEP) | 80 (TUEP) |
| B | 658 (TUEP 80 + TUSZ Y 273 + TUEG Y 305) | 80 (TUEP) |
| C | 658 (as B) | 1,231 (TUEP 80 + TUAB train 1,151) |

Validation patients for early stopping come from the TUEP training folds only.

## Preprocessing (identical for every recording)

19 standard electrodes (drop EKG, EMG, eye, photic, IBI/BURSTS/SUPPR), average reference, 128 Hz, 4-s windows (19 x 512); skip the first 60 s of each recording; clip at +/- 800 µV; drop recordings under 1 minute, flat stretches and photic-stimulation windows; an equal cap of M clean minutes per patient (M set from the data, 5-20, see `shared/DECISIONS.md`); 1-2 missing or flat electrodes interpolated, 3+ dropped. Every epoch draws the same number of windows per patient. Timed seizures cut with 1 minute either side; TUEG Y seizures removed with the stage 1 detector. A 10-channel copy for T4. Stored at half precision, loaded as 32-bit.

## Model ladder

| Level | Models |
|---|---|
| 0 | Spectral features + logistic regression / gradient boosting; microstates + logistic regression (CPU) |
| 1 | EEGNet (ours); Deep4 and Shallow ConvNet (braindecode) |
| 2 | EEGNet + microstate hybrid; microstate sequence CNN; late fusion (ours) |
| 3 | One foundation model: LaBraM or CBraMod, chosen before any test result |

Every deep model: with and without stage 1 seizure pretraining; attention pooling; balanced training (equal minutes, balanced batches). Fine-tuning: new output layer at lr 1e-3, then the whole network at 1e-4. Settings otherwise as in NeuroState_V2 (Adam, wd 1e-3, cosine, dropout 0.5, up to 40 epochs, patience 8).

## Two rounds

- **Screening:** every model x runs A-C x with/without pretraining, one repeat (r0), 5 folds, seed 0. Pick the best setting per level on validation data only; write the choice down before confirmation starts.
- **Confirmation:** chosen setting per level, both pretraining arms, 15 folds x 5 seeds (75 units), then T2, T3, and finally T4 once.

Preregistered comparisons (corrected resampled t-test on T1 AUC, patient bootstrap 95% intervals): run B vs A, run C vs B; with vs without pretraining per deep model; each level vs the level below; hybrid vs EEGNet.

Secondary analysis, no retraining: the same models scored on the first 1, 2, 5, 10 and M clean minutes of each test patient.

## Machines

| PC | GPU | Speed vs 5070 | Role |
|---|---|---|---|
| PC1 (data PC, holds the TUH drive) | RTX 5070, 12 GB; i5-14400F, 32 GB RAM | 1.0 | Label tables, splits, preprocessing, seizure removal, stage 1 pretraining, then GPU units |
| PC2 | RTX 5070, 12 GB | ~1.0 | GPU units incl. the foundation model |
| PC3 | RTX 3070, 8 GB | ~0.6 (to measure) | GPU units; foundation-model batch size to check on 8 GB |
| PC4 | RTX 2060, 6 GB (or 12) | ~0.3 (to measure) | Level 0 (CPU), shortcut checks, late fusion, merging, statistics, figures; light GPU jobs |

## Phases (who does what)

| Phase | PC1 | PC2 | PC3 | PC4 |
|---|---|---|---|---|
| 0. Before anything | Setup, version check, benchmark script, code for labels / splits / preprocessing | Setup, version check, benchmark, code for model wrappers + foundation model | Setup, version check, benchmark, code for scoring + job runner | Setup, version check, benchmark, code for Level 0, shortcut checks, merge |
| 1. Prepare | Label tables, split files, preprocessing (19 + 10 ch), timed seizures cut, checksums, **data package uploaded (encrypted) to the shared Drive** | Timing test on real data (incl. foundation model) | Timing test on real data (foundation model on 8 GB) | Side-variable model, dataset detector, Level 0 run A |
| 2. Stage 1 + screening run A | Stage 1, every deep model, seed 0; score once on TUSZ eval; detector over TUEG Y; cut seizures | Screening folds 0-1, run A | Screening fold 2, run A | Level 0 runs B, C once TUEG Y is cleaned |
| 3. Screening runs B, C | Screening folds 3-4, runs A-C | Folds 0-1, runs B, C | Fold 2, runs B, C | Merge; pick best setting per level on validation data |
| 4. Confirmation | Stage 1 for chosen models, seeds 0-4 (PC2 may take 3-4); 6 fold-blocks | 6 fold-blocks | 3 fold-blocks | Level 0 confirmation, late fusion, rolling merge |
| 5. Final tests | 10-channel copies | 10-channel copies | Helps if behind | T2, T3, T4 once; statistics, tables, figures |

**Updated 29 Nov (faster split, `shared/DECISIONS.md`):** the unit is one fold of one repeat with one seed (75 units), all compared versions on one PC. Shared by measured speed, about 29 / 29 / 17 units for PC1 / PC2 / PC3, longest first; the last 8-10 in a shared pool. Stage 1 seeds 1-4 are trained during screening (foundation model on PC2, small models on PC4). Confirmation is released level by level. Foundation model in bf16. 2-3 small-model jobs side by side per GPU if the timing test allows. Target: about 1 week of computing instead of 2. All numbers are estimates until the PC2 and PC3 timing tests.

## Because the PCs are in different places

- This repo carries **text only**: prompts, checkpoints, status, aggregate numbers.
- The private Drive folder `NeuroState_Transfer` carries everything else, **as encrypted archives** (`shared/TRANSFER.md`): the data package (prepared windows, label tables, split files), stage 1 checkpoints (`.pt`), and per-patient predictions for PC4's merge. Every transfer is logged in the sender's and the receiver's checkpoints with the SHA-256 of every archive part.
- A prompt that needs another PC's output lists that PC's checkpoint under **Depends on**, and checks the received files against the sender's checksums.

## Code

- Repo: `Mohammed-T-AlQarni/NeuroState_V2`, branch `claude/zealous-hawking-8ht0u0` (latest known commit `a52ef21`, 24 Nov). Pull before you start.
- New epilepsy code goes under `experiments/epilepsy/`. Who owns which file: `shared/INTERFACES.md`.
- The commit used for a comparison is fixed by the director before that phase starts and written in `shared/STATUS_LOG.md`.
