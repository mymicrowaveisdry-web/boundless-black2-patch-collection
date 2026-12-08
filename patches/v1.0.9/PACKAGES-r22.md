# Boundless Black 2 v1.0.9 Collection r22

Source commit `16ef82d58c78405703118770207331af21f0337f`.
Apply one patch to the exact unmodified Boundless v1.0.9 ROM with SHA-256 `842e8504399baa7b73114fe6d5653d5235f4564ff76d8c04ce0439b61767cc6b`.

New: the Type Icons row is now called Battle Info. While you choose a move it also puts a small badge on each damaging move button showing its type effectiveness against each foe: x4 or x2 on green, x1/2 or x1/4 on dark red, x0 on gray. Neutral (x1) and status moves get no badge. Boundless's Fairy type chart is used. In double and triple battles each move shows one badge per foe, top to bottom in the order of the foes' HP boxes.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [All in one](BoundlessCollection-v1.0.9-r22-all-in-one.xdelta) | All eleven released feature groups. | `daaa56e0b6a783ae0c49bf8963e8fbd188ac24540b72438d55bf0d6881bd4e84` |
| [Battle info](BoundlessCollection-v1.0.9-r22-only-type-icons.xdelta) | Battle Info row: battlers' types beside their HP boxes (Skeli's CFRU icons) and move effectiveness badges. | `d5a986ca201da40e2a892d887c3622a8de9c83037106172c955217272f523a02` |
| [DexNav level cap](BoundlessCollection-v1.0.9-r22-only-dexnav-level-cap.xdelta) | Keep DexNav encounters at least one level below the active cap. | `5e0bca258635a2ffe266767f45b0b101c1a115fa11cf6a3b4bdbdfb138ce5551` |
| [Speed](BoundlessCollection-v1.0.9-r22-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `357729b9b3c9cda0057e03b8c7798cc95ad3c25a8ccee90bd5aa830afe99c30f` |
| [Shiny Sparkle](BoundlessCollection-v1.0.9-r22-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `fa8045451f8606b6f74a2fd040d1949db3aa302fb7a7e961e8f3c3dc1fcacb2f` |
| [DexNav touch](BoundlessCollection-v1.0.9-r22-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `cd9087a99984d66b638b04f94932a9cf72815c97554aa11d67922db680e5a615` |
| [DexNav shiny bonuses](BoundlessCollection-v1.0.9-r22-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `e7ea9abe9d49441a1e801128bf6edeea33f3211c0984e7ffcb414cc333e9bc7c` |
| [HM Relearner](BoundlessCollection-v1.0.9-r22-only-hm-relearner.xdelta) | Replace a known HM through the Move Relearner. | `9a2835263c33144353b7c8dc5e17944a3231991c1dfac5d3c772727b33ba07dd` |
| [Shiny escape](BoundlessCollection-v1.0.9-r22-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `264beeec94c32e751118b68fcb4c7a8c8da45b5273277b0d1311aad441983ec8` |
| [Shiny hunting](BoundlessCollection-v1.0.9-r22-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `a15f541ff8b4891cebf6db7f920c154b58686b226d1ffe70ea28373831ab78ef` |
| [Level Cap row](BoundlessCollection-v1.0.9-r22-only-level-cap.xdelta) | ON keeps the badge cap. OFF removes it. | `2fb777e5d74d810e83fcf80f16de1c3b506ea146c4e4176d740af5f9e71b1649` |
| [Modern movesets](BoundlessCollection-v1.0.9-r22-only-modern-moves.xdelta) | Modern level-up, egg and trainer moves. | `3f7ffefc2a945f7700c5daee44b76444c01a5044daffdc16392b8cfb3aaa1757` |

Patch SHA-256 files are in [checksums](checksums/). Run `sha256sum -c checksums/SHA256SUMS` from this version folder. See the [release records](release-records/) for each patch's base and output ROM hashes.

All twelve packages passed structural validation and byte-identical xdelta round trips; 129 unit tests pass. The effectiveness badges were checked in melonDS in wild single battles (x2, x1/2, Fairy, x1 and status moves). Double and triple battles and the x0 badge are not yet checked in game.
