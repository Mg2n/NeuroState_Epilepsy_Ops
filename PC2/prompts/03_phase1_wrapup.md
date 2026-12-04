# PC2 / 03: phase 1 wrap-up

Phase: 1
Depends on: `PC2/checkpoints/02_download_and_timing.md`
Writes code to: nothing (report only)

## Goal

Close phase 1 on PC2: the Koenig template, the model fingerprint, the NVIDIA setting and disk clean-up (decided 4 Dec, `shared/DECISIONS.md`).

## Steps

1. Pull NeuroState_V2.
2. **Koenig template:** `python -m experiments.epilepsy.level0.koenig_template --fetch` once (a download: ask the PC2 user). Report the SHA-256 it prints.
3. **Model fingerprint:** for eegnet, deep4, shallow, hybrid, seqcnn, labram: parameter count and SHA-256 of the sorted list of state-dict names and shapes from `build_model`. For deep4, also the exact arguments `build_model` passes to braindecode and the braindecode version. (PC3 measured deep4 at 2.66 GB vs your 0.12 GB; this tells us whether both build the same network.)
4. **Rule 19:** ask the PC2 user to set *NVIDIA Control Panel → Manage 3D settings → CUDA - Sysmem Fallback Policy → Prefer No Sysmem Fallback*, and to confirm.
5. **Archive parts:** with the PC2 user's OK, delete the 19 local parts in `C:\NeuroState_Workspace\transfer\package` (the package was verified in 02; Drive keeps the parts). Report free space on C: before and after.
6. **PowerShell history:** ask the PC2 user to confirm the password attempts were removed from PowerShell's history file (`(Get-PSReadLineOption).HistorySavePath`). Don't open the file yourself and don't print it.

## Checkpoint must include

- Template SHA-256, fingerprint table, rule 19 confirmed yes / no, free space on C:, history cleaned yes / no.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
