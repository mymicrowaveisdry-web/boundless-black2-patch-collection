# Boundless Black 2 v1.1.0 Collection r30

Source commit `f5968a2c340d3ec23bf5d25bee8fb57f92dbda0c`.
Apply one patch to the exact unmodified Boundless v1.1.0 ROM with SHA-256 `de9de7d5d0bb6acd1e6fd7275b88ee84957cb1e9b2f87acb7f5b4c5813864949`.

New: Fly to landmarks (`-only-fly-landmarks`) and the Poké Ball changer (`-only-ball-changer`), both also in `-all-in-one`. Every package also includes the memory update: the patch engine has 8 KB more room. It adds no feature by itself and is not a separate patch. Otherwise the same features as r29.1.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [All in one](BoundlessCollection-v1.1.0-r30-all-in-one.xdelta) | All fourteen released feature groups, including the Nuzlocke Challenge (only active if chosen at New Game). | `dc55ce4b1f776ec50f2d6abcaa1efbddd3ae1dae5f2d0a0e5aac7da331470390` |
| [Fly to landmarks](BoundlessCollection-v1.1.0-r30-only-fly-landmarks.xdelta) | Fifteen landmarks outside cities can be chosen on the Fly map after a visit to their outer area. Places visited before this patch must be visited once more. | `a38811df353af68fac1270f5116ab05561e36faeb3e9c67dc044bdb8f51ddc38` |
| [Poké Ball changer](BoundlessCollection-v1.1.0-r30-only-ball-changer.xdelta) | Mom in Aspertia City can move a party Pokémon to another Poké Ball from the Bag. Uses up the new ball; the old one is not returned. Eggs are refused. | `82455e3995caf07b37004180a07a867aca59303dc855526109d1471bf4393f38` |
| [C-Gear counter](BoundlessCollection-v1.1.0-r30-only-cgear-counter.xdelta) | While the C-Gear is off, tapping its middle adds 1, the +10 button adds 10 (up to 9999) and the battery circle resets to 0. Kept for the game session, never saved. | `edf6bfa46c62a99c4201830acbb8c51c03fe2d111d8f9d9b00dc4f7ce1bb6d43` |
| [Static re-roll](BoundlessCollection-v1.1.0-r30-only-static-reroll.xdelta) | Running from a static encounter asks "Meet the Pokémon again?"; Yes fades back to the field and A starts it again with a new shiny roll, No runs away. | `81dad7f3ba465e15b22bab432bbf107235748c913e41ee39feaa90d828cf41f0` |
| [Nuzlocke Challenge](BoundlessCollection-v1.1.0-r30-only-nuzlocke.xdelta) | Nuzlocke Challenge chosen at New Game: first encounter per area, fainted means dead, forced nicknames, optional Dupes, Shiny, gifts/statics/DexNav and Set style rules, run-over screen. | `1500ac3b24c1b875e1e0e9c6c06046cdded0057e15499f0e101ee4de93c6a9eb` |
| [Battle info](BoundlessCollection-v1.1.0-r30-only-type-icons.xdelta) | Battle Info row: battlers' types beside their HP boxes (Skeli's CFRU icons), move effectiveness badges and catch odds in the bag. | `d3c27b089e5bcfd1da3950ddfa8a7d770906d41c9f9890d2b7cf25f671d04690` |
| [DexNav level cap](BoundlessCollection-v1.1.0-r30-only-dexnav-level-cap.xdelta) | Keep DexNav encounters at least one level below the active cap. | `0d00ca4c43a282bdc737b58295a8b97fe4d7aa2c7c4a2f47a4a7036b6c82ebe0` |
| [Speed](BoundlessCollection-v1.1.0-r30-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `0f30218e85f68ff5cc6d3e67eaf60dbc73088a700da468dffa85d4509c235020` |
| [Shiny Sparkle](BoundlessCollection-v1.1.0-r30-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `0e352b3a89e533c5f1b0b512411df0db46d1d57bf54ac119b4fc3cfbfa1cfa51` |
| [DexNav touch](BoundlessCollection-v1.1.0-r30-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `d094b9ed22de238e4630290e1f9a600078aad39531e6b0f82d152f44b9b4eb47` |
| [DexNav shiny bonuses](BoundlessCollection-v1.1.0-r30-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `c9e616ea451dd1266e959fd24d605ba6f65a3bba8c0fc46363e8ba87c9781541` |
| [Shiny escape](BoundlessCollection-v1.1.0-r30-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `ab836a9e43c88931d5cce01012089f25bff44cbe17168eb3458e2e25d8dc5876` |
| [Shiny hunting](BoundlessCollection-v1.1.0-r30-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `95f052e9b9853833fe7d52c35f7d56ab6b7d0066fd032c947ba00a71b696182c` |
| [Level Cap row](BoundlessCollection-v1.1.0-r30-only-level-cap.xdelta) | ON keeps the badge cap. OFF removes it. | `2cb4ec98d143bd3ca9fb54068a330be605968b614b5d55c81bf98d07b26e6624` |

All fifteen packages passed structural validation and byte-identical xdelta round trips; 139 unit tests pass. The new features were checked in melonDS on the all-in-one. Not checked in game: the single packages, the new features with the Nuzlocke Challenge on, changing every kind of ball, DraStic and real hardware.
