# Checkpoint: PC1 / 11_koenig_template

Status: DONE
Date and time: 2026-12-04 19:10
Machine: PC1 (RTX 5070, 12 GB)
Who ran it: Mohammed
NeuroState_V2 commit used: 1f44b4a (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: 1b5949f

## What was done
- Pulled NeuroState_V2 to `1f44b4a`.
- **Koenig template:** the PC1 user OK'd the download. `koenig_template --fetch` downloaded the pinned `Koenig2002.set`, checked its SHA-256 and wrote the 19-channel JSON to `NS_WORKSPACE\epilepsy\templates\` (not in git).
- **Model fingerprint:** the six models from `build_model` with random weights. LaBraM was built with `pretrained=False`, because its published weights aren't on PC1 yet. Deep4 was also timed GPU-only at batch 64.
- **Stage 1 maps:** `stage1.stage1_maps` on the 541 TUSZ training patients with the shared map function (`fit_fold_maps`: 200,000-peak cap, Koenig A-D order), map seed 0. Cached as `stage1.py` does, at `NS_RESULTS\maps\maps_s1_tusz_train.npy`.
  - The run also filled the derived `x_ms` cache: 541 files, 11.05 GB, in `C:\NeuroState_Fast\epilepsy\seizure_ms_cache`, the folder approved in checkpoint 10.
- **Rule 19:** the PC1 user confirmed that *Prefer No Sysmem Fallback* is set.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Koenig2002.set (pinned source) | `NS_WORKSPACE\epilepsy\templates\` | 42,424 B | 56244c3009e2 |
| koenig2002_19ch.json | `NS_WORKSPACE\epilepsy\templates\` | 2,938 B | 53854626da55 |
| maps_s1_tusz_train.npy ([4, 19], A-D order) | `NS_RESULTS\maps\` | 1 file | f05c7c1ac80d |
| Derived stage 1 `x_ms` cache | `C:\NeuroState_Fast\epilepsy\seizure_ms_cache` | 541 files, 11.05 GB | n/a |

## Numbers that matter

**Koenig template.** SHA-256 of `Koenig2002.set`: `56244c3009e212d01c64288b539c35769d2be560e29fdcddab05d78f303e0f8c`. It matches the pinned value in `koenig_template.py`, and `load_template` accepts the JSON. The A1 and A2 channels are dropped and the 19 channels are average-referenced.

**Model fingerprint.** Source: `fingerprint.py` output, in PC1's session scratch folder.
- The hash is SHA-256 of `json.dumps(sorted([name, list(shape)] for name, tensor in state_dict.items()), separators=(",", ":"))`.
- The models were built as `build_model(name, dropout=0.5)`, with 19 channels × 512 samples and 2 classes. LaBraM was built as `build_model("labram", pretrained=False, in_uv=1.0, amp=False)`.

| Model | Parameters | State-dict entries | SHA-256 of names and shapes |
|---|---|---|---|
| eegnet | 1,922 | 21 | `718f67b6f9f11e4756948ecc480e9d142319fe9d43807c31b205c0430b37f5e0` |
| deep4 | 275,802 | 28 | `78e82fc855c966efb0dd48029e06a2e4a420e6f36955af98ecba65e2fb1d34f7` |
| shallow | 33,762 | 10 | `038f7f5cdd668333b3715b4508c64128444204e36189476b732c0bb0aa6a4a46` |
| hybrid | 8,370 | 36 | `850fea519e12529ca823b718e14c756b680c8ad842c828aa79eea5b886d1d7c5` |
| seqcnn | 6,450 | 17 | `7579cea0adbf336f1359a876a6c734e594a337aec564f2f187aa580456e3e809` |
| labram | 5,820,338 | 223 | `dae5e8cf6287549b26d54b4a9bc989a68fabf8c369f9faf1fe4a1f1538159236` |

All parameters are trainable. The deep4 parameter count matches PC2/01 (275,802). Deep4 is braindecode 2.1.0 `Deep4Net(n_chans=19, n_outputs=2, n_times=512, final_conv_length="auto", drop_prob=0.5)` with its `final_layer` replaced by `nn.Linear` (`models/braindecode_models.py`). torch is 2.14.1+cu130.

**Deep4 GPU-only speed at batch 64.**
- Setup: random input already on the GPU, Adam, forward, backward and step; 15 warm-up steps, then 60 timed steps.

| cuDNN setting | Training | Prediction | Peak GPU memory |
|---|---|---|---|
| As in `train.py` (`set_determinism`: deterministic, benchmark off, TF32 off) | **8,284 w/s** | 26,541 w/s | **0.11 GB** |
| For comparison only: `cudnn.benchmark = True`, non-deterministic | 13,239 w/s | 49,418 w/s | 1.78 GB |

**Stage 1 maps.** Source: `s1_maps.py` output, in PC1's session scratch folder.

| Item | Value |
|---|---|
| Patients (`tusz_train`) / without a seizure file | 541 / 0 |
| Split lock | `576f9795...` (verified) |
| Windows per patient (`200,000 // (50 × 541)`) / windows used | 7 / 3,780 |
| GEV | **0.491** |
| Koenig match \|r\|, A / B / C / D | **0.714 / 0.469 / 0.490 / 0.538** |
| Time (including deriving and caching `x_ms` for 541 patients) | 8.0 min |

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate numbers only, no patient codes, no names other than the first name, no email |
| Tests (`pytest ...`) | not run: this prompt writes no code |
| Template SHA-256 matches the pinned value | yes (`convert()` checks it, and `Get-FileHash` gives the same value) |
| `load_template()` accepts the JSON ([4, 19], average-referenced, CH19 order) | yes |
| Maps cache file written atomically and readable ([4, 19]) | yes |
| Split lock verified before the fit | yes |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- **`NS_DATA` on PC1 points at a folder that holds only `splits/`.** The user variable is `G:\NeuroState\Claude_Workspace\epilepsy\data`. The full package (seizure/, windows19/, windows10/, MANIFEST) is in `C:\NeuroState_Fast\epilepsy\data`, the fast copy used since checkpoint 10. The first attempt read the G: folder, found 0 of 541 seizure files and failed. The fit was re-run with `NS_DATA = C:\NeuroState_Fast\epilepsy\data` for that run only.
  - The user variable is unchanged: changing it is a system setting and needs the PC1 user's OK.
- **LaBraM fingerprint from random weights.** The published weights aren't downloaded yet. The state-dict names and shapes don't depend on the weights.

## Questions for the director
1. **Low Koenig match for B and C (0.47 and 0.49) and GEV 0.49.**
   - Full |r| matrix of fitted map (row, after ordering) against template map (column):
     - A: 0.71 0.46 0.23 0.10
     - B: 0.13 0.47 0.40 0.00
     - C: 0.27 0.12 0.49 0.03
     - D: 0.65 0.34 0.62 0.54
   - The fitted D map looks mixed: |r| 0.65 with template A and 0.62 with template C.
   - Things that may contribute:
     - TUSZ includes seizure and ictal windows;
     - only 7 windows (28 s) per patient;
     - the derived 2-20 Hz band;
     - clinical montages.
   - Is there a minimum match |r| at which the A-D labels count as meaningful for hybrid and seqcnn? Should PC4 report the same numbers for the T1 fold maps so they can be compared?
2. **Deep4 memory differences between PCs.** With `train.py`'s settings PC1 gets 0.11 GB, close to PC2's 0.12 GB. Only with `cudnn.benchmark = True` does memory rise to 1.78 GB. PC3's 2.66 GB may therefore come from a harness that leaves cuDNN benchmark on rather than from a different network. The PC1 and PC2 deep4 parameter counts are equal, and the deep4 hash above lets PC3 check.
3. **Fingerprint hash recipe.** The prompt doesn't fix the exact serialisation. PC1 used the JSON recipe above. Should every PC use the same recipe so the hashes can be compared?
4. **`NS_DATA` on PC1:** should it point at `C:\NeuroState_Fast\epilepsy\data` permanently? That needs the PC1 user's OK.

## Follow-up check: why the Koenig match is weak (4 Dec, added at the PC1 user's request)

Run after the checkpoint. It wrote only to PC1's session scratch folder: nothing in `NS_RESULTS`, the package or the cache was changed.
- Every fit used the shared map function (`fit_fold_maps`, seed 0, n_init 20, 200,000-peak cap) with the pinned Koenig template.
- The stage 1 window draws here differ from the official one, which used `stage1_maps`' own seeded draw.

### Results

| Fit | Patients | Windows | GEV | Match \|r\| A / B / C / D | Mean |
|---|---|---|---|---|---|
| Official stage 1 maps (above) | 541 | 3,780 | 0.491 | 0.71 / 0.47 / 0.49 / 0.54 | 0.55 |
| Stage 1, 7 windows per patient, another random draw | 540 | 3,780 | 0.454 | 0.66 / 0.35 / 0.49 / 0.44 | 0.48 |
| Stage 1, 7 per patient, seizure windows removed | 538 | 3,765 | 0.417 | 0.55 / 0.43 / 0.75 / 0.47 | 0.55 |
| Stage 1, 28 per patient (4× more) | 540 | 15,120 | 0.423 | 0.73 / 0.51 / 0.50 / 0.45 | 0.55 |
| Stage 1, 28 per patient, seizure windows removed | 538 | 15,042 | 0.373 | 0.66 / 0.43 / 0.39 / 0.79 | 0.57 |
| **Main study:** T1 repeat 0, training patients of fold 0, stored `x_ms`, all windows | 159 | 33,187 | 0.453 | **0.20** / 0.81 / 0.90 / 0.45 | 0.59 |

Other aggregate numbers from the same run:
- 150 of the 541 TUSZ training patients have any seizure window.
- The package `x_ms` is average-referenced: the channel mean is 0 in both the T1 package and the derived stage 1 cache.
- The Koenig maps on 19 channels are already similar to one another: |r| 0.49-0.67 between maps, except A-B at 0.11.

### What this shows
1. **Not recording length:** 4× more windows per patient raises the mean match only from 0.48 to 0.55, and GEV goes down.
2. **Not the seizure windows:** removing them changes which maps match, but brings no consistent gain.
3. **The maps aren't stable:**
   - With the same settings and a different random window draw, B moves from 0.47 to 0.35.
   - In every fit two maps match well and two poorly, and which two changes from fit to fit.
4. **The main-study fold maps have the same problem.** In fold 0, B and C match very well, but the map labelled "A" matches Koenig A at only 0.20. The A-D labels therefore don't mean the same thing in every fold.
5. **The models aren't affected:** they learn from whatever maps the fold gives. What is affected:
   - which map gets which name, and so whether the 24 features line up across folds;
   - every explanation of the kind "state X is shorter in epilepsy".

### PC1's recommendation (for the director and the team; changes DECISIONS 3 Dec, so it needs a decision)
1. **One study template from independent patients:**
   - fit 4 maps once, with more peaks and more repeats, on patients in none of T1-T4 (TUSZ train is the natural candidate if its overlap with T1-T4 is checked and empty);
   - number them 1-4 and report each map's closest Koenig map and |r|.
2. **Models unchanged:** each fold still fits its own maps on its training patients. Only the ordering step changes: fold maps are matched to the study template instead of Koenig.
3. **Stability test before phase 2:**
   - maps from all 5 folds and from random half-splits must each match the study template at or above a preregistered threshold (for example |r| ≥ 0.80);
   - if one map keeps failing, the team decides, before any result is seen, whether K = 4 stays or another K is tried.
4. **Koenig as a secondary analysis:** also compute the 24 features by backfitting the fixed Koenig maps (the same for every patient). This keeps the study comparable with published work.
5. **Preregistration:** write the chosen rule and threshold into the preregistration, which is still open.

PC1 can run the overlap check and a first stability test (about 30 min, scratch only) if a prompt asks for it.

## Next
No PC1 prompt is left without a checkpoint. PC1 waits for the phase 2 prompts (stage 1 runs). LaBraM stage 1 needs the published weights (needs the PC1 user's OK).
