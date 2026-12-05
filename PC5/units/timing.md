# PC5 timing on the real package (prompt PC5/02, 5 Dec 2026)

Machine: RTX 4070 SUPER 12 GB (driver 610.88, sysmem fallback **off**), AMD Ryzen 9 7900X3D, 95.1 GB RAM, package on an NVMe SSD (E:, `NS_DATA` read-only).
Code: NeuroState_V2 `ffc58da`. Python 3.14.6, torch 2.14.1+cu130, full 32-bit, cudnn deterministic, TF32 off.
Job: fold 0 of repeat 0, seed 0, scratch arm, through PC3's `assemble` / `fold_maps` / `build_cfg` and PC2's `train.fit`, batch 64, default memory map.
Outputs: `NS_WORKSPACE\epilepsy\timing\` (`real_*.json`, `side*.json`, `gpu.json`, `deep4_b64.json`): speeds and memory only. No score was stored, printed or looked at (rule 14a). Epoch times are taken when `fit` saves progress after each epoch, so they **include the validation pass** (24 patients).

Training windows per epoch (64 per fit patient): run A 8,640 (135 fit patients), run C 118,976 (1,859); run B 45,442 (PC2's count, taken at run C's speed).

## 1. Deep models on real data (batch 64)

First = first epoch of the job; warm = second. The file cache was not emptied before the first epoch.

| Model | Run | First epoch | Warm epoch | GPU only (batch 64) | Peak GPU (reserved) | Peak RAM |
|---|---|---|---|---|---|---|
| eegnet | A | 2,845 w/s, 0.05 min | 7,720 w/s, 0.02 min | 27,354 | 0.27 GB | 2.0 GB |
| eegnet | C | 5,841 w/s, 0.34 min | 7,139 w/s, 0.28 min | 27,354 | 0.27 GB | 4.6 GB |
| deep4 | A | 1,298 w/s, 0.11 min | 2,133 w/s, 0.07 min | **2,519** | 3.21 GB | 2.1 GB |
| deep4 | C | 1,931 w/s, 1.03 min | 2,042 w/s, 0.97 min | **2,519** | 3.21 GB | 4.6 GB |
| shallow | A | 3,044 w/s, 0.05 min | 10,273 w/s, 0.01 min | - | 0.14 GB | 2.1 GB |
| shallow | C | 6,840 w/s, 0.29 min | 8,746 w/s, 0.23 min | - | 0.14 GB | 4.6 GB |
| hybrid | A | 2,268 w/s, 0.06 min | 4,817 w/s, 0.03 min | - | 0.28 GB | 3.0 GB |
| hybrid | C | 3,797 w/s, 0.52 min | 4,287 w/s, 0.46 min | - | 0.28 GB | 7.9 GB |
| seqcnn | A | 3,185 w/s, 0.05 min | 9,480 w/s, 0.02 min | - | 0.11 GB | 2.1 GB |
| seqcnn | C | 6,475 w/s, 0.31 min | 8,068 w/s, 0.25 min | - | 0.11 GB | 4.6 GB |

Microstate maps (PC4's fitter through `J.fold_maps`, once per fold and run): run A about 32 s, run C about 43 s (job wall time minus fit time). Seqcnn reused hybrid's cached maps.

**Deep4 is slow on this GPU**, as on PC3. GPU only at batch 64 (`deep4_b64.json`, 15 warm-up + 60 timed steps):

| cuDNN setting | Training | Prediction (batch 64) | Peak GPU allocated |
|---|---|---|---|
| As in `train.py` (deterministic, benchmark off, TF32 off) | **2,519 w/s** | 2,659 w/s | 1.61 GB |
| For comparison only: `cudnn.benchmark = True`, non-deterministic | 24,699 w/s | 103,951 w/s | 2.40 GB |

So deterministic cuDNN picks a slow Deep4 algorithm on PC5's Ada card (compute 8.9) as on PC3's Ampere card, but not on PC1 / PC2 (Blackwell: 8,284 / 16,004 w/s). The network is the same (fingerprint below).

## 2. Side by side: EEGNet run C jobs at once

| Jobs | Training windows/s, all jobs together (warm) | vs 1 job | Peak RAM per job | Peak GPU per job |
|---|---|---|---|---|
| 1 | 7,139 | 1.00x | 4.6 GB | 0.27 GB |
| 2 | 8,942 (4,472 / 4,470) | 1.25x | 4.6 GB | 0.27 GB |
| 3 | 10,835 (3,580 / 3,587 / 3,669) | 1.52x | 4.6 GB | 0.27 GB |

Same fold, seed and data in every job (shared file cache): an upper bound. RAM is no limit (95 GB). Whether the side-by-side results are byte-identical to a single run was not checked here (PC2 checked it on its PC).

## 3. LaBraM (chosen 3 Dec), 32-bit, batch 64, `in_uv = 1`

| Item | Value |
|---|---|
| Run A, through `train.fit` | head epoch 1,418 w/s (0.10 min, first epoch of the job); whole-network epoch 1,175 w/s (0.12 min) |
| Run C, through `train.fit` | head epoch 3,162 w/s (0.63 min); whole-network epoch 1,319 w/s (1.50 min) |
| GPU only, whole network, batch 64 | 1,658 w/s (published weights loaded); prediction 5,306 w/s at batch 256 |
| Peak in a job | 1.51 GB GPU reserved; RAM 2.2 GB (A), 4.8 GB (C) |
| Limit | the GPU: run C reaches 80% of the GPU-only speed, validation included |

PC2 (RTX 5070) for comparison: 1,248 (A) / 1,267 (C) w/s whole network, 1.51 GB.

## 4. Model fingerprints (format of `shared/DECISIONS.md`, 4 Dec)

`build_model(name, dropout=0.5)`, LaBraM `build_model("labram", pretrained=False, in_uv=1.0, amp=False)`; SHA-256 of the sorted (name, shape) list. **All six equal PC1/11's table.**

| Model | Parameters | Tensors | SHA-256 |
|---|---|---|---|
| eegnet | 1,922 | 21 | `718f67b6f9f1...` = PC1 |
| deep4 | 275,802 | 28 | `78e82fc855c9...` = PC1 |
| shallow | 33,762 | 10 | `038f7f5cdd66...` = PC1 |
| hybrid | 8,370 | 36 | `850fea519e12...` = PC1 |
| seqcnn | 6,450 | 17 | `7579cea0adbf...` = PC1 |
| labram | 5,820,338 | 223 | `dae5e8cf6287...` = PC1 |

## 5. Estimated hours per confirmation unit (one fold, one seed, every compared version)

Same method as `PC2/units/timing.md` and `PC3/units/timing.md`: a unit is 5 small deep models x runs A-C x 2 arms (30 jobs) + LaBraM x runs A-C x 2 arms (6 jobs) + maps for 3 runs + Level 0 (CPU, minutes). Warm epochs above (validation included); run B at run C's speed; 2 min of predictions per job (PC3's assumption, not measured); the pretrained arm of the small models and both LaBraM arms add 5 head epochs (LaBraM's head epochs at their measured speed, the small models' at their warm speed). Epochs per job are unknown until training: 15 to 40.

Minutes per epoch, runs A + B + C together: eegnet 0.40, **deep4 1.41**, shallow 0.33, hybrid 0.67, seqcnn 0.35; LaBraM 2.20 (head epoch 0.97). Maps for 3 runs about 2 min.

| Epochs per job | 1 job at a time | 3 small-model jobs side by side (LaBraM alone) |
|---|---|---|
| 15 | 4.3 h (small 2.8, LaBraM 1.5, maps 0.03) | 3.4 h |
| 25 | 6.1 h (small 3.9, LaBraM 2.2) | 4.8 h |
| 40 | 8.8 h (small 5.5, LaBraM 3.3) | 6.9 h |

Small-model time side by side = small time / 1.52 (measured with EEGNet only; deep4 side by side not measured). Deep4 alone is about 1.5 h of the small-model time at 25 epochs. Nothing ran next to a LaBraM job (4 Dec).
About 23 units (PC5's share in `PC5/CLAUDE.md`) at 3 side by side: roughly 77-159 h of GPU time (100-203 h one job at a time).
