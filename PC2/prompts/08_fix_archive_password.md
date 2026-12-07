# PC2 / 08: make PC2's screening archive open with the team password

Phase: 2
Depends on: `PC2/checkpoints/07_screening_attention.md`
Writes code to: nothing

## Goal

PC4 cannot open `NeuroState_Transfer/predictions/pred_PC2_scr_att_2026-12-07.7z` with the team archive password ("Wrong password"). Make PC2's screening archive open with the **team** password (the one PC1 uses for every archive), so PC4 can unpack it. No score is read.

## Steps

1. **Ask the PC2 user for the team archive password** (the PC1 user, Mohammed Alqarni, has it; by phone or in person). The user gives it in this chat (rule 5a).
2. **Test the existing archive with it:** `7z t "<NS_TRANSFER>\predictions\pred_PC2_scr_att_2026-12-07.7z" -p<team password>`.
   - **If it says "Everything is Ok":** the archive is fine; PC4 typed a different password. Tell the user: "PC2's archive opens with the team password; PC4 should use that one." Skip to step 5.
   - **If it says "Wrong password":** go on with step 3.
3. **Only if the user asks which password was used on 7 Dec:** look for the `7z a ... -p...` command of `pred_PC2_scr_att_2026-12-07.7z` in this PC's own Claude Code session history (the 07 session; the user can also reopen it with `claude --resume`), test it with `7z t`, and show it **to the PC2 user in this chat only**. Never write it into any file, checkpoint or commit.
4. **Repack with the team password:** from the same 78 `_rerun1` job folders in `NS_RESULTS` (without `progress.pt` / `progress.pt.prev`, the same files as in 07), make `pred_PC2_scr_att_2026-12-07_v2.7z` with `7z a -t7z -mhe=on -mx=1 -p<team password>`. Check it with `7z t` (390 files, "Everything is Ok") and check that a wrong password fails. Copy it to `NeuroState_Transfer/predictions/`. Leave the old archive there (PC4 ignores it once v2 exists).
5. Tell the user in one line what PC4 should now unpack (`..._v2.7z`, or the original with the team password).

## Checkpoint must include

- Which case happened (original fine, or repacked); for a repack: file count, size, SHA-256 of the v2 archive. Write "the password was given in the chat"; never the password.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
