# Checkpoint: PC1 / 07_core_verify_and_upload

Status: PARTIAL (steps 1-2 done; step 3, the upload, waits for the sharing confirmation and the archives)
Date and time: 2026-11-30
Machine: PC1 (RTX 5070)
Who ran it: PC1 user, via Claude Code
NeuroState_V2 commit used: 15e4510 (branch claude/zealous-hawking-8ht0u0)
Ops repo commit at start: 37ea5de

## What was done
- Pulled both repos and read the director's answers to checkpoint 06 (`shared/DECISIONS.md` and `shared/INTERFACES.md`, 30 Nov).
- Added `package.py --verify <folder> --core`:
  - it checks every `MANIFEST.sha256` entry except `seizure/`, and ignores any `seizure/` files on disk;
  - it prints how many entries it skipped;
  - the manifest and the package are unchanged.
- New helpers: `read_manifest()`, `core_skipped()` and `CORE_SKIP = "seizure/"`. `--core` without `--verify` is refused. The docstring now says how to verify after unpacking the Drive archives.
- Added 2 tests:
  - on the fake package with `seizure/` removed, the core check passes and the full check fails with exactly one "missing" line per seizure file;
  - the core check still catches a changed core file and a missing `side_variables.csv`;
  - the CLI prints the right lines and is refused without `--verify`.
- Ran both checks on the real package in `C:\NeuroState_Fast\epilepsy\data`. Both pass, and the package hashes are unchanged.
- The two archives are not made yet.
  - The local folder for them is ready: `NS_WORKSPACE\epilepsy\transfer_out\package`. They stay off Drive until the sharing is confirmed.
  - The PC1 user has the two 7-Zip commands, which write `package_core_2026-11-30.7z` and `package_stage1_2026-11-30.7z` there.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `package.py` `--core` + 2 tests | NeuroState_V2 `experiments/epilepsy/` | commit 15e4510 | n/a |
| Data package (unchanged) | `C:\NeuroState_Fast\epilepsy\data` | 43.42 GB, 5,166 files | MANIFEST db91187f7ddf, PACKAGE_INFO ba31768512af |
| Archive folder (empty so far) | `NS_WORKSPACE\epilepsy\transfer_out\package` | 0 files | n/a |

## Numbers that matter
- `--verify --core`: 4,535 files match, 631 `seizure/` entries skipped (4,535 + 631 = 5,166), 42 s.
- Full `--verify`: 5,166 files match, 78 s.
- Tests: 70 passed (68 before, plus 2 new).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (aggregate counts only; no patient codes, no emails) |
| Tests (`pytest experiments/epilepsy/tests -q`) | 70 passed, 0 failed |
| `package.py --verify C:\NeuroState_Fast\epilepsy\data --core` | verify OK (core): 4,535 files match; 631 seizure/ entries skipped |
| `package.py --verify C:\NeuroState_Fast\epilepsy\data` | verify OK: 5,166 files match |
| Package hashes unchanged | `MANIFEST.sha256` db91187f7ddf..., `PACKAGE_INFO.json` ba31768512af... (as in checkpoint 06) |

## Code pushed to NeuroState_V2
- `15e4510`: `package --verify --core` (skips `seizure/` for a core-only download), with 2 tests.

## Transferred (shared Drive, `shared/TRANSFER.md`)
None yet. Step 3 waits for two things:
1. The PC1 user confirms that `NeuroState_Transfer` is shared with exactly the five authorized members. The other members could not be reached yet to confirm their accounts.
2. The PC1 user runs the two 7-Zip commands (the user types the password).

Then the parts are copied into `NS_TRANSFER\package\`, their SHA-256 values recorded here, and the end of the Drive upload awaited.

## Problems and deviations
- **Archive folder:** the archives are first written into the workspace (`NS_WORKSPACE\epilepsy\transfer_out\package`), not straight into `NS_TRANSFER\package\`. Nothing reaches Drive before the sharing is confirmed. They are copied there in step 3.

## Questions for the director
none

## Next
- Finish prompt 07, step 3, once the PC1 user confirms the sharing and the archives are made.
- Then `08_raw_upload`.
