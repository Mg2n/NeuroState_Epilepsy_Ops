# PC3: Study 1 confirmation, seeds 2-4 (levels 1-3)

Phase: 3 (confirmation)
Depends on: `PC3/checkpoints/06_screening_attention.md`; `PC1/checkpoints/20_stage1_hybrid_seeds.md` (DONE); `shared/DECISIONS.md` has the 7 Dec entry "Study 1 screening choice"
Writes code to: nothing

## Goal

Run this PC's Study 1 confirmation units: seeds 2-4 x repeats 0-2 x folds 0-4. Each unit (r, f, k) holds 6 jobs, both arms of each level's winner (decided 7 Dec):

| Level | Model | Run | Arms |
|---|---|---|---|
| 1 | `shallow` | A | `scratch`, `pre` |
| 2 | `hybrid` | B | `scratch`, `pre` |
| 3 | `labram` | A | `scratch`, `pre` |

**Rule 14a: no validation or test number is read, printed or written**, whatever anyone relays.

## Steps

1. Check out NeuroState_V2 **`62a949d`**; record it; `train.DEFAULTS['pool']` must print `attention`.
2. **Stage 1 checkpoints for seeds 2-4** (`pre` arm of seed k starts from stage 1 seed k): shallow seeds 2-4 are on PC3; download `stage1/s1_hybrid_s2_*`, `_s3_*`, `_s4_*` (PC1), `stage1/s1_labram_s2_*` (PC2), `s1_labram_s3_*`, `s1_labram_s4_*` (PC5) and unpack into `NS_CKPT`. Check every archive part and every `.pt` against the SHA-256 in the trainer's checkpoint (shallow: PC1/13 seed 0, PC3/04 seeds 1-4; hybrid: PC1/14 seed 0, PC1/20 seeds 1-4; labram: PC1/13 seed 0, PC2/04 seeds 1-2, PC5/03 seeds 3-4). Team password (rule 5a).
3. Inputs on this PC, check only: the package with the TUEG Y patch (`--verify` = PC1/15's MANIFEST SHA-256) and the study template.
4. **Claim** the units in `PC3/units/claims.md` (`conf_r<r>_f<f>_s<k>`).
5. **Jobs:** `conf_<model>_<run>_r<r>_f<f>_s<k>_<arm>`. Order: **level 1 for all your units, then level 2, then level 3** (preregistration: released level by level). Up to 2 small-model jobs side by side (RAM). LaBraM runs alone. Check the first finished job's `results.json`: `cfg.pool` = `attention`, commit `62a949d`.
6. **Report only:** per job finished / failed, best epoch, epochs run, minutes; wall time per level; a completeness-only merge of your `conf_` jobs (newest `merge.py`, no `--scores`): expect all done, 0 problems.
7. **Send** after each level: `pred_PC3_conf_L<level>_<date>.7z` (job folders without `progress.pt*`) into `NeuroState_Transfer/predictions/` with the **team** password, `7z t` first; part SHA-256s in the checkpoint.
8. If the prompt would pass 48 hours, finish whole levels, send them, write PARTIAL, and stop.

## Checkpoint must include

- Commit; stage 1 checks; job table per level (no scores); wall times; merge result; archive SHA-256s.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
