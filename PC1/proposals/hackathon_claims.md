# NeuroState: hackathon claims sheet (prototype competition)

Written by PC1, 10 Dec 2026, for the team. Updated the same day with the external test (T4), opened by PC4/25. **Aggregate numbers only.** Every number comes from an opened result file (sources at the end). The full results, nulls included, go into the papers unchanged. This sheet only chooses what to pitch and how to word it so that every claim is true.

**What NeuroState is (for the pitch):** software that turns raw EEG into microstates fast, and small AI models built on those microstates that can help researchers and doctors. Epilepsy diagnosis and seizure detection are the two uses we tested.

**Status:** prototype. The results below are what the prototype already shows; the last section is what we plan to build next.

---

## 1. Claims we can make

### Size and speed (cost table, same machine, same 14-minute recording)
- **About 700x smaller network than the LaBraM foundation model:** 8,370 vs 5,820,338 network parameters (695x). Counting the attention pool both models use: 83,061 vs 5,872,325 (70x). File size: 0.35 MB vs 23.6 MB (68x).
- **About 15x faster on an ordinary processor (CPU):** 0.09 s vs 1.28 s to score one 14-minute recording. About 10x faster on a graphics card. Model time only (EEG reading and filtering not included).
- **Pitch line:** "Runs on a clinic laptop, no GPU needed."

### Epilepsy diagnosis from routine EEG (T1, Study 1 confirmation)
- **Matches LaBraM:** T1 AUC 0.632 (hybrid) vs 0.643 (LaBraM). No real difference: p 0.48, 95% interval of the difference -0.067 to +0.046.
  - Use **"matches"**, never "beats".
- **Works from 1 minute of EEG:** the hybrid scores 0.638 with only the first minute against 0.632 with 14 minutes.

### Works on a new continent with 10 electrodes (T4: Nigeria + Guinea-Bissau, opened once on 10 Dec)
316 patients from Nigeria and Guinea-Bissau (178 with epilepsy, 138 without), never seen in training, with only 10 electrodes and short recordings (about 4-5 minutes). All models were trained only on US hospital data (TUH).

| Model | AUC, both countries [95% CI] | Nigeria | Guinea-Bissau | Same settings on TUH (T1, 19 electrodes) |
|---|---|---|---|---|
| **NeuroState hybrid (EEGNet + microstates)** | **0.646 [0.585, 0.706]** | **0.707** | **0.629** | 0.565 (same setting, scratch) |
| Spectral features + gradient boosting | 0.627 [0.567, 0.688] | 0.646 | 0.588 | 0.487 |
| Shallow ConvNet | 0.624 [0.563, 0.684] | 0.641 | 0.583 | 0.585 |
| LaBraM (foundation model) | 0.582 [0.513, 0.643] | 0.642 | 0.474 | 0.643 |
| LaBraM + microstates | 0.547 [0.477, 0.611] | 0.591 | 0.477 | 0.641 |

- **Best of all five models on African patients:** the hybrid had the highest AUC on both countries together (0.646) and in each country (Nigeria 0.707, Guinea-Bissau 0.629).
- **Beat the foundation model abroad, at 700x smaller:** 0.646 vs LaBraM's 0.582 on both countries; 0.629 vs 0.474 in Guinea-Bissau, where LaBraM was no better than chance.
- **Held up when moved to a new population:** the hybrid did not drop from US to African data (0.565 on TUH T1 with 19 electrodes → 0.646 on T4 with 10; same model settings), while LaBraM fell (0.643 → 0.582). Different patients and countries, so this is a description, not a test.
- **Pitch line:** "Trained in a US hospital, tested in West Africa with 10 electrodes and 5-minute recordings: our 8,000-parameter model was the most accurate of five, ahead of a 5.8-million-parameter foundation model."
- **Must say with it:**
  - This is a descriptive result. No significance test was planned for T4, and the confidence intervals of the models overlap. Say "highest" or "ahead of", not "significantly better".
  - The decision threshold set on US data did not transfer: balanced accuracy was only 0.50-0.58 for every model, and the hybrid flagged most Nigerian patients (sensitivity 0.96, specificity 0.13). **Local calibration is needed before clinical use** (roadmap item 3).
  - Microstates did not help LaBraM here: LaBraM + microstates was 0.034 lower than LaBraM [-0.059, -0.011]. Pitch the small NeuroState hybrid, not "add microstates to any model".
  - In LaBraM's case "no better than chance" means its Guinea-Bissau interval includes 0.5 (0.474 [0.359, 0.587]).

### Seizure detection (TUSZ seizure test set, average of 5 independent training runs)
| Model | Accuracy (window AUC) | Seizures caught | False alarms per day |
|---|---|---|---|
| NeuroState hybrid (EEGNet + microstates) | 0.915 | 67% | 126 |
| EEGNet (same size, no microstates) | 0.913 | 71% | 194 |
| LaBraM (foundation model) | 0.933 | 81% | 508 |
| LaBraM + microstates | 0.930 | 80% | 421 |

- **98% of LaBraM's seizure-detection accuracy at 700x smaller:** AUC 0.915 vs 0.933.
- **4x fewer false alarms than LaBraM:** 126 vs 508 per day, at the default setting. **Always say in the same sentence:** it catches 67% of seizures against LaBraM's 81%. It is a different trade-off, not a free win.
- **35% fewer false alarms than the same-size model without microstates:** 126 vs 194 per day, at the same accuracy (0.915 vs 0.913); it catches 67% vs 71%.
- **Microstates cut LaBraM's false alarms by 17% at nearly the same catch rate:** 421 vs 508 per day, catching 80% vs 81%.
- **Stable:** every number is an average of 5 training runs, not one lucky run.

