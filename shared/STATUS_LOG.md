# STATUS LOG (director)

Newest entry first. The director updates this after reading the checkpoints. PCs read it; they don't edit it.

## Current phase: 3 (confirmation), from 7 Dec 2026

| PC | Member | Prompts released | Next to run | Waiting for |
|---|---|---|---|---|
| PC1 | Mohammed Alqarni | 00-25 (DONE), 26 | `26_paper_drafts`: **run now** | nothing |
| PC2 | Abdulrahman Sunni | 00-11 (DONE) | none | nothing |
| PC3 | Mohammed Alasad | 00-08 (DONE) | none | 10-channel models (later) |
| PC4 | Nawaf Alghamdi | 00-26 (DONE) | none | nothing: every preregistered analysis is reported |
| PC5 | Maan Alghamdi | 00-03 (DONE) | none: "no prompts for PC5 now, contact Nawaf" | team decision |

## 11 Dec 2026, 18:20: missing secondaries scored

- PC4/26 DONE (`dc699a1`, one scored run, earlier files 48 / 48 unchanged). T1 AUC A / B / C: `labram` `rand` 0.552 / 0.581 / 0.554 (below `scratch` 0.607 / 0.626 / 0.566 and `pre` 0.629 / 0.643 / 0.577 every run; descriptive). Koenig 2002 features 0.563 / 0.590 / 0.497 vs study-template features 0.537 / 0.581 / 0.482. Screening jobs only. Files: `PC4/units/study1_secondaries_2026-12-11/`. Every preregistered analysis of both studies is now reported.

## 11 Dec 2026, 15:20: two missing Study 1 secondaries

- From PC1's request: `labram` `rand` and Koenig 2002 features were preregistered secondaries but never scored on T1. Released PC4/26 (no training, descriptive, new folder; disclosed as scored after T1-T4 were opened). The side-variable model and dataset detector were already reported (`PC4/shortcut_checks/RESULTS.md`).

## 10 Dec 2026, 15:45: T4 opened, all preregistered tests done

