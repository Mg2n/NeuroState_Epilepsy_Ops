# Checkpoint: PC1 / 20_stage1_hybrid_seeds

Status: DONE
Date and time: 2026-12-07 18:05
Machine: PC1 (RTX 5070, 12 GB)
Who ran it: Mohammed
NeuroState_V2 commit used: 62a949dd288a06b5516c199418c777c286b813c1 (detached at the head of `claude/zealous-hawking-8ht0u0`)
Ops repo commit at start: 23d615a

## What was done
- Dependencies: PC1/19 DONE; `shared/DECISIONS.md` has the 7 Dec entry "Study 1 screening choice" (hybrid run B is the Level 2 winner, both arms, so its `pre` arm needs stage 1 seeds 1-4).
- Checked out `62a949d`: clean tree, `train.DEFAULTS['pool']` = `attention`.
- Ran `s1_hybrid_s1`, `s1_hybrid_s2`, `s1_hybrid_s3`, `s1_hybrid_s4` one at a time:
  - command: `python -m experiments.epilepsy.run_job --job s1_hybrid_s<k> --machine PC1`;
  - all four exited with code 0, without resume or rerun.
- **Dev only:** the code scores TUSZ eval for seed 0 alone (`stage1.py` line 607). Every results.json has `eval_scored: false` and only `tusz_dev` in `scores`.
- Packed each checkpoint as its own encrypted archive and tested it, then copied it to `NeuroState_Transfer/stage1/` and checked the copy's hash.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Hybrid stage 1 seed 1 | `NS_CKPT\s1_hybrid_s1.pt` | 46,796 bytes | `d61e8004a0af` |
| Hybrid stage 1 seed 2 | `NS_CKPT\s1_hybrid_s2.pt` | 46,796 bytes | `067588558064` |
| Hybrid stage 1 seed 3 | `NS_CKPT\s1_hybrid_s3.pt` | 46,796 bytes | `e6a78c89d45a` |
| Hybrid stage 1 seed 4 | `NS_CKPT\s1_hybrid_s4.pt` | 46,796 bytes | `664f709a916a` |
| Results per job (not in git) | `NS_RESULTS\s1_hybrid_s<k>\` (`results.json`, `s1_metrics.csv`, `log.txt`) | 4 folders | – |
| Job logs | `NS_WORKSPACE\epilepsy\logs\pc1_s1_hybrid_s<k>.log` | 4 | – |
| Local copies of the archives | `NS_WORKSPACE\epilepsy\stage1_out\` | 4 | see *Transferred* |

Full `.pt` SHA-256s (each equals `checkpoint.sha256` in its results.json):
- s1: `d61e8004a0aff94534c202ea3400f7fb17f19e3ceb45afaef36c2df7d7d0924c`
- s2: `067588558064114aac41759a88ece3d5df505b6a35057b3d13b247b920c39bb4`
- s3: `e6a78c89d45a7f36af446ee600f26a503a9ca3e53727c1590a79b30c554aeac2`
- s4: `664f709a916ae6e48bac0fa80fb853966b1e84583a3c32bc7c53d93ee28c9019`

## Numbers that matter

All numbers come from `NS_RESULTS\s1_hybrid_s<k>\results.json`. Aggregate only; TUSZ dev only (47 patients, 430 reference events). No T1-T4 or Study 1 validation number is involved.

Settings: the same as seed 0 (PC1/14).
- Split lock `576f979556c2`; TUSZ train 541 patients (24,544 seizure / 585,250 background windows), dev 47.
- Network seed = 1000 × k.
- Template recorded in `maps` and `fit.maps`: `study_template.json`, SHA-256 `7c321de26a05...`, shape [4, 19], every `x_ms` sample backfitted. The job log shows it before training.
- Event scoring: threshold 0.5, 8 s, any-overlap.

| Seed | Net seed | Best epoch / epochs run | Fit min | Job min | TUSZ dev window AUC | Dev event sensitivity | Dev FA/24h |
|---|---|---|---|---|---|---|---|
| 1 | 1000 | 4 / 12 | 13.3 | 13.9 | 0.914 | 0.747 | 178.7 |
| 2 | 2000 | 7 / 15 | 14.7 | 15.4 | 0.920 | 0.779 | 193.5 |
| 3 | 3000 | 16 / 24 | 23.4 | 24.1 | 0.914 | 0.614 | 121.8 |
| 4 | 4000 | 22 / 30 | 29.3 | 29.9 | 0.918 | 0.756 | 147.6 |

For reference, seed 0 (PC1/14, at `faf2ac7`): 7 / 15 epochs, dev window AUC 0.920.

**Wall time** (run log): seeds 1-4 took 14.2 / 16.1 / 24.8 / 30.7 min, 85.8 min in total (16:29-17:55).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed: aggregate numbers only, no patient IDs, names only, no password |
| Tests | not run (PC1 writes no code; no code changed) |
| Commit `62a949d`, `code.dirty` false in all 4 results.json | yes |
| `cfg pool` printed before the jobs | `attention` |
| All 4 `status: done`, exit 0, `resumed: false`, `machine: PC1` | yes |
| `eval_scored: false`, `scores` = `tusz_dev` only | yes, 4 / 4 |
| Template SHA-256 in `maps` and `fit.maps` = pinned `7c321de26a05...` | yes, 4 / 4 |
| `.pt` hash on disk = `results.json` | yes, 4 / 4 |
| `counts.missing_files` | empty in all 4 (as for seed 0) |
| Stage 1 training code between `faf2ac7` (seed 0) and `62a949d` | `stage1.py` changed only in the TUEG Y detector (`eccd779`, amendment 2); the training and scoring path is unchanged. `models/` adds only `labram_ms` and its route |
| `7z t` with the password | "Everything is Ok", 4 / 4 |
| `7z l -p-` (no password) | refused, exit 2, 4 / 4 |
| Drive copy hash = local archive hash | yes, 4 / 4 |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)

**Sent** to `NeuroState_Transfer/stage1/`: one part per archive, written by Drive for desktop at 17:56. The **team** password was used (rule 5a); the password was given in the chat.

| Archive | Contents | Bytes | SHA-256 |
|---|---|---|---|
| `s1_hybrid_s1_2026-12-07.7z` | `s1_hybrid_s1.pt` | 35,554 | `00d53ac928dd95050a1d57a9929219a8599513b09732aec964669894abdc9af8` |
| `s1_hybrid_s2_2026-12-07.7z` | `s1_hybrid_s2.pt` | 35,730 | `b64c49491cb3ebee60f491044d15b3dd8ab1129edb8cfdbc8544633a06c3279f` |
| `s1_hybrid_s3_2026-12-07.7z` | `s1_hybrid_s3.pt` | 35,842 | `4cdf1d09d5b57c202c3c9a491e461c85b6b699c756d39c02faee67037e63e0d1` |
| `s1_hybrid_s4_2026-12-07.7z` | `s1_hybrid_s4.pt` | 35,890 | `e23ccd4092007532257b1e74412d17fb9847b92d4785a2b72a473ba1ecc129c8` |

- **Packing:** `7z a -t7z -mhe=on -mx=1 -p<password>`.
- **Not checked:** nobody confirmed in the Drive web page that the cloud copies finished (about 143 KB in total).

## Problems and deviations
- **Commit:** seeds 1-4 are at `62a949d` as the prompt says, while seed 0 is at `faf2ac7` (PC1/14). The stage 1 training path is the same in both (see *Checks run*).
- **Job time:** seeds 3 and 4 ran longer than the prompt's estimate of about 21 min (24.8 and 30.7 min), because early stopping came later (24 and 30 epochs, against 12-15). The 40-epoch cap and patience of 8 were not changed.

## Questions for the director
none

## Next
- PC1/21 (Study 1 confirmation, seeds 0-1, levels 1-3, 30 units). Its dependency is this checkpoint.
