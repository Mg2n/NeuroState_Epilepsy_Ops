# Exploratory EEGNet pair: hybrid vs eegnet, run B

**Exploratory, added after unblinding (DECISIONS 8 Dec).** Not preregistered; prompted by the hybrid `pre` result after Study 1 was unblinded (PC4/15). Same T1 patients as the rest of Study 1.

## Gather (Exploratory, added after unblinding (DECISIONS 8 Dec))

Jobs: 300 / 300 (75 units); problems: 0; commits: 62a949dd288a; pool: attention; superseded earlier runs: 0; other Study 1 jobs ignored: 120

| model / arm / source / machine | jobs |
|---|---|
| eegnet/pre/explore/PC1 | 30 |
| eegnet/scratch/explore/PC1 | 30 |
| eegnet/pre/explore/PC2 | 45 |
| eegnet/scratch/explore/PC2 | 45 |
| hybrid/pre/study1/PC1 | 30 |
| hybrid/scratch/study1/PC1 | 30 |
| hybrid/pre/explore/PC2 | 45 |
| hybrid/scratch/explore/PC2 | 45 |

## T1 (Exploratory, added after unblinding (DECISIONS 8 Dec))

Seeds averaged per fold; AUC pooled per repeat, mean over 3 repeats; patient bootstrap 2000 resamples, seed 12345.

| model | arm | T1 AUC [95% CI] | bal. acc. at thr | sens at 90% spec | ECE |
|---|---|---|---|---|---|
| hybrid | scratch | 0.569 [0.500, 0.637] | 0.548 | 0.193 | 0.196 |
| eegnet | scratch | 0.569 [0.504, 0.633] | 0.542 | 0.180 | 0.179 |
| hybrid | pre | 0.626 [0.554, 0.697] | 0.556 | 0.233 | 0.070 |
| eegnet | pre | 0.637 [0.565, 0.705] | 0.584 | 0.220 | 0.057 |
| side_variables | - | 0.725 [0.657, 0.790] | nan | nan | nan |

## hybrid vs eegnet (Exploratory, added after unblinding (DECISIONS 8 Dec))

Corrected resampled t-test (two-sided, 15 fold-repeats); paired patient bootstrap 95% interval; Holm over these 2 comparisons.

| comparison | difference (mean per fold) | bootstrap difference [95% CI] | p | Holm p |
|---|---|---|---|---|
| hybrid vs eegnet run B scratch | -0.007 | -0.001 [-0.054, 0.053] | 0.768 | 0.863 |
| hybrid vs eegnet run B pre | -0.013 | -0.011 [-0.044, 0.022] | 0.432 | 0.863 |

## Machine check: PC2 vs PC3 hybrid B seeds 2-4 (Exploratory, added after unblinding (DECISIONS 8 Dec))

Per job pair, per-patient predicted probability (no labels read).

| arm | job pairs | identical | max abs diff (max / median) | median abs diff (median / max) | Pearson r (min / median) |
|---|---|---|---|---|---|
| all | 90 | 0 | 1.0000 / 0.4429 | 0.0391 / 0.3028 | 0.4717 / 0.9122 |
| pre | 45 | 0 | 0.9072 / 0.4339 | 0.0354 / 0.3028 | 0.4961 / 0.9178 |
| scratch | 45 | 0 | 1.0000 / 0.4910 | 0.0425 / 0.2717 | 0.4717 / 0.8898 |
