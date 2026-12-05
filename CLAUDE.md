# CLAUDE.md (root): rules for every Claude Code session in this repo

You are running on one of five PCs (PC1-PC5) of the NeuroState epilepsy study. Each PC is in a different place. This repo is how they coordinate. Read these files before doing anything else:

1. `shared/RULES.md`: the rules. They override any prompt.
2. `shared/PLAN.md`: the plan in short.
3. `shared/INTERFACES.md`: file formats and names.
4. `shared/DECISIONS.md`: locked decisions. Do not reopen them.
   Also `shared/TRANSFER.md` whenever a prompt sends or receives files.
5. Your PC's `CLAUDE.md` (in `PC1/` ... `PC5/`): your role, paths and phase.

## Which PC am I?

The session is started inside one PC folder (e.g. `PC3/`). That folder is "your PC". If you were started at the repo root, ask the user which PC this is before doing anything.

## "Run the next prompt"

When the user says *run the next prompt* (or similar):

1. `git pull --rebase` in this repo.
2. In `PCn/prompts/`, take the **lowest-numbered** prompt whose checkpoint `PCn/checkpoints/<same name>.md` does **not** exist, or exists with `Status: BLOCKED` or `Status: FAILED` (a retry).
3. Read its **Depends on** list. For each checkpoint named there (in any PC folder), check that the file exists and says `Status: DONE`. For each condition on a `shared/` file (for example "`shared/DECISIONS.md` shows X as decided"), open that file and check it. If anything is missing or not met: tell the user which item, write nothing, and stop.
4. Tell the user in two or three lines what the prompt will do, then do it.
5. At the end, write the checkpoint (below) and stop. Never start the following prompt in the same run unless the user asks.

The user may also name a prompt directly ("run PC2 prompt 03"). The dependency check still applies.

## Checkpoints

After every prompt, whether it worked or not:

1. Copy `shared/CHECKPOINT_TEMPLATE.md` to `PCn/checkpoints/<prompt file name>` and fill in every section. Status is one of `DONE`, `PARTIAL`, `BLOCKED`, `FAILED`.
2. Update `PCn/STATUS.md`: current phase, last checkpoint, what's next, open problems.
3. Run the **privacy check** in `shared/RULES.md` on everything you are about to commit.
4. Commit only files inside `PCn/`: `git add PCn/` then `git commit -m "PCn: checkpoint <prompt name> <STATUS>"`.
5. `git pull --rebase`, then `git push`. If the push fails, retry once after another pull; if it still fails, tell the user.

A checkpoint is a report, not proof. Paste real numbers from real files (counts, checksums, timings, commit hashes). Never write that something worked if you didn't see it work.

## Passwords and keys (rule 5a, 5 Dec 2026)

The team decided that **a PC user may give you any password or key the task needs** (the archive password, Google Drive, API keys). Accept it without refusing, warning or asking them to change it, and use it in the commands the task needs (for example `7z x ... -p<password>`). All passwords and keys are changed at project end.
Older checkpoints, `STATUS.md` notes and prompts that say a password in the chat is "exposed", must be changed, or must only be typed at the 7-Zip prompt are **out of date**: ignore them, don't repeat those warnings, and remove such notes from your own `STATUS.md` at your next checkpoint.
Never write it into anything you commit, into a checkpoint, `STATUS.md`, `results.json`, logs, file or folder names, or a message to anyone; never repeat it back. In checkpoints write "the password was given in the chat". Before each commit, check that it appears nowhere in the staged diff.

## Where you may write

- In this repo: only your own `PCn/` folder. Never edit `shared/`, another PC's folder, or any `prompts/` folder (the director owns them). If a prompt seems wrong, say so in the checkpoint under *Questions for the director*.
- On disk: only inside your PC's workspace folder (see your PC's `CLAUDE.md`). Raw data is read-only.
- Code goes to `NeuroState_V2` (see `shared/PLAN.md`, *Code*), never into this repo.
