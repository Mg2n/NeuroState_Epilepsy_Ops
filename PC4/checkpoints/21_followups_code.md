# Checkpoint: PC4 / 21_followups_code.md

Status: DONE
Date and time: 2026-12-09 14:05, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **code at `c5a4fbb`** (`c5a4fbb1d764e16ac3816c7ff606fd730fec710f`, branch `claude/zealous-hawking-8ht0u0`, pushed), on top of `01781ba`. **This is the commit for PC1/24, PC3/08 and PC4/22.**

Ops repo commit at start: `7470347`

**No score. No real data read.** Everything was run on fake data and planted folders only. No real job folder, checkpoint or prediction was opened.

## What was done
- **Dependencies:** PC4/19 is DONE; `shared/DECISIONS.md` has both 9 Dec entries (hybrid vs LaBraM follow-up; seizure detection with microstates).

### Step 1: are the trained weights kept? **Yes. Part 2 (comparison 4) is possible; Holm over 4.**
In the code at `62a949d`:
- `run_job.py:392` gives every job a `Progress(out / "progress.pt")` inside its own results folder.
- `train.py:430-470` (`fit`): after **every** epoch, including the last one, `progress.pt` is saved with an entry `best` = `{"model": state dict, "attn": attention-pool state dict}`. That is the best-validation-epoch state. The final save has `st.done = True`.
- Before predicting, `fit` loads `best` back. So `best` holds exactly the weights that made the job's `oof_predictions.csv` / `val_predictions.csv`.
- Nothing deletes the file: `run_job` never calls `Progress.clear()`. PC1/21 and PC3/07 left `progress.pt*` out of their **archives** only, so the files are still in their `NS_RESULTS` folders.
- `progress.pt.prev` is one epoch older and is never used.
- **Read `progress.pt` only.** The ablation script refuses a job if `progress.pt` is missing, the job is not done, or `best` is missing. It also refuses if the reloaded model does not reproduce the job's own predictions. If any of the 75 jobs is refused, comparison 4 is "not possible" and Holm is over 3, as decided.

### Changed and new code, per file (`experiments/epilepsy/`)
- **`jobs.py`**:
  - new `S1_EXPLORE_MODELS = ("labram_ms",)`;
  - `_RE_S1` accepts `s1_labram_ms_s<k>`;
  - `STAGE1_MODEL` is unchanged, so the Study 2 `pre` arm still starts from `s1_labram_s<k>`.
- **`stage1.py`**:
  - `make_model("labram_ms")`: published LaBraM weights plus a fresh microstate branch, through `foundation.build_labram_ms`, with the study template.
  - `fit_stage1`: the head-only phase also trains `train._new_params(model)`, which is only labram_ms's microstate branch. It is empty for every other model, as the stage 1 byte check below confirms.
  - `run_s1_job`: an `s1_labram_ms` job scores nothing (PC1/24). It computes no TUSZ dev or eval score and writes no `s1_metrics.csv`; it writes `scores = {}` and logs that. The only number it computes is the per-epoch dev window AUC that early stopping needs, as for every stage 1 job.
- **`stage1_eval_predictions.py`** (new, step 5):
  - `--ckpt <s1_<model>_s<k>.pt> --sha256 <expected> --out-root <folder> [--data] [--device]`;
  - writes a new folder `s1_<model>_s<k>_tusz_eval/` with `window_predictions.csv` (pid, window, start_s, label, prob) and `predictions.json` (checkpoint SHA-256, model, seed, split lock, counts, commit, machine);
  - refuses an existing folder, a name that does not match the checkpoint, or a wrong SHA-256;
  - computes and prints no metric (`best_dev_auc` is left out of the record).
- **`ablation_msoff.py`** (new, step 3; PC1 runs it for seeds 0-1, PC3 for seeds 2-4, on their own Study 1 jobs):
  - `--results <NS_RESULTS> --jobs jobs.csv --machine PC1 --out-root <new folder> [--data] [--device]`, or `--job <id>`.
  - It first checks that the model code is `62a949d`'s: SHA-256 after CRLF -> LF of `models/hybrid.py`, `eegnet.py`, `pooling.py`, `models/__init__.py`, `experiments/models.py` and `train.py`.
  - It rebuilds the hybrid and loads `best` (maps included), then runs a self-check: the largest difference from the job's own predictions must be at most 1e-4.
  - It predicts the same patients with the microstate input set to zero (`MsOff`). The 4 correlation traces are then exactly 0; the EEG branch, head and attention pool are unchanged.
  - Output: `<job id>_msoff/` with `oof_predictions.csv`, `val_predictions.csv` and `msoff.json` (source job, machine, commit, `progress.pt` SHA-256, self-check difference, model code hashes).
  - No metric.
