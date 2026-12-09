# Study 2 preregistered analysis: LaBraM-MS vs LaBraM

Confirmation, run A pre; seeds averaged per fold; bootstrap 2000 resamples, seed 12345. T4 not computed.

## Primary (one test, no correction)

| T1 AUC difference, labram_ms minus labram | 95% CI (paired patient bootstrap) | t | p | folds better / worse |
|---|---|---|---|---|
| -0.003 (bootstrap -0.007) | [-0.033, 0.019] | -0.11 | 0.915 | 6 / 8 |

## T1 (secondary, no test)

| model | T1 AUC [95% CI] | bal. acc. at thr | sens at 90% spec | ECE |
|---|---|---|---|---|
| labram_ms | 0.641 [0.575, 0.705] | 0.589 | 0.240 | 0.081 |
| labram | 0.648 [0.581, 0.715] | 0.587 | 0.230 | 0.097 |
| side_variables | 0.756 [0.692, 0.818] | - | - | - |

Other secondary tables: s2_t2_t3.csv, s2_short_recordings.csv, s2_screening_t1.csv (run C: Study 1's TUAB caveat).
