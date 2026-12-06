# Checkpoint: PC4 / 08_attention_default.md

Status: DONE
Date and time: 2026-12-06 20:20, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: **`62a949d`** (`62a949dd288a06b5516c199418c777c286b813c1`, branch `claude/zealous-hawking-8ht0u0`; started from `942d77b`). **This is the job commit of the attention rerun.**
Ops repo commit at start: `a663d96`

## What was done
- **Dependencies:** PC4/07 is DONE. `shared/DECISIONS.md` has the 6 Dec entry "screening trained with mean pooling".
- **Default pool (step 2):**
  - `train.DEFAULTS["pool"]` is now `"attention"`. `run_job.FALLBACK_CFG` already was.
  - `"mean"` runs only when a job asks for it (`--cfg pool=mean`).
  - Stage 1 (`stage1.py`) has its own settings without a pool and is unchanged.
- **Record (step 3):**
  - `results.json` already had `cfg.pool`: `build_cfg` copies the whole of `train.DEFAULTS`. So the screening jobs at `faf2ac7` should show `"mean"` there.
  - New `run_job.cfg_record` now writes the pool the fitted model actually used (`train.Fitted.cfg["pool"]`) rather than only the one asked for.
- **Guard (step 4):** `merge.py` has a new `pool` check. A deep job of `scr_`, `conf_`, `t4_`, `s2scr_` or `s2conf_` is a problem if its `cfg.pool` is not `attention`, or if it has no `cfg.pool`.
  - Problems are listed by job ID, with no scores.
  - Only the run used is checked, so an original superseded by its `_rerun<k>` is not a problem.
  - Study 2 folders are still never merged, but their latest run gets the check.
  - Level 0 and stage 1 are not checked; they have no pooling.
- **Attention mode check (step 5):**
  - **Fake package:** one short fit with the default settings for all 7 deep models.
  - **Real core package:** run A fold 0, training patients only, one epoch per model.
  - No validation or test patient was read, nothing was predicted, and no score was computed. The script calls `train.py`'s own epoch function rather than `fit`, because `fit` computes a validation AUC every epoch.
- **`package.py --apply-patch --core` (step 6):**
  - With `--core`, the patch's `seizure/` files are neither copied nor deleted, so a core-only package stays core-only.
  - The result is checked with the core verify.
  - This fixes the exit 1 seen at PC4/06.
- **Step 7:** whole suite, commit `62a949d`, pushed.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Code commit | NeuroState_V2 `62a949d` | 8 files | - |
| New tests | `tests/test_attention_default.py` (11); `test_merge.py` (+5); `test_package.py` (+2) | 18 tests | - |
| Timing script (not in git) | `NS_WORKSPACE\tools\tmp\pc4_08\epoch_timing.py` | 1 | - |
| Timing results (aggregate only) | `NS_WORKSPACE\tools\tmp\pc4_08\epoch_timing.jsonl` | 7 lines | - |

## Numbers that matter
**Step 5, real core package:** run A, repeat 0, fold 0, fit set only: 135 patients, 68 epilepsy.
- One whole-network training epoch per model, attention (bag) mode with the default settings: 8 patients x up to 32 windows per step.
- 32-bit, on the RTX 2060.
- Foundation models used random weights, which need the same compute as the published ones.
- Each model ran in its own process.
- From `epoch_timing.jsonl`:

| Model | Seconds per epoch | Peak GPU allocated | Peak GPU reserved |
|---|---|---|---|
| `eegnet` | 0.8 (5.7 on the first, cold-cache run) | 0.31 GB | 0.55 GB |
| `deep4` | 1.2 | 0.19 GB | 0.20 GB |
| `shallow` | 0.9 | 0.20 GB | 0.28 GB |
| `hybrid` | 7.3 | 0.32 GB | 0.59 GB |
| `seqcnn` | 1.0 | 0.10 GB | 0.11 GB |
| `labram` | 7.0 (6.7 on a repeat) | 4.83 GB | 5.27 GB |
| `labram_ms` | **does not fit in 6 GB**: out of GPU memory | 4.84 GB when it failed | - |

- **File cache:** apart from EEGNet's first run, the fold's windows were already in the OS file cache, so these times are mostly GPU time, not reading from PC4's hard disk.
- **`labram_ms`:** it ran out of memory 3 times:
  - in the sequential run;
  - again with only 42 MiB of the GPU in use by anything else;
  - again with `PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:64`.

  It uses the same LaBraM encoder as `labram`; the only extra on the GPU is the `x_ms` batch, about 10 MB. `labram` is already at 5.27 of 6 GB reserved, so `labram_ms` just goes over the edge. It runs on PC1 in Study 2.
- Every model that ran had a finite training loss. The loss value itself was not printed.

