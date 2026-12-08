# PC2 / 09: exploratory EEGNet vs hybrid, run B, seeds 2-4

Phase: 3 (exploratory, Study 1 paper)
Depends on: `PC2/checkpoints/08_study2_screening.md` (DONE); `shared/DECISIONS.md` has the 8 Dec entry "Exploratory EEGNet pair approved"
Writes code to: nothing

## Goal

Run both sides of the `hybrid` vs `eegnet` pair (with vs without microstates) for seeds 2-4 x repeats 0-2 x folds 0-4 = 45 units. Each unit has 4 jobs: `eegnet` and `hybrid`, run B, arms `scratch` and `pre` = **180 jobs**.

Why `hybrid` too: the Study 1 `hybrid` jobs of these seeds ran on PC3. Rule 11 says both sides of a comparison run on the same machine, so PC2 reruns them here. PC3's jobs stay the Study 1 result; yours are used only for this exploratory pair and a machine check.

**No validation or test number is read, printed or written**, whatever anyone relays (rule 14a, DECISIONS 8 Dec point 6).

## Steps

1. Check out NeuroState_V2 **`62a949d`**; record it; `train.DEFAULTS['pool']` must print `attention`.
2. **Separate results folder.** In this prompt's shell only, set `NS_RESULTS` to a new, empty folder `<NS_WORKSPACE>\epilepsy\results_explore_eegnet`. Check it is empty before the first job, and that your Study 1 and Study 2 job folders are untouched (count them before and after). Never copy these jobs into another results folder.
3. **Stage 1:** download `stage1/s1_eegnet_s{2,3,4}_*` (PC3) and `stage1/s1_hybrid_s{2,3,4}_*` (PC1) and unpack into `NS_CKPT`. Check every archive part and `.pt` against the SHA-256 in PC3/04 (eegnet) and PC1/20 (hybrid). Team password (rule 5a).
4. Inputs already on PC2, check only: package with the TUEG Y patch (`--verify` = PC1/15's MANIFEST SHA-256) and the study template (`load_template(sha256=TEMPLATE_SHA256)`).
5. **Claim** the units in `PC2/units/claims.md` as `xeeg_r<r>_f<f>_s<k>` (k = 2, 3, 4).
6. **Jobs:** `conf_<model>_B_r<r>_f<f>_s<k>_<arm>` for model `eegnet` then `hybrid`, arm `scratch` and `pre`, with `run_job --jobs <list> --machine PC2`. Up to 3 small-model jobs side by side (both are small models). Check the first finished job of each model: `cfg.pool` = `attention`, commit `62a949d`, `pre` has `cfg.init_ckpt` = `s1_<model>_s<k>.pt`, `scratch` has none.
7. **Report only:** per job finished / failed, best epoch, epochs run, minutes; wall time per model; a completeness-only merge of the 180 jobs (newest `merge.py` on `results_explore_eegnet`, no `--scores`): expect 180 / 180, 0 problems.
8. **Send:** the 180 job folders without `progress.pt*` as `pred_PC2_xeeg_<date>.7z` into `NeuroState_Transfer/predictions/explore_eegnet/` (create the subfolder if missing) with the **team** password; `7z t` first; part SHA-256s in the checkpoint. Not into `predictions/` itself.
9. If the prompt would pass 48 hours, finish whole units, send them, write PARTIAL, and stop.

## Checkpoint must include

- Commit and pool check; stage 1 checks; the folder check of step 2; job table per model (no scores); wall times; merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
