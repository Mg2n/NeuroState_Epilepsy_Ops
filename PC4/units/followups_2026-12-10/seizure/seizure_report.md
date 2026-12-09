# Microstates in seizure detection (TUSZ eval)

**Exploratory, added after unblinding (DECISIONS 9 Dec).** Window AUC per seed, mean over seeds 0-4; paired patient bootstrap 2000 resamples; Holm over 2.

| with vs without | AUC with | AUC without | diff [95% CI] | p | Holm p |
|---|---|---|---|---|---|
| hybrid vs eegnet | 0.915 | 0.913 | 0.002 [-0.005, 0.012] | 0.636 | 1.000 |
| labram_ms vs labram | 0.930 | 0.933 | -0.003 [-0.010, 0.004] | 0.507 | 1.000 |

Descriptive tables: seizure_window_auc.csv, seizure_events_thr05.csv, seizure_matched.csv.
