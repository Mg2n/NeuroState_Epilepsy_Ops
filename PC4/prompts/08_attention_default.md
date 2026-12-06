# PC4 / 08: gated attention as the default pool, and guards

Phase: 2
Depends on: `PC4/checkpoints/07_labram_ms_code.md`; `shared/DECISIONS.md` has the 6 Dec entry "screening trained with mean pooling"
Writes code to: NeuroState_V2 `train.py` (PC2's), `run_job.py` (PC3's), `merge.py` (yours), `package.py` (PC1's), and tests. PC4 is the code PC (6 Dec); list every changed function per file.

## Goal

Make Study 1 and Study 2 train with the preregistered gated attention pooling, and make it impossible to miss again.

## Steps

1. Pull NeuroState_V2 (branch head).
2. **`train.DEFAULTS["pool"] = "attention"`**, and `run_job.FALLBACK_CFG` the same. Keep `"mean"` available only if a job ID or cfg asks for it explicitly.
3. **Record:** every job's `results.json` has `cfg.pool` (check it is already there; add it if not).
4. **Guard in `merge.py`:** any deep job of Study 1 (`scr_`, `conf_`) or Study 2 (`s2scr_`, `s2conf_`) whose `cfg.pool` is not `attention`, or that has no `cfg.pool`, is a **problem** in the completeness merge (counted and listed by job ID, no scores). Superseded runs (an original with a `_rerun1`) don't count as problems. Test both cases.
5. **Attention mode check:** on the fake package, one short `fit` per deep model (eegnet, deep4, shallow, hybrid, seqcnn, labram, labram_ms) in attention mode runs and predicts. Then, on PC4's real core package, run A fold 0 train patients only, one epoch per model where it fits in 6 GB (skip LaBraM / LaBraM-MS if they don't, and say so): seconds per epoch and peak GPU memory, **no validation or test scores**.
6. **`package.py --apply-patch --core`** (moved from PC1, 5 Dec): applies a patch to a core-only package and verifies with the core MANIFEST. Test it.
7. Whole suite with `--basetemp`; commit, push, record the hash. **This commit is the job commit of the attention rerun.**

## Checkpoint must include

- Commit hash; changed functions per file; the step 5 table; test counts.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
