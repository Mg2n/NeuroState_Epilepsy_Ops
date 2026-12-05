# Checkpoint: PC2 / 03_phase1_wrapup.md

Status: DONE (updated 5 Dec; first written as PARTIAL on 4 Dec)
Date and time: 2026-12-04 21:10 (local, +03)
Machine: PC2 (NVIDIA GeForce RTX 5070, 12 GB)
Who ran it: PC2 user, via Claude Code
NeuroState_V2 commit used: ffc58da (branch claude/zealous-hawking-8ht0u0, pulled)
Ops repo commit at start: cae36e0

**Update, 5 Dec:** status changed from PARTIAL to DONE. Step 6, the PowerShell history clean-up, existed only because of the password-exposure rule, which the 5 Dec decision replaced (rule 5a, `shared/DECISIONS.md`). Step 5, deleting the parts, asked for the user's OK, and the user chose to keep them (4 Dec decision (9): optional). Nothing else changed.

First written on 4 Dec as PARTIAL, with steps 5 and 6 open by the PC2 user's choice. Everything else was done: the template, the fingerprints, and rule 19.

## What was done
- Pulled NeuroState_V2 to `ffc58da`.
- Fetched the Koenig template once, with the user's OK. The source SHA-256 matches the pinned value, and both files match PC1/11 and PC4/02.
- Computed the model fingerprint for the 6 models. All six match PC1/11 exactly, so PC1 and PC2 build the same networks.
- Rule 19: the PC2 user set *CUDA - Sysmem Fallback Policy* to *Prefer No Sysmem Fallback* and confirmed it.
- Archive parts: the user chose to keep them for now, so nothing was deleted.
- PowerShell history: the user said the password attempts are not removed yet. Claude Code did not open the file.

## Outputs
| File or item | Where | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| Koenig2002.set (pinned source) | `NS_WORKSPACE\epilepsy\templates\` | 42,424 B | 56244c3009e2 |
| koenig2002_19ch.json | `NS_WORKSPACE\epilepsy\templates\` (not in git) | 2,938 B, maps 4 × 19, labels A-D | 53854626da55 |
| Fingerprint scripts and output | `NS_WORKSPACE\epilepsy\wrapup\` (`fingerprint*.py`, `fingerprint*.json`) | 4 files | n/a |

## Numbers that matter
**Koenig template:** source SHA-256 `56244c3009e212d01c64288b539c35769d2be560e29fdcddab05d78f303e0f8c`, as printed by `koenig_template --fetch` and recomputed with `sha256sum`.

**Model fingerprint** (`wrapup\fingerprint_pc1fmt.json`). The format is PC1/11's: SHA-256 of `json.dumps(sorted([name, list(shape)]), separators=(",", ":"))`. Built as `build_model(name, dropout=0.5)`, 19 × 512, 2 classes. LaBraM was built as `build_model("labram", pretrained=False, in_uv=1.0, amp=False)`.

| Model | Parameters | State-dict entries | SHA-256 of names and shapes | Same as PC1/11 |
|---|---|---|---|---|
| eegnet | 1,922 | 21 | `718f67b6f9f11e4756948ecc480e9d142319fe9d43807c31b205c0430b37f5e0` | yes |
| deep4 | 275,802 | 28 | `78e82fc855c966efb0dd48029e06a2e4a420e6f36955af98ecba65e2fb1d34f7` | yes |
| shallow | 33,762 | 10 | `038f7f5cdd668333b3715b4508c64128444204e36189476b732c0bb0aa6a4a46` | yes |
| hybrid | 8,370 | 36 | `850fea519e12529ca823b718e14c756b680c8ad842c828aa79eea5b886d1d7c5` | yes |
| seqcnn | 6,450 | 17 | `7579cea0adbf336f1359a876a6c734e594a337aec564f2f187aa580456e3e809` | yes |
| labram | 5,820,338 | 223 | `dae5e8cf6287549b26d54b4a9bc989a68fabf8c369f9faf1fe4a1f1538159236` | yes |

The prompt didn't fix a format, so a first pass used another one: SHA-256 of the newline-joined `name:shape` lines (`wrapup\fingerprint.json`). Those hashes differ only because of the format. The format above is the one to compare across PCs.

**Deep4:**
- `build_model("deep4")` calls braindecode **2.1.0** `Deep4Net(n_chans=19, n_outputs=2, n_times=512, final_conv_length="auto", drop_prob=0.5)` and replaces `final_layer` with `nn.Linear(embed_dim, 2)` (`models/braindecode_models.py`). torch is 2.14.1+cu130.
- Encoder layers: Ensure4d, Rearrange, CombinedConv, BatchNorm2d, ELU, MaxPool2d, Dropout, then 3 × (Conv2d, BatchNorm2d, ELU, MaxPool2d, Dropout), then Flatten.
- PC1 measured 8,284 w/s and 0.11 GB GPU-only. PC2 measured 16,004 w/s and 0.12 GB in 02, with a different timing loop. Both agree on memory. PC3's 2.66 GB does not, so PC3's fingerprint will show whether its Deep4 differs.

**Free space on C:** 337.7 GB at 21:01. In 02 it was 43 GB at about 11:40, with the same data and parts on disk. The difference comes from outside the workspace (not investigated; possibly Windows or Drive cache clean-up). The parts are still there: 19 files, 39,802,888,785 B including the hash files.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (aggregate numbers and hashes only) |
| Template source SHA-256 = pinned value | yes |
| Template JSON = PC1/11 and PC4/02 (53854626da55) | yes |
| Fingerprints = PC1/11 | 6 / 6 |
| Rule 19 confirmed | **yes** (by the PC2 user, 4 Dec) |
| Archive parts deleted | **no**, kept by the user's choice |
| PowerShell history cleaned | no; no longer required (rule 5a, 5 Dec) |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
none

## Problems and deviations
- Step 5: the parts are kept by the user's choice. Step 6 was superseded by rule 5a (5 Dec).
- The free space on C: changed by about 295 GB between 02 and 03 for reasons outside the workspace. Measured, not explained.

## Questions for the director
none

## Next
PC2/04 (stage 1 LaBraM seeds 1-2). Deleting the archive parts is optional, whenever the user wants.
