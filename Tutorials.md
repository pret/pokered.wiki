This is how tutorials show changes made to files:

```diff
 this is some code
-delete red - lines
+add green + lines
```

There's not too much stuff here right now, but more may be added soon.

Here's all we have so far:
## Contents
- [Assembly programming](#assembly-programming)
- [How to add a new…](#how-to-add-a-new)
- [How to edit the…](#how-to-edit-the)
- [Battle engine changes](#battle-engine-changes)
- [Upgrades to existing features](#upgrades-to-existing-features)
- [Features from different generations](#features-from-different-generations)
- [Removing features](#removing-features)
- [Restoring planned, cut, or coded but unused features](#restoring-features)
- [Restoring to Japanese features or layouts](#japanese-features)
- [Miscellaneous](#miscellaneous)
- [To do](#to-do)

## Assembly programming
- [Opcode Reference](https://rgbds.gbdev.io/docs/gbz80.7/)
- [Opcode Table](https://gbdev.io/gb-opcodes/optables/)
- [Pan Docs](https://gbdev.io/pandocs/single.html)
- [GB ASM Tutorial](https://eldred.fr/gb-asm-tutorial/)
- [more gbdev resources](https://gbdev.io/resources.html#asm)

## Bugs & Glitches
- [Fixes for Bugs and Glitches](https://github.com/pret/pokered/wiki/%5BARCHIVED%5D-Bugs-and-Glitches)
- [Design Flaws](https://github.com/pret/pokered/wiki/%5BARCHIVED%5D-Design-Flaws)
- [Pokémon Yellow Tutorials](https://github.com/pret/pokeyellow/wiki/Tutorials)

## How to add a new...
- [Pokémon (Crobat)](https://github.com/pret/pokered/wiki/Adding-a-New-Pokemon)
- [Type (Dark)](https://github.com/pret/pokered/wiki/Add-a-new-Type)
- [Item (Big Nugget)](https://github.com/pret/pokered/wiki/Add-a-new-item)
- [Move (Heart Stamp)](https://github.com/pret/pokered/wiki/Add-a-new-move)
- [Wild encounter slots](https://github.com/pret/pokered/wiki/Wild-encounter-slots)
- [Attack animation tiles](https://github.com/pret/pokered/wiki/Attack-animation-tiles)
- [Attack Animation Tiles (Up to 79 more)](https://github.com/pret/pokered/wiki/Attack-Animation-Tiles-(Up-to-79-more))
- [Map to the Game](https://github.com/pret/pokered/wiki/Add-a-New-Map-to-the-Game)
- [Map Sprite](https://github.com/pret/pokered/wiki/Add-a-new-map-sprite)
- [Tileset](https://github.com/pret/pokered/wiki/Adding-a-new-Tileset)
- [Trainer (Overworld)](https://github.com/pret/pokered/wiki/How-to-Add-a-New-Trainer)
- [Trainer Class](https://github.com/pret/pokered/wiki/Trainer-Class)
- [In-Game Trade](https://github.com/pret/pokered/wiki/Adding-an-In-Game-Trade)
- [Growth Rate](https://github.com/pret/pokered/wiki/Add-a-new-growth-rate)

## How to edit the...
- [Town Map](https://github.com/pret/pokered/wiki/Edit-the-Town-Map)
- [Wild encounters](https://github.com/pret/pokered/wiki/Edit-the-wild-encounters)
- [Maps that require FLASH](https://github.com/pret/pokered/wiki/Maps-that-require-Flash)
- [Trainer movesets](https://github.com/pret/pokered/wiki/Edit-the-trainer-movesets)
- [Town and Sprite Palettes (SGB Users Only)](https://github.com/pret/pokered/wiki/Editing-Town-and-Sprite-Palettes,-Including-Adding-New-Palettes-(for-SGB-Users-Only))

## Battle engine changes
- [Attack after waking up from sleep](https://github.com/pret/pokered/wiki/Attack-after-waking-up-from-sleep)
- [Poison, burn, and leech seed does 1/8th damage](https://github.com/pret/pokered/wiki/Poison,-burn-and-leech-seed-do-an-8th-of-max-HP)
- [Check base power before skipping damage calculation](https://github.com/pret/pokered/wiki/Check-base-power-before-skipping-damage-calculation)
- [Remove 25% chance for enemy stat down moves to miss](https://github.com/pret/pokered/wiki/Remove-25%25-chance-for-enemy-stat-down-moves-to-miss)
- [Implement move priority system](https://github.com/pret/pokered/wiki/Implement-move-priority-system)
- [Swift will not hit through fly or dig](https://github.com/pret/pokered/wiki/Swift-will-not-hit-through-fly-or-dig)
- [Fix Trianer AI glitch of Sabrina's Alakazam only using Recover against other Psychic Pokemon](https://github.com/pret/pokered/wiki/Fix-Trianer-AI-glitch-of-Sabrina's-Alakazam-only-using-Recover-against-other-Psychic-Pokemon)

## Upgrades to existing features
- [Improve the Pokémon picture system](https://github.com/pret/pokered/wiki/Improve-the-Pokemon-picture-system)
- [Add All Unique Party Menu Sprite Icons](https://github.com/pret/pokered/wiki/Add-All-Unique-Party-Menu-Sprite-Icons)
- [Trainers are not Pokémon](https://github.com/pret/pokered/wiki/Trainers-are-not-Pokemon)
- [Experience System & Exp. All Enhancements](https://github.com/pret/pokered/wiki/Experience-System-&-Exp.-All-Enhancements-(Single-message,-etc))
- [Free some space in the Home BANK](https://github.com/pret/pokered/wiki/Free-MORE-some-space-in-the-Home-BANK)
- [Add Item Sorting In Bag](https://github.com/pret/pokered/wiki/Add-Item-Sorting-In-Bag)
- [Push B in Wild Battle Moves to Run](https://github.com/pret/pokered/wiki/Push-B-in-wild-battle-moves-to-Run)
- [Separate Move Animations from Other Battle Animations](https://github.com/pret/pokered/wiki/Separate-Move-Animations-from-Other-Battle-Animations)
- [All Trees Permanently Get Cut](https://github.com/pret/pokered/wiki/All-Trees-Permanently-Get-Cut)
- [Increase the total amount of money that can be won from trainer battles](https://github.com/pret/pokered/wiki/Increase-the-total-amount-of-money-that-can-be-won-from-trainer-battles)
- [Adding hard mode](https://github.com/pret/pokered/wiki/Adding-hard-mode)
- [Improve the Catching System](https://github.com/pret/pokered/wiki/Improved-Catching-System)
- [Improving Fishing Rod Encounters](https://github.com/pret/pokered/wiki/Improving-Fishing-Rod-Encounters)
- [Increase Bag Space](https://github.com/pret/pokered/wiki/Increase-Bag-Space)
- [Infinite TMs](https://github.com/pret/pokered/wiki/Infinite-Use-TMs)
- [Allow to fly to any map and from any map](https://github.com/pret/pokered/wiki/Allow-to-fly-to-any-map-and-from-any-map)

## Features from different generations
- [Running Shoes](https://github.com/pret/pokered/wiki/Running-Shoes)
- [Turn to face enemy trainers when "Seen" by them](https://github.com/pret/pokered/wiki/Turn-to-face-enemy-trainers-when-seen-by-them)
- [Adding Gender Selection](https://github.com/pret/pokered/wiki/Adding-Gender-Selection-(original-tutorial-done-by-Mateo))
- [Item Descriptions](https://github.com/pret/pokered/wiki/Item-Descriptions)
- [Physical/Special Split](https://github.com/pret/pokered/wiki/Physical-Special-Split)
- [Back Sprites 48x48](https://github.com/pret/pokered/wiki/Back-Sprites-48x48-(Like-GEN-2))
- [Move Deleter & Move Relearner](https://github.com/pret/pokered/wiki/Adding-a-Move-Relearner-&-Move-Deleter)
- [Hyper Training](https://github.com/pret/pokered/wiki/Hyper-Training)
- [Already Caught Icon on Battle HUD](https://github.com/pret/pokered/wiki/Add-caught-icon-to-battle-HUD-for-already%E2%80%90owned-Pok%C3%A9mon)
- [Portable PC in the START menu](https://github.com/pret/pokered/wiki/Portable-PC-in-the-START-menu)
- [Allow multiple moves to be learned at the same level](https://github.com/pret/pokered/wiki/Allow-multiple-moves-to-be-learned-at-the-same-level)
- [Gen 2-style start menu item descriptions](https://github.com/pret/pokered/wiki/Menu-account)
- [In-battle EXP bar](https://github.com/pret/pokered/wiki/In%E2%80%90battle-EXP-bar)
- [Gen 7+ critical hit chance mechanic](https://github.com/pret/pokered/wiki/Gen-7--critical-hit-chance-mechanic)
- [Enemy Pokémon Use PP](https://github.com/pret/pokered/wiki/Enemy-Pok%C3%A9mon-Use-PP)
- [Split the Special Stat](https://github.com/pret/pokered/wiki/Split-the-Special-Stat)
- [Quantity Menus: Add or Subtract 10 with Left and Right Buttons](https://github.com/pret/pokered/wiki/Quantity-Menus:-Add-or-Subtract-10-with-Left-and-Right-Buttons)
- [Evolution Moves](https://github.com/pret/pokered/wiki/Evolution-Moves)
- [Longer Move Names (13 or 14 characters)](https://github.com/pret/pokered/wiki/Longer-Move-Names-(13-or-14-characters))
- [Use Cut, Surf, and Strength from the Overworld](https://github.com/pret/pokered/wiki/Use-Cut,-Surf,-and-Strength-From-the-Overworld)
- [Shiny Pokemon (SGB Users Only)](https://github.com/pret/pokered/wiki/Shiny-Pokemon-(SGB-Users-Only))
- [Pokémon Gender](https://github.com/pret/pokered/wiki/Pok%C3%A9mon-Gender)
- [Auto-Repel](https://github.com/pret/pokered/wiki/Auto%E2%80%90Repel-when-Repel-runs-out)

## Removing features
- [Remove Artificial Save Delay](https://github.com/pret/pokered/wiki/Remove-Artificial-Save-Delay)
- [Remove SHIFT Mode](https://github.com/pret/pokered/wiki/Remove-SHIFT-Mode)
- [Remove Redundant TrainerNamePointers](https://github.com/pret/pokered/wiki/Remove-Redundant-TrainerNamePointers)
- [Remove Redundant Card Key Function](https://github.com/pret/pokered/wiki/Remove-Redundant-Card-Key-Function)
- [Remove Some Japanese Text Grammar Functions(data\moves\grammar.asm)](https://github.com/pret/pokered/wiki/Remove-Some-Japanese-Text-Grammar-Functions)
- [Remove Unused Tile in gfx/overworld/fishing_rod.png](https://github.com/pret/pokered/wiki/Remove-Unused-Tile-in-gfx-overworld-fishing_rod.png)
- [Remove Dakutens and Handakutens feature](https://github.com/pret/pokered/wiki/Remove-Dakutens-and-Handakutens-feature)
- [Remove Japanese Opening Quote and put BOLD P in gfx/font/font_battle_extra.png](https://github.com/pret/pokered/wiki/Remove-Japanese-Opening-Quote-and-put-BOLD-P-in-gfx-font-font_battle_extra.png)
- [Remove Blank Leader Name](https://github.com/pret/pokered/wiki/Remove-Blank-Leader-Names)
- [Remove Stat EXP](https://github.com/pret/pokered/wiki/Remove-stat-EXP)

## Restoring features
- [Restoring/adding PC tiles to the Celadon Hotel invisible PC](https://github.com/pret/pokered/wiki/Restore-the-invisible-PC-in-the-Celadon-Hotel)
- [Palette Tutorial: Restore Cut Celadon SGB Rainbow Palette](https://github.com/pret/pokered/wiki/Palette-Tutorial:--Restore-cut-Celadon-SGB-Rainbow-Palette)
- [Restore text that shows when RIVAL beats you](https://github.com/pret/pokered/wiki/Restore-Rival-Victory-Speeches)

## Japanese features
- [Restore the `PRESENTS` text under the Game Freak logo in the title animation](https://github.com/pret/pokered/wiki/Restore-the-PRESENTS-subtitle-under-the-Game-Freak-logo-in-the-intro-animation)
- [Restore Japanese Title Screen (Red and Green)](https://github.com/pret/pokered/wiki/Restoring-Japanese-Title-Screen-from-Red-and-Green)
- [Restore Dakuten and Hakuten Mechanic (add marks to the tops of letters without compromising letter size, graphic accentuation)](https://github.com/pret/pokered/wiki/Restore-Dakuten-and-Hakuten-Mechanic-to-Graphic-Accentuation-(--%C2%B4--,--%5E--,-etc.))
- [Restore "feet, pounds" to the Metric System](https://github.com/pret/pokered/wiki/Metric-System)
- [Restore the Japanese monetary (yen) sign to after money sums](https://github.com/pret/pokered/wiki/Tutorial:-Restore-Yen-(Monetary)-Sign-to-After-Money-Sum)
- [Restore the Japanese town map layout (without compromising town name length)](https://github.com/pret/pokered/wiki/Restore-Japanese-Town-Map)
- [Restore the Japanese main Pokédex layout](https://github.com/pret/pokered/wiki/Restoring-to-the-Japanese-Pokedex-Screen)
- [Restore the Japanese flower animation (Overworld)](https://github.com/pret/pokered/wiki/Restore-the-Japanese-flower-animation-(Overworld))

## Debug Related
- [How to use pokeblue_debug.gbc's debugging features](https://github.com/pret/pokered/wiki/How-to-use-pokeblue_debug.gbc-debugging-features)
- [Build pokered with pokeblue_debug.gbc's debugging features (a pokered_debug.gbc of sorts)](https://github.com/pret/pokered/wiki/Add-debug-mode-to-red)
- [Making the Debug Fight Function use moves other than Pound](https://github.com/pret/pokered/wiki/Making-the-Debug-Fight-Function-use-moves-other-than-Pound)
- [Sound Test in Debug Menu](https://github.com/pret/pokered/wiki/Sound-Test-in-Debug-Menu)
- [Choosing RUN in a trainer battle makes you win on DEBUG mode](https://github.com/pret/pokered/wiki/Choosing-RUN-in-a-trainer-battle-makes-you-win-on-DEBUG-mode)

## Miscellaneous
- [Adding an NPC that will trade your own Pokémon back for evolution purposes](https://github.com/pret/pokered/wiki/Adding-an-NPC-that-will-trade-your-own-pokemon-back-for-evolution-purposes)
- [Nuzlocke Mode](https://github.com/pret/pokered/wiki/Nuzlocke-Mode)
- [Elite Four Members play Gym Leader Battle Theme](https://github.com/pret/pokered/wiki/Elite-Four-Members-play-Gym-Leader-Battle-Theme)
- [Expanding Tilesets Technique](https://github.com/pret/pokered/wiki/Expanding-Tilesets-Technique)
- [Scripted Losses](https://github.com/pret/pokered/wiki/Scripted-Losses)
- [Out of Bounds don't Crash the Game](https://github.com/pret/pokered/wiki/Out-of-Bounds-don't-Crash-the-Game)
- [Fix No-Mon Scenarios Softlock](https://github.com/pret/pokered/wiki/Fix-No-Mon-Scenarios-Softlock)
- [Collision check when Jumping a Ledge](https://github.com/pret/pokered/wiki/Collision-check-when-Jumping-a-Ledge)
- [Improve the Pokédex AREA functionality](https://github.com/pret/pokered/wiki/Improve-the-Pok%C3%A9dex-AREA-functionality)
- [Make Custom Starter Dex Entries Show at Oak's Lab](https://github.com/pret/pokered/wiki/Make-Custom-Starter-Dex-Entries-Show-at-Oak's-Lab)
- [Left Shore can spawn Pokémon](https://github.com/pret/pokered/wiki/Left-Shore-can-spawn-Pok%C3%A9mon)
- [Expand Dex Entries](https://github.com/pret/pokered/wiki/Expand-Dex-Entries)
- [Location indicator on Save and Continue info boxes](Map-legend-in-save-infobox)
- [Adding Gym Leader Rematches](https://github.com/pret/pokered/wiki/Adding-gym-leader-rematches)
- [Use different starter rosters for each version](https://github.com/pret/pokered/wiki/Use-different-starter-rosters-for-each-version)
- [Modify the enemy party loading system to allow nicknames, custom movesets, custom DVs and stat exp per mon (similar to Polished Crystal's system)](https://github.com/pret/pokered/wiki/Modify-the-enemy-party-loading-system-to-allow-nicknames,-custom-movesets,-custom-DVs-and-stat-exp-per-mon-(similar-to-Polished-Crystal's-system))
- [Make the Pokédex Remember Your Position](https://github.com/pret/pokered/wiki/Make-the-Pokedex-Remember-Your-Position)
- [Trim the SGB tilemap (claiming back nearly 1kB of space)](https://github.com/pret/pokered/wiki/Trim-the-SGB-tilemap-(claiming-back-nearly-1kB-of-space))

## To do
Feel free to contribute one of these!
- How to add a new move effect (ex. attack and defense up)
- Effectively everything. We need to add tutorials.
- Improvements to the AI (make it smarter).
- Add weather effect moves. E.g. Sandstorm, Rain Dance, etc...
- Held items
- New Pokeballs. E.g. Fast ball, Heavy ball, Net ball, etc...
- Make inventory larger
- Make PC storage larger (both items & Pokémon)
- Named trainers