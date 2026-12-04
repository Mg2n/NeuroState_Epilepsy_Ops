# Checkpoint: PC4 / 02_merge_code.md

Status: DONE
Date and time: 2026-12-04 13:30, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: `1f44b4a` (branch `claude/zealous-hawking-8ht0u0`)
Ops repo commit at start: `5abd86a`

## What was done
- Step 1: dependencies checked (PC2 `train.py`, `models/`; PC3 `run_job.py`, `jobs.py`, `scoring.py`; PC1 `stage1.py` all on the branch, tip `9861ca5`). No PC4 commits were left from 01. `requirements_level0.txt` moved to `experiments/epilepsy/` (`lightgbm==4.7.0`). PC2's `requirements_models.txt` was installed into the workspace venv with `--no-deps`, as the file says (prompt 00 asked for it once it existed). Six packages were added; torch and numpy are unchanged (pip freeze before and after).
- Step 1b, three commits, pushed before step 2:
  - **Shared map function** (`level0.microstate_lr.fit_fold_maps`): at most **200,000 GFP peaks in total**, the same number per training patient (water-filling; a patient with fewer gives all of theirs, the remainder goes one each to random patients, seeded).
    - Each patient's subset is a seeded permutation prefix, so a second read is identical.
    - The maps are then put in **Koenig 2002 A-D order**: |r| on average-referenced maps, `linear_sum_assignment` on the summed |r|, sign flipped so r > 0.
    - It returns **`(maps, gev, pids, match_r)`**, so the match |r| is a 4th item. PC3's `jobs.fold_maps` and PC1's `stage1.stage1_maps` take `out[0]` and are unaffected; both callers' tests pass. `run_l0` saves `koenig_match_r` in `results.json`.
  - `checks/side_variables.py` assembles with a real Level 0 ID (`l0_spectral_lr_<run>_r<r>_f<f>`; Level 0 IDs have no seed or arm). PC4's test packages write `splits/LOCK.sha256` with PC3's `jobs.write_lock`.
  - Level 0 `oof_predictions.csv` / `val_predictions.csv`: `label` is an int, 1 = epilepsy.
- Steps 2-5, `merge.py`:
  - Checks: missing, duplicate (including original + `_rerun`), unexpected, split lock, unit on more than one machine, commits inside a unit / fusion / comparison, T4 before the final round, integer labels.
  - It builds a long table (job × test × score). Every metric is recomputed from the saved predictions with PC3's `scoring.py`.
  - Late fusion: 0.5 × EEGNet seed ensemble + 0.5 × microstates_lr.
  - Preregistered comparisons use PC3's `stats.paired_fold_diffs` (corrected t-test) and `stats.bootstrap_diff_ci` (paired patient bootstrap, patients × repeats). Incomplete comparisons are never computed.
  - Validation-only screening choice.
  - Without `--scores` it writes completeness and problems only (rule 14a).
- Step 6, `report.py`:
  - Results table (Markdown and CSV): one row per model at its best setting by **validation** AUC, with T1 AUC [95% CI], balanced accuracy at the validation threshold, sensitivity at 90% specificity, T2 false alarms, T3 found, and T4 AUC (only with `--final`).
  - Figures: ROC per level and a comparison forest plot. Aggregate only.
- Step 7, `tests/test_merge.py` (15 tests): fake results from PC3's runner with its stub on two fake machines (PCa, PCb), plus PC4's Level 0 runner (PC4).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| merge.py | NeuroState_V2 `experiments/epilepsy/merge.py` | new | `b70fbf2df3e9` (PC4 working copy, CRLF) |
| report.py | NeuroState_V2 `experiments/epilepsy/report.py` | new | `106a2d4dd578` |
| test_merge.py | NeuroState_V2 `experiments/epilepsy/tests/test_merge.py` | 15 tests | `46533f261d94` |
| koenig_template.py | NeuroState_V2 `experiments/epilepsy/level0/koenig_template.py` | new (fetcher, no template data) | `751952f2bac9` |
| microstate_lr.py | NeuroState_V2 `experiments/epilepsy/level0/microstate_lr.py` | changed | `1b63fd267b5b` |
| requirements_level0.txt | NeuroState_V2 `experiments/epilepsy/requirements_level0.txt` | moved | `113d08429def` |
| Koenig template, local copy | `%NS_WORKSPACE%\epilepsy\templates\koenig2002_19ch.json` (NOT in git) | 2,938 B, 4 × 19 | `53854626da55` |

