# Checkpoint: PC1 / 08_raw_upload

Status: PARTIAL
Date and time: 2026-12-02 18:25
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: not used (15e4510 on branch claude/zealous-hawking-8ht0u0 is current; no code was needed)
Ops repo commit at start: 42e4a8c

## What was done
- Checked the dependencies: checkpoint 07 is DONE, and `shared/DECISIONS.md` records TUH's authorization (NEDC email of 29 Nov naming the five members). `NeuroState_Transfer` is shared with exactly the five authorized members (Restricted, checked in checkpoint 07).
- Checked the locked tables against their SHA-256 (`labels.csv`, `meta.csv`, `splits/LOCK.sha256`). All match.
- Built the file list for all four datasets from the locked tables:
  - only patients in `labels.csv`;
  - only the recordings the study reads;
  - original folder structure kept.
  - The lists total 311.43 GB with 0 missing files. They live in the workspace (`epilepsy/transfer_out/raw/<dataset>/`), never in git.
- Wrote a `RAW_MANIFEST.sha256` for each dataset (SHA-256 and relative path of every raw file) and packed it inside that dataset's archive.
- **TUEP and TUAB are packed, uploaded and verified.**
  - The PC1 user ran 7-Zip and typed the password, then ran the `7z l` password check on part .001 of each set and reported it fine.
  - The SHA-256 of every part was computed.
  - Drive shows every part as uploaded, with Drive's MD5 equal to the local MD5 for all parts.
- A `PARTS_raw_<dataset>_2026-12-02.sha256` list sits next to each part set on Drive.
- TUSZ is listed and its manifest is written. The PC1 user is packing it now. TUEG Y is listed, but its manifest is not written yet.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `raw_tuep_2026-12-02.7z.001-.011` | `NeuroState_Transfer/raw/tuep/` | 11 parts, 20.78 GB | per part below |
| `PARTS_raw_tuep_2026-12-02.sha256` | `NeuroState_Transfer/raw/tuep/` | 11 lines | n/a |
| TUEP `RAW_MANIFEST.sha256` | inside the TUEP archive | 2,670 files | 1c47cb8c4048 |
| `raw_tuab_2026-12-02.7z.001-.008` | `NeuroState_Transfer/raw/tuab/` | 8 parts, 14.98 GB | per part below |
| `PARTS_raw_tuab_2026-12-02.sha256` | `NeuroState_Transfer/raw/tuab/` | 8 lines | n/a |
| TUAB `RAW_MANIFEST.sha256` | inside the TUAB archive | 1,406 files | f85ee04f0621 |
| TUSZ `RAW_MANIFEST.sha256` (written, not yet uploaded) | workspace; will go inside the TUSZ archive | 22,650 files | 6fae511853a9 |

## Numbers that matter
All numbers are summed from the file lists and archive parts:

| Dataset | Files | Raw size | Archive | Upload finished |
|---|---|---|---|---|
| tuep | 2,670 EDF | 34.53 GB | 20.78 GB, 11 parts | by 18:00, 2 Dec |
| tuab | 1,406 EDF | 26.84 GB | 14.98 GB, 8 parts | by 18:17, 2 Dec |
| tusz | 22,650 (EDF + `.csv` + `.csv_bi`) | 73.10 GB | packing | not yet |
| tueg_y | listed | rest of the 311.43 GB total | not started | not yet |

