# Checkpoint: PC3 / 01_scoring_and_runner.md

Status: PARTIAL
Date and time: 2026-12-01 10:05 (local)
Machine: PC3 (NVIDIA GeForce RTX 3060 Ti, 8 GB)
Who ran it: Mohammed, via Claude Code
NeuroState_V2 commit used: 07c5c3a (branch claude/zealous-hawking-8ht0u0, on top of origin's 15e4510). **Committed locally, not pushed.**
Ops repo commit at start: 1a84c2e

**Why PARTIAL:** only the push. Everything in *Done when* is met: all 135 tests pass, and `run_job.py` ran a fake job end to end with the stub and wrote a complete results folder. The push to NeuroState_V2 was refused (HTTP 403: `Permission to Mohammed-T-AlQarni/NeuroState_V2.git denied to MohammedAAlasad`). The four commits stay local. The PC3 user will run `git push` once access is given; nothing needs rerunning.

## What was done
- Read `PC4/checkpoints/01` (stand-in calls) and `PC2/checkpoints/01` (`windows_at`, `predict_patients(..., first_minutes=...)`). Neither PC's code is on NeuroState_V2 yet, so I matched their calls as described in those checkpoints. Reused `summarize_main.corrected_t` and its bootstrap settings (2,000 resamples, seed 12345, stratified); the tests check against `summarize_main.boot_auc` and `improve_analysis.paired` (the functions `confirmation.py` uses).
- `scoring.py`: `patient_metrics` (auc, bal_acc at 0.5, sens_at_90spec from the ROC curve, brier, ece with 10 equal-width bins, n_pos, n_neg); `threshold_at_specificity` (the lowest threshold with specificity >= 0.90 on validation patients; flag = score >= threshold); `flagged_share` for T2 / T3; seizure events (merge windows into events, any-overlap event sensitivity, false alarms per 24 h of background; recordings split where `start_s` restarts).
- `stats.py`: `bootstrap_ci` (works with one column, or one column per repeat averaged as `boot_auc` does), `bootstrap_diff_ci` (paired), `corrected_ttest`, `paired_fold_diffs` (test/train ratio from the real fold sizes `n_test`, `n_train`), and a list of the preregistered comparisons.
- `jobs.py`: job IDs parsed and built exactly as in INTERFACES (`_rerun<n>` suffix allowed, ranges r 0-2 / f 0-4 / s 0-4, anything else rejected). Split-lock check against `splits/LOCK.sha256`; for the real package `LOCK.sha256` itself must match PC1's locked hash (`576f9795...`). `assemble(job, data)` returns fit / val / t1 / t2 / t3, with a second leak check after assembly. Also the memory-mapped `PatientSet`, microstate maps once per fold and run (cached), and `make_job_list` writing `jobs.csv`.
- **`PatientSet`, made for a hard disk (your note b).** Every member of the uncompressed `.npz` is memory-mapped directly (float16 on disk, float32 per call). `windows_at` sorts the requested windows and reads contiguous blocks, reading through gaps of up to `coalesce_gap` windows instead of seeking; it never reads one random window at a time. `iter_windows` and `preload` walk patients in file order. Two optional settings, both off by default:
  - **preload** (`--preload`): keeps the fit and validation windows of one job in RAM, as float16, if they fit in available RAM minus a safety margin of max(4 GB, 25% of RAM), and never more than 50% of RAM. Otherwise the job stays memory-mapped.
  - **`read_mode="file"`** (`--read-mode file` or `NS_READ_MODE`): reads each block with one buffered read of the same bytes instead of page faults. It goes through the same OS file cache.
  The defaults keep the interface: memory map, float16 on disk, float32 per batch.
- `progress.py`: `Progress.save(state)` / `load()`. RNG states (Python, NumPy, torch, CUDA) are added automatically. Each save goes to a temporary file with fsync, the previous point is kept as `.prev`, then the file is renamed into place. `load()` falls back to `.prev` if the main file is unreadable.
- `run_job.py`: `--job <id>` or `--jobs jobs.csv --machine PC3`.
  - Skips finished jobs (results.json with `status: done`, written last) and resumes unfinished ones. A `.running` lock with pid and host is ignored once its process is dead.
  - `--parallel k` runs jobs in separate processes; the foundation model always runs alone. `--pool` follows the claim procedure in `PCn/units/claims.md` (commit, `pull --rebase`, push; the earliest claim wins, the loser writes a `dropped` line), and first resumes pool units this PC already owns.
  - Refuses `l0_` (PC4), `s1_` (needs PC1's `stage1.py`) and `t4_` (waits for the T4 prompt) jobs. The pretrained arm requires `NS_CKPT/s1_<model>_s<seed>.pt`. Prints no metrics.
- Tests: `tests/test_scoring.py` (17 functions, 19 cases) and `tests/test_runner.py` (22 functions, 46 cases, incl. parametrised ones). The stub trainer and a stand-in map fitter are in `tests/_runner_stub.py` only.
- Measured disk reads and a fake training job on E: (a hard disk), from a cold cache (below).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `scoring.py` | NeuroState_V2 `experiments/epilepsy/` | 7,983 B, 168 lines | 4630da6f6099 |
| `stats.py` | same | 6,255 B, 125 lines | 3cdc43c814fc |
| `jobs.py` | same | 31,244 B, 689 lines | c1d38c876deb |
| `progress.py` | same | 3,025 B, 84 lines | 45820e2a2014 |
| `run_job.py` | same | 24,172 B, 538 lines | deaeb8ae208c |
| `tests/test_scoring.py` | same | 10,282 B | e1054de2b9a8 |
| `tests/test_runner.py` | same | 21,747 B | da0a4e199c61 |
| `tests/_runner_stub.py` | same | 3,270 B | ee4f3fd93766 |
| Demo results folder `scr_eegnet_C_r0_f4_s0_scratch` (fake package, stub) | `NS_RESULTS\fake_runs_07c5c3a\` (local, not in git) | 7 files | results.json 1d574dfa7b8d |
| Disk / job measurements `io_bench_v2.json` | `NS_RESULTS\pc3_io\` (local) | 8,950 B | b76d734f358c |
| Measurement script `pc3_io_bench.py` | `NS_WORKSPACE\tools\` (local, not in git) | 1 file | baff8448c7e9 |
| Locked fake package for the demo | `NS_WORKSPACE\epilepsy\fake_pc3` (local; `LOCK.sha256` written by `jobs.write_lock`, fake only) | 144 files in manifest | LOCK f08ecf8f1ab8 |

(Checksums of the .py files are of the committed blobs. 8 files, 2,354 lines added.)

## Numbers that matter

**Tests** (`python -m pytest experiments/epilepsy/tests -q`, at 07c5c3a): **135 passed, 0 failed** (209 s): 70 earlier tests + 65 new.

**Example `results.json`** of the fake demo job, shortened (nothing left out except `read_stats` details). No patient codes: a search found 0 `fake####` codes and 0 TUH-pattern matches.
```json
{"job_id": "scr_eegnet_C_r0_f4_s0_scratch", "status": "done", "round": "scr", "model": "eegnet", "level": 1,
 "run": "C", "repeat": 0, "fold": 4, "seed": 0, "arm": "scratch", "unit": "scr_r0_f4_s0",
 "seeds": {"fold_seed": 4, "net_seed": 4, "rule": "fold seed 100*r+f; network seed fold seed + 1000*k"},
 "cfg": {"pool": "mean", "max_epochs": 4, "lr": 0.1, "batch": 64, "draws": 8, "arm": "scratch", "init_ckpt": null,
         "seed": 4, "device": "cuda", "amp": false, "n_chans": 19},
 "train_module": "_runner_stub",
 "code": {"commit": "07c5c3a887c0a8038af8a22aa59484a3e54baac0", "branch": "claude/zealous-hawking-8ht0u0", "dirty": false},
 "machine": "PC3",
 "environment": {"python": "3.14.0", "platform": "Windows-10-10.0.19045-SP0", "hostname": "DESKTOP-ESHHK16",
                 "torch": "2.14.1+cu130", "cuda": "13.0", "cudnn": 92400, "gpu": "NVIDIA GeForce RTX 3060 Ti",
                 "driver": "616.56", "gpu_memory": "8192 MiB",
                 "libraries": {"numpy": "2.5.5", "pandas": "3.1.1", "scipy": "1.18.1", "scikit-learn": "1.9.1"}},
 "split_lock_sha256": "f08ecf8f...", "package": {"package_info_sha256": "bb21f140...", "manifest_sha256": "d255f3c2...", "fake": true},
 "counts": {"fit": {"n": 37, "n_epilepsy": 18, "n_other": 19}, "val": {"n": 3, ...}, "t1": {"n": 4, ...},
            "t2": {"n": 4, ...}, "t3": {"n": 2, ...}},
 "threshold_val90": 0.4718, "preload": false, "read_mode": "mmap", "coalesce_gap": 8, "read_stats": {...},
 "started": "2026-12-01T09:58:36", "finished": "2026-12-01T09:58:40", "minutes": 0.067, "fit_minutes": 0.042, "resumed": false}
```
The folder holds `results.json`, `fold_metrics.csv` (60 rows: val / T1 with metrics, T2 / T3 with flagged shares, each for `prob` and `prob_1m` ... `prob_10m`), `oof_predictions.csv` (T1 4, T2 4, T3 2 rows; columns `pid, test, label, prob, prob_1m, prob_2m, prob_5m, prob_10m`), `val_predictions.csv`, `log.txt`, `progress.pt`, `progress.pt.prev`. Running the same command again printed "already finished, skipped" and left `results.json` unchanged (same modification time).

**Disk and loading on E:** (Seagate ST2000DM008 HDD), from `io_bench_v2.json`, 2026-12-01 08:25. RAM 15.9 GB, 4.9 GB available at the start. Each case started from a cold cache: every file opened once with `FILE_FLAG_NO_BUFFERING`, which empties it from the Windows cache. Checked first: a 512 MB file read at 2,304 MB/s from cache and at 139 MB/s after the purge. Single runs, so expect noise.

GPU only (same EEGNet step, batch 64, no reading): **12,627 windows/s**.

*Scaled package* (300 synthetic patients, 210 windows each = M 14 minutes, same `.npz` format, 2.28 GB):

| Disk read, cold | Through the memory map | Buffered file reads |
|---|---|---|
| Sequential, whole patients in file order | 73.8 MB/s (3,980 windows/s) | 38.1 MB/s (2,055 windows/s) |
| Random single 4-s windows | 2.33 MB/s (126 windows/s) | 2.28 MB/s (123 windows/s) |

| Fake training job (64 random windows per patient per epoch, shuffled patients) | Epoch 1 (cold) windows/s | Epoch 2 windows/s | Windows read per window used |
|---|---|---|---|
| mmap, gap 0 | 421 | 1,086 | 1.00 |
| mmap, gap 8 (**default for mmap**) | 705 | 1,327 | 2.82 |
| mmap, gap 64 | 707 | 1,315 | 3.21 |
| file, gap 0 | 721 | 1,295 | 1.00 |
| file, gap 8 | 683 | 2,250 | 2.82 |
| file, gap 64 (**default for file mode**) | 601 | 4,024 | 3.21 |
| one window at a time (60 patients): mmap / file | 454 / 433 | - | 1.00 |
| preload (1.142 GB in RAM, loaded in 30.0 s = 38.9 MB/s) | 8,598 | 9,362 | - |

Preload over 2 epochs, loading included: 1,120 windows/s. The default budget gave 0 GB at that moment (4.9 GB free minus the 4 GB margin, with Chrome, Discord and VS Code open), so this case used an explicit budget of free RAM minus 2 GB (2.87 GB).

*Fake package* (50 patients, 2,204 windows, ~136 MB, all close together on the disk): sequential 78.3 MB/s via mmap, 128.6 MB/s via file; random single windows 1,760 / 4,103 windows/s. Fake job: epoch 1 cold 1,785-2,404 windows/s, epoch 2 8,356-9,036 for every setting; preloaded 7,685-7,921. The package is too small to show disk effects; the scaled package is the meaningful one.

What this means (estimates):
- From a cold cache, a job on this disk runs at about 700 windows/s, about 5% of the GPU's speed. Reading through gaps (gap 8+) is 1.7x faster than gap 0 in mmap mode. Reading one window at a time is the slowest pattern (about 450 windows/s).
- If a job's windows stay in RAM, it becomes GPU-bound (about 9,000 windows/s). That's possible for run A (about 135 fit patients, about 0.55 GB of `x`), and perhaps run B (about 713, about 2.9 GB) with the browser closed. It isn't possible for run C (about 1,860 patients, about 7.6 GB of `x`; plus 7.6 GB of `x_ms` for the hybrids), which exceeds this PC's free RAM. So **run C on PC3 will be disk-bound every epoch**, and parallel jobs would compete for the same disk.
- An earlier measurement run (`io_bench.json`, v1) is **superseded**. Its cache purge didn't take while older memory maps were open, and its preload never ran (budget 0). Its numbers are not used.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC3/` text files staged; patient-code pattern search printed nothing; no per-patient table |
| Privacy check on the 4 NeuroState_V2 commits | passed: 8 code / test files only, no data file types; patient-code pattern printed nothing (the only `fake0` string is a test asserting that no fake codes appear in results) |
| Tests | 135 passed, 0 failed |
| Metrics on hand-made examples (perfect, uninformative, inverted, known sens at 90% spec = 0.2 with threshold 0.85, ECE, Brier vs sklearn) | passed |
| Bootstrap vs `summarize_main.boot_auc` (1 and 3 repeats: same 2,000 samples, same interval); corrected t vs `summarize_main.corrected_t`; `paired_fold_diffs` vs `improve_analysis.paired` | passed (identical) |
| Job IDs: 3,150 generated IDs round-trip; 8 valid examples; 17 invalid ones rejected | passed |
| Assembly runs A, B, C x 5 folds on the fake package: right counts, no T1 / T2 / T3 patient in fit or val, no val patient in fit | passed |
| Leak injected into `run_B_extra.csv` → `LockError`; same leak re-locked → `LeakError` from the assembly check; unlisted split file, missing lock, real package with a non-locked `LOCK.sha256` | all caught |
| `PatientSet` = `np.load` values (both bands, random order with repeats, both read modes, gaps 0 / 3 / 64); first-minutes views; preload equal and refused over budget | passed |
| Crash after epoch 2 (process killed) then resume = uninterrupted run, exactly equal `oof_predictions.csv` | passed |
| Finished job skipped, not rewritten (test and demo) | passed |
| `--parallel 2`: predictions byte-identical to a serial run; `l0_` job refused | passed |
| Microstate maps fitted once per fold and run, on exactly the fit patients | passed (stand-in fitter) |
| Pool claims with a racing second PC (local bare repo): earliest claim wins, the loser drops and takes the next unit | passed |
| Anything written to C: | nothing of note: about 3 MB of Claude Code session files and a VS Code language-server temp folder; caches and temp went to E:. C: free 18.86 GB after the pip purge, 18.23 GB now (the drop comes from other programs) |

## Code pushed to NeuroState_V2
**Not pushed (HTTP 403).** Local commits on `claude/zealous-hawking-8ht0u0`, 4 ahead of origin `15e4510`:
- `52dafff` epilepsy: scoring.py and stats.py (patient metrics, 90% specificity threshold, seizure events, bootstrap, corrected t-test) with tests (PC3/01)
- `44e8b91` epilepsy: jobs.py (job IDs, split lock, assembly, memory-mapped PatientSet with contiguous reads and optional RAM preload, job lists) and progress.py (atomic resume points) (PC3/01)
- `031f212` epilepsy: run_job.py job runner (skip/resume, parallel jobs, pool claims, results folder) and runner tests with a stub trainer (PC3/01)
- `07c5c3a` epilepsy: PatientSet read_mode 'file' (buffered block reads, faster on a cold hard disk), measured default coalesce gaps, --read-mode in run_job (PC3/01)

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Differences from PC4's stand-in (for `level0/common.py: job_api()`)
- `parse_job_id(text)` returns a frozen `Job` (`round, model, run, repeat, fold, seed, arm, rerun`, plus `id`, `fold_seed`, `net_seed`, `unit`, `level`). Level 0 IDs give `seed = arm = None`.
- `assemble(job, data)` takes a job or job ID, and a package folder or `jobs.Package`. It returns an `Assembly` with attributes `.fit .val .t1 .t2 .t3`, which also works as `a["fit"]`, plus `.counts()` and `.lock_sha`. T3 = `t3_heldout` + the `t3_tuep` patients of this T1 fold (as PC4 chose).
- Lock and leak failures raise `jobs.LockError` / `jobs.LeakError` (exceptions, not `SystemExit`).
- `PatientSet.labels` is a NumPy int array (1 = epilepsy). Extras: `.label(pid)`, `.n_windows(pid)`, `.start_s(pid)`, `.clip_frac(pid)`, `.windows_at(...)`, `.first_minutes(m)`, `.subset(pids)`, `.iter_windows(...)`.
- `patient_metrics` also returns `ece`. `bootstrap_ci` returns a dict: `metric, point, lo, hi, n, seed, stratified, n_valid, samples` (`samples` is the array of 2,000 values: drop it before writing JSON).
- `oof_predictions.csv`: `label` is 1 / 0, `test` is `T1` / `T2` / `T3`. Validation predictions go to `val_predictions.csv` with `test = val`.
- Maps: `jobs.fold_maps(job, fit_set, fitter)` calls `fitter(fit_set, fold_seed)`, which should return a K x C array (Koenig-matched A-D). It looks for PC4's function under `level0.microstate_lr.fit_fold_maps` (or `fit_maps_for_patients`, `fit_maps`) and caches the result as `NS_RESULTS/maps/maps_<run>_r<r>_f<f>_<windows folder>.npy`. PC4: please export one of these names with that signature, or tell me yours.

## Problems and deviations
- **Push refused** (403), see above.
- **Your message was cut off** after "a fake training job's windows/s with memory". I read it as "with memory mapping vs preload" and measured both, plus the file read mode and coalescing gaps.
- **Two additions to `PatientSet`, beyond the interface, both off by default:** `preload` (asked for in your note) and `read_mode="file"`. File mode reads the same bytes with one buffered read per contiguous block. It came from the measurement: cold page faults on the memory map were the slow part in the first run. The measured speed difference is small for cold epochs and large for warm ones (gap 64: 4,024 against 1,315 windows/s). No shared file or interface was changed; see question 2.
- **The first measurement run was invalid** (cache not purged, preload never ran) and was redone. Both files are kept; only v2 is used.
- **Things the runner can't do yet:** stage 1 (`s1_`) jobs need PC1's `stage1.py`. PC3 trains stage 1 seeds 1-4 of the small models in phase 2, so the runner will need it before then. T4 jobs wait for the T4 prompt. Late fusion has no job ID (PC4's merge).
- `jobs.csv` columns: I don't have section 8 of the GPU split v2 document. I used `priority, job_id, unit, round, level, model, run, repeat, fold, seed, arm, fold_seed, net_seed, machine`. The assignment file is a CSV `unit, machine` (machine `pool` = shared pool); its row order is the priority.
- `fold_metrics.csv` is written by every job, as INTERFACES says, but never printed or logged (rule 14a). For confirmation jobs, nobody should open it until every unit is done.
- The fake package has no `splits/LOCK.sha256`. `jobs.write_lock()` writes one for fake packages only (refused when `PACKAGE_INFO.json` doesn't say `fake: true`).
- Removed my own synthetic test package (2.28 GB in `NS_WORKSPACE\tmp\io_pkg`) after the measurements.

## Questions for the director
1. **SSD for PC3.** On this hard disk, a run C job reads at about 600-700 windows/s per epoch, against 12,627 for the GPU alone, and can't be held in RAM (about 7.6 GB of `x` against about 5 GB free). Run A, and perhaps B, can be preloaded or cached. I now recommend option (a) from checkpoint 00: an SSD of at least 120 GB for the package before phase 2. Otherwise, consider giving PC3 units without run C, or no side-by-side jobs on PC3. The phase 1 timing test on real data will confirm.
2. **Accept the two optional `PatientSet` settings** (`preload`, `read_mode="file"`, plus `NS_READ_MODE` / `NS_COALESCE_GAP`) as interface additions? Defaults are unchanged (memory map). Results are identical in all modes (tested); `results.json` records the mode used.
3. **Seizure event scoring settings:** threshold 0.5, minimum event 8 s (2 windows), no merging of nearby events, any-overlap. Confirm or change before stage 1 seed 0 is scored on TUSZ eval.
4. **Seeds:** network seed = fold seed + 1000 x k (rule 13 read as an offset on the fold seed); stage 1 network seed = 1000 x k. Pretrained arm of seed k loads `s1_<model>_s<k>.pt` (screening: seed 0). Confirm.
5. **Stage 1 jobs on PC3** (seeds 1-4 of the small models, phase 2): should `run_job.py` call PC1's `stage1.py` for `s1_` IDs? Then PC1 needs to name its fit function and data access (TUSZ `seizure/` windows).
6. **Preload safety margin:** max(4 GB, 25% of RAM), and at most 50% of RAM. On PC3 that leaves about 1 GB with the browser open. Keep, or should PC3's user close other programs during training?
7. `jobs.csv` columns and the assignment file format above: OK, or do you want section 8's exact columns?

## Next
- PC3 user: `git push` in `NS_CODE` once `MohammedAAlasad` has write access to NeuroState_V2 (4 commits, no rerun needed); record the pushed hashes.
- PC3 waits for the director's answers, the next prompt (phase 1 timing test), and the `NeuroState_Transfer` folder shared with this account.
