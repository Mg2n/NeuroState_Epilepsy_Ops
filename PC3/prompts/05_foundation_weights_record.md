# PC3 / 05: record foundation-model weights in results.json

Phase: 2
Depends on: `PC3/checkpoints/04_stage1_small_seeds.md` (any status: this is code only, it can run after 04 finishes or is stopped)
Writes code to: NeuroState_V2 `experiments/epilepsy/run_job.py` and its tests

## Goal

Every job that uses a foundation model writes which weights it used (decided 5 Dec, `shared/DECISIONS.md`, item 6).

## Steps

1. Pull NeuroState_V2.
2. In `run_job.py`, for any job whose model has `pretrained_info` (PC5's wrapper), write it into `results.json` under `foundation`: weight file name, SHA-256, `in_uv`, `pretrained`, and for the `pre` arm the stage 1 checkpoint's own SHA-256 and the start weights it records (PC1/12a adds them). Other models: `foundation: null`.
3. Tests on the fake package: `scratch` records the published weights' SHA-256, `rand` records `pretrained: false`, `pre` records the stage 1 file. Whole suite with `--basetemp` on E:.
4. Commit, push, record the hash.

## Checkpoint must include

- Commit hash, test counts, one example `foundation` block from a fake-package job.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
