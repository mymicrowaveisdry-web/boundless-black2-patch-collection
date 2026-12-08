# Boundless Black 2 v1.0.9 Collection r23

Source commit `95e4cafced6ed79ad696ffa23146d8af7598539b`.
Apply one patch to the exact unmodified Boundless v1.0.9 ROM with SHA-256 `842e8504399baa7b73114fe6d5653d5235f4564ff76d8c04ce0439b61767cc6b`.

New: with the Battle Info row on, the Poké Balls page of the battle bag shows each ball's chance to catch the wild Pokémon right now, as a small percentage on its button, after its count. It uses the game's own capture check (HP, dark grass, catch rate, ball bonus including Quick and Timer Ball turns, status, Entralink power and critical captures) and does not use the battle's random numbers. Nothing is shown in trainer battles or when a ball can't be thrown.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [All in one](BoundlessCollection-v1.0.9-r23-all-in-one.xdelta) | All eleven released feature groups. | `fd231c213c25c1be75b6503938f1ea26e8c62a817bd304684805cf3d317355be` |
| [Battle info](BoundlessCollection-v1.0.9-r23-only-type-icons.xdelta) | Battle Info row: battlers' types beside their HP boxes (Skeli's CFRU icons), move effectiveness badges and catch odds in the bag. | `fe5705c7452d0d143b651877063c1a320188671fa211fe9916fac0332455d539` |
| [DexNav level cap](BoundlessCollection-v1.0.9-r23-only-dexnav-level-cap.xdelta) | Keep DexNav encounters at least one level below the active cap. | `5e0bca258635a2ffe266767f45b0b101c1a115fa11cf6a3b4bdbdfb138ce5551` |
| [Speed](BoundlessCollection-v1.0.9-r23-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `7c1540ff6c4d3f0fca62422c98ea939d0a5aeeefc10e3fe92d4080a4e88c060b` |
| [Shiny Sparkle](BoundlessCollection-v1.0.9-r23-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `2eea2dd6f2b9b65fb2148c82cc1b6979073a348a56ffe20e930affd979773265` |
| [DexNav touch](BoundlessCollection-v1.0.9-r23-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `cd9087a99984d66b638b04f94932a9cf72815c97554aa11d67922db680e5a615` |
| [DexNav shiny bonuses](BoundlessCollection-v1.0.9-r23-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `0b929304373fb99b3b544d35d09c2927bfecc9e150d319ef8f1facfed031fda8` |
| [HM Relearner](BoundlessCollection-v1.0.9-r23-only-hm-relearner.xdelta) | Replace a known HM through the Move Relearner. | `9a2835263c33144353b7c8dc5e17944a3231991c1dfac5d3c772727b33ba07dd` |
| [Shiny escape](BoundlessCollection-v1.0.9-r23-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `264beeec94c32e751118b68fcb4c7a8c8da45b5273277b0d1311aad441983ec8` |
| [Shiny hunting](BoundlessCollection-v1.0.9-r23-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `4ecc09a0ce28aa9df1ee94008b574f5709580fd2792a1942d9103f911ab806f9` |
| [Level Cap row](BoundlessCollection-v1.0.9-r23-only-level-cap.xdelta) | ON keeps the badge cap. OFF removes it. | `039bb90ef68e2e4673ca3c0afba29fd39265eacc795deddd9d9cfb35f6f44c48` |
| [Modern movesets](BoundlessCollection-v1.0.9-r23-only-modern-moves.xdelta) | Modern level-up, egg and trainer moves. | `3f7ffefc2a945f7700c5daee44b76444c01a5044daffdc16392b8cfb3aaa1757` |

Patch SHA-256 files are in [checksums](checksums/). Run `sha256sum -c checksums/SHA256SUMS` from this version folder. See the [release records](release-records/) for each patch's base and output ROM hashes.

All twelve packages passed structural validation and byte-identical xdelta round trips; 130 unit tests pass. The catch odds were checked in melonDS in wild battles (Poké Ball 44%, Premier Ball 44%, Great Ball 59% against full-HP catch-rate-255 Pokémon). This r23 replaces the first r23 build, which drew the percentages on the buttons' top frame where they were partly hidden.
