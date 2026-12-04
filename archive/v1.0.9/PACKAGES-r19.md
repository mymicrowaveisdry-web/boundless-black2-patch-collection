# Boundless Black 2 v1.0.9 Collection r19

Source commit `97489aec90c08ba731713b076c07a63a8c87f728`.
Apply one patch to the exact unmodified Boundless v1.0.9 ROM with SHA-256 `842e8504399baa7b73114fe6d5653d5235f4564ff76d8c04ce0439b61767cc6b`.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [all-in-one](BoundlessCollection-v1.0.9-r19-all-in-one.xdelta) | All nine released feature groups. | `e2c85bdb3a962281a3145d70613e5479ed9d9510cc8a76a0346c8dd4f556dfe1` |
| [only-speed](BoundlessCollection-v1.0.9-r19-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `b82d9a2441cf0bc4f61fa12eb317e2d7fd07775a4a9ed953c982a2b08b3cedc9` |
| [only-shiny-sparkle](BoundlessCollection-v1.0.9-r19-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `4766ed0ad7a1401eae0509ebbee6891d69a5daa57dd5ea95bfb1e62cdcd18241` |
| [only-dexnav-touch](BoundlessCollection-v1.0.9-r19-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `d54c083b2753e22ae872a703caac866ebc87ce96d95027c128e9290989fcdc1b` |
| [only-dexnav-odds](BoundlessCollection-v1.0.9-r19-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `8ed8955854ed13588546165b1521387e7deb55a0d5313b41e9d9c0f47c217a1c` |
| [only-hm-relearner](BoundlessCollection-v1.0.9-r19-only-hm-relearner.xdelta) | Replace a known HM through the Move Relearner. | `26787ce9dc5b3b2a4c42694607525e262a13c18656d4cfc60901ca2d132ddfc6` |
| [only-shiny-escape](BoundlessCollection-v1.0.9-r19-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `88552b474c18b9b7e0ccbb0018b0fb6c12b4be99be7919b65589337809d5a799` |
| [only-shiny-hunt](BoundlessCollection-v1.0.9-r19-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `6160d87e28e15f5b933829f12b718c4f40d2a113613efa87cd425953c4e5d361` |
| [only-level-cap](BoundlessCollection-v1.0.9-r19-only-level-cap.xdelta) | Level Cap in Options. ON keeps the badge cap. OFF removes it. | `711c4e4c32ff5dc178ca9bea671eee701c55fe44f4f9da09972521ac821da465` |
| [only-modern-moves](BoundlessCollection-v1.0.9-r19-only-modern-moves.xdelta) | Modern level-up, egg and trainer moves. | `3f7ffefc2a945f7700c5daee44b76444c01a5044daffdc16392b8cfb3aaa1757` |

Patch SHA-256 files are in [checksums](checksums/). To verify the full set, run `sha256sum -c checksums/SHA256SUMS` from this version folder.

All ten packages passed structural validation and byte-identical xdelta round trips.
The all-in-one build reproduced byte for byte. In melonDS 1.1 (DS mode), it reached the title, loaded a copy of a v1.0.8 save into Floccesy Ranch, and opened and scrolled Options through Level Cap. Full gameplay regression is pending.
