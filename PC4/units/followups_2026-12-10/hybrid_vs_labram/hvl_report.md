# hybrid next to LaBraM

**Exploratory, added after unblinding (DECISIONS 9 Dec).** T1, Study 1 confirmation jobs; seeds averaged per fold; corrected resampled t-test; paired patient bootstrap 2000 resamples (seed 12345); Holm over 4.

| # | comparison | diff | bootstrap diff [95% CI] | t | p | Holm p | folds better / worse |
|---|---|---|---|---|---|---|---|
| 1 | hybrid B pre vs labram A pre | -0.024 | -0.012 [-0.067, 0.046] | -0.73 | 0.477 | 1.000 | 5 / 9 |
| 2 | side variables + hybrid B pre vs side variables alone (run B) | 0.010 | 0.010 [-0.015, 0.036] | 0.67 | 0.513 | 1.000 | 9 / 6 |
| 3 | side variables + labram A pre vs side variables alone (run A) | 0.026 | 0.018 [-0.009, 0.047] | 1.40 | 0.183 | 0.731 | 12 / 3 |
| 4 | hybrid B pre, microstate input set to zero, vs as trained | -0.014 | -0.057 [-0.112, -0.004] | -0.89 | 0.389 | 1.000 | 4 / 11 |

| version | T1 AUC [95% CI] |
|---|---|
| hybrid B pre | 0.632 [0.558, 0.703] |
| labram A pre | 0.643 [0.577, 0.710] |
| side variables B | 0.725 [0.657, 0.790] |
| side variables A | 0.756 [0.692, 0.818] |
| side variables B + hybrid B pre | 0.735 [0.666, 0.800] |
| side variables A + labram A pre | 0.774 [0.713, 0.828] |
| average of hybrid B pre and labram A pre | 0.648 [0.578, 0.714] |
| hybrid B pre, microstate input zero | 0.575 [0.516, 0.635] |

Descriptive tables: hvl_t1.csv, hvl_t2_t3.csv, hvl_agreement.csv, hvl_cost.csv.
