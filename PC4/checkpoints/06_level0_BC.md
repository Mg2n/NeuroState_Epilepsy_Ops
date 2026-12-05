# Checkpoint: PC4 / 06_level0_BC.md

Status: DONE
Date and time: 2026-12-06 00:30, local
Machine: PC4 (RTX 2060 6 GB)
Who ran it: PC4 user, via Claude Code
NeuroState_V2 commit used: **jobs at `47f7f23`** (same as run A); patch applied and merge with `643fb6b` (branch `claude/zealous-hawking-8ht0u0`)
Ops repo commit at start: `f46e9a9`

## What was done
- **Dependencies:** PC4/05 is DONE. PC1/15 is DONE. `shared/DECISIONS.md` 5 Dec (4) and (6) cover the patch, `--verify --core`, and run B / C at the run A commit.

**Step 1, the patch**
- **Download:** the PC4 user downloaded `NeuroState_Transfer/package/package_patch_tuegy_2026-12-05.7z.001` and `.002` by browser into `NS_WORKSPACE\epilepsy\transfer_in\patch\`.
  - Both parts are equal in bytes and SHA-256 to PC1/15.
- **Unpack:** the PC4 user ran 7-Zip and typed the password into `NS_WORKSPACE\epilepsy\patch_tuegy\`. Claude never saw it.
  - 7-Zip reported "Everything is Ok", with 616 files and 3,793,487,733 bytes, as PC1/15 says.
  - The patch's `MANIFEST.sha256` is `b0148b498b50...`, as PC1/15 says.
  - `PATCH_DELETED.txt` is empty.
- **Apply:** `package.py --apply-patch ... --to NS_DATA --backup NS_WORKSPACE\epilepsy\patch_tuegy_backup` at `643fb6b` took 5.7 min.
  - The 615 replaced files were backed up first.
  - As PC1/15 foresaw, its built-in verify lists the `seizure/` files as missing, because PC4 holds the core package only.
- **Check:** `package.py --verify NS_DATA --core` gave "verify OK (core): 4535 files match MANIFEST.sha256; 631 seizure/ entries skipped".
  - `NS_DATA\MANIFEST.sha256` is now `b0148b498b50...` (it was `db91187f7ddf...`).
  - The split lock is unchanged: `576f979556c2...` in every job.

**Step 2, the jobs**
- The checkout was set to `47f7f23` and the 40 jobs were run: `spectral_lr`, `spectral_gbm`, `microstates_lr`, `microstates_koenig_lr` × runs B, C × repeat 0 × folds 0-4.
- The checkout was then returned to the branch tip, `643fb6b`.
- **No scores were read** (rule 14a).

**Step 3, merge:** a completeness merge, with `643fb6b` and no `--scores`, on all 60 Level 0 r0 jobs.

**Step 4, archive parts:** not deleted. The PC4 user chose to keep them on 5 Dec, twice. They are asked again at the end of this prompt, and STATUS records the answer.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Patch parts (received) | `NS_WORKSPACE\epilepsy\transfer_in\patch\` | 2 files, 3,427,142,691 bytes | `ba4b2235f121`, `79fabb0170e7` |
| Unpacked patch | `NS_WORKSPACE\epilepsy\patch_tuegy\` | 616 files, 3.79 GB | MANIFEST `b0148b498b50` |
| Backup of replaced files | `NS_WORKSPACE\epilepsy\patch_tuegy_backup\` | 615 files | - |
| Patched package | `NS_DATA` (`NS_WORKSPACE\epilepsy\data`), core only | 4,535 core files verified | MANIFEST `b0148b498b50` |
| Level 0 runs B and C, r0 | `NS_RESULTS\l0_{spectral_lr,spectral_gbm,microstates_lr,microstates_koenig_lr}_{B,C}_r0_f{0-4}\` | 40 jobs | - |
| Run log (no scores) | `NS_RESULTS\pc4_06_l0_runBC.log` | 1 | - |
| Merge report (completeness only) | `NS_WORKSPACE\tools\tmp\pc4_06_merge\merge_report.md` | 1 | - |

## Numbers that matter
**Jobs:**
- **40 / 40 finished**, all at commit `47f7f23` on machine PC4.
- Total 45.9 min.
- Fit set sizes: run B 710 patients (711 in fold 4); run C 1,859 (1,860 in fold 4).

| Model | Run B f0-f4 | Run C f0-f4 |
|---|---|---|
| `spectral_lr` | 73.0 s (features, all patients), then 0.4 s each | 105.1 s (features), then 0.5 s each |
| `spectral_gbm` | 0.8-1.1 s | 1.1-1.2 s |
| `microstates_lr` | 70.1 / 52.4 / 52.0 / 51.5 / 51.6 s | 196.6 / 198.5 / 201.4 / 198.7 / 198.5 s |
| `microstates_koenig_lr` | 52.7 / 52.4 / 52.4 / 52.7 / 52.6 s | 200.9 / 201.8 / 201.1 / 204.8 / 200.8 s |

**Completeness merge** of the 60 Level 0 r0 jobs (A, B, C):
- **60 / 60 finished, 0 problems.**
- The 10 run A spectral originals at `cc707d8` are listed as superseded by their `_rerun1` (PC4/05).
- Every unit `l0_r0_f0`-`f4` holds a single commit, `47f7f23`.

**Run A and the patch:**
- Run A ran on the package before the patch (fingerprint `db91187f7ddf`); runs B and C ran after it (`b0148b498b50`).
- Of the 11 patients whose windows files the patch changed, **0** are in T1 (r0), T2, T3 held-out or T3 TUEP, and all 11 are in `run_B_extra` / `run_C_extra`.
- This was counted by comparing hashes of the backed-up and patched files against the split lists; only counts were printed.
- So no run A input changed, and every test set is the same for runs A, B and C.

**Free space on D:** 80.2 GB. Core archive parts: 11 files, 22.7 GB. Patch parts: 3.4 GB.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (only PC4 text files staged; pattern: no hits) |
| Patch parts SHA-256 vs PC1/15 | equal (both) |
| Patch MANIFEST SHA-256 vs PC1/15 | equal (`b0148b498b50`) |
| `package.py --verify --core` after the patch | OK, 4,535 files |
| Commit / machine / status in all 40 `results.json` | `47f7f23` / PC4 / done |
| Split lock in run A and run B / C jobs | same (`576f979556c2`) |
| Patched patients in test sets | 0 (11 in run B / C extras only) |

## Code pushed to NeuroState_V2
- None.

## Transferred (shared Drive, `shared/TRANSFER.md`)
- **Received:** `NeuroState_Transfer/package/package_patch_tuegy_2026-12-05.7z.001`, `.002`, downloaded by browser by the PC4 user on 5 Dec.
- Nothing was sent.

## Problems and deviations
- `--apply-patch` exits 1 on this core-only package because of the missing `seizure/` files, as PC1/15 foresaw. The `--verify --core` check passes.
- The local package has a different fingerprint for run A than for runs B and C, because the patch landed between them. As shown above, this changes no input of run A.

## Questions for the director
- None.

## Next
- No PC4 prompt is left without a checkpoint.
- PC4 waits for:
  - the release of the screening merge (rule 14a);
  - further phase 2 prompts.
