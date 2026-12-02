# Checkpoint: PC1 / 08_raw_upload

Status: DONE
Date and time: 2026-12-02 23:20 (PARTIAL first at 18:25, commit 95fffe4)
Machine: PC1 (RTX 5070)
Who ran it: Mohammed
NeuroState_V2 commit used: not used (15e4510 on branch claude/zealous-hawking-8ht0u0 is current; no code was needed)
Ops repo commit at start: 42e4a8c

## What was done
- Checked the dependencies: checkpoint 07 is DONE, and `shared/DECISIONS.md` records TUH's authorization (NEDC email of 29 Nov naming the five members). `NeuroState_Transfer` is shared with exactly the five authorized members (Restricted, checked in checkpoint 07).
- Checked the locked tables against their SHA-256 (`labels.csv`, `meta.csv`, `splits/LOCK.sha256`). All match.
- Built the file list for each of the four datasets from the locked tables:
  - only patients in `labels.csv`;
  - only the recordings the study reads (TUSZ with its `.csv` / `.csv_bi` files);
  - original folder structure kept.
  - The lists total 311.43 GB with 0 missing files. They live in the workspace (`epilepsy/transfer_out/raw/<dataset>/`), never in git.
- Wrote a `RAW_MANIFEST.sha256` for each dataset (SHA-256 and relative path of every raw file) and packed it inside that dataset's archive.
- **All four datasets are packed, uploaded and verified**, in the prompt's order (tuep, tuab, tusz, tueg_y). For each one:
  - the PC1 user ran 7-Zip and typed the team password, then reported the `7z l` password check on part .001 done;
  - the SHA-256 of every part was computed;
  - Drive for desktop shows every part with a cloud ID;
  - Drive's MD5 equals the local MD5 for every part.
- A `PARTS_raw_<dataset>_2026-12-02.sha256` list sits next to each part set on Drive.

## Outputs
| File or item | Where (path without patient codes) | Size / count | SHA-256 (first 12 chars) |
|---|---|---|---|
| `raw_tuep_2026-12-02.7z.001-.011` | `NeuroState_Transfer/raw/tuep/` | 11 parts, 20.78 GB | per part below |
| `raw_tuab_2026-12-02.7z.001-.008` | `NeuroState_Transfer/raw/tuab/` | 8 parts, 14.98 GB | per part below |
| `raw_tusz_2026-12-02.7z.001-.021` | `NeuroState_Transfer/raw/tusz/` | 21 parts, 41.74 GB | per part below |
| `raw_tueg_y_2026-12-02.7z.001-.048` | `NeuroState_Transfer/raw/tueg_y/` | 48 parts, 95.38 GB | per part below |
| `PARTS_raw_<dataset>_2026-12-02.sha256` (x4) | next to each part set | 11 / 8 / 21 / 48 lines | n/a |
| TUEP `RAW_MANIFEST.sha256` | inside the TUEP archive | 2,670 files | 1c47cb8c4048 |
| TUAB `RAW_MANIFEST.sha256` | inside the TUAB archive | 1,406 files | f85ee04f0621 |
| TUSZ `RAW_MANIFEST.sha256` | inside the TUSZ archive | 22,650 files | 6fae511853a9 |
| TUEG Y `RAW_MANIFEST.sha256` | inside the TUEG Y archive | 4,660 files | c71377a0f812 |

## Numbers that matter
All numbers are summed from the file lists and archive parts.

| Dataset | Files | Raw size | Archive | Upload finished |
|---|---|---|---|---|
| tuep | 2,670 EDF | 34.53 GB | 20.78 GB, 11 parts | by 18:00, 2 Dec |
| tuab | 1,406 EDF | 26.84 GB | 14.98 GB, 8 parts | by 18:17, 2 Dec |
| tusz | 22,650 (EDF + `.csv` + `.csv_bi`) | 73.10 GB | 41.74 GB, 21 parts | by 21:28, 2 Dec |
| tueg_y | 4,660 EDF | 155.56 GB | 95.38 GB, 48 parts | 23:07, 2 Dec |
| **total** | 31,386 | 290.03 GB | 172.88 GB, 88 parts | |

