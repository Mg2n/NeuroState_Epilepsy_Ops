# Proposal for the director: a faster work split on our four PCs

From PC1, 29 Nov 2026. The science stays exactly as planned: same models, runs A-C, both pretraining arms, folds, seeds, comparisons and tests. Only who runs what, when, and how fast changes. These are estimates; the PC2 and PC3 timing tests in phase 1 should confirm them before anything is fixed.

## The problem

- Current estimate: about 580 GPU-hours (counted on one RTX 5070). The four PCs together are about 2.7 to 2.9 of one 5070, so about 9 days of nonstop computing, and about 2 weeks in practice.
- About 80% of it (about 460 hours) is the foundation model. Only PC1-PC3 can run it.
- Time is lost to waiting between phases: confirmation waits for every level's screening; stage 1 seeds 1-4 wait for the choice; a fast PC sits idle while a slow one finishes its last fold-block; PC4's GPU is mostly idle.

## Proposed changes (no change to the science)

1. **Mixed precision on for the foundation model**, same setting for both arms and on every PC (already allowed by rule 14). It speeds up the 80% part, probably by 1.5-2x on the 5070 and 3070. PC2/02 measures it with and without; if the gain holds and the scores on fake data match, make it the default before phase 2. CNNs stay full 32-bit.
2. **Two or three small-CNN jobs at once on one GPU.** EEGNet uses about 0.2 of 12 GB, so the GPU waits for data most of the time. Running jobs side by side (each its own process, still deterministic) roughly doubles small-model throughput. The timing test checks that it doesn't slow each job down.
3. **Stage 1 seeds 1-4 start during screening, not after it.**
   - The foundation model is the only Level 3 model, so it is in confirmation whatever happens: PC2 trains its stage 1 seeds 1-4 during phases 2-3.
   - Stage 1 seeds 1-4 for all five small models are cheap (a few hours in total): PC4 trains them on its GPU during screening, so whichever model is chosen already has its seeds ready.
4. **Release confirmation level by level.** Small models finish screening days before the foundation model. As soon as a level's setting is chosen and written down, that level's confirmation starts. The assignment of units to PCs is fixed in advance, so every compared version of a unit still runs on the same PC (rule 11).
5. **A smaller unit for moving work: one fold, one seed, all compared versions** (75 units instead of 15 fold-blocks). Arms, runs and levels stay together on one PC, as rule 11 requires; only seeds, which are repeats and are not compared with each other, are split. Assign about 29 / 29 / 17 units to PC1 / PC2 / PC3 by measured speed, longest first, and keep the last 8-10 as a shared pool that any PC takes when it finishes. *This needs rule 11's "whole fold-blocks" wording changed to "whole fold-seed units".*
6. **Data read fast on every PC.** The package sits on an SSD and is loaded into RAM (or memory-mapped) once per job. PC2 and PC3 already use an SSD. On PC1 the package would otherwise sit on the G: hard disk: a workspace folder on the C: NVMe, with the PC1 user's OK (already foreseen in STATUS_LOG, 28 Nov).
7. **Fewer stops for people.**
   - The runner (PC3/01) already resumes after a crash and skips finished jobs: each PC gets its whole unit list in one prompt and runs it overnight.
   - The prompts for the next phase are released together with the current one, with their dependency checks, so no PC waits for a release.
   - Predictions are uploaded once per round, not per unit.
   - Every PC: sleep off while plugged in, Windows Update paused (rule 19).

## Who does what (proposed)

| Phase | PC1 | PC2 | PC3 | PC4 |
|---|---|---|---|---|
| 2 | Stage 1 seed 0 for every model; detector over TUEG Y; seizure cut | Screening folds 0-1, run A; foundation stage 1 seeds 1-4 | Screening fold 2, run A | Level 0; stage 1 seeds 1-4 for the five small models (GPU) |
| 3 | Screening folds 3-4, runs A-C | Folds 0-1, runs B-C | Fold 2, runs B-C | Merge; choose per level as soon as that level is done |
| 4 | About 29 fold-seed units (small levels first, then foundation) + shared pool | About 29 units + pool | About 17 units + pool | Level 0 confirmation, late fusion, rolling merge |
| 5 | 10-channel copies | 10-channel copies | Helps if behind | T2, T3, T4 once; statistics, figures |

If the foundation model does not fit on PC3's 8 GB card, PC3 takes small-model work from PC1 and PC2 instead, and the unit split moves to about 37 / 38 / 0 for the foundation part.

## Expected effect

| | Now | Proposed |
|---|---|---|
| GPU work (5070-hours) | about 580 | about 340 (mixed precision, packed small jobs) |
| Nonstop computing | about 9 days | about 5 days |
| In practice | about 2 weeks | about 1 week |

**Optional, changes the science (team decision):** 3 seeds instead of 5 for the foundation model in confirmation saves about another 90 hours (about 1 day). Not recommended unless the timing test shows the foundation model is much slower than expected.

## Decisions needed

1. Mixed precision for the foundation model as the default (after PC2/02).
2. Rule 11: the unit for moving work becomes one fold, one seed, all compared versions.
3. Stage 1 seeds 1-4 trained during screening (foundation model on PC2, small models on PC4).
4. Confirmation released level by level.
5. Next-phase prompts released together with the current phase.
