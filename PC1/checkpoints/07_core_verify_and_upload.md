# Checkpoint: PC1 / 07_core_verify_and_upload

Status: DONE (both archives are uploaded to `NeuroState_Transfer/package/` and checked against Drive's own checksums. The folder is shared with exactly the five authorized members, and the team password was given by phone or in person.)
Date and time: 2026-11-30 (steps 1-2), 2026-12-02 01:16 (upload finished), 2026-12-02 (sharing confirmed)
Machine: PC1 (RTX 5070)
Who ran it: PC1 user, via Claude Code
NeuroState_V2 commit used: 15e4510 (branch claude/zealous-hawking-8ht0u0), unchanged since 30 Nov
Ops repo commit at start: 37ea5de (30 Nov); 11008ee (2 Dec, upload)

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
- **Archives (1 Dec):** the PC1 user ran 7-Zip and typed the password; Claude Code never saw it.
  - A first set (`*_2026-11-30.7z`) was made, then dropped: the password had been written in the chat with Claude Code, against `shared/TRANSFER.md`.
  - The final set (`*_2026-12-01.7z`) uses a new password. It was made in the 7-Zip window with: 7z, Fastest, 2G volumes, AES-256, encrypted file names.
  - Core: the 8 core items (`labels.csv`, `meta.csv`, `side_variables.csv`, `PACKAGE_INFO.json`, `MANIFEST.sha256`, `splits/`, `windows19/`, `windows10/`). Stage 1: `seizure/`.
- Claude Code checked that both archives refuse a wrong password and do not list file names without it. It then computed the SHA-256 of every part into `PARTS_2026-12-01.sha256`.
- **Upload (2 Dec):** robocopy put the 19 parts and `PARTS_2026-12-01.sha256` into `NS_TRANSFER\package\`: 20 files, 0 failed, 39,802,886,926 bytes, 353 s.
  - Google Drive for desktop finished the upload at 01:16. Upload progress was read from Drive for desktop's local metadata (all 20 items have cloud IDs).
  - The MD5 that Drive stores for each uploaded file equals the MD5 of the local part, for all 20 files.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `package.py` `--core` + 2 tests | NeuroState_V2 `experiments/epilepsy/` | commit 15e4510 | n/a |
| Data package (unchanged) | `C:\NeuroState_Fast\epilepsy\data` | 43.42 GB, 5,166 files | MANIFEST db91187f7ddf, PACKAGE_INFO ba31768512af |
| `package_core_2026-12-01.7z.001`-`.011` | `NS_TRANSFER\package\` (and `NS_WORKSPACE\epilepsy\transfer_out\package`) | 11 parts, 22,681,483,685 bytes | listed below |
| `package_stage1_2026-12-01.7z.001`-`.008` | same | 8 parts, 17,121,401,363 bytes | listed below |
| `PARTS_2026-12-01.sha256` | same | 1,878 bytes, 19 lines | the list below |

## Numbers that matter
- `--verify --core`: 4,535 files match, 631 `seizure/` entries skipped (4,535 + 631 = 5,166), 42 s.
- Full `--verify`: 5,166 files match, 78 s.
- Tests: 70 passed (68 before, plus 2 new).
- Archives: 19 parts, 39,802,885,048 bytes (core 22.68 GB from 26.28 GB of files; stage 1 17.12 GB from 20.34 GB).
- Upload: about 40 GB in about 50 min after the copy (00:29 to 01:16).

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (aggregate counts and archive checksums only; no patient codes, no emails, no password) |
| Tests (`pytest experiments/epilepsy/tests -q`) | 70 passed, 0 failed |
| `package.py --verify C:\NeuroState_Fast\epilepsy\data --core` | verify OK (core): 4,535 files match; 631 seizure/ entries skipped |
| `package.py --verify C:\NeuroState_Fast\epilepsy\data` | verify OK: 5,166 files match |
| Package hashes unchanged | `MANIFEST.sha256` db91187f7ddf..., `PACKAGE_INFO.json` ba31768512af... (as in checkpoint 06) |
| Archives encrypted, names hidden | `7z l` with a wrong password: "Cannot open encrypted archive" for both |
| Copy to `NS_TRANSFER\package\` | robocopy: 20 copied, 0 failed; sizes equal to the local parts |
| Drive upload finished | 20/20 files have cloud IDs, 01:16 on 2 Dec |
| Drive's MD5 = local MD5 | 20/20 files |
| `7z t` with the password (sender side) | not run: the PC1 user chose to skip it. Each receiver's `package.py --verify` (full or `--core`) checks every file after unpacking |

## Code pushed to NeuroState_V2
- `15e4510`: `package --verify --core` (skips `seizure/` for a core-only download), with 2 tests.

## Transferred (shared Drive, `shared/TRANSFER.md`)
Folder `NeuroState_Transfer/package/`, uploaded 2 Dec 2026, 01:16 (+03). The same list is in the folder as `PARTS_2026-12-01.sha256`. One team password, shared by phone or in person.

```
4af740549c4317ed67c66258dd929e2e03b266ff76db03a34bd838a82bf6aaae  package_core_2026-12-01.7z.001
e990b1e751a13f225a8b6ce5c69352ee87e00cac3cb38f39a7e17373467669ca  package_core_2026-12-01.7z.002
83e76cd9a64fb17ae644f37d65fc79bbd2d02bc8f1702decec97e006950736b1  package_core_2026-12-01.7z.003
836859946e6a73ed07b15b9b3d70ecc404ba5b8b4dafc80e1fc3de1d97fc75cd  package_core_2026-12-01.7z.004
1a89882ff13eee7b288c24849d55b42b9ef831ce59e3795ef6215100d99c80a8  package_core_2026-12-01.7z.005
827ab44c3e68e8d667f615d2efb897a0a62bc3d52027762010b7837c015e789b  package_core_2026-12-01.7z.006
d3b37e8ab083aacfb93656fec4082382ebb15301d07afb256845aee840906b6f  package_core_2026-12-01.7z.007
f109fa55377db6e5d3364978c9efbe9e8a74c57096019231d94fa3da9429f0af  package_core_2026-12-01.7z.008
21f23796b2ba6daec8b85b13164ad59edbb33a413637c6c9165c119eb0434788  package_core_2026-12-01.7z.009
f40644809898bd9c951a11592a3a8b45f2b0331be9910885990d8b6a5ed82048  package_core_2026-12-01.7z.010
4a062afce928036e53f3de9937176cb0cb567c7b913c37ba05701e9b28ad3099  package_core_2026-12-01.7z.011
d0e190eb4456c135616f37a618aa62d8b4ed579dc72ed0c236c72bf580689ae6  package_stage1_2026-12-01.7z.001
1f1dffcaec473ce76d3eafa005369e6c348acff0148c37e038bf8309bf855698  package_stage1_2026-12-01.7z.002
6b18af5cbeeb87af28da40fd54b120eb38137a8900bce09fc4373e984c5ec72e  package_stage1_2026-12-01.7z.003
80606ad3599847e55fdc523646b8d007f745ab74ff1e12d0dedd8532a26de8bc  package_stage1_2026-12-01.7z.004
7455b5bc62ff9440b06858d349ac8f1fce0e2355e19943ffdf05aad366970dd2  package_stage1_2026-12-01.7z.005
5adebea81a899d1fc3fe7a85fc18fab65b3b98a91a2b9580b015c36c20c59e85  package_stage1_2026-12-01.7z.006
a9f5637a486598506bd4de76f0261ca2bf190edb8e41d30393fa18078901ad53  package_stage1_2026-12-01.7z.007
f926df7257eb65839314580e114f7344c0922ae8fffa698df1d8660b32d03ca2  package_stage1_2026-12-01.7z.008
```

Unpack (receiver): core only: `7z x "%NS_TRANSFER%\package\package_core_2026-12-01.7z.001" -o"%NS_DATA%"`, then `package.py --verify %NS_DATA% --core`. Full package: also `7z x "...\package_stage1_2026-12-01.7z.001" -o"%NS_DATA%"`, then `package.py --verify %NS_DATA%`.

Sharing, confirmed by the PC1 user on 2 Dec, after the upload:
- `NeuroState_Transfer` is owned by the PC1 user (Mohammed Alqarni).
- It is shared by account with Nawaf Alghamdi, Abdulrahman Sunni, Maan Alghamdi and Mohammed Alasad, all Editors.
- General access: Restricted. "Editors can change permissions and share": off.
- Three of the four accounts were seen in Drive's *Who has access* panel. The PC1 user then added the fourth and confirmed the two settings.
- The team password was given by phone or in person.
- The upload ran while the folder was still private to the PC1 user, which is stricter than the planned sharing.

## Problems and deviations
- **Incident: unencrypted backup of G: to the PC1 user's Drive.**
  - Google Drive for desktop on PC1 had `G:\` set as a backup folder (the "Computers" backup), most likely since about 30 Nov. It uploaded G: (about 850 GB, including raw TUH EDF files and the workspace) **unencrypted** into the PC1 user's private Drive. That is against `shared/TRANSFER.md` and the NEDC terms.
  - It was found on 2 Dec, when the Drive storage showed 852 GB used.
  - It was never shared with anyone.
  - The PC1 user stopped the backup and deleted the copy from Drive, then emptied the trash. Claude Code checked Drive for desktop's settings on PC1: no backup folders remain.
  - The package upload itself used only the encrypted archives in `NeuroState_Transfer`.
- **Password and archive set changed:** the first password was typed into the chat with Claude Code, so it counts as exposed.
  - The archives were remade with a new password, and the date in the names changed to 2026-12-01.
  - The old parts (`*_2026-11-30.7z.*`, 21 parts, about 42 GB) were never put into `NeuroState_Transfer`. They are still in `NS_WORKSPACE\epilepsy\transfer_out\package`, waiting for the PC1 user's OK to delete them.
  - Their encrypted copies were also caught by the G: backup above and deleted with it.
- **Upload before sharing:** prompt 07 asks for the sharing confirmation first. The folder was kept private instead (only the owner could open it), and was shared with the four members after the upload.
- **Drive storage after cleanup:** 42.45 GB of 2 TB used, which is about the package (39.8 GB) plus the PC1 user's own files. This confirms the G: backup copy is gone.
- **Archive size:** the final set is about 5% smaller than the first set made from the same files with `-mx=1` on the command line (22.68 vs 23.80 GB core, 17.12 vs 18.20 GB stage 1). The 7-Zip window's "Fastest" setting likely compresses a little differently. The archive was not tested with the password on PC1. Each receiver's `--verify` is the check.
- **Archive folder:** the archives are made in the workspace (`NS_WORKSPACE\epilepsy\transfer_out\package`) and then copied to `NS_TRANSFER\package\`, as planned in the 30 Nov version of this checkpoint.

## Questions for the director
1. The G: backup incident above: should it be reported to NEDC, and is anything else needed beyond stopping and deleting the backup?
2. PC4 needs only the core. Is Editor fine for all four, or Viewer for PC4 (`shared/TRANSFER.md` allows either)?

## Next
- PC2-PC5 can download now: PC2, PC3 and PC5 take both archives, PC4 only the core. They check the parts against the list above, unpack, and run `--verify`.
- Delete the old `*_2026-11-30.7z.*` parts once the PC1 user says yes.
- Then `08_raw_upload`.