- Times are when the upload watcher (Drive for desktop's local database) first saw every part with a cloud ID.
- Archives come out about 40% smaller than the raw EDF.
- PC1's Drive storage use was 42.45 GB before this prompt (checkpoint 07). The four raw sets will add roughly 190 GB, far under 2 TB.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (no patient codes, no paths below the dataset level, no email addresses, no password) |
| Tests (`pytest ...`) | not run (no code changed) |
| Locked tables vs `LOCK.sha256` / recorded hashes | match |
| File lists: every listed file exists | 0 missing (all four datasets) |
| Password check `7z l` on part .001 (run by the PC1 user) | tuep OK, tuab OK |
| Drive cloud ID per part (uploaded, not just local) | tuep 11/11, tuab 8/8 |
| Drive MD5 = local MD5 per part | tuep 11/11, tuab 8/8 |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
Sent, 7z AES-256 with encrypted headers (`-mhe=on -mx=1 -v2g`), using the same team password as checkpoint 07 (given by phone or in person).

**`raw/tuep/raw_tuep_2026-12-02.7z`**: upload finished by 18:00, 2 Dec.

| Part | SHA-256 |
|---|---|
| .001 | a675d012377caa1be91f45e82b71918cf6a5302c472052061bc2b1140da699f6 |
| .002 | 2b9c2e901c1b4f965751109e48c6b2dc817338cb4d50c6a352ea6c766e359b3f |
| .003 | f4a3c9c29f9e05428627a04112c3a9281e3bacf9710d8c1e336da810815b8f82 |
| .004 | bba26d9533d316f24ae655296252e04c4077666f179e7caf3a457625084be138 |
| .005 | 2cd18e0881d652fe4079aff1ba30c18a5e566e58883d7c462d432357473bb260 |
| .006 | a4acca53aeaa733eb8977048e0e0d3bf38955fde5b931f56bc338dae52037966 |
| .007 | 41f40147255f27a2e8ddc654ede1f469956f8bc16eb8506fb6cc53e7a5dda117 |
| .008 | 69c832c77c2e8b6a5bff72fcbf42db6a12819fef89914a761a5d5e4440f67fa2 |
| .009 | e879c92c520579c501aaad785b0d988aec70e12615a5d793b5428ff6bbb147e9 |
| .010 | 910b0f6ecea08331447d435f7cf857ae60ef80c5429ad832e36b22d24449500b |
| .011 | 84140b84b92e491ff3c1976e011438c3fc04f17b9b33d47f186bb08d459fc2fd |

`RAW_MANIFEST.sha256` (inside): 1c47cb8c404841e632c81ba022bdb05379466c81fc8b3f8dbb4b8057ac48447d

**`raw/tuab/raw_tuab_2026-12-02.7z`**: upload finished by 18:17, 2 Dec.

| Part | SHA-256 |
|---|---|
| .001 | 4cd1a365074d5310e34af605bc2dbbdb01122e1a15ce06267cb1218d656e5b16 |
| .002 | e3508b46e81ef9e6df3631f7d846a1d3c185fcdaa0280457b3842f8d6342450b |
| .003 | bcdb733950e3f7f5df2b832a036c7f75a1ea78ef6d40d48c957a0d1bce81fdba |
| .004 | f9da06a0c65564984fdab3eea25223f5b6b5d37ca82329e53e0b2627cccf11e7 |
| .005 | e4107f0a4b574d58b612dfcfb3085d71a3852743eb91f999feb7d67c90b5d85c |
| .006 | 34c9c638979254cbcd742ff4523e3285499c4b3023f42658adcc1d7eb82daba9 |
| .007 | d7d3eea78b1bf8e37b5368c292a5adbd636a0b16a5183b73a565a04f6bbe0926 |
| .008 | 8e1927aafdc818cc40c0ad3a17523ab1a92fbe58325e777947c5ddbdd387cd1b |

`RAW_MANIFEST.sha256` (inside): f85ee04f0621dded607f345ba656c011d7249010c5c038339df86d9dd8086274

**To unpack** (receiver): run `7z x raw_<dataset>_2026-12-02.7z.001` with all parts in one folder and type the team password. Then check the extracted files against `RAW_MANIFEST.sha256` (paths are relative to the `G:\NeuroState` root).

## Problems and deviations
- Sizes are smaller than the prompt's estimates of 29 Nov: TUEP is 34.5 GB (estimate 37), TUAB 26.8 GB (29), TUSZ 73.1 GB (80). The lists include only patients in the locked `labels.csv`, and excluded conflict patients are left out, so smaller sizes are expected.
- The parts were hashed from the copy in `NeuroState_Transfer` (Drive for desktop cache), not from a separate staging folder. The Drive MD5 match shows the cloud copy equals what was hashed.
- The receivers have not test-unpacked these archives yet. The PC1 user ran only the `7z l` password check.
- The Nigeria and Guinea-Bissau sets (the external test) are not in this prompt's list, so they are not uploaded raw. Their preprocessed segments are already in the package from prompt 06.

## Questions for the director
- Should the raw Nigeria and Guinea-Bissau recordings also be uploaded (a fifth folder, `raw/external`)? They are small, but they are not in prompt 08.

## Next
Continue prompt 08: TUSZ (being packed now), then TUEG Y. Then mark this checkpoint DONE.
