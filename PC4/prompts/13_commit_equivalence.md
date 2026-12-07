# PC4 / 13: equivalent commits for Level 0 in the merge

Phase: 3
Depends on: `PC4/checkpoints/12_level0_confirmation.md`; `shared/DECISIONS.md` has the 7 Dec entry "PC4/12 question, option (a)"
Writes code to: NeuroState_V2 `experiments/epilepsy/merge.py` and tests

## Goal

The merge treats `e4ea966` (Level 0 confirmation) and `62a949d` (deep confirmation) as one commit for Level 0 jobs only (decided 7 Dec). No number changes, no rerun, no score read.

## Steps

1. Add an explicit list of equivalent commits (one entry: `e4ea966` = `62a949d`, scope: Level 0 jobs, with the decision date and a one-line reason). Any other pair stays a commit problem.
2. Tests: a Level 0 job at `e4ea966` next to deep jobs at `62a949d` gives no commit problem; a deep job at `e4ea966`, or any other mismatch, still does.
3. Whole suite with `--basetemp`; commit, push, record the hash.
4. Completeness-only merge over PC4's 75 Level 0 confirmation jobs plus PC1's 180 deep confirmation jobs, if PC1's archive `pred_PC1_conf_*` is on Drive (download, check SHA-256s against PC1/21, team password): finished counts and 0 problems. No scores.

## Checkpoint must include

- Commit; changed functions; test counts; the merge result.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
