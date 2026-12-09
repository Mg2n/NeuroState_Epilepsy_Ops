# Proposal (PC1, 9 Dec 2026): microstates and seizure detection, a fair follow-up and how to report it

Proposed by: Mohammed (PC1 user). Status: **proposal for the director and the team**. Nothing has been run, no code has been written and no new score has been read: every number below is already in a checkpoint.

## What we noticed

In stage 1 (seizure detection on TUSZ), EEGNet with microstates (`hybrid`) did a little better than EEGNet without them (`eegnet`):

| Stage 1 (TUSZ) | `eegnet` (without) | `hybrid` (with) | Source |
|---|---|---|---|
| Eval window AUC, seed 0 (scored once) | 0.907 | 0.922 | PC1/13, PC1/14 |
| Dev window AUC, mean of seeds 0-4 | 0.910 (range 0.902-0.913) | 0.917 (range 0.914-0.920) | PC1/13, PC3/04, PC1/14, PC1/20 |
| Eval event sensitivity, seed 0 (threshold 0.5) | 0.70 (242 / 344) | 0.65 (224 / 344) | PC1/13, PC1/14 |
| Eval false alarms per 24 h, seed 0 (threshold 0.5) | 165 | 68 | PC1/13, PC1/14 |

- **Every `hybrid` seed's dev AUC is at or above the best `eegnet` seed's.** The gap is small (+0.007 on the mean), but it is the same direction in all 5 seeds.
- **Microstates alone carry little seizure information:** `seqcnn` (microstate sequence only) has eval AUC 0.555 (PC1/14).
- **This contrasts with the epilepsy question.** For T1 epilepsy vs no epilepsy, microstates gave no gain in EEGNet: `hybrid` vs `eegnet`, run B, `pre` 0.626 vs 0.637, `scratch` 0.569 vs 0.569 (PC4/17, exploratory).

The PC1 user would like to mention this in the paper and at a hackathon. Before that, it needs a fair test and an honest description.

## Why the current numbers are not enough

1. **Not preregistered.** Stage 1 has no "with vs without microstates" hypothesis, so this is exploratory.
2. **Only seed 0 was scored on TUSZ eval** (preregistration: "Stage 1 detector on TUSZ eval (seed 0, once)"). Seeds 1-4 have dev numbers only, and TUSZ dev also chose the best epoch, so dev AUCs are optimistic for both models.
3. **The false-alarm row is not fair on its own.** Both models used threshold 0.5. `hybrid` raises fewer alarms partly because it is more cautious: it also catches fewer seizures. False alarms should be compared at the same sensitivity.
4. **No interval or test.** There is no confidence interval or p-value for the gap.
5. **Size and code differ.** `hybrid` has 8,370 parameters, `eegnet` 1,922 (PC1/11). Seed 0 of `eegnet` ran at `4819e13`, `hybrid` at `faf2ac7` (study template); seeds 1-4 at other commits.

## What is asked for (director and team to decide)

**Option A: report only, no new look (smallest).** Describe the table above in the paper as an exploratory stage 1 observation, with points 1-5 as limitations, next to the null epilepsy result.

**Option B: a fair exploratory test (recommended), labelled "added after Study 1 unblinding".**
- (a) Score `s1_eegnet_s1..s4` and `s1_hybrid_s1..s4` once on TUSZ eval. This is a **new look at TUSZ eval** beyond the preregistered seed 0 and needs the team's agreement, recorded in DECISIONS.
- (b) Fixed in advance: window AUC per seed, mean over the 5 seeds, patient bootstrap 95% interval on the paired difference; false alarms per 24 h at **matched event sensitivity** (for example at `eegnet`'s sensitivity), plus sensitivity at matched false alarms; event settings as on 2 Dec (8 s, any overlap).
- (c) Same commit for both models where possible. If not, say so.
- (d) Report whatever it shows, positive or not.
- PC1 holds all ten stage 1 checkpoints (or can download them), but writes no code (6 Dec): the scoring script would come from PC4.

**Option C: no follow-up.** Leave stage 1 as it is.

## For the hackathon

Before showing anything outside the five team members, PC1 asks for the director's and team's OK. Shown numbers would be aggregate only (no patient data), the TUH corpus would be cited (rule 6a), and the epilepsy result would be shown next to this one (rule 10). Study 2 scores stay closed until their own prompt.

Suggested honest wording: *"Adding microstates to EEGNet gave a small, consistent gain in seizure detection (exploratory), but no gain in diagnosing epilepsy from interictal EEG. No EEG model beat clinical side variables alone (T1 AUC 0.725)."*
