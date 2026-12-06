# Checkpoint: PC3 / 04_stage1_small_seeds.md

Status: PARTIAL (all 12 jobs done and checked; all 12 archives uploaded, but the team password was typed into the Claude Code chat, so under rule 5a they must be remade with a new password)
Date and time: 2026-12-06 (jobs 00:57-02:23 local; checkpoint written after a power loss that came after the queue had finished)
Machine: PC3 (RTX 3060 Ti 8 GB, driver 616.56)
Who ran it: Mohammed, via Claude Code
NeuroState_V2 commit used: 643fb6b (branch claude/zealous-hawking-8ht0u0; contains ffc58da)
Ops repo commit at start: 66956b1 (latest ops commit before the run; the start commit wasn't logged before the power loss)

## What was done
- Trained stage 1 seeds 1-4 of `eegnet`, `shallow` and `deep4`: 12 jobs through `python -m experiments.epilepsy.run_job --job s1_<model>_s<k>` (routed to PC1's `stage1.py`), 2 side by side, EEGNet and Shallow first, Deep4 last.
- All 12 finished (`queue.log`: every job exit 0, `ALL DONE` at 02:23:30). The PC then lost power. Afterwards every result and checkpoint file was checked (below): none was damaged.
- Only TUSZ dev was scored (seeds 1-4); TUSZ eval was not scored by any of these jobs. No diagnosis data were read.
- All 12 checkpoints were packed by the PC3 user (one encrypted archive each) into `NeuroState_Transfer/stage1/` (see *Transferred*). The password was exposed in between (see *Problems*).

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Stage 1 checkpoints | `E:\NeuroState_Workspace\epilepsy\checkpoints\s1_<model>_s<k>.pt` (NS_CKPT) | 12 files | full hashes below |
| Job folders | `E:\NeuroState_Workspace\epilepsy\results\s1_<model>_s<k>\` (results.json, s1_metrics.csv, log.txt) | 12 | local, not in git |
| Queue log | `E:\NeuroState_Workspace\epilepsy\logs\stage1\queue.log` | 1 | local |

## Numbers that matter
From each job's `results.json` (`fit` and `scores.tusz_dev`); TUSZ dev = 47 patients, 333,452 windows (5,851 seizure). Window AUC on TUSZ dev only (aggregate).

| Job | Best epoch | Epochs run | Minutes | TUSZ dev window AUC | Checkpoint bytes | Checkpoint SHA-256 |
|---|---|---|---|---|---|---|
| `s1_eegnet_s1` | 15 | 23 | 17.1 | 0.9133 | 15,612 | `896eaee5d2fe3ebbb3a3a5e2675bf699f816dc7aa7fd7301ee8c44c1c38ec222` |
| `s1_eegnet_s2` | 7 | 15 | 12.5 | 0.9023 | 15,612 | `29cdb9edd8dee1740ded92df0eaaef9ec4fdad89d58580f9b8aded67c612e6ed` |
| `s1_eegnet_s3` | 14 | 22 | 12.3 | 0.9070 | 15,612 | `c2b5634e46999212f3a231611f205ab8f030eea64ca703310e488553f63c91d2` |
| `s1_eegnet_s4` | 7 | 15 | 8.9 | 0.9134 | 15,612 | `ce7641c1fad86a7be8eb161159d9536f0eeb4bbb45f99aff7ba954f2b3b6ce9c` |
| `s1_shallow_s1` | 21 | 29 | 14.0 | 0.9205 | 139,797 | `075f240421bad2880ad72287c2e265c83b122949d1ac4b465585b70ff4039a89` |
| `s1_shallow_s2` | 13 | 21 | 10.5 | 0.9171 | 139,797 | `990b71fb4fc9c6a24657936dbfaa782d1c8b6246f1d5c836da78e51206fca3d6` |
| `s1_shallow_s3` | 15 | 23 | 12.1 | 0.9215 | 139,797 | `5e0013c844b0e038c350572f4490518587452994120f6f22ab0003f443183a3b` |
| `s1_shallow_s4` | 9 | 17 | 8.7 | 0.9107 | 139,797 | `d116a64581371ebe0d7e77e50f4df6565391e430928e0e6752f11e8992fa145e` |
| `s1_deep4_s1` | 2 | 10 | 15.6 | 0.9122 | 1,115,261 | `3d3993016e92c32422f2e325aea4cdcdc1985bef26b0aa34d70ae06a17b9af41` |
| `s1_deep4_s2` | 7 | 15 | 14.3 | 0.9161 | 1,115,261 | `1c66cf0a70662429e4fe5066adb868b27a27af0d1a27f3a138e89270a0936c8f` |
| `s1_deep4_s3` | 3 | 11 | 8.7 | 0.9199 | 1,115,261 | `23be8f0c28f4c0fc9264133036dc28fc2679537f00b797fedc24937cfa787a5c` |
| `s1_deep4_s4` | 2 | 10 | 15.6 | 0.9181 | 1,115,261 | `1621696adc5c051c37534a3224480fca0d4c82b35366b007ace1fcfa946f5ca8` |

- Range of TUSZ dev window AUC: eegnet 0.902-0.913, shallow 0.911-0.922, deep4 0.912-0.920.
- Whole set: 1 h 26 min wall time (00:57:56-02:23:30) with 2 jobs side by side, far under the 30-hour limit of step 3.
- `s1_deep4_s1` and `s1_deep4_s4` ran side by side from start to end, hence the same minutes; their results differ.
- Deep4 reached its best TUSZ dev AUC early (epoch 2-7) and stopped by patience (8).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (only `PC3/` text files; pattern prints nothing) |
| Rule 19: NVIDIA *Sysmem Fallback Policy* = *Prefer No Sysmem Fallback* | **yes** (set and confirmed by the PC3 user) |
| `%TEMP%\pytest-of-*` on C: cleared | yes (folder gone; C: 17.2 GB free) |
| `NS_CKPT` before the run | holds only the 12 files of this run (written 01:10-02:23); no stray `s1_*.pt` |
| Every job `status: done` in results.json | 12 / 12 |
| Checkpoint SHA-256 on disk = SHA-256 recorded by the job in results.json (after the power loss) | 12 / 12 match |
| Leftover `.running` locks | none |
| Resumed jobs | none (`resumed: false` for all) |
| TUSZ eval scored | no (seeds 1-4 score TUSZ dev only) |
| Commit | `643fb6b` for all 12 (read with git, working tree clean); `ffc58da` is an ancestor; on `origin/claude/zealous-hawking-8ht0u0` |
| Environment (results.json) | Python 3.14.0, torch 2.14.1+cu130, CUDA 13.0, cuDNN 9.24, RTX 3060 Ti, driver 616.56 |

## Code pushed to NeuroState_V2
none (this prompt writes no code)

## Transferred (shared Drive, `shared/TRANSFER.md`)
Sent to `NeuroState_Transfer/stage1/` on 2026-12-06 (first 6 at 14:39-14:40, last 6 afterwards), made by the PC3 user with 7-Zip (`-t7z -mhe=on -mx=1`, one file each, no volumes). Each refuses a wrong password and hides its file name (`7z l` with a wrong password: refused). Drive free storage before: 14.6 GB; archives about 4.7 MB in all.

| Archive | Bytes | SHA-256 |
|---|---|---|
| `s1_eegnet_s1_2026-12-06.7z` | 9,712 | `c28868eeed7a2cfc7979aa39c9905570d84d27e497e26f525470f1e608d96f8d` |
| `s1_eegnet_s2_2026-12-06.7z` | 9,712 | `39d19aa340efb742b9638498d513d4aa06bef346c091e489a875ef65805e409e` |
| `s1_eegnet_s3_2026-12-06.7z` | 9,760 | `f19f9a0e7c6ad617859f84880a73357e9c6260bd4053072f56ab264ecfa5db4a` |
| `s1_eegnet_s4_2026-12-06.7z` | 9,728 | `26576d919595e259fdda635164901abba00fd57179aefef2e21c2c65f147e44c` |
| `s1_shallow_s1_2026-12-06.7z` | 128,626 | `97705e050a3dae92d71410a64bb68b3061f4d5a3c7b7d91d53765f1aff9d7962` |
| `s1_shallow_s2_2026-12-06.7z` | 128,274 | `c33d1cdfdea373db34ffd59eac7c5e53ecb0f77a7ae281494c01ac81cc4811b0` |
| `s1_shallow_s3_2026-12-06.7z` | 128,594 | `21afb534d3c03f81c9fe34e9f055ee361066672bd3dad85cdc39c54775cc801c` |
| `s1_shallow_s4_2026-12-06.7z` | 128,130 | `9aa625f73430c54db884ce10ee783e6717cad7b010a9df735f7e49482df1cda5` |
| `s1_deep4_s1_2026-12-06.7z` | 1,034,690 | `b3621ebc9e0cac5200e86bfef99106954526c594143301ceaf35ccbc639c2393` |
| `s1_deep4_s2_2026-12-06.7z` | 1,055,810 | `8700b146f8d18ecb21cedf2e87d39b3be23642155e5ab579dad0d845540cd8b8` |
| `s1_deep4_s3_2026-12-06.7z` | 1,039,762 | `e6e39b65ad0259d003500cdb4900d88174e759caa5156cfba09aa60b984269dd` |
| `s1_deep4_s4_2026-12-06.7z` | 1,034,882 | `81ba093be7667707b260fac7a9a87848591be954509524fe1348a694a193a19c` |

Drive for desktop sync of the last 6 was not checked by Claude Code (the files are in the streamed folder; the PC3 user confirms the upload finished).

## Problems and deviations
- The PC lost power after the queue finished (after 02:23:30). Nothing was rerun: the 12 results.json files, the 12 checkpoints and their recorded SHA-256s were checked afterwards and all match.
- Ops repo commit at the start of the run was not recorded before the power loss; the checkpoint is written from the job files.
- **Password exposed (rule 5a).** After making 6 archives, the PC3 user typed the team archive password into the Claude Code chat and asked Claude Code to make the other 6. Claude Code did not use it (rule 5a; the rules override the prompt's "gives it in the chat"), did not write it anywhere, and made no archive; the PC3 user made the last 6 at the 7-Zip prompt. Under rule 5a the password now counts as exposed: it must be changed, and every archive encrypted with it must be remade (all 12 PC3 archives above, and any other archive in `NeuroState_Transfer` that uses the same team password). The PC3 user says the team will change it.
- After the change, the PC3 user remakes all 12 archives with the new password (old ones deleted first) and this checkpoint gets the new archive hashes.

## Questions for the director
1. **Team password exposed in a Claude chat (rule 5a)** on 2026-12-06: please arrange the change, and say which archives must be remade (the 12 PC3 stage 1 archives above; also the package, raw and other stage 1 archives if they use the same password).

## Next
After the new password: the PC3 user remakes the 12 archives (7-Zip asks for the password, `-p`), then this checkpoint is completed. Next prompt by number: `05_foundation_weights_record`.
