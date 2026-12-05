# PC3 timing on the real package (prompt PC3/02, 3 Dec 2026)

Machine: RTX 3060 Ti 8 GB (driver 616.56), i7-9700K, 15.9 GB RAM, package on a **hard disk** (E:, `NS_DATA` read-only). No SSD.
Code: NeuroState_V2 `7c088e0` (run A cases) and `92e2d5e` (runs B / C and later; only the missing-windows fix differs, which doesn't touch run A).
Python 3.14.0, torch 2.14.1+cu130, full 32-bit, cudnn deterministic. Job: fold 0 of repeat 0, seed 0, scratch arm, 2 epochs.
Outputs: `NS_WORKSPACE\epilepsy\timing\` (speeds and memory only; no score was stored or looked at, rule 14a).

Training windows per epoch (64 per fit patient): run A 8,642 (135 fit patients), B 45,442 (710), C 118,978 (1,859).
Validation: 24 patients, 2,520 windows, about 2 s per epoch (cached after the first).

## 1. Deep models, levels 1-2 (default memory map)

Cold = first epoch after the file cache was emptied; warm = second epoch. GPU only = the same model training on random
tensors already on the GPU (no reading). Windows/s = training windows used per second (validation excluded).

| Model | Run | Cold epoch | Warm epoch | GPU only | Limit | Peak GPU (reserved) | Peak RAM |
|---|---|---|---|---|---|---|---|
| eegnet | A | 433 w/s, 0.38 min | 1,176 w/s, 0.12 min | 13,426 | reading | 0.29 GB | 2.2 GB |
| eegnet | C | 1,049 w/s, 1.92 min | 1,642 w/s, 1.21 min | 14,078 | reading | 0.29 GB | 4.9 GB |
| deep4 | A | 480 w/s, 0.34 min | 935 w/s, 0.15 min | 2,263 | reading (GPU close) | 2.66 GB | 2.2 GB |
| deep4 | C | 734 w/s, 2.74 min | 999 w/s, 1.99 min | 2,278 | reading (GPU close) | 2.66 GB | 5.0 GB |
| shallow | A | 770 w/s, 0.22 min | 1,704 w/s, 0.09 min | 22,151 | reading | 0.15 GB | 2.2 GB |
| shallow | C | 1,093 w/s, 1.85 min | 1,746 w/s, 1.14 min | 22,315 | reading | 0.15 GB | 4.9 GB |
| hybrid | A | (warm: maps read first) | 1,385 w/s, 0.11 min | 10,811 | reading (2 bands) | 0.30 GB | 3.2 GB |
| hybrid | C | (warm: maps read first) | 835 w/s, 2.38 min | 11,270 | reading (2 bands, 15 GB > RAM) | 0.30 GB | 8.4 GB |
| seqcnn | A | 876 w/s, 0.19 min | 1,732 w/s, 0.08 min | 18,243 | reading | 0.12 GB | 2.3 GB |
| seqcnn | C | 1,048 w/s, 1.93 min | 1,684 w/s, 1.18 min | 19,300 | reading | 0.12 GB | 5.0 GB |

Microstate maps (PC4's fitter, once per fold and run, shared by Level 0 and the hybrids): run A 59 s, run C 440 s.
hybrid reads `x` and `x_ms` (2 x 7.5 GB for run C), which can't stay in the file cache with 15.9 GB RAM, so its warm epoch is slower than its first.

## 2. Reading on this hard disk, EEGNet (cold / warm epoch)

| Run (fit data `x`) | Memory map (default) | `read_mode="file"` | `preload` |
|---|---|---|---|
| A (0.55 GB) | 433 / 1,176 w/s | 492 / 2,885 w/s | 2,619 / 6,091 w/s (loaded) |
| B (2.87 GB) | 939 / 1,748 w/s | 890 / 3,708 w/s | 2,440 / 5,185 w/s (loaded) |
| C (7.54 GB) | 1,049 / 1,642 w/s | 858 / 940 w/s | not loaded (7.54 GB > RAM budget): 1,302 / 1,604 w/s as memory map |

- Every model is limited by reading, not by the GPU: the warm speed reaches 7-44% of the GPU-only speed (deep4 44%, the others 7-13%).
- Run A and B fit in RAM: preload is 2.6-6x faster there (cold and warm). Run C doesn't fit (7.5 GB against a budget of max(4 GB, 25% RAM), at most 50%): the memory map is best for run C; `file` mode is worse for run C (no warm gain).
- After the SSD (decision of 2 Dec): see section 6 (measured 6 Dec 2026, PC3/03 step 5).

## 3. Side by side: EEGNet run C jobs at once (memory map)

| Jobs | Training windows/s, all jobs together | vs 1 job | Peak RAM per job |
|---|---|---|---|
| 1 | 1,280 | 1.0x | 4.9 GB |
| 2 | 2,530 | 2.0x | 4.9 GB |
| 3 | 2,782 | 2.2x | 4.7 GB (about 14 GB of 15.9 GB in all) |

Same fold, seed and data in every job, so they read the same windows in step and share the file cache: an upper
bound. Jobs of one unit and run read the same patients in the same order (same network seed), so they behave like this;
jobs of different runs would not. **2 at a time** is the safe choice on 15.9 GB RAM; 3 adds 10% and leaves under 2 GB.

## 4. Foundation model: LaBraM (chosen 3 Dec), 32-bit, batch 64

| Item | Value |
|---|---|
| Fits in 8 GB | **yes**: batch 64 peaks at 1.6-1.8 GB; batch 256 fits (5.2 GB) |
| GPU-only training speed | 829 windows/s (prediction 2,785 windows/s) |
| Expected speed in a job | about 829 w/s: GPU-bound, since this disk delivers 1,000-1,700 w/s in block reads |
| Through `train.fit` | not yet: PC2's wiring of `labram` into `build_model` / `train.py` (PC2/02 step 2a) is not on the branch. Measured through PC5's `models.foundation.build_model` directly (published weights, `amp=False`, `in_uv=50`) |

The "largest batch that fits" assumes the NVIDIA sysmem fallback is off (rule 19); this was not confirmed on PC3 when measured.

## 5. Estimated hours per confirmation unit (one fold, one seed, every compared version)

A unit: 5 small deep models x runs A-C x 2 arms (30 jobs) + LaBraM x runs A-C x 2 arms (6 jobs) + maps for 3 runs
+ Level 0 (CPU, minutes). Speeds: the warm epochs above (run B taken at run C's speed, conservative); about 2 min of
predictions per job; the pretrained arm adds 5 head epochs. Epochs per job are unknown until training: 15 (early stop)
to 40 (cap).

| Epochs per job | 1 job at a time | 2 small-model jobs side by side (LaBraM alone) |
|---|---|---|
| 15 | 10.1 h (small 7.7, LaBraM 2.2, maps 0.2) | 6.3 h |
| 25 | 15.1 h (small 11.5, LaBraM 3.4) | 9.4 h |
| 40 | 22.5 h (small 17.2, LaBraM 5.1) | 14.0 h |

About 12 units (the earlier plan) at 2 side by side: roughly 75-170 h of GPU time on this PC, all of it limited by the hard disk.
Under the 2 Dec decision PC3 takes no GPU units without an SSD; these numbers show what PC3 would do with this disk.

## 6. Run C again with the package on the SSD (PC3/03 step 5, 6 Dec 2026)

SSD: 1 TB NVMe (SanDisk SSD Plus), drive F:. Package copied from E: (robocopy, 5,167 files, 46,620,451,346 bytes,
6.4 min), `package.py --verify` passed (5,166 files match MANIFEST.sha256, 116 s), all 5,167 files read-only (a write is
refused). `NS_DATA` = `F:\NeuroState_Fast\epilepsy\data` (user environment variable, changed with the PC3 user's OK).
The copy on E: is kept for now.

Same method as sections 1 and 3: same tool, same job (fold 0 of repeat 0, seed 0, scratch arm, 2 epochs), the **same
code** (`92e2d5e`, checked out separately), same GPU and driver (616.56), cold first epoch after emptying the file cache,
warm second. Only the disk differs. Speeds and memory only; no score was stored or looked at (rule 14a).
Outputs: `NS_WORKSPACE\epilepsy\timing\ssd\`.

| Model | HDD cold / warm (section 1) | **SSD cold / warm** | SSD epoch minutes (cold / warm) | Warm gain | GPU only | Warm / GPU only | Peak GPU (reserved) | Peak RAM |
|---|---|---|---|---|---|---|---|---|
| eegnet | 1,049 / 1,642 | **2,514 / 3,706** | 0.80 / 0.54 | 2.26x | 15,191 | 24% | 0.29 GB | 4.9 GB |
| deep4 | 734 / 999 | **1,334 / 1,448** | 1.49 / 1.37 | 1.45x | 2,184 | 66% | 2.66 GB | 4.9 GB |
| shallow | 1,093 / 1,746 | **2,967 / 4,125** | 0.68 / 0.48 | 2.36x | 22,550 | 18% | 0.15 GB | 4.9 GB |
| hybrid | (no cold) / 835 | **1,514 / 1,924** | 1.33 / 1.03 | 2.30x | 10,634 | 18% | 0.30 GB | 8.0 GB |
| seqcnn | 1,048 / 1,684 | **2,866 / 3,946** | 0.72 / 0.50 | 2.34x | 18,497 | 21% | 0.12 GB | 5.0 GB |

Windows/s = training windows drawn per second. hybrid reads two bands per drawn window (`x` and `x_ms`), so its raw read
counter shows twice these numbers (3,029 / 3,848). Its HDD cold epoch was not comparable (maps were fitted first); on the
SSD the run C maps came from the PC3/02 cache (same fold, run and code), so its cold epoch is really cold.

Side by side, EEGNet run C, memory map (as section 3):

| Jobs | HDD, all jobs together | **SSD, all jobs together** | SSD vs 1 job | SSD peak RAM per job |
|---|---|---|---|---|
| 1 | 1,280 | **2,996** | 1.0x | 4.9 GB |
| 2 | 2,530 | **4,607** (2,303 + 2,304) | 1.54x | 4.7 GB |

- The SSD makes every run C job 1.5-2.4x faster: 2.3x for the light models, 1.45x for deep4.
- **deep4 is now mostly GPU-bound**: 66% of its GPU-only speed (deterministic cuDNN, checkpoint 03).
- The light models still reach only 18-24% of their GPU-only speed. The disk is no longer the main limit; most likely
  it is the per-batch reading and conversion in the main process (0 loader workers). This was not profiled.
- hybrid's run C no longer slows down in its warm epoch (HDD: 835 w/s, below its cold epoch). Peak RAM is 8.0 GB.
- 2 side by side now give 1.54x (HDD 2.0x, when each job mostly waited for the disk). 2 stays the number for PC3 (RAM).

**Hours per confirmation unit with the SSD** (section 5's method, `tools\pc3_unit_hours_ssd.py`): run C speeds from the
table above; run B at run C's speed (conservative, as before); run A, LaBraM (829 w/s, GPU-bound) and the map times as
in section 5; 2 side by side at the measured 1.54x.

| Epochs per job | 1 job at a time | 2 small-model jobs side by side (LaBraM alone) | HDD (section 5), 1 / 2 |
|---|---|---|---|
| 15 | 6.9 h (small 4.5, LaBraM 2.2, maps 0.2) | 5.3 h | 10.1 / 6.3 h |
| 25 | 10.0 h (small 6.5, LaBraM 3.4) | 7.8 h | 15.1 / 9.4 h |
| 40 | 14.8 h (small 9.4, LaBraM 5.1) | 11.5 h | 22.5 / 14.0 h |

With 2 side by side, a unit takes 5.3-11.5 h, against 6.3-14.0 h on the hard disk. At 12 units that is roughly
65-140 h of GPU time. LaBraM (1 job at a time, GPU-bound) is now 30-45% of a unit. The map times are an overestimate:
per-fold map fitting has left the job path since the template switch (5 Dec), but they are only 0.2 h.
