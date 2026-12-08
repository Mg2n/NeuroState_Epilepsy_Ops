# PC4 / 18: Study 2 merge mode and screening choice (validation only)

Phase: Study 2
Depends on: `PC2/checkpoints/08_study2_screening.md` (DONE); `PC4/checkpoints/16_explore_eegnet_code.md` (DONE)
Writes code to: NeuroState_V2 (`experiments/epilepsy/`)

## Goal

Make the preregistered Study 2 choice (`shared/STUDY2_PREREGISTRATION.md`, *Rounds*, step 2): **the run and arm with the highest mean validation AUC of `labram_ms`** over the 5 screening folds; the baseline `labram` uses the same run and arm. **Only validation numbers are computed. No T1, T2, T3 or T4 number is computed or written.**

## Steps

1. **Code (PC2's question in PC2/08):** `merge.py` skips `s2scr_` / `s2conf_` folders. Add a Study 2 mode (`--study 2`): it merges only `s2scr_` / `s2conf_` jobs, with the same checks (missing, duplicate, unit machine, commit `62a949d`, pool attention, lock, label, T4 rows), and refuses any Study 1 or exploratory job. Study 1 mode is unchanged: the planted Study 1 world gives byte-identical outputs before and after (same check as PC4/16). Add a Study 2 choice in `choice.py` that applies the rule above (validation only; ties broken by the smaller run letter, then `scratch`, and reported) and writes `choice_s2scr_<date>.json`. Tests on planted fake folders against hand computations. Whole suite, commit, push.
2. **Real data:** download `predictions/pred_PC2_s2scr_2026-12-08.7z`, check its SHA-256 against PC2/08 (`1628c1f0bb09...`), unpack into a new folder `NS_WORKSPACE\epilepsy\study2_screening\` (team password, rule 5a). Completeness merge in Study 2 mode, no scores: expect 60 / 60, 0 problems. If not, stop and report.
3. **Run the choice** (validation only). Copy `choice_s2scr_<date>.json` to `PC4/units/` (aggregate numbers only: the mean validation AUC per model, run and arm, 12 rows).

## Checkpoint must include

- Commit; changed functions per file; test counts and the byte-identity check; completeness merge result; **the chosen run and arm**, with the 12 mean validation AUCs. No T1-T4 number.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
