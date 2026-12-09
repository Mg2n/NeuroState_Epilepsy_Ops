# Checkpoint: PC1 / 24_followup_jobs.md

Status: DONE
Date and time: 2026-12-09 23:25, local
Machine: PC1 (RTX 5070, 12 GB)
Who ran it: Mohammed
NeuroState_V2 commit used: `c5a4fbb1d764e16ac3816c7ff606fd730fec710f` (detached at the head of `claude/zealous-hawking-8ht0u0`; the commit recorded in PC4/21). The ablation script checked that the hybrid model code is `62a949d`'s (`model_code_62a949d` in every `msoff.json`).
Ops repo commit at start: `1ab65a2`

**No metric was computed, read, printed or written.** No TUSZ dev or eval number of the new jobs was looked at. The only number the jobs computed is the per-epoch dev window AUC that early stopping needs, stored by `stage1.py` itself; it was not read.

## What was done
- **Dependencies:** `PC4/checkpoints/21_followups_code.md` is DONE. `shared/DECISIONS.md` has both 9 Dec entries (hybrid vs LaBraM follow-up; seizure detection with microstates, `s1_labram_ms_s0` to `s4`).
- **Step 2:** trained `s1_labram_ms_s0` to `s4` one at a time, with nothing else on the GPU:
  - command: `python -m experiments.epilepsy.run_job --job s1_labram_ms_s<k> --machine PC1`;
  - all five exited with code 0, without resume or rerun;
  - each `results.json` has `status: done`, `eval_scored: false` and `scores: {}`.
- **Step 3:** wrote TUSZ eval window predictions for the 20 checkpoints `s1_{eegnet,hybrid,labram,labram_ms}_s{0..4}` with `stage1_eval_predictions.py --sha256` (predictions only), in 10 min.
  - Five checkpoints PC1 didn't hold were downloaded from `stage1/` first: `s1_eegnet_s2/s3/s4` (PC3/04) and `s1_labram_s3/s4` (PC5/03).
  - Each archive's SHA-256 and each `.pt` SHA-256 equal the trainer's checkpoint.
- **Step 4:** PC4/21 says the weights exist. Wrote the `_msoff` predictions for PC1's 30 Study 1 `hybrid` B `pre` jobs, seeds 0-1, with `ablation_msoff.py`.
  - 28 / 30 passed the self-check on the GPU.
  - 2 were refused at first, then passed on the CPU (see *Problems and deviations*).
- **Step 5:** packed the 50 prediction folders (no weights, no `progress.pt*`) into one encrypted archive and tested it. Also packed the five `s1_labram_ms_s<k>.pt` checkpoints, one encrypted archive each.
  - Copied all six archives to the shared Drive.
  - Each Drive copy's hash equals the local file.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| LaBraM-MS stage 1 checkpoints | `NS_CKPT\s1_labram_ms_s{0..4}.pt` | 5 × 23,355,406 bytes | see below |
