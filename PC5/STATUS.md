# PC5 status

Phase: 0
Last checkpoint: `01_foundation_model_report` PARTIAL (2026-12-03), only because the code push was refused (403). LaBraM and CBraMod wrappers built and tested (26 tests), `foundation_model/REPORT.md` complete. Both models meet the 4 pre-agreed criteria. The bf16 check did not pass, so the wrappers default to 32-bit. Earlier: `00_setup` DONE (speed 1.11 of PC1).
Next prompt: none released yet (`PC5/prompts/` ends at 01)
Waiting for:
- write access to NeuroState_V2 for `BoMaNa3`; then `git push` sends local commit `ce124ad`;
- the team's choice of LaBraM or CBraMod (`foundation_model/REPORT.md`);
- the director's answers to checkpoint 01 questions 2-6 (bf16, input scaling and wiring with PC2's code, the two arms, fine-tuning recipe, sysmem fallback);
- a follow-up for the integration test through PC2's `fit` / `predict_patients` (PC2's code is not on the branch yet).
Open problems:
- `NS_TRANSFER` not set: `NeuroState_Transfer` is shared with the PC5 account but not yet added to My Drive (Drive for desktop in streaming mode on `G:`). Needed before the data package download (checkpoint 00, question 1).
- 7-Zip is a copy in the user's Downloads folder, not on PATH: printed commands must use its full path.
- PC4's Level 0 tests need `lightgbm`, which is not installed here and not in any requirements file (4 tests fail on PC5).
- Windows CUDA sysmem fallback is on (driver default): a job that outgrows GPU memory slows down instead of failing.
