# Checkpoint: PC3 / 05_foundation_weights_record.md

Status: DONE
Date and time: 2026-12-06 (local)
Machine: PC3 (RTX 3060 Ti 8 GB)
Who ran it: Mohammed, via Claude Code
NeuroState_V2 commit used: f4821a5 (branch claude/zealous-hawking-8ht0u0; built on 643fb6b)
Ops repo commit at start: bedd856

## What was done
- `run_job.py` writes a `foundation` block into every `results.json` (DECISIONS 5 Dec, item 6): for a model with `pretrained_info` (PC5's wrapper: LaBraM / CBraMod) the weight file name, its SHA-256, `in_uv`, `pretrained` and the wrapper's full `pretrained_info`; for the `pre` arm also the stage 1 checkpoint's file name, its own SHA-256 and the `start_weights` that `stage1.py` stored in it (PC1/12a). Every other model: `"foundation": null`.
- New function `run_job.foundation_record(job, fitted, cfg)`; nothing else in the runner changed.
- Tests on the fake package through the real `train.py` (1 epoch): `scratch` records the published weights, `rand` records `pretrained: false`, `pre` records the stage 1 file; a non-foundation job records `foundation: null`.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Code | NeuroState_V2 `experiments/epilepsy/run_job.py`, `tests/test_runner.py` | 2 files | commit `f4821a5` |

## Numbers that matter
Example `foundation` blocks from fake-package jobs (`results.json` of the tests, pytest temp on E:):

`scr_labram_A_r0_f1_s0_scratch` (published weights):
```json
{"model": "labram", "arm": "scratch", "pretrained": true,
 "weights_file": "labram-base.pth",
 "weights_sha256": "7c50583826afac76c4ab18f43d958df40496c8229accc09ed6a227c9bb57c37c",
 "in_uv": 1.0,
 "pretrained_info": {"file": "labram-base.pth",
                     "sha256": "7c50583826afac76c4ab18f43d958df40496c8229accc09ed6a227c9bb57c37c",
                     "n_loaded": 219, "missing": ["fc_norm.bias", "fc_norm.weight"],
                     "unused": ["lm_head.bias", "lm_head.weight", "mask_token", "norm.bias", "norm.weight"]},
 "stage1_checkpoint": null}
```
`scr_labram_A_r0_f3_s0_pre` (test stage 1 checkpoint, random start):
```json
{"model": "labram", "arm": "pre", "pretrained": false, "weights_file": null, "weights_sha256": null,
 "in_uv": 1.0, "pretrained_info": null,
 "stage1_checkpoint": {"file": "s1_labram_s0.pt", "sha256": "a3844aeff71b42f66d286bda7fe15e7a55620bd76eb63fbc9e1da749b22b9e5f",
   "start_weights": {"kind": "random init (authors' initialisation)", "pretrained": false,
                     "pretrained_info": null, "in_uv": 1.0, "net_seed": 0}}}
```
`scr_labram_A_r0_f0_s0_rand`: `pretrained: false`, no weight file, `stage1_checkpoint: null`.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit and the NeuroState_V2 commit | passed (only `PC3/` text files and code / tests; pattern prints nothing) |
| New tests (scratch / rand / pre / null) | 4 passed (scratch ran: LaBraM weights are on PC3) |
| Whole suite, `pytest experiments/epilepsy/tests --basetemp E:\NeuroState_Workspace\tmp\...` | **346 passed, 5 skipped, 0 failed** (7 min 5 s). Skipped: foundation weights not on this PC (2, `test_foundation.py`), CBraMod weights (2, `test_train_foundation.py`; CBraMod not run), study template not unpacked (1, `test_level0.py:245`) |
| PC3's real `NS_CKPT` after the suite | unchanged: the 12 stage 1 checkpoints of PC3/04, each still equal to the SHA-256 in its results.json |

## Code pushed to NeuroState_V2
- `f4821a5` results.json records the foundation weights used; `foundation: null` otherwise; tests.

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- The `pre` test builds its stage 1 LaBraM checkpoint directly in `stage1.save_checkpoint`'s format (`model` state dict plus `info.start_weights` from `stage1.start_weights`) instead of running a stage 1 job, to keep the test short.
- One suite skip, `test_level0.py:245` ("study template not unpacked on this PC"), is new since PC3/03; it doesn't touch this change. If PC3 is meant to have that template, a prompt should say how to get it.

## Questions for the director
none

## Next
No PC3 prompt after 05. Still open from PC3/04: the 12 stage 1 archives are remade once the team password has been changed (rule 5a).
