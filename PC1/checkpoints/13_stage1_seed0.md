# Checkpoint: PC1 / 13_stage1_seed0

Status: DONE
Date and time: 2026-12-05 15:25
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: 4819e13 (branch claude/zealous-hawking-8ht0u0; later than `ffc58da`; `dirty: false` in every results.json)
Ops repo commit at start: 233b01d

**Headline: all four stage 1 seed 0 jobs finished.**
- Each one was scored once on TUSZ eval.
- **Detector for TUEG Y: `labram`.** It has the highest TUSZ dev window AUC, 0.936. The detector has not been run yet.
- All four checkpoints were uploaded encrypted to `NeuroState_Transfer/stage1/`.

## What was done
- **LaBraM weights:** downloaded with the PC1 user's OK to `NS_WORKSPACE\epilepsy\foundation_weights\labram-base.pth`, 96,612,769 bytes.
  - SHA-256 `7c50583826afac76c4ab18f43d958df40496c8229accc09ed6a227c9bb57c37c`, which matches PC5/01's pinned value.
  - The LaBraM tests passed with the weights in place: 16 passed.
- **Before starting:** `NS_CKPT` held no `s1_*.pt` files.
- **The jobs:** `s1_eegnet_s0`, `s1_shallow_s0`, `s1_deep4_s0` and `s1_labram_s0`.
  - They ran one at a time through `python -m experiments.epilepsy.run_job --job s1_<model>_s0 --machine PC1`.
  - Nothing ran next to LaBraM.
  - Every job exited with code 0, and none needed a rerun.
- **Start weights** (from `start_weights` in each `results.json`):
  - CNNs: random init with net seed 0.
  - LaBraM: the published weights (219 tensors loaded). The two `fc_norm` tensors of the new head started fresh. The pretraining-only `lm_head`, `mask_token` and `norm` tensors were not used.