- PC4/25 DONE (one run, T1-T3 files unchanged 42 / 42). T4 = 316 (Nigeria 219, Guinea-Bissau 97), 10-channel copies, AUC both sites [95% CI]: spectral_gbm 0.627 [0.567, 0.688]; shallow 0.624 [0.563, 0.684]; hybrid 0.646 [0.585, 0.706]; labram 0.582 [0.513, 0.643]; labram_ms 0.547 [0.477, 0.611]. Balanced accuracy 0.50-0.58 (validation thresholds don't transfer). Study 2 pair on T4 (descriptive): labram_ms - labram -0.034 [-0.059, -0.011] both sites (Nigeria -0.051, Guinea-Bissau +0.003). Every model better on Nigeria than Guinea-Bissau. Files: `PC4/units/t4_final_2026-12-10/`.
- PC1 posted `PC1/proposals/hackathon_claims.md` (director comments in chat, 10 Dec).

## 10 Dec 2026, 15:25: team go for T4 (before the drafts)

- Team go recorded; T4 opened before the T1-T3 write-up = recorded deviation, disclosed (DECISIONS 10 Dec). T1-T3 results were committed with SHA-256s before. PC4/25 may run now; PC1/26 runs in parallel and fills T4 cells if the results exist.

## 10 Dec 2026, 15:15: PC1 writes the paper drafts

- Team decision: PC1 drafts both papers (T1-T3) with read access to every opened result (DECISIONS 10 Dec). Released PC1/26. T4 stays sealed until the drafts exist and the team's go is recorded.

## 10 Dec 2026, 15:10: all T4 jobs ready

- PC4/24 DONE: 25 / 25 Level 0 `t4` jobs; gather of all 125 `t4` jobs without scores: 0 refusals, one commit `ff792f4`, 100 units each on one machine. **Every experiment is trained.** T4 (PC4/25) waits for the T1-T3 paper drafts and the team's go.

## 10 Dec 2026, 15:00: T4 copies trained

- PC1/25 DONE (50 / 50 `labram` + `labram_ms`, 77 min, 0 problems, `d736709c510e`). PC2/11 DONE (50 / 50 `shallow` + `hybrid`, 17 min, 0 problems). All at `ff792f4`, no score read. PC4/24 (Level 0 + gather) may run.

## 10 Dec 2026, 01:15: PC4/23 done; T4 copies may run

- PC4/23 DONE (`ff792f4`, 640 tests passed, older tools byte-identical, no T4 number): `t4` jobs for all five models, 10-channel template, `t4_analysis.py`. Real package check: 10-channel fit / validation patients equal the `conf_` jobs'. T4 = 316 / 317 (one Nigeria patient has no clean minute; left out, DECISIONS 10 Dec). PC1/25 and PC2/11 may run.

## 10 Dec 2026, 00:40: 10-channel copies and T4 released

- Design fixed in DECISIONS 10 Dec before any T4 number. Released PC4/23 (code), PC1/25 (`labram`, `labram_ms`), PC2/11 (`shallow`, `hybrid`), PC4/24 (Level 0 + gather), PC4/25 (open T4 once, after the T1-T3 drafts and a recorded team go). PC3 runs nothing.

## 10 Dec 2026, 00:30: follow-ups opened (exploratory)

- PC4/22 DONE. **Hybrid vs LaBraM (Holm over 4, none survives):** hybrid B pre vs labram A pre -0.012 [-0.067, +0.046], p 0.48; side + hybrid vs side +0.010 [-0.015, +0.036], p 0.51; side + labram vs side +0.018 [-0.009, +0.047], p 0.18; hybrid microstate input zero vs as trained: fold t-test -0.014, p 0.39, but pooled bootstrap -0.057 [-0.112, -0.004] (disagree; Holm p decides). Cost: hybrid 83k parameters (with pool), 0.09 s CPU per recording; LaBraM 5.9M, 1.3 s.
- **Seizure detection (TUSZ eval, 5 seeds, Holm over 2):** hybrid vs eegnet 0.915 vs 0.913, +0.002 [-0.005, +0.012], p 0.64; labram_ms vs labram 0.930 vs 0.933, -0.003 [-0.010, +0.004], p 0.51. Equal at matched operating points. `s1_labram_ms_s0` 0.931 (vs `s1_labram_s0` 0.936). Files: `PC4/units/followups_2026-12-10/`.
- Left: 10-channel models and T4 (Study 1 + Study 2, once); paper drafting.

## 10 Dec 2026, 00:05: PC1/24 done; follow-ups ready to open

- PC1/24 DONE: `s1_labram_ms_s0`-`s4` trained (no eval score inside the jobs; about 80-90 min each), 20 TUSZ eval prediction folders (predictions only), 30 `_msoff` folders (28 GPU, 2 CPU after a GPU self-check refusal), all sent. Director answers in DECISIONS 9 Dec. PC4/22 may run now.

## 9 Dec 2026, 18:25: PC3/08 done

- PC3/08 DONE: 45 / 45 `_msoff` folders, self-check difference exactly 0, originals byte-identical, sent. First run refused 38 / 45 (GPU differences 1e-4 to 8e-4); rerun with the project's `train.set_determinism(0)` first: accepted (the zero self-check proves the reloaded model is the trained one). PC1/24 step 4 now says to do the same, in one command line (PC1 writes no code). PC1/24 not started yet.

## 9 Dec 2026, 15:55: Study 2 result opened

- PC4/19 DONE (`01781ba`), PC4/20 DONE (one scored run): **primary, `labram_ms` minus `labram`, T1 AUC, run A `pre`: -0.003, bootstrap -0.007 [-0.033, +0.019], t -0.11, p 0.915; 6 / 8 folds better / worse.** LaBraM-MS is not better than LaBraM; a gain above about 0.02 is excluded. T1: 0.641 vs 0.648; side variables 0.756. T2 0.171 vs 0.164; T3 combined 0.292 vs 0.310. Files: `PC4/units/study2_final_2026-12-09/`. T4 closed.
- PC4/21 DONE (`c5a4fbb`): trained weights are kept, so comparison 4 (ablation) is possible; Holm over 4. PC1/24 and PC3/08 may run.

## 9 Dec 2026, 12:50: team go for Study 2; PC1's two proposals approved

- Team go (12:33): PC4/20 opens Study 2 T1-T3 after PC4/19. Both PC1 proposals approved as exploratory, with the analysis fixed in DECISIONS 9 Dec. Released PC4/21 (code), PC1/24 (LaBraM-MS stage 1 seeds 0-4, eval predictions, ablation seeds 0-1), PC3/08 (ablation seeds 2-4), PC4/22 (open both once, after Study 2).

## 9 Dec 2026, 12:40: Study 2 confirmation complete

- PC1/23 (90 jobs, seeds 0-2, 236 min) and PC2/10 (60 jobs, seeds 3-4, 109 min) DONE: 150 / 150, 0 problems, sent. Released PC4/19 (Study 2 analysis code + gather, no scores) and PC4/20 (scores once, T1-T3, after a recorded **team go**). T4 stays closed until the 10-channel models exist.
- PC1 posted two proposals (9 Dec): `hybrid_vs_labram_followup.md` and `seizure_detection_microstates_followup.md`. Waiting for the team.

## 9 Dec 2026, 02:05: EEGNet pair opened (exploratory)

- PC4/17 DONE (`2aec105`, one `--scores` run; Study 1 outputs unchanged). **Exploratory, added after unblinding:** `hybrid` vs `eegnet`, run B, T1 AUC: scratch 0.569 vs 0.569, difference -0.001 [-0.054, +0.053], p 0.77; pre 0.626 vs 0.637, difference -0.011 [-0.044, +0.022], p 0.43; Holm p 0.86 both. **No benefit from microstates in EEGNet**; for `pre` a gain above about 0.02 is ruled out. Both below the side-variable reference (0.725). Files: `PC4/units/explore_eegnet_2026-12-09/`.
- **Machine check:** the same `hybrid` jobs on PC2 vs PC3 (same commit, data, seeds) are never identical: median r 0.91, 21 of 90 jobs r < 0.8. GPU training is not reproducible across machines; this supports rule 11 and goes into the Study 1 paper's methods / limitations.

## 9 Dec 2026, 00:35: PC2/09 done; EEGNet pair ready to open

- PC2/09 DONE: 180 / 180 (90 `eegnet`, 90 `hybrid`), 0 problems, sent (`f61ef872a3c8...`). All exploratory jobs are in: PC4/17 may open the EEGNet pair now. PC2/10 (Study 2 confirmation, seeds 3-4) may start.

## 8 Dec 2026, 23:50: Study 2 choice recorded

- PC4/18 DONE (`4963f98`, 493 tests passed, Study 1 tools byte-identical): Study 2 merge mode and choice. **Chosen: run A, `pre`** (validation only). Recorded in DECISIONS. PC1/23 can start now; PC2/10 after PC2/09.
- PC4's D: drive has 2.3 GB free: free space before PC4/17 and the Study 2 analysis.

## 8 Dec 2026, 22:55: PC1/22, PC4/16, PC2/08 done; Study 2 choice released

- PC1/22: 60 / 60 `eegnet` jobs, 68 min, 0 problems, sent to `predictions/explore_eegnet/`. PC4/16: `explore_eegnet.py` and the Study 1 guard at `2aec105`, 473 tests passed (4 known cbramod), Study 1 outputs byte-identical. PC2/08: Study 2 screening 60 / 60, sent (`1628c1f0bb09...`); PC2/09 started.
- Released: PC4/18 (Study 2 merge mode + choice, validation only; answers PC2/08's question), PC1/23 (Study 2 confirmation seeds 0-2, 45 units) and PC2/10 (seeds 3-4, 30 units, after PC2/09). Confirmation waits for the director's DECISIONS entry "Study 2 screening choice" from PC4/18.

## 8 Dec 2026, 20:45: exploratory EEGNet pair approved (Study 1 paper)

- PC1's proposal accepted as **option (c)**: `hybrid` vs `eegnet`, run B, both arms, 75 units, exploratory follow-up to comparison 5, labelled "added after unblinding". Study 2 unchanged. Details: `shared/DECISIONS.md` 8 Dec.
- Machines PC1 (seeds 0-1, 60 jobs) and PC2 (seeds 2-4, 180 jobs: `eegnet` plus a `hybrid` rerun so each pair is on one machine, rule 11). Commit `62a949d`, separate folder `results_explore_eegnet`, Drive `predictions/explore_eegnet/`.
- Released: PC1/22, PC2/09 (after 08), PC4/16 (code, fake data), PC4/17 (scores once, after all three).

**Code:** NeuroState_V2, branch `claude/zealous-hawking-8ht0u0`. Setup and benchmark commit: `8c6824e`. The commit for each comparison is fixed here before phase 2.

**Team decisions still open** (see `shared/DECISIONS.md`, *Open*): data-use agreement and Drive sharing for PC2-PC4 (before PC1 uploads); training defaults and preregistration (before phase 2).

**PC1/04 released 28 Nov and DONE.** Splits locked: `LOCK.sha256` `576f9795...`.

## Log

### 8 Dec 2026, 18:12
- Team go for Study 1 unblinding recorded. PC4/15 can run.

### 8 Dec 2026, 18:10
- PC4 14 DONE: `final_analysis.py` tested (443 passed), 780 / 780 jobs gathered, 0 problems. Its three questions answered before any score. PC4/15 (unblinding) released, gated on the team's go.

### 8 Dec 2026, 17:40
- PC4 13 DONE: equivalent Level 0 commits in the merge (`27c9e5f`, 20 new tests, suite 426 passed / 4 known cbramod failures). PC2/08 still has no checkpoint.

### 8 Dec 2026, 14:50, Study 1 confirmation complete
- PC3 07 DONE (45 units, 270 jobs, 6.8 h). With PC1/21 and PC4/12, all 75 units are done; no score read.
- PC4/14 released: the preregistered analysis as tested code, plus gathering all results. Unblinding waits for the team's go.
- PC2/08 (Study 2 screening, released 7 Dec 15:50) has no checkpoint yet.

### 7 Dec 2026, 23:55
- PC1 20 DONE (hybrid stage 1 seeds 1-4) and 21 DONE (30 confirmation units, 180 jobs, 3.8 h). PC3 07 running. PC4 12 DONE (Level 0, 75 jobs); its commit question answered (a); PC4/13 released.

### 7 Dec 2026, 16:10, screening choice; confirmation released
- PC4 11 DONE (validation only): Level 0 spectral_gbm A; Level 1 shallow A; Level 2 hybrid B; Level 3 labram A. Recorded in DECISIONS.
- Confirmation released: PC1/20 (hybrid stage 1 seeds 1-4) then PC1/21 (seeds 0-1, 30 units); PC3/07 (seeds 2-4, 45 units); PC4/12 (Level 0, 75 jobs). PC2 on Study 2.

### 7 Dec 2026, 15:50, Study 2 dated
- Study 2 approved and dated 7 Dec (LaBraM vs LaBraM-MS only; PC1 / PC2 only). Released PC4/11 (Study 1 choice, validation only) and PC2/08 (Study 2 screening).

### 7 Dec 2026, 15:40
- PC4 10 DONE: 60 / 60 Level 0 reruns at `62a949d` (49 min). Screening merge 255 / 255, **0 problems**, late fusion 30 / 30: all of screening at one commit, ready for the validation-only choice once Study 2 is dated.

### 7 Dec 2026, 14:30
- PC4 09 DONE: `choice.py` (validation only), 255 / 255 screening jobs on PC4, 0 pool problems; late fusion mixed commits. PC4/10 reruns Level 0 at `62a949d`.

### 7 Dec 2026, 14:21
- PC2's screening archive opened on PC4 after all: PC2/08 withdrawn, PC4/09 back to the original archive.

### 7 Dec 2026, 14:20
- PC4 cannot open PC2's screening archive with the team password. PC2/08: test it with the team password; if it fails, repack as `_v2` with the team password. PC4/09 uses the v2 if present.

### 7 Dec 2026, 09:45, screening complete
- Attention rerun done at `62a949d`: PC2 folds 0-1 (78 / 78), PC1 folds 2-3 (78 / 78, about 5 h), PC3 fold 4 (39 / 39); every job `cfg.pool` = attention, 0 problems, archives on Drive. With Level 0 (60 / 60), **Study 1 screening is complete.**
- PC3's per-run claim names (`scr_att_<R>_r0_f4`) are fine for the record.
- The screening choice (validation only) waits until the Study 2 preregistration is approved and dated.

### 6 Dec 2026, 20:20
- PC4 08 DONE: attention default at `62a949d` (job commit of the rerun). Amendment 3 recorded. Attention rerun released: PC1 folds 2-3, PC2 folds 0-1, PC3 fold 4.

### 6 Dec 2026, 19:50, pooling deviation
- PC4 07 DONE: `labram_ms` built (+9,168 parameters), 23 tests. PC4 found that Study 1 screening trained with mean pooling (`train.DEFAULTS`), not the preregistered gated attention.
- Decision: rerun all deep screening units with attention (PC4/08 fixes the default and adds a merge guard; PC2 folds 0-1, PC1 folds 2-3, PC3 fold 4). Mean-pool jobs kept, never analysed, disclosed. PC1 stops its running prompt 19.

### 6 Dec 2026, 18:35
- Standing rule: PC1 writes no code; all new code tasks go to PC4 (PC1 and PC4 `CLAUDE.md` updated).

### 6 Dec 2026, 18:30
- PC1 18 DONE (screening run A folds 2-3). Study 2 code moved from PC1 to PC4 (`07_labram_ms_code`).

### 6 Dec 2026, 17:00, PC5's work to PC1
- PC5's screening folds 2-3 (runs A-C, not started) moved to PC1: PC1/18 (A), PC1/19 (B, C); Study 2 code renumbered to PC1/20. PC5 has no prompts.
- PC3 04 (stage 1 seeds 1-4 of eegnet, deep4, shallow: dev AUC 0.902-0.922) counts as DONE; no archive remade (rule 5a). PC3 05 DONE.

### 6 Dec 2026, Study 2 and a validation look
- Screening: PC1 fold 4 runs A-C done (16, 17); PC2 folds 0-1 runs A-C done (05, 06); PC5 folds 2-3 still running. Level 0 A-C done (PC4). LaBraM stage 1 seeds 0-4 all done.
- PC1 viewed fold 4 validation AUCs (no test numbers): recorded as a Study 1 deviation; the director had not given an OK.
- Study 2 (LaBraM + microstates) agreed by the team; draft preregistration written; code prompt PC1/18. The Study 1 score merge waits until Study 2 is dated.

### 5 Dec 2026, 23:00, seizure cut done; screening B and C released
- PC1 14 DONE: stage 1 hybrid dev 0.920, seqcnn 0.548 (weak but no fault; kept as preregistered). PC1 15 DONE: TUEG Y cut at threshold 0.95, 1.1% removed; patch uploaded. PC4 05 DONE: Level 0 run A 20 / 20 at one commit.
- Released screening runs B and C (PC2/06 folds 0-1, PC5/05 folds 2-3, PC1/17 fold 4) and Level 0 runs B and C (PC4/06).

### 5 Dec 2026 evening, stage 1 seed 0 done; screening run A released
- PC1 13 DONE: stage 1 seed 0 dev window AUC eegnet 0.913, shallow 0.914, deep4 0.914, labram 0.936 (eval once: 0.907 / 0.923 / 0.901 / 0.936). Detector = LaBraM.
- PC5 03 DONE: LaBraM s1 seeds 3-4, dev 0.937 / 0.934. PC4 04 DONE: template switch in jobs.py and Level 0; Level 0 microstates run A 10 / 10.
- Amendment 2 (TUEG Y seizure cut threshold set on TUSZ dev, FA <= 24 / 24 h). Released PC1/15 (cut + patch), PC4/05 (spectral rerun at one commit), screening run A: PC2/05 folds 0-1, PC5/04 folds 2-3, PC1/16 fold 4.

### 5 Dec 2026, passwords
- Team decision: users may give passwords and keys to their Claude Code session in the chat; never written into any file or message (rule 5a rewritten; `TRANSFER.md`, root `CLAUDE.md`, open prompts updated). All changed at project end.

### 5 Dec 2026, study template final
- PC1 12a DONE: the amended template passes both preregistered rules (stability min 0.975; fold gap max 0.0083); SHA-256 `7c321de2...ffbae5b`, uploaded to `templates/`. Recorded in the preregistration.
- Released PC4/04 (template switch in Level 0 and the job map step, then Level 0 microstates run A) and PC1/14 (stage 1 with the template, hybrid / seqcnn seed 0).

### 5 Dec 2026, preregistration amendment 1
- PC1 12: the template as specified failed both rules (stability min 0.013; fold gap 0.21-0.46); loud artifact peaks were the cause. Cleaned peaks + two-step fit passes both in a trial (0.968; 0.008).
- PC4 03 DONE: fingerprints equal; side-variable model AUC 0.756 / 0.725 / 0.709 (A / B / C); dataset detector TUEG Y 0.56, TUSZ Y 0.60, **TUAB vs TUEP controls 0.83**; Level 0 spectral run A 10 / 10 jobs, no scores read.
- PC5 02 DONE: package verified (MANIFEST equal PC1/06); LaBraM through the runner, all arms and pools; 4.3-8.8 h per unit one at a time, 3.4-6.9 h with 3 side by side.
- **Amendment 1** (`shared/PREREGISTRATION.md`): template = cleaned peaks + two-step, 300 patients, rules unchanged; backfitting labels every sample; side-variable baseline row; TUAB caveat on run C / T2. Released PC1/12a, PC3/05.

### 4 Dec 2026, preregistration dated, phase 2 opens
- **Preregistration approved by all five members and dated 4 Dec 2026** (`shared/PREREGISTRATION.md`). Members per PC recorded.
- Phase 2 starts with stage 1 for eegnet, deep4, shallow, labram (code `ffc58da`): PC1 seed 0 (+ TUSZ eval once, detector choice on dev), PC3 CNN seeds 1-4, PC2 LaBraM seeds 1-2, PC5 LaBraM seeds 3-4. Hybrid / seqcnn stage 1 waits for the study template switch.
- Released PC1/13, PC2/04, PC3/04, PC5/03.

### 4 Dec 2026, 23:50, microstate maps
- PC1's follow-up (`a67d012`): fitted maps are unstable (2 of 4 match Koenig, which two changes per draw); T1 fold 0 "A" vs Koenig A = 0.20.
- Decided (`shared/DECISIONS.md`): one fixed **study template** from TUSZ train background windows of patients outside T1-T4, used everywhere; stability (half-splits, |r| >= 0.90) and GEV (within 0.05 of fold maps) checks; Koenig backfitting secondary. PC1/12 rewritten as `12_study_template`; PC4/03 runs spectral Level 0 only until the switch.

### 4 Dec 2026, 22:40
- Team decision: the password written in PC2's Claude Code chat is accepted; no new password, no new archives. PC5/02 can run.

### 4 Dec 2026 evening, after PC1/11, PC2/03, PC3/03
- Koenig template fetched on PC1, PC2, PC3 (same SHA-256). All PCs build the same networks (parameter counts equal; PC1 = PC2 hashes). Deep4 gap explained: deterministic cuDNN is slow on PC3's card, not a different network.
- PC3 03 DONE: `s1_` jobs through the runner, commit read from `.git` without git (`ffc58da`); suite 308 passed, 0 failed.
- Stage 1 maps (all windows): GEV 0.49, Koenig |r| 0.47-0.71; decided: refit on background windows only (PC1/12), and compare stage 1 vs fold maps before any hybrid / seqcnn stage 1 run (PC4/03).
- Fingerprint format fixed (PC1/11 recipe). Tests must not write to the real `NS_CKPT`.

### 4 Dec 2026, after PC2/02 and PC4/02
- PC2 02 DONE: package verified, LaBraM wired through `build_model` / `train.fit` (`9861ca5`). Hours per confirmation unit on PC2: 4.0 / 5.6 / 7.9 at 15 / 25 / 40 epochs (3.1 / 4.3 / 6.2 with 3 small jobs side by side). LaBraM 1,267 w/s at batch 64.
- PC4 02 DONE: map function with the 200,000-peak total cap and Koenig A-D order; merge.py, report.py, 15 merge tests (`1f44b4a`). Suite 295 passed, 5 failed (4 cbramod on Turing, not run; 1 git on PATH).
- Answers (`shared/DECISIONS.md`, 4 Dec): `in_uv = 1`; LaBraM batch 64; 3 side by side on PC2; model fingerprints on every PC; Koenig template fetched locally (no licence); commit fallback without git; archive parts may be deleted.
- **Password, rule 5a:** the PC2 user wrote password attempts in Claude Code's chat while unpacking. If the current team password was among them, it counts as exposed: PC1's user changes it and remakes the archives before PC4 and PC5 download. Waiting for the PC2 user's answer.
- Released PC1/11, PC2/03; steps added to PC3/03, PC4/03, PC5/02.

### 3 Dec 2026, after PC1/10
- PC1 10 DONE: derived stage 1 `x_ms` vs stored on 159 T1 patients (33,187 windows): median correlation **0.9991** (p5 0.9905), RMS ratio 0.995, so the derived band is used (rule of 3 Dec met). Weak only at run edges (1.5% of windows) and clipped windows (0.6%). braindecode 2.1.0 and lightgbm 4.7.0 installed, torch / numpy unchanged; Git on the PATH. Suite: 264 passed, 5 failed (all PC4, fixed in PC4/02 step 1b), 3 skipped.
- Accepted: PC1's `NS_S1_MS_CACHE` on its fast SSD (`C:\NeuroState_Fast\epilepsy\seizure_ms_cache`), next to the package, not inside it.
- No checkpoints yet from PC2/02, PC3/03, PC4/02 (released 3 Dec morning).

### 3 Dec 2026, after PC1/09 and PC3/02
- PC3 02 DONE: code pushed (`92e2d5e`), package verified, timing on real data (`PC3/units/timing.md`): reading-limited on its hard disk (7-44% of GPU speed); LaBraM fits in 8 GB. PC1 09 DONE: `stage1.py` pushed (`9336384`), EEGNet stage 1 at 3,100-4,200 windows/s.
- PC2's code is on the branch (`qqbq`, 3 commits). All PCs' code is now on GitHub.
- Answers (`shared/DECISIONS.md`, 3 Dec): s1 routing in PC3's runner; Koenig A-D order and a 200,000-peak total cap in PC4's map function before any hybrid / seqcnn job; derived `x_ms` for stage 1 (checked by PC1/10); stage 1 early stopping on TUSZ dev window AUC; patients without windows; `label` 0 / 1 in predictions; PC3's units after an SSD.
- Released PC1/10, PC3/03; PC4/02 gets step 1b; PC5/02 now also waits for PC2/02.

### 3 Dec 2026, foundation model chosen
- **The team chose LaBraM** (`shared/DECISIONS.md`, 3 Dec): T2 stays free of pretraining overlap and it is slightly faster. PC5/02's choice condition is met; PC5/02 still waits for PC2's and PC3's code on GitHub.

### 3 Dec 2026, after PC1/08, PC4/01 (pushed) and PC5/00-01
- PC1 08 DONE: all four raw sets uploaded (172.9 GB, 88 parts). PC4 01 DONE: Level 0 and checks pushed (`a14d6ab`). PC5 00 DONE (RTX 4070 SUPER, 1.11 of PC1, 95 GB RAM, NVMe) and 01 DONE: LaBraM and CBraMod wrappers pushed (`ce124ad`), report complete; bf16 check failed for both.
- Answers (`shared/DECISIONS.md`): foundation model 32-bit, batch 64, same recipe as the other deep models, `in_uv=50`; arms `scratch` (published weights, fine-tuned) and `pre` (stage 1 first), plus a `rand` control in screening only; NVIDIA sysmem fallback off on every PC; `requirements_level0.txt` (PC4).
- Released PC5/02; PC2/02, PC3/02 and PC4/02 got small wiring steps.
- **Still blocking:** PC2 (`qqbq`) and PC3 (`MohammedAAlasad`) code not on GitHub. Everything in phase 1 except downloads waits for it. **The team must choose LaBraM or CBraMod.**

### 2 Dec 2026, after PC1 checkpoints 07-08 and PC3 checkpoint 01
- PC1 07 DONE: package uploaded (core 22.68 GB, stage 1 17.12 GB, 19 parts), Drive folder shared with the five members, password changed after exposure in a chat. G: backup incident found and cleaned (see `shared/DECISIONS.md`). PC1 08 PARTIAL: raw TUEP (20.78 GB) and TUAB (14.98 GB) uploaded; TUSZ and TUEG Y in progress.
- PC3 01 PARTIAL (push only): runner, scoring, statistics, `PatientSet` with memory map / file / preload modes, progress and resume; 135 tests. Hard disk too slow for run C. Its 7 questions answered.
- Released: PC1/09 (stage 1 code), PC2/02 and PC3/02 (push, download, real-data timing), PC4/03 (core download, shortcut checks, Level 0 run A). PC4/02 now accepts PC3/01 PARTIAL-for-push.
- **The single biggest blocker: write access to NeuroState_V2** for `qqbq` (PC2), `MohammedAAlasad` (PC3) and `Mg2n` (PC4). Their code (models, runner, Level 0) exists but only on their PCs, and every phase 1-2 prompt needs all three on GitHub.

### 1 Dec 2026, after PC1 checkpoint 07 and PC3 checkpoint 00
- PC1 07 PARTIAL: `package.py --verify --core` added (NeuroState_V2 `15e4510`, 70 tests); core verify (4,535 files, 631 `seizure/` skipped) and full verify (5,166) pass. Upload waits for the sharing confirmation; then the user asks PC1 to **run PC1 prompt 07** again (a PARTIAL is not picked automatically).
- PC3 00 DONE: RTX 3060 Ti 8 GB (not 3070), speed 0.65, all 51 packages identical, Python 3.14.0, workspace on a hard disk. Package stays on the hard disk until the timing test (option b). Names updated.

### 30 Nov 2026, after PC2 checkpoint 01 and PC1 checkpoint 06
- PC2 01 PARTIAL only for the push (403): all level 1-2 models train and predict through `fit` / `predict_patients`; deterministic; side-by-side EEGNet jobs give 1.37x (2) and 1.77x (3) total throughput with identical results. Its 6 questions answered (`shared/DECISIONS.md`).
- PC1 06 PARTIAL: **package built**, 43.42 GB, 5,166 files, verify OK, locked tables unchanged; 2,094 of 2,097 patients have windows (64 under 14 min, 3 none); stage 1 1,045,396 windows (36,094 seizure), 541 / 47 / 43 patients. Built with NeuroState_V2 `e0e68f8`. Upload waits for the Drive sharing. Its 6 questions answered.
- New PC1 prompt **07_core_verify_and_upload** (`--verify --core`, then the upload); raw upload renumbered **08**. INTERFACES: four window keys, window count, `windows_at`, stage 1 checkpoint format, one Koenig-matched map function. PC3/01 updated.
- **Blocking:** write access to NeuroState_V2 for `qqbq` (PC2) and `Mg2n` (PC4); Drive folder shared with the five members; PC3 and PC5 not started.

### 30 Nov 2026, PC2 checkpoint 00 on GitHub
- PC2 00 pushed after `qqbq` got write access to the ops repo. PARTIAL only for Python 3.14.3: accepted (decision of 30 Nov). RTX 5070, speed 1.04 of PC1, workspace `C:\NeuroState_Workspace` (NVMe SSD, 236 GB free). **PC2 may run `01_model_code` now.**

### 30 Nov 2026, after PC1 checkpoint 05, PC4 checkpoint 01 and PC2's setup (seen as a screenshot)
- PC1 05 DONE (64 tests): cleaning changes pushed; clean minutes measured for all 2,097 patients. **M = 14** set by the rule (15 fails in three groups). Package at M = 14 about 48 GB, build about 1.3 h plus stage 1. Answers: skip also on the external sets; clip after the filter; add `clip_frac` and `side_variables.csv`; stage 1 sampling defined; `NS_TRANSFER` is `H:\My Drive\NeuroState_Transfer`. PC1/06 updated.
- PC4 01 PARTIAL: Level 0 and both checks work on fake data, but the push to NeuroState_V2 was refused (403, no write access). Answers: maps on at most 200,000 peaks drawn equally per patient; detector choices accepted; Level 0 choices accepted; duration and recording count come in `side_variables.csv`; PC3 aligns its interface with PC4's stand-in (PC3/01 updated).
- PC2 00 ran (screenshot): same versions and 51 packages as PC1 except Python 3.14.3; speed 1.04 of PC1; workspace on a C: SSD with 236 GB free. Its checkpoint is not on GitHub yet. Python 3.14.x accepted; PC2/01 updated to accept that PARTIAL.
- **Blocking now:** GitHub write access for every PC user on both repos.

### 29 Nov 2026, TUH authorization
- NEDC email "NEDC TUH EEG: authorized users" (Joseph Picone) recorded in `shared/DECISIONS.md`: authorized members Mohammed Alqarni, Nawaf Alghamdi, Abdulrahman Sunni, Maan Alghamdi, Mohammed Alasad; sharing among them and restricted secure cloud storage allowed; deletion of all copies at project end. Rule 6 updated (6a citation, 6b deletion). PC1/06 upload and PC1/07 raw upload no longer wait for an agreement decision, only for the Drive folder being shared with exactly these five accounts.

### 29 Nov 2026, after PC4 checkpoint 00
- PC4 00 DONE: RTX 2060 6 GB, i7-10700, 15.8 GB RAM, same Python / PyTorch / driver as PC1, all 51 packages identical, 10 tests pass. Speed 0.53 of PC1 (training), not 0.3. Workspace on a hard disk with 21.6 GB free.
- Answers: the package goes up as two archive sets (`package_core`, `package_stage1`); PC4 takes only the core and frees space to at least 60 GB on D:; small-model stage 1 seeds 1-4 move to PC3; PC4 gets no fixed confirmation units, only pool units at the end if free. PC1/06, PLAN, TRANSFER, PC3 and PC4 CLAUDE.md updated.
- PC2, PC3 and PC5 have not started yet.

### 29 Nov 2026, PC5 joins
- PC5 (RTX 4070 SUPER, 12 GB; corrected from "Ti SUPER" the same day) added: folder, `CLAUDE.md`, prompts 00 (setup) and 01 (foundation-model wrappers, bf16 check, LaBraM vs CBraMod report, moved from PC2/02).
- New split (`shared/PLAN.md`): screening folds 0-1 PC2, 2-3 PC5, 4 PC3, PC1 free for stage 1 and the TUEG seizure cut; stage 1 FM seeds 1-2 PC2, 3-4 PC5, small-model seeds 1-4 PC4; confirmation about 17 / 22 / 12 / 24 units for PC1 / PC2 / PC3 / PC5 plus the pool. Together about 3.5-3.8 RTX 5070s.

### 29 Nov 2026, PC1's faster-split proposal
- Points 1-7 accepted with conditions (`shared/DECISIONS.md`); rule 11 reworded (unit = fold, repeat, seed, all compared versions; a claimed unit belongs to one PC for all levels); new rule 14a (no confirmation scores until every level is done); bf16 for the foundation model after PC2/02's check; memory-mapped loading; shared pool with claims. 3 seeds for the foundation model: not now.
- Prompts updated: PC2/01 (side-by-side timing, memory-mapped data), PC2/02 (bf16 check), PC3/01 (memory-mapped `PatientSet`, `--parallel`, units and pool), PC1/06 (fast folder on C:).
- **PC2, PC3 and PC4 have not started yet** (no checkpoints). Their setup and code prompts are the main thing holding up phase 1 timing tests now.

### 29 Nov 2026, after PC1 checkpoint 04 and PC1's questions on raw upload and minutes
- PC1 04 DONE: labels rebuilt (2,414 patients; the normal-EEG patient with a TUSZ seizure annotation moved to stage 1 only), `--expect` 0 mismatches, every leak check 0, splits locked (`576f9795...`).
- Reviewed the 28 Nov cleaning choices against the literature. **Changed:** skip the first 60 s and clip at +/- 800 µV (standard TUH preprocessing) instead of no skip and a 300 µV rejection; minutes per patient no longer 5 but an equal cap M (5-20) set from the data by a fixed rule (most interictal activity appears only within the first 20 minutes). **Kept:** conflict exclusion, interpolation of 1-2 electrodes, photic removal. Training draws the same number of windows per patient per epoch. Secondary analysis: scores from the first 1 / 2 / 5 / 10 / M minutes.
- Raw upload allowed as an extra (one archive set per dataset, after the package), once TUH's OK is recorded with its date and form. PC1 Drive is 2 TB.
- PC1 prompts: new **05_cleaning_and_minutes** (code changes + measures clean minutes and proposes M); old 05 is now **06_preprocess_and_package** (waits for M); new **07_raw_upload**. PC2/01 (sampler) and PC3/01 (`prob_1m` ... `prob_10m`) updated.

### 28 Nov 2026, after PC1 checkpoints 02 and 03
- PC1 02 DONE (NeuroState_V2 `3a9ec23`, 53 tests): cleaning decisions implemented; both known conflicts found and excluded (TUEP control; TUAB-train normal with epilepsy in TUEG v19 free text); photic rule checked on 90 recordings.
- PC1 03 DONE: real `labels.csv` (2,415 patients) and `meta.csv` in `NS_DATA`. tuep_ctrl 99, tuab_train 1,150, stage 1 541 / 47 / 43, everything else as planned; 0 patients in two groups; leak check passed.
- Answers: reuse the tables in the package (prompt 05 gets a `--reuse-tables` mode); exclude the normal-EEG patient with a TUSZ seizure annotation; update `EXPECT` in `splits.py`. Prompts 04 and 05 updated. **PC1/04 released.**

### 28 Nov 2026, after PC1 checkpoint 01
- PC1 01 DONE: labels, splits, preprocess, seizure cut, package + 50 tests (NeuroState_V2 `de7fd2c`). Dry run on the real drive matches the plan: 100 / 100 / 306 / 295 / 1,151 / 148 patients, T1 20 + 20 per fold, T2 148, T3 23 + 29, run B 578, run C 1,729. Package estimate 20-40 min, about 35 GB.
- Its 8 questions decided (see `shared/DECISIONS.md`): stage 1 lists 542 / 47 / 43; Nigeria 220 (T4 317); conflicts excluded; 300 µV limit; flat electrode = missing; 10-channel own reference; stage 1 windows accepted; photic windows removed.
- PC1 prompts renumbered: new **02_code_updates** (implements those decisions); 03 real labels, 04 lock the splits, 05 preprocessing and the upload.

### 28 Nov 2026, team decisions
- Decided (director's recommendations): exclude every patient with conflicting labels; 5 clean minutes per patient; interpolate 1-2 missing electrodes, drop recordings missing 3+. Recorded in `shared/DECISIONS.md`; PC1 prompts 01-04 updated to use them.

### 28 Nov 2026, Drive details
- `NeuroState_Transfer` is owned by Nawaf (5 TB) and shared by name (Restricted). Uploads count against the uploader: PC1's account has 400 GB, enough. `shared/TRANSFER.md` now has a *Who does what* table (Claude Code vs the person at the PC) and a storage check before every upload; PC1/04 updated.
- Before PC1/05: PC1's person installs 7-Zip and Google Drive for desktop and syncs the shared folder to `G:\NeuroState\Claude_Workspace\transfer`; the team agrees the archive password by phone.

### 28 Nov 2026, transfer method
- Team decision: transfers go through one private Google Drive folder (`NeuroState_Transfer`) as encrypted 7-Zip archives, instead of the SSD. Procedure in `shared/TRANSFER.md`; rule 5 in `shared/RULES.md` and the decisions updated; PC1/04 and PC2-PC4/00 prompts updated.
- Before PC1 uploads: create the folder, share it by name only with people who signed the TUH agreement, agree the archive password by phone. Storage: files count against the uploader's Drive quota; the package is likely 40-60 GB, more than a free 15 GB account.

### 28 Nov 2026, after PC1 checkpoint 00
- PC1 00 DONE. Reference environment Python 3.14.0, PyTorch 2.14.1+cu130, driver 610.88. RTX 5070: about 23,000 EEGNet training windows/s (4-s windows, batch 128), 134,000 inference windows/s; 0.29 s CPU filtering per 10-min recording. 10 tests pass. NeuroState_V2 `8c6824e`.
- PC1's three questions answered: (1) the `fake_data.py` format choices are accepted and written into `shared/INTERFACES.md`; (2) model packages go in a new `requirements_models.txt` owned by PC2; (3) PC2-PC4 confirm in their 00 that the CUDA 13.0 build runs on their GPU and driver.
- Prompts updated: PC2-PC4 00 (commit `8c6824e`, driver note, models extras), PC1 01 (fold seed `100*r`), PC2 01 and 02 (`requirements_models.txt`).
- Disk: G: has 160 GB free (enough for the package). C: (2 TB NVMe) has 745 GB free; if training on PC1 reads data too slowly from the G: hard disk, a workspace folder on C: can be added later, with the user's OK.
- PC2, PC3 and PC4 can start their prompt 00 now.

### 28 Nov 2026
- Repo created: shared rules, plan, interfaces, decisions, checkpoint template; CLAUDE.md, STATUS and task folders for PC1-PC4.
- Phase 0 and 1 prompts released:
  - PC1: 00 setup, benchmark, fake data package; 01 data code (labels, splits, preprocessing, seizure cut, package); 02 real label tables and conflicts; 03 lock the split files; 04 preprocessing and the SSD package.
  - PC2: 00 setup; 01 model wrappers, pooling, sampler, training code; 02 foundation-model wrappers and the LaBraM vs CBraMod report.
  - PC3: 00 setup; 01 scoring, statistics, job runner, progress saving.
  - PC4: 00 setup; 01 Level 0 models and shortcut checks; 02 merge, late fusion and report tables.
- Interfaces added beyond the v2 document: the data package stores both bands (`x` 1-40 Hz, `x_ms` 2-20 Hz) so the microstate models and hybrids can run from the same package; every T1 job also predicts T2 and T3 held-out patients; training defaults not in the plan are listed as open decisions.
