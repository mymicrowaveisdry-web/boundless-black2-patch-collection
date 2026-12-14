# Boundless Black 2 v1.1.0 Collection r29

Source commit `1ee03165985e89c85ac314295f6273606f6a31b9`.
Apply one patch to the exact unmodified Boundless v1.1.0 ROM with SHA-256 `de9de7d5d0bb6acd1e6fd7275b88ee84957cb1e9b2f87acb7f5b4c5813864949`.

New: C-Gear counter (its own package and in the all-in-one). While the C-Gear is off, tapping the middle of its touch screen counts up to 9999 and tapping the battery circle resets to 0; the count lasts the game session and is never saved. Changed: after Yes to "Meet the Pokémon again?" the static re-roll fades back to the field and waits for A before the next battle, so the encounter can be counted first. Otherwise the same features as r28.

| Package | Features | Patched ROM SHA-256 |
| --- | --- | --- |
| [All in one](BoundlessCollection-v1.1.0-r29-all-in-one.xdelta) | All twelve released feature groups, including the Nuzlocke Challenge (only active if chosen at New Game). | `ded673a6c7f4559b30232ca416b1c36fc7907ffd9a188e0962dcc57344d4115c` |
| [C-Gear counter](BoundlessCollection-v1.1.0-r29-only-cgear-counter.xdelta) | While the C-Gear is off, tapping its middle counts up to 9999 and the battery circle resets to 0. Kept for the game session, never saved. | `4679bc8f15c248a06bfd5949813cb8b0aa0b7a56f14534bea46f0b4f51d48863` |
| [Static re-roll](BoundlessCollection-v1.1.0-r29-only-static-reroll.xdelta) | Running from a static encounter asks "Meet the Pokémon again?"; Yes fades back to the field and A starts it again with a new shiny roll, No runs away. | `e6bbfb4a759e8e6d21ebc8cd4bdb357d597d42d5208c2b80638311f23cffb3a6` |
| [Nuzlocke Challenge](BoundlessCollection-v1.1.0-r29-only-nuzlocke.xdelta) | Nuzlocke Challenge chosen at New Game: first encounter per area, fainted means dead, forced nicknames, optional Dupes, Shiny, gifts/statics/DexNav and Set style rules, run-over screen. | `9ea2afdf9ee2668c7e7cedd63e46af3e3186bc65c2ea7d4c33de0ed3f6f8702d` |
| [Battle info](BoundlessCollection-v1.1.0-r29-only-type-icons.xdelta) | Battle Info row: battlers' types beside their HP boxes (Skeli's CFRU icons), move effectiveness badges and catch odds in the bag. | `45e4807039706ef0a515588ffe1fd89910d06c735ae94572367a60a2c7e71a04` |
| [DexNav level cap](BoundlessCollection-v1.1.0-r29-only-dexnav-level-cap.xdelta) | Keep DexNav encounters at least one level below the active cap. | `dc3fe30cb6487fd793580f3f40eb8462ff88c60bad45b1fdf6b900902d023bf7` |
| [Speed](BoundlessCollection-v1.1.0-r29-only-speed.xdelta) | Instant text and bars, faster overworld and battle animations. | `caff93b83e89911d2294f0461342004433ee8104c869b1315ce0100d725abfc7` |
| [Shiny Sparkle](BoundlessCollection-v1.1.0-r29-only-shiny-sparkle.xdelta) | Sparkle on shiny encounter spots. | `baf142161811252811815c69aa51b5ffb8e8ddb381c8dea41fc21c5120a709ce` |
| [DexNav touch](BoundlessCollection-v1.1.0-r29-only-dexnav-touch.xdelta) | DexNav touchscreen selection. | `03680bad0cbd864b3e07dde2bab45ff33d978421187b9777c8daaea364a26e91` |
| [DexNav shiny bonuses](BoundlessCollection-v1.1.0-r29-only-dexnav-odds.xdelta) | DexNav Shiny option for the ORAS bonuses. | `8065de82527d270174eeb5823782cd6e9341c6a13c5ccacaa251253a5729f9f7` |
| [Shiny escape](BoundlessCollection-v1.1.0-r29-only-shiny-escape.xdelta) | Confirm before running from a wild shiny. | `f929a407a0566b4678cd7de86f38acf62e02610cdba0c2722bc6bd01af5eed43` |
| [Shiny hunting](BoundlessCollection-v1.1.0-r29-only-shiny-hunt.xdelta) | Sparkle sound and the shiny odds line on both DexNav screens, including Shiny Sparkle. | `a0ea9ac61bcf0a6ea3c5ae25b680d84c35028953994a4fc309644ebb07469c95` |
| [Level Cap row](BoundlessCollection-v1.1.0-r29-only-level-cap.xdelta) | ON keeps the badge cap. OFF removes it. | `e34f386ae4d10b00622375a11f2a3b564baa9a5c7eca1a230cc78d57e9db5c1d` |

All thirteen packages passed structural validation and byte-identical xdelta round trips; 135 unit tests pass. The counter and the re-roll wait were checked in game on the all-in-one.
