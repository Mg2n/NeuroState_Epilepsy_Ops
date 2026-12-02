# Checkpoint: PC5 / 01_foundation_model_report.md

Status: PARTIAL
Date and time: 2026-12-03 00:25 (local; started 2026-12-02 23:00)
Machine: PC5 (NVIDIA GeForce RTX 4070 SUPER, 12 GB)
Who ran it: PC5 user, via Claude Code
NeuroState_V2 commit used: ce124ad (branch claude/zealous-hawking-8ht0u0, on top of origin's a14d6ab), **committed locally, not pushed**
Ops repo commit at start: 5b58ade

PARTIAL only because the code could not be pushed. NeuroState_V2 refused the push (403): the PC5 GitHub account `BoMaNa3` has write access to the ops repo but not to `Mohammed-T-AlQarni/NeuroState_V2` (`shared/DECISIONS.md`, 30 Nov, *Code access*). Both wrappers are built and tested, and `REPORT.md` is complete. The test through PC2's `fit` / `predict_patients` is still to do, because PC2's code is not on the branch (the prompt allows this). After access is given, a plain `git push` sends the commit.

## What was done
- Found both models' official code and weights. LaBraM: github.com/935963004/LaBraM (MIT, `labram-base.pth` in the repo). CBraMod: github.com/wjq-learning/CBraMod (MIT), weights on Hugging Face `weighting666/CBraMod` (Apache-2.0). Downloaded the two weight files with the user's OK to `NS_WORKSPACE\epilepsy\foundation_weights` (not in git).
- Read both papers (arXiv HTML; the LaBraM pretraining list checked word for word) for input requirements, pretraining data and the authors' fine-tuning recipes.
- Wrote `models/foundation.py`. `build_model("labram" | "cbramod")` returns `forward`, `embed`, `head`, `embed_dim`, `inputs` like PC2's models. Unit scaling, 128 -> 200 Hz polyphase resampling, 1-s patches and channel mapping happen inside the wrapper. Weights are checked by SHA-256 and loaded with `weights_only=True`. bf16 autocast is optional. The authors' MIT model code is adapted to plain PyTorch, so no extra packages are needed (`requirements_foundation.txt` says so and lists the weight files).
- Wrote `tests/test_foundation.py` (26 tests): shapes and the `head(embed(x))` split for 19 and 10 channels; channel mapping; resampling equal to scipy; unit scaling; weight loading and the SHA-256 refusal; one fine-tuning epoch on the fake package with a minimal loop; the 10-channel version; bf16 vs 32-bit embeddings; same seed gives the same predictions.
- Ran the bf16 check (step 4) and the measurements (step 5) on the fake package and synthetic tensors with a local script, then wrote `PC5/foundation_model/REPORT.md`.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `models/foundation.py` | NeuroState_V2 `experiments/epilepsy/` | 28,567 B (working copy) | 5a87ecb45dc3 (committed, LF) |
| `requirements_foundation.txt` | NeuroState_V2 `experiments/epilepsy/` | 1,491 B, 0 extra packages | 76cfd099a88f (committed, LF) |
| `tests/test_foundation.py` | NeuroState_V2 `experiments/epilepsy/tests/` | 11,122 B, 26 tests | 9fc17ada6fa9 (committed, LF) |
| `REPORT.md` | this repo, `PC5/foundation_model/` | 20,010 B | 4e890e9ad781 |
| `labram-base.pth` (weights, public) | `NS_WORKSPACE\epilepsy\foundation_weights\` (local, not in git) | 96,612,769 B | 7c50583826af |
| `cbramod_pretrained_weights.pth` (weights, public) | same | 19,775,842 B | 0792cb808c14 (matches Hugging Face) |
| `fm_bench.py` (measurement script, final version) | `NS_RESULTS\pc5_fm\` (local, not in git) | 1 file | 8e4dacc1c9c3 |
| `bf16_check.json` (step 4, first run) | same | 4 rows | 669462b1818e |
| `bf16_check_strong.json` (step 4, follow-up) | same | 2 rows | 1bccf1e09020 |
| `capacity.json` (step 5, run 2: 8 GB limits valid, uncapped 12 GB invalid) | same | 2 models | f7bfa047d724 |
| `capacity12.json` (step 5, run 3: 12 GB capped, all speeds) | same | 2 models | cb0d13ea536b |
| Fake package for the measurements (seed 0, code `15e4510`) | `NS_WORKSPACE\epilepsy\fake_data_15e4510` (local) | 144 files in manifest | - |

## Numbers that matter

Summary table from `REPORT.md`:

| | LaBraM-Base | CBraMod |
|---|---|---|
| Licence: code / weights | MIT / MIT | MIT / Apache-2.0 |
| Weights | GitHub, 96.6 MB, load and checked | Hugging Face, 19.8 MB, load and checked |
| Extra packages | none | none |
| Parameters (with our 2-class head) | 5,820,338 | 4,884,002 |
| Input | 200 Hz, 1-s patches, unit 100 uV; electrode-name embedding; at most 16 s | 200 Hz, 1-s patches, unit 100 uV; channel order through a convolution; no length limit |
| Pretraining data includes our test patients | all 200 TUEP subjects (T1) and TUSZ; not TUAB (T2) | all of TUEG: very likely T1, T2 and T3 |
| Largest fine-tuning batch, 12 GB, fp32 / bf16 (windows) | at least 512 / 768 | at least 704 / 1,024 |
| Largest fine-tuning batch, 8 GB (PC3), fp32 / bf16 | at least 352 / 480 | at least 448 / 640 |
| Training windows/s on PC5, fp32 at batch 64 / bf16 at batch 256 | 1,483 / 2,018 | 1,316 / 2,331 |
| bf16 check (AUC within 0.01 and at least 1.3x faster, batch 64) | **not passed** (1.02-1.10x; AUC difference up to 0.035) | **not passed** (0.76-0.77x; AUC difference up to 0.063) |
| Confirmation round, foundation-model level, PC1 + PC2 + PC5 | 45-80 h fp32; 33-59 h bf16 at batch 256 | 50-89 h fp32; 28-51 h bf16 at batch 256 |
| Pre-agreed criteria met (licence, weights, 12 GB, 8 GB) | 4 of 4 | 4 of 4 |

Sources: parameters and speeds from `capacity12.json`; 8 GB limits from `capacity.json`; bf16 check from `bf16_check.json` and `bf16_check_strong.json`; hours from the formula in `REPORT.md` section 5 (plan patient counts, 64 draws per patient per epoch, 5 + 40 epochs as the upper bound, 25 epochs as an assumption, PC1 + PC2 + PC5 = 2.84 x PC5 from the EEGNet benchmark). Full tables are in `REPORT.md` sections 4, 5 and 8.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC5/` text files staged; patient-code pattern search printed nothing; no per-patient table |
| Privacy check on the NeuroState_V2 commit | passed: 3 code / text files only; pattern search printed nothing; no data file types; no email addresses |
| Tests, `test_foundation.py` (on `ce124ad`) | 26 passed, 0 failed (15 s) |
| Tests, whole `experiments/epilepsy/tests` before the rebase (on `15e4510` + this commit) | 96 passed, 0 failed (67 s) |
| Tests, whole suite after the rebase onto `a14d6ab` (PC4's code arrived) | 112 passed, **4 failed**: PC4's `test_checks.py` (2) and `test_level0.py` (2), `ModuleNotFoundError: lightgbm` (not installed on PC5, not in any requirements file on the branch) |
| Weight files' SHA-256 | LaBraM `7c50583826af...` (recorded here); CBraMod `0792cb808c14...` = Hugging Face LFS record |
| Weights load with `weights_only=True` | yes: CBraMod as is (211 tensors, strict); LaBraM after allow-listing `argparse.Namespace` and numpy scalar / dtype types (224 `student.*` tensors; all encoder keys loaded except the new `fc_norm`) |
| Same seed twice gives identical predictions (CUDA, bf16, both models) | yes (test) |
| Nondeterministic-op warnings under `use_deterministic_algorithms(True, warn_only=True)` | none in all measurement runs |
| No real data used | yes: fake package and synthetic tensors only |

## Code pushed to NeuroState_V2
None pushed (403 for `BoMaNa3`). Committed locally on `claude/zealous-hawking-8ht0u0`, 1 ahead of origin:
- `ce124ad` epilepsy: LaBraM / CBraMod wrappers, requirements_foundation.txt, tests (PC5/01)

## Transferred (shared Drive, `shared/TRANSFER.md`)
none. The weight files are public and come from the authors' sources; each PC downloads them itself and the SHA-256 check confirms the same file (`python -m experiments.epilepsy.models.foundation --where`).

## Problems and deviations
- **Code push refused (403)**, as for PC2 and PC4 before. The commit stays local; no fork, no copy elsewhere.
- **Integration through PC2's `fit` / `predict_patients` not done**: PC2's `train.py` and `models/` are not on the branch. The tests use their own minimal loop. `foundation.py` sits in `models/` without a `models/__init__.py` (that file is PC2's), so PC2's `build_model` has to send `labram` / `cbramod` to `models.foundation.build_model`.
- **bf16 check not passed**, so `AMP_DEFAULT = False` (32-bit), as the prompt says. bf16 is available with `amp=True`.
- **The fake package has no class signal**, so its AUCs are near 0.5. I added two synthetic-signal variants inside the measurement script (the package is unchanged). The first (10 uV, 25% of windows, 4 epochs) learned nothing; the follow-up (40 uV, 50%, 8 epochs) was fixed after that result and before running it. All runs are reported.
- **Windows CUDA sysmem fallback.** The first 12 GB batch search had no allocator cap. It "fitted" 4,096-window batches by spilling 40-76 GB into system RAM, at a fraction of the speed. I stopped that run (run 1) after about 24 minutes, without results. Run 2 (search limits 4,096 windows / 128 bags, bisection to about 12%) gave valid 8 GB limits but invalid 12 GB limits, and speeds at batch 1,024 that were hit by the spill. Run 3 measured 12 GB under an 11,264 MiB cap and re-measured every speed there. The report uses run 3 for 12 GB and speeds, and run 2 for 8 GB.
- The measurement script changed between runs (warm-up handling, the follow-up option, the lean limits, the capped 12 GB mode). The SHA-256 above is of the final version. The first bf16 check and run 2 used `foundation.py` with `AMP_DEFAULT = True`, but the script always sets `amp` explicitly, so the default did not affect any measurement.
- Model code is adapted from the authors' repositories (MIT notices kept in `foundation.py`) instead of using braindecode's `Labram` / `CBraMod`. The official weights then load without renaming keys, and the foundation model doesn't depend on PC2's `--no-deps` braindecode install.
- The batch limits are lower bounds within about 12%. The 8 GB figures are estimates made on PC5 with a cap, not runs on PC3.
- PC1 / PC2 hours are scaled from PC5 by the EEGNet benchmark ratio; that ratio is not measured for transformers.
- The NeuroState_V2 working copy on PC5 is now at `ce124ad` (rebased onto origin's `a14d6ab`, which brought PC4's code).

## Questions for the director
1. **Team to choose LaBraM or CBraMod from PC5/foundation_model/REPORT.md.**
2. **bf16.** The 29 Nov condition (fake-data scores match 32-bit, at least 1.3x faster) is not met at batch 64 for either model. At batch 256, bf16 is 1.19x (LaBraM) and 1.72x (CBraMod). Keep 32-bit, or allow bf16 at a larger batch for the chosen model? The wrappers default to 32-bit until you decide.
3. **Input scaling and wiring with PC2's code.** PC2's `train.py` divides inputs by 50 (`SCALE`). For the foundation models, either `train.py` passes `in_uv=50` to `build_model`, or it skips the scaling for `labram` / `cbramod`. PC2's `build_model` should route the two names to `models.foundation.build_model`, and PC3's job runner should set `cfg["amp"]` from your answer to question 2. A short follow-up prompt can then run the integration test.
4. **What the two arms mean for the foundation model.** I assume both arms start from the published weights: `scratch` = fine-tune directly, `pre` = stage 1 seizure pretraining first, then fine-tune. Is that right? Is a randomly initialised control also wanted (24 Nov: "always compared with the same task from scratch")? `build_model(..., pretrained=False)` supports it.
5. **Fine-tuning recipe.** The authors use AdamW with layer-wise lr decay 0.65, lr 5e-4, weight decay 0.05 and batch 512 (LaBraM), or AdamW lr 1e-4, weight decay 5e-2, gradient clipping 1 and batch 64 (CBraMod). The plan uses the same Adam settings for every deep model. Keep the plan's settings (fair comparison), or use the chosen model's own recipe? This is for the preregistration.
6. **Sysmem fallback on every Windows PC.** When a job needs more GPU memory than the card has, the NVIDIA driver silently spills into system RAM and the job runs 5-10x slower instead of failing. Two options: each PC user sets *CUDA - Sysmem Fallback Policy: Prefer No Sysmem Fallback* in the NVIDIA Control Panel (a system setting; nothing was changed on PC5), or batch sizes stay well under the limits in `REPORT.md`. Which?
7. **Write access to NeuroState_V2** for `BoMaNa3` (PC5).
8. **`lightgbm`.** PC4's Level 0 code needs it, but it is not in any requirements file on the branch, so 4 of PC4's tests fail on PC5's reference environment.

## Next
Waiting for: write access to NeuroState_V2 (then `git push`), the team's choice of foundation model, and the director's answers to questions 2-5 and a follow-up prompt for the integration test once PC2's code is on the branch. PC5's phase 1 prompt (download and timing test) is not released yet. Before the data package arrives: add `NeuroState_Transfer` to My Drive and set `NS_TRANSFER` (checkpoint 00, question 1).
