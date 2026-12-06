# Boundless Black 2 v1.0.9 Collection r20

Source commit `b497e88aa0d6f9e87dd171733b6be7be92eaf5a2`.
Apply one patch to the exact unmodified Boundless v1.0.9 ROM with SHA-256 `842e8504399baa7b73114fe6d5653d5235f4564ff76d8c04ce0439b61767cc6b`.

DexNav encounters cap their rolled level at the active level cap minus one. For example, with a cap of 34, DexNav can produce Pokémon up to level 33. The clamp is active as soon as you apply the patch. Lower rolls keep their level. When no level cap applies, the game uses its normal roll.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [All in one](BoundlessCollection-v1.0.9-r20-all-in-one.xdelta) | All ten released feature groups. | `f65a5cd98f8934fac419bba7baf798b450051484ed90a3c2e52fb38f293dc990` |
| [DexNav level cap](BoundlessCollection-v1.0.9-r20-only-dexnav-level-cap.xdelta) | Keep DexNav encounters at least one level below the active cap. | `ac8bf1915a8fdbbcf35e0955f9cfbc5603fac6061dd87a508636e0d8b8dba710` |
| [Speed](BoundlessCollection-v1.0.9-r20-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `b82d9a2441cf0bc4f61fa12eb317e2d7fd07775a4a9ed953c982a2b08b3cedc9` |
| [Shiny Sparkle](BoundlessCollection-v1.0.9-r20-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `4766ed0ad7a1401eae0509ebbee6891d69a5daa57dd5ea95bfb1e62cdcd18241` |
| [DexNav touch](BoundlessCollection-v1.0.9-r20-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `d54c083b2753e22ae872a703caac866ebc87ce96d95027c128e9290989fcdc1b` |
| [DexNav shiny bonuses](BoundlessCollection-v1.0.9-r20-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `8ed8955854ed13588546165b1521387e7deb55a0d5313b41e9d9c0f47c217a1c` |
| [HM Relearner](BoundlessCollection-v1.0.9-r20-only-hm-relearner.xdelta) | Replace a known HM through the Move Relearner. | `26787ce9dc5b3b2a4c42694607525e262a13c18656d4cfc60901ca2d132ddfc6` |
| [Shiny escape](BoundlessCollection-v1.0.9-r20-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `88552b474c18b9b7e0ccbb0018b0fb6c12b4be99be7919b65589337809d5a799` |
| [Shiny hunting](BoundlessCollection-v1.0.9-r20-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `6160d87e28e15f5b933829f12b718c4f40d2a113613efa87cd425953c4e5d361` |
| [Level Cap row](BoundlessCollection-v1.0.9-r20-only-level-cap.xdelta) | ON keeps the badge cap. OFF removes it. | `711c4e4c32ff5dc178ca9bea671eee701c55fe44f4f9da09972521ac821da465` |
| [Modern movesets](BoundlessCollection-v1.0.9-r20-only-modern-moves.xdelta) | Modern level-up, egg and trainer moves. | `3f7ffefc2a945f7700c5daee44b76444c01a5044daffdc16392b8cfb3aaa1757` |

Patch SHA-256 files are in [checksums](checksums/). Run `sha256sum -c checksums/SHA256SUMS` from this version folder. See the [release records](release-records/) for each patch's base and output ROM hashes.

All eleven packages passed structural validation and byte-identical xdelta round trips. The nine existing standalone packages rebuilt to their r19 ROM hashes. The owner confirmed the game boots. Further gameplay checks and unit tests are manual.
