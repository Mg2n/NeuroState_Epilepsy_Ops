# PC4 / 04: switch every map user to the study template

Phase: 2
Depends on: `PC4/checkpoints/03_download_and_checks.md`; `PC1/checkpoints/12a_study_template_v3.md` (DONE); `shared/DECISIONS.md` has the 5 Dec entry "Study template final"
Writes code to: NeuroState_V2 `experiments/epilepsy/level0/` (yours), and **for this change only** the map step of PC3's `experiments/epilepsy/jobs.py` (one-off ownership exception, 5 Dec), with tests

## Goal

Level 0 microstates, hybrid and seqcnn all use the one study template, backfitting every sample (preregistration amendment 1). Then run the Level 0 microstate jobs of run A. No scores are read.

## Steps

1. **Template file:** with the PC4 user, download `NeuroState_Transfer/templates/study_template_2026-12-05.7z`, check the part SHA-256 against `PC1/checkpoints/12a_study_template_v3.md`, unpack (password given in the chat or typed at the 7-Zip prompt, rule 5a) to `NS_WORKSPACE\epilepsy\templates\study_template.json`, and check `study_template.load_template(sha256="7c321de26a05aac537019f28db895e093ca5ce0df33611a4bdb43d5a5ffbae5b")` loads it.
2. **`jobs.py` (PC3's file, map step only):** hybrid and seqcnn get the template maps from `load_template(sha256=<pinned>)` instead of a per-fold fit; the pinned SHA-256 is a single constant (for example in `study_template.py`, `TEMPLATE_SHA256`). `results.json` records the template SHA-256. A missing or different file stops the job. Remove per-fold map fitting from the job path (a fake-package stand-in for tests is fine). Change nothing else in `jobs.py`; list every changed function in the checkpoint so PC3 can review it.
3. **Level 0:** `microstates_lr` and `run_l0.py` use the template the same way; backfitting labels **every sample** (no cleaning). Add the secondary model `microstates_koenig_lr`: the same 24 features and classifier with the Koenig 2002 maps (`koenig_template.load_template()`), job IDs `l0_microstates_koenig_lr_...`. `fit_fold_maps` stays only for tests and the record.
4. **Tests:** template loaded with the right SHA, wrong SHA refused; hybrid / seqcnn jobs on the fake package use the template maps (a planted template comes back unchanged in `results.json`); backfit labels every sample; Level 0 microstates gives the same features for the same template. Whole suite with `--basetemp`; name any failure that isn't yours.
5. Commit and push (one commit for `jobs.py`, one for Level 0), record the hashes.
6. **Run Level 0 run A, repeat 0, folds 0-4** for `microstates_lr` and `microstates_koenig_lr` (10 jobs). Report only that they finished, run times, and a completeness-only merge (no scores, rule 14a).

## Checkpoint must include

- Template archive and file SHA-256s; commit hashes; the list of changed `jobs.py` functions; test counts; the 10 jobs finished and the merge result.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
