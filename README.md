# Boundless Black 2 Extra Collection

> [!IMPORTANT]
> I made these patches for my own use and they've had limited testing. Only the Nuzlocke patch may still get active testing. Please don't expect me to troubleshoot or fix issues with your ROM or save files.

Extras for Pokémon Boundless Black 2:

- Speed: instant text and bars, 2X/3X/5X
- Shiny Sparkle
- DexNav touchscreen support
- DexNav Shiny option: DEFAULT or ORAS odds
- Replace HMs through the Move Relearner
- Ask before running from a wild shiny
- Shiny hunting: a sound when a shiny spot sparkles, and an optional DexNav line with the chain and shiny odds, also on the R search panel (v1.0.8 and later)
- Level cap toggle in Options: ON keeps Boundless's badge cap, OFF removes it (v1.0.8 and later)
- DexNav level cap (v1.0.9 and later): DexNav encounters stay at or below one level under the active cap. Applies automatically.
- Battle info (v1.0.9 and later): an Options row that shows each Pokémon's types beside its HP bar while you choose a move, like Unbound, marks each move's effectiveness against each foe (x2, x1/2, x0), and shows each ball's catch chance in the battle bag, like Radical Red. Icons by Skeli (CFRU).
- [Modern movesets](MODERN-MOVESETS.md): Gen 9 level-up and egg moves, trainer moves updated to match (v1.0.8 and later)
  - **Temporary, untested stopgap.** The move data comes from Pokémon Showdown. This patch will be retired once the Boundless developer releases their own moveset update.
- [Nuzlocke Challenge](NUZLOCKE.md) (v1.0.9 and later): chosen at New Game. Catch only the first Pokémon in each area, fainted Pokémon stay dead (gray panel, Release only), forced nicknames, and optional Dupes, Shiny, gifts/statics/DexNav and Set style rules. Off unless you say YES at New Game.

**ORAS shiny rates:** ORAS keeps Boundless's DexNav roll and adds Omega Ruby/Alpha Sapphire checks: Search Level, Charm, 4% boost, every 5th, 50th, 100th.

**v1.0.8 and later shiny odds:** Boundless rerolls wild Pokémon up to 16 times for a shiny, so wild shinies are more common than in v1.0.6. Shiny Sparkle uses the same roll.

**Current:** Boundless v1.0.10, r26. See the [package list and base hash](patches/v1.0.10/PACKAGES-r26.md).

Use `-all-in-one` for every feature, or one `-only-` patch for a single feature. Apply it with xdelta to the exact Boundless ROM in `BASE_SHA256`. Back up your save first. Older versions are in [the archive](archive/).

## Changes

- **r26:** Support for Boundless v1.0.10. Same features as r25. The v1.0.9 patches are now in [the archive](archive/v1.0.9/).
- **r25:** New [Nuzlocke Challenge](NUZLOCKE.md), as its own `-only-nuzlocke` patch and in `-all-in-one`. It stays off unless you choose it at New Game. Otherwise the same features as r24.
- **r24:** Teaching a move from the Party menu Move Relearner to a Pokémon that already knows four moves froze the game on a black screen after "Delete an existing move...?" YES. Fixed in every v1.0.9 package (r19 to r23 were affected). Same features as r23.

## Credits

- Pokémon Boundless Black 2: magickappy, the creator of the ROM hack these patches are made for.
- Type icons: Skeli, from the [Complete Fire Red Upgrade](https://github.com/Skeli789/Complete-Fire-Red-Upgrade).
- Modern movesets data: Pokémon Showdown (MIT).