- "By" means that was the first time the upload watcher (Drive for desktop's local database) saw every part with a cloud ID. TUEG Y was watched every 2 minutes up to 48/48.
- The file-list total of 311.43 GB (decimal GB) is the same data as 290.03 GiB here.
- PC1's Drive storage use was 42.45 GB before this prompt (checkpoint 07). Adding the four raw sets gives about 215 GB of 2 TB. That is a sum, not read from Drive.

## Checks run
| Check | Result |
|---|---|
| Privacy check (`shared/RULES.md`) on this commit | passed (no patient codes, no paths below the dataset level, no email addresses, no password) |
| Tests (`pytest ...`) | not run (no code changed) |
| Locked tables vs `LOCK.sha256` / recorded hashes | match |
| File lists: every listed file exists | 0 missing (all four datasets) |
| Password check `7z l` on part .001 (run by the PC1 user) | reported done for all four |
| Drive cloud ID per part (uploaded, not just local) | tuep 11/11, tuab 8/8, tusz 21/21, tueg_y 48/48 |
| Drive MD5 = local MD5 per part | tuep 11/11, tuab 8/8, tusz 21/21, tueg_y 48/48 |

## Code pushed to NeuroState_V2
none

## Transferred (shared Drive, `shared/TRANSFER.md`)
Sent, 7z AES-256 with encrypted headers (`-mhe=on -mx=1 -v2g`), using the same team password as checkpoint 07 (given by phone or in person).

**To unpack** (receiver): run `7z x raw_<dataset>_2026-12-02.7z.001` with all parts in one folder and type the team password. Then check the extracted files against `RAW_MANIFEST.sha256` (paths are relative to the `G:\NeuroState` root).

### `raw/tuep/raw_tuep_2026-12-02.7z`: finished by 18:00, 2 Dec
`RAW_MANIFEST.sha256`: 1c47cb8c404841e632c81ba022bdb05379466c81fc8b3f8dbb4b8057ac48447d

| Part | SHA-256 |
|---|---|
| .001 | a675d012377caa1be91f45e82b71918cf6a5302c472052061bc2b1140da699f6 |
| .002 | 2b9c2e901c1b4f965751109e48c6b2dc817338cb4d50c6a352ea6c766e359b3f |
| .003 | f4a3c9c29f9e05428627a04112c3a9281e3bacf9710d8c1e336da810815b8f82 |
| .004 | bba26d9533d316f24ae655296252e04c4077666f179e7caf3a457625084be138 |
| .005 | 2cd18e0881d652fe4079aff1ba30c18a5e566e58883d7c462d432357473bb260 |
| .006 | a4acca53aeaa733eb8977048e0e0d3bf38955fde5b931f56bc338dae52037966 |
| .007 | 41f40147255f27a2e8ddc654ede1f469956f8bc16eb8506fb6cc53e7a5dda117 |
| .008 | 69c832c77c2e8b6a5bff72fcbf42db6a12819fef89914a761a5d5e4440f67fa2 |
| .009 | e879c92c520579c501aaad785b0d988aec70e12615a5d793b5428ff6bbb147e9 |
| .010 | 910b0f6ecea08331447d435f7cf857ae60ef80c5429ad832e36b22d24449500b |
| .011 | 84140b84b92e491ff3c1976e011438c3fc04f17b9b33d47f186bb08d459fc2fd |

### `raw/tuab/raw_tuab_2026-12-02.7z`: finished by 18:17, 2 Dec
`RAW_MANIFEST.sha256`: f85ee04f0621dded607f345ba656c011d7249010c5c038339df86d9dd8086274

| Part | SHA-256 |
|---|---|
| .001 | 4cd1a365074d5310e34af605bc2dbbdb01122e1a15ce06267cb1218d656e5b16 |
| .002 | e3508b46e81ef9e6df3631f7d846a1d3c185fcdaa0280457b3842f8d6342450b |
| .003 | bcdb733950e3f7f5df2b832a036c7f75a1ea78ef6d40d48c957a0d1bce81fdba |
| .004 | f9da06a0c65564984fdab3eea25223f5b6b5d37ca82329e53e0b2627cccf11e7 |
| .005 | e4107f0a4b574d58b612dfcfb3085d71a3852743eb91f999feb7d67c90b5d85c |
| .006 | 34c9c638979254cbcd742ff4523e3285499c4b3023f42658adcc1d7eb82daba9 |
| .007 | d7d3eea78b1bf8e37b5368c292a5adbd636a0b16a5183b73a565a04f6bbe0926 |
| .008 | 8e1927aafdc818cc40c0ad3a17523ab1a92fbe58325e777947c5ddbdd387cd1b |

### `raw/tusz/raw_tusz_2026-12-02.7z`: finished by 21:28, 2 Dec
`RAW_MANIFEST.sha256`: 6fae511853a9c154161e1002e3322c2a810ab414d3a6231a9fa45c5b9cc14882

| Part | SHA-256 |
|---|---|
| .001 | 0992cddfd8f5c51cb73e48e6761529b5e8988becc3dde0ea441552813807ae70 |
| .002 | 3c28685477d37b2815c9523e72be071dad001e0f606db472e652c9653e68c72e |
| .003 | ac2c63dc6700143f0bc198689747d09db46d63621968d88346aa196713886b6f |
| .004 | 793b38c6e3d5464d6f37020110505e382da9a9921dfd704c81bd9a882cc07453 |
| .005 | 445566ae438b582eb9b882e5c44894db3b7e57377d978dbb4ebe802b7ee05341 |
| .006 | 6510b94797019879e062f0ca0e20c4ed30b439d54195a35b9fd11c5da92a3ac6 |
| .007 | 4a7d743e68ed99760a5236785df1c3840571d471c54ca3bb1d0ab80492f1b579 |
| .008 | 1c7dedd302c76736e8cee8433cd2aac0f1c421eb5edbaa5894a311c57337ddce |
| .009 | 4174ddcfdcc278b4b9c0085c5e2787bf200788647ccd9b1f83254fedbbd9edae |
| .010 | 0bdffa9c1f9b9c20db71796e0ada5c86da9eb91dfb47fd6cd9998b5c7f4f0c37 |
| .011 | 2f22879b66816cd09453a3866ce6fe067f909ec818844a678317f463ce96d1b9 |
| .012 | c89692953f7eb5b402cf2ded2aaadf15e277cc8eddcac78df0003c2ef9937f73 |
| .013 | 288fb7888973482690a92468c6c52cd6400bcdf0c46f66f2af06a19d79046592 |
| .014 | 9e7c27754655b2e04adb5986e225eaca5bf01998b1a98966cf606bd86e024fd4 |
| .015 | 96d69beece5475aa82da8f3cdfc17ed765c550753ec40ee5c2ee1e1b5e98bc37 |
| .016 | acf25c4739dd5ddfb374d30de7fc18be97bf41c35e432f14e07b452bec451bbe |
| .017 | 67f9e1a11825a997e5de3fb80e9692a46c9aa39270c9f6181ca95f788ba505ae |
| .018 | 5a703311173bce04ae7c08ea4ad37cdca3a382e8d744992ca3ba3eed3d03da88 |
| .019 | 7d43bf23153f4a763293a53c7c7edb2419f3d17e9726bd4af653e866a71c13ef |
| .020 | ce4e685dec3eeb3bcfa5152ea1e4ff8d9c0ce06795a4ec923c3c6df8cbce13a9 |
| .021 | 8969a2df108361d07815f49639fe8afaf6639ace2df13efa254747560313d7bd |

### `raw/tueg_y/raw_tueg_y_2026-12-02.7z`: finished 23:07, 2 Dec
`RAW_MANIFEST.sha256`: c71377a0f812c231535eadf9c2477061cf8ca1dc8865778d3d701c88f3c8c714

| Part | SHA-256 |
|---|---|
| .001 | 8688da4dd124c2eb8e634890d14f35648e43eaf34d69451447da78ef078ad89a |
| .002 | fee0f633902985c63fcc7a158a15a726b78e4eff35367c75b23601a8f3160d40 |
| .003 | 6ec7e52cc721f08e43871c5fe9349a6f1d46f429015f383e0023afdf609ddfc0 |
| .004 | 32d88c9393ee9520066068231b4eb634b5d89dcec2b53c456db26f5b55399450 |
| .005 | 668ceedfa2072f826642c470a0ea9f7be76e5e22e68789e7ed3be0db9a9f2347 |
| .006 | b84152a0e617e1c29e310376c215afcd4d24678cee62e57b8c2bd32e80582ab8 |
| .007 | 09f5f92de2d93c220ab0d8f51a66360eb8f5737c367b8e086f28b10386aae065 |
| .008 | ced60597067dd216dcf5728d306d429357c0f5fe55cc43ff88b7fe90e6ece1a7 |
| .009 | 02736cd80329885591e8ac563b449de61e89240c42c1dff11628054efec3a1f5 |
| .010 | 2a91aea732ea71b7a091ecf19ce92775c3fbf9cc37f731780bd98ec77073a9cd |
| .011 | af5f6e22e8f378a83c2ca555961604926158e07c71dd0fa44d39e07f1b5a6ca6 |
| .012 | 3cd77a32b6653fdaaab433b74bc97074349c5f156b8b23872505c6c12c3da153 |
| .013 | 95523014a3a120491d9f0ac6ce4a486652b63955efff3f67ff65519e536eea20 |
| .014 | 3b4c280cc593fbdaddf0584f51a15cf30e2ef9d4fa1cc205257a2119038218e9 |
| .015 | 07490f09ae965437b566c7703a666b3da11678a6fec6ae5b954a0c0a525fa630 |
| .016 | 21b76cc43bd52642771c0e42bc07e38b60cc5dddbfef2157d868d57406f94691 |
| .017 | f7e8d657859fc91e2192b6c01d59cdaf5f641383e6363a84a673f9bed902cb63 |
| .018 | 91119bccd7d1cd0f69f9d3bbca8aeebf24082c4e7c91bd2bd3322f23b45cc623 |
| .019 | e435c4dd5085729205d3328ba4403d3e2534aaf1d55b60b0298f4ba211be6592 |
| .020 | 3fc5812821f9434e643b560525337165b66eb006ad40722d3eef2f720ae22bb4 |
| .021 | 59d346d1bdbd847f4b2872221adc6a379d3bd7743bc6a93004da0bea63be6b22 |
| .022 | 03181bdfb058b1bb392581a2e8cd83a41e31933b5ffbbcce05fbcbc644cc3973 |
| .023 | 8c9b55340810965f729eade4274912e8e0ff6a068cc39563feda9deabd6bab28 |
| .024 | 4b4e25b2ac9349405fb5a6d9a53002bc08063b978d3968c95764b13ad0eba82c |
| .025 | 4cf235b5c801f89167c0682368ece4683fc337c6774318a1b134e67efa4ed70e |
| .026 | 6312bd87f5b64b993ade458399a86826720f71d16cbfb857ff7d024ca2758123 |
| .027 | 27fa693f6d0fd9aa8771ede5bc3fc19e13eb710e4bad178203773c7f3e6ea921 |
| .028 | 2c2befa69eaf12845e4186e0f78c96a6cbcf2801329a7c7048555e27d408ac58 |
| .029 | f51b81a583753b7d5db4cd47766445edda89ca1c2e642d2fa5532132cd2cfa88 |
| .030 | b4d4226111c2e54dbc9132e80da7830eb2a7208e890dd5e8e83a32daed3beddd |
| .031 | b04369a8c125447c8e94ed329f9997abb8b14cfee83de40dedf273eb10dcd351 |
| .032 | bb668330f824802371b3441107ab27b415efced30786a4a3d38ba86b2620c01c |
| .033 | dc37359ec2e3e2a1ee21e98e488c754ad12e0e84918e853ab531781731d50b15 |
| .034 | 688da5869880c2eb414df14d76679a9d58ab6dd1d7ced887d3bfa6bf5ab53edf |
| .035 | dda7a037796299d10f35c977c9a52eaf87914d96d372b48e18a60eb58b275ac8 |
| .036 | e6521c7f4ca53f5a019c8bbbc2e28638a0c9b5d227de1f5ac979ef4a0dce50b2 |
| .037 | ac123040cf48e919b041032bf2a836ae80f54c99eb8758b29f8cdc5ed3f23035 |
| .038 | 0d9d9efb5b12a3818b0ca24646458c56f2fcb0b185a864d8be654b12efb7fc14 |
| .039 | 1d50b3c6083c0e37ea20212795a14bff2ffa178522caf8170da6ca23f788f97d |
| .040 | 92d1df3aa5fced27e8c911ea36ad26c1ab0a4c73d576052a89e083c766182140 |
| .041 | 2d9e933f98010c075c22516743b331caaafe6486dfb8b2056252fb2ee088379e |
| .042 | 4c062b0298008fcead4db4bb241637a55f3792322fb6dd3edbf797b0fb184d3f |
| .043 | 4fa238047413e5c7ec889acfbc75853697a3ce51267fe1ac1f75f4e57edd0f98 |
| .044 | 6c515f9a20a6e5294bd35c8c3b14c5f3aada1a86db096b969cf90702734e567e |
| .045 | b02d9502dd8f249f5fcdf267f08c73eb2245dc7cbae36193f8a8fcfa1c8bd5ef |
| .046 | e8aebf6af96f0a924cb4c801ee14bb24e9a06f8791ba58453e1bc9a22380fbcf |
| .047 | ee76d620d952046251d0fbd7c42af0e25c59048c4b57485043f0404bb7218243 |
| .048 | 0a1631776579dbd7be080763e6cfaa73bd00904a3fd76c070eac7ef8f63508c2 |

## Problems and deviations
- **Sizes are smaller than the prompt's estimates of 29 Nov:**
  - TUEP 34.5 GiB (estimate 37);
  - TUAB 26.8 (29);
  - TUSZ 73.1 (80);
  - TUEG Y 155.6 (167).

  The lists include only patients in the locked `labels.csv`, and excluded conflict patients are left out, so smaller sizes are expected.
- **Google Drive for desktop restarted on its own at about 21:30, during the TUEG Y upload.**
  - Two hash runs that were reading from `NeuroState_Transfer` at that moment failed.
  - The first hashing script then wrote a wrong line for TUSZ part .021: it repeated part .020's value after the read error.
  - That list was never copied to Drive. I fixed the script so it never reuses a value and retries reads, and re-hashed TUSZ .021 and all of TUEG Y.
  - Every published SHA-256 above comes from a successful read and is backed by a matching Drive MD5.
  - The upload itself carried on after the restart: 48/48 parts are uploaded and every MD5 matches.
- The parts were hashed from the copy in `NeuroState_Transfer` (Drive for desktop cache), not from a separate staging folder. The Drive MD5 match shows the cloud copy equals what was hashed.
- The receivers have not test-unpacked these archives yet. The PC1 user ran only the `7z l` password check.
- The Nigeria and Guinea-Bissau sets (the external test) are not in this prompt's list, so they are not uploaded raw. Their preprocessed segments are already in the package from prompt 06.

## Questions for the director
- Should the raw Nigeria and Guinea-Bissau recordings also be uploaded (a fifth folder, `raw/external`)? They are small, but they are not in prompt 08.

## Next
PC1 has no further Phase 1 prompt in `PC1/prompts/` after 08. It waits for the director's next prompt (Phase 2: stage 1 seizure pretraining).
