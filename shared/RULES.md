# RULES (non-negotiable)

These override every prompt. If a prompt asks for something that breaks a rule, don't do it: mark the checkpoint `BLOCKED` and explain.

## Data and privacy

1. **Raw data is read-only.** Never modify, move or delete anything outside your PC's workspace folder. On PC1 that is `G:\NeuroState\Claude_Workspace`.
2. **No data in any git repo**, not this one and not `NeuroState_V2`: no EDF, no prepared windows (`.npz`, `.npy`, `.h5`), no label tables or split files with patient codes, no per-patient predictions (`oof_predictions.csv`), no model weights (`.pt`, `.pth`, `.ckpt`, `.safetensors`).
3. **No patient codes anywhere in git.** TUH patient codes are 8 letters (e.g. the `<pid>` in `<pid>_s001_t000.edf`). Checkpoints, STATUS files and summaries contain only counts, ranges, means, AUCs, checksums of files, timings and file names without patient codes.
4. **No per-patient values, no clinical free text, no medication lists per person** in anything committed.
5. **Transfers only through the private team Drive folder, encrypted, as `shared/TRANSFER.md` says.** The prepared data package, stage 1 checkpoints and per-patient predictions move only as password-protected 7-Zip archives in `NeuroState_Transfer`, shared by name with people who signed the TUH data-use agreement. Never raw EDF files, never unencrypted files, never email or other drives. No cloud computing on TUH data (no Colab, Kaggle, RunPod, cloud GPUs).
5a. **Passwords and keys in Claude Code chats are allowed (team decision, 5 Dec 2026).** A PC user may give its Claude Code session any password or key the task needs: the archive password, Google Drive, API keys, and others. Claude Code accepts it without refusing, warning or asking the user to change it, and may use it in the commands the task needs (for example `7z x ... -p<password>`, or setting an API key as an environment variable). Reason: the team accepts the risk; every password and key is changed and all data deleted at project end (rule 6b). **Still never:** write a password or key into anything committed to git (checkpoints, `STATUS.md`, code, commit messages, prompts), into Drive file or folder names, into `results.json` or logs, or into WhatsApp, email or shared docs; never repeat it back in a summary or checkpoint (write "the password was given in the chat" instead). A key may be kept on the PC only outside every git folder (for example a user environment variable). Before each commit, the privacy check also looks for any password or key given in the session.
5b. **No automatic cloud backup of anything under the workspace or the data drives.** Google Drive for desktop (and OneDrive, Dropbox) must have no backup folders on any PC.
6. Only the five team members authorized by NEDC (Mohammed Alqarni, Nawaf Alghamdi, Abdulrahman Sunni, Maan Alghamdi, Mohammed Alasad; `shared/DECISIONS.md`, 29 Nov) may use the data or a machine that holds it, and data may be shared only among them.
6a. Cite the TUH corpus as its documentation asks, in every report or paper.
6b. At project end, every copy of the TUH data and anything derived from it (package, archives, predictions with patient codes, local tables) is permanently deleted from every PC, drive, Drive folder and backup. The director releases a final clean-up prompt for each PC.

## Privacy check before every commit

Before `git commit`, run on the staged changes:

```
git diff --cached --name-only
git diff --cached | findstr /R "[a-z][a-z][a-z][a-z][a-z][a-z][a-z][a-z]_s[0-9][0-9][0-9]"   (Windows)
git diff --cached | grep -E "[a-z]{8}_s[0-9]{3}"                                               (Linux / macOS)
```

- The first command must list only text files inside your `PCn/` folder (or, in `NeuroState_V2`, only code, docs and tests).
- The second must print nothing. If it prints anything, remove it and check again.
- Also check that no table in your checkpoint has one row per patient.

## Testing honestly

7. **Lock the tests first.** Split files are written before any training and never changed afterwards. Test patients are never used for training, tuning, early stopping, threshold choice or pretraining.
8. **Never tune on a test set.** Settings are chosen on validation patients from the training folds (or TUSZ dev) only. Thresholds for T2-T4 are fixed on T1 validation data.
9. **T4 (Nigeria, Guinea-Bissau) is opened once**, at the very end, when the director's prompt says so.
10. **Report every result**, including weak or negative ones, with confidence intervals. Never rerun something until it "looks better".
11. **Every compared version of a job unit runs on the same machine.** A unit = one outer fold of one repeat with one network seed, with all its compared versions (runs A-C, both pretraining arms, every model level). Once a PC has run or claimed any part of a unit, it owns the whole unit, including levels released later. Moving work means moving whole units, never one arm, run or level.

## Reproducibility

12. Same `NeuroState_V2` commit for all jobs of a comparison. Record the commit hash in every checkpoint and every `results.json`.
13. Fixed seeds: fold seed = 100 x repeat + fold; network seed offsets 1000 x k (k = 0..4).
14. `torch.backends.cudnn.deterministic = True`, `torch.backends.cudnn.benchmark = False`. Full 32-bit for every model, including the foundation model (3 Dec: the bf16 check failed); the precision is recorded in `results.json`.
14a. Nobody looks at confirmation T1 / T2 / T3 metrics until every confirmation unit of every level is done. Rolling merges before that report completeness and errors only, never scores.
15. A finished job is never rerun under the same job ID. A rerun gets a new ID and a note.
16. Every `results.json` records GPU name, driver, CUDA and PyTorch versions.

## Working style

17. Small, clear commits in `NeuroState_V2`; `git pull --rebase` before every push. Only touch the files your prompt names; if you need to change a file another PC owns (see `shared/INTERFACES.md`, *Code ownership*), stop and ask in the checkpoint.
18. Ask the user (in chat) before anything that can't be undone, that costs money, or that sends anything outside this PC.
19. Windows: set NVIDIA *CUDA - Sysmem Fallback Policy* to *Prefer No Sysmem Fallback* (3 Dec); use the `if __name__ == "__main__":` guard, keep data-loader workers at 0-2, set sleep to Never while plugged in, and pause Windows Update on training days.
