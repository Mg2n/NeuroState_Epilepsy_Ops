# STATUS LOG (director)

Newest entry first. The director updates this after reading the checkpoints. PCs read it; they don't edit it.

## Current phase: 0 (before anything)

| PC | Prompts released | Next to run | Waiting for |
|---|---|---|---|
| PC1 | 00, 01, 02, 03, 04 | `00_setup_and_benchmark` | nothing (03 and 04 also wait for team decisions) |
| PC2 | 00, 01, 02 | `00_setup` | PC1 checkpoint 00 |
| PC3 | 00, 01 | `00_setup` | PC1 checkpoint 00 |
| PC4 | 00, 01, 02 | `00_setup` | PC1 checkpoint 00 (02 also waits for PC3 checkpoint 01) |

**Code:** NeuroState_V2, branch `claude/zealous-hawking-8ht0u0` (known: `a52ef21`). The commit for each comparison is fixed here before phase 2.

**Team decisions needed soon** (see `shared/DECISIONS.md`, *Open*): data-use agreement for PC2-PC4; the two label conflicts (after PC1/02); clean minutes per patient and missing electrodes (before PC1/04); training defaults and preregistration (before phase 2); LaBraM or CBraMod (after PC2/02).

## Log

### 28 Nov 2026
- Repo created: shared rules, plan, interfaces, decisions, checkpoint template; CLAUDE.md, STATUS and task folders for PC1-PC4.
- Phase 0 and 1 prompts released:
  - PC1: 00 setup, benchmark, fake data package; 01 data code (labels, splits, preprocessing, seizure cut, package); 02 real label tables and conflicts; 03 lock the split files; 04 preprocessing and the SSD package.
  - PC2: 00 setup; 01 model wrappers, pooling, sampler, training code; 02 foundation-model wrappers and the LaBraM vs CBraMod report.
  - PC3: 00 setup; 01 scoring, statistics, job runner, progress saving.
  - PC4: 00 setup; 01 Level 0 models and shortcut checks; 02 merge, late fusion and report tables.
- Interfaces added beyond the v2 document: the data package stores both bands (`x` 1-40 Hz, `x_ms` 2-20 Hz) so the microstate models and hybrids can run from the same package; every T1 job also predicts T2 and T3 held-out patients; training defaults not in the plan are listed as open decisions.
