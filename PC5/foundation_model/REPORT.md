# LaBraM vs CBraMod: facts for the team's choice (PC5 / 01)

Written on PC5 (RTX 4070 SUPER, 12 GB) on 2 Dec 2026, from the authors' code, weights and papers, and from runs on the **fake package and synthetic tensors only**. No real data was used. There is **no accuracy to compare** and this report makes **no recommendation**. The team chooses one model before any test result exists (`shared/DECISIONS.md`, 24 Nov).

Code: NeuroState_V2 `experiments/epilepsy/models/foundation.py`, `requirements_foundation.txt`, `tests/test_foundation.py` (commit in `PC5/checkpoints/01_foundation_model_report.md`).

## Summary table

| | LaBraM-Base | CBraMod |
|---|---|---|
| Licence: code / weights | MIT / MIT | MIT / Apache-2.0 |
| Weights | GitHub, 96.6 MB, load and checked | Hugging Face, 19.8 MB, load and checked |
| Extra packages | none | none |
| Parameters (with our 2-class head) | 5,820,338 | 4,884,002 |
| Input | 200 Hz, 1-s patches, unit 100 uV; electrode-name embedding; at most 16 s | 200 Hz, 1-s patches, unit 100 uV; channel order through a convolution; no length limit |
| Pretraining data includes our test patients | all 200 TUEP subjects (T1) and TUSZ; not TUAB (T2) | all of TUEG: very likely T1, T2 and T3 |
| Largest fine-tuning batch, 12 GB, fp32 / bf16 (windows) | at least 512 / 768 | at least 704 / 1,024 |
| Largest fine-tuning batch, 8 GB (PC3), fp32 / bf16 | at least 352 / 480 | at least 448 / 640 |
| Training windows/s on PC5, fp32 at batch 64 / bf16 at batch 256 | 1,483 / 2,018 | 1,316 / 2,331 |
| bf16 check (AUC within 0.01 and at least 1.3x faster, batch 64) | **not passed** (1.02-1.10x; AUC difference up to 0.035) | **not passed** (0.76-0.77x; AUC difference up to 0.063) |
| Confirmation round, foundation-model level, PC1 + PC2 + PC5 | 45-80 h fp32; 33-59 h bf16 at batch 256 | 50-89 h fp32; 28-51 h bf16 at batch 256 |
| Pre-agreed criteria met (licence, weights, 12 GB, 8 GB) | 4 of 4 | 4 of 4 |

All numbers come from section 5 and the files listed there. No accuracy on real data exists.

## 1. Code, weights, licences

