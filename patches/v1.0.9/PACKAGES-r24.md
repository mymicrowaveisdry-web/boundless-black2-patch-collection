# Boundless Black 2 v1.0.9 Collection r24

Source commit `3636e0c6b6725b771a28691c729aca026daa7142`.
Apply one patch to the exact unmodified Boundless v1.0.9 ROM with SHA-256 `842e8504399baa7b73114fe6d5653d5235f4564ff76d8c04ce0439b61767cc6b`.

Fix: teaching a move from the Party menu Move Relearner to a Pokémon that already knows four moves froze the game on a black screen after "Delete an existing move...?" YES. Every v1.0.9 package from r19 to r23 was affected. Same features as r23.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [All in one](BoundlessCollection-v1.0.9-r24-all-in-one.xdelta) | All eleven released feature groups. | `039295f5ca2f2266a12bf54328fc05d26f9935594bea4138dcbead4a10a6b9ac` |
| [Battle info](BoundlessCollection-v1.0.9-r24-only-type-icons.xdelta) | Battle Info row: battlers' types beside their HP boxes (Skeli's CFRU icons), move effectiveness badges and catch odds in the bag. | `3118c04d5e5e0e13234a90bb304a349be2a97b42194a6c29edd66febe4ec14e5` |
| [DexNav level cap](BoundlessCollection-v1.0.9-r24-only-dexnav-level-cap.xdelta) | Keep DexNav encounters at least one level below the active cap. | `ca7a502ad320569b4a14ae7399aa54a690476dee6deafd4c1dd0951935fea29b` |
| [Speed](BoundlessCollection-v1.0.9-r24-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `f74d1813b8a609a55d78dd8f9a8026236b694586953c782af97aafbcb0481dba` |
| [Shiny Sparkle](BoundlessCollection-v1.0.9-r24-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `1df8c4ba1b00dbbcf78d8faa6351cefec1df5abeae7079238a7776cd40ac62d7` |
| [DexNav touch](BoundlessCollection-v1.0.9-r24-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `5e8d0c3df9bbf5d6cd41c3c20bfa89762d3f0f50a0b5cd57126e828a725466c0` |
| [DexNav shiny bonuses](BoundlessCollection-v1.0.9-r24-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `245671fa95c79c1eca01e488d8e3089f7da41051bea1111f51f6b21c99308d83` |
| [HM Relearner](BoundlessCollection-v1.0.9-r24-only-hm-relearner.xdelta) | Replace a known HM through the Move Relearner. | `840ed8b500086376913128757675ee5e95ac4377a43b0b10e30cd5cc05b5720e` |
| [Shiny escape](BoundlessCollection-v1.0.9-r24-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `152f99f57130c803adbc386bf63ae9ad88c578efdb7350bac022111c1633c297` |
| [Shiny hunting](BoundlessCollection-v1.0.9-r24-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `0b068bcf6778c978538754bac64a5ffe315587663c8880b05315b1fe406a0aba` |
| [Level Cap row](BoundlessCollection-v1.0.9-r24-only-level-cap.xdelta) | ON keeps the badge cap. OFF removes it. | `06a64800209945cc29703cfedc9d7d0e3eec82a24b1ddca78808cc17303a4387` |
| [Modern movesets](BoundlessCollection-v1.0.9-r24-only-modern-moves.xdelta) | Modern level-up, egg and trainer moves. | `3f7ffefc2a945f7700c5daee44b76444c01a5044daffdc16392b8cfb3aaa1757` |

Patch SHA-256 files are in [checksums](checksums/). Run `sha256sum -c checksums/SHA256SUMS` from this version folder. See the [release records](release-records/) for each patch's base and output ROM hashes.

All twelve packages passed structural validation and byte-identical xdelta round trips; 128 unit tests pass. The fix was checked in melonDS with a real save: Flygon learned Dragon Dance over Screech from the Party menu Move Relearner, and the Summary screen opened normally.
