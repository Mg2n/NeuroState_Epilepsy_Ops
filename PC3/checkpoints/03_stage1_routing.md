# Checkpoint: PC3 / 03_stage1_routing.md

Status: DONE
Date and time: 2026-12-04 19:55 (local)
Machine: PC3 (RTX 3060 Ti 8 GB)
Who ran it: Mohammed, via Claude Code
NeuroState_V2 commit used: ffc58da (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: 1b5949f

## What was done
- `run_job.run_one` routes `s1_<model>_s<k>` jobs to PC1's `stage1.run_s1_job` before anything else (that function already does the skip of finished jobs, the `.running` lock, resume and the results folder, so the runner doesn't do them twice). The `s1` refusal in `check_runnable` is gone; `t4_` and `l0_` are still refused. Pool claims and `--parallel` take `s1_` IDs like any other job (they call `run_one`); `s1_labram_*` runs alone like other LaBraM jobs.
- `run_job.code_commit()` tries `$NS_GIT`, then `git` on the PATH, then reads `.git` directly (HEAD, loose ref, `packed-refs`, worktrees), so a job records the commit even without git. It also records where the hash came from (`source`). `dirty` stays `null` without git (it needs git).
- Pool claims write to the ops repo (commit, pull, push), which reading `.git` can't replace: they now use the same `$NS_GIT` / `git` lookup and, with neither, stop with "pool claims need git: put git on the PATH or set NS_GIT ...".
- Fetched the Koenig 2002 template (with the PC3 user's OK).
- Model fingerprints for the six deep models; deep4 GPU-only speed checked under several settings.
- Step 5 skipped: no SSD fitted.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Koenig template source (`Koenig2002.set`) | `E:\NeuroState_Workspace\epilepsy\templates\` | 42,424 bytes | `56244c3009e2` (pinned value) |
| Koenig template, 19 channels | `E:\NeuroState_Workspace\epilepsy\templates\koenig2002_19ch.json` | 2,938 bytes, maps (4, 19), A-D | `53854626da55` |
| Fingerprints and deep4 speeds | `E:\NeuroState_Workspace\epilepsy\timing\fingerprints_pc3.json` | 1 | local, not in git |

## Numbers that matter
**Koenig template** (from the fetcher's output): source SHA-256 `56244c3009e212d01c64288b539c35769d2be560e29fdcddab05d78f303e0f8c` (= the pinned value in `level0/koenig_template.py`); converted file `53854626da5570786a45cbb6a613bea07061fb9694d543c095f8d30871722bd9`.

**Model fingerprints** (`fingerprints_pc3.json`): `build_model(name, 19, 512, 2)`, random weights (LaBraM `pretrained=False`). Hash = SHA-256 of the state-dict entries sorted by name, one line each `name<TAB>shape` (shape as comma-separated integers), joined with `\n`, UTF-8; values are not hashed.

| Model | Parameters | State-dict entries | SHA-256 |
|---|---|---|---|
| eegnet | 1,922 | 21 | `cfac2224ed564ca0b12b21272a3301391bffeb805f4fb1469afaa6b0bc8ae4bc` |
| deep4 | 275,802 | 28 | `231511f47fd62917b67a5bf4f68ab587dae26a1c2e576e49628e661d05dd0204` |
| shallow | 33,762 | 10 | `49affd3d346534947eeed7c73b3381c7b7ee5e37a8c349c4f51e70ff46618c1f` |
| hybrid | 8,370 | 36 | `a399e75a76104938ffc76d50189bfe373cb1e8b8eb312565734f919a5a7d4768` |
| seqcnn | 6,450 | 17 | `99eab7b6a4398a3b37123ad609a183c67a17c140b3bebb32d1cfb6fcba63a413` |
| labram | 5,820,338 | 223 | `f4b0855b372be372e2333d2d3feb22c931577acdc5bff7b319c2fbb1b974472a` |

**deep4, GPU only, batch 64, RTX 3060 Ti** (torch 2.14.1+cu130, cuDNN 9.24, compute capability 8.6):
| Setting | Windows/s | Peak GPU memory (allocated) |
|---|---|---|
| Training, `train.set_determinism` (as in `fit`: cudnn deterministic, no benchmark, deterministic algorithms) | 2,078 | 2.63 GB |
| Training, cudnn deterministic only | 2,029 | 2.58 GB |
| Training, cudnn **not** deterministic, benchmark on | 15,270 | 0.055 GB |
| Prediction only (either setting) | 56,338-58,698 | 0.03 GB |

What differs: **the deterministic cuDNN algorithm for deep4's training step on this GPU.** The network is the same (fingerprint above for comparison); without determinism PC3 reaches PC2's speed (15,270 vs 16,004 w/s, about 0.06-0.17 GB). PC2 reports its timing with cudnn deterministic and its real deep4 jobs ran at 6,630 w/s, far above PC3's 2,078 GPU-only, so on PC2's RTX 5070 the deterministic algorithm appears to be fast while on this Ampere card it is about 7x slower and uses 2.6 GB. Rule 14 (deterministic) stays as it is; for PC3, deep4 is GPU-bound at about 2,000 w/s, not reading-bound.

**Tests** (`pytest experiments/epilepsy/tests`, NeuroState_V2 `ffc58da`): **308 passed, 5 skipped, 0 failed** (7 min 13 s). Skipped: 4 need foundation weights not on this PC (`test_foundation.py` x2, `test_train_foundation.py` x2: CBraMod weights; CBraMod is not run, 3 Dec), 1 needed the Koenig template (now fetched: `test_level0.py` then 23 passed, 0 skipped).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit and the NeuroState_V2 commit | passed (only `PC3/` text files and code / tests; pattern prints nothing) |
| `s1_eegnet_s0` through `run_one` on the fake package | `done`; results.json `status: done`, `round: s1`, commit recorded; checkpoint written to NS_CKPT; lock released |
| Second call | `skipped`; results.json byte-identical |
| `.running` held by another machine | `busy`; no results written, lock left alone |
| `python -m experiments.epilepsy.run_job --job s1_eegnet_s0 --data <fake package> ...` | exit 0, `status: done` |
| `code_commit()` with git hidden from the PATH | same commit and branch as with git; `source: .git (git not found)` |
| `.git` reader: loose ref, packed-refs, detached HEAD, missing repo | all as expected |
| Pool claims without git | clear error |
| Runner tests (`test_runner.py`), whole suite | all pass (see above) |
| Koenig template SHA-256 | matches the pinned value |
| PC3's real `NS_CKPT` after the suite | empty (see Problems) |

## Code pushed to NeuroState_V2
- `ffc58da` run_job routes `s1_` jobs to PC1's `stage1.run_s1_job`; `code_commit` reads `.git` without git; pool claims say they need git; tests.

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **A first test run wrote a fake-data `s1_eegnet_s0.pt` into PC3's real `NS_CKPT`** (`E:\NeuroState_Workspace\epilepsy\checkpoints`), because `NS_CKPT` is set for this Windows user and `run_s1_job` uses it. A real `pre`-arm job would have loaded that file as its stage 1 encoder. It was deleted minutes after it was written (the folder was otherwise empty), and the stage 1 runner tests now set `NS_CKPT` to their own temp folder. Other PCs that set `NS_CKPT` system-wide should check that their checkpoint folder holds no stray `s1_*.pt` from a test run.
- **Pool claims can't fall back to `.git`**: claiming commits and pushes to the ops repo. They use `$NS_GIT` or git on the PATH, and say so if neither runs.
- **C: is nearly full** (3.1 GB free, from 15.8 GB on 3 Dec). pytest's temp folder on C: holds 4.5 GB of fake test packages (`%TEMP%\pytest-of-<user>`). It's outside the workspace, so it was left for the PC3 user to clear (rule 1); future runs on PC3 use `--basetemp` on E:.
- Step 5 skipped: no SSD fitted (only the 224 GB system SSD, C:, which is nearly full).
- Local archive parts (38 GB in Drive's offline cache) are still there; with the 4 Dec decision they may be deleted with the user's OK (turning off *Available offline* removes them without touching Drive).
- NVIDIA *Sysmem Fallback Policy* (rule 19): still not confirmed on PC3.

## Questions for the director
1. **deep4 on PC3** runs at about 2,000 w/s GPU-only with deterministic cuDNN (7x slower than PC2's GPU, 2.6 GB). Even with an SSD, deep4 jobs on PC3 will be GPU-bound at that speed. Should PC3's unit share (after an SSD) allow for that, or should PC3 leave deep4-heavy work to faster GPUs? Determinism (rule 14) is kept.
2. **Fingerprint format**: please fix one format for every PC (the one above, or another) so the hashes can be compared.

## Next
No PC3 prompt released after 03. Waiting for: an SSD (then the run C timing rows again); the director's answers.