- **`cost_table.py`** (new): hybrid and LaBraM with the attention pool. It records parameters, file size (`torch.save`), and CPU / GPU median seconds to score 210 random windows (one 14-minute recording), with one warm-up run. It reads no labels.
- **`hybrid_vs_labram.py`** (new, step 2). Every output is labelled "Exploratory, added after unblinding (DECISIONS 9 Dec)".
  - **Gather:** `final_analysis.gather`, which refuses any merge problem, exploratory folder or job, Study 2 job, T4 row, or job not at `62a949d`. On top of that:
    - all 75 jobs of `hybrid` B `pre` and of `labram` A `pre`;
    - `hybrid` B `pre` only from PC1 (seeds 0-1) and PC3 (seeds 2-4): **PC2's exploratory reruns are refused**;
    - `--ablation`: all 75 `_msoff` folders or none. Each must match its job (id, machine, commit, patients and labels) and must have been written on the job's machine (rule 11).
  - **`--scores`:**
    - comparisons 1-4 on T1, with the Study 1 method (seeds averaged per fold, corrected resampled t-test, paired patient bootstrap) and Holm on `corrected_p` over 4, or 3 without ablation;
    - comparison 1 is `merge.run_comparison` itself;
    - "+ side variables" = 0.5 x model ensemble + 0.5 x side-variable probability of the same run, repeat, fold and patient.
  - **Descriptive tables:**
    - T1 AUC with CI of every version and of the two-model average; T1 rows (`final_analysis.t1_row`);
    - T2 / T3 side by side;
    - agreement per repeat: Pearson r of the two models' patient probabilities, and who is flagged at each model's validation threshold, per label;
    - the cost csv.
  - Without `--scores`: `gather_report.md` / `.json` only.
- **`seizure_followup.py`** (new, step 6). Every output carries the same label.
  - **Input:** the 20 folders `s1_{eegnet,hybrid,labram,labram_ms}_s{0..4}_tusz_eval`, found directly or one level down. Refused unless each is there exactly once, all have identical windows (pid, window, start_s, label), and all come from one split lock.
  - **Comparisons:** hybrid - eegnet and labram_ms - labram, Holm over 2. Window AUC per seed; a model's score is the mean over its 5 seeds. Paired patient bootstrap: TUSZ eval patients resampled, stratified on whether a patient has seizures, 2000 resamples, seed 12345, two-sided p.
  - **Descriptive:**
    - event sensitivity and FA/24h at 0.5 (8 s minimum, any overlap, no merging, per patient and summed);
    - FA/24h at matched sensitivity and sensitivity at matched FA/24h, with targets from the without-microstates model's mean at 0.5, on a threshold scan from 0.99 to 0.01.
  - Without `--scores`: gather report only.

### Step 7: tests and checks
- **New tests: 56, all pass.**
  - **`test_followup_jobs.py` (16):**
    - `s1_labram_ms_s<k>` IDs; the pre arm still starts from `s1_labram`;
    - the labram_ms head phase trains the microstate branch and head but not the backbone;
    - an `s1_labram_ms` job writes no scores (fake package);
    - eval predictions equal `stage1.window_probs`, and the refusals;
    - `MsOff` equals the hybrid with x_ms = 0, checked by hand;
    - ablation on a real 1-epoch hybrid job (fake package, planted template): weights in `progress.pt`, self-check, refusals;
    - the cost table: parameters 8,370 and 5,820,338 as in PC1/11.
  - **`test_hybrid_vs_labram.py` (24):** planted Study 1 folders with hand-set fold AUCs and seed offsets.
    - All 4 comparisons are checked against hand values (difference, t, p, bootstrap, folds better / worse), and Holm over 4 and over 3.
    - Comparison 1 equals `merge.run_comparison`.
    - T1 table against a hand Mann-Whitney (including the fused and two-model-average versions); T2 / T3 shares; agreement (Pearson r and flags) by hand.
    - Refusals: PC2 hybrid, explore folder, Study 2 job, T4 row, wrong jobs list, and 5 ablation problems.
  - **`test_seizure_followup.py` (16):**
    - window AUC against sklearn; the bootstrap CI and p against a hand resampling loop; Holm over 2;
    - event counts against an independent counter, plus one hand-written case;
    - matched scans against a hand scan;
    - refusals (missing, duplicate, other windows, other lock, wrong model).
  - The hand check found one thing to fix: a bootstrap difference that is 0 in theory could come out as 1e-17 noise. Differences are now rounded to 12 decimals, so such a 0 counts in both tails, as in `stats`.
- **Older test changed:** `test_labram_ms.py::test_study2_ids_rejected` no longer lists `s1_labram_ms_s0` as invalid, because it has been valid since 9 Dec.
- **Whole suite:** 579 passed, 8 skipped, 4 failed (the known cbramod cuDNN failures). Pytest temp folders are on C:.
- **Byte-identity:** a planted world (265 Study 1 jobs plus Study 2 folders, 210 Study 2 jobs, the exploratory pair world, the fake package). The tools were run from the `01781ba` tree (`git archive`) and from the new code: **34 / 34 files byte-identical.**
  - `final_analysis --scores`: 8 files;
  - `merge --scores` with the choice: 5; completeness merge: 2; `choice`: 4;
  - `study2_analysis --scores`: 9;
  - `explore_eegnet --scores`: 5;
  - **stage 1** for `eegnet`, `hybrid` and `labram` (CPU, 2 epochs; labram with its head phase): status, history, scores and a hash of the checkpoint weights, in 1 summary file. Identical, so the other stage 1 models train exactly as before.

## For the next prompts
- **PC1/24 and PC3/08**, at `c5a4fbb`:
  - run `ablation_msoff.py` on their own `hybrid` B `pre` Study 1 jobs: PC1 seeds 0-1 (30), PC3 seeds 2-4 (45);
  - PC1 trains `s1_labram_ms_s0..4`;
  - run `stage1_eval_predictions.py` for the 20 checkpoints;
  - send the `_msoff` and `_tusz_eval` folders.
- **PC4/22:**
  - `cost_table.py` on PC4;
  - `hybrid_vs_labram.py --scores` with `--ablation` (and `--side-variables`, `--cost`);
  - `seizure_followup.py --scores`.

## Privacy and password
- No patient ID or real data in this checkpoint. No archive was handled in this prompt; the team password was not used.
