# PC4 / 15: open the Study 1 results (T1, T2, T3)

Phase: 4 (analysis)
Depends on: `PC4/checkpoints/14_final_analysis_code.md`; **`shared/DECISIONS.md` has an entry "Team go for Study 1 unblinding"** (if not, stop: this prompt must not run before it)
Writes code to: NeuroState_V2 `final_analysis.py` only for the three 8 Dec answers (step 1), with tests, **before** the scores run

## Goal

Compute the preregistered Study 1 results once, exactly as coded and tested, and report them. **T4 stays closed.** Study 2 (`s2*`) jobs stay out.

## Steps

1. **Before any score:** apply the 8 Dec answers in `final_analysis.py` (comparison 5 = hybrid B scratch vs EEGNet B scratch; Holm over the 41 comparisons; T3 combined 52-patient share as the headline, parts beside it). Tests, commit, push; record the hash. This is the analysis commit.
2. Run the exact command of `PC4/checkpoints/14_final_analysis_code.md` at the analysis commit, with `--scores`, into a **new** folder `study1_final_<date>`. Run it **once**. If it fails, fix the cause, record it, and run again; never change an analysis choice after seeing a number.
3. **Report in the checkpoint** (aggregate only, no patient codes):
   - **T1 headline table:** each confirmation version (7) and the 3 side-variable reference rows: patient-level AUC (mean over 3 repeats) with 95% bootstrap interval; balanced accuracy, sensitivity, specificity at the validation threshold; sensitivity at 90% specificity; ECE. Patients: 199 per repeat.
   - **Primary hypothesis:** for each level winner, whether the AUC interval excludes 0.5.
   - **Comparisons 1-5:** difference in AUC, 95% interval, corrected t-test p, Holm-adjusted p; label "screening" or "confirmation".
   - **T2** share flagged (of 148), **T3** combined share (of 52) and its two parts, per confirmation version.
   - **Short recordings:** T1 AUC at 1, 2, 5, 10 and 14 minutes per confirmation version.
4. Copy the result tables (aggregate CSV / Markdown only) into `PC4/units/study1_final_<date>/` in this repo after the privacy check.

## Checkpoint must include

- The analysis commit; the command; every table above; any failure and its fix.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
