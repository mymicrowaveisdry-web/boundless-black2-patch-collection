# Boundless Black 2 v1.1.0 Collection r27

Source commit `ae1892c14cea4be5b53b0af40f98e3b9a5c202dc`.
Apply one patch to the exact unmodified Boundless v1.1.0 ROM with SHA-256 `de9de7d5d0bb6acd1e6fd7275b88ee84957cb1e9b2f87acb7f5b4c5813864949`.

New: support for Boundless v1.1.0. Retired: HM Relearner and Modern movesets, because Boundless v1.1.0 lets its Move Relearner replace HMs and ships its own moveset update; their older patches stay in the archive. Otherwise the same features as v1.0.10 r26.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [All in one](BoundlessCollection-v1.1.0-r27-all-in-one.xdelta) | All ten released feature groups, including the Nuzlocke Challenge (only active if chosen at New Game). | `5bf89f8f15cd58c67f8ab3eae035ea5184b7cf1789c8c7f1c4c0a5dcb28358d3` |
| [Nuzlocke Challenge](BoundlessCollection-v1.1.0-r27-only-nuzlocke.xdelta) | Nuzlocke Challenge chosen at New Game: first encounter per area, fainted means dead, forced nicknames, optional Dupes, Shiny, gifts/statics/DexNav and Set style rules, run-over screen. | `1634c527a02c6f405bb085517bfae9e1931d72d4c358601c2ff8d6b96afb5f70` |
| [Battle info](BoundlessCollection-v1.1.0-r27-only-type-icons.xdelta) | Battle Info row: battlers' types beside their HP boxes (Skeli's CFRU icons), move effectiveness badges and catch odds in the bag. | `98bf42f2db031c487710040e5b8422611150f69d4d664a4ae63d7c80a5589d1c` |
| [DexNav level cap](BoundlessCollection-v1.1.0-r27-only-dexnav-level-cap.xdelta) | Keep DexNav encounters at least one level below the active cap. | `fa61c6d85816801cd4d52e79412badb0d2dcd735aff25ce835483771700e6067` |
| [Speed](BoundlessCollection-v1.1.0-r27-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `5c1d2ed30d6d031abe6cd607d34bc8744f7e2aa8208c62eac8a648865ccb699b` |
| [Shiny Sparkle](BoundlessCollection-v1.1.0-r27-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `67d39345240f05fd4f53fcdb2c4aa0553281185282c2fee7bc726f2a365a3065` |
| [DexNav touch](BoundlessCollection-v1.1.0-r27-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `518cf6b564b3af36d46451e2fb65337e34e6df79eb1f4c17a05d67768af5ab71` |
| [DexNav shiny bonuses](BoundlessCollection-v1.1.0-r27-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `6a409afd9c1185fe9ae2a508d8efd145d4065cdf939415b923fbed265aaf58d6` |
| [Shiny escape](BoundlessCollection-v1.1.0-r27-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `a53581641dbfac5877f8e9bfb4b5b9f7d892221aff8a8dcb6a14e832909a4d55` |
| [Shiny hunting](BoundlessCollection-v1.1.0-r27-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `720d9c6ea5792a341580089f16c9e5687f55da6e00dc837c21ec456b130e1ff8` |
| [Level Cap row](BoundlessCollection-v1.1.0-r27-only-level-cap.xdelta) | ON keeps the badge cap. OFF removes it. | `fe121d853e74cd46ebe56eb6a26ebb79b674d924b61a6adfe1defd20b6a9525b` |

All eleven packages passed structural validation and byte-identical xdelta round trips; 133 unit tests pass. Not yet run in game on v1.1.0.