- **Detector:** picked by TUSZ dev window AUC only (step 4).
- **Upload:** each checkpoint was packed as its own encrypted 7z archive. The PC1 user ran the command and typed the password; 7-Zip reported "Everything is Ok" four times.
- No diagnosis data were read.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| EEGNet checkpoint | `NS_CKPT\s1_eegnet_s0.pt` | 15,548 bytes | `128b81c98f50` |
| Shallow checkpoint | `NS_CKPT\s1_shallow_s0.pt` | 139,797 bytes | `09fd9cd19be3` |
| Deep4 checkpoint | `NS_CKPT\s1_deep4_s0.pt` | 1,115,261 bytes | `e2a45f2f2b05` |
| LaBraM checkpoint | `NS_CKPT\s1_labram_s0.pt` | 23,347,945 bytes | `d00356df88bf` |
| Results per job (not in git) | `NS_RESULTS\s1_<model>_s0\` (`results.json`, `s1_metrics.csv`, `log.txt`) | 4 folders | – |
| LaBraM published weights (not in git) | `NS_WORKSPACE\epilepsy\foundation_weights\labram-base.pth` | 96,612,769 bytes | `7c50583826af` |

Full checkpoint SHA-256s:
- eegnet: `128b81c98f50675f59d8c6d4d87eaa36c7f10d8547e4da5e23b6ebf735315c44`
- shallow: `09fd9cd19be3349fba2c8858139bc3cf95638e8a70bff5fd635580e6940c77b2`
- deep4: `e2a45f2f2b057179c9e5fbd6922ecbdec66726d7789adab5515aec51b662e82d`
- labram: `d00356df88bf0a7b32811e25bcc4b179aba594e0614de49473e028f7f097df9f`

The file hashes on disk match the `checkpoint.sha256` recorded in each `results.json`.

## Numbers that matter

All numbers come from `NS_RESULTS\s1_<model>_s0\results.json` (`fit` and `scores`). Aggregate only.

**Data**, the same for every job:
- Split lock `576f979556c2`.
- TUSZ train: 541 patients, with 24,544 seizure windows and 585,250 background windows.
- Each epoch draws 49,088 training windows.
- TUSZ dev: 47 patients, 333,452 windows, 430 seizure events, 364.0 background hours.
- TUSZ eval: 43 patients, 102,150 windows, 344 seizure events, 107.2 background hours.

**Settings:**
- batch 64, lr 1e-3, max 40 epochs;
- early stopping on dev window AUC, patience 8;
- LaBraM: 5 head-only epochs (lr 1e-3), then full fine-tuning (lr 1e-4).

**Event scoring:** threshold 0.5, 8 s minimum, any-overlap, 4 s windows, summed over patients.

| Model | Best epoch / epochs run | Fit minutes | TUSZ dev window AUC | Dev event sensitivity | Dev FA/24h | **TUSZ eval window AUC** | Eval event sensitivity (detected / 344) | Eval FA/24h |
|---|---|---|---|---|---|---|---|---|
| eegnet | 10 / 18 | 9.5 | 0.913 | 0.805 | 195.9 | 0.907 | 0.703 (242) | 164.6 |
| shallow | 9 / 17 | 12.0 | 0.914 | 0.900 | 392.8 | 0.923 | 0.791 (272) | 409.4 |
| deep4 | 3 / 11 | 6.4 | 0.914 | 0.721 | 128.2 | 0.901 | 0.645 (222) | 85.1 |
| **labram** | 7 / 15 | 34.5 | **0.936** | 0.888 | 229.3 | **0.936** | 0.753 (259) | 282.6 |

**Detector choice (step 4): `labram`.**
- It has the highest TUSZ dev window AUC: 0.936, against 0.914 for the next best (shallow and deep4).
- It also has the highest eval AUC, but eval was not used for the choice.

**Wall time per job,** including scoring (from the run's console output):
- eegnet 10.1 min
- shallow 13.0 min
- deep4 7.2 min
- labram 36.7 min
- total 67 min

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate counts and metrics only, no patient IDs, names only |
| Tests | LaBraM tests with the downloaded weights: 16 passed. Suite at `4819e13` (checkpoint 12a): 318 passed, 7 skipped. No code changed in this prompt |
| LaBraM weights SHA-256 = pinned value | yes (`7c50583826af...`) |
| Every job `status: done`, exit code 0, `resumed: false` | yes, 4 / 4 |
| Code commit recorded and clean | `4819e13`, `dirty: false` in all four |
| Seed 0 eval scored exactly once | yes (`eval_scored: true`, one run per job) |
| Checkpoint hash on disk = hash in `results.json` | yes, 4 / 4 |
| Archives can't be listed without the password (`-mhe=on`) | yes: 7-Zip refuses all four (exit 2) |

## Code pushed to NeuroState_V2
none (no job failed)

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Sent** to `NeuroState_Transfer/stage1/`: one part per archive, written by Drive for desktop at 15:17.

| Archive | Contents | Bytes | SHA-256 |
|---|---|---|---|
| `s1_eegnet_s0_2026-12-05.7z` | `s1_eegnet_s0.pt` | 9,728 | `dc221074533d1ebd4b520b2a3143ac68a1467b359e7d4b83a61ea8bbc01fcb28` |
| `s1_deep4_s0_2026-12-05.7z` | `s1_deep4_s0.pt` | 1,039,058 | `f43dc637b97e10ed5fabd5f869ea93ca1bc610ad6869168104d4e7fe42cdc166` |
| `s1_shallow_s0_2026-12-05.7z` | `s1_shallow_s0.pt` | 128,226 | `c534dd229a6baba886495662294face7edb1f300d58622fe947383f8992e2d6f` |
| `s1_labram_s0_2026-12-05.7z` | `s1_labram_s0.pt` | 21,700,339 | `9b780e9913cf908f8265740dab4027524dfd16554c0d9571b61515779f91159b` |

- **Packing:** `7z a -t7z -mhe=on -mx=1 -p`, run by the PC1 user, who typed the password.
- **Space:** about 578 GB free on the Drive volume before the upload, against 23 MB of archives.
- **For receivers:** check each part against the SHA-256 above. After extracting, check the `.pt` against the checkpoint SHA-256s in *Outputs*.
- **Not checked:** nobody confirmed in the Drive web page that the cloud copies finished. At 23 MB in total, they upload within a minute or two.

## Problems and deviations
- **Run order:** eegnet, shallow, deep4, labram, instead of the prompt's list order. They still ran one at a time, so nothing else changes.
- **False alarms at the fixed threshold are high for every model** (eval 85-409 per 24 h).
  - These are raw window outputs at threshold 0.5 with an 8 s minimum. No smoothing or threshold tuning was applied, as the prompt specifies.
  - Event-level numbers are therefore far from clinical detector levels. The window AUCs are the comparison the prompt asks for.
  - This matters for the TUEG Y detector run. See question 1.
- **LaBraM dev AUC swings after its best epoch** (0.936 at epoch 7, then 0.88-0.93) while the training loss keeps falling. Early stopping kept epoch 7.

## Questions for the director
1. **Detector threshold for TUEG Y.** With threshold 0.5, LaBraM gives about 283 false alarms per 24 h on TUSZ eval.
   - Before the detector is run over TUEG Y, should its threshold or smoothing be set on TUSZ dev? One example: the threshold that gives a target false-alarm rate on dev.
   - Or does the seizure cut use window probabilities at 0.5 as specified?

## Next
- `PC1/14_stage1_maps_models` (hybrid and seqcnn with the study template).
- It depends on `PC4/checkpoints/04_template_switch.md` being DONE. Until then PC1 is waiting.
