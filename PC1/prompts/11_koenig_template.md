# PC1 / 11: Koenig template and model fingerprint

Phase: 1
Depends on: `PC1/checkpoints/10_stage1_checks.md`
Writes code to: nothing (report only)

## Goal

PC1 fits stage 1 maps, so it needs the local Koenig template (decided 4 Dec: fetched, not in git), and every PC reports a model fingerprint.

## Steps

1. Pull NeuroState_V2.
2. `python -m experiments.epilepsy.level0.koenig_template --fetch` once (a download: ask the PC1 user). Report the SHA-256 it prints.
3. **Model fingerprint:** for eegnet, deep4, shallow, hybrid, seqcnn, labram: parameter count and SHA-256 of the sorted list of state-dict names and shapes from `build_model`. For deep4, also GPU-only speed and peak GPU memory at batch 64.
4. `stage1.stage1_maps` on the TUSZ stage 1 training patients with the new map function: report GEV and the 4 Koenig match |r| (aggregate only). Cache the maps as `stage1.py` does.
5. Rule 19: confirm *Prefer No Sysmem Fallback* is set on PC1 (ask the user).

## Checkpoint must include

- Template SHA-256, fingerprint table, stage 1 maps GEV and match |r|, rule 19 yes / no.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
