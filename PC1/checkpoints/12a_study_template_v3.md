# Checkpoint: PC1 / 12a_study_template_v3

Status: DONE
Date and time: 2026-12-05 13:53
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: 4819e13 (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: b0522df

**Headline: the final study template (amendment 1: cleaned peaks plus two-step fit) passes both preregistered rules.**
- **Stability:** minimum |r| 0.975 (rule: ≥ 0.90).
- **Fold fit:** largest gap 0.008 (rule: ≤ 0.05) in all 10 folds.
- **Template SHA-256:** `7c321de26a05aac537019f28db895e093ca5ce0df33611a4bdb43d5a5ffbae5b`.
- **Upload:** encrypted, to `NeuroState_Transfer/templates/`.

## What was done
- **`study_template.py`:** the amendment 1 method is now the default.
  - Cleaning (`clean=True`): per patient, GFP / median GFP; peaks above 2.5 x the median are dropped.
  - Two-step fit: 4 maps per patient (n_init 10, patients with ≥ 200 cleaned peaks), then 4 group maps from the patient maps (n_init 100).
  - Numbering and sign rules are the same as in 12.
  - The old pooled fit is kept only as `method="pooled"`.
  - New tests:
    - the cut drops exactly the peaks above 2.5 x the median;
    - the same seed gives the same template (also with `n_jobs=2`);
    - a different seed gives a different template;
    - a two-step fit on a planted 4-map signal with loud artifacts recovers the maps with |r| > 0.95;
    - no seizure window is used, for both methods.
- **`stage1.py`:** every stage 1 checkpoint (`info.start_weights`) and every `results.json` (`start_weights`) records what the network started from.
  - LaBraM: `model.pretrained_info` (weight file, SHA-256) plus `in_uv` and `pretrained`.
  - CNNs: random init and the network seed.
  - Tested for LaBraM (random), a stub with published weights, EEGNet in the checkpoint, and EEGNet in `results.json`.
- **Code committed first:** the code was committed and pushed before the final fit, so the template file records the commit it came from (`4819e13`).
- **Final fit:** on the same 300 template patients as 12, then both rules exactly as preregistered.
  - Stability: 5 half-splits (seeds 1-5) with the same method and settings, up to 1M peaks per half.
  - Fold rule: T1 repeat 0, runs A and C, folds 0-4, each fold's training patients only.
- **Saved and uploaded:** the template was written to `study_template.json` only after both rules passed. It was then uploaded encrypted. The PC1 user ran the 7-Zip command and typed the password.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Study template, final (not in git) | `NS_WORKSPACE\epilepsy\templates\study_template.json` | [4, 19] | `7c321de26a05` (full: `7c321de26a05aac537019f28db895e093ca5ce0df33611a4bdb43d5a5ffbae5b`) |
| Encrypted archive | `NeuroState_Transfer/templates/study_template_2026-12-05.7z` | 1,697 bytes, 1 part | `2acfb7efa712` (full below) |
| Old PC1/12 pooled template (failed both rules), kept for the record | `NS_WORKSPACE\epilepsy\templates\candidates\study_template_12_pooled_failed.json` | [4, 19] | `3ef3968483f8` |
| Code | NeuroState_V2 `experiments/epilepsy/` | 4 files | commit `4819e13` |

## Numbers that matter

All numbers come from PC1's run log `run12a.json`. Aggregate only.

### Step 3: the final template
- **Patients:** 300 template patients (same list as 12); 298 have background peaks, and all 298 have ≥ 200 cleaned peaks.
- **Peaks:** 1,000,000 before cleaning; 945,854 after (5.4% dropped).
- **Settings:** n_init 10 per patient, 100 for the group step; seed 0. Run time 1.8 min.
- **GEV:** 0.584 on the cleaned peaks (0.262 on all peaks).
- **Per-map GEV contribution:** 0.233 / 0.140 / 0.131 / 0.081.

| Koenig similarity |r| | A | B | C | D | closest |
|---|---|---|---|---|---|
| map 1 | 0.729 | 0.713 | 0.874 | 0.800 | C |
| map 2 | 0.881 | 0.179 | 0.577 | 0.268 | A |
| map 3 | 0.174 | 0.914 | 0.363 | 0.470 | B |
| map 4 | 0.206 | 0.130 | 0.441 | 0.500 | D |

**Comparison with the trial candidate `97b3487d...07ec`:**
- The maps are identical: largest absolute difference 0.0, |r| 1.000 for all 4 maps.
- The SHA-256 differs only because the file contents around the maps differ. The final file records the method, the cleaning rule, the peak counts before and after, and code commit `4819e13`. The trial file had its own field names and no commit.

### Step 4a: stability (5 half-splits, 150 patients each, same method), |r| to the template. Rule: all ≥ 0.90.
| Seed | map 1 | map 2 | map 3 | map 4 | Patients in step 1 | Cleaned peaks | GEV |
|---|---|---|---|---|---|---|---|
| 1 | 0.999 | 0.999 | 0.998 | 0.999 | 150 | 938,880 | 0.579 |
| 2 | 0.999 | 0.993 | 0.993 | 0.975 | 149 | 950,008 | 0.589 |
| 3 | 0.999 | 0.999 | 0.998 | 0.997 | 148 | 944,730 | 0.586 |
| 4 | 0.995 | 0.986 | 0.982 | 0.999 | 149 | 946,007 | 0.576 |
| 5 | 0.997 | 0.993 | 0.994 | 0.994 | 149 | 948,516 | 0.591 |

**PASS:** the minimum is 0.975.

### Step 4b: fold fit (T1 r0, training patients of each fold only). Rule: the template's GEV is at most 0.05 below the fold maps' GEV, both on cleaned fold peaks.

How each fold was measured:
1. The fold's 200k peaks (`pooled_peaks`, seed 0) were cleaned per patient.
2. The fold maps are modified k-means on those cleaned peaks, with n_init 20 as in the fold function.

| Fold | Patients | Cleaned peaks | Fold-maps GEV | Template GEV | Gap | Rule | Koenig GEV (secondary) | fold→template |r| maps 1-4 |
|---|---|---|---|---|---|---|---|---|
| A0 | 135 | 194,469 | 0.609 | 0.607 | 0.002 | PASS | 0.564 | 0.934 / 0.888 / 0.808 / 0.915 |
| A1 | 135 | 193,850 | 0.607 | 0.605 | 0.002 | PASS | 0.564 | 0.978 / 0.977 / 0.984 / 0.733 |
| A2 | 135 | 194,025 | 0.598 | 0.596 | 0.002 | PASS | 0.556 | 0.990 / 0.959 / 0.983 / 0.934 |
| A3 | 135 | 194,574 | 0.604 | 0.602 | 0.002 | PASS | 0.558 | 0.990 / 0.959 / 0.981 / 0.976 |
| A4 | 136 | 193,750 | 0.599 | 0.598 | 0.002 | PASS | 0.553 | 0.988 / 0.993 / 0.997 / 0.843 |
| C0 | 1,859 | 194,212 | 0.631 | 0.623 | 0.008 | PASS | 0.603 | 0.982 / 0.979 / 0.990 / 0.614 |
| C1 | 1,859 | 194,178 | 0.630 | 0.623 | 0.008 | PASS | 0.604 | 0.984 / 0.995 / 0.973 / 0.632 |
| C2 | 1,859 | 194,166 | 0.630 | 0.622 | 0.008 | PASS | 0.603 | 0.979 / 0.978 / 0.993 / 0.608 |
| C3 | 1,859 | 194,274 | 0.630 | 0.622 | 0.008 | PASS | 0.603 | 0.980 / 0.964 / 0.990 / 0.637 |
| C4 | 1,860 | 194,150 | 0.630 | 0.622 | 0.008 | PASS | 0.603 | 0.988 / 0.995 / 0.960 / 0.682 |

**PASS in all 10 folds:** the largest gap is 0.0083.

Notes:
- The fold maps' map 4 is the part that moves (|r| 0.61-0.68 in run C). Those are single pooled fits with n_init 20. The template itself is stable (above).
- Run time: whole step 4 44 min (halves 7 min, folds 35 min).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate counts and summary numbers only, no patient IDs, names only |
| Tests (`pytest experiments/epilepsy/tests --basetemp` in the workspace, at `4819e13`) | 318 passed, 0 failed, 7 skipped |
| `test_study_template.py` / `test_stage1.py` | 9 passed / 19 passed |
| Rule 1: stability, all ≥ 0.90 | **PASS** (minimum 0.975) |
| Rule 2: fold gap ≤ 0.05, every fold | **PASS** (10 / 10, largest gap 0.0083) |
| Final file = staged file | yes, same SHA-256 (`7c321de2...`), written only after both rules passed |
| Archive encrypted, names hidden (`-mhe=on`) | yes: 7-Zip cannot list it without the password |

## Code pushed to NeuroState_V2
- `4819e13`: the changes below, with tests.
  - `study_template.py`: amendment 1 method as the default (cleaning, two-step); `method="pooled"` kept for the record; `clean_peaks`; `--method` and `--n-jobs` on the command line.
  - `stage1.py`: records the start weights (`start_weights`) in every checkpoint and `results.json`.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Sent:** `NeuroState_Transfer/templates/study_template_2026-12-05.7z`.
  - One part, 1,697 bytes, SHA-256 `2acfb7efa712139eb6a6955e2aa4b32fb034fba20553f194793d535957ce9c13`.
  - Contents: `study_template.json` (SHA-256 `7c321de26a05aac537019f28db895e093ca5ce0df33611a4bdb43d5a5ffbae5b`).
- **Packing:** `7z a -t7z -mhe=on -mx=1 -p` was run by the PC1 user, who typed the password. 7-Zip reported "Everything is Ok" at 13:52.
- **Space:** about 579 GB free on the Drive volume, against an archive of 1.7 KB.
- **The `templates/` subfolder is new.** `shared/TRANSFER.md` lists only package/, stage1/, predictions/ and raw/. Prompt 12a names `templates/`.
- **Not checked:** Drive for desktop wrote the file into `H:\My Drive\NeuroState_Transfer\templates\`. Nobody confirmed in the Drive web page that the cloud copy finished, but at 1.7 KB it uploads within seconds.
- **For receivers:** check the part against the SHA-256 above. After extracting, check `study_template.json` against `7c321de2...`, or use `study_template.load_template(sha256=...)`, which refuses a mismatch.

## Problems and deviations
- **The first fit was stopped after 2 min and rerun once the code was committed.** That first run had fitted the template only; the maps were identical, but the file would have recorded the older commit `450acf3`.
- **How the fold maps were fitted.** The prompt says "fold maps' GEV on cleaned fold peaks". PC1 fitted the fold maps on the cleaned fold peaks (modified k-means, n_init 20, as the fold function), as in the 12 trial. It did not fit them on raw peaks with `fit_fold_maps`, because those maps would be estimated on different peaks from the ones the GEV is measured on.

## Questions for the director
1. **Record the template SHA-256** in `shared/DECISIONS.md`: `7c321de26a05aac537019f28db895e093ca5ce0df33611a4bdb43d5a5ffbae5b`.
2. **Add `templates/`** to the subfolder list in `shared/TRANSFER.md`.
3. **The switch to the template comes next:** Level 0 `microstate_lr`, hybrid / seqcnn inputs, `stage1_maps`, and backfitting every sample (amendment 1). These are PC3, PC4 and PC5 files. PC1 has not changed them. `study_template.load_template(sha256=...)` is the loader for them to use.

## Next
- `PC1/13_stage1_seed0` (EEGNet, Deep4, Shallow, LaBraM). Its first step needs the PC1 user's OK for the LaBraM weights download.
