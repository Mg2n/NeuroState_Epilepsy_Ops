# PC1 status

Phase: 1
Last checkpoint: `05_cleaning_and_minutes` DONE (29 Nov 2026). The new cleaning is in: first 60 s skipped, clip at ±800 µV, no amplitude rejection, read up to 62 min. 64 tests pass. Clean minutes were measured for all 2,097 diagnosis patients. **Proposed M = 14** (tusz_y is the limiting group, at 92.2%). At M = 14 the package is about 48 GB. NeuroState_V2 `0c6fba7`.
Next prompt: `06_preprocess_and_package`
Waiting for:
- `shared/DECISIONS.md` to record M (director, from checkpoint 05).
- For 06's upload step only: the PC1 user to confirm that `NeuroState_Transfer` is shared with exactly the five authorized members. The TUH authorization is recorded (29 Nov).

Open problems / questions:
- Checkpoint 05 asks the director:
  - to confirm M = 14;
  - whether to keep the 60 s skip on the external sets;
  - whether to clip after or before the band-pass filter;
  - about clipping touching the epilepsy groups more (0.26-0.42% of samples, against at most 0.04%);
  - about group differences in photic and flat removal;
  - which `NS_TRANSFER` path prompt 06 should use;
  - stage 1 balanced sampling.
- **Drive folder:** `NeuroState_Transfer` exists in PC1's Drive at `H:\My Drive\NeuroState_Transfer`, with `package/`, `stage1/`, `predictions/` and `raw/`. It is empty and **not shared with anyone yet**.
- Prompt 06 asks the PC1 user whether to build the package in a fast folder on C: (SSD).
