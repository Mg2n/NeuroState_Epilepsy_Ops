# PC1 status

Phase: 0 (code done; phase 1 next)
Last checkpoint: `01_data_code` DONE (28 Nov 2026). NeuroState_V2 `de7fd2c`: labels, splits, preprocess, seizure_cut, package + 50 passing tests.
Next prompt: `02_real_labels`
Waiting for: nothing for 02. Prompts 03 and 04 wait for team decisions.
Open problems / decisions needed (details in checkpoint 01, questions 1-8):
- Stage 1 TUSZ lists without test patients: 542 / 47 / 43 instead of 562 / 50 / 43.
- Nigeria has 220 patients with a signal file (128 / 92), not 225; T4 would be 317.
- Second label conflict from the plan (free text) not found in the metadata sheets on the drive.
- Before prompt 04: peak-to-peak threshold (150 uV may cut epileptiform spikes); an electrode flat for a whole recording (reject vs interpolate); start skip / notch / photic / muscle steps not in the plan.
- Package estimate: 20-40 min at 10 processes (hard disk bound), about 35 GB on G: (160 GB free).
