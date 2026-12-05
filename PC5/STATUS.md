# PC5 status

Phase: 1 (done), ready for phase 2
Last checkpoint: `02_download_and_timing` DONE (2026-12-05). Package downloaded and checked (19/19 parts, `--verify` OK, hashes = PC1/06), `NS_DATA` read-only. LaBraM runs through `run_job.py` in all arms and pools. Fingerprints equal PC1's. Timing in `units/timing.md`: 4.3-8.8 h per confirmation unit (3.4-6.9 h with 3 small jobs side by side). Earlier: `01_foundation_model_report` DONE (LaBraM chosen 3 Dec), `00_setup` DONE.
Next prompt: none released yet (`PC5/prompts/` ends at 02)
Waiting for: the phase 2 prompt (screening folds 2-3, stage 1 LaBraM seeds 3-4); the director's answers to checkpoint 02 questions (weights in `results.json`, Deep4 speed on Ada, 3 jobs side by side).
Open problems:
- Deep4 is about 10x slower under deterministic cuDNN on this GPU (2,519 vs 24,699 w/s GPU only); about 1.5 h per unit.
- `NS_TRANSFER` is the shortcut target folder under `G:\.shortcut-targets-by-id\...` (the decided `G:\My Drive\NeuroState_Transfer` is a `.lnk` file here); set in `ns_env.ps1` only.
- 7-Zip is a copy in the user's Downloads folder, not on PATH: printed commands use its full path.
Fixed: Drive backup folders removed (4 Dec); sysmem fallback off (checked); `lightgbm` installed; Koenig template fetched.
