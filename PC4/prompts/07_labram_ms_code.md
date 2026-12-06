# PC4 / 07: Study 2 model code, `labram_ms`

Phase: Study 2 (code only)
Depends on: `PC4/checkpoints/06_level0_BC.md`; `shared/DECISIONS.md` has the 6 Dec entry with "Study 2"
Writes code to: NeuroState_V2 `experiments/epilepsy/models/foundation.py` (add a class next to PC5's wrapper, don't change the wrapper), the `labram_ms` route in `models/__init__.py` (`build_model`), the microstate input wiring in `jobs.py` if needed, and tests. One-off ownership exception for PC4 (6 Dec, moved from PC1); list every changed function for PC5, PC2 and PC3 to review.

## Goal

Build `labram_ms` exactly as in the Study 2 draft preregistration (https://claude.ai/artifact/ExpCBgHAhAvDVdgwy3Rr5d, *Model: LaBraM-MS*). **No real job runs in this prompt**, and no Study 1 score is read.

## Steps

1. Pull NeuroState_V2 (newest branch head).
2. **Model:** LaBraM backbone (PC5's wrapper, published weights; `pre` arm loads the LaBraM stage 1 seed k backbone) gives the window embedding it passes to its output layer in Study 1. Microstate branch per window: backfit `x_ms` to the pinned study template (`TEMPLATE_SHA256`, every sample, argmax |r|, polarity ignored, no smoothing), 24 features (coverage, mean duration, occurrence of maps 1-4; 12 transition probabilities; use PC4's Level 0 feature function, don't copy it), LayerNorm, Linear 24 -> 32, GELU. Concatenate per window, then the same gated attention pooling and output layer as Study 1. In the `pre` arm the microstate branch starts fresh.
3. **Recipe:** identical to `labram` in `train.py` (5 head-only epochs: new output layer **and** the microstate branch at lr 1e-3; then the whole network at 1e-4). Record `foundation` weight info as PC3/05 does for `labram`.
4. **Job IDs:** accept `s2scr_<model>_<run>_r<r>_f<f>_s<seed>_<arm>` and `s2conf_...` for `labram` and `labram_ms`; Study 1 merges must ignore `s2*` IDs (check `merge.py` and add a test if it doesn't).
5. **Weights on PC4:** the tests may use random LaBraM weights and a small fake weight file for the `scratch` / `pre` loading checks; download the published LaBraM weights only if a test truly needs them (ask the PC4 user; check the SHA-256 against PC5/01). Run the fake jobs on CPU or with a small batch if the 6 GB GPU is short; the real jobs run on PC1 later.
6. **Tests on the fake package:** shapes, the template SHA is pinned, the 24 features match PC4's function on the same window, `scratch` and `pre` load the right weights, a fake `s2scr_labram_ms_A_r0_f0_s0_scratch` job runs to `done`, and a Study 1 merge ignores it. Report the parameter count of `labram_ms` vs `labram`. Whole suite with `--basetemp`.
7. Commit, push, record hashes.

## Checkpoint must include

- Commits, changed functions per file (for review), parameter counts, test counts.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
