# Two preregistered Study 1 secondaries

No test; not among the 41 Holm comparisons. AUC pooled over the 5 folds of repeat 0; patient bootstrap 2000 resamples (seed 12345). Shares at each fold's validation threshold.

**T1. Preregistered secondary, descriptive, scored 11 Dec after T1-T4 were opened; screening jobs (1 repeat, 1 seed)**

| model | run | T1 AUC [95% CI] | patients |
|---|---|---|---|
| labram rand (secondary) | A | 0.552 [0.476, 0.632] | 199 |
| labram rand (secondary) | B | 0.581 [0.503, 0.655] | 199 |
| labram rand (secondary) | C | 0.554 [0.472, 0.633] | 199 |
| labram scratch | A | 0.607 [0.528, 0.682] | 199 |
| labram scratch | B | 0.626 [0.550, 0.698] | 199 |
| labram scratch | C | 0.566 [0.487, 0.647] | 199 |
| labram pre | A | 0.629 [0.552, 0.706] | 199 |
| labram pre | B | 0.643 [0.562, 0.716] | 199 |
| labram pre | C | 0.577 [0.497, 0.659] | 199 |
| microstates_koenig_lr (secondary) | A | 0.563 [0.478, 0.646] | 199 |
| microstates_koenig_lr (secondary) | B | 0.590 [0.515, 0.671] | 199 |
| microstates_koenig_lr (secondary) | C | 0.497 [0.419, 0.578] | 199 |
| microstates_lr | A | 0.537 [0.460, 0.616] | 199 |
| microstates_lr | B | 0.581 [0.501, 0.660] | 199 |
| microstates_lr | C | 0.482 [0.403, 0.563] | 199 |

**T2 and T3. Preregistered secondary, descriptive, scored 11 Dec after T1-T4 were opened; screening jobs (1 repeat, 1 seed)**

| model | run | T2 share flagged (min-max over folds) | T3 combined share | T3 held-out | T3 TUEP |
|---|---|---|---|---|---|
| labram rand (secondary) | A | 0.054 (0.014-0.182) | 0.162 | 0.061 | 0.241 |
| labram rand (secondary) | B | 0.146 (0.014-0.385) | 0.258 | 0.191 | 0.310 |
| labram rand (secondary) | C | 0.012 (0.000-0.034) | 0.069 | 0.070 | 0.069 |
| labram scratch | A | 0.114 (0.000-0.297) | 0.219 | 0.191 | 0.241 |
| labram scratch | B | 0.185 (0.027-0.405) | 0.242 | 0.200 | 0.276 |
| labram scratch | C | 0.001 (0.000-0.007) | 0.062 | 0.009 | 0.103 |
| labram pre | A | 0.131 (0.081-0.182) | 0.238 | 0.148 | 0.310 |
| labram pre | B | 0.134 (0.020-0.257) | 0.254 | 0.270 | 0.241 |
| labram pre | C | 0.001 (0.000-0.007) | 0.054 | 0.035 | 0.069 |
| microstates_koenig_lr (secondary) | A | 0.077 (0.041-0.149) | 0.165 | 0.200 | 0.138 |
| microstates_koenig_lr (secondary) | B | 0.128 (0.034-0.297) | 0.212 | 0.304 | 0.138 |
| microstates_koenig_lr (secondary) | C | 0.000 (0.000-0.000) | 0.023 | 0.009 | 0.034 |
| microstates_lr | A | 0.068 (0.007-0.115) | 0.127 | 0.113 | 0.138 |
| microstates_lr | B | 0.184 (0.068-0.466) | 0.235 | 0.270 | 0.207 |
| microstates_lr | C | 0.001 (0.000-0.007) | 0.023 | 0.009 | 0.034 |
