# Changelog

Every published release of the Boundless Black 2 Extra Collection, newest first. Each release lists the Boundless version its patches apply to. Older versions are in [the archive](archive/).

- **r30.1 (v1.1.0):** Fixes for r30, whose patches this replaces. Same features; please update if you use r30.
  - **Floor tiles at 3X and 5X** (`-only-speed` and `-all-in-one`): r30 skipped some tiles you stepped on while the overworld ran at 3X or 5X, so floor switches, story scenes and other step events could fail to start, anywhere in the game. They all work again.
  - **Opelucid Gym at 3X and 5X** (`-only-speed` and `-all-in-one`): the dragon statue moved faster than the player, who ended up off its head. They now move together. Scripted scenes in this gym run at 2X. If the statue looks out of place, leave the gym and come back.
  - **Shiny odds with Shiny Sparkle on** (`-only-shiny-sparkle`, `-only-shiny-hunt` and `-all-in-one`): in r30, shaking grass, dust clouds and DexNav searches whose own shiny roll missed had about half the normal shiny chance. They have the normal chance again (about 1 in 512 per roll). Other encounters and the static re-roll were not affected.
- **r30 (v1.1.0):** Two new features and a memory update. Otherwise the same features as r29.1, whose patches this replaces.
  - **Fly to landmarks** (`-only-fly-landmarks` and `-all-in-one`): 15 places outside cities can be chosen on the Fly map once you have visited them: Floccesy Ranch, Virbank Complex, Pinwheel Forest, Lostlorn Forest, Desert Resort, Dreamyard, Chargestone Cave, Twist Mountain, Dragonspiral Tower, Moor of Icirrus, Reversal Mountain, Giant Chasm, Abundant Shrine, Anville Town and P2 Laboratory. Only the outer area counts as a visit, and places you visited before this patch must be visited once more.
  - **Poké Ball changer** (`-only-ball-changer` and `-all-in-one`): after her usual lines, Mom in Aspertia City offers to move a party Pokémon to another Poké Ball from your Bag. Each change uses up the new ball, and you don't get the old one back. Eggs can't be changed.
  - **Memory update** (every patch): gives the patches 8 KB more room in the game, which these features need in `-all-in-one`. It changes nothing you can see and is not a separate patch.
- **r29.1 (v1.1.0):** Update to the C-Gear counter (`-only-cgear-counter` and `-all-in-one`). The digits are twice as big, and a small +10 button under them adds 10 per tap. Tapping elsewhere in the middle still adds 1, up to 9999, and the battery circle still resets it to 0. Otherwise the same features as r29, whose patches this replaces.
- **r29 (v1.1.0):** New C-Gear counter, as its own `-only-cgear-counter` patch and in `-all-in-one`. While the C-Gear is off, tapping the middle of its touch screen counts up to 9999 and tapping the battery circle resets it to 0. The count lasts until you turn the game off and is never saved, so saves stay compatible. The static re-roll changed: after YES to "Meet the Pokémon again?" the game fades back to the field and waits for A before the next battle, so you can count the encounter first. Otherwise the same features as r28.
- **r28 (v1.1.0):** New static re-roll, as its own `-only-static-reroll` patch and in `-all-in-one`. Running from a static encounter (legendaries and other one-time Pokémon) asks "Meet the Pokémon again?". Yes starts the same encounter again with a new shiny roll, so you don't have to soft reset. No runs away as before. Otherwise the same features as r27.
- **r27 (v1.1.0):** Support for Boundless v1.1.0. Modern movesets and HM replacement through the Move Relearner are retired: Boundless v1.1.0 has its own moveset update and its Move Relearner can replace HMs. Their patches for v1.0.8 to v1.0.10 stay in [the archive](archive/). Otherwise the same features as r26. The v1.0.10 patches are now in [the archive](archive/v1.0.10/).
- **r26 (v1.0.10):** Support for Boundless v1.0.10. Same features as r25. The v1.0.9 patches are now in [the archive](archive/v1.0.9/).
- **r25 (v1.0.9):** New [Nuzlocke Challenge](NUZLOCKE.md), as its own `-only-nuzlocke` patch and in `-all-in-one`. It stays off unless you choose it at New Game. Otherwise the same features as r24.
- **r24 (v1.0.9):** Teaching a move from the Party menu Move Relearner to a Pokémon that already knows four moves froze the game on a black screen after "Delete an existing move...?" YES. Fixed in every v1.0.9 package (r19 to r23 were affected). Same features as r23.
- **r23 (v1.0.9):** Battle info shows each ball's catch chance on its button in the battle bag's Poké Balls page, from the game's own capture check. Nothing is shown in trainer battles or when a ball can't be thrown. A rebuild moved the percentage inside the ball buttons.
- **r22 (v1.0.9):** The Type Icons row is renamed Battle Info. While you choose a move, each damaging move gets a badge with its effectiveness against each foe (x4 or x2 green, x1/2 or x1/4 dark red, x0 gray).
- **r21 (v1.0.9):** New Type Icons row (default OFF): each battler's types beside its HP box while you choose an action, move or target, like Pokémon Unbound. Icons by Skeli (CFRU).
- **r20 (v1.0.9):** New DexNav level cap: DexNav encounters stay at least one level below the active level cap. Applies automatically.
- **r19 (v1.0.9):** Support for Boundless v1.0.9 with the r18 features.
- **r18 (v1.0.8):** New Level Cap row (default ON). ON keeps Boundless's badge level cap. OFF lets Pokémon gain EXP past it and makes Rare Candy work again. Obedience still follows the badges.
- **r17 (v1.0.8):** With Shiny Odds on, pressing R during a DexNav search shows the odds beside the Pokémon's name.
- **r16 (v1.0.8):** New [Modern movesets](archive/MODERN-MOVESETS.md) patch: Gen 9 level-up and egg moves, trainer moves updated to match. Data from Pokémon Showdown.
- **r15 (v1.0.8):** New shiny hunting patch: a sound when a shiny spot sparkles, and an optional DexNav line with the chain and shiny odds.
- **r14 (v1.0.6, v1.0.8):** New: ask before running from a wild shiny. First release for Boundless v1.0.8.
- **r13 (v1.0.6):** New DexNav Shiny row (DEFAULT or ORAS bonuses) and replacing HMs through the Move Relearner. r10 to r12 were not published.
- **r09 (v1.0.4, v1.0.6):** DexNav touchscreen support and Shiny Charm odds. First release for Boundless v1.0.6, with an all-in-one patch and one patch per feature.
- **r08 (v1.0.4):** The Shiny Sparkle also shows on natural shaking grass and dust clouds.
- **r07 (v1.0.4):** New Shiny Sparkle: DexNav grass sparkles when its Pokémon is shiny.
- **r06 (v1.0.1, v1.0.4):** Speed Level 2X/3X/5X for the overworld and battle animations. First release for Boundless v1.0.4.
- **r05 (v1.0.1):** Faster battle animations.
- **r04 (v1.0.1):** Faster overworld.
- **r03 (v1.0.1):** Fixed the Enhanced Speed row's bar in Options.
- **r02 (v1.0.1):** The speed settings moved into the Options menu as their own rows.
- **r01 (v1.0.1):** First release: instant text, instant HP and EXP bars, with an on/off switch.
