# Checkpoint: PC4 / 16_explore_eegnet_code.md

Status: DONE
Date and time: 2026-12-08 22:05, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used:
- **code at `2aec105`** (`2aec105009d256d7b389a0d62a00247ea0e2611b`, branch `claude/zealous-hawking-8ht0u0`, pushed), on top of `7ac01bd`. No job was run.

Ops repo commit at start: `2eeb4ca`

**No real job was read and no real score was computed in this prompt.** Every number below comes from planted fake job folders in the tests. The one step that touched real data was a guard check on the real Study 1 folder list, and it read folder names only.

## What was done
- **Dependencies:**
  - PC4/15 is DONE.
  - `shared/DECISIONS.md` 8 Dec has "Exploratory EEGNet pair approved".
- **Step 1:** started from the branch head `7ac01bd` (contains `final_analysis.py`).
- **Step 2: guard on the locked Study 1 analysis** (`final_analysis.py`):
  - New `refuse_exploratory(folders, expected)`, called first in `gather`. It reads folder names only and raises `Refused` (CLI exit 2) if:
    - a `--results` folder lies in, or directly contains, a folder named `results_explore_eegnet`;
    - a `--results` folder holds any `conf_eegnet_*` folder, finished or not, any `_rerun<k>`;
    - `jobs.csv` lists a confirmation `eegnet` job.
  - New constants `EXPLORE_FOLDER`, `EXPLORE_PREFIX`; docstring updated. Nothing else changed.
  - If the exploratory PC2 `hybrid` folders were copied into a Study 1 folder by mistake, they would be refused anyway: they carry the same job IDs as PC3's, so the merge reports a `duplicate`.
  - **Byte-identity check:**
    - The same planted Study 1 world (265 fake jobs) was run with `--scores` twice: through `final_analysis.py` taken from `7ac01bd` (`git show`) and through the new one at `2aec105`.
    - **All 8 output files are byte-identical** (SHA-256 per file: `analysis.json` `e60e54bc7810`, `analysis_report.md` `8a2f984b8a82`, `comparisons.csv` `52de48c64726`, `gather_report.json` `ed7b3a363718`, `gather_report.md` `0efdd4a573df`, `t1_primary.csv` `930f65f313fd`, `t1_short_recordings.csv` `79756d23f53c`, `t2_t3.csv` `543d234aa070`).
    - The same check is a test (outputs with and without the guard, 8 / 8 files equal).
    - The guard also passes on the real Study 1 folder list of PC4/15 (10 folders and the 780-job `jobs.csv`; names only). So the locked command still gathers.