### A pitch paragraph
> NeuroState turns raw EEG into microstates fast. Models built on it are 700x smaller and 15x faster than the LaBraM foundation model. They match LaBraM at diagnosing epilepsy in a US hospital, even from one minute of recording, and when we tested in Nigeria and Guinea-Bissau with only 10 electrodes, our small model was the most accurate of the five we built, ahead of the foundation model (AUC 0.65 vs 0.58). In seizure detection it reaches 98% of LaBraM's accuracy with 4x fewer false alarms (catching 67% vs 81% of seizures). That's EEG AI that can run on a clinic laptop, where specialists are scarce.

---

## 2. Rules for these claims (the team's 9 Dec decision and honesty)

Say these with the numbers, on a slide or in the talk:
1. **Limits.** These are prototype results on public TUH data, tested by a pre-planned procedure. The seizure and hybrid-vs-LaBraM results are exploratory (added after the main results).
2. **Side information.** Age and other side information alone scored higher than every EEG model at diagnosing epilepsy (T1 AUC 0.725-0.756). We say so; it is also why combining both is on our roadmap.
3. **Credit TUH.** "Data: Temple University Hospital EEG Corpus (TUH)", plus the external datasets we used (rule 6a).

Don't say:
- **"Significantly fewer false alarms."** False alarms were not put through a statistical test.
- **"Less data."** It's 700x fewer *parameters* (model size), not less training data.
- **"Same accuracy as LaBraM in seizure detection."** It's 0.915 vs 0.933: "98% of".
- **"Microstates make models more accurate."** The direct tests found no accuracy gain (EEGNet pair; Study 2, LaBraM with vs without microstates, a gain above about 0.02 AUC excluded). Pitch microstates as **small, fast, readable**, not as "more accurate".
- **If asked "is it just raising fewer alarms?":** answer honestly. Set to catch exactly the same share of seizures, the microstate versions give about 3% fewer false alarms (hybrid 190 vs EEGNet 197; LaBraM+MS 493 vs LaBraM 508 per day). The bigger gaps above come with a lower catch rate.

---

## 3. Room to grow: what the prototype can become

These are **plans and expectations, not results.** Pitch them as our roadmap. Where we have a hint from our own data, it is noted.

1. **More patients.**
   - Hint from our data (Study 1 screening): adding more epilepsy patients helped. Hybrid `pre` went from 0.613 to 0.655 AUC when run A (80 TUEP epilepsy patients) grew to run B (+578 epilepsy patients from TUSZ and TUEG).
   - Adding normal recordings from a different source (run C, +1,151 TUAB normals) made it worse (0.564). So **matched, multi-site data** is the plan, not just more files.
2. **Combine EEG with side information.** Side information is strong on its own. Simple 50/50 averaging already gives 0.774 (LaBraM) and 0.735 (hybrid) against 0.756 / 0.725 alone (not a significant gain yet). A model trained on both together is the next step.
3. **Tune the threshold for each clinic.** T4 showed that a threshold set on US data does not carry over to new sites (balanced accuracy 0.50-0.58), even though the ranking of patients (AUC) held up. A short local calibration step is planned. The same applies to the seizure alarm (catching seizures vs false alarms; screening vs monitoring), and a proper matched test of alarm rates is planned.
4. **Show doctors why.** Microstates are readable brain states. Showing which states drove a decision is a natural feature for doctors, which a big foundation model can't easily give.
5. **Fewer electrodes, new places.** The first step is done: with 10 electrodes, the hybrid was the most accurate model on Nigeria and Guinea-Bissau (T4, above). Next: calibrate the alarm threshold per site with a small local sample, train with local data, and test on more countries and low-cost headsets.
6. **Real-time use.** The speed (milliseconds per recording on a CPU) makes live bedside or wearable monitoring a realistic next step.
7. **More training runs and tuning.** The prototype used fixed, pre-planned settings with no tuning on the test data. There is room for honest improvement with new data.

---

## Sources (all in the ops repo)
- Cost table: `PC4/units/followups_2026-12-10/hybrid_vs_labram/hvl_cost.csv`
- Hybrid vs LaBraM, side information: `PC4/units/followups_2026-12-10/hybrid_vs_labram/hvl_report.md`
- Seizure detection: `PC4/units/followups_2026-12-10/seizure/` (`seizure_window_auc.csv`, `seizure_events_thr05.csv`, `seizure_matched.csv`, `seizure_report.md`)
- Study 1 T1 and the side-information reference: `PC4/units/study1_final_2026-12-08/t1_primary.csv`
- One minute of EEG: `PC4/units/study1_final_2026-12-08/t1_short_recordings.csv`
- Study 2: `PC4/units/study2_final_2026-12-09/study2_report.md`
- T4 (external, 10 channels): `PC4/units/t4_final_2026-12-10/t4_report.md`, `t4_scores.csv`, `t4_pair.csv`; the T4 deviation (opened before the drafts): `shared/DECISIONS.md`, 10 Dec
- EEGNet pair: `PC4/units/explore_eegnet_2026-12-09/explore_report.md`
- Learning curve (screening means): `PC1/proposals/hybrid_vs_labram_followup.md` and the Study 1 screening merge
- Hackathon rules: `shared/DECISIONS.md`, 9 Dec (aggregate numbers only, limits, side information, TUH citation)
