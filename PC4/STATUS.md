# PC4 status

Phase: 0
Last checkpoint: `01_level0_and_checks` (PARTIAL, 2026-11-29): Level 0 models, job runner and both shortcut checks written and tested (84 tests pass, fake package). NeuroState_V2 commits `bdb9e59`, `bd2b6b2` are **local only**: push refused (403, no write access); the PC4 user skipped the push for now.
Earlier: `00_setup` (DONE): RTX 2060 6 GB, speed 0.53 of PC1, NeuroState_V2 `8c6824e`.
Next prompt: `02_merge_code`
Waiting for: PC3 checkpoint `01` (for 02); a route from the director to deliver 01's code to NeuroState_V2
Open problems:
- NeuroState_V2 push refused for the PC4 account; skipped for now by the PC4 user (checkpoint 01, question 1).
- Microstate map fit is slow for runs B / C (about 43 min per run C job; checkpoint 01, question 2).
- Workspace D: is a hard disk with about 21 GB free; needs at least 60 GB before `package_core` arrives.
- 7-Zip and Google Drive for desktop not installed; `NeuroState_Transfer` not yet shared with this account; `NS_TRANSFER` not set.
