# PC2 / 02: push code, download the package, timing test on real data

Phase: 1
Depends on: `PC1/checkpoints/07_core_verify_and_upload.md`; the shared branch of NeuroState_V2 contains the pushed code of PC3 (`run_job.py`, `jobs.py`, `scoring.py`) and PC4 (`level0/`, `checks/`) (check with `git log origin/claude/zealous-hawking-8ht0u0` after `git fetch`; if any is missing, stop and say which). This PC's own unpushed commits are pushed in step 1
Writes code to: nothing new (push only the commits already made)

## Goal

Get PC2 ready for phase 2: its own code on GitHub, the real package on its disk and verified, and measured speeds on real data so the director can fix the unit split.

## Steps

1. **Push any local NeuroState_V2 commits** from earlier prompts (`git pull --rebase`, `git push`); record the pushed hashes. Pull the shared branch.
2. **Install** `requirements_models.txt`, `requirements_foundation.txt` and `requirements_level0.txt` if they exist on the branch; check that torch and numpy didn't change.
2a. **Foundation-model wiring** (3 Dec, your files): `build_model` in `models/__init__.py` routes `labram` and `cbramod` to PC5's `models.foundation.build_model`; `train.py` passes `in_uv=50` to them (it keeps its 1/50 scaling) and `pretrained=False` for the `rand` arm; precision stays 32-bit. Add an integration test: both foundation models fine-tune and predict through `fit` / `predict_patients` on the fake package, both pooling modes. Push.
3. **Download** both archive sets (`package_core_2026-12-01` and `package_stage1_2026-12-01`) from `NeuroState_Transfer/package/` (`shared/TRANSFER.md`). Check every part against the SHA-256 list in `PC1/checkpoints/07_core_verify_and_upload.md`; any mismatch: stop.
4. **Unpack**: print the 7-Zip extract command; **the user runs it and types the password** (never type it into this chat). Unpack into `NS_DATA`.
5. **Verify**: `package.py --verify %NS_DATA%`. Compare `MANIFEST.sha256` and `PACKAGE_INFO.json` hashes with PC1's checkpoint 06. Make `NS_DATA` read-only. Delete the downloaded archive parts from the local disk afterwards (Drive keeps them).
6. **Drive check**: confirm Google Drive for desktop has **no backup folders** (Settings, *My computer*: nothing listed) so nothing on this PC is uploaded unencrypted (PC1 incident, 2 Dec).
7. **Timing on real data** (fold 0 of repeat 0, seed 0, results written to `NS_WORKSPACE\epilepsy\timing\`, never to `NS_RESULTS`, and never looked at as scores; rule 14a applies to any number other than speed):
   - for each deep model in levels 1-2 (eegnet, deep4, shallow, hybrid, seqcnn), run A and run C from scratch, 2 epochs: windows/s, minutes per epoch, peak GPU memory, peak RAM, and whether reading or the GPU is the limit;
   - side by side: 1, 2 and 3 EEGNet run C jobs at once: total windows/s;
   - the foundation model (the one chosen in `shared/DECISIONS.md`; if not chosen yet, both LaBraM and CBraMod) in bf16, run A and run C, 1 epoch: windows/s, largest batch, peak memory;
   - estimate hours per confirmation unit (all versions of one fold and seed) from these numbers.
8. Write the timing table into `PC2/units/timing.md` (aggregate numbers only).

## Done when

- Package verified on this PC; code pushed; timing table written.

## Checkpoint must include

- Pushed commit hashes; verify results and hashes; Drive backup check.
- The timing table and the estimated hours per unit.
- Disk, RAM and any limit you hit.

Then write the checkpoint as in the root `CLAUDE.md` and stop.
