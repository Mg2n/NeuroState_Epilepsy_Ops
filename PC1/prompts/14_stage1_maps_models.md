# PC1 / 14: stage 1 with the study template (hybrid and seqcnn, seed 0)

Phase: 2
Depends on: `PC1/checkpoints/13_stage1_seed0.md` (DONE); `PC4/checkpoints/04_template_switch.md` (DONE: the template constant and the job path use it)
Writes code to: NeuroState_V2 `experiments/epilepsy/stage1.py` and its tests

## Goal

Stage 1 uses the study template instead of its own map fit (preregistration amendment 1), then trains stage 1 seed 0 of `hybrid` and `seqcnn`.

## Steps

1. Pull NeuroState_V2.
2. **`stage1.py`:** `stage1_maps` returns the study template (`load_template(sha256=TEMPLATE_SHA256)`), backfitting every sample of the derived `x_ms`; the old cached `maps_s1_tusz_train.npy` is no longer read (delete PC1's own cache file with the user's OK). Every s1 checkpoint and result records the template SHA-256. Test it on the fake package.
3. Commit, push, record the hash.
4. Run `s1_hybrid_s0` and `s1_seqcnn_s0` through `run_job.py`; score each once on TUSZ eval (seed 0 only). Report the same table as prompt 13 (dev and eval, aggregate).
5. Upload both checkpoints (`stage1/`, as in prompt 13; password given in the chat or typed at the 7-Zip prompt, rule 5a).

## Checkpoint must include

- Commit hash, test counts, the stage 1 table for hybrid and seqcnn, checkpoint and archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
