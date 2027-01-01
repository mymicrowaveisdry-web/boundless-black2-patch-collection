# Boundless Black 2 Extra Collection

> [!IMPORTANT]
> I made these patches for my own use and they've had limited testing. Only the Nuzlocke patch may still get active testing. Please don't expect me to troubleshoot or fix issues with your ROM or save files.

Extras for Pokémon Boundless Black 2:

- Speed: instant text and bars, 2X/3X/5X
- Shiny Sparkle
- DexNav touchscreen support
- DexNav Shiny option: DEFAULT or ORAS odds
- Ask before running from a wild shiny
- Static re-roll (v1.1.0 and later): running from a static encounter asks "Meet the Pokémon again?". YES returns to the field and A starts it again with a new shiny roll, no soft reset needed. Until you press A you cannot walk or use the menu; only the C-Gear counter works. To leave, press A, run again and answer NO.
- C-Gear counter (v1.1.0 and later): while the C-Gear is off, tap the middle of its screen to add 1 or the +10 button to add 10 (up to 9999), and the battery circle to reset. Kept until you turn the game off, never saved.
- Fly to landmarks (v1.1.0 and later): 15 places outside cities, such as Floccesy Ranch and Giant Chasm, can be chosen on the Fly map once you've visited their outer area. Places visited before the patch need one new visit.
- Poké Ball changer (v1.1.0 and later): Mom in Aspertia City can move a party Pokémon to another Poké Ball from your Bag. Each change uses up the new ball, and you don't get the old one back.
- Organize Boxes (v1.1.0 and later): the PC menu becomes Organize Boxes, Battle Box and No thanks. Your party shows beside the box, so you move Pokémon in one place. SELECT switches to groups, held items and the Pokémon menu. B leaves the PC.
- Faster saving (v1.1.0 and later): only the save data that changed is written, so saving takes about a third less time. Saves stay compatible.
- Battle music by Teezgo (v1.1.0 and later, in the all-in-one patch): legendary Pokémon, rivals, Gym Leaders and PWT opponents get battle music from their own games. This is [Teezgo's original OST Patch](https://teezgo.github.io/Boundless-Black-2-OST-Patch-Trainers-Legendary/) combined with every feature above and below. **For proper stability, use Teezgo's original.** Use one or the other: the original needs an unpatched Boundless ROM. The combined patch has only been checked in a few battles in an emulator.
- Battle transitions by Teezgo (v1.1.0 and later): legendary Pokémon, Ultra Beasts, rivals, Gym Leaders, Champions and villain teams get their own animation before the battle, also at the PWT. This is [Teezgo's original Transitions Patch](https://teezgo.github.io/Boundless-Black-2-Transitions-Patch/) V38. Teezgo's page always has the newest version, but it may refuse a ROM that already has these patches.
- Shiny hunting: a sound when a shiny spot sparkles, and an optional DexNav line with the chain and shiny odds, also on the R search panel (v1.0.8 and later)
- Level cap toggle in Options: ON keeps Boundless's badge cap, OFF removes it (v1.0.8 and later)
- DexNav level cap (v1.0.9 and later): DexNav encounters stay at or below one level under the active cap. Applies automatically.
- Battle info (v1.0.9 and later): an Options row that shows each Pokémon's types beside its HP bar while you choose a move, like Unbound, marks each move's effectiveness against each foe (x2, x1/2, x0), and shows each ball's catch chance in the battle bag, like Radical Red. Icons by Skeli (CFRU).
- [Nuzlocke Challenge](NUZLOCKE.md) (v1.0.9 and later): chosen at New Game. Catch only the first Pokémon in each area, fainted Pokémon stay dead (gray panel, Release only), forced nicknames, and optional Dupes, Shiny, gifts/statics/DexNav and Set style rules. Off unless you say YES at New Game.

**Retired in r27:** [Modern movesets](archive/MODERN-MOVESETS.md) and replacing HMs through the Move Relearner. Boundless v1.1.0 has its own moveset update and its Move Relearner can replace HMs. Their patches for v1.0.8 to v1.0.10 are only in [the archive](archive/).

**ORAS shiny rates:** ORAS keeps Boundless's DexNav roll and adds Omega Ruby/Alpha Sapphire checks: Search Level, Charm, 4% boost, every 5th, 50th, 100th.

**v1.0.8 and later shiny odds:** Boundless rerolls wild Pokémon up to 16 times for a shiny, so wild shinies are more common than in v1.0.6. Shiny Sparkle uses the same roll.

**Current:** Boundless v1.1.0, r33. See the [package list and base hash](patches/v1.1.0/PACKAGES-r33.md).

Use `-all-in-one` for every feature, including the battle music and transitions, or one `-only-` patch for a single feature. Apply it with xdelta to the exact Boundless ROM in `BASE_SHA256`. Back up your save first. Older versions are in [the archive](archive/).

## Changes

- **r33:** New battle transitions by [Teezgo](https://teezgo.github.io/Boundless-Black-2-Transitions-Patch/) for legendaries and key trainers (`-only-battle-transitions`). Fixes black VS backgrounds at 2X to 5X (`-only-speed`).
- **r32:** The all-in-one patch (`-all-in-one-ost-music`) now includes battle music by [Teezgo](https://teezgo.github.io/Boundless-Black-2-OST-Patch-Trainers-Legendary/). For proper stability, use Teezgo's original. Other patches are unchanged.
- **r31:** New Organize Boxes: one PC entry with your party beside the box (`-only-organize-boxes`). Faster saving: about a third less time (`-only-fast-save`). Saves stay compatible.

See the [full changelog](CHANGELOG.md) for every release.

## Credits

- Pokémon Boundless Black 2: magickappy, the creator of the ROM hack these patches are made for.
- Battle music: Teezgo, who made the original [Boundless Black 2 OST Patch](https://teezgo.github.io/Boundless-Black-2-OST-Patch-Trainers-Legendary/) ([GitHub](https://github.com/Teezgo/Boundless-Black-2-OST-Patch-Trainers-Legendary)).
- Battle transitions: Teezgo, who made the original [Boundless Black 2 Transitions Patch](https://teezgo.github.io/Boundless-Black-2-Transitions-Patch/) ([GitHub](https://github.com/Teezgo/Boundless-Black-2-Transitions-Patch)).
- Type icons: Skeli, from the [Complete Fire Red Upgrade](https://github.com/Skeli789/Complete-Fire-Red-Upgrade).
- Modern movesets data (archived patches): Pokémon Showdown (MIT).
