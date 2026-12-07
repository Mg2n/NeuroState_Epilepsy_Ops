# NeuroState Study 2: LaBraM + microstates, Preregistration

Preregistered 7 Dec 2026. Copy of the team's doc (https://claude.ai/artifact/ExpCBgHAhAvDVdgwy3Rr5d). Changes after this date are dated deviations in `shared/DECISIONS.md`.

## Status and timing

**Preregistered on 7 December 2026.** The team agreed to Study 2 on 6 December and all five members approved this text on 7 December, before any Study 1 screening score was merged. From then on every rule here is fixed; a change is a dated deviation.

**What had been seen when Study 2 was proposed.** On 6 Dec at 08:30 PC1 viewed the Study 1 screening **validation** AUCs of fold 4 (runs A-C, all models, 24 validation patients per job) as a sanity check; no T1, T2 or T3 number was viewed. Study 2 was proposed at 08:43. So the idea may have been influenced by those validation numbers, and this paper says so. No other Study 1 score has been read; the director holds the Study 1 score merge until this document is dated.

Study 2 is a separate study with its own paper. It does not change Study 1 (`shared/PREREGISTRATION.md`, dated 4 Dec 2026, with its amendments) in any way.

## Question and hypothesis

**Question:** does adding microstate information to the LaBraM foundation model improve patient-level epilepsy diagnosis from a routine EEG?

**Primary hypothesis:** LaBraM-MS has a higher patient-level T1 AUC than LaBraM alone, trained the same way on the same units (two-sided test; the 95% interval of the difference excludes 0).

A null or negative result is reported in full and is still the paper's main result.

## Model: LaBraM-MS

LaBraM-MS is LaBraM with a small microstate branch joined **per window, before attention pooling**. Everything else is LaBraM as in Study 1.

1. **EEG branch:** the LaBraM backbone (published weights), giving the same window embedding LaBraM passes to its output layer in Study 1.
2. **Microstate branch:** the window's 2-20 Hz signal (`x_ms`) is backfitted to the Study 1 study template (SHA-256 `7c321de2...ffbae5b`): every sample gets the map with the highest |r|, polarity ignored, no smoothing. From that sequence, 24 window features: coverage, mean duration and occurrence of maps 1-4, and the 12 transition probabilities. They go through layer normalisation, then one linear layer to 32 values and a GELU.
3. **Join:** the two vectors are concatenated per window, then the same gated attention pooling and output layer as Study 1 give one patient probability.

The microstate branch and the join add a few thousand parameters to LaBraM's 5.82 million (9,168 in the code, PC4/07). Name in code: `labram_ms`.

## Data, tests and training

Study 2 reuses Study 1's locked inputs unchanged, so its only new element is the model.

| Item | Study 2 |
| --- | --- |
| Data package | Study 1's, with the TUEG Y patch (MANIFEST as in PC1 checkpoint 15) |
| Splits and tests | Study 1's: T1 (5 folds x 3 repeats), T2, T3, T4 |
| Runs | A, B, C as in Study 1 |
| Training recipe | Study 1's: 5 head-only epochs at lr 1e-3, then the whole network at 1e-4; gated attention, 8 patients x up to 32 windows per step (Study 1 amendment 3); up to 40 epochs, early stopping on validation AUC; 32-bit, deterministic |
| Arms | `scratch` (LaBraM's published weights) and `pre` (LaBraM stage 1 seed k from Study 1; the microstate branch starts fresh) |
| Baseline | `labram`, rerun inside Study 2 on the same PC, commit and seeds |
| Validation threshold | 90% specificity on the TUEP validation patients |

## Rounds, units and machines

1. **Screening:** `labram` and `labram_ms`, runs A-C, both arms, repeat 0, folds 0-4, seed 0 (60 jobs). Checkpoints report completion only.
2. **Choice:** the run and arm with the highest mean **validation** AUC of `labram_ms`. The baseline uses the same run and arm. Written down and dated before confirmation starts.
3. **Confirmation:** the chosen setting, both models, 3 repeats x 5 folds x 5 seeds (75 units, 150 jobs). Nobody reads confirmation T1-T3 numbers until all 75 units are done.
4. **T4 once,** opened at the same moment as Study 1's T4.

**Units:** one fold of one repeat with one seed, holding both models, on one PC at one commit. **Machines:** LaBraM-MS needs a 12 GB GPU, so Study 2 runs only on PC1 and PC2 (RTX 5070, 12 GB each), in whole units. Study 2 never delays Study 1.

Study 2 job IDs start with `s2scr_` and `s2conf_`, so Study 1 merges never mix them in.

## Outcome, comparison and statistics

**Primary outcome:** the difference in patient-level T1 AUC, LaBraM-MS minus LaBraM, in the confirmation round.

**Test:** corrected resampled t-test (Nadeau and Bengio) on the paired differences, after averaging the 5 seeds within each fold and repeat (15 fold-repeats). Two-sided, α = 0.05. 95% interval by a paired patient bootstrap. One primary test, so no correction.

**Secondary, reported without a test of significance:**

- T2 share of normals flagged, T3 share of normal-looking epilepsy EEGs flagged, and T4 AUC, for both models, at the validation threshold.
- The 1, 2, 5, 10 and 14-minute scores.
- Both arms in screening (`scratch` and `pre`) for both models.
- Study 1's side-variable baseline as a reference row, and Study 1's TUAB caveat on run C.

Study 2 has no other analysis. Late fusion of a deep model with microstate features belongs to Study 1 (EEGNet + `microstates_lr`) and is cited from it.

## Rules, limitations and sign-off

**Rules:** all of Study 1's rules against peeking apply. Test patients never enter training, validation or the template; every choice uses validation patients only; nothing is rerun to improve a result; a change after the date is a dated deviation in `shared/DECISIONS.md`.

**Limitations, known now:**

- **Same patients as Study 1.** T1-T4 are shared, so the two papers are not independent tests; both papers say so.
- **LaBraM saw TUEP and TUSZ EEG** in its unlabelled pretraining (Study 1 limitation, unchanged).
- **The study template** was fitted on TUSZ patients outside every test set and was fixed before Study 2 existed.
- **Planned after Study 1 began.** Study 2 was proposed on 6 Dec 2026, after Study 1 screening had run and after one fold's validation AUCs had been viewed (see *Status and timing*); no test number of either study had been seen.

| Member | Approved |
| --- | --- |
| Mohammed Alqarni | 7 Dec 2026 |
| Abdulrahman Sunni | 7 Dec 2026 |
| Mohammed Alasad | 7 Dec 2026 |
| Nawaf Alghamdi | 7 Dec 2026 |
| Maan Alghamdi | 7 Dec 2026 |

**Preregistration date: 7 December 2026.**
