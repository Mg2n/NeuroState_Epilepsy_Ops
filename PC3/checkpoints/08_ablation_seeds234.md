# Checkpoint: PC3 / 08_ablation_seeds234.md

Status: DONE
Date and time: 2026-12-09 17:20 (local, +03)
Machine: PC3 (NVIDIA GeForce RTX 3060 Ti, 8 GB)
Who ran it: Mohammed, via Claude Code
NeuroState_V2 commit used: `c5a4fbb` (`c5a4fbb1d764e16ac3816c7ff606fd730fec710f`, the PC4/21 commit), new detached worktree `code\NeuroState_V2_c5a4fbb`, clean tree; `msoff.json` of all 45 folders records this commit with `dirty` = false
Ops repo commit at start: `1ab65a2`

**Headline:** PC4/21 says the trained weights exist, so the ablation ran. All 45 PC3 `hybrid` B `pre` Study 1 confirmation jobs (seeds 2-4) now have a `<job id>_msoff` folder. Each folder passed the script's self-check with a largest difference of **exactly 0** from the job's own predictions. The 45 source folders are byte-identical before and after. One encrypted archive is in `NeuroState_Transfer/predictions/explore_followups/`. **No metric was computed, read or written.**

## What was done
- **Dependencies:** `PC4/checkpoints/21_followups_code.md` is DONE. `shared/DECISIONS.md` has the 9 Dec entry approving `hybrid_vs_labram_followup.md`. PC4/21 step 1 says the weights are kept (`progress.pt` → `best`).
- Checked out `c5a4fbb` in a new worktree. The `62a949d` worktree that ran the jobs is unchanged.
- **Before:** fingerprinted the 45 source folders `conf_hybrid_B_r{0-2}_f{0-4}_s{2-4}_pre` (SHA-256 of every file, combined).
- **First run** (`python -m experiments.epilepsy.ablation_msoff ... --machine PC3 --device cuda --job <45 ids>`): 7 written and **38 refused**. On those 38, the self-check difference was 1.2e-4 to 8.1e-4, above the 1e-4 tolerance. Exit code 2, 9.5 min. Cause below under *Problems and deviations*.
- **Second run:** the same script and arguments through a 6-line launcher. The launcher first calls the project's own `train.set_determinism(0)` (full FP32, TF32 off, deterministic cuDNN, the settings every training job used), then calls `ablation_msoff.main` unchanged. Result: **45 / 45 written**, every self-check difference 0.0e+00. Exit code 0, 14.4 min.
- **After:** the source fingerprint is unchanged.
- Packed the 45 `_msoff` folders, ran `7z t`, copied the archive to Drive and checked its SHA-256 there.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| 45 `_msoff` folders | `E:\NeuroState_Workspace\epilepsy\results_explore_followups\` (new folder) | 45 folders, 135 files (`oof_predictions.csv`, `val_predictions.csv`, `msoff.json` each), 1,356,905 bytes | n/a |
| Archive | `NeuroState_Transfer/predictions/explore_followups/pred_PC3_xfu_2026-12-09.7z` (local copy in `E:\NeuroState_Workspace\transfer_out\`) | 523,921 bytes, 1 file (no `-v2g`, so no `.001` suffix) | 0b9f6e764299 |
| Run log | `E:\NeuroState_Workspace\epilepsy\logs_followups\ablation_msoff.log` (first run: `ablation_msoff_attempt1_tf32.log`) | 46 lines | n/a |
| Launcher | `E:\NeuroState_Workspace\epilepsy\logs_followups\run_msoff_fp32.py` | 6 code lines | n/a |
| First-run output, set aside and not sent | `E:\NeuroState_Workspace\epilepsy\results_explore_followups_attempt1_tf32\` | 7 folders | n/a |

## Numbers that matter
- Jobs: 45 / 45 written, 0 refused (`ablation_msoff.log`, last line "45 / 45 written").
- Self-check: largest absolute difference 0.0e+00 for 45 / 45 (log lines; `self_check_max_abs_diff` in `msoff.json`). Tolerance 1e-4.
- Run time: 14.4 min on the GPU for 45 jobs (second run).
- Source folder check (45 folders, 315 files, 127,393,071 bytes, combined SHA-256 over path + file hash):
  - before: `430efd94b0dc753fd082ff5ca1d37b07fe64ee1c41ad3322e93d0e8e8ef12019`
  - after: `430efd94b0dc753fd082ff5ca1d37b07fe64ee1c41ad3322e93d0e8e8ef12019` (**identical**)
- `msoff.json`: `code.commit` = `c5a4fbb1...`, `dirty` = false, for 45 / 45; `machine` = PC3, `source_machine` = PC3, `device` = cuda.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: only `PC3/` text files; the pattern search prints nothing; no per-patient rows; no password |
| Tests (`pytest`) | not run (no code written; the script is PC4/21's, tested there) |
| Model code check inside the script (6 files = `62a949d`) | passed for all 45 (otherwise the job would have been refused) |
| Originals untouched | 45 folders, 315 files, fingerprint identical before and after |
| Output contents | 45 folders x 3 files; 0 `progress.pt*`, 0 weight files |
| `7z a` / `7z t` | "Everything is Ok" both; test: Folders 45, Files 135 |
| Drive copy | SHA-256 equals the local one |
| No metric | the script computes none; nothing in the outputs or logs was opened beyond `msoff.json` fields `code`, `machine`, `device`, `source_machine` and the self-check line |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
**Sent** on 2026-12-09 at 17:15 to `NeuroState_Transfer/predictions/explore_followups/` through the Drive for desktop mount:
- `pred_PC3_xfu_2026-12-09.7z`: 1 file, 523,921 bytes, SHA-256 `0b9f6e7642997b1c4c57532009ff25b36e1a9bf50abac8802d04f03778182eab`.
- Packed with `7z a -t7z -mhe=on -mx=1 -p<team password>`. The password was given in the chat.
- Contents: the 45 `_msoff` folders (135 files), no weights, no `progress.pt*`.
- About 0.5 MB, well within free Drive storage.

## Problems and deviations
- **TF32 in `ablation_msoff.py` (the first run failed on 38 / 45):**
  - The script never calls `train.set_determinism`, so PyTorch keeps its default `torch.backends.cudnn.allow_tf32 = True`.
  - On an Ampere GPU (the 3060 Ti), the hybrid's convolutions then run in TF32. The training jobs ran in full FP32 with TF32 off (`train.py:88-95`).
  - The re-predicted probabilities therefore differed from the originals by up to 8.1e-4, and the self-check refused 38 jobs.
  - PC4's tests ran on an RTX 2060 (Turing, no TF32), so they could not catch this.
  - **Fix used:** a launcher that applies `train.set_determinism(0)` and then runs `ablation_msoff.main` unchanged. Checked first on 2 jobs (one that had been refused at 8.1e-4): both gave a difference of 0.0. Then all 45.
  - No repo code was changed. The seed argument only seeds random generators; prediction uses none.
  - The 7 folders from the first run were set aside (renamed `..._attempt1_tf32`) and not sent, so all 45 sent folders come from the same settings.
- The prompt names the archive `pred_PC3_xfu_<date>.7z`. It is a single file without `-v2g`, so it has no `.001` suffix (unlike PC3's earlier archives).

## Questions for the director
- **PC1/24 will probably hit the same refusal.** The RTX 5070 also uses TF32 by default. Suggest PC1 runs the script the same way: `train.set_determinism(0)` before `ablation_msoff.main`, or `torch.backends.cudnn.allow_tf32 = False`.
- PC4 may want `ablation_msoff.py` (and `stage1_eval_predictions.py`, if it has the same gap) to call `set_determinism` itself.

## Next
No PC3 prompt is released after 08. Waiting for the director.
