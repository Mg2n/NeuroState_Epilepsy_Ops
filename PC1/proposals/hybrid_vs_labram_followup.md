# Proposal (PC1, 9 Dec 2026): a closer look at our `hybrid` model next to LaBraM

Proposed by: Mohammed (PC1 user). Status: **proposal for the director and the team**. Nothing has been run, no code has been written and no new score has been read: every number below is already in `PC4/units/study1_final_2026-12-08/` (PC4/15) or an earlier checkpoint.

## Why

`hybrid` is the team's own model: EEGNet plus a microstate branch, 8,370 parameters. LaBraM is a published foundation model with 5,820,338 parameters (PC1/11), pretrained on a large EEG corpus. In Study 1, both with seizure pretraining (`pre`), they are close on every T1 measure:

| Study 1 (T1, 199 patients; T2 148; T3 52) | `hybrid` B `pre` | `labram` A `pre` | Better is |
|---|---|---|---|
| T1 AUC [95% CI] | 0.632 [0.558, 0.703] | 0.643 [0.577, 0.710] | higher |
| T1 AUC from only 1 minute of EEG | 0.638 | 0.643 | higher |
| Sensitivity at 90% specificity | 0.227 | 0.277 | higher |
| Calibration error (ECE) | 0.078 | 0.091 | lower |
| T2: normal EEGs wrongly flagged | 0.111 | 0.168 | lower |
| T3: epilepsy with a normal-read EEG, correctly flagged | 0.245 | 0.305 | higher |
| Parameters | 8,370 | 5,820,338 (about 700 times more) | – |

- **A model about 700 times smaller is close to LaBraM**, and it works as well on 1 minute of EEG as on 14 minutes. That matters for cheap, fast or on-device use.
- **Neither is proven better.** No direct test of `hybrid` `pre` vs `labram` `pre` exists. The preregistered level comparison (comparison 4) used `hybrid`'s chosen arm, `scratch` (0.565), and did not survive Holm.
- **The two runs differ.** `hybrid` is run B, `labram` run A: their training sets differ, so even a direct test would not be fully matched.
- **Both are below the side variables alone** (T1 AUC 0.725 for run B, 0.756 for run A). Whether either model adds anything to the side variables is still unknown, and it is the most important question for both.

## What is asked for

Everything below is **exploratory, added after Study 1 unblinding**. Each part is fixed before it runs, run once, and reported whatever it shows (rule 10), with Holm over the comparisons of this proposal.

### Part 1: analysis only, no new jobs (PC4 code, existing predictions)

1. **Direct comparison, `hybrid` B `pre` vs `labram` A `pre`, on T1:** paired patient bootstrap 95% interval on the AUC difference, corrected resampled t-test over the 15 fold-repeats, as in Study 1. Also T2 and T3 shares side by side with intervals.
2. **Does the EEG add anything to the side variables?** Side variables + `hybrid` vs side variables alone, and the same for `labram` (a simple combination fit on training folds only; Study 1's late fusion combined EEGNet with `microstates_lr`, never with the side variables). This tells us if either model brings new information.
3. **Do the two models agree?** Correlation of their patient probabilities, and how many patients each flags that the other misses; T1 AUC of their average as one extra row.
4. **Cost table:** parameters, model file size, and time to score one 14-minute recording on CPU and on GPU (measured on one PC, no labels needed).

### Part 2 (optional): a matched run

Run `hybrid` run A `pre` for the 75 confirmation units, so both models are compared on the same training set: 75 jobs at `62a949d`, IDs `conf_hybrid_A_r<r>_f<f>_s<k>_pre`, on the machines that own the units (rule 11: PC1 seeds 0-1, 30 jobs; PC3 seeds 2-4, 45 jobs), stage 1 `s1_hybrid_s<k>.pt`, kept in their own results folder like the EEGNet pair. Then repeat Part 1 point 1 with `hybrid` A `pre`. About 4 minutes per job on PC1.

**Why the runs matter (not chance).** Run B trains on 658 epilepsy patients (TUEP 80 + TUSZ Y 273 + TUEG Y 305), run A on 80. In screening (repeat 0, 5 folds, 1 seed; `comparisons.csv`), **every deep model scored higher with run B than run A**, 8 / 8 model-arm pairs, by +0.02 to +0.08 (none significant alone). So today's comparison gives `hybrid` the larger training set. At matched runs in screening, LaBraM `pre` is slightly ahead in both: run A 0.627 vs `hybrid` 0.613; run B 0.663 vs `hybrid` 0.655. **A matched rematch may therefore show a larger gap in LaBraM's favour**, and that would be reported as it is. A second difference: run B's epilepsy patients come from other datasets than its TUEP controls (dataset detector AUC 0.561 TUEG Y vs TUEP, 0.596 TUSZ Y vs TUEP; PC4/03), so run B can learn a little about the source dataset as well as the diagnosis.

**Alternative or addition:** run `labram` run B `pre` for the 75 units (75 jobs, one at a time, about 2-3 minutes each, same machines), so both models are compared on run B, the run each model did best on in screening.

### Part 3 (optional): what does the microstate branch do?

At test time, switch off `hybrid`'s microstate branch (zero its input) and measure how much T1 AUC changes. This shows how much the model leans on microstates. It needs a small piece of PC4 code and reads test predictions, so it belongs in the same single run as Part 1.

## Limits to state in any report

- Post hoc: chosen after seeing that `hybrid` `pre` is close to `labram` `pre`.
- `hybrid` `pre` was not `hybrid`'s preregistered pick (`scratch` was, by screening).
- A difference of a few AUC points between two runs of the same job is within machine noise (PC4/17 machine check: median r 0.91, 21 of 90 `hybrid` jobs r < 0.8 between PC2 and PC3).
- Microstates did not improve EEGNet for epilepsy diagnosis (PC4/17), so any `hybrid` strength may come from the rest of the model rather than from the microstates.

## For the hackathon

PC1 asks for the director's and team's OK before anything is shown outside the five members. Only aggregate numbers would be shown, the TUH corpus would be cited (rule 6a), and the limits above and the side-variable result would be shown with them. Study 2 scores stay closed until their own prompt.

Suggested honest wording: *"Our 8,000-parameter microstate model came within about 0.01 AUC of a 5.8-million-parameter foundation model at diagnosing epilepsy from interictal EEG, even from 1 minute of recording. Neither beat clinical side variables alone, and the gap between the two models is not statistically tested yet."*

This proposal goes together with `PC1/proposals/seizure_detection_microstates_followup.md` (9 Dec).
