# PC3 / 03: route stage 1 jobs through the runner

Phase: 1
Depends on: `PC3/checkpoints/02_download_and_timing.md`; `PC1/checkpoints/09_stage1_code.md` (DONE); the shared branch of NeuroState_V2 contains PC1's `experiments/epilepsy/stage1.py` (check with `git log origin/claude/zealous-hawking-8ht0u0` after `git fetch`)
Writes code to: NeuroState_V2 `experiments/epilepsy/run_job.py` (and the commit helper it uses) and its tests only

## Goal

Let `run_job.py` run `s1_<model>_s<k>` jobs by calling PC1's `stage1.py` (decided 3 Dec, `shared/DECISIONS.md`), so every PC runs stage 1 the same way as any other job.

## Steps

1. Pull NeuroState_V2. Read `stage1.run_s1_job` (PC1). Don't change `stage1.py`; if it needs a change, describe it under *Questions for the director*.
2. In `run_one`, before `check_runnable(job)`:
   ```python
   if job.round == "s1":
       from experiments.epilepsy import stage1
       return stage1.run_s1_job(job_id, data, results, device, machine, cfg_overrides, quiet=quiet)
   ```
   Remove the `s1` refusal from `check_runnable`. Keep pool claims, skip / resume and the results folder working for `s1_` IDs as for any other job (check what `run_s1_job` already does so nothing is done twice).
3. Tests: an `s1_eegnet_s0` job on the fake package runs through `run_job.py` to `done`, a second call gives `skipped`, a claim by another machine gives `busy`; the other runner tests still pass. Run the whole suite and report the counts (name failures that are not yours).
3b. **Commit without git on the PATH** (4 Dec): `run_job.code_commit()` and the pool claims fall back to reading `.git` (HEAD and refs, as `level0/common.code_commit` does) when `git` can't be run, so a job never records "unknown". Test it with `git` hidden from the PATH.
3c. **Koenig template** (4 Dec): run `python -m experiments.epilepsy.level0.koenig_template --fetch` once (a download: ask the PC3 user) and report the SHA-256 it prints.
3d. **Model fingerprint** (4 Dec): for eegnet, deep4, shallow, hybrid, seqcnn, labram (random weights are fine): parameter count and SHA-256 of the sorted list of state-dict names and shapes from `build_model`. Also, for deep4 only, GPU-only speed and peak GPU memory at batch 64 (PC2 measured 16,004 w/s at 0.12 GB; your 02 had 2,263 w/s at 2.66 GB); say what differs if you find it.
4. Commit, push, record the hash.
5. **Only if the PC3 user has fitted the SSD by now:** move the package to it (copy, `package.py --verify`, make it read-only, point `NS_DATA` at it) and repeat the run C timing rows of `PC3/units/timing.md` (5 models, memory map, warm and cold, 1 and 2 side by side). Otherwise skip and say so.

## Done when

- `python run_job.py --job s1_eegnet_s0` works on the fake package; tests pass; pushed.

## Checkpoint must include

- Commit hash, test counts, the template SHA-256, the fingerprint table, and (if step 5 ran) the new run C timing table.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
