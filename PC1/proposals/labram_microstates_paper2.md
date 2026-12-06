# Proposal (PC1, 6 Dec 2026): LaBraM + microstates, run now, published in a second paper

Proposed by: Mohammed (PC1 user). Status: **proposal for the director**; nothing has been run and no code has been written.

## The idea

The main study asks whether microstates help a small network (hybrid vs EEGNet). The second paper would ask:
**do microstates still add something to a large pretrained EEG model (LaBraM)?**
- **If yes:** microstates carry information that even a foundation model does not learn by itself, which is a strong result for the microstate idea.
- **If no:** microstates mainly help small models trained on little data. That is also worth reporting.

## Two versions

| Version | What | New training | Cost |
|---|---|---|---|
| 1. **Late fusion** | 0.5 × LaBraM probability + 0.5 × `microstates_lr` probability per patient, from saved predictions. This is the same rule as the preregistered `late_fusion`, which uses EEGNet. | none | a merge step; minutes |
| 2. **LaBraM hybrid** | LaBraM with a microstate branch (template backfit traces, as the EEGNet hybrid uses), joined before the output layer | new model code + LaBraM-sized jobs | LaBraM job time on PC1: run A about 3 min, run B about 25 min, run C about 55 min per arm per fold (PC1/16, PC1/17) |

## Why now, and why on PC1

- **PC1 is free:** no prompt is left after PC1/17, and it is the fastest PC (RTX 5070).
- **Most inputs already exist:**
  - LaBraM predictions from screening and confirmation;
  - PC4's `microstates_lr` predictions;
  - the pinned study template (`7c321de2...`);
  - the stage 1 LaBraM checkpoints.
- **Rough PC1 time for version 2:**
  - screening, 5 folds × runs A-C, one arm: about 7-8 h; both arms about 15 h;
  - confirmation, chosen run, both arms, 75 units: several days on PC1 alone.

## Rules it keeps (so the main study stays clean)

1. **Separate from the main study.**
   - It is not a preregistered comparison of paper 1 and does not change paper 1's analyses or model choice.
   - Paper 1 may mention it only as exploratory.
2. **Its own preregistration for paper 2**, written and dated before any of its test numbers are seen.
   - It must say it was proposed on 6 Dec 2026, after fold 4 screening validation numbers had been viewed (no test numbers).
3. **Same test patients, same peeking rule.** It uses paper 1's folds and test sets, so its T1 / T2 / T3 numbers stay closed until paper 1's confirmation is complete (rule 14a, preregistration *Rules against peeking* 3). Validation only for any choice.
4. **Same data and code rules:**
   - one commit per unit;
   - claims in `PCn/units/claims.md` before running;
   - encrypted transfer only.

## What the director would need to decide

- [ ] Accept it as a paper 2 project, recorded in `shared/DECISIONS.md` with the date.
- [ ] Version 1 only, or versions 1 + 2.
- [ ] Who writes the LaBraM hybrid code (PC2 owns the model code; PC1 can do it if assigned).
- [ ] Release PC1 prompts for it, with PC1 as the main machine.
