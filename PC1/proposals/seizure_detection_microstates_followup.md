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

### Addition (9 Dec, PC1 user): LaBraM with vs without microstates in seizure detection

**Study 2 will not answer this.** Study 2 tests epilepsy diagnosis (T1). Its `labram_ms` `pre` arm starts from **plain** LaBraM's stage 1 (`s1_labram_s<k>.pt`; `jobs.STAGE1_MODEL`), and its microstate branch starts fresh. So `labram_ms` has never been trained or scored on seizure detection, and no `s1_labram_ms` job exists (`jobs._RE_S1` accepts deep models only).

Today, in seizure detection on TUSZ eval (seed 0, threshold 0.5; PC1/13, PC1/14):

| | `eegnet` | `hybrid` | `labram` | `labram_ms` |
|---|---|---|---|---|
| Window AUC | 0.907 | 0.922 | 0.936 | **does not exist** |
| Event sensitivity | 0.70 | 0.65 | 0.75 | – |
| False alarms per 24 h | 165 | 68 | 283 | – |
| Share of alarms that hit a seizure | 0.34 | 0.56 | 0.22 | – |

**Asked for (PC1 user: one job, exactly like `s1_labram_s0`):** a single stage 1 job `s1_labram_ms_s0`, exploratory, added after Study 1 unblinding. Its only purpose is to answer one question: **does LaBraM with microstates score above `s1_labram_s0`'s TUSZ eval window AUC of 0.936, or not?**
- Same as `s1_labram_s0` in everything except the model: seed 0 (network seed 0), published LaBraM weights plus a fresh microstate branch (the `labram_ms` model), TUSZ train only, early stopping on TUSZ dev window AUC (patience 8), study template, threshold 0.5, 8 s, any overlap.
- Scored **once** on TUSZ eval, reported in the same table as above (window AUC, event sensitivity, false alarms per 24 h), whatever it shows.
- **Read with care:** one run against one run. LaBraM's five stage 1 seeds spread over 0.928-0.944 on TUSZ dev (PC1/13, PC2/04, PC5/03), so a gap smaller than about 0.01 cannot be told apart from run-to-run variation. Seeds 1-4 (Option B style) could be added later if the answer looks interesting.
- **Code:** PC4 (a new stage 1 job ID and the `labram_ms` stage 1 path; PC1 writes no code). **Run:** PC1, which holds TUSZ and the stage 1 microstate cache. About 35-50 min (`s1_labram_s0` took 34.5 min).
- **Kept apart from Study 2:** `s1_labram_ms` would be a new checkpoint, never used by any Study 2 job, so Study 2 stays as preregistered.
- **Also a new TUSZ eval look** beyond the preregistered seed 0, so it needs the team's agreement recorded in DECISIONS.

With this, both pairs (small model and large model) would have a with vs without microstates answer for seizure detection, next to the epilepsy answers (PC4/17 for EEGNet, Study 2 for LaBraM).

## For the hackathon

Before showing anything outside the five team members, PC1 asks for the director's and team's OK. Shown numbers would be aggregate only (no patient data), the TUH corpus would be cited (rule 6a), and the epilepsy result would be shown next to this one (rule 10). Study 2 scores stay closed until their own prompt.

Suggested honest wording: *"Adding microstates to EEGNet gave a small, consistent gain in seizure detection (exploratory), but no gain in diagnosing epilepsy from interictal EEG. No EEG model beat clinical side variables alone (T1 AUC 0.725)."*