| | LaBraM-Base | CBraMod |
|---|---|---|
| Paper | Jiang, Zhao, Lu, ICLR 2024 (spotlight) | Wang et al., ICLR 2025 |
| Official code | https://github.com/935963004/LaBraM | https://github.com/wjq-learning/CBraMod |
| Code licence | MIT (Copyright (c) 2024 Weibang Jiang; LICENSE file added 14 Apr 2025) | MIT (Copyright (c) 2025 Jiquan Wang) |
| Weights | `checkpoints/labram-base.pth` in the same GitHub repo (uploaded 11 Feb 2024); the repo's MIT licence covers it | `pretrained_weights.pth` on Hugging Face `weighting666/CBraMod` (linked from the GitHub README; uploaded 11 Dec 2024); model card licence **Apache-2.0** |
| Weight file | 96,612,769 B, SHA-256 `7c50583826af...` (full pretraining checkpoint: model, optimiser, args) | 19,775,842 B, SHA-256 `0792cb808c14...` (matches the Hugging Face LFS record; plain state dict) |
| Only checkpoint released | Base (Large and Huge not public) | the one model |
| Last update | repo pushed 29 Sep 2025 (README); weights unchanged since 11 Feb 2024 | repo pushed 7 Aug 2026; `models/cbramod.py` last changed 20 Feb 2025 |
| Authors' environment | Python 3.11, PyTorch 2.0.1 + CUDA 11.8, `timm==0.4.12`, `deepspeed==0.4.0`, `mne==1.4.2` | unpinned list (einops, h5py, lmdb, mne, numpy, ...); no PyTorch version given |
| What we install | **nothing extra**: the model code is adapted to plain PyTorch (timm / einops helpers replaced); runs on PyTorch 2.14.1+cu130, Python 3.14 | **nothing extra** (same) |
| Loading | `torch.load(weights_only=True)` works after allow-listing the plain data types the file stores (`argparse.Namespace`, numpy scalar / dtype): no code runs from the file | `torch.load(weights_only=True)` works as is |
| Keys | 224 `student.*` tensors; the encoder loads all its keys except the new `fc_norm` (mean pooling, as in the authors' fine-tuning); `lm_head`, `mask_token`, `norm` unused | 211 tensors load strictly; the reconstruction head `proj_out` is then replaced by Identity (as the authors do) |

Alternative implementations exist in braindecode 2.1.0 (`Labram`, `CBraMod`; PC2's package). They were not used: the authors' code loads the official weights without renaming keys, and keeps the foundation model independent of PC2's `--no-deps` braindecode install.

## 2. Input requirements and how our windows map onto them

| | LaBraM-Base | CBraMod | Our package |
|---|---|---|---|
| Sampling rate | 200 Hz | 200 Hz | 128 Hz |
| Patch | 200 samples = 1 s | 200 samples = 1 s | 4-s windows, 512 samples |
| Pretraining filters | 0.1-75 Hz, notch 50 Hz | 0.3-75 Hz, notch 60 Hz | 1-40 Hz (`x`), no notch |
| Unit | 100 uV ("unit 0.1 mV"; input / 100) | 100 uV (input / 100) | microvolts, clipped at +/- 800 uV |
| Amplitude in pretraining | values "mainly between -1 to 1" | 30-s samples with any value above 100 uV dropped | up to +/- 8 units after scaling (clipping limit) |
| Reference in pretraining | TUH data as recorded (REF / LE referential) | TUEG referential (REF / LE) | **average reference** |
| Channels | learned position embedding per electrode name (128-entry `standard_1020` list; `T3 T4 T5 T6` and `T7 T8 P7 P8` are separate entries) | no electrode embedding; position is a depth-wise convolution over the channel x patch grid (kernel 19 x 7), so channel **order** matters | `FP1 FP2 F7 F3 FZ F4 F8 T3 C3 CZ C4 T4 T5 P3 PZ P4 T6 O1 O2` |
| Pretraining channels | 19-64 per dataset | the same 19 as ours, order `FP1 FP2 F3 F4 C3 C4 P3 P4 O1 O2 F7 F8 T3 T4 T5 T6 FZ CZ PZ` | |
| Longest input | 16 patches (16 s; `time_embed` has 16 rows), at most 128 electrodes | no fixed limit (convolutional position encoding); pretrained on 30-s samples | 4 s |
| Fine-tuning head (authors) | mean of patch tokens -> LayerNorm -> linear | default: MLP on all flattened patch representations; option: mean of patches -> linear | |

**Mapping in `foundation.py`** (the package stays at 128 Hz, `shared/INTERFACES.md`):

- **Unit:** `x * in_uv / 100`. `in_uv` = microvolts per input unit, 1.0 if the model receives microvolts. If `train.py` divides the input by 50 before the model (PC2's checkpoint 01: fixed scaling 1/50), pass `in_uv=50` (question 2 in the checkpoint).
- **Resampling:** 128 -> 200 Hz inside the wrapper, float32, with a fixed polyphase FIR filter (`scipy.signal.resample_poly`, up 25 / down 16) stored as a 512 x 800 matrix: 4-s windows become 4 patches of 200. Our band is 1-40 Hz, so the models never see 40-75 Hz content they were pretrained with.
- **Channels, LaBraM:** our names select its position embeddings directly. `T3 T4 T5 T6` keep their TUH names, as in the authors' own TUAB / TUEV fine-tuning code (not the `T7 T8 P7 P8` entries).
- **Channels, CBraMod:** our 19 channels are reordered into its pretraining order.
- **10-channel version (T4):** LaBraM takes the 10 names (`F7 F3 F4 F8 T3 T4 T5 T6 O1 O2`); CBraMod takes them in its pretraining order (`F3 F4 O1 O2 F7 F8 T3 T4 T5 T6`). Both run and fine-tune in the tests. The 10-channel copy is re-referenced to its own 10 channels, a further step away from both models' pretraining data.

## 3. The wrappers (`models/foundation.py`)

- `build_model("labram" | "cbramod", n_chans=19, n_times=512, n_classes=2, **kw)` returns a model with `forward`, `embed` (200 values per window), `head` (a new `nn.Linear(200, n_classes)`), `embed_dim` and `inputs = ("x",)`, like PC2's models. `head(embed(x)) == model(x)` in eval mode (tested).
- Each window gets one 200-value embedding: the mean of its patch tokens (LaBraM: the authors' mean pooling with `fc_norm`; CBraMod: the authors' `avgpooling_patch_reps` option). Patient scores then come from PC2's pooling (`mean` or `attention`) like every other model.
- Weights load from `%NS_WORKSPACE%\epilepsy\foundation_weights` (or `NS_FM_WEIGHTS`), checked against the SHA-256 above; a different file is refused. `python -m experiments.epilepsy.models.foundation --where` prints the folder, URLs and checks.
- `amp=True` runs the encoder under bf16 autocast on CUDA. Scaling and resampling always run in float32, and outputs are float32. `model.precision` (`bf16-mixed` / `fp32`), `model.config` and `model.pretrained_info` (file, SHA-256, loaded / unused keys) are meant for `results.json`. `AMP_DEFAULT` is the default when `amp` is not given (section 4).
- Authors' fine-tuning settings kept inside the model: LaBraM stochastic depth 0.1, layer scale 0.1, head initialised as theirs (truncated normal 0.02 x 0.001); CBraMod dropout 0.1. Not reproduced, because they belong to the shared training code: LaBraM's AdamW with layer-wise lr decay 0.65, lr 5e-4, weight decay 0.05, batch 512, 50 epochs; CBraMod's AdamW lr 1e-4 (head at a larger lr), weight decay 5e-2, batch 64, 50 epochs, gradient clipping 1. Our plan uses Adam, head lr 1e-3 then 1e-4, weight decay 1e-3, up to 40 epochs, patience 8 for every deep model.
- **Integration through PC2's `fit` / `predict_patients`: still to do.** PC2's `train.py` and `models/` are not on the shared branch yet (PC2 checkpoint 01 is PARTIAL, push refused). The tests use a minimal fine-tuning loop of their own (`tests/test_foundation.py`). PC2's `models/__init__.py` (`build_model`) needs to send `labram` / `cbramod` to `models.foundation.build_model`.

## 4. Mixed-precision check (bf16 vs 32-bit, fake package)

**Protocol** (fixed before running): fake package, T1 repeat 0, the 5 folds out-of-fold, so 24 TUEP patients (12 / 12) are each scored once. Training patients = training folds minus the fold's validation patients; no early stopping. Fine-tuning: 2 head-only epochs (encoder frozen, lr 1e-3), then whole-network epochs (lr 1e-4, cosine), Adam with weight decay 1e-3, batch 64, 64 random windows per patient per epoch. Patient score = mean window probability. The same seed for both precisions (fold seed). Deterministic settings: `cudnn.deterministic`, `use_deterministic_algorithms(True, warn_only=True)` (no warning was raised), TF32 off. Speed-up = whole-network training windows/s in bf16 / 32-bit, cold-start epochs excluded.

The fake package has **no class signal** (every diagnosis group is generated the same way), so its AUC sits near 0.5. Two variants therefore add a synthetic signal to the epilepsy patients' windows inside the measurement script (the package is unchanged): a 1-s 3 Hz burst on F7, F8, T3 and T4. The first run used 10 uV in 25% of windows with 4 whole-network epochs; the models learned nothing. A follow-up, with settings fixed after that run and before running it, used 40 uV in 50% of windows and 8 whole-network epochs. All runs are reported.

| Variant | Model | AUC 32-bit | AUC bf16 | AUC difference | Largest patient-probability difference | Speed-up (batch 64) | Passes (AUC diff <= 0.01 and >= 1.3x) |
|---|---|---|---|---|---|---|---|
| fake package as is | LaBraM | 0.5347 | 0.5278 | 0.0069 | 0.0037 | 1.02x | no (speed) |
| fake package as is | CBraMod | 0.4375 | 0.3819 | 0.0556 | 0.0184 | 0.76x | no |
| signal 10 uV / 25%, 4 epochs | LaBraM | 0.5347 | 0.5208 | 0.0139 | 0.0141 | 1.04x | no |
| signal 10 uV / 25%, 4 epochs | CBraMod | 0.4375 | 0.3750 | 0.0625 | 0.0183 | 0.77x | no |
| signal 40 uV / 50%, 8 epochs | LaBraM | 1.0000 | 0.9653 | 0.0347 | 0.1506 | 1.10x | no |
| signal 40 uV / 50%, 8 epochs | CBraMod | 1.0000 | 1.0000 | 0.0000 | 0.1973 | 0.77x | no (speed) |

**Result: the check does not pass for either model**, so `AMP_DEFAULT` stays **32-bit** in `foundation.py` (`amp=True` turns bf16 on).

- **Speed.** At the plan's batch of 64, bf16 gives no gain for LaBraM (1.02-1.10x) and slows CBraMod (0.76-0.77x). At batch 256, the step 5 measurements give 1.19x for LaBraM and 1.72x for CBraMod (table below).
- **AUC.** With near-chance scores, tiny differences reorder near-tied patients, so the AUC difference is unstable. With a learnable signal, the two precisions follow different training paths. The largest probability differences, 0.15-0.20, are on 24 patients after 10 short epochs, and are of the size any small change to training would produce; an fp32 run with another seed was not done for comparison.
- **Forward pass only.** With the same weights, bf16 and 32-bit window embeddings agree to cosine similarity above 0.98 (`test_bf16_close_to_fp32_and_float32_out`).

## 5. Measurements on PC5 (fake / synthetic data)

RTX 4070 SUPER 12 GB, driver 610.88, PyTorch 2.14.1+cu130, Python 3.14.6, deterministic settings as above, TF32 off. Training = whole network, Adam, synthetic 19 x 512 windows, 3 warm-up and 20 timed steps. Window mode = batch of windows; bag mode = patients x 32 windows with a gated-attention pool (a stand-in for PC2's, for memory and speed only).

**Memory caps.** Windows lets CUDA spill into system RAM when the GPU is full (the driver's *CUDA sysmem fallback*). Without a cap, the search "fitted" batches of 4,096 windows with 40-76 GB allocated, at a fraction of the speed (LaBraM, 32-bit: 206 windows/s at batch 1,024 vs 1,697 at 256). So the limits below are measured under PyTorch's allocator cap: **11,264 MiB for 12 GB** and **7,168 MiB for 8 GB** (the card minus about 1 GB for the CUDA context and the desktop). The search stops within about 12%, so each value is a size that fitted; the next size tried did not.

| | LaBraM-Base | CBraMod |
|---|---|---|
| Parameters: trainable total / encoder / head | 5,820,338 / 5,819,936 / 402 | 4,884,002 / 4,883,600 / 402 |
| Largest batch, 12 GB, window mode: 32-bit / bf16 (peak MiB) | 512 (9,623) / 768 (10,560) | 704 (10,926) / 1,024 (10,201) |
| Largest batch, 12 GB, bag mode (patients x 32): 32-bit / bf16 | 16 / 24 | 22 / 32 |
| Largest batch, 8 GB (PC3), window mode: 32-bit / bf16 (peak MiB) | 352 (6,658) / 480 (6,614) | 448 (6,974) / 640 (6,420) |
| Largest batch, 8 GB, bag mode: 32-bit / bf16 | 11 / 15 | 14 / 20 |
| Training windows/s, 32-bit: batch 64 / 256 / 512 / bag 8 x 32 | 1,483 / 1,697 / 1,595 / 1,693 | 1,316 / 1,355 / 1,266 / 1,445 |
| Training windows/s, bf16: batch 64 / 256 / 512 / bag 8 x 32 | 1,522 / 2,018 / 1,777 / 2,009 | 973 / 2,331 / 2,228 / 2,411 |
| bf16 speed-up: batch 64 / 256 / 512 / bag | 1.03 / 1.19 / 1.11 / 1.19 | 0.74 / 1.72 / 1.76 / 1.67 |
| Inference windows/s, batch 512: 32-bit / bf16 | 4,708 / 4,872 | 6,765 / 8,553 |

For scale: EEGNet trains at about 19,000-24,000 windows/s on PC1 / PC2, so the foundation models are 10-15 times slower per window. Speeds hardly change from batch 256 to 512; the training step is not limited by batch size here.

**Estimated hours for the confirmation round, foundation-model level** (75 units x runs A-C x 2 arms = 450 fine-tuning jobs). Per fold: 136 training patients in run A, 714 in run B, 1,865 in run C (`shared/PLAN.md` counts; run B and C extras 578 / 1,729 from PC1 checkpoint 01). 64 draws per patient per epoch, as PC2's sampler does, gives 173,760 training windows per epoch over the three runs. Validation reads 24 patients x 210 windows per epoch; final predictions read about 211 patients x 210 windows per job. Epochs: 5 head-only + up to 40 whole-network. The upper bound counts 45 epochs at full cost; "typical" assumes 25 epochs (an assumption, not a measurement). PC1 and PC2 are scaled from PC5 by the EEGNet benchmark (PC1 = PC5 / 1.11, PC2 = PC5 x 1.04 / 1.11), so the three together = 2.84 x PC5. That scaling is not measured for transformers.

| Setting | 45 epochs, PC1 + PC2 + PC5 | 25 epochs, PC1 + PC2 + PC5 | 45 epochs, PC5 alone |
|---|---|---|---|
| LaBraM, 32-bit, batch 64 | 79.9 h (3.3 days) | 44.6 h (1.9 days) | 226.9 h |
| LaBraM, bf16, batch 256 | 59.3 h (2.5 days) | 33.1 h (1.4 days) | 168.4 h |
| CBraMod, 32-bit, batch 64 | 89.0 h (3.7 days) | 49.6 h (2.1 days) | 252.6 h |
| CBraMod, bf16, batch 256 | 50.6 h (2.1 days) | 28.2 h (1.2 days) | 143.7 h |

Not included: stage 1 seizure pretraining of the foundation model (seeds 0-4, before the pretrained arm), the other model levels, screening, and the 10-channel T4 copies.

Measurement files (local on PC5, not in git): `NS_RESULTS\pc5_fm\bf16_check.json`, `bf16_check_strong.json`, `capacity.json` (first run, uncapped 12 GB: invalid limits, valid 8 GB caps), `capacity12.json` (12 GB capped, speeds), script `fm_bench.py`. SHA-256 in the checkpoint.

## 6. Pretraining data and our test patients

Both models are self-supervised: they never saw a diagnosis label. But both very likely saw **unlabelled recordings of our test patients**. This is disclosed, not a reason to drop them (`shared/PLAN.md`).

| | LaBraM-Base | CBraMod |
|---|---|---|
| Pretraining corpus | about 20 datasets, 2,534.78 h (paper appendix D) | TUEG: 69,652 recordings, 14,987 subjects, 27,062 h raw; after cleaning 1,109,545 samples of 30 s ("longer than 9000 hours") |
| TUH parts | **TUEP (all 100 epilepsy + 100 no-epilepsy subjects, 591.22 h)**, TUSZ (1,138.53 h), TUAR (92.22 h), TUSL (20.59 h) | all of TUEG, which contains TUEP, TUSZ, TUAB and TUEV recordings. The paper calls TUAB and TUEV "a subset of the pretraining dataset TUEG"; a separate variant without TUAB was trained only as a check |
| Excluded | "the four downstream datasets are excluded" (TUAB, TUEV and two non-TUH sets) | nothing for the released model |
| Overlap with our T1 (TUEP, primary) | **yes, every T1 test patient** (all 200 TUEP subjects) | very likely all (TUEP is part of TUEG) |
| Overlap with T2 (TUAB eval normals) | no (TUAB excluded) | very likely (TUAB is part of TUEG) |
| Overlap with T3 (normal-read epilepsy: TUSZ Y, TUEG Y, TUEP) | TUSZ and TUEP parts: yes | very likely all |
| Overlap with T4 (Nigeria, Guinea-Bissau) | no (not in the list) | no |
| Non-TUH epilepsy data | Siena Scalp EEG (30.47 h, 14 patients) | none |

What this means for the comparison: the from-scratch versions of the same task, which are always compared (`shared/DECISIONS.md`), have not seen these recordings. A pretraining advantage on T1-T3 may partly reflect having seen the same patients' EEG without labels. T4 is the only test free of this for both models.

## 7. Notes

- Both papers report TUAB abnormal-EEG results, as context only (not our task, not our data split): LaBraM-Base balanced accuracy 0.8140, AUROC 0.9022; CBraMod 0.8289, AUROC 0.9227 (CBraMod paper, Table 14). In CBraMod's own table, its variant pretrained without TUAB gives 0.8249 / 0.9156.
- The authors' fine-tuning precision: LaBraM's code uses fp16 autocast (`torch.cuda.amp.autocast`); CBraMod's fine-tuning code has no autocast (32-bit). Neither paper states precision.
- Model sizes: LaBraM-Base about 5.8 M parameters (paper); CBraMod about 4.0 M (paper). Counts of our wrappers are in section 5.

## 8. Pre-agreed criteria

| Criterion | LaBraM-Base | CBraMod |
|---|---|---|
| Licence allows research use and publication | **met**: MIT for code and weights (same repository) | **met**: code MIT, weights Apache-2.0 (both permissive; Apache-2.0 asks to keep its notice if the weights are redistributed, which we do not do) |
| Weights downloadable and loadable | **met**: downloaded, SHA-256 recorded, loaded with `weights_only=True` (plain data types allow-listed), every encoder key loaded | **met**: downloaded, SHA-256 matches Hugging Face, strict load |
| Fine-tunes on 12 GB (PC1, PC2, PC5) at a batch of at least 16 windows | **met**: at least 512 (32-bit) / 768 (bf16) windows; bag mode 16 / 24 patients x 32 | **met**: at least 704 / 1,024 windows; bag mode 22 / 32 patients x 32 |
| Runs on PC3's 8 GB (smaller batch is fine) | **met** (estimated with a 7,168 MiB cap on PC5, not run on PC3): at least 352 / 480 windows; bag mode 11 / 15 patients | **met** (same estimate): at least 448 / 640 windows; bag mode 14 / 20 patients |
| Speed: hours for the confirmation round on PC1 + PC2 + PC5 | 45-80 h in 32-bit at batch 64; 33-59 h in bf16 at batch 256 (section 5) | 50-89 h in 32-bit at batch 64; 28-51 h in bf16 at batch 256 |

The speed criterion has no pre-set limit, so it is given as an estimate, not marked met or not met. Both models meet the other four. No criterion uses accuracy.
