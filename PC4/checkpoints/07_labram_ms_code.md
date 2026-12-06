# Checkpoint: PC4 / 07_labram_ms_code.md

Status: DONE
Date and time: 2026-12-06 19:30, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: `942d77b` (branch `claude/zealous-hawking-8ht0u0`; started from `f4821a5`)
Ops repo commit at start: `a936f8b`

## What was done
- **Dependencies:** PC4/06 is DONE. `shared/DECISIONS.md` has the 6 Dec "Study 2" entry.
- **Model:** `labram_ms` is a new class, `LabramMS`, in `models/foundation.py`. PC5's LaBraM wrapper is unchanged.
  - **EEG branch:** the wrapper's own window embedding (200 values), the one Study 1 passes to its output layer. The wrapper's head is replaced by `Identity`.
  - **Microstate branch:**
    - Each window's `x_ms` is backfitted to the 4 study-template maps: every sample, argmax |r|, polarity ignored, no smoothing.
    - It uses PC4's `level0.microstate_lr.window_labels` and `features_runs`, called directly, not copied.
    - Then 24 features, LayerNorm(24), Linear(24 -> 32) and GELU.
  - **Join:** the two are concatenated per window into 232 values, before the patient pooling and output layer.
  - **Maps:** they come from the job's map step (`jobs.fold_maps_with_record`), which checks the pinned `TEMPLATE_SHA256`. They are stored in the model as a buffer and never trained.
- **Recipe (`train.py`):** `labram_ms` uses the foundation recipe.
  - In the head-only epochs the new output layer **and** the microstate branch train at `head_lr`, with the backbone frozen and in eval mode.
  - After that, the whole network trains at `finetune_lr`.
  - The `foundation` weight record (PC3/05) works unchanged, because `LabramMS` passes on the wrapper's `pretrained_info`.
- **Arms:**
  - `scratch` builds the wrapper exactly as `build_model("labram", pretrained=True)` does, with the published weights and their SHA-256 check.
  - `pre` loads `s1_labram_s<k>.pt` into the backbone. The head and the microstate branch start fresh.
  - There is no `rand` arm in Study 2.
- **Job IDs:**
  - `jobs.py` accepts `s2scr_` / `s2conf_` + `labram` | `labram_ms` + `scratch` | `pre`, with the optional `_rerun<n>`.
  - `make_job_list("s2scr", ...)` refuses other models and the `rand` arm.
- **Study 1 merge:** `merge.py` skips `s2scr_` / `s2conf_` folders. It counts them in `merge_report.md` / `.json` (`study2_ignored`) and never merges them or flags them as a problem.
- **No real job ran.** No Study 1 score or result was read. The published LaBraM weights were not downloaded: the tests use a small fake weight file with its SHA-256 patched in for the test.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Code commit | NeuroState_V2 `942d77b` | 7 files | - |
| New tests | `experiments/epilepsy/tests/test_labram_ms.py` | 23 tests | - |
| Pytest temp folder | `NS_WORKSPACE\tools\tmp\pc4_07_pytest\` | throw-away | - |

## Numbers that matter
**Parameter counts** (`n_params`, trainable, built with `pretrained=False`, 19 channels x 512 samples, 2 classes):

| | `labram` | `labram_ms` | difference |
|---|---|---|---|
| Network (window mode) | 5,820,338 | 5,821,250 | +912 |
| Gated attention pool (`AttentionPool(embed_dim)`) | 51,987 | 60,243 | +8,256 |
| Network + attention pool | 5,872,325 | 5,881,493 | +9,168 |

- **Where +912 comes from:** LayerNorm(24) = 48, Linear(24, 32) = 800, and a window head that is 232 x 2 + 2 instead of 200 x 2 + 2 (+64).
- **Where +8,256 comes from:** the attention V, U and classifier each see 32 more inputs: 2 x 32 x 128 + 32 x 2.
- **Window embedding:** 232 = 200 + 32.

**Tests** (both on the GPU, `--basetemp` in the workspace):
- `test_labram_ms.py`: 23 passed in 48 s.
- Whole suite: 362 passed, 4 failed, 8 skipped in 6.5 min. PC4/05 had 336 passed, 4 failed, 7 skipped.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`), NeuroState_V2 commit | passed (7 code / test files staged; pattern: no hits) |
| Privacy check (`shared/RULES.md`), this ops commit | passed (only `PC4/` text files staged; pattern: no hits) |
| `test_labram_ms.py` | 23 passed |
| Whole suite (`pytest experiments/epilepsy/tests --basetemp NS_WORKSPACE\tools\tmp\pc4_07_pytest`; `NS_RESULTS` / `NS_CKPT` / `NS_DATA` / `NS_STUDY_TEMPLATE` / `NS_FM_WEIGHTS` unset) | 362 passed, 4 failed, 8 skipped. The 4 failures are the known cbramod cuDNN "unable to find an engine" error (all 4 lines in the log); cbramod is not run. |
| Shapes: output [B, 2], embedding [B, 232], features [B, 24]; `inputs` = (`x`, `x_ms`) | passed |
| EEG branch gives exactly the `labram` wrapper's embedding (same seed) | passed (`torch.equal`) |
| 24 features = `microstate_lr.features_runs(window_labels(...))` on the same window = the Alzheimer study's `microstates.features`; map polarity flips change nothing | passed |
| Missing maps or wrong map shape refused | passed |
| Template SHA pinned for `labram_ms` jobs (another template file is refused) | passed |
| Study 2 IDs round-trip (4); `rand`, other models, Study 1 rounds with `labram_ms`, `s1_labram_ms`, `s2t4_`, fold 5 rejected (7) | passed |
| `make_job_list("s2scr", labram + labram_ms, runs A-C, r0, f0-4, s0, scratch + pre)` | 60 jobs, 12 per unit |
| `pre` arm path: `s2conf_labram_ms_..._s2_pre` -> `s1_labram_s2.pt` | passed |
| Head-only epochs: backbone unchanged, microstate branch changed; full epochs: backbone changed (attention and mean pooling) | passed |
| `scratch` loads the (fake) published weights and records their SHA-256 | passed |
| `pre` loads the LaBraM stage 1 backbone exactly | passed |
| Fake `s2scr_labram_ms_A_r0_f0_s0_scratch` job through `run_job.run_one` (pool = attention, 1 + 1 epochs) | `done`; `results.json` has round `s2scr`, level 3, template SHA, `foundation.pretrained` true with the weights SHA, `in_uv` 1.0 |
| Study 1 merge over that results folder | 0 entries, 0 problems, `study2` = 1; report line present |

