# PC5 status

Phase: 2
Last checkpoint: `03_stage1_labram` DONE (2026-12-05). Stage 1 LaBraM seeds 3 and 4 trained (TUSZ dev window AUC 0.937 / 0.934; 15 / 14 epochs, 26 / 24 min) and uploaded encrypted to `NeuroState_Transfer/stage1/`. Earlier: `02_download_and_timing` DONE (package verified, `NS_DATA` read-only, timing in `units/timing.md`), `01` and `00` DONE.
Next prompt: none released yet (`PC5/prompts/` ends at 03)
Waiting for: the next prompt (screening folds 2-3).
Open problems:
- Deep4 is about 10x slower under deterministic cuDNN on this GPU (2,519 vs 24,699 w/s GPU only); about 1.5 h per unit.
- `NS_TRANSFER` is the shortcut target folder under `G:\.shortcut-targets-by-id\...` (the decided `G:\My Drive\NeuroState_Transfer` is a `.lnk` file here); set in `ns_env.ps1` only.
- 7-Zip is a copy in the user's Downloads folder, not on PATH: printed commands use its full path. 7-Zip 24.08 asks for the password once when packing: test each new archive with `7z t`.
