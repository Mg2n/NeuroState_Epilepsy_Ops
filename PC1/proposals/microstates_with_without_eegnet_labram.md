# Proposal (PC1, 8 Dec 2026): with vs without microstates, in a small and a large model

Proposed by: Mohammed (PC1 user). Status: **proposal for the director and the team**; nothing has been run and no code has been written.

## The main idea

**Hypothesis: adding microstates makes AI models better at telling epilepsy from an EEG.**

This is the project's main idea, so it should be tested the same way in a small model and a large one:

| | Without microstates | With microstates | State |
|---|---|---|---|
| **Small model** | EEGNet (`eegnet`) | EEGNet + microstates (`hybrid`) | `hybrid` confirmation is done (run B, both arms, 75 units). **`eegnet` confirmation does not exist: this is the gap.** |
| **Large model** | LaBraM (`labram`) | LaBraM + microstates (`labram_ms`) | Study 2, preregistered 7 Dec. PC2/08 (screening) has no checkpoint yet. |

Together the two pairs show whether microstates help a small model, a large one, both or neither. The tests are two-sided: a null or negative result is reported in full.

## Why Study 1 does not answer it

- The only direct comparison (comparison 5, `hybrid` vs `eegnet`, run B, `scratch`) comes from screening: 5 folds, 1 seed. Pooled AUC difference -0.003 [-0.083, +0.079], p = 0.19. There is no sign of a benefit, but the interval is too wide to rule out a small benefit or harm.
- In confirmation, `hybrid` B has T1 AUC 0.565 (`scratch`) and 0.632 (`pre`). With no matching `eegnet`, neither number says anything about microstates.

## What is asked for

**Change Study 2 so that its main question is "with vs without microstates", in both models.** Today it covers LaBraM only. No Study 2 score has been reported, so the team can still amend the plan, with a date and the reason.

1. **Large model:** `labram_ms` vs `labram`, with the jobs, choice rule and test as already preregistered. PC2/08 does not need to stop or change.
2. **Small model (new):** `hybrid` vs `eegnet`. Run the missing `eegnet` confirmation, matched to the existing `hybrid` jobs.
3. **Report both pairs side by side** as the answer to the main idea, each with its correct label (below).

### The new EEGNet jobs

| Item | Proposal |
|---|---|
| Model, run | `eegnet`, run B (the run of `hybrid` in confirmation) |
| Arms | **both**, `scratch` and `pre`, so the arm is not picked by its known score |
| Units | 3 repeats x 5 folds x 5 seeds = 75 units, **150 jobs** |
| Commit, package, recipe | `62a949d`, MANIFEST `b0148b498b50...`, gated attention: the same as the `hybrid` jobs |
| Machines (rule 11) | the PC that ran the `hybrid` unit: **PC1 seeds 0-1 (60 jobs), PC3 seeds 2-4 (90 jobs)** |
| Stage 1 for `pre` | `s1_eegnet_s0` to `s4` are already on Drive; no new pretraining |
| Time (estimate, not measured) | at most about 2 h on PC1 and 2.5 h on PC3, because the larger `hybrid` took 112 and 140 min for the same job counts |
| Code | the job names `conf_eegnet_B_r<r>_f<f>_s<k>_<arm>` are already valid at `62a949d`. The analysis probably needs a small addition by PC4: `final_analysis.py` only puts comparison 5 in confirmation when `eegnet` is a level winner. |

### The analysis, to be fixed before any job runs

- Two comparisons: `hybrid` vs `eegnet`, run B, once per arm.
- T1 AUC, seeds averaged per fold first, 15 fold-repeats; corrected resampled t-test, two-sided; paired patient bootstrap 95% interval; Holm over these two comparisons.
- The side-variable reference row is shown, as in every T1 table.
- No `eegnet` confirmation score is read until all 150 jobs are done (as in rule 14a). The result is reported whatever it shows.

## What must be disclosed

- **The EEGNet pair is proposed after Study 1 was unblinded** (PC4/15, 8 Dec). The `hybrid` confirmation scores, and the screening scores of both models, were known. It was prompted by the `hybrid` `pre` score of 0.632.
  - In screening, the mean per-fold T1 AUC for run B was 0.590 (`hybrid`) vs 0.635 (`eegnet`) for `scratch`, and 0.655 vs 0.635 for `pre`.
  - So it is an **exploratory, post-unblinding analysis**, not a preregistered confirmation, and must carry that label everywhere.
- **Study 2's preregistration says "Study 2 has no other analysis".** Adding the EEGNet pair therefore needs a dated amendment approved by the team. Study 2's own scores are still closed, but that does not make the EEGNet pair blind: its `hybrid` half is already scored on the same T1 patients.
- **Same T1 patients** as Study 1 and Study 2, so the two pairs are not independent evidence.
- **The two pairs add microstates differently:** `hybrid` uses a small CNN on the 4 correlation traces; `labram_ms` uses 24 window features. They test the same idea, not the same module.
- **The models with microstates are also larger** (`hybrid` 8,370 vs `eegnet` 1,922 parameters; `labram_ms` adds 9,168), so a gain could partly come from size.
- **Every EEG model in Study 1 is below the side-variable reference** (0.709-0.756). A gain from microstates would show that they help the model, not that the EEG beats the recording facts.

## What the director and the team need to decide

- [ ] Accept the EEGNet pair, recorded in `shared/DECISIONS.md` with the date, **before any job runs**.
- [ ] Where the EEGNet pair goes:
  - **(a) Study 2 is amended: both pairs are its main question. The PC1 user asks for this.** The LaBraM pair keeps its preregistered status; the EEGNet pair is a main comparison labelled "added after Study 1 was unblinded".
  - **(b)** Study 2 stays as it is, with the EEGNet pair as an exploratory extra in the same paper.
  - **(c)** The EEGNet pair goes into the Study 1 paper, as an exploratory follow-up to comparison 5.
- [ ] For (a): whether the LaBraM test stays the single primary test without correction (as preregistered), or Holm covers both pairs. To be fixed before any Study 2 or `eegnet` confirmation score is read.
- [ ] Job names: keep `conf_eegnet_B_...`, or use a separate prefix so the finished Study 1 analysis can never pick these jobs up.
- [ ] Release the prompts: PC4 (analysis code, tested on fake data first), then PC1 (seeds 0-1) and PC3 (seeds 2-4).

PC1 is free and can start as soon as a prompt is released. The EEGNet jobs are short, so they should not delay PC1's share of Study 2 confirmation.