## Code pushed to NeuroState_V2
- `942d77b` epilepsy: Study 2 model `labram_ms` (PC4/07): `LabramMS`, its route, the recipe hook, `s2scr_` / `s2conf_` IDs, Study 1 merge ignores them, 23 tests.

**Changed functions, for review** (one-off ownership exception, 6 Dec):
- **PC5:** `models/foundation.py`
  - New: `MS_N_FEATURES`, `MS_HIDDEN`, class `LabramMS`, `build_labram_ms`.
  - `FoundationModel` and `build_model` are unchanged.
- **PC2:** `models/__init__.py`
  - `NEEDS_MAPS` gains `labram_ms`.
  - New `FOUNDATION_RECIPE` (= `FOUNDATION` + `labram_ms`).
  - `build_model` has a `labram_ms` route.
  - `FOUNDATION` is unchanged, so `labram_ms` doesn't take the wrapper's route.
- **PC2:** `train.py`
  - New `_new_modules`, `_new_params`. They are empty for every other model, which therefore behaves exactly as before.
  - `_head_params`, `_set_frozen` and `_freeze_eval` now include those modules.
  - `fit`: `foundation = model_name in FOUNDATION_RECIPE`, and the `pre` arm loads into `getattr(model, "stage1_module", model)`.
  - Docstring and import updated.
- **PC3:** `jobs.py`
  - New `S2_ROUNDS`, `S2_MODELS`, `STAGE1_MODEL`, `_RE_S2`.
  - `FOUNDATION_MODELS`, `LEVEL`, `MODEL_BANDS` and `NEEDS_MAPS` gain `labram_ms`.
  - `parse_job_id`: an `_RE_S2` branch.
  - `make_job_list`: accepts the Study 2 rounds, with their model / arm check.
  - Module docstring updated.
- **PC3:** `run_job.py`
  - `build_cfg`: the `pre` checkpoint name uses `J.STAGE1_MODEL`.
- **PC4 (own):** `merge.py`
  - New field `Merge.study2`.
  - `merge` skips Study 2 folders.
  - `write_report` adds `study2_ignored` and one report line.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- None.

## Problems and deviations
- **Drive C: full mid-prompt.** C: filled up to 0 GB free (not by this prompt; its writes all went to D:). Windows could not grow the page file, and the first test run crashed on a 640 KB PyTorch allocation, not on the code.
  - The PC4 user freed space; C: now has 114.8 GB free.
  - All the test results above come from the run after that.
- **Pooling for Study 2 jobs isn't set by this code.** A job's pool comes from `train.DEFAULTS` (`pool: "mean"`) unless the job is given `--cfg pool=attention`. See the first question below.
  - `labram_ms` works with both pool modes (tested).
  - The fake job used `pool=attention`.
- **Published LaBraM weights not downloaded.** No test needed them (prompt step 5).

## Questions for the director
1. **Study 1 screening most likely trained with mean pooling, not the preregistered gated attention.**
   - `run_job.build_cfg` starts from `train.DEFAULTS`, which has `pool: "mean"`.
   - The `FALLBACK_CFG` in `run_job.py` (`pool: "attention"`, as in `shared/INTERFACES.md`) is used only when `train.DEFAULTS` is missing, and it exists.
   - No prompt in this repo passes `--cfg pool=attention` to a screening job.
   - `shared/PREREGISTRATION.md` (line 110) and `shared/PLAN.md` (line 57) say gated attention pooling.
   - The job PCs' `results.json` should record the pool actually used; PC4 holds no deep screening results to check.
   - No Study 1 code was changed.
   - **Decision needed:** whether Study 1 continues with mean pooling (a deviation to record) or is rerun with attention. Also, which pool Study 2 jobs use: its draft says "before attention pooling", and "the same as Study 1".
2. Changed functions above are owned by PC5 (`foundation.py`), PC2 (`models/__init__.py`, `train.py`) and PC3 (`jobs.py`, `run_job.py`). They may want to review them.

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for:
  - the release of the screening merge (rule 14a);
  - the director's answer on pooling;
  - further prompts. The real Study 2 jobs run on PC1.