- **Step 3: new module `experiments/epilepsy/explore_eegnet.py`** (PC4's file):
  ```
  python -m experiments.epilepsy.explore_eegnet --study1-results <folders> --explore-results <folders>
      --jobs pair_jobs.csv --side-variables oof_side_variables.csv --out <new dir>
      [--pc3-hybrid <folders>] [--scores] [--n-boot 2000]
  ```
  - **`--jobs`** is the pair list from `pair_job_list()`: `conf_{hybrid,eegnet}_B_r<r>_f<f>_s<k>_{scratch,pre}`, 3 x 5 x 5 = 75 units, **300 jobs**. Any other list is refused.
  - **Pairs per unit** (`source`, `gather`):
    - seeds 0-1: `hybrid` from the Study 1 results (must be machine PC1) + `eegnet` from the explore results (PC1);
    - seeds 2-4: `hybrid` and `eegnet` both from the explore results (PC2);
    - PC3's `hybrid` seeds 2-4 are never used in the pair. Other jobs in the Study 1 folders are ignored and counted. The latest `_rerun<k>` of a job is used, as in `merge.py`.
  - **Folders:** every explore folder must lie in a folder named `results_explore_eegnet`; a Study 1 or `--pc3-hybrid` folder must not.
  - **Refusals** (`Refused`, exit 2, nothing written), using `merge`'s own checks where they exist:
    - `missing`: any of the 75 units x 2 models x 2 arms;
    - `duplicate`: the same job twice in one source;
    - `unexpected`: an explore folder holding anything except `conf_eegnet_B` (seeds 0-4) and `conf_hybrid_B` seeds 2-4 (so another run, or a `hybrid` seed 0-1, is refused); a `conf_eegnet` job in the Study 1 folders;
    - `machine`: the jobs of a unit on more than one machine (`merge._check_units`), or a job not on its unit's machine (PC1 for seeds 0-1, PC2 for seeds 2-4);
    - `commit`: more than one commit in a unit, or any job not at `62a949d`. There is no commit equivalence here.
    - `pool` (`merge._check_pool`): not `attention`;
    - `run`: not B;
    - `lock`, `label`, `t4_early`.
  - **Without `--scores`:** `explore_report.md` / `.json` only: jobs per model, arm, source and machine; units; commits; pool; superseded and ignored counts. No number from predictions.
  - **With `--scores`** (`t1_table`, `comparison_table`, `specs`):
    - per arm and model, `final_analysis.t1_row` (reused, not copied): seed ensemble per fold; AUC pooled per repeat, mean over repeats, patient bootstrap 95% interval; balanced accuracy, sensitivity and specificity at the validation threshold; sensitivity at 90% specificity; ECE;
    - the side-variable reference row of run B (`final_analysis.reference_rows`);
    - `hybrid` vs `eegnet` per arm with `merge.run_comparison`: corrected resampled t-test, two-sided, 15 fold-repeats; paired patient bootstrap 95% interval. Anything but `complete` is refused.
    - **Holm over these 2 only** (`stats.holm`).
  - **Machine check** (`machine_check`, `machine_summary`), with or without `--scores`, when `--pc3-hybrid` is given:
    - PC2 vs PC3 `hybrid` B seeds 2-4, per job: 90 job pairs.
    - Compares `prob` on every row (oof and validation predictions). **Only the `pid`, `test` and `prob` columns are read; no label.**
    - Per job: max and median absolute difference and Pearson r. Summary over the 90 and per arm: identical count, max / median of the max difference, median / max of the median difference, min / median r.
    - PC3's jobs must be machine PC3 at `62a949d` and all 90 present; otherwise refused.
  - **Outputs:** `explore_report.md`, `explore_report.json`, `explore_t1.csv`, `explore_comparisons.csv` (with `--scores`) and `machine_check.csv` (with `--pc3-hybrid`).
    - Every CSV starts with the line `# Exploratory, added after unblinding (DECISIONS 8 Dec)`; read it with `explore_eegnet.read_table` or `pandas.read_csv(path, comment="#")`.
    - Every table section of the report carries the same label.
    - The output folder must be new.
- **Step 4: tests.**
  - New `tests/test_explore_eegnet.py`: **25 tests** on a planted world, checked against hand computations:
    - the world: 300 pair jobs in the three sources (one `hybrid` job with a superseded original), 90 PC3 copies without a label column, and one ignored Study 1 job;
    - **Pairing:** every entry comes from the right folder and machine, never from PC3; the `_rerun1` is used; 1 job ignored.
    - **T1:** the AUC of two versions equals the mean over repeats of the pair-counting AUC of the hand seed ensembles; the run B side-variable row matches too.
    - **Comparisons:** the per-fold differences, corrected t (`(1/15 + 4/100)` variance factor) and two-sided p (df 14) match by hand for both arms. `p_holm` equals Holm over 2 by hand. Plus a separate Holm-over-2 hand test.
    - **Machine check by hand:** 88 identical pairs; one pair with a +0.1 change on one row (max 0.1, median 0, r by hand); one pair scaled by 0.5 (r = 1, max and median = half of PC2's). It works with no label column, and is refused when a PC3 job is missing or on another machine.
    - **`--scores` is needed for any AUC:** without it only the report (and the machine check) is written, with no `auc`, `holm` or p anywhere. An existing output folder is refused.
    - Every CSV starts with the label line.
    - **Refusals, one test each (15):** missing explore job; missing Study 1 `hybrid`; machine differs in a unit; whole unit on the wrong machine; whole unit at another commit; one job at `e4ea966`; mean pool; a run C job; a `hybrid` seed 0 in the explore folder; a `conf_eegnet` job in the Study 1 folder; a duplicate; another split lock; a T4 row; `jobs.csv` missing a row; `jobs.csv` with a run C job. A further test covers the folder-name refusals.
  - `tests/test_final_analysis.py`: **+4 guard tests**: byte-identity with and without the guard; a `conf_eegnet_*` folder (finished, and an unfinished `_rerun1`); a `results_explore_eegnet` folder inside, or around, a results folder; a confirmation `eegnet` job in `jobs.csv`. It now has 22 tests.
- **Step 5:** whole suite, then commit and push (`2aec105`).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Code commit | NeuroState_V2 `2aec105` | 4 files, +817 lines | - |
| Byte-identity check (script, old module, both output folders) | `<scratchpad>\bytecheck16\` (C:, throw-away) | 8 + 8 files | equal, listed above |
| Pytest temp folders | C: scratchpad (`pt16`, `pt16_full`), not D: | - | - |

## Numbers that matter
- **Tests:**
  - new: `test_explore_eegnet.py` 25 passed; `test_final_analysis.py` 22 passed (18 + 4 new);
  - **whole suite at `2aec105`: 473 passed, 4 failed (known cbramod cuDNN), 8 skipped.** At PC4/15 it was 444 passed, so this adds exactly the 29 new tests.
- **Byte-identity:** 8 / 8 Study 1 output files equal between `7ac01bd` and `2aec105` on the planted world.
- **Real data:** the guard passes on the 10 real Study 1 folders and the 780-job list (names only). No real score.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on the NeuroState_V2 commit | passed (4 code / test files; pattern: no hits) |
| Privacy check on this ops commit | passed (only `PC4/` text files staged; pattern: no hits) |
| Password not in any staged file (diff checked) | yes, both commits |
| New tests | 25 + 4 passed |
| Whole suite at `2aec105` (`--basetemp` on C:, because D: has 2.3 GB free) | 473 passed, 4 failed (known cbramod cuDNN "unable to find an engine"), 8 skipped |
| Study 1 outputs byte-identical before / after the guard | yes, 8 / 8 |
| Guard on the real Study 1 folder list | passes (no exploratory folder or job) |
| Pushed; branch in sync with origin | yes |

## Code pushed to NeuroState_V2
- `2aec105` (branch `claude/zealous-hawking-8ht0u0`):
  - `final_analysis.py`: new `refuse_exploratory`, constants `EXPLORE_FOLDER` / `EXPLORE_PREFIX`, one call in `gather`, docstring. No other function changed.
  - `explore_eegnet.py` (new): `pair_job_list`, `source`, `_in_explore`, `_check_folders`, `_scan`, `_take`, `_add`, `gather`, `gather_summary`, `_pool_of`, `_read_probs`, `machine_check`, `machine_summary`, `specs`, `t1_table`, `comparison_table`, `_csv`, `read_table`, `_f`, `write_report`, `run`, `main`.
  - `tests/test_explore_eegnet.py` (new, 25); `tests/test_final_analysis.py` (+4).

## Transferred (shared Drive, `shared/TRANSFER.md`)
- Nothing received, nothing sent.

## Problems and deviations
- **Tests use planted fake job folders, not the fake EEG package**, as in PC4/14: every number has a hand value.
- **The CSV label is a first comment line** (`# Exploratory, ...`), because a CSV has no title row. Read the tables with `comment="#"`.
- **Machine check rows:** it compares `prob` on every row of the two jobs (T1, T2, T3 and validation patients), not T1 only. It reads no label, so it computes no score. Say if it should be T1 rows only.
- **Machine names are fixed** (`PC1` seeds 0-1, `PC2` seeds 2-4, `PC3` for the check). They match the `results.json` of the Study 1 `hybrid` jobs (`PC1` 60, `PC3` 90) and the `--machine PC1 / PC2` of PC1/22 and PC2/09.
- **D: has 2.3 GB free**, unchanged. This prompt's pytest temp folders went to C: (96 GB free). Nothing was deleted.

## Next
- **PC4/17** runs once PC1/22 and PC2/09 are both DONE. At this push, PC1/22 is DONE and PC2/09 is not; it runs after PC2/08.
- For PC4/17:
  - write the pair list with `python -c "from experiments.epilepsy import explore_eegnet as X; X.pair_job_list(out='<dir>/pair_jobs.csv')"`;
  - unpack PC1's and PC2's archives into `NS_WORKSPACE\epilepsy\results_explore_eegnet\pc1` and `\pc2`;
  - `--study1-results` = `pc4_13_merge\pc1_L1..L3` (PC1's `hybrid` seeds 0-1);
  - `--pc3-hybrid` = `pc4_14_gather\pc3_L1..L3`;
  - first without `--scores`, then once with it.
  - The archives and their folders should need only a few MB (the Study 1 archives were about 1 MB per 90 jobs). They fit on D:, but D: is tight.
