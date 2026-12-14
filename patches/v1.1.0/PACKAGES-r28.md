# Boundless Black 2 v1.1.0 Collection r28

Source commit `88826b5febf173d3999c9c21b84e3fba2bb339ab`.
Apply one patch to the exact unmodified Boundless v1.1.0 ROM with SHA-256 `de9de7d5d0bb6acd1e6fd7275b88ee84957cb1e9b2f87acb7f5b4c5813864949`.

New: static re-roll (its own package and in the all-in-one). Running from a static encounter asks "Meet the Pokémon again?"; Yes starts the same encounter again with a new shiny roll instead of a soft reset, No runs away as before. Otherwise the same features as r27.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [All in one](BoundlessCollection-v1.1.0-r28-all-in-one.xdelta) | All eleven released feature groups, including the Nuzlocke Challenge (only active if chosen at New Game). | `1dc79ab03b80ea14438556724fcfdb14460c494ce5f408ec31ec05bca258a9d5` |
| [Static re-roll](BoundlessCollection-v1.1.0-r28-only-static-reroll.xdelta) | Running from a static encounter asks "Meet the Pokémon again?"; Yes starts it again with a new shiny roll, No runs away. | `a74e2a1cc80ad929f21de3da4d37565f240411c6634672b83563c52aaf555ab3` |
| [Nuzlocke Challenge](BoundlessCollection-v1.1.0-r28-only-nuzlocke.xdelta) | Nuzlocke Challenge chosen at New Game: first encounter per area, fainted means dead, forced nicknames, optional Dupes, Shiny, gifts/statics/DexNav and Set style rules, run-over screen. | `1634c527a02c6f405bb085517bfae9e1931d72d4c358601c2ff8d6b96afb5f70` |
| [Battle info](BoundlessCollection-v1.1.0-r28-only-type-icons.xdelta) | Battle Info row: battlers' types beside their HP boxes (Skeli's CFRU icons), move effectiveness badges and catch odds in the bag. | `98bf42f2db031c487710040e5b8422611150f69d4d664a4ae63d7c80a5589d1c` |
| [DexNav level cap](BoundlessCollection-v1.1.0-r28-only-dexnav-level-cap.xdelta) | Keep DexNav encounters at least one level below the active cap. | `fa61c6d85816801cd4d52e79412badb0d2dcd735aff25ce835483771700e6067` |
| [Speed](BoundlessCollection-v1.1.0-r28-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `5c1d2ed30d6d031abe6cd607d34bc8744f7e2aa8208c62eac8a648865ccb699b` |
| [Shiny Sparkle](BoundlessCollection-v1.1.0-r28-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `67d39345240f05fd4f53fcdb2c4aa0553281185282c2fee7bc726f2a365a3065` |
| [DexNav touch](BoundlessCollection-v1.1.0-r28-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `518cf6b564b3af36d46451e2fb65337e34e6df79eb1f4c17a05d67768af5ab71` |
| [DexNav shiny bonuses](BoundlessCollection-v1.1.0-r28-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `6a409afd9c1185fe9ae2a508d8efd145d4065cdf939415b923fbed265aaf58d6` |
| [Shiny escape](BoundlessCollection-v1.1.0-r28-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `a53581641dbfac5877f8e9bfb4b5b9f7d892221aff8a8dcb6a14e832909a4d55` |
| [Shiny hunting](BoundlessCollection-v1.1.0-r28-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `720d9c6ea5792a341580089f16c9e5687f55da6e00dc837c21ec456b130e1ff8` |
| [Level Cap row](BoundlessCollection-v1.1.0-r28-only-level-cap.xdelta) | ON keeps the badge cap. OFF removes it. | `fe121d853e74cd46ebe56eb6a26ebb79b674d924b61a6adfe1defd20b6a9525b` |

All twelve packages passed structural validation and byte-identical xdelta round trips; 134 unit tests pass. The static re-roll has not been run in game yet.