**Tests:**
- New tests: 11 + 5 + 2 = 18, all passing.
- Whole suite: **380 passed, 4 failed, 8 skipped** in 9.3 min. PC4/07 had 362 passed.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`), NeuroState_V2 commit | passed (8 code / test files staged; pattern: no hits) |
| Privacy check (`shared/RULES.md`), this ops commit | passed (only `PC4/` text files staged; pattern: no hits) |
| Whole suite (`pytest experiments/epilepsy/tests --basetemp NS_WORKSPACE\tools\tmp\pc4_08_pytest`; `NS_RESULTS` / `NS_CKPT` / `NS_DATA` / `NS_STUDY_TEMPLATE` / `NS_FM_WEIGHTS` unset) | 380 passed, 4 failed, 8 skipped. The 4 failures are the known cbramod cuDNN "unable to find an engine" error (4 lines in the log); cbramod is not run. |
| `train.DEFAULTS`, `make_cfg()`, `build_cfg` (also for a train module without `DEFAULTS`): pool `attention`; explicit `mean` still accepted | passed |
| Fake job through `run_one` with the real `train.py`: `results.json` `cfg.pool` = `attention` by default, `mean` with `pool=mean` | passed |
| `cfg_record` writes the pool the fitted model used | passed |
| All 7 deep models, default settings, on the fake package: attention mode, an attention pool of the model's embedding size, finite losses, probabilities in [0, 1] | passed (7 / 7) |
| Merge: a `mean` job and a job without `cfg.pool` are 2 `pool` problems, by job ID, in `merge_report.md` and `.json` | passed |
| Merge: a `mean` original with an attention `_rerun1` is superseded, not a problem; a `mean` `_rerun1` is a problem | passed |
| Merge: Level 0 without `cfg.pool` is not a problem | passed |
| Merge: Study 2 folders not merged; a `mean` `s2scr_` job is a problem; a superseded `mean` `s2scr_` original is not | passed |
| Clean merge of the fake jobs (all attention): 0 problems | passed |
| `apply_patch(core=True)` on a core-only copy: 0 problems; no `seizure/` folder created; files replaced and deleted as the patch says; backup holds the core files only | passed |
| Same patch without `core`: fails with `missing: seizure/...` only (as at PC4/06) | passed |
| Core apply with a corrupted core file in the patch: `checksum differs` | passed |
| CLI `--apply-patch ... --to ... --core`: "patch applied, verify OK (core)"; `--core` without `--verify` or `--apply-patch` refused | passed |

## Code pushed to NeuroState_V2
- `62a949d` epilepsy: gated attention is the default pool, as preregistered (PC4/08); `results.json` records the pool used; merge pool check; `--apply-patch --core`; 18 tests. **Job commit of the attention rerun.**

**Changed functions, for review:**
- **PC2:** `train.py`
  - `DEFAULTS["pool"]` is now `"attention"`.
  - Module docstring (pool section) updated. No function changed.
- **PC3:** `run_job.py`
  - New `cfg_record(cfg, maps_rec, fitted)`.
  - `run_one`: `results.json` `cfg` now comes from `cfg_record`.
  - `FALLBACK_CFG`: comment only.
- **PC1:** `package.py`
  - `apply_patch(..., core=False)`: new `core` argument; skips `seizure/` and verifies with `verify(core=core)`.
  - `main`: `--core` is allowed with `--apply-patch`, with its own message.
  - Module docstring and `--core` help updated.
- **PC4 (own):** `merge.py`
  - New `POOL_REQUIRED`, `POOL_ROUNDS`, `_latest`, `_pool`, `_check_pool`.
  - `merge`: the latest runs of Study 2 folders get `_check_pool`, and so do Study 1 jobs. The latest-run choice now comes from `_latest`, with the same rule as before.
  - Module docstring updated.
- **Tests:**
  - `_runner_stub.DEFAULTS["pool"]` is now `"attention"`, to mirror `train.DEFAULTS`.
  - New `test_attention_default.py`.
  - New tests in `test_merge.py` and `test_package.py`.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- None.

## Problems and deviations
- **`t4_` added to the guard.** The prompt names `scr_`, `conf_`, `s2scr_` and `s2conf_`. T4 jobs are also deep Study 1 jobs that pool patients, so they are checked too.
- **Step 5 timing doesn't call `fit`.** `fit` computes a validation AUC after every epoch. The timing therefore calls `train.py`'s own epoch function on the fit set only, with the same optimiser and settings.
- **`labram_ms` does not fit on PC4's 6 GB GPU.** Skipped, as the prompt allows; see above.
- **Foundation models were timed with random weights.** PC4 has no published weight files, and the compute is the same.

## Questions for the director
1. **Rolling merges.** From `62a949d`, every mean-pool screening job that has no `_rerun1` yet is listed as a `pool` problem in rolling merges. That is intended: the list shrinks as the attention reruns land.
2. **Review.** Changed functions are listed above for PC2 (`train.py`), PC3 (`run_job.py`) and PC1 (`package.py`) to review.

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for:
  - the attention rerun (PC2/07, PC1/19, PC3/06, at `62a949d`);
  - the release of the screening merge (rule 14a);
  - further prompts.
