# PC1 / 02: real label tables and the label conflicts

Phase: 1
Depends on: `PC1/checkpoints/01_data_code.md`
Writes code to: NeuroState_V2 only if a bug fix is needed (own files only)

## Goal

Build the real `labels.csv` and `meta.csv`, check every count against the plan, and prepare the two label conflicts for the team to decide. **No split files yet** (prompt 03, after the decision).

## Steps

1. Pull both repos. Use the NeuroState_V2 commit from checkpoint 01 or newer; record it.
2. Run `labels.py` on the real data. Output to `NS_DATA` (local only).
3. **Compare with the plan** (`shared/PLAN.md`, *Data*): patients per group (100 / 306 / 295 / 100 / 1,151 / 148), TUSZ 579 / 53 / 43, TUSZ Y with timed seizures 104, TUEP epilepsy with timed seizures 16, Nigeria 128 / 97, Guinea-Bissau 51 / 46, the 23 + 29 patients of T3. Make a table: expected, found, difference. Explain every difference you can.
4. **Overlap check:** no patient in two label groups; the 20 TUEP patients also in TUSZ; the 12 normal-EEG patients also in TUSZ (1 with a seizure). Counts only.
5. **Label conflicts.** For each of the two flagged conflicts (1 TUEP control marked Epilepsy = Y in a metadata sheet; 1 normal-EEG patient whose free text mentions epilepsy), write a short description **without the patient code and without quoting the free text**: which sources disagree, what each says in one or two neutral words (e.g. "metadata sheet v19: Epilepsy = Y"; "free text: mentions epilepsy"), and the options (keep, relabel, exclude). Keep the patient codes in a local file `label_conflicts.csv` only.
6. **Group differences** (aggregate, for the shortcut checks later): per group, median age, % female, median year, main sampling rate, % with photic channel, median recording length. Compare with the table in the Final Epilepsy Plan, section 2.

## Done when

- `labels.csv` and `meta.csv` exist locally.
- Every count matches the plan, or every difference is explained.
- The two conflicts are described for the team, with options.

## Checkpoint must include

- The expected / found table.
- The overlap counts.
- The two conflict descriptions and options (no codes, no free text), under *Questions for the director*.
- The group-differences table.
- SHA-256 of `labels.csv` and `meta.csv` (the hashes, not the files).

Then write the checkpoint as in the root `CLAUDE.md` and stop. The team decides the conflicts; the director records the decision in `shared/DECISIONS.md` and releases prompt 03.
