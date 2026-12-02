# Checkpoint: PC3 / 02_download_and_timing.md

Status: DONE
Date and time: 2026-12-03 22:30 (local)
Machine: PC3 (RTX 3060 Ti 8 GB)
Who ran it: Mohammed, via Claude Code
NeuroState_V2 commit used: 92e2d5e (branch claude/zealous-hawking-8ht0u0); run A timing cases on 7c088e0
Ops repo commit at start: c0127db

## What was done
- Pushed PC3's code to NeuroState_V2 (write access now granted): the four PC3/01 commits, rebased onto PC2's, PC4's and PC5's code, plus five new commits (below).
- Installed `requirements_models.txt` (`--no-deps`) and `level0/requirements_level0.txt`; `requirements_foundation.txt` has no packages. torch 2.14.1+cu130 and numpy 2.5.5 unchanged.
- Step 2a: arm `rand` accepted for `labram` / `cbramod` in the `scr` round only and refused elsewhere; added to screening job lists; `cfg["amp"]` is False for every model.
- Found and fixed four integration problems in PC3's own files: PC4's code reads PC3's `Job` / `Assembly` / `PatientSet` like its stand-in's dicts; the runner sent PC2's `train.make_cfg` an unknown key (`n_chans`), so every real job would have failed; `fold_maps` couldn't read PC4's `(maps, gev, pids)` return value; 3 patients with no windows file made every run B / C job fail.
- Checked all 19 archive parts against PC1/07; the PC3 user unpacked both sets (typed the password; Claude never saw it); `package.py --verify` passed; `NS_DATA` made read-only.
- Drive for desktop: no backup folders.
- Timing on real data: 24 cases (5 deep models x runs A / C, reading matrix A / B / C x 3 modes, side by side 1-3, LaBraM) plus LaBraM GPU-only. Table in `PC3/units/timing.md`.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Data package (unpacked, read-only) | `E:\NeuroState_Workspace\epilepsy\data` | 5,167 files, 46,620,451,346 bytes | MANIFEST `db91187f7ddf`, PACKAGE_INFO `ba31768512af` |
| LaBraM weights | `E:\NeuroState_Workspace\epilepsy\foundation_weights\labram-base.pth` | 96,612,769 bytes | `7c50583826af` (= PC5's pinned hash) |
| Timing results (speeds and memory only) | `E:\NeuroState_Workspace\epilepsy\timing\` | 25 JSON + `unit_hours.json` | local, not in git |
| Timing table | `PC3/units/timing.md` | 1 | in this commit |

## Numbers that matter
From `PC3/units/timing.md` (files in `NS_WORKSPACE\epilepsy\timing\`):
- Every deep model is **reading-limited on this hard disk**: warm epochs reach 7-44% of the GPU-only speed. Run C, memory map, warm: eegnet 1,642, deep4 999, shallow 1,746, hybrid 835, seqcnn 1,684 windows/s (GPU only 2,278-22,315).
- Run C epoch (118,978 windows): 1.1-2.4 min warm, 1.9-2.7 min cold. Run A epoch (8,642 windows): 0.1-0.4 min.
- Reading (EEGNet, cold / warm): preload works for runs A and B (2.6-6x faster); run C doesn't fit the RAM budget (7.54 GB), and the memory map is best there; `file` mode helps A / B warm but not C.
- Side by side, EEGNet run C: 1 / 2 / 3 jobs = 1,280 / 2,530 / 2,782 windows/s (1.0 / 2.0 / 2.2x); 3 jobs use about 14 GB of 15.9 GB RAM. 2 is the safe number.
- Microstate maps (PC4's fitter): run A 59 s, run C 440 s per fold and run.
- LaBraM, 32-bit, batch 64: fits in 8 GB (1.6-1.8 GB; batch 256 = 5.2 GB); 829 windows/s GPU-only, so GPU-bound in a job.
- **Hours per confirmation unit** (30 small-model jobs + 6 LaBraM jobs + maps): 10.1 / 15.1 / 22.5 h at 15 / 25 / 40 epochs one job at a time; 6.3 / 9.4 / 14.0 h with 2 small-model jobs side by side.
- Package: runs B and C now train on 710 and 1,859 patients (3 tusz_y patients without windows dropped from fit and counted in `results.json`); run A 135.
- Archive check: 19/19 parts match PC1/07, 39,802,885,048 bytes, 542 s (about 75 MB/s from Drive's local cache on E:).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit and on every NeuroState_V2 commit | passed (only `PC3/` text files; pattern prints nothing) |
| Tests (`pytest experiments/epilepsy/tests`, NeuroState_V2 `92e2d5e`) | 247 passed, 2 skipped, 5 failed: all 5 in PC4's tests (see Problems) |
| End-to-end runner with PC2's real `train.fit`, fake package, 1 epoch | eegnet, deep4, shallow, hybrid, seqcnn: all `status: done` |
| Archive parts vs PC1/07 SHA-256 | 19/19 OK |
| `package.py --verify E:\NeuroState_Workspace\epilepsy\data` | `verify OK: 5166 files match MANIFEST.sha256` |
| MANIFEST / PACKAGE_INFO vs PC1 checkpoint 06 | `db91187f...6384` and `ba31768512af...` match |
| `NS_DATA` read-only | 5,167 / 5,167 files read-only; a write is refused |
| Drive for desktop backup folders | none: `roots` table of its settings is empty; the PC3 user confirmed *My computer* lists nothing |
| torch / numpy after installs | 2.14.1+cu130 / 2.5.5 (unchanged; `pip freeze` diff = the 7 new packages only) |

## Code pushed to NeuroState_V2
- `1ce4c20` scoring.py and stats.py (PC3/01, rebased)
- `23fb370` jobs.py and progress.py (PC3/01, rebased)
- `f18d70f` run_job.py runner (PC3/01, rebased)
- `84ac0af` PatientSet read_mode 'file' (PC3/01, rebased)
- `338fa5c` Job, Assembly and PatientSet read like PC4's stand-in (`job["model"]`, `.items()`, `label_str`)
- `ec87db7` arm `rand` for labram / cbramod in `scr` only; amp off for every model (step 2a)
- `f4724ed` `scoring.bootstrap_ci` returns `(lo, hi)` from `stats.bootstrap_ci` (as PC4's dataset detector expects)
- `7c088e0` runner works with PC2's `train.fit` (no `n_chans` in cfg) and PC4's map fitter (tuple)
- `92e2d5e` fit patients without a windows file are dropped and counted; a val or test patient without windows stops the job

## Transferred (shared Drive, `shared/TRANSFER.md`)
Received: `package_core_2026-12-01.7z.001-.011` and `package_stage1_2026-12-01.7z.001-.008` from `NeuroState_Transfer/package/` (Drive for desktop, streaming, folder *Available offline*; `NS_TRANSFER` = `G:\.shortcut-targets-by-id\<folder id>\NeuroState_Transfer`). Every part matched the SHA-256 list in PC1/07. Unpacked by the PC3 user on 3 Dec (core: 4,536 files, 26,275,535,374 bytes; stage 1: 631 files, 20,344,915,972 bytes; both "Everything is Ok"). Verified as above.

## Problems and deviations
- **Archive parts not deleted.** Step 5 says to delete the local parts. On PC3 they are in the Drive-streamed folder, so deleting them there would delete them from the shared Drive for everyone. Instead the PC3 user is asked to turn off *Available offline* for the folder (not done yet when this was written), which frees the 38 GB local copy in Drive's cache (`E:\NeuroState_Workspace\transfer_cache`) without touching Drive.
- **Pushing PC3's code as-is would have broken PC4's code** on the shared branch (`level0/common.py: job_api()` switches to PC3's `jobs.py` as soon as it exists). With the PC3 user's OK, compatibility was added in PC3's own files only (`338fa5c`, `f4724ed`). Two problems remain on PC4's side (its files, not changed here):
  - `checks/side_variables.py` builds the job ID `l0_side_<run>_r<r>_f<f>`; `side` is not a Level 0 model, so PC3's parser refuses it (1 test). Suggested fix: assemble with a real Level 0 ID (e.g. `l0_spectral_lr_<run>_...`; the patient sets are the same).
  - PC4's fake test package has no `splits/LOCK.sha256`; PC3's runner refuses any job without a lock (rule 7), so 4 of PC4's tests fail. The real package has its lock; real runs are unaffected.
- **3 tusz_y patients with no windows file** (PC1 checkpoint 06: "3 tusz_y patients have no clean window at all") are in the run B / C extras. Every run B / C job failed on them. `92e2d5e` drops them from the fit set and records `fit_without_windows` (3) in `results.json`; see question 1.
- **LaBraM was not timed through `train.fit`**: PC2's wiring (PC2/02 step 2a) isn't on the branch. Measured through PC5's wrapper directly, 32-bit; the first harness numbers (107-215 w/s) read one window at a time and are not used. GPU-only 829 w/s is used.
- **NVIDIA sysmem fallback**: rule 19 asks for *Prefer No Sysmem Fallback*. The PC3 user was asked to check it; not confirmed when LaBraM was measured, so "batch 256 fits" holds only if fallback is off.
- **hybrid cold epoch**: map fitting reads every training window after the cache purge, so hybrid's first epoch is not cold; only its warm epoch is used.
- **Side-by-side test** used identical jobs (same seed and data), which share the file cache: an upper bound (see timing.md).
- The original fake package (`fake_data`) has no split lock; the timing harness was tried on the locked fake package from PC3/01 (`fake_pc3`).
- Local error logs of the first timing run name a file with a patient code; they stay in `NS_WORKSPACE` only and nothing from them is in this checkpoint.
- No SSD in this PC (C: 15.8 GB, D: 10.3 GB free; E: hard disk 745.8 GB free), so the "after the SSD" timing was not done.

## Questions for the director
1. **Patients without windows:** confirm that fit patients without a windows file (3 tusz_y, runs B / C) are dropped from training and counted (as `92e2d5e` does), and that a validation or test patient without windows stops the job. Should `INTERFACES.md` say so?
2. **PC4's two remaining test failures** (`l0_side_*` job ID; fixture without `LOCK.sha256`): please pass them to PC4 (its files).
3. **SSD:** every model is reading-limited here (7-44% of the GPU). With an SSD, would PC3 still take about 12 units, and how many side by side (2 measured safe on 15.9 GB RAM)?
4. **Interface note:** PC3's runner writes `label` in `oof_predictions.csv` as 0 / 1; PC4's Level 0 writes the `labels.csv` text (`epilepsy` ...). PC4's merge needs one convention.

## Next
No PC3 prompt released after 02. Waiting for: the SSD decision / hardware; the director's answers above; PC2's foundation-model wiring (to time LaBraM through `train.fit`).
