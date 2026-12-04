# PC2 timing on the real package (prompt PC2/02, 4 Dec 2026)

Machine: RTX 5070 12 GB (driver 610.88), 31.1 GB RAM, package on the internal SSD (C:, `NS_DATA` read-only).
Code: NeuroState_V2 `9861ca5`. Python 3.14.3, torch 2.14.1+cu130, full 32-bit, cudnn deterministic.
Job: fold 0 of repeat 0, seed 0, scratch arm, through PC3's `assemble` / `fold_maps` / `build_cfg` and PC2's `train.fit`.
Outputs: `NS_WORKSPACE\epilepsy\timing\` (`real\*.json`, `gpu_*.json`, `run_all.log`): speeds and memory only. No score
was stored, printed or looked at (rule 14a); the validation pass ran as in a real job and only its time was kept.

Training windows per epoch (64 per fit patient, from the job's config): run A 8,640 (135 fit patients), run C 118,976 (1,859).
Validation: 24 patients, about 0.1-0.4 s per epoch for the small models, 1.0-1.3 s for LaBraM.

## 1. Deep models, levels 1-2 (batch 64, default memory map)

First = first epoch of the job; warm = second epoch. The file cache was **not** emptied before the first epoch (the
package had just been unpacked and verified), so "first" is not a true cold read. GPU only = the same model training
on random tensors already on the GPU (`gpu_<model>.json`).

| Model | Run | First epoch | Warm epoch | GPU only | Warm / GPU only | Peak GPU (reserved) | Peak RAM |
|---|---|---|---|---|---|---|---|
| eegnet | A | 2,932 w/s, 0.05 min | 7,685 w/s, 0.02 min | 18,576 | 41% | 0.27 GB | 2.2 GB |
| eegnet | C | 5,187 w/s, 0.38 min | 6,608 w/s, 0.30 min | 18,576 | 36% | 0.27 GB | 4.7 GB |
| deep4 | A | 2,769 w/s, 0.05 min | 8,164 w/s, 0.02 min | 16,004 | 51% | 0.17 GB | 2.2 GB |
| deep4 | C | 5,358 w/s, 0.37 min | 6,630 w/s, 0.30 min | 16,004 | 41% | 0.17 GB | 4.8 GB |
| shallow | A | 2,929 w/s, 0.05 min | 8,541 w/s, 0.02 min | 17,130 | 50% | 0.19 GB | 2.2 GB |
| shallow | C | 5,573 w/s, 0.36 min | 6,901 w/s, 0.29 min | 17,130 | 40% | 0.19 GB | 4.8 GB |
| hybrid | A | 2,507 w/s, 0.06 min | 5,074 w/s, 0.03 min | 13,272 | 38% | 0.28 GB | 3.2 GB |
| hybrid | C | 3,568 w/s, 0.56 min | 4,131 w/s, 0.48 min | 13,272 | 31% | 0.28 GB | 8.0 GB |
| seqcnn | A | 3,073 w/s, 0.05 min | 10,389 w/s, 0.01 min | 21,827 | 48% | 0.11 GB | 2.3 GB |
| seqcnn | C | 6,211 w/s, 0.32 min | 8,009 w/s, 0.25 min | 21,827 | 37% | 0.11 GB | 4.9 GB |

Microstate maps (PC4's fitter, once per fold and run): run A 33 s, run C 225 s.

- **Limit: getting batches to the GPU, not the GPU.** Warm epochs reach 31-51% of the GPU-only speed. The run C data
  (7.5 GB for `x`, 15 GB for hybrid's two bands) fits in the file cache with 31 GB RAM, so this is the CPU side of
  batch assembly (indexing the memory map, copying to the GPU), not the SSD. GPU utilisation itself was not logged.
- All small models are 3-7x faster than on PC3 (hard disk); deep4 most of all (6,630 vs 999 w/s in run C).

## 2. Side by side: EEGNet run C jobs at once

| Jobs | Training windows/s, all jobs together (warm) | vs 1 job | Peak RAM per job |
|---|---|---|---|
| 1 | 6,784 | 1.00x | 4.7 GB |
| 2 | 9,651 | 1.42x | 4.7 GB |
| 3 | 11,219 | 1.65x | 4.7 GB (about 14 GB in all of 31 GB) |

Same fold, seed and data in every job (they share the file cache): an upper bound, as on PC3. Peak GPU stays at
0.27 GB per job. **3 small-model jobs at a time** fit easily in RAM, including a hybrid run C job (8 GB).

## 3. Foundation model: LaBraM (chosen 3 Dec), 32-bit

| Item | Value |
|---|---|
| Precision | 32-bit (3 Dec decision; the prompt's bf16 lapsed with it) |
| Through `train.fit`, batch 64, run A | head phase 1,800 w/s (0.08 min), full fine-tuning 1,248 w/s (0.12 min) |
| Through `train.fit`, batch 64, run C | head phase 2,995 w/s (0.66 min), full fine-tuning 1,267 w/s (1.56 min) |
| GPU only, full training | batch 64: 1,375 w/s (1.47 GB); 128: 1,746 (2.98 GB); 256: 1,750 (5.19 GB); 384: 1,704 (7.69 GB); 512: 1,736 (10.12 GB) |
| Largest batch that fits | 512 (10.1 GB of 12 GB); not tried above 512 |
| Prediction | about 5,200 w/s (batch 256, GPU only) |
| Peak in a job (batch 64) | 1.51 GB GPU reserved; RAM 2.4 GB (A), 5.0 GB (C) |
| Limit | the GPU: the real job reaches 92% of the GPU-only speed at batch 64 |

Batch 128-512 would make the full phase about 27% faster (GPU only), if the director allows a batch other than 64.
The "largest batch" assumes the NVIDIA sysmem fallback is off (rule 19); not confirmed on PC2.
CBraMod was not timed (LaBraM is the chosen model).

## 4. Estimated hours per confirmation unit (one fold, one seed, every compared version)

Same method as `PC3/units/timing.md`: a unit is 5 small deep models x runs A-C x 2 arms (30 jobs) + LaBraM x runs A-C
x 2 arms (6 jobs) + maps for 3 runs + Level 0 (CPU, minutes). Warm epochs above; run B (45,442 windows) scaled from
run C's speed; 2 min of predictions per job (PC3's assumption, not measured here); the pretrained arm of the small
models and both LaBraM arms add 5 head epochs (`head_epochs` = 5). Epochs per job unknown until training: 15 to 40.

Minutes per epoch, runs A + B + C together: small models 2.34 (A 0.10, B 0.62, C 1.62); LaBraM 2.33 (A 0.14,
B 0.61, C 1.58); LaBraM head epoch 0.99. Maps for 3 runs about 6 min.

| Epochs per job | 1 job at a time | 3 small-model jobs side by side (LaBraM alone) |
|---|---|---|
| 15 | 4.0 h (small 2.4, LaBraM 1.5, maps 0.1) | 3.1 h |
| 25 | 5.6 h (small 3.1, LaBraM 2.3) | 4.3 h |
| 40 | 7.9 h (small 4.3, LaBraM 3.5) | 6.2 h |

Small-model time side by side = small time / 1.65. Running small jobs next to a LaBraM job was not measured.
About 23 units (PC2's share in `PC2/CLAUDE.md`) at 3 side by side: roughly 70-145 h of GPU time.
