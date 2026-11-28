# PC1 / 03: real label tables and the label conflicts

Phase: 1
Depends on: `PC1/checkpoints/02_code_updates.md`
Writes code to: NeuroState_V2 only if a bug fix is needed (own files only)

## Goal

Build the real `labels.csv` and `meta.csv`, check every count against the plan, and confirm that every label conflict is excluded. **No split files yet** (prompt 04, after the director has reviewed the counts).

## Steps

1. Pull both repos. Use the NeuroState_V2 commit from checkpoint 02 or newer; record it. Write the real tables to `NS_DATA` (the dry-run folder `dryrun_01` can be deleted afterwards).
2. Run `labels.py` on the real data. Output to `NS_DATA` (local only).
3. **Compare with the plan** (`shared/PLAN.md`, *Data*): patients per group (100 / 306 / 295 / 100 / 1,151 / 148), TUSZ stage 1 lists 542 / 47 / 43 (decided 28 Nov), TUSZ Y with timed seizures 104, TUEP epilepsy with timed seizures 16, Nigeria 128 / 92 with a signal file (decided 28 Nov), Guinea-Bissau 51 / 46, the 23 + 29 patients of T3. Make a table: expected, found, difference. Explain every difference you can.
4. **Overlap check:** no patient in two label groups; the 20 TUEP patients also in TUSZ; the 12 normal-EEG patients also in TUSZ (1 with a seizure). Counts only.
5. **Label conflicts.** The team decided (28 Nov) to exclude every patient whose labels conflict between sources. Check that `labels.py` excluded them, and list how many per group. For each of the two known conflicts, and any new one, (1 TUEP control marked Epilepsy = Y in a metadata sheet; 1 normal-EEG patient whose free text mentions epilepsy), write a short description **without the patient code and without quoting the free text**: which sources disagree, what each says in one or two neutral words (e.g. "metadata sheet v19: Epilepsy = Y"; "free text: mentions epilepsy"), and confirm it was excluded. Keep the patient codes in a local file `label_conflicts.csv` only. If you find conflicts of a kind the team hasn't seen (more than the two known ones), list them under *Questions for the director* before prompt 04 runs.
6. **Group differences** (aggregate, for the shortcut checks later): per group, median age, % female, median year, main sampling rate, % with photic channel, median recording length. Compare with the table in the Final Epilepsy Plan, section 2.

## Done when

- `labels.csv` and `meta.csv` exist locally.
- Every count matches the plan, or every difference is explained.
- Every conflict is described and excluded.

## Checkpoint must include

- The expected / found table.
- The overlap counts.
- The conflict descriptions (no codes, no free text) and the number excluded per group.
- The group-differences table.
- SHA-256 of `labels.csv` and `meta.csv` (the hashes, not the files).

Then write the checkpoint as in the root `CLAUDE.md` and stop. The director reviews the counts before prompt 04 locks the splits.
