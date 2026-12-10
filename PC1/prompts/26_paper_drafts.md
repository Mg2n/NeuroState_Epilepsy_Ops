# PC1 / 26: paper drafts (T1-T3), Study 1 and Study 2

Phase: writing
Depends on: `PC4/checkpoints/24_t4_level0.md` (DONE); `shared/DECISIONS.md` has the 10 Dec entry "PC1 writes the T1-T3 paper drafts"
Writes code to: nothing (text only; figures from aggregate files are allowed)

## Goal

Write two full manuscript drafts in Markdown, from the results already opened, so that T4 can be opened afterwards (preregistration: "after T1-T3 are written up"). **No new result is computed.** T4 is opened by PC4/25 in parallel (team go 10 Dec, recorded deviation): if `PC4/units/t4_final_*` exists when you write, fill the T4 cells and **one** T4 paragraph per paper from it, and add the deviation sentence (T4 opened before the T1-T3 write-up; T1-T3 results were fixed and committed before). Otherwise write `[T4: pending PC4/25]`. Never change T1-T3 text because of T4.

## You may read (full read access, decided 10 Dec)

- `shared/` (PREREGISTRATION, STUDY2_PREREGISTRATION, DECISIONS, PLAN, INTERFACES, STATUS_LOG).
- Every checkpoint of every PC.
- Result files: `PC4/units/t4_final_*` (when it exists), `PC4/units/study1_final_2026-12-08/`, `study2_final_2026-12-09/`, `explore_eegnet_2026-12-09/`, `followups_2026-12-10/`, `choice_scr_2026-12-07.json`, `choice_s2scr_2026-12-08.json`.
- Every number in a draft must come from one of these files; cite the file in an HTML comment beside the table (`<!-- source: ... -->`). If a number you want is not there, write `[number needed: ...]` instead of computing it.

## Output (in `PC1/drafts/`)

1. `paper1_study1.md`: **Study 1**, the preregistered model-level study.
   - Title, abstract (structured, at most 300 words), introduction, methods, results, discussion, limitations, conclusion, data and code availability, references to fill.
   - Methods: data and test sets T1-T4; preprocessing; levels 0-3; runs A-C; arms; screening and confirmation; statistics (corrected resampled t-test, patient bootstrap, Holm over 41, threshold at 90% specificity, seed ensemble); the side-variable baseline; the preregistration with **amendments 1-3** and both **recorded deviations** (6 Dec fold 4 validation look; mean pooling found by PC4 and the rerun).
   - Results: T1 per level and arm, the 41 comparisons, T2, T3, short recordings, the side-variable reference.
   - **Exploratory section, labelled "added after unblinding":** the EEGNet with / without microstates pair; the machine check (same job on two GPUs); the hybrid-vs-LaBraM follow-up (4 comparisons, the cost table, the ablation with both summaries and the Holm decision).
2. `paper2_study2.md`: **Study 2**, LaBraM with vs without microstates.
   - Same sections. Primary result, secondary T1 / T2 / T3 / short recordings / both arms in screening, side-variable reference.
   - **Exploratory section:** microstates in seizure detection (5 seeds per model, matched operating points), with the single-run seed-0 value reported only as one of the five.
3. `figures/`: PNG figures made only from the aggregate files above, with the script that made them kept **outside the repo** in your workspace.
4. `drafting_notes.md`: open questions for the team, every `[number needed]`, and every place you were unsure of the wording.

## Writing rules

- **Honest framing.** State nulls as precise nulls with their intervals ("a gain above about 0.02 AUC is excluded"). Never call a difference that fails Holm a finding. Every EEG model is below the side-variable reference: say so in the abstract of both papers. "Hybrid matches LaBraM at 70x fewer parameters" may be said; "beats" may not.
- Label every exploratory result "exploratory, added after unblinding".
- Credit TUH (rule 6a) and the external datasets; no patient code, no file path with a patient code, no password, no private link (privacy check before commit).
- Plain, short sentences; tables for numbers; no claim beyond the data.

## Checkpoint must include

- Files written, word counts, the list of sources used, the `[number needed]` and `[T4: pending]` counts, and the open questions for the team.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
