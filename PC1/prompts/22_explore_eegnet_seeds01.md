# PC1 / 22: exploratory EEGNet run B, seeds 0-1

Phase: 3 (exploratory, Study 1 paper)
Depends on: `PC1/checkpoints/21_confirmation_seeds01.md` (DONE); `shared/DECISIONS.md` has the 8 Dec entry "Exploratory EEGNet pair approved"
Writes code to: nothing

## Goal

Run the missing `eegnet` run B jobs for this PC's units, so that `hybrid` vs `eegnet` (with vs without microstates) can be compared on matched units. Seeds 0-1 x repeats 0-2 x folds 0-4 = 30 units, 2 jobs each (`scratch`, `pre`) = **60 jobs**. PC1 ran the `hybrid` jobs of these units (PC1/21), so both sides of each pair are on this PC (rule 11).

**No validation or test number is read, printed or written**, whatever anyone relays (rule 14a, DECISIONS 8 Dec point 6).

## Steps

1. Check out NeuroState_V2 **`62a949d`** (the same commit as PC1/21); record it; `train.DEFAULTS['pool']` must print `attention`.
2. **Separate results folder.** In this prompt's shell only, set `NS_RESULTS` to a new, empty folder `<NS_WORKSPACE>\epilepsy\results_explore_eegnet`. Check it is empty before the first job and that your Study 1 `conf_` folders are untouched (count them before and after). Never copy these jobs into the Study 1 results folder.
3. **Stage 1:** `s1_eegnet_s0.pt` is on PC1 (PC1/13). Download `stage1/s1_eegnet_s1_*` (PC3) and unpack into `NS_CKPT`. Check every archive part and `.pt` against the SHA-256 in PC1/13 (seed 0) and PC3/04 (seed 1). Team password (rule 5a).
4. Inputs on this PC, check only: package with the TUEG Y patch (`--verify` = PC1/15's MANIFEST SHA-256) and the study template.
5. **Claim** the units in `PC1/units/claims.md` as `xeeg_r<r>_f<f>_s<k>` (k = 0, 1).
6. **Jobs:** `conf_eegnet_B_r<r>_f<f>_s<k>_<arm>`, arm `scratch` and `pre`, with `run_job --jobs <list> --machine PC1`. Up to 2 jobs side by side. Check the first finished job's `results.json`: `cfg.pool` = `attention`, commit `62a949d`, the `pre` job's `cfg.init_ckpt` = `s1_eegnet_s<k>.pt`, no `init_ckpt` on `scratch`.
7. **Report only:** per job finished / failed, best epoch, epochs run, minutes; wall time; a completeness-only merge of the 60 jobs (newest `merge.py` on `results_explore_eegnet`, no `--scores`): expect 60 / 60, 0 problems.
8. **Send:** the 60 job folders without `progress.pt*` as `pred_PC1_xeeg_<date>.7z` into `NeuroState_Transfer/predictions/explore_eegnet/` (create the subfolder if missing) with the **team** password; `7z t` first; part SHA-256s in the checkpoint. Not into `predictions/` itself.

## Checkpoint must include

- Commit and pool check; stage 1 checks; the folder check of step 2 (Study 1 `conf_` count before and after); job table (no scores); wall time; merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
