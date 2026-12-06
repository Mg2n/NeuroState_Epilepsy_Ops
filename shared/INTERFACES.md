# INTERFACES: formats and names every PC uses

Four PCs write code in parallel. These formats let the pieces fit together. If you need to change one, don't: describe the change under *Questions for the director* in your checkpoint.

## Paths

Every script takes paths from these environment variables (set them once per PC, see your PC's `CLAUDE.md`):

| Variable | Meaning | PC1 example |
|---|---|---|
| `NS_WORKSPACE` | The only folder Claude may write in | `G:\NeuroState\Claude_Workspace` |
| `NS_DATA` | Prepared data package (read-only once made) | `%NS_WORKSPACE%\epilepsy\data` |
| `NS_RESULTS` | Job results (local; per-patient files never leave via git) | `%NS_WORKSPACE%\epilepsy\results` |
| `NS_CKPT` | Stage 1 checkpoints (`.pt`) | `%NS_WORKSPACE%\epilepsy\checkpoints` |
| `NS_CODE` | Clone of NeuroState_V2 | `%NS_WORKSPACE%\code\NeuroState_V2` |
| `NS_TRANSFER` | Local sync folder of the shared Drive folder `NeuroState_Transfer` | `%NS_WORKSPACE%\transfer` |

Only PC1 has the raw TUH files (`G:\NeuroState\...`, read-only).

## Data package (made on PC1, sent as an encrypted archive through the shared Drive)

```
NS_DATA/
  MANIFEST.sha256              one line per file: <sha256>  <relative path>
  PACKAGE_INFO.json            code commit, date, counts per group, preprocessing settings
  labels.csv                   one row per patient   (contains patient codes: never in git)
  splits/
    t1_r0.csv  t1_r1.csv  t1_r2.csv      pid, fold (0-4), label
    t1_r{r}_f{f}_val.csv                  validation pids inside the training folds (15%, seed 100*r+f)
    t2.csv  t3_heldout.csv  t3_tuep.csv   pids
    tusz_train.csv  tusz_dev.csv  tusz_eval.csv
    run_B_extra.csv  run_C_extra.csv      pids added to every training fold in runs B and C
  windows19/<group>/<pid>.npz   x: float16 [n_windows, 19, 512] (1-40 Hz, for deep models)
                               x_ms: float16 [n_windows, 19, 512] (2-20 Hz, for microstates)
                               start_s: float32 [n_windows]
                               clip_frac: float16 [n_windows] (share of samples clipped at +/- 800 µV; 30 Nov)
  windows10/<group>/<pid>.npz   same keys with the 10 shared channels (for T4)
  seizure/<pid>.npz            TUSZ windows for stage 1: x, y (1 = seizure), start_s
  side_variables.csv           per patient: pid, duration_min, n_recordings, photic_removed_frac, flat_removed_frac (30 Nov; never in git)
  meta.csv                     per patient: group, source, n_windows, minutes, age, sex, year, montage, sfreq_orig  (never in git)
```

- Confirmed 28 Nov (from PC1 checkpoint 00): signals stored in **microvolts** (float16 can't hold volts); `labels.csv` = `pid, group, label` for the diagnosis patients only (stage 1 seizure patients are in `meta.csv`, the `tusz_*` splits and `seizure/`); Nigeria and Guinea-Bissau have `windows10/` only; `seizure/<pid>.npz` `y` is int8; split files that list only patients have one column `pid`, while `run_*_extra.csv` and `*_val.csv` also carry `label`.
- The 10-channel copy is re-referenced to the average of its own 10 channels (matches Nigeria / Guinea-Bissau).
- Stage 1 `seizure/`: every window of each TUSZ recording after the first 60 s (no minute cap), clipped at +/- 800 µV (29 Nov), `y = 1` if at least half the window is seizure, partially overlapping windows dropped; `start_s` restarts at 0 per recording (also in `windows19/`).
- T1 folds: `StratifiedGroupKFold(5, shuffle=True, random_state=100*r)`; validation: stratified 15% of the training patients with `random_state=100*r+f`.
- `label` values: `epilepsy`, `no_epilepsy`, `normal_eeg`. `group` values: `tuep_epi`, `tuep_ctrl`, `tueg_y`, `tusz_y`, `tuab_train`, `tuab_eval`, `tusz_seiz`, `nigeria`, `guinea_bissau`.
- Channel order (19): `FP1 FP2 F7 F3 FZ F4 F8 T3 C3 CZ C4 T4 T5 P3 PZ P4 T6 O1 O2`. Channel order (10): `F7 F3 F4 F8 T3 T4 T5 T6 O1 O2`.
- Window files have **four keys** (`x`, `x_ms`, `start_s`, `clip_frac`; external sets in `windows10/` the same): read them by name, never assume a count. The number of windows of a patient is `len(start_s)`; the `n_windows` / `minutes` columns of the locked `meta.csv` are empty (30 Nov). `PatientSet` also offers `windows_at(pid, idx, band)` (only the given windows, from the memory map).
- Loading (29 Nov): jobs **memory-map** the `.npz` / `.npy` files (float16 on disk) and convert to float32 per batch; they never copy a whole training set into RAM as 32-bit. Several jobs on one PC then share the operating system's file cache.
- 128 Hz, average reference, 4-s windows, no overlap. Both bands are cut from the same cleaned continuous signal, so `x[i]` and `x_ms[i]` are the same 4 seconds.
- The foundation model may need another sampling rate (LaBraM and CBraMod are reported to use 200 Hz): it resamples `x` on the fly inside its wrapper; the package stays at 128 Hz.

## Code ownership (6 Dec: new code tasks all go to PC4; PC1 writes no code) in NeuroState_V2 (`experiments/epilepsy/`)

| File / folder | Owner | What |
|---|---|---|
| `labels.py`, `splits.py`, `preprocess.py`, `seizure_cut.py`, `package.py` | PC1 | Label tables, split files, preprocessing, seizure removal, data package + manifest |
| `stage1.py` | PC1 | Seizure pretraining and detector inference |
| `models/` (`eegnet.py` wrapper, `braindecode_models.py`, `hybrid.py`, `seqcnn.py`, `pooling.py`) | PC2 | Model wrappers, attention pooling |
| `models/foundation.py`, `requirements_foundation.txt` | PC5 | LaBraM / CBraMod wrappers and their packages (`build_model` in PC2's `models/__init__.py` routes `labram` / `cbramod` here; `train.py` passes microvolts, `in_uv = 1`, 4 Dec) |
| `requirements_level0.txt` | PC4 | `lightgbm` and any other Level 0 package (3 Dec) |
| `sampler.py` | PC2 | The same number of windows per patient per epoch, balanced batches (window level), patient bags (attention pooling) |
| `train.py` | PC2 | Fit and predict for every deep model: from scratch or from a stage 1 checkpoint, both pooling modes, early stopping |
| `scoring.py`, `stats.py` | PC3 | Patient-level metrics, bootstrap, corrected t-test, seizure metrics |
| `run_job.py`, `jobs.py`, `progress.py` | PC3 | Job runner, job ID parsing, progress saving / resume |
| `level0/` (`spectral.py`, `microstate_lr.py`, `run_l0.py`) | PC4 | Level 0 models and their job runner (same results layout) |
| `checks/` (`side_variables.py`, `dataset_detector.py`) | PC4 | Shortcut checks |
| `merge.py`, `report.py` | PC4 | Merge results, tables, figures |
| `check_gpu.py`, `bench_gpu.py`, `requirements_reference.txt` | PC1 | Version check, the same synthetic benchmark on every PC, the reference environment |
| `requirements_models.txt` | PC2 | Extra packages for the models (braindecode, foundation-model code), installed on every PC on top of the reference |
| `fake_data.py` | PC1 | Fake data package in the format above, for tests without real data |
| `tests/` | each owner, for their own files | pytest, runs on fake data |

Edit only files you own. Import others' files; don't change them.

## Python interfaces

```python
# models (PC2): every deep model is an nn.Module with this call
model = build_model(name: str, n_chans: int = 19, n_times: int = 512, n_classes: int = 2, **kw)
logits = model(x)                    # x: float32 [batch, n_chans, n_times] -> [batch, n_classes]
# patient score (PC2, pooling.py): mean or attention over a patient's window embeddings/logits
score = pool(window_logits, mode="mean" | "attention")   # -> one probability per patient

# scoring (PC3)
metrics = patient_metrics(y_true, y_score)   # dict: auc, bal_acc, sens_at_90spec, brier, n_pos, n_neg
ci = bootstrap_ci(y_true, y_score, metric="auc", n=2000, seed=12345, stratified=True)
t, p = corrected_ttest(diffs, n_test, n_train)     # Nadeau-Bengio, as in confirmation.py
thr = threshold_at_specificity(y_val, s_val, 0.90) # fixed on T1 validation patients, used for T2 / T3

# training (PC2, train.py), called by the job runner (PC3, run_job.py)
fitted = fit(model_name, train, val, cfg, progress)   # train / val: PatientSet (below); cfg: dict from the job
probs = predict_patients(fitted, patients)            # -> pandas DataFrame: pid, prob
# cfg keys: pool ("mean" | "attention"), arm ("scratch" | "pre"), init_ckpt (path or None),
#           lr 1e-3, head_lr 1e-3, finetune_lr 1e-4, head_epochs 5, max_epochs 40, patience 8,
#           batch 64, weight_decay 1e-3, dropout 0.5, seed, device, amp (False for CNNs)

# PatientSet (PC3, jobs.py): list of pids + lazy loader of their windows from NS_DATA
#   .pids, .labels (1 = epilepsy), .windows(pid, band="x"|"x_ms") -> float32 [n, C, 512], .group(pid)

# progress (PC3, progress.py)
progress.save(state: dict)   # after every epoch: model, optimiser, epoch, best score, rng states
state = progress.load()      # None if no resume point
```

Model names: `spectral_lr`, `spectral_gbm`, `microstates_lr`, `eegnet`, `deep4`, `shallow`, `hybrid`, `seqcnn`, `late_fusion`, `labram` (chosen 3 Dec; `cbramod` exists in the code but is not run).

## Stage 1 checkpoints and microstate maps (30 Nov)

- Stage 1 models are saved as the state dict of `build_model(name)` (the same wrapper as fine-tuning), so `train.load_encoder` loads everything except the head and the maps.
- **5 Dec: the study template is final** (SHA-256 `7c321de2...ffbae5b`, constant `study_template.TEMPLATE_SHA256`); every map user loads it and backfits every sample: jobs `jobs.fold_maps_with_record`, Level 0 `level0.microstate_lr.study_maps`, stage 1 `stage1.stage1_maps`. `fit_fold_maps` and `NS_RESULTS/maps` per-fold caches are no longer used by jobs. **4 Dec: replaced by one fixed study template** (`shared/DECISIONS.md`, 4 Dec, microstate maps); the text below describes the 3 Dec method, kept until the switch code lands.
- Microstate maps for Level 0 and the deep hybrids (`hybrid`, `seqcnn`) come from **one function** (PC4's Level 0 map fitting): at most 200,000 GFP peaks drawn equally per training patient of the fold and run (validation and test patients never), K = 4, then **labelled A-D by matching to the Koenig 2002 templates**, so map k means the same state in every fit (the one-hot channels of `seqcnn` depend on it). PC3's job runner calls it once per fold and run and passes the maps to Level 0 and Level 2 alike. Stage 1 hybrids use maps fitted the same way on the TUSZ stage 1 training patients; fine-tuning switches to the fold's maps. The cap of 200,000 peaks is on the **total**; the Koenig template (4 x 19, average reference) is **fetched locally** by `python -m experiments.epilepsy.level0.koenig_template --fetch` into `NS_WORKSPACE\epilepsy\templates\koenig2002_19ch.json` (or `NS_KOENIG`), not kept in git (no licence; 4 Dec). `fit_fold_maps` returns `(maps, gev, pids, match_r)`; callers that need only the maps take item 0.
- `seizure/` holds `x` only. Stage 1 hybrid / seqcnn derive `x_ms` from `x` with the package's 2-20 Hz filter and cache it per patient in `NS_WORKSPACE\epilepsy\seizure_ms_cache` (3 Dec). Stage 1 early stopping: window AUC on TUSZ dev.
- A fit patient without a windows file is dropped and counted (`fit_without_windows` in `results.json`); a validation or test patient without windows stops the job (3 Dec).

## Job IDs

```
<round>_<model>_<run>_r<repeat>_f<fold>_s<seed>_<arm>
scr_eegnet_C_r0_f3_s0_pre          screening, EEGNet, run C, pretrained arm
conf_labram_C_r2_f1_s4_scratch     confirmation, foundation model, from scratch
l0_microstates_lr_B_r1_f2          Level 0: no seed, no arm
s1_eegnet_s3                       stage 1 checkpoint, saved as NS_CKPT/s1_eegnet_s3.pt
```

`round`: `scr`, `conf`, `l0`, `s1`, `t4`. `run`: `A`, `B`, `C`. `arm`: `scratch`, `pre`, and for the foundation model in screening only `rand` (random initialisation, 3 Dec). For the foundation model, `scratch` means fine-tuning the published weights directly.

## Results of one job

```
NS_RESULTS/<job_id>/
  results.json          settings, seeds, commit, GPU, driver, CUDA, torch, minutes   (may be summarised in git)
  fold_metrics.csv      one row per fold and model: auc, bal_acc, sens_at_90spec ... (aggregate: may go in git)
  oof_predictions.csv   one row per patient: pid, test (T1 / T2 / T3), label (int: 1 = epilepsy, 0 = not; 3 Dec), prob (all clean minutes),
                        prob_1m, prob_2m, prob_5m, prob_10m (score from the first 1 / 2 / 5 / 10 clean minutes only)
                        (NEVER in git: encrypted Drive archive only)
  log.txt
  progress.pt           resume point                                                 (never in git)
```

Every T1 job also predicts the T2 and T3 held-out patients (they are never used for any choice), so the final tests need no retraining. T4 is predicted only by the 10-channel jobs at the end (round `t4`).

**Shared pool of units (29 Nov).** The last 8-10 confirmation units are in a pool. Before starting a pool unit, a PC writes `PCn/units/claims.md` (one line: unit, PC, time), commits, `git pull --rebase`, pushes, then checks every PC's `claims.md`: if another PC claimed the same unit earlier, it drops the claim and takes the next one. A claimed unit belongs to that PC for all its levels (rule 11).

A finished job is never overwritten. A rerun gets a new ID with suffix `_rerun1`.
