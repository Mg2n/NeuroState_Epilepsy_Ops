# DECISIONS (locked)

Do not reopen these without the whole team agreeing. New decisions are added by the director, with the date.

| Date | Decision |
|---|---|
| 24 Nov 2026 | Epilepsy = Y in the TUH metadata means diagnosed epilepsy. Epilepsy = N carries no meaning and is not used as a label. |
| 24 Nov 2026 | The goal is epilepsy diagnosis. Seizure detection is only pretraining. No single three-class model. |
| 24 Nov 2026 | T1 inside TUEP is the primary result (patient-level AUC); T2-T4 are independent checks. |
| 24 Nov 2026 | Test patients are locked before any training. T4 (Nigeria, Guinea-Bissau) is used once, at the end. |
| 24 Nov 2026 | No self-supervised stage on the unlabelled TUEG download. |
| 24 Nov 2026 | No cloud for hospital data. Extra computing comes from our own PCs or a university GPU. (Narrowed on 28 Nov: see below.) |
| 24 Nov 2026 | One foundation model (LaBraM or CBraMod), chosen before seeing any test result, always compared with the same task from scratch. |
| 27 Nov 2026 | Work is split by job unit (fold x repeat x seed), never by model. Every compared version of a unit runs on one machine. |
| 28 Nov 2026 | The four PCs are in different places. They coordinate through this repo (text only). |
| 28 Nov 2026 | Data package, model weights and per-patient predictions move through one private Google Drive folder, as encrypted 7-Zip archives, shared only with people who signed the TUH agreement (`shared/TRANSFER.md`). Replaces the SSD plan and narrows the 24 Nov "no cloud" decision: storage of encrypted archives is allowed, cloud computing on TUH data is not. Recommended: confirm with help@nedcdata.org. |
| 28 Nov 2026 | Model code lives in NeuroState_V2 (`experiments/epilepsy/`); this repo holds prompts, CLAUDE.md files, checkpoints and status only. |
| 28 Nov 2026 | Data package format choices made in `fake_data.py` (PC1 checkpoint 00) are accepted as the interface: microvolts, `labels.csv` for diagnosis patients only, `windows10/` only for the external sets, int8 seizure labels, T1 folds with `random_state=100*r`. Details in `shared/INTERFACES.md`. |
| 28 Nov 2026 | Reference environment: Python 3.14.0, PyTorch 2.14.1+cu130, from `requirements_reference.txt` at NeuroState_V2 `8c6824e`. Model extras (braindecode, foundation-model code) go in PC2's `requirements_models.txt`, installed on every PC on top. |
| 28 Nov 2026 | **Label conflicts:** any patient whose labels disagree between sources is excluded from all training, validation, pretraining and tests. This covers the two known conflicts (1 TUEP control marked Epilepsy = Y in a metadata sheet; 1 normal-EEG patient whose free text mentions epilepsy) and any further conflict PC1 finds. Free text alone is never used as a label. The number excluded per group is reported. |
| 28 Nov 2026 | ~~Clean minutes per patient: 5.~~ **Replaced on 29 Nov** (see below). |
| 28 Nov 2026 | **Missing electrodes:** a recording missing 1 or 2 of the 19 standard electrodes gets them interpolated (spherical spline, MNE `interpolate_bads`, on the cleaned signal before windowing); a recording missing 3 or more is dropped. Counts of interpolated and dropped recordings per group are reported. |
| 28 Nov 2026 | From PC1 checkpoint 01: stage 1 TUSZ lists exclude every T2 / T3 test patient (train 542 / dev 47 / eval 43). Nigeria = the 220 people with a signal file (128 / 92), first session; T4 = 317 (179 / 138). |
| 28 Nov 2026 | Cleaning: flat 0.5 µV; an electrode flat for a whole recording counts as missing (1-2 interpolated, 3+ dropped); photic-stimulation windows removed where a photic channel exists (+/- 10 s); no notch, no muscle rejection. ~~300 µV limit; no start skip~~: **replaced on 29 Nov** (see below). |
| 28 Nov 2026 | TUEG Y seizure removal in phase 2: the stage 1 detector runs on the raw TUEG Y recordings on PC1 and passes intervals to `seizure_cut.py --intervals`. |
| 28 Nov 2026 | From PC1 checkpoint 03: the normal-EEG patient with a TUSZ seizure annotation is **excluded from the normal-EEG group** (a negative with an annotated seizure is too likely to be a wrong negative). Its TUSZ recordings stay available to stage 1 under the usual TUSZ split rules. |
| 28 Nov 2026 | The data package reuses the label tables and the locked split files made in prompts 03-04 (checked by hash); prompt 05 adds only the windows. `splits.py` `EXPECT` is updated to the accepted numbers. |
| 29 Nov 2026 | **Cleaning, in line with the standard TUH deep-learning preprocessing** (Schirrmeister et al. 2017 and later TUAB work): skip the first 60 s of every recording; **clip** every sample at +/- 800 µV instead of rejecting windows (diagnosis and stage 1). Reason: clipping treats every group the same, while rejection could remove more epilepsy windows than control windows. |
| 29 Nov 2026 | **Minutes per patient: one equal cap M for every patient, chosen from the data by a rule fixed in advance:** the largest whole number of clean minutes from 5 to 20 that at least 90% of patients in every diagnosis group reach (PC1 prompt 05 measures it). Patients with fewer keep what they have. Reason: clinical studies find most interictal epileptiform activity only within the first 20 minutes, so 5 would miss much of the signal; an equal cap stops long recordings from becoming a shortcut. **M = to be set from PC1/05.** |
| 29 Nov 2026 | Training draws the **same number of windows per patient in every epoch** (balanced by label), so more minutes add variety, not training time, and no patient dominates. |
| 29 Nov 2026 | Planned secondary analysis (no retraining): score the trained models on the first 1, 2, 5, 10 and M clean minutes of each test patient, to show how much EEG is needed; the 5-minute result is the fair comparison with T4 (recordings about 5 minutes). |
| 29 Nov 2026 | Raw TUH recordings used by the study may also be uploaded, encrypted, as **one archive set per dataset** (`raw/tuep`, `raw/tusz`, `raw/tueg_y`, `raw/tuab`), after the package and in addition to it. Training uses only the checksummed package. PC1's Drive now has 2 TB. **Condition: TUH's OK for sharing raw files within the group is recorded with its date and form** (reported by the PC1 user on 29 Nov; to be recorded). |
| 29 Nov 2026 | **Faster work split (PC1 proposal), points 1-7 accepted with conditions:** (1) foundation model in bf16 mixed precision everywhere, both arms, after PC2/02 shows fake-data scores match 32-bit; (2) 2-3 small-model jobs side by side per GPU, separate processes, deterministic, kept only if the timing test shows no slowdown per job; (3) stage 1 seeds 1-4 trained during screening: the foundation model on PC2, the five small deep models on PC4; only seed 0 is ever scored on TUSZ eval (once), seeds 1-4 on TUSZ dev only; (4) confirmation released level by level, each level only after its setting is written down, and no confirmation scores looked at until all levels are done (rule 14a); (5) the unit is one fold, one repeat, one seed with all compared versions (rule 11): 75 units, shared by measured speed (about 29 / 29 / 17 for PC1 / PC2 / PC3), longest first, the last 8-10 in a shared pool claimed through the ops repo; PC3 takes small-model units if the foundation model doesn't fit in 8 GB; (6) the package on an SSD on every PC, **memory-mapped** (float16 on disk, converted to 32-bit per batch) so parallel jobs share it and RAM doesn't run out; on PC1 a fast folder on the C: NVMe drive, with the PC1 user's OK; (7) one prompt per PC per phase runs its whole unit list (resume and skip already built in), next-phase prompts released early behind their dependency checks, predictions uploaded once per round. |
| 29 Nov 2026 | 3 seeds instead of 5 for the foundation model in confirmation: **not adopted now.** Revisit only if the timing test shows the confirmation can't finish in about 1 week with 5 seeds; any change is decided on time alone, before the confirmation round and before any screening score is seen by the team. |

## Open (to decide before training)

| Item | Who decides |
|---|---|
| Training defaults not in the plan: head-only fine-tuning epochs (default 5), batch 64, threshold rule for T2 / T3 (90% specificity on T1 validation patients) | Team, in the preregistration (before phase 2) |
| LaBraM or CBraMod | Team, from PC2's report (prompt PC2/02), before any test result |
| Every user of PC2-PC4 signed the TUH data-use agreement (list of signers by first name and PC); `NeuroState_Transfer` (owned by the PC1 user) shared with exactly their accounts | Team, before PC1 uploads the package |
| TUH's OK for sharing raw files within the group: date and form (e.g. email of <date>) | Team, before PC1/07 |
| Clean minutes per patient M | Director, from PC1 checkpoint 05 (by the rule above) |
| Preregistration written and dated | Team, before phase 2 |
