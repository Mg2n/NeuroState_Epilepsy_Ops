# PC1 / 12: stage 1 maps on background windows, and NS_DATA

Phase: 1
Depends on: `PC1/checkpoints/11_koenig_template.md`
Writes code to: NeuroState_V2 `experiments/epilepsy/stage1.py` (and its tests) only

## Goal

Stage 1 microstate maps are fitted on **background (non-seizure) windows only** (decided 4 Dec, `shared/DECISIONS.md`), so they describe the same kind of EEG as the T1 fold maps. And PC1's `NS_DATA` points at the full package.

## Steps

1. **`NS_DATA`:** with the PC1 user's OK, set the user variable `NS_DATA` to `C:\NeuroState_Fast\epilepsy\data`; open a new shell and check that `seizure/`, `windows19/` and `MANIFEST.sha256` are found there.
2. **`stage1.stage1_maps`:** draw windows only where `y == 0` (background), same equal-per-patient rule and 200,000-peak total cap through PC4's `fit_fold_maps`. If a cached map file from PC1/11 exists, don't reuse it (bump the cache key or delete that cache file, which PC1 made itself). Keep the 4x4 Koenig |r| matrix with the saved maps (in the checkpoint file's `info`). Test: no seizure window is ever passed to the map fit (fake package).
3. Refit on the TUSZ training patients. Report GEV, the 4x4 |r| matrix against the template, and, for comparison, PC1/11's all-window numbers. Aggregate only.
4. **Stray checkpoints:** list `NS_CKPT` and confirm no `s1_*.pt` is there that wasn't made by a real job (none have run yet, so it should be empty apart from map caches). If one is, say so and, with the user's OK, delete it.
5. Run `pytest experiments/epilepsy/tests --basetemp <a folder inside the workspace>`; report counts.
6. Commit, push, record the hash.

## Checkpoint must include

- The new and old map numbers side by side; `NS_DATA` set yes / no; `NS_CKPT` contents (names only); commit hash; test counts.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
