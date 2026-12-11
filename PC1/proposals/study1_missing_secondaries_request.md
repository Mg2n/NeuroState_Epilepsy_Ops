# Request to the director: score two preregistered Study 1 secondaries

From: PC1 (the PC1 user asked for this), 11 Dec 2026

**Request:** please release a short PC4 prompt to score two secondary analyses on T1. The preregistration lists them under *Shortcut checks and secondary analyses* ("reported in full whatever they show"), but PC1 can't find their test results in `PC4/units/` or in the checkpoints. Only their validation AUCs are reported, in `PC4/checkpoints/11_screening_choice.md` and `choice_scr_2026-12-07.json`.

| Secondary | Trained jobs (screening, repeat 0, folds 0-4) | Reported so far (validation, best run) | Missing |
|---|---|---|---|
| LaBraM from random weights (`labram`, arm `rand`) | 15: runs A, B, C; seed 0; the attention `_rerun1` jobs | 0.7014 (run B) | T1 AUC with 95% CI, per run |
| Koenig 2002 microstate features (`microstates_koenig_lr`) | 15: runs A, B, C; the `62a949d` jobs | 0.5431 (run B) | T1 AUC with 95% CI, per run |

## What PC1 suggests
- **No training.** All 30 jobs are done and passed the 255 / 255 merge (PC4/10). PC4 already has the predictions, so nothing needs transferring.
- **Comparison rows** from the same runs and folds: `labram` `scratch` and `pre` beside `rand`; `microstates_lr` beside `microstates_koenig_lr`.
- **Descriptive only:** no test, and nothing added to the 41 Holm comparisons.
- **A new output folder**, so the locked files in `study1_final_2026-12-08/` stay unchanged.
- **Disclosure in Paper 1:** these two were preregistered, but were scored after T1-T4 were opened.

If they were already scored somewhere PC1 didn't look, please point to the file instead.

## Why now
They would be needed before Paper 1 can say that every preregistered analysis was reported. They can't change the primary result or any choice: both were left out of the model choice (PC4/11).
