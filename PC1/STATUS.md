# PC1 status

Phase: 0
Last checkpoint: `00_setup_and_benchmark` DONE (28 Nov 2026). NeuroState_V2 commit `8c6824e` has `bench_gpu.py`, `fake_data.py` and the reference requirements.
Next prompt: `01_data_code`
Waiting for: nothing for 01 (03 and 04 also wait for team decisions in `shared/DECISIONS.md`)
Open problems:
- Interface choices made in `fake_data.py` need the director's OK before the real `package.py` (see checkpoint 00, question 1).
- Reference venv has no `braindecode` / foundation-model packages yet (checkpoint 00, question 2).
- RTX 5070 benchmark: about 23,000 training windows/s (EEGNet, 4-s windows), 134,000 inference windows/s, 0.29 s CPU filtering per 10-min recording.
