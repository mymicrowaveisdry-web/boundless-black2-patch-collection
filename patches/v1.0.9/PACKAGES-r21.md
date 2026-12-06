# Boundless Black 2 v1.0.9 Collection r21

Source commit `12cede86d7df06ca779e10e9203926c4b72075c5`.
Apply one patch to the exact unmodified Boundless v1.0.9 ROM with SHA-256 `842e8504399baa7b73114fe6d5653d5235f4564ff76d8c04ce0439b61767cc6b`.

New: the Options row Type Icons (default OFF) shows each battler's current types beside its HP box while you choose an action, move or target, as in Pokémon Unbound. Two types stack vertically. The icons are Skeli's type icons from the Complete Fire Red Upgrade (https://github.com/Skeli789/Complete-Fire-Red-Upgrade), used with credit.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [All in one](BoundlessCollection-v1.0.9-r21-all-in-one.xdelta) | All eleven released feature groups. | `5572dfdd0f217f756756914861c76ecc13b61842ead843d4e268e982b8d5fd64` |
| [Type icons](BoundlessCollection-v1.0.9-r21-only-type-icons.xdelta) | Type Icons row: battlers' types beside their HP boxes while choosing, with Skeli's CFRU icons. | `7e4a493662b46611f2bbe8bc709a2408d199049f9530e12f48cc65f2ee47d172` |
| [DexNav level cap](BoundlessCollection-v1.0.9-r21-only-dexnav-level-cap.xdelta) | Keep DexNav encounters at least one level below the active cap. | `5e0bca258635a2ffe266767f45b0b101c1a115fa11cf6a3b4bdbdfb138ce5551` |
| [Speed](BoundlessCollection-v1.0.9-r21-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `01ebac36d7009dd3622f095137a9b20602469b276c5e7527cefab8c2c7562fb9` |
| [Shiny Sparkle](BoundlessCollection-v1.0.9-r21-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `94830d5f66c367d2bee27d8f3869f24f712ec6c01289dc2f0bfb618ed68e3a9d` |
| [DexNav touch](BoundlessCollection-v1.0.9-r21-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `cd9087a99984d66b638b04f94932a9cf72815c97554aa11d67922db680e5a615` |
| [DexNav shiny bonuses](BoundlessCollection-v1.0.9-r21-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `d853ed5d14e9d4122445de067fdc332334de895b6c983a3350722b8765ae4a42` |
| [HM Relearner](BoundlessCollection-v1.0.9-r21-only-hm-relearner.xdelta) | Replace a known HM through the Move Relearner. | `9a2835263c33144353b7c8dc5e17944a3231991c1dfac5d3c772727b33ba07dd` |
| [Shiny escape](BoundlessCollection-v1.0.9-r21-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `264beeec94c32e751118b68fcb4c7a8c8da45b5273277b0d1311aad441983ec8` |
| [Shiny hunting](BoundlessCollection-v1.0.9-r21-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `d5fc219fa160c71a4bc2e24cdccf30a284c7f501154a938c268d2a05b8e51809` |
| [Level Cap row](BoundlessCollection-v1.0.9-r21-only-level-cap.xdelta) | ON keeps the badge cap. OFF removes it. | `3fdbc86f50e6ed71b9d6478b750e09ead10a5a1c2732765c0b7796a10b83d44c` |
| [Modern movesets](BoundlessCollection-v1.0.9-r21-only-modern-moves.xdelta) | Modern level-up, egg and trainer moves. | `3f7ffefc2a945f7700c5daee44b76444c01a5044daffdc16392b8cfb3aaa1757` |

Patch SHA-256 files are in [checksums](checksums/). Run `sha256sum -c checksums/SHA256SUMS` from this version folder. See the [release records](release-records/) for each patch's base and output ROM hashes.

All twelve packages passed structural validation and byte-identical xdelta round trips; 129 unit tests pass. Type Icons was checked in melonDS in wild single battles. Double and triple battles are not yet checked.
