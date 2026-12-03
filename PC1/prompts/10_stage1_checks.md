# PC1 / 10: environment fixes and the derived x_ms check

Phase: 1
Depends on: `PC1/checkpoints/09_stage1_code.md`
Writes code to: NeuroState_V2 `experiments/epilepsy/stage1.py` only if step 3 needs a fix (with a test)

## Goal

Make PC1's environment complete (all models and tests run), and check that the 2-20 Hz band that `stage1.py` derives for the seizure windows is close enough to the real one (decided 3 Dec, `shared/DECISIONS.md`).

## Steps

1. **Packages** (ask the PC1 user before downloading): install `requirements_models.txt` (`--no-deps`, as on PC2-PC5) and `experiments/epilepsy/level0/requirements_level0.txt` into the workspace venv. Check that torch and numpy did not change (`pip freeze` before / after).
2. **Git on the PATH**: ask the PC1 user to add `C:\Program Files\Git\cmd` to the user PATH (or do it with their OK), open a new shell, and check `python -c "import subprocess; print(subprocess.run(['git','--version'],capture_output=True,text=True).stdout)"`.
3. **Derived vs stored x_ms** (aggregate numbers only, nothing per patient in the checkpoint): take 200 diagnosis patients from T1 run A training (any fold, seeded draw), read their `x` and `x_ms`, derive `x_ms` from `x` with the same function `stage1.py` uses (run by run over continuous windows), and compare with the stored `x_ms`: per window Pearson correlation over all channels and samples, and RMS ratio derived / stored. Report the median, 5th percentile and 1st percentile of both, and the same split by windows at a run edge vs inside a run. Decision rule (3 Dec): median correlation at least 0.98 → derived `x_ms` is used; below → stop, report, the director decides.
4. **Cache folder**: set `NS_S1_MS_CACHE` to `NS_WORKSPACE\epilepsy\seizure_ms_cache` (inside the workspace; ask the PC1 user if the fast folder should hold it instead, it is about 19 GB). Don't fill it yet.
5. Run the whole suite (`pytest experiments/epilepsy/tests`) and report passed / failed / skipped, naming the owner of each failure.

## Done when

- Step 3 numbers are in the checkpoint; braindecode and lightgbm import; git is found from Python.

## Checkpoint must include

- Package versions installed; the step 3 table; test counts.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
