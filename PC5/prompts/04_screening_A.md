# PC5: screening run A, folds 2-3

Phase: 2
Depends on: `PC1/checkpoints/14_stage1_maps_models.md` (DONE); `PC5/checkpoints/03_stage1_labram.md`; `shared/DECISIONS.md` has the 5 Dec entry with "Screening run A"
Writes code to: nothing

## Goal

Run the screening units of run A for folds 2-3 (repeat 0, seed 0): 13 jobs per fold, all on this PC at one commit (rule 11). No validation or test numbers are read or reported.

## Steps

1. **Code:** check out the NeuroState_V2 commit recorded in `PC1/checkpoints/14_stage1_maps_models.md` (detached is fine). Record it. Every job of this prompt runs at it.
2. **Stage 1 seed 0 checkpoints:** download from `NeuroState_Transfer/stage1/` the six seed 0 archives (eegnet, deep4, shallow, labram from PC1/13; hybrid, seqcnn from PC1/14), check every part against those checkpoints, unpack into `NS_CKPT` (password as in rule 5a), check each `.pt` SHA-256.
3. **Study template:** if `study_template.json` is not in `NS_WORKSPACE\epilepsy\templates` yet, download and unpack `templates/study_template_2026-12-05.7z` the same way; `load_template(sha256=TEMPLATE_SHA256)` must load it.
4. **Claim** each fold unit in `PC5/units/claims.md` (`scr_A_r0_f<f>`).
5. **Jobs per fold f** (`python -m experiments.epilepsy.run_job --job <id>`): `scr_<model>_A_r0_f<f>_s0_<arm>` for eegnet, deep4, shallow, hybrid, seqcnn with arms `scratch` and `pre`, and labram with `scratch`, `pre`, `rand`. Up to 3 small-model jobs side by side (decided 5 Dec). LaBraM runs alone.
6. **Report only:** per job finished / failed, best epoch, epochs run, minutes, GPU; a completeness-only merge (`merge.py` without `--scores`): finished count and problems (lock, machine, commit, labels). **Never print or write AUC, accuracy or any score** (validation or test).
7. **Send:** pack this PC's screening run A result folders (`results.json`, predictions) as `pred_PC5_scr_A_<date>.7z` into `NeuroState_Transfer/pred/` (rule 5a), part SHA-256s in the checkpoint.

## Checkpoint must include

- Commit; s1 and template SHA-256 checks; the job table (no scores); merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
