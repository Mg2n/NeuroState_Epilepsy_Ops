# PC5 / 01: foundation-model wrappers and the LaBraM vs CBraMod report

Phase: 0
Depends on: `PC5/checkpoints/00_setup.md`
Writes code to: NeuroState_V2 `experiments/epilepsy/models/foundation.py`, `experiments/epilepsy/requirements_foundation.txt`, `tests/test_foundation.py`

(Moved from PC2 on 29 Nov, when PC5 joined, so PC2 and PC5 build their parts in parallel.)

## Goal

Get both candidate foundation models running on fake data behind the same interface, measure them, and write a factual report so the team can choose **one** before any real result exists (`shared/DECISIONS.md`). Don't choose yourself, and never run either model on real data in this prompt.

## Steps

1. For **LaBraM** (Jiang et al., ICLR 2024) and **CBraMod** (Wang et al., ICLR 2025), find the authors' official code and pretrained weights. Record for each: repository URL, licence of the code, licence or terms of the weights, last update, Python / PyTorch requirements. Add only the packages needed to load and fine-tune them to `requirements_foundation.txt` (yours, with versions); if one would change torch or numpy, don't install it: report it instead.
2. **Input requirements:** sampling rate, patch length, channel names and order, normalisation, maximum input length. (Both are reported to use 200 Hz input: check.) Write how our 19-channel, 128 Hz, 4-s windows map onto each: resampling inside the wrapper, channel-name mapping (`T3/T4/T5/T6` vs `T7/T8/P7/P8`), and what happens with the 10-channel version for T4.
3. **`models/foundation.py`**: `build_model("labram")` and `build_model("cbramod")` with the same interface as the other models (`build_model`, `embed`, `head`; `shared/INTERFACES.md`). Load the pretrained weights from a local file under `NS_WORKSPACE` (never commit weights). bf16 mixed precision via `cfg["amp"]` (default on for the foundation model if step 4 passes), recorded in the results.
   - PC2 writes `train.py` and the pooling in parallel. **If `PC2/checkpoints/01_model_code.md` is DONE**, test the wrappers through PC2's `fit` / `predict_patients` in both pooling modes. **If not yet**, test with a minimal training loop of your own (in `tests/` only) and say in the checkpoint that the integration test is still to do; the director then releases a short follow-up.
4. **Mixed precision check** (decided 29 Nov, bf16 becomes the default if this passes): fine-tune each model on the fake package in 32-bit and in bf16 autocast, same seed. Report the patient-level AUC and the largest difference in patient probabilities. Passes if the AUC differs by at most 0.01 and training is at least 1.3x faster.
5. **Measure on fake data**, on PC5: parameters; largest batch that fits for fine-tuning (window mode and bag mode); training windows per second at that batch in 32-bit and in bf16; inference windows per second. PC5 has 12 GB like PC1 and PC2; also estimate the largest batch in **8 GB** (PC3) by capping memory (`torch.cuda.set_per_process_memory_fraction`).
6. **Pretraining-data note:** what each was pretrained on, and whether that likely includes TUH recordings of our test patients (the plan says it probably does; this is disclosed, not a reason to drop them).
7. **Tests:** both models' forward shapes; one fine-tuning epoch on fake data; the 10-channel version runs.
8. Write the report into `PC5/foundation_model/REPORT.md` (this repo): a side-by-side table of steps 1-5, plus the pre-agreed criteria below, marked met / not met / unknown for each model. **No recommendation based on accuracy**: there is none to see.
   - Licence allows research use and publication.
   - Weights downloadable and loadable.
   - Fine-tunes on 12 GB (PC1, PC2, PC5) at a batch of at least 16 windows.
   - Runs on PC3's 8 GB (smaller batch is fine).
   - Speed: estimated hours for the confirmation round (75 units x runs A-C x 2 arms) on PC1 + PC2 + PC5, using the measured windows/s and the package sizes from `shared/PLAN.md`.

## Done when

- Both models run through `fit` / `predict_patients` on fake data, or the report explains exactly why one can't.
- `REPORT.md` is complete.

## Checkpoint must include

- Commit hashes.
- The summary table from `REPORT.md`.
- Under *Questions for the director*: "Team to choose LaBraM or CBraMod from PC5/foundation_model/REPORT.md".

Then write the checkpoint as in the root `CLAUDE.md` and stop.
