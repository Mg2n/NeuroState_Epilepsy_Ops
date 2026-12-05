# PC1 / 12a: the study template, final method (amendment 1)

Phase: 2
Depends on: `PC1/checkpoints/12_study_template.md`; `shared/PREREGISTRATION.md` has *Amendment 1* (5 Dec 2026)
Writes code to: NeuroState_V2 `experiments/epilepsy/study_template.py`, `stage1.py` (step 5 only) and their tests

## Goal

Put the amended template method into the code, fit the final template on the 300 independent patients, rerun both preregistered rules exactly, and share the template (decided 5 Dec, `shared/DECISIONS.md`). No labels, no scores.

## Steps

1. Pull NeuroState_V2.
2. **`study_template.py`:** add the method as decided: per patient GFP / median GFP, drop peaks above 2.5 x the median (`clean=True`, the default); two-step fit (4 maps per patient, n_init 10, patients with at least 200 peaks; then 4 group maps from the patient maps, n_init 100); same numbering and sign rules as 12. Keep the old pooled fit available only as `method="pooled"` for the record. Tests on the fake package: the cut drops exactly the peaks above 2.5 x median; same seed gives the same template; two-step on a planted 4-map signal recovers it (|r| > 0.95).
3. **Fit** on the 300 template patients (same list as 12). Report GEV (cleaned peaks), n patients used, n peaks before / after cleaning, run time, the 4x4 |r| against Koenig, and the SHA-256. If it equals the trial candidate `97b3487d...07ec`, say so; if not, say why.
4. **Both rules, exactly as preregistered:** stability (5 half-splits, seeds 1-5, same method; all 4 maps |r| >= 0.90 in all 5) and fold fit (repeat 0, runs A and C, folds 0-4; template GEV vs fold maps' GEV on cleaned fold peaks, gap <= 0.05). Pass / fail per rule. If either fails, stop and report: don't try other variants.
5. **`stage1.py`:** every stage 1 checkpoint and its results record the start weights (for LaBraM, `model.pretrained_info`: weight file, SHA-256, `in_uv`, `pretrained`). Test it.
6. If both rules pass: save `NS_WORKSPACE\epilepsy\templates\study_template.json`, and with the PC1 user (password typed at the 7-Zip prompt) upload it as `templates/study_template_<date>.7z` to `NeuroState_Transfer` with the part SHA-256. **Not in git.**
7. Commit and push the code; run the suite with `--basetemp` inside the workspace.

## Checkpoint must include

- Template numbers, both rule tables with pass / fail, the template SHA-256, the archive SHA-256, commit hash, test counts.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
