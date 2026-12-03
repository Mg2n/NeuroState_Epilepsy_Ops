# Checkpoint: PC1 / 10_stage1_checks

Status: DONE
Date and time: 2026-12-03 13:46
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: 9336384 (branch claude/zealous-hawking-8ht0u0, equal to origin after `git fetch`)
Ops repo commit at start: a85c594

## What was done
- Dependency: checkpoint 09 is DONE.
- **Derived vs stored `x_ms`** (step 3):
  - compared on T1 run A training patients;
  - used `stage1.derive_x_ms` and `stage1.continuous_runs`, the same functions stage 1 uses;
  - the median correlation is 0.9991, above the 0.98 rule, so the derived `x_ms` is used for stage 1;
  - no code change was needed.
- **Packages** (step 1, with the PC1 user's OK):
  - installed `requirements_models.txt` with `--no-deps`, and `level0/requirements_level0.txt`, into the workspace venv;
  - `pip freeze` before and after: 7 packages added, none changed or removed;
  - torch 2.14.1+cu130 and numpy 2.5.5 are unchanged.
- **Git on the PATH** (step 2, with the PC1 user's OK):
  - added `C:\Program Files\Git\cmd` to the Windows **user** PATH;
  - Python now finds `git version 2.56.1.windows.1`.
- **Cache folder** (step 4):
  - the PC1 user chose the fast SSD over the workspace hard disk (G: has 84 GB free; C: has 576 GB);
  - `NS_S1_MS_CACHE` = `C:\NeuroState_Fast\epilepsy\seizure_ms_cache`, a user environment variable;
  - the PC1 user approved the folder as part of the workspace. It is created and empty, not filled.
- **Whole suite** (step 5): 264 passed, 5 failed, 3 skipped. All 5 failures are PC4's and are already in PC4/02 step 1b.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Packages in the workspace venv | `G:\NeuroState\Claude_Workspace\venvs\eeg_report` | 7 added | n/a |
| `NS_S1_MS_CACHE` | `C:\NeuroState_Fast\epilepsy\seizure_ms_cache` | empty folder | n/a |
| User PATH entry | `C:\Program Files\Git\cmd` | 1 | n/a |

Packages installed:
- braindecode 2.1.0
- docstring-inheritance 3.0.0
- einops 0.8.2
- h5py 3.16.0
- torchaudio 2.11.1
- torchinfo 1.8.0
- lightgbm 4.7.0

`narwhals` 2.29.0, numpy and scipy were already present. `from braindecode.models import Deep4Net, ShallowFBCSPNet` and `import lightgbm` both work, and CUDA is still available.

## Numbers that matter
**Derived vs stored `x_ms`** (step 3), aggregate only:
- **Draw:** `splits/t1_r0.csv`, the training folds of fold 0 (all folds except 0), seed 0. That is 159 patients, all with windows, 259 continuous runs and 33,187 windows. The training folds hold only 159 patients, so all of them were used instead of 200.
- **Correlation:** per window, Pearson over all 19 channels x 512 samples.
- **RMS ratio:** derived / stored.
- **Run edge:** the first or last window of a continuous run.
- **Clipped:** `clip_frac` > 0, meaning the stored signal was clipped at ±800 µV.

| Windows | n | Corr median | Corr p5 | Corr p1 | RMS ratio median | RMS ratio p5 | RMS ratio p1 |
|---|---|---|---|---|---|---|---|
| All | 33,187 | **0.9991** | 0.9905 | 0.9680 | 0.9952 | 0.9719 | 0.9251 |
| At a run edge | 512 | 0.9886 | 0.9515 | 0.9030 | 0.9970 | 0.9434 | 0.7782 |
| Inside a run | 32,675 | 0.9991 | 0.9917 | 0.9738 | 0.9952 | 0.9722 | 0.9288 |
| With clipping | 201 | 0.9738 | 0.8856 | 0.8701 | 0.8906 | 0.7125 | 0.5610 |
| Without clipping | 32,986 | 0.9991 | 0.9911 | 0.9747 | 0.9952 | 0.9733 | 0.9429 |

- RMS ratio 95th / 99th percentiles, all windows: 0.9983 / 1.0002. The derived band is about 0.5% weaker on average.
- The two weak groups are small:
  - **Run edges** (1.5% of windows): the filter sees only one side of the gap.
  - **Clipped windows** (0.6%): `x` was clipped at ±800 µV before storage, while the stored `x_ms` was filtered before clipping.
- Decision rule (3 Dec): the median, 0.9991, is ≥ 0.98, so the derived `x_ms` is used.
- The run took 37 s. The script lives in PC1's session scratch folder; nothing was written to the package.

**Whole suite** (`pytest experiments/epilepsy/tests`, Git on the PATH, 264.5 s):

| Result | Count |
|---|---|
| passed | 264 |
| failed | 5 |
| skipped | 3 (`test_foundation.py`: published weights not downloaded on PC1) |

Before prompt 10 the suite had 21 failures. The 16 that are gone were deep4 / shallow / braindecode (12), Level 0 GBM / dataset detector (3) and PC3's pool claim (1). Missing packages and Git caused them.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (aggregate numbers only, no patient codes, names only) |
| Tests (`pytest experiments/epilepsy/tests`) | 264 passed, 5 failed (all PC4), 3 skipped |
| torch / numpy unchanged (`pip freeze` before / after) | yes: only the 7 packages above were added |
| braindecode and lightgbm import | yes |
| git found from Python (`subprocess.run(['git','--version'])`) | yes, `git version 2.56.1.windows.1` |
| Derived `x_ms` median correlation ≥ 0.98 | yes, 0.9991 |

Failures (owner PC4; the fixes are already in PC4/02 step 1b, `shared/DECISIONS.md` 3 Dec item 7):

| Test | Cause |
|---|---|
| `test_level0.py::test_assemble_no_leak[A]`, `[B]`, `[C]` | the fake package has no `splits/LOCK.sha256` (`LockError`) |
| `test_level0.py::test_maps_fitted_on_training_patients_only` | the same |
| `test_checks.py::test_side_variables_runs` | `JobIdError: not a valid job ID: 'l0_side_A_r0_f0'` (needs a real Level 0 job ID) |

## Code pushed to NeuroState_V2
none. Step 3 needed no fix in `stage1.py`.

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **159 patients instead of 200:** the T1 run A training folds of fold 0 hold only 159 patients, so all of them were used.
- **Cache on the fast SSD:** at the PC1 user's choice, the cache goes in `C:\NeuroState_Fast\epilepsy\seizure_ms_cache`, not the default `NS_WORKSPACE\epilepsy\seizure_ms_cache`.
  - Reasons: reading speed (G: is a hard disk), and G: has only 84 GB free.
  - The folder sits next to the package, not inside it, so `MANIFEST.sha256` and `package.py --verify` are unaffected.
  - `stage1.py` reads `NS_S1_MS_CACHE`, so the code needs no change.
- **Environment variables:** the PATH entry and `NS_S1_MS_CACHE` are Windows user variables. Shells and apps started before 3 Dec 13:40 don't see them until they are restarted, so PC1 jobs should be started from a new shell.

## Questions for the director
none

## Next
- No PC1 prompt is left without a checkpoint. PC1 waits for the phase 2 stage 1 runs.
- Stage 1 EEGNet, Deep4 and Shallow can run now, with `python -m experiments.epilepsy.stage1 --job ...` until PC3/03 lands.
- LaBraM also needs its published weights on PC1. They aren't downloaded yet, and downloading them needs the PC1 user's OK.
- Hybrid / seqcnn stage 1 waits for PC4/02 step 1b (Koenig order, 200k cap).
