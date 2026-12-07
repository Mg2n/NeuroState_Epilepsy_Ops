# PC4 / 09: a validation-only screening choice, and the screening results on PC4

Phase: 2
Depends on: `PC4/checkpoints/08_attention_default.md`; `PC1/checkpoints/19_screening_folds23_BC.md`, `PC2/checkpoints/07_screening_attention.md`, `PC3/checkpoints/06_screening_attention.md` (all DONE)
Writes code to: NeuroState_V2 `experiments/epilepsy/merge.py` (or a new `choice.py`) and tests. PC4 is the code PC (6 Dec).

## Goal

Get the screening choice ready so it can run the moment Study 2 is dated, **without any T1, T2, T3 or T4 number ever being computed or written**. No score of any kind is read in this prompt.

## Steps

1. Pull NeuroState_V2.
2. **Choice-only mode** (for example `python -m experiments.epilepsy.merge --choice-only ...` or `choice.py`): reads the job folders, keeps **only the validation rows** (`test == "val"`) of each job's predictions **before** any metric is computed, builds the metric table for validation only, and calls `screening_choice` (by level, and by model for the report). It writes only `choice.json` (chosen run and arm per level and per model, with `val_auc` and `n_folds`) and a validation-only table. It refuses `--final`, `--scores` and any test other than `val`. It runs the same completeness and pool checks as the merge first and stops on any problem.
3. **Late fusion** in screening is chosen the same way on validation (Study 1's rule: per EEGNet arm, from saved validation predictions). Check that the choice-only mode handles it; add it if not.
4. **Tests** on the fake package: the output files contain no T1-T4 row or column; a T1 value planted in a fake prediction file never reaches any output (grep the outputs); the choice matches `screening_choice` on the full table; problems stop the run.
5. Whole suite with `--basetemp`; commit, push, record the hash.
6. **Screening results on PC4 (no scores):** with the PC4 user, download the attention screening archives of PC1 (`pred_PC1_scr_att_f23_*`), PC2 (`pred_PC2_scr_att_*`; if `pred_PC2_scr_att_2026-12-07_v2.7z` exists, use it: PC2/08, the original was not packed with the team password) and PC3 (`pred_PC3_scr_att_*`) from `NeuroState_Transfer/predictions/` (the folder in `shared/TRANSFER.md`; some prompts said `pred/`), check every part SHA-256 against those PCs' checkpoints (PC2's v2 against `PC2/checkpoints/08_fix_archive_password.md`); every archive opens with the **team** password: if one says "Wrong password", don't guess, stop and report which archive; unpack them (rule 5a) into `NS_WORKSPACE\epilepsy\screening_all\` next to PC4's own Level 0 job folders. Run only the **completeness** merge (no scores, no choice): expect 195 deep `_rerun1` jobs + 60 Level 0 jobs, 0 problems, 0 pool problems. **Don't run the choice yet**: it waits for the Study 2 date (`shared/DECISIONS.md`).

## Checkpoint must include

- Commit; the choice-only command line; test counts; download checks; the completeness merge result.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
