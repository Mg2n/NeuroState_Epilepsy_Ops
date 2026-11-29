# Checkpoint: PC2 / 01_model_code.md

Status: PARTIAL
Date and time: 2026-11-30 01:49 (local)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: 3785d29 (branch claude/zealous-hawking-8ht0u0, on top of origin's 0c6fba7), **committed locally, not pushed**
Ops repo commit at start: 2648774

PARTIAL only because the code could not be pushed: NeuroState_V2 refused the push (403, the PC2 user's GitHub account has no write access yet; `shared/DECISIONS.md`, 30 Nov, *Code access*). Everything in *Done when* is met: all tests pass on PC2's GPU, and every level 1-2 model trains and predicts through `fit` / `predict_patients`. The three commits stay local until access is given, then a plain `git push` sends them.

## What was done
- Pulled NeuroState_V2 to `0c6fba7`; read `experiments/models.py`, `run_experiment.py`, `microstates.py`, `seqcnn_curve.py` and reused them unchanged.
- Installed braindecode 2.1.0 plus the five packages its models import, with `--no-deps`, into the venv; wrote `requirements_models.txt`. torch 2.14.1+cu130, numpy 2.5.5 and all 51 reference packages unchanged (pip freeze before / after).
- `models/`: `build_model(name, n_chans, n_times, n_classes, **kw)` for `eegnet`, `deep4`, `shallow`, `hybrid`, `seqcnn`, each with `embed()`, `head` (an `nn.Linear`), `embed_dim` and `inputs` (which bands it reads). `hybrid` / `seqcnn` take the fold's maps through `set_maps(maps)` and never fit maps.
- `models/pooling.py`: `pool(..., mode="mean" | "attention")`; `AttentionPool` = gated attention (Ilse et al. 2018), with padding masks.
- `sampler.py`: window mode (same windows per patient within a class, equal class totals, half / half batches) and bag mode (patients balanced by label, up to K windows each).
- `train.py`: `fit(model_name, train, val, cfg, progress)` and `predict_patients(fitted, patients, first_minutes=())` as in `shared/INTERFACES.md`; scratch and pretrained arms; resume; optional `prob_1m` ... columns.
- Tests on the fake package (`tests/test_models.py`, `tests/test_train.py`, stand-ins for PC3's `PatientSet` and `progress` in `tests/_train_fakes.py`); timing on fake data, including 1-3 EEGNet jobs side by side.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `requirements_models.txt` | NeuroState_V2 `experiments/epilepsy/` | 1,208 B, 6 packages | d2bd6600c78f |
| `models/__init__.py` | NeuroState_V2 `experiments/epilepsy/models/` | 2,147 B | d73556115d40 |
| `models/eegnet.py` | same | 865 B | 4bfdda62958a |
| `models/braindecode_models.py` | same | 1,890 B | 1a202a23a57e |
| `models/hybrid.py` | same | 2,445 B | 7f943a78ac43 |
| `models/seqcnn.py` | same | 1,303 B | 2ed4b7d5b818 |
| `models/pooling.py` | same | 2,577 B | e2a2f0ecb79f |
| `sampler.py` | NeuroState_V2 `experiments/epilepsy/` | 4,630 B | 2d77ff507091 |
| `train.py` | same | 20,389 B | 0efd6481bd0a |
| `tests/test_models.py` | NeuroState_V2 `experiments/epilepsy/tests/` | 5,268 B, 24 tests | 96fdc2c84bcc |
| `tests/test_train.py` | same | 5,995 B, 25 tests | 7458253b95d9 |
| `tests/_train_fakes.py` | same | 2,522 B | fc226c9ab7c0 |
| Timing script `time_models.py` | `NS_RESULTS\pc2_timing\` (local, not in git) | 1 file | 16bd0ad708a0 |
| Timing results `steps.json` | `NS_RESULTS\pc2_timing\` (local, not in git) | 10 rows | 308c4ceb96c6 |

(Checksums of the .py/.txt files are of the committed blobs, LF line endings.)

## Numbers that matter

Models at 19 x 512, 2 classes (`steps.json`, `time_models.py steps`: 30 warm-up + 300 timed training steps on synthetic GPU tensors, Adam, full 32-bit, deterministic). Window mode = batch 64; bag mode = attention pooling, 8 patients x 32 windows = 256 windows per step. Bag-mode parameters include the attention pool.

| Model | Parameters (window / bag) | Window mode windows/s | Peak MB | Bag mode windows/s | Peak MB | Settings chosen |
|---|---|---|---|---|---|---|
| eegnet | 1,922 / 68,357 | 19,309 | 131 | 22,959 | 320 | none (MicroStateNet defaults) |
| deep4 | 275,802 / 327,789 | 18,009 | 103 | 45,898 | 193 | braindecode defaults, `final_conv_length="auto"`; time axis 512 -> 167 -> 52 -> 14 -> 1, no change needed |
| shallow | 33,762 / 323,109 | 20,024 | 99 | 27,854 | 205 | braindecode defaults, `final_conv_length="auto"` (28 time steps before the classifier) |
| hybrid | 8,370 / 83,061 | 15,601 | 132 | 20,394 | 321 | maps from `cfg["maps"]`; |correlation| traces computed on the GPU |
| seqcnn | 6,450 / 15,093 | 28,564 | 73 | 82,232 | 98 | one-hot argmax labels, no segment smoothing |

The window-mode EEGNet figure (19,309 at batch 64) is a little below PC1's shared benchmark (22,982 at batch 64, PC2 00: 24,176). This loop adds `cudnn.deterministic` plus `use_deterministic_algorithms` and TF32 off.

EEGNet jobs side by side (`time_models.py job`, separate processes, each a full `fit`: 200 synthetic patients x 210 windows, 10 epochs x 64 windows per patient = 128,000 training windows, validation on 24 patients every epoch, seed 0). Windows/s include loading, validation and start-up:

| Jobs at once | Windows/s per job | Slowdown per job | Total windows/s | Predictions identical to the single run |
|---|---|---|---|---|
| 1 | 7,573 | - | 7,573 | - |
| 2 | 5,187 / 5,186 | -32% | 10,373 (1.37x) | yes, both (byte-identical, SHA-256 ccfbf6fa451d) |
| 3 | 4,406 / 4,454 / 4,573 | -41% | 13,433 (1.77x) | yes, all three |

GPU memory per EEGNet job: 205 MB peak. A full job is limited by the CPU (reading, gathering, validation), not the GPU: the bare training step reaches 19,309 windows/s.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC2/` text files staged; patient-code pattern search printed nothing; no per-patient table |
| Privacy check on the NeuroState_V2 commits | passed: 12 code / text files only; no data file types; patient-code pattern printed nothing |
| Tests (`python -m pytest experiments/epilepsy/tests -q`) | **113 passed, 0 failed** (40 s): 64 earlier tests + 24 `test_models.py` + 25 `test_train.py` |
| Forward shape, embedding = head input, `head(embed(x)) == model(x)`: every model, 19 and 10 channels | passed |
| Parameter counts fixed in a test (eegnet 1,922, hybrid 8,370, seqcnn 6,450) | passed |
| GPU |correlation| traces equal `microstates.corr_sequence` | passed (atol 1e-5) |
| One epoch of `fit` + `predict_patients` for every model in both pooling modes (10 cases) | passed |
| Pretrained arm: encoder weights and batch-norm statistics unchanged after each head-only epoch, head / attention trained, encoder changes in the full phase (mean and attention) | passed |
| Stage 1 file with the wrong encoder is refused | passed |
| Same seed twice gives identical predictions (eegnet, deep4, shallow-attention, hybrid, seqcnn-attention), exact equality | passed |
| Different seeds give different predictions | passed |
| Resume after a simulated crash (after epoch 2 of 4) gives exactly the same losses, validation AUCs and predictions as an uninterrupted run: eegnet-mean, hybrid-attention, and the pretrained arm crashing exactly at the switch from head-only to full | passed |
| A finished saved state is not trained again | passed |
| Sampler: equal class totals, per-patient counts within 1 inside a class, every batch half / half, no repeats while a patient has enough windows; bag steps balanced and capped at K | passed |
| torch / numpy / reference packages unchanged after installing braindecode | yes |

## Code pushed to NeuroState_V2
None pushed (403). Committed locally on `claude/zealous-hawking-8ht0u0`, 3 ahead of origin:
- `4435cdb` epilepsy: requirements_models.txt (braindecode 2.1.0 and the five packages its models import, --no-deps)
- `c41bbe2` epilepsy: level 1-2 model wrappers, gated attention pooling, balanced window / bag sampler
- `3785d29` epilepsy: train.py fit / predict_patients (scratch and pretrained arms, both pooling modes, resume)

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **Push refused** (403), as for PC4. The code stays committed locally (no fork, no copy elsewhere).
- **braindecode installed with `--no-deps`.** A normal install made pip's resolver backtrack for over 15 minutes. braindecode 2.1.0 declares mne-bids, skorch, wfdb, pydantic and torchaudio, and through them a long chain of cloud-download packages. The PyPI torchaudio it picks is built for another torch. Only the five packages that `from braindecode.models import Deep4Net, ShallowFBCSPNet` needs were added. `pip check` reports the unused extras as missing.
- **torchaudio 2.11.1 (CPU wheel) next to torch 2.14.1.** No torchaudio exists for torch 2.14: the PyTorch cu130 index stops at 2.11.0. braindecode imports it, but Deep4 and Shallow never call it, and all tests pass.
- **braindecode's `final_layer` replaced** by an equivalent `nn.Linear` on the flattened features: same function, same parameter count. This gives every model the same `embed` / `head` split for attention pooling and fine-tuning.
- **One CUDA op has no deterministic version:** `adaptive_avg_pool` backward in the microstate branch (`MSBranch`, `AdaptiveAvgPool1d(8)` over 32 steps). Determinism is therefore set with `warn_only=True`. The bins there do not overlap, so each input adds to one output only. The determinism tests on hybrid and seqcnn give bit-identical predictions.
- **Settings the prompt left open, chosen here** (all in `train.DEFAULTS`):
  - early stopping counts an epoch as better if validation AUC rises by more than 1e-4; ties keep the earlier epoch;
  - head-only epochs (pretrained arm) are a fixed 5 with no early stopping, but can be the best epoch;
  - cosine schedule over `max_epochs` in each full phase; constant `head_lr` in the head-only phase;
  - attention hidden size 128; bag mode 8 patients x up to 32 windows per step;
  - amplitude jitter U(0.9, 1.1) and N(0, 2.5 µV) noise on `x`, as `run_experiment.py` does;
  - fixed scaling 1/50 of the microvolt input, as `run_experiment.py` (`SCALE`);
  - class weights computed from each epoch's draws, which come to 1 / 1 because draws are balanced.
- Data loading reads each patient once per epoch and keeps only that epoch's draws, as float16 (about 1.2 MB per patient at 64 draws), never a 32-bit copy of the training set. This covers the patients and windows of one epoch; with a memory-mapped `PatientSet` the reads come from the OS file cache.

## Questions for the director
1. **Window sampling when the classes are unequal (runs B, C).** The prompt asks both for the same number of windows per patient and for half / half batches. These conflict when one class has many more patients: run B has 658 epilepsy vs 80 negatives. As built, each class gets the same total (64 x all patients / 2), split equally within the class. In run B that is about 36 draws per epilepsy patient and about 295 per negative patient. Negatives have at most 14 minutes = 210 windows, so their windows repeat about 1.4 times per epoch. Run A gives 64 each. Confirm, or choose another rule, for example 64 per patient and class-weighted loss instead of balanced batches.
2. **Side-by-side jobs.** Running 2 or 3 EEGNet jobs together slows each job (-32% / -41%) but raises total throughput to 1.37x / 1.77x, with results byte-identical to a single run. The 29 Nov rule ("kept only if no slowdown per job") says don't. Should the rule be read as total throughput instead? A unit's jobs would then finish later, but more units would finish per day.
3. **Stage 1 checkpoint format (PC1's `stage1.py`).** `train.load_encoder` accepts a state dict of the same `build_model` wrapper (or `{"model": ...}` / `{"state_dict": ...}`). It loads everything except the head and `maps`, and refuses a file whose encoder keys don't match. Can PC1 save stage 1 models through `build_model(name)` so the keys match?
4. **Microstate maps for the deep hybrids.** `hybrid` and `seqcnn` need `cfg["maps"]` (4 x 19) per fold. Which code fits them? Suggest PC4's Level 0 map fitting with the 30 Nov rule (at most 200,000 GFP peaks drawn equally per training patient), called by PC3's job runner, so Level 0 and Level 2 use the same maps. Also, which maps does a stage 1 hybrid / seqcnn use (TUSZ train patients?), given that fine-tuning then switches to the fold's maps?
5. **PC3's `PatientSet`.** `train.py` uses an optional `windows_at(pid, idx, band)` (read only the given windows from the memory map) when it exists, and otherwise falls back to `windows(pid, band)`. A profile showed that converting whole patients to float32 took about a third of a job's time. Adding it, together with removing a per-batch GPU sync in `train.py`, raised a single EEGNet job from 4,886 to 7,573 windows/s on fake data (the two effects were not measured apart). Could PC3 add it?
6. **Augmentation.** The plan doesn't mention it; I kept `run_experiment.py`'s amplitude jitter and noise. Keep it or drop it?

## Next
PC2 has no further prompt released (`PC2/prompts/` ends at 01). Waiting for the director's answers above, and for write access to NeuroState_V2 so the three commits can be pushed. Before the package arrives: 7-Zip, Google Drive for desktop, `NeuroState_Transfer` synced to `C:\NeuroState_Workspace\transfer`.
