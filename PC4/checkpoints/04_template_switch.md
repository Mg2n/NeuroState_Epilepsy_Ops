# Checkpoint: PC4 / 04_template_switch.md

Status: DONE
Date and time: 2026-12-05 18:50, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: `47f7f23` (branch `claude/zealous-hawking-8ht0u0`)
Ops repo commit at start: `864158b`

## What was done
- **Dependencies:** PC4/03 is DONE. PC1/12a is DONE. `shared/DECISIONS.md` has the 5 Dec entry "Study template final".
- **Template file (step 1):**
  - The PC4 user downloaded `NeuroState_Transfer/templates/study_template_2026-12-05.7z` by browser into `NS_WORKSPACE\epilepsy\transfer_in\templates\`.
  - Archive: 1,697 bytes, SHA-256 `2acfb7efa712139eb6a6955e2aa4b32fb034fba20553f194793d535957ce9c13`, equal to PC1/12a.
  - The PC4 user ran 7-Zip and typed the password; Claude never saw it. 7-Zip reported "Everything is Ok".
  - `NS_WORKSPACE\epilepsy\templates\study_template.json`: 3,109 bytes, SHA-256 `7c321de26a05aac537019f28db895e093ca5ce0df33611a4bdb43d5a5ffbae5b`, equal to the pinned value.
  - `study_template.load_template(sha256=...)` loads it as [4, 19]. The file was made read-only.
- **`jobs.py` (PC3's file, map step only; step 2), commit `498585f`:**
  - Hybrid and seqcnn get the study template from `load_template(sha256=TEMPLATE_SHA256)`.
  - The pinned SHA-256 is one constant, `study_template.TEMPLATE_SHA256`, which is read at call time.
  - A missing file, or a file with another SHA-256, stops the job.
  - There is no per-fold fit and no map cache any more.
  - A stand-in fitter is accepted for fake packages only; a real package refuses it.
- **Level 0 (step 3), commit `47f7f23`:**
  - `microstates_lr` backfits the template on every sample of `x_ms` (argmax |r|, no smoothing, no sample dropped).
  - New secondary model `microstates_koenig_lr`: the same 24 features and LR, with the Koenig 2002 maps. Job IDs are `l0_microstates_koenig_lr_...`.
  - Each `results.json` records the map source, file name and SHA-256.
  - `fit_fold_maps` stays only for tests and the record.
- **Tests (step 4)** are listed below.
- **Run (step 6):** Level 0 run A, repeat 0, folds 0-4, for `microstates_lr` and `microstates_koenig_lr`: 10 jobs. **No scores were read** (rule 14a).

### Every change outside `level0/` (for PC3 / PC1 review)
| File | Function / name | Change |
|---|---|---|
| `jobs.py` | `L0_MODELS`, `LEVEL` (and `_RE_L0`, which is built from `L0_MODELS`) | `microstates_koenig_lr` added (level 0), so its job IDs parse |
| `jobs.py` | `fold_maps_with_record(job, fit_set, fitter=None)` | **new**: returns (template maps float32, record for `results.json`); a stand-in `fitter` only on a fake package |
| `jobs.py` | `fold_maps(job, fit_set, fitter=None, cache_dir=None)` | now a wrapper returning the maps of `fold_maps_with_record`; `cache_dir` is ignored; nothing is fitted or cached |
| `jobs.py` | `_pc4_map_fitter()` | **unchanged**; no job path uses it any more, but `stage1.stage1_maps` still does (PC1/14 switches stage 1) |
| `run_job.py` | `run_one` | 2 lines: calls `fold_maps_with_record`; `results.json` has `"maps"` (source, file, SHA-256) and `cfg.maps` holds the same record instead of the text "fold maps (cached ...)" |
| `study_template.py` | `TEMPLATE_SHA256` | **new constant** (the pinned SHA-256), as the prompt suggests |
| tests | `test_runner.py`, `test_merge.py`, new helper `tests/_planted_template.py` | see Checks |

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Template archive (received) | `NS_WORKSPACE\epilepsy\transfer_in\templates\study_template_2026-12-05.7z` | 1,697 bytes | `2acfb7efa712` |
| Study template (not in git, read-only) | `NS_WORKSPACE\epilepsy\templates\study_template.json` | 3,109 bytes, [4, 19] | `7c321de26a05` |
| Level 0 microstates, run A r0 | `NS_RESULTS\l0_microstates_lr_A_r0_f{0-4}\` | 5 jobs | - |
| Level 0 Koenig secondary, run A r0 | `NS_RESULTS\l0_microstates_koenig_lr_A_r0_f{0-4}\` | 5 jobs | - |
| Run log (no scores) | `NS_RESULTS\pc4_04_l0_ms_runA.log` | 1 | - |

## Numbers that matter
Source: each job's `results.json` (`minutes`, `feature_info.feature_seconds`).

**Level 0 run A, repeat 0.** All 10 jobs finished, at commit `47f7f23` on machine PC4; no scores were read.

| Model | Maps (SHA-256) | f0 | f1 | f2 | f3 | f4 |
|---|---|---|---|---|---|---|
| `microstates_lr` | study template `7c321de26a05` | 40.9 s | 20.7 s | 20.8 s | 21.5 s | 20.8 s |
| `microstates_koenig_lr` | Koenig 2002 local copy `53854626da55` | 21.2 s | 21.2 s | 21.2 s | 21.2 s | 21.4 s |

- Total: 3.9 min.
- Feature extraction is almost all of it: 20.6-21.3 s per job, and 38.4 s for the first job (cold disk cache). The LR fit takes 0.01-0.04 s.

**Completeness merge** (`merge.py` without `--scores`) on all 20 Level 0 run A r0 jobs (spectral from PC4/03 plus microstates):
- **20 / 20 finished.**
- No lock, machine or label problems.
- **5 "commit" problems:** in each unit `l0_r0_f0`-`f4`, the spectral jobs ran at `cc707d8` (PC4/03) and the microstates jobs at `47f7f23`. See Questions.
- A merge listing only the 10 new jobs gives 10 / 10 finished. It also lists the 10 spectral jobs as "not in jobs.csv", because the merge reads the whole results folder.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (only PC4 text files staged; pattern: no hits) |
| Privacy pattern on the NeuroState_V2 diff `4819e13..47f7f23` | 0 hits |
| Archive SHA-256 vs PC1/12a | equal |
| `study_template.json` SHA-256 vs pinned | equal; `load_template(sha256=...)` loads [4, 19] |
| New tests | 9, all pass: template right SHA loads and wrong SHA is refused; pinned constant = final SHA; real template loads if present; backfit labels every sample; same template gives the same features in every fold / run; hybrid and seqcnn jobs get the planted template unchanged (and `results.json` records its SHA-256); wrong or missing template stops a hybrid / seqcnn job; stand-in refused on a real package; stand-in sees fit patients only |
| Changed tests | `test_job_end_to_end` adds `microstates_koenig_lr` and fails if `fit_fold_maps` is called; `test_merge` plants a template for its Level 0 jobs |
| `test_level0.py` + `test_runner.py` + `test_merge.py` | 122 passed, 1 skipped (real template, before unpacking) |
| Whole suite (`pytest experiments/epilepsy/tests`, `--basetemp` in the workspace, `NS_RESULTS` / `NS_CKPT` / `NS_DATA` unset) | 322 passed, 4 failed, 8 skipped |
| The 4 failures | `test_foundation.py` cbramod (fine-tuning epoch, ten-channel, bf16, same seed): the known cuDNN "unable to find an engine" error on this PC (STATUS since PC4/02). Not PC4's code; cbramod is not run. |
| Real-template test after unpacking | passed |

## Code pushed to NeuroState_V2
- `498585f`: `jobs.py` map step uses the pinned study template; stand-in for fake packages only; `results.json` records the maps (`run_job.py`, 2 lines); `microstates_koenig_lr` job IDs; tests.
- `47f7f23`: Level 0 `microstates_lr` backfits the pinned study template (every sample); secondary `microstates_koenig_lr`; tests.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Received:** `NeuroState_Transfer/templates/study_template_2026-12-05.7z`, downloaded by browser by the PC4 user on 5 Dec.
  - Archive and file SHA-256 are equal to PC1/12a.
- Nothing was sent.

## Problems and deviations
- **`run_job.py` (PC3) changed by 2 lines.** The prompt allows only `jobs.py`'s map step, but it also asks that `results.json` record the template SHA-256. `results.json` is written in `run_job.run_one`, so that line had to change. Nothing else in `run_job.py` changed.
- **The `jobs.py` model list changed** (`L0_MODELS`, `LEVEL`). This is outside the map step, but it is needed for the `l0_microstates_koenig_lr_...` job IDs that the prompt names.
- **`study_template.py` (PC1) gained the `TEMPLATE_SHA256` constant**, as the prompt suggests. Its fitting and loading code is unchanged.
- **`stage1.stage1_maps` still fits maps through `_pc4_map_fitter`.** That is PC1/14's switch. Until then a hybrid / seqcnn stage 1 run on the old code would not use the template.
- The `jobs.py` and Level 0 commits went in before the template file was here. The real-template test was skipped in the full run and passed after unpacking.

## Questions for the director
- **Mixed commits inside a Level 0 unit.** Units `l0_r0_f0`-`f4` hold spectral jobs at `cc707d8` and microstates jobs at `47f7f23`, so the merge flags 5 "commit" problems. The spectral code did not change between the two commits; only the microstate map step and the model list did. Should the merge accept different commits for different Level 0 models in one unit? Or should the spectral run A jobs be run again at the new commit under `_rerun1` IDs (rule 15)?
- **`shared/INTERFACES.md`** still describes per-fold maps cached in `NS_RESULTS/maps` and `fit_fold_maps` as the shared function. Should it now point to `jobs.fold_maps_with_record`, `level0.microstate_lr.study_maps` and `study_template.TEMPLATE_SHA256`?

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for:
  - the director's answer on mixed commits in Level 0 units;
  - the release of the screening merge (rule 14a);
  - further phase 2 prompts.