| Stage 1 job folders (not in git) | `NS_RESULTS\s1_labram_ms_s<k>\` (`results.json`, `log.txt`, `progress.pt`) | 5 | – |
| Eval prediction folders | `NS_WORKSPACE\epilepsy\results_xfu\s1_<model>_s<k>_tusz_eval\` | 20 folders, 86.9 MB | – |
| Ablation folders | `NS_WORKSPACE\epilepsy\results_xfu\conf_hybrid_B_r<r>_f<f>_s<k>_pre_msoff\` | 30 folders, 0.9 MB | – |
| Prediction archive (local copy) | `NS_WORKSPACE\epilepsy\pred_out\pred_PC1_xfu_2026-12-09.7z` | 26,529,602 bytes | `cbb0d6b44b09` |
| Checkpoint archives (local copies) | `NS_WORKSPACE\epilepsy\stage1_out\s1_labram_ms_s<k>_2026-12-09.7z` | 5 | see *Transferred* |
| Input checkpoint hashes | `NS_WORKSPACE\epilepsy\logs\pc1_xfu_input_ckpt_sha.txt` | 20 lines | – |
| Logs | `NS_WORKSPACE\epilepsy\logs\pc1_s1_labram_ms_s<k>.log`, `pc1_s1_labram_ms_wall.txt`, `pc1_xfu_eval.log`, `pc1_xfu_msoff.log`, `pc1_xfu_msoff_cpu2.log` | – | – |

Full `.pt` SHA-256s (each equals `checkpoint.sha256` in its `results.json`):
- s0: `6e793876394d1bfd657cc52591a9dd4eacdfd5ec9c2a272f8f22c49c720e3927`
- s1: `3224778f60e7c133248e7e021dd8eeefa3bb95fb9c2031e3bf73b5a08a11c883`
- s2: `c2255216d01151ed42f0583367152ce4aea486ff533aeda40f9b4d9a95773cd8`
- s3: `72db7fdbad68e948e154891f46bb20e635417df856693d71619b7362a3a23d6e`
- s4: `4bce3d4033887c8f021febcb80c81a7e43c9bf216798c00bb9605612a4061a48`

## Numbers that matter

**Step 2 job table** (from `NS_RESULTS\s1_labram_ms_s<k>\results.json`; minutes and best epoch only, no AUC):

| Job | Net seed | Best epoch / epochs run | Fit min | Job min |
|---|---|---|---|---|
| `s1_labram_ms_s0` | 0 | 7 / 15 | 87.1 | 87.6 |
| `s1_labram_ms_s1` | 1000 | 9 / 17 | 89.3 | 89.5 |
| `s1_labram_ms_s2` | 2000 | 6 / 14 | 78.9 | 79.1 |
| `s1_labram_ms_s3` | 3000 | 6 / 14 | 78.9 | 79.1 |
| `s1_labram_ms_s4` | 4000 | 7 / 15 | 84.9 | 85.0 |

- **Wall time** (`pc1_s1_labram_ms_wall.txt`): 15:52 to 22:57, 425 min for all five.
- **Settings in every `results.json`:**
  - start weights = published `labram-base.pth`, SHA-256 `7c50583826af...`, 219 tensors loaded;
  - study template `study_template.json`, SHA-256 `7c321de26a05...`, shape [4, 19];
  - split lock `576f979556c2`; TUSZ train 541 patients, dev 47.
- **Speed:** about 5-6 min per epoch, against about 2.3 for plain `s1_labram_s0` (15 epochs in 34.5 min, PC1/13). This is the cost of the microstate branch's input, for information only.

**Step 3: the 20 eval prediction folders**, each 43 patients and 102,150 windows (`pc1_xfu_eval.log`):
- `s1_eegnet_s0_tusz_eval` ... `s1_eegnet_s4_tusz_eval`
- `s1_hybrid_s0_tusz_eval` ... `s1_hybrid_s4_tusz_eval`
- `s1_labram_s0_tusz_eval` ... `s1_labram_s4_tusz_eval`
- `s1_labram_ms_s0_tusz_eval` ... `s1_labram_ms_s4_tusz_eval`

Input checkpoint SHA-256s and their trainers (all 20 equal the trainer's record; `predictions.json` `checkpoint` equals the hash given with `--sha256`):

| Model | s0 | s1 | s2 | s3 | s4 |
|---|---|---|---|---|---|
| eegnet | `128b81c98f50` (PC1/13) | `896eaee5d2fe` (PC3/04) | `29cdb9edd8de` (PC3/04) | `c2b5634e4699` (PC3/04) | `ce7641c1fad8` (PC3/04) |
| hybrid | `7fe3e7943c1f` (PC1/14) | `d61e8004a0af` (PC1/20) | `067588558064` (PC1/20) | `e6a78c89d45a` (PC1/20) | `664f709a916a` (PC1/20) |
| labram | `d00356df88bf` (PC1/13) | `66d786c0147b` (PC2/04) | `e40675cf7528` (PC2/04) | `08653fa56faf` (PC5/03) | `917163a94b41` (PC5/03) |
| labram_ms | `6e793876394d` (here) | `3224778f60e7` (here) | `c2255216d011` (here) | `72db7fdbad68` (here) | `4bce3d403388` (here) |

**Step 4: the 30 ablation folders** `conf_hybrid_B_r{0,1,2}_f{0..4}_s{0,1}_pre_msoff` (`msoff.json`):
- all from PC1's own Study 1 jobs, `source_machine` and `machine` PC1;
- largest self-check difference: 7.0e-05 over the 28 GPU folders; 1.8e-07 and 3.4e-07 for the 2 CPU folders (tolerance 1e-04).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate numbers only, no patient IDs, no password |
| Tests | not run (PC1 writes no code; no code changed) |
| Commit `c5a4fbb`, `code.dirty` false in all 5 `results.json` | yes |
| All 5: `status: done`, exit 0, `resumed: false`, `machine: PC1` | yes |
| All 5: `eval_scored: false`, `scores` = `{}` | yes |
| Template SHA-256 `7c321de26a05...` in all 5 | yes |
| `.pt` hash on disk = `results.json` | yes, 5 / 5 |
| Downloaded archives = trainer's archive SHA-256 | yes, 5 / 5 (`39d19aa340ef`, `f19f9a0e7c6a`, `26576d919595`, `c90eb6d6d6c4`, `b192123e2475`) |
| Eval folders: 20, one per checkpoint, checkpoint SHA-256 = expected | yes, 20 / 20 |
| Eval folders: identical windows (pid, window, start_s, label) | yes, one key over all 20 |
| Eval folders: split lock | `576f979556c2` in all 20 |
| Ablation folders | 30 / 30; every self-check under 1e-04 |
| No `.pt` / `progress.pt*` in the prediction archive | yes (80 csv + 50 json; 50 folders, 130 files) |
| `7z t` with the password | "Everything is Ok", 6 / 6 archives |
| `7z l -p-` (no password) | refused, exit 2, 6 / 6 |
| Drive copy hash = local archive hash | yes, 6 / 6 |
| No metric printed or read | yes: only counts, minutes, best epochs and hashes were read |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Received** from `NeuroState_Transfer/stage1/` on 9 Dec, about 16:30: `s1_eegnet_s2/s3/s4_2026-12-06.7z` and `s1_labram_s3/s4_2026-12-05.7z`. The archive and `.pt` hashes equal the trainers' (above). The password was given in the chat.

**Sent** on 9 Dec, about 23:22, with the **team** password (rule 5a; the password was given in the chat). One part per archive. Packing: `7z a -t7z -mhe=on -mx=1 -p<password>` (and `-xr!progress.pt*` for the prediction archive).

| Archive | Where | Contents | Bytes | SHA-256 |
|---|---|---|---|---|
| `pred_PC1_xfu_2026-12-09.7z` | `predictions/explore_followups/` | 20 `_tusz_eval` + 30 `_msoff` folders | 26,529,602 | `cbb0d6b44b0996a3295754421d5b6efc6c1eb5b0647da141c1a9addbf826d8f2` |
| `s1_labram_ms_s0_2026-12-09.7z` | `stage1/` | `s1_labram_ms_s0.pt` | 21,705,267 | `69a0722e9bdf5ffaac7ca734eedeb3afa642cb73df326773bea6bba838dd0c8a` |
| `s1_labram_ms_s1_2026-12-09.7z` | `stage1/` | `s1_labram_ms_s1.pt` | 21,684,627 | `8cbbd4e5f725f630367a1defaf04aaad4074babc9f9222125aea2c48f1508182` |
| `s1_labram_ms_s2_2026-12-09.7z` | `stage1/` | `s1_labram_ms_s2.pt` | 21,700,611 | `87a29bd3b6ac6bdaac67eebe81454292fcaf22dd5b19ae9225c03b90f50fd40e` |
| `s1_labram_ms_s3_2026-12-09.7z` | `stage1/` | `s1_labram_ms_s3.pt` | 21,700,435 | `b9b36de00090fdc23502f961088ffdf0ff5b42a39bbaa04b9035e76c3b09ff7c` |
| `s1_labram_ms_s4_2026-12-09.7z` | `stage1/` | `s1_labram_ms_s4.pt` | 21,705,491 | `d0681fed71e904264d1b15cc20a1ca6896f271b6d0a38a7eddb364d6cd30c986` |

**Not checked:** nobody has yet confirmed in the Drive web page that the cloud copies finished (about 135 MB in total).

## Problems and deviations
- **Two ablation jobs were refused on the GPU, then passed on the CPU.**
  - With `--device cuda`, the self-check refused two jobs: `conf_hybrid_B_r0_f0_s1_pre` (largest difference 1.35e-04) and `conf_hybrid_B_r0_f3_s1_pre` (2.43e-04), against a tolerance of 1e-04. Nothing was written for them.
  - Re-run once with `--device cpu`, without any code change: both passed (1.8e-07 and 3.4e-07) and were written.
  - The other 28 passed on the GPU (largest 7.0e-05). `msoff.json` records `device` for each folder: 28 `cuda`, 2 `cpu`.
  - A difference of about 1e-04 is GPU rounding; wrong weights would give differences of about 0.1. So the two folders are kept, and comparison 4 is possible (all 30 of PC1's folders exist). This is disclosed for PC4/22.
- **`machine` in the 20 `predictions.json`** is the computer's Windows name, not `PC1`. `stage1_eval_predictions.py` has no `--machine` option and falls back to the host name because `NS_MACHINE` is not set on PC1. All 20 were made on PC1 on one GPU, and `msoff.json` says `PC1` (it was given `--machine PC1`).
- **Training took longer than plain LaBraM** (about 80-90 min per seed, against 35). Nothing failed; information only.

## Questions for the director
- Are the two `_msoff` folders made on the CPU (self-check 1.8e-07 and 3.4e-07) acceptable for comparison 4? Or should all 30 be redone on one device? PC1 kept them, because the self-check is the decided safeguard and they pass it.
- Should `stage1_eval_predictions.py` get a `--machine` option (PC4), or is the host name in `predictions.json` fine, given that this checkpoint states all 20 were made on PC1?

## Next
- No PC1 prompt is left without a checkpoint.
- PC3/08 writes the `_msoff` folders for seeds 2-4. PC4/22 scores both follow-ups (`seizure_followup.py --scores`, `hybrid_vs_labram.py --scores --ablation`).
- PC1 is free for the next release.