## Numbers that matter
- **Template source:** MICROSTATELAB `Templates/Koenig2002.set`, github.com/ThomasKoenigBern/microstates at commit `3e142e326078fb189848d97def048d91704e5419`. SHA-256 `56244c3009e212d01c64288b539c35769d2be560e29fdcddab05d78f303e0f8c` (matches `docs/data_checksums.csv`). The file holds 4 maps × 21 channels, labels A-D.
  - Mapped to CH19: T3/T4/T5/T6 are named as in the file; A1 and A2 are dropped. The maps are then average-referenced once; the largest row mean is 8e-17.
  - Correlations between the template maps range from -0.67 to 0.49.
- **Match |r| of the 4 maps, FAKE package** (fold `l0 A r0 f0`, 16 training patients, default settings: 200k cap, n_init 20): A-D = 0.285, 0.442, 0.161, 0.279, GEV 0.150.
  - These are fake numbers. The fake EEG is pink noise with no microstate structure, so low |r| is expected. The real fold value is to be added in prompt 03 when the package is on PC4.
  - Source: a checkpoint helper script run on PC4, not committed.
- **Whole suite** (`pytest experiments/epilepsy/tests`, PC4, after all commits): **295 passed / 5 failed / 7 skipped** (the 5 failures are not PC4's; see Problems).
  - Before step 1b and before PC2's extras were installed, it was 257 passed / 22 failed / 7 skipped (17 of the failures were `No module named 'braindecode'`).
  - After step 1b (before test_merge.py existed): 280 passed / 5 failed / 7 skipped.
- **Fake report table** (`report.build`, round `scr`). FAKE DATA: test numbers only, not results. Built from the stub trainer, 2 folds × 2 seeds × runs A, B, scratch arm, n_boot 500.

| level | model | run | arm | n_folds | T1 AUC [95% CI] | balanced accuracy | sens at 90% spec | T2 false alarms | T3 found | T4 AUC |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | microstates_lr | A | - | 2 | 0.600 [0.200, 1.000] | 0.417 | 0.400 | 25.0% | 0.0% | not opened |
| 1 | eegnet | A | scratch | 2 | 0.680 [0.200, 1.000] | 0.708 | 0.400 | 31.2% | 25.0% | not opened |
| 2 | hybrid | A | scratch | 2 | 0.680 [0.200, 1.000] | 0.708 | 0.400 | 31.2% | 25.0% | not opened |
| 2 | late_fusion | A | scratch | 2 | 0.600 [0.200, 1.000] | 0.417 | 0.400 | 25.0% | 0.0% | not opened |

  - Fake merge report: 20 / 20 jobs (l0 4 / 4, scr 16 / 16), late fusion 4 / 4 folds, 0 problems.
  - 8 comparisons were computed: run B vs A, hybrid vs EEGNet, and level vs level below from a test choice.
  - late_fusion equals microstates_lr here because the stub's EEGNet probabilities barely vary (sd 0.022, against 0.179 for microstates_lr; rank correlation of fused vs microstates_lr scores = 1.0). The fusion arithmetic is checked by hand in `test_late_fusion_matches_hand_calculation`.
  - hybrid equals eegnet because the stub trainer ignores the maps.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (only PC4 text files staged; pattern: no hits) |
| Privacy pattern on the NeuroState_V2 diff `9861ca5..1f44b4a` | 0 hits |
| Tests, PC4 files (`test_level0.py`, `test_checks.py`, `test_merge.py`) | 26 + 15 passed |
| Callers of the map function: `test_stage1.py::test_maps_from_the_shared_function`, PC3's `jobs.fold_maps` tests | passed |
| Every merge check fires on a planted problem: missing, duplicate, rerun duplicate, lock, machine, commit (unit, fusion, comparison), T4 early, text labels | passed |
| Late fusion = hand calculation (2 seeds + microstates_lr, `prob` and `prob_5m`) | passed |
| Incomplete comparison flagged, no numbers, "not reported" in the Markdown | passed |
| Screening helper refuses `test="T1"` and test metric columns; scrambling every test number leaves the choice unchanged | passed |
| Report outputs (md / csv / json): no privacy-pattern hit, no fake pid | passed |
| Koenig order: shuffled and sign-flipped template comes back in A-D order with r = 1 (synthetic and the real template) | passed |
| Peak cap: 400 patients → exactly 200,000 peaks, equal shares (±1), few-peak patients give all; same seed → same peaks and same maps | passed |

## Code pushed to NeuroState_V2
- `ea60b01` requirements_level0.txt moved to `experiments/epilepsy/` (lightgbm==4.7.0) (step 1)
- `6fc5c2d` shared map function: 200,000-peak total cap, equal per patient; Koenig A-D order with match |r|; koenig_template.py (step 1b)
- `08eb7a4` side_variables uses a real Level 0 job ID; test packages write LOCK.sha256 with jobs.write_lock (step 1b)
- `d80fd8f` Level 0 oof / val label is an integer (step 1b). Pushed `9861ca5..d80fd8f` before step 2.
- `5f01027` Level 0 results.json records status, level, unit, machine, code.commit, split_lock_sha256 in the runner's format
- `23a2097` merge.py (steps 2-5)
- `daa5dfe` report.py (step 6)
- `1f44b4a` test_merge.py (step 7). Pushed `d80fd8f..1f44b4a`.

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **The Koenig template is not a file in NeuroState_V2**, unlike the prompt's step 1b and `INTERFACES.md`. The MICROSTATELAB repository declares no licence (GitHub API `license: null`), and NeuroState-Microstates excludes the same file for that reason (its THIRD_PARTY_NOTICES.md, section 3). The operator chose to keep a local copy and commit only a fetcher.
  - `python -m experiments.epilepsy.level0.koenig_template --fetch` downloads the pinned commit, checks the SHA-256, converts the template to CH19 with average reference, and writes `%NS_WORKSPACE%\epilepsy\templates\koenig2002_19ch.json` (or the path in `NS_KOENIG`).
  - `load_template()` refuses a file that was not made from the pinned source.
  - **Every PC that fits maps (PC1 stage 1, PC3's runner for hybrid / seqcnn, PC4) must run the fetch once.**
  - On a fake package without the local copy, the function uses a fixed synthetic stand-in, so tests run anywhere. On a real package without the copy it stops with a clear message.
- The template was taken from MICROSTATELAB's `.set` directly, not from NeuroState-Microstates' `templates/Koenig2002_4class.json`. That JSON is not in the repository either; it is made locally from the same `.set` by `tools/convert_templates.py`. It uses the same pinned file and the same MSMaps(4) solution, read with `scipy.io.loadmat` as in `neurostate/templates.py`.
- Level 0 IDs have no seed or arm, so side_variables uses `l0_spectral_lr_<run>_r<r>_f<f>`, not the prompt's `..._s0_scratch` example. That form fails `jobs.parse_job_id`.
- Late fusion is made per EEGNet arm (scratch and pre each get a fused version), because the plan doesn't say which arm. In the confirmation round, the chosen arm's fusion is the level 2 entry.
- `report.py` picks each model's "best run" by validation AUC (the same val-only helper), never by test numbers.
- **5 failing tests, none PC4's:**
  - 4 × `test_foundation.py[cbramod]`: `RuntimeError: GET was unable to find an engine to execute this computation` inside a torch conv on CUDA. This is cuDNN on this Turing GPU; cbramod is in the code but not run (labram chosen 3 Dec). The labram tests are skipped here because there are no weights on PC4.
  - 1 × `test_runner.py::test_pool_claims_earliest_wins`: it calls `git` on PATH, which PC4 doesn't have (git is GitHub Desktop's bundled copy). PC3's `code_commit()` and the pool claims also call `git` from PATH, so jobs run on PC4 would record commit "unknown". This needs git on PATH for the runner. That is a system setting, so it waits for the operator's OK.
- Disk: D: has 13.8 GB free before clean-up; pytest's temporary fake packages were cleaned after the run. Prompt 03 needs 60 GB.

## Questions for the director
- Please confirm the Koenig template handling (local fetch, not in git) and tell PC1, PC3 and PC5 to run the fetch once.
- `INTERFACES.md` says the template is "a file in NeuroState_V2 next to the function"; that line needs updating if you accept this.
- PC3: `run_job.code_commit()` reads `git` from PATH. On a PC without it (PC4), commits show "unknown" and the merge's commit check would flag every PC4 job. Could it fall back to reading `.git` as `level0/common.code_commit` does?

## Next
`03_download_and_checks`: needs 60 GB free on D: (17.7 GB after clean-up) and 7-Zip and Google Drive for desktop, all with the operator's OK.
