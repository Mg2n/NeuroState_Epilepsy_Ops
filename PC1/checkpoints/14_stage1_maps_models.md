# Checkpoint: PC1 / 14_stage1_maps_models

Status: DONE
Date and time: 2026-12-05 21:35
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: faf2ac7 (branch claude/zealous-hawking-8ht0u0; `dirty: false` in both results.json)
Ops repo commit at start: ebc5bf5

**Headline:** stage 1 now uses the study template. `s1_hybrid_s0` and `s1_seqcnn_s0` finished and were scored once on TUSZ eval.
- **hybrid:** eval window AUC 0.922.
- **seqcnn:** eval window AUC 0.555, close to chance. A check found no bug (see *Numbers*).
- Both checkpoints were uploaded encrypted to `NeuroState_Transfer/stage1/`.

## What was done
- **NeuroState_V2:** pulled `47f7f23` (PC4/04's template switch in `jobs.py` and Level 0).
- **`stage1.py`** (`faf2ac7`):
  - `stage1_maps` / new `stage1_maps_with_record` return the pinned study template, loaded with `load_template(sha256=TEMPLATE_SHA256)`. A missing file or another SHA-256 raises.
  - `run_s1_job` loads it before training, so a wrong template stops the job before any epoch, and logs the SHA-256.
  - No map fit, and no `maps_s1_tusz_train.npy` read or written. `MAPS_FILE`, `MAX_MAP_PEAKS` and `PEAKS_PER_WINDOW` are removed.
  - Backfitting: every sample of the derived `x_ms` is backfitted inside the models (as before: |r| traces for hybrid, argmax labels for seqcnn, no smoothing).
  - Records: every s1 checkpoint (`info.maps`) and `results.json` (`maps`, `fit.maps`) record the source, file name, SHA-256 and backfit rule.
  - A stand-in fitter is accepted on fake packages only (as `jobs.fold_maps_with_record`).
  - Untouched: `jobs._pc4_map_fitter` (PC3's file) now has no caller. It was left as is.
- **Old cache:** with the PC1 user's OK, deleted PC1's `NS_RESULTS\maps\maps_s1_tusz_train.npy` (432 bytes, from 4 Dec, SHA-256 `f05c7c1ac80d...`). The folder is now empty.
- **The jobs:** ran `s1_hybrid_s0`, then `s1_seqcnn_s0`, one at a time through `python -m experiments.epilepsy.run_job --job s1_<model>_s0 --machine PC1`. Both exited with code 0, without resume or rerun. The template is the local file `NS_WORKSPACE\epilepsy\templates\study_template.json`, SHA-256 `7c321de26a05...`, the pinned one.
- **seqcnn check:** seqcnn stayed near chance, so a sanity check was run (aggregate only, scratch script, not committed).
- **Upload:** each checkpoint was packed as its own encrypted 7z. The PC1 user ran the command and typed the password; 7-Zip reported "Everything is Ok" twice.
- No diagnosis data were read.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Hybrid checkpoint | `NS_CKPT\s1_hybrid_s0.pt` | 46,796 bytes | `7fe3e7943c1f` |
| Seqcnn checkpoint | `NS_CKPT\s1_seqcnn_s0.pt` | 33,389 bytes | `13b18a78052a` |
| Results per job (not in git) | `NS_RESULTS\s1_<model>_s0\` (`results.json`, `s1_metrics.csv`, `log.txt`) | 2 folders | – |
| Code | NeuroState_V2 `experiments/epilepsy/stage1.py`, `tests/test_stage1.py` | 2 files | commit `faf2ac7` |

Full checkpoint SHA-256s:
- hybrid: `7fe3e7943c1f486feb79997a422f9e44e844cd27a9ec9c583842009d0fce71c1`
- seqcnn: `13b18a78052aed5dc5e3c1eb0bd453a40dc73a6c4a577ae2f9fc17a840439cf8`

The hashes on disk match `checkpoint.sha256` in each `results.json`.

## Numbers that matter

All numbers come from `NS_RESULTS\s1_<model>_s0\results.json`. Aggregate only.

**Data and settings:** same as PC1/13.
- Split lock `576f979556c2`; TUSZ train 541 patients, dev 47, eval 43.
- Training: batch 64, lr 1e-3, max 40 epochs, patience 8.
- Event scoring: threshold 0.5, 8 s minimum, any-overlap.
- `maps` in both files: source "study template", SHA-256 `7c321de26a05aac537019f28db895e093ca5ce0df33611a4bdb43d5a5ffbae5b`, shape [4, 19].

| Model | Best epoch / epochs run | Fit minutes | TUSZ dev window AUC | Dev event sensitivity | Dev FA/24h | **TUSZ eval window AUC** | Eval event sensitivity (detected / 344) | Eval FA/24h |
|---|---|---|---|---|---|---|---|---|
| hybrid | 7 / 15 | 18.5 | 0.920 | 0.660 | 104.1 | **0.922** | 0.651 (224) | 68.3 |
| seqcnn | 2 / 10 | 5.4 | 0.548 | 0.458 | 1,279.1 | **0.555** | 0.567 (195) | 1,212.9 |

For reference, PC1/13 eval window AUC:
- eegnet 0.907
- shallow 0.923
- deep4 0.901
- labram 0.936

The detector choice (`labram`, dev AUC 0.936) is unchanged: hybrid's dev AUC 0.920 is below it.

**Wall time per job,** including scoring: hybrid 20.7 min, seqcnn 6.5 min.

**seqcnn learned almost nothing.**
- Training loss went from 0.688 to 0.678 over 10 epochs, against ln 2 = 0.693 for chance.
- Dev AUC: 0.548 at epoch 1, the best was epoch 2, then 0.52-0.54.

**Sanity check** (scratch script, TUSZ train → dev windows). The features are computed from the same labels seqcnn sees: study template, argmax |r| on every `x_ms` sample, no smoothing.
- **Windows used:** a sample per patient, 34,573 train windows (13,089 seizure) and 5,152 dev windows (3,272 seizure).
- **Six simple features:** occupancy of maps 1-4, switches per second, mean max |r|. A logistic regression on them gives **dev AUC 0.575**.
- **Single features** (AUC on dev):
  - occupancy of map 1: 0.374, i.e. 0.626 inverted;
  - maps 2-4: 0.58 / 0.57 / 0.47;
  - switches per second: 0.50;
  - mean max |r|: 0.50.
- **Label switching:** about 33 switches per second (per-sample labels without smoothing), the same in seizure and background windows.
- **The checkpoint itself:**
  - its maps equal the template;
  - its dev probabilities are spread out (1st / 50th / 99th percentile 0.32 / 0.47 / 0.64), so the network isn't stuck on one output.
- **Conclusion:** the unsmoothed per-sample label sequence carries little seizure information. seqcnn's 0.55 matches that. No code fault was found.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate counts and metrics only, no patient IDs, names only, no password |
| Tests: whole suite (`pytest experiments/epilepsy/tests`, `--basetemp` in the workspace, `NS_RESULTS` / `NS_CKPT` / `NS_DATA` unset) at `faf2ac7` | 333 passed, 0 failed, 5 skipped |
| One test needed a rerun | `test_pool_claims_earliest_wins` failed in the full run only because git was not on that shell's PATH (as in PC1/12), then passed with git on PATH |
| `test_stage1.py` | 25 passed (was 19). New tests: the template is loaded and recorded for hybrid and seqcnn (checkpoint `info.maps` and `load_stage1`); nothing is cached; a wrong SHA-256 or missing file stops `stage1_maps` and `fit_stage1`; the stand-in is refused on a real package; `run_s1_job` records the template in `results.json`, `fit.maps`, the checkpoint and the log; a wrong template fails the job before a checkpoint is written |
| Job log shows the template before training | yes: "maps: study template study_template.json (SHA-256 7c321de26a05), every x_ms sample backfitted" |
| Both jobs `status: done`, exit 0, `resumed: false`, `eval_scored: true` | yes |
| Checkpoint hash on disk = `results.json` | yes, 2 / 2 |
| Archives can't be listed without the password | yes: 7-Zip refuses both (exit 2) |

## Code pushed to NeuroState_V2
- `faf2ac7`: stage 1 uses the pinned study template for hybrid and seqcnn.
  - No map fit or cache.
  - Template recorded in every s1 checkpoint and `results.json`.
  - Stand-in for fake packages only.
  - Tests.

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Sent** to `NeuroState_Transfer/stage1/`: one part per archive, written by Drive for desktop at 21:25.

| Archive | Contents | Bytes | SHA-256 |
|---|---|---|---|
| `s1_hybrid_s0_2026-12-05.7z` | `s1_hybrid_s0.pt` | 35,650 | `48cda7ea15ea4d92006cdb2b8d024d47e35a345cf900ccbc3a61090678feee33` |
| `s1_seqcnn_s0_2026-12-05.7z` | `s1_seqcnn_s0.pt` | 26,850 | `a82c16f52c699fd4280bb854f01442dd065e8b71faa89130313906b0700f29de` |

- **Packing:** `7z a -t7z -mhe=on -mx=1 -p`. The PC1 user typed the password at the 7-Zip prompt.
- **Space:** about 528 GB free on the Drive volume.
- **Not checked:** nobody confirmed in the Drive web page that the cloud copies finished (62 KB in total).

## Problems and deviations
- **seqcnn stage 1 is near chance** (dev 0.548, eval 0.555). This is reported as it came out; the job did not fail, so nothing was changed. See question 1.
- **Old cache file deleted** only after the PC1 user said yes.

## Questions for the director
1. **seqcnn's pretrained arm.** Stage 1 seqcnn reached only dev AUC 0.548. Its seed 0 checkpoint is nearly an untrained network with a seizure head.
   - Should seqcnn's "with stage 1 pretraining" arm still be screened as planned? It is preregistered, so PC1 assumes yes.
   - Should PC3's stage 1 seeds 1-4 of seqcnn still be trained?
   - No smoothing is preregistered, so PC1 changed nothing. The labels switch about 33 times a second.
2. **`jobs._pc4_map_fitter`** (PC3's file) has no caller any more since this change. Leave it or remove it?

## Next
- `PC1/15_tuegy_seizure_cut` (released 5 Dec).
