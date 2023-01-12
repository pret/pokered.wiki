# Nuzlocke Mode
This tutorial will help you get a rudimentary Nuzlocke mode running. 
The following changes will be implemented

1. Pokemon cannot be resurrected when fainted.
2. You may only catch/obtain the first Pokemon you encounter/find per area.

Note, this tutorial will not cover the so-called "dupes clause". 

**DISCLAIMER**: This tutorial is currently under construction. Let me know on Discord (@Xillicis) if you discover any bugs or have suggestions.

## Contents

1. [Handling Fainted Pokemon](#1-handling-fainted-pokemon)
   - [Remove revive and max revive effects](#remove-revive-and-max-revive-effects)
   - [Disable revive effect from PokeCenters and other locations](#disable-revive-effect-from-pokecenters-and-other-locations)
   - [First Rival Fight Doesn't Count](#first-rival-fight-doesnt-count)
2. [Catch First Encounters](#2-catch-first-encounters)
   - [Defining the encounter flags](#defining-the-encounter-flags)
   - [Reset Route 1 and Route 2 for Nuzlocke mode](#reset-route-1-and-route-2-for-nuzlocke-mode)
   - [Handling Nuzlocke encounters](#handling-nuzlocke-encounters)
   - [Indicator for catchable Pokemon](#indicator-for-catchable-pokemon)
3. [Edge cases (UNDER CONSTRUCTION)](#edge-cases-under-construction)
   - [Magikarp salesman at Mt. Moon](#magikarp-salesman-at-mt-moon)
   - [Goldenrod City (Gamecorner)](#goldenrod-city-gamecorner)
   - [Saffron City](#saffron-city)
   - [Cinnabar Island (Fossil Pokemon)](#cinnabar-island-fossil-pokemon)
4. [Game over and delete save (UNDER CONSTRUCTION)](#4-game-over-and-delete-save-under-construction)
5. [Balancing (UNDER CONSTRUCTION)](#5-balancing-under-construction)
   - [Old rod catches Goldeens]()
   - [Remove legendary birds from world map](#remove-legendary-birds-from-world-map)
   - [Soft level cap](#soft-level-cap)



## 1. Handling Fainted Pokemon

### Remove revive and max revive effects 
Open the file [engine/items/item_effects.asm](https://github.com/pret/pokered/blob/master/engine/items/item_effects.asm#L860) and make the following modification.
```diff
...
.checkItemType
 	ld a, [wcf91]
 	cp REVIVE
-	jr nc, .healHP ; if it's a Revive or Max Revive
+	jp nc, .healingItemNoEffect
 	cp FULL_HEAL
 	jr z, .cureStatusAilment ; if it's a Full Heal
 	cp HP_UP
...
```
Head down a little bit further and make the changes.
```diff
...
.fainted
 	ld a, [wcf91]
	cp REVIVE
-	jr z, .updateInBattleFaintedData
+	jp .healingItemNoEffect
	cp MAX_REVIVE
-	jr z, .updateInBattleFaintedData
+	jp .healingItemNoEffect
.updateInBattleFaintedData
	ld a, [wIsInBattle]
...
```
Find the next `MAX_REVIVE`
```diff
...
	cp HYPER_POTION
 	jr c, .setCurrentHPToMaxHp ; if using a Full Restore or Max Potion
 	cp MAX_REVIVE
-	jr z, .setCurrentHPToMaxHp ; if using a Max Revive
+	jr z, .healingItemNoEffect
 	jr .updateInBattleData
 .setCurrentHPToHalfMaxHP
 	dec hl
...
```
Finding the last `REVIVE` and `MAX_REVIVE`, we make the changes.
```diff
...
	ld a, REVIVE_MSG
	ld [wPartyMenuTypeOrMessageID], a
	ld a, [wcf91]
	cp REVIVE
-	jr z, .showHealingItemMessage
+	jr z, .healingItemNoEffect
	cp MAX_REVIVE
-	jr z, .showHealingItemMessage
+	jr z, .healingItemNoEffect
	ld a, POTION_MSG
...
```
This does it for revive type items. Next we need to stop the Pokemon centers (or other locations) from fully reviving fainted Pokemon.

### Disable revive effect from PokeCenters and other locations
This can all be done in the file [engine/events/heal_party.asm](https://github.com/pret/pokered/blob/master/engine/events/heal_party.asm#L68)
Make the following changes:
```diff
...
	ld a, [hli]
	ld [de], a
	inc de
-	ld a, [hl]
-	ld [de], a
+	
+	push hl
+	ld h, d
+	ld l, e
+	ld a, [hli]
+	or a, [hl]
+	pop hl
+	jr z, .hasFainted
+	ld a, [hl]
+
+.hasFainted
+	ld [de], a

	pop de
	pop hl

	push hl
	ld bc, wPartyMon2 - wPartyMon1
	ld h, d
...
```

### First Rival Fight Doesn't Count
A common rule adopted by Nuzlocke players, is that losing the first
rival fight doesn't mean you must restart the game. After the rival fight,
`HealParty` is called, but we've changed it to not heal fainted Pokemon.
Therefore, we need to manually restore the Pokemon's health. Head to
[scripts/OaksLab.asm](https://github.com/pret/pokered/blob/master/scripts/OaksLab.asm#L431h) and make the following changes,
```diff
...
        xor a ; SPRITE_FACING_DOWN
        ldh [hSpriteFacingDirection], a
        call SetSpriteFacingDirectionAndDelay
+; Restore the health of the Pokemon after 1st rival fight
+       ld hl, wPartyMon1MaxHP
+       ld de, wPartyMon1HP
+       ld a, [hli]
+       ld [de], a
+
+       inc de
+       ld a, [hl]
+       ld [de], a
-       predef HealParty
        SetEvent EVENT_BATTLED_RIVAL_IN_OAKS_LAB

        ld a, $d
        ld [wOaksLabCurScript], a
        ret
...
```
Note, we don't restore the PP, but its not really necessary. That should cover all possible circumstances for handling fainted Pokemon.

## 2. Catch First Encounters

The idea for this section to set a flag for each encounter area. We can only catch the
Pokemon if the flag is set to 0, but the flag will be set to 1 immediately after the
encounter. This makes it so that every subsequent encounter in that region will not be
capturable.

### Defining the encounter flags
The first thing we'll do is to allocate space for these Nuzlocke flags. In
[ram/wram.asm](https://github.com/pret/pokered/blob/master/ram/wram.asm#L2294h) add the
following line
```diff
...
wDaycareMon:: box_struct wDayCareMon

+wNuzlockeRegions:: ds 6

wMainDataEnd::
...
```
We will need 6 bytes of data as as there are about 45 locations for encountering pokemon
(45 < 6 * 8 = 48). Note the location in `wram.asm` to define these bytes is up to you. 
Depending on the modifications you've made to your code already, you may have to define
these bytes else where. 

Now we need to set the appropriate nuzlocke flag after we encounter a pokemon and also to
check the flag to determine if a pokemon is catchable. We add two subroutines to do this:
`setNuzlockeFlag` and `checkNuzlockeStatus`. These two functions are added into a new
file, `nuzlocke.asm` in the `engine/` directory. The file is long and cumbersome, so I
recommend just copy pasting it in. Is it elegent? No. Is there a better way to do this?
Probably. Feel free to suggest a better implementation if you have one.
```
setNuzlockeFlag::
	ld hl, wNuzlockeRegions
	ld a, [wCurMap]
	cp UNUSED_MAP_0B
	jr nc, .routeRegion1
	cp PALLET_TOWN
	jr z, .nuzPalletTownFlag
	cp VIRIDIAN_CITY
	jr z, .nuzViridianCityFlag
	cp CERULEAN_CITY
	jr z, .nuzCeruleanCityFlag
	cp VERMILION_CITY
	jr z, .nuzVermilionCityFlag
	cp CELADON_CITY
	jr z, .nuzCeledonCityFlag
	cp CINNABAR_ISLAND
	jr z, .nuzCinnabarIslandFlag
	cp SAFFRON_CITY
	jr z, .nuzSaffronCityFlag

.nuzPalletTownFlag
	set 1, [hl]	
	ret
.nuzViridianCityFlag
	set 2, [hl]	
	ret
.nuzCeruleanCityFlag
	set 3, [hl]	
	ret
.nuzVermilionCityFlag
	set 4, [hl]	
	ret
.nuzCeledonCityFlag
	set 5, [hl]	
	ret
.nuzCinnabarIslandFlag
	set 6, [hl]	
	ret
.nuzSaffronCityFlag
	set 7, [hl]	
	ret

.routeRegion1
	inc hl
	cp ROUTE_9
	jr nc, .routeRegion2
	cp ROUTE_1
	jr z, .nuzRoute1Flag
	cp ROUTE_2
	jr z, .nuzRoute2Flag
	cp ROUTE_3
	jr z, .nuzRoute3Flag
	cp ROUTE_4
	jr z, .nuzRoute4Flag
	cp ROUTE_5
	jr z, .nuzRoute5Flag
	cp ROUTE_6
	jr z, .nuzRoute6Flag
	cp ROUTE_7
	jr z, .nuzRoute7Flag
	cp ROUTE_8
	jr z, .nuzRoute8Flag

.nuzRoute1Flag
	set 0, [hl]	
	ret
.nuzRoute2Flag
	set 1, [hl]
	ret
.nuzRoute3Flag
	set 2, [hl]
	ret
.nuzRoute4Flag
	set 3, [hl]
	ret
.nuzRoute5Flag
	set 4, [hl]
	ret
.nuzRoute6Flag
	set 5, [hl]
	ret
.nuzRoute7Flag
	set 6, [hl]
	ret
.nuzRoute8Flag
	set 7, [hl]
	ret

.routeRegion2
	inc hl
	cp ROUTE_17
	jr nc, .routeRegion3
	cp ROUTE_9
	jr z, .nuzRoute9Flag
	cp ROUTE_10
	jr z, .nuzRoute10Flag
	cp ROUTE_11
	jr z, .nuzRoute11Flag
	cp ROUTE_12
	jr z, .nuzRoute12Flag
	cp ROUTE_13
	jr z, .nuzRoute13Flag
	cp ROUTE_14
	jr z, .nuzRoute14Flag
	cp ROUTE_15
	jr z, .nuzRoute15Flag
	cp ROUTE_16
	jr z, .nuzRoute16Flag
.nuzRoute9Flag
	set 0, [hl]
	ret
.nuzRoute10Flag
	set 1, [hl]
	ret
.nuzRoute11Flag
	set 2, [hl]	
	ret
.nuzRoute12Flag
	set 3, [hl]
	ret
.nuzRoute13Flag
	set 4, [hl]
	ret
.nuzRoute14Flag
	set 5, [hl]
	ret
.nuzRoute15Flag
	set 6, [hl]
	ret
.nuzRoute16Flag
	set 7, [hl]
	ret

.routeRegion3
	inc hl
	cp ROUTE_25
	jr nc, .routeRegion4
	cp ROUTE_17
	jr z, .nuzRoute17Flag
	cp ROUTE_18
	jr z, .nuzRoute18Flag
	cp ROUTE_19
	jr z, .nuzRoute19Flag
	cp ROUTE_20
	jr z, .nuzRoute20Flag
	cp ROUTE_21
	jr z, .nuzRoute21Flag
	cp ROUTE_22
	jr z, .nuzRoute22Flag
	cp ROUTE_23
	jr z, .nuzRoute23Flag
	cp ROUTE_24
	jr z, .nuzRoute24Flag

.nuzRoute17Flag
	set 0, [hl]
	ret
.nuzRoute18Flag
	set 1, [hl]
	ret
.nuzRoute19Flag
	set 2, [hl]
	ret
.nuzRoute20Flag
	set 3, [hl]
	ret
.nuzRoute21Flag
	set 4, [hl]
	ret
.nuzRoute22Flag
	set 5, [hl]
	ret
.nuzRoute23Flag
	set 6, [hl]
	ret
.nuzRoute24Flag
	set 7, [hl]
	ret

.routeRegion4
	inc hl
	cp MR_FUJIS_HOUSE
	jr nc, .finalRegion
	cp ROUTE_25
	jr z, .nuzRoute25Flag
	cp VIRIDIAN_FOREST
	jr z, .nuzViridianForestFlag
	cp CERULEAN_TRASHED_HOUSE ; This will check all the Mt. Moon floors
	jr c, .nuzMtMoonFlag
	CP ROCK_TUNNEL_1F
	jr z, .nuzRockTunnelFlag
	cp POWER_PLANT
	jr z, .nuzPowerPlantFlag
	cp VICTORY_ROAD_1F
	jr z, .nuzVictoryRoadFlag
	jr .nuzPokemonTowerFlag ; Last remaining option is Pokemon Tower

.nuzRoute25Flag
	set 0, [hl]
	ret
.nuzViridianForestFlag
	set 1, [hl]
	ret
.nuzMtMoonFlag
	set 2, [hl]
	ret
.nuzRockTunnelFlag
	set 3, [hl]
	ret
.nuzPowerPlantFlag
	set 4, [hl]
	ret
.nuzVictoryRoadFlag
	set 5, [hl]
	ret
.nuzPokemonTowerFlag
	set 6, [hl]
	ret

.finalRegion
	inc hl
	cp VERMILION_OLD_ROD_HOUSE
	jr c, .nuzSeafoamIslandsFlag ; This checks B1F, B2F, B3F, and B4F
	cp POKEMON_MANSION_1F
	jr z, .nuzPokemonMansionFlag
	cp SEAFOAM_ISLANDS_1F
	jr z, .nuzSeafoamIslandsFlag
	cp DIGLETTS_CAVE
	jr z, .nuzDiglettsCaveFlag
	cp ROCKET_HIDEOUT_B1F ; Checks for victory road 2F and 3F
	jr c, .nuzVictoryRoadFlag
	cp SAFARI_ZONE_EAST ; Check pokemon mansion 2F, 3F, and B1F
	jr c, .nuzPokemonMansionFlag
	cp SAFARI_ZONE_CENTER_REST_HOUSE
	jr c, .nuzSafariZone
	jr .nuzRockTunnelFlag ; Last remaining zone for nuzlocke is rock tunnel B1F

.nuzSeafoamIslandsFlag
	set 0, [hl]
	ret
.nuzDiglettsCaveFlag
	set 1, [hl]
	ret
.nuzPokemonMansionFlag
	set 2, [hl]
	ret
.nuzSafariZone
	set 3, [hl]
	ret

checkNuzlockeStatus::
        ld hl, wNuzlockeRegions
        ld a, [wCurMap]
        cp UNUSED_MAP_0B
        jr nc, .routeRegion1
        cp PALLET_TOWN
        jr z, .nuzPalletTown
        cp VIRIDIAN_CITY
        jr z, .nuzViridianCity
        cp CERULEAN_CITY
        jr z, .nuzCeruleanCity
        cp VERMILION_CITY
        jr z, .nuzVermilionCity
        cp CELADON_CITY
        jr z, .nuzCeledonCity
        cp CINNABAR_ISLAND
        jr z, .nuzCinnabarIsland
        cp SAFFRON_CITY
        jr z, .nuzSaffronCity

.nuzPalletTown
        bit 1, [hl]
        ret
.nuzViridianCity
        bit 2, [hl]
        ret
.nuzCeruleanCity
        bit 3, [hl]
        ret
.nuzVermilionCity
        bit 4, [hl]
        ret
.nuzCeledonCity
        bit 5, [hl]
        ret
.nuzCinnabarIsland
        bit 6, [hl]
        ret
.nuzSaffronCity
        bit 7, [hl]
        ret

.routeRegion1
        inc hl
        cp ROUTE_9
        jr nc, .routeRegion2
        cp ROUTE_1
        jr z, .nuzRoute1
        cp ROUTE_2
        jr z, .nuzRoute2
        cp ROUTE_3
        jr z, .nuzRoute3
        cp ROUTE_4
        jr z, .nuzRoute4
        cp ROUTE_5
        jr z, .nuzRoute5
        cp ROUTE_6
        jr z, .nuzRoute6
        cp ROUTE_7
        jr z, .nuzRoute7
        cp ROUTE_8
        jr z, .nuzRoute8

.nuzRoute1
        bit 0, [hl]
        ret
.nuzRoute2
        bit 1, [hl]
        ret
.nuzRoute3
        bit 2, [hl]
        ret
.nuzRoute4
        bit 3, [hl]
        ret
.nuzRoute5
        bit 4, [hl]
        ret
.nuzRoute6
        bit 5, [hl]
        ret
.nuzRoute7
        bit 6, [hl]
        ret
.nuzRoute8
        bit 7, [hl]
        ret

.routeRegion2
        inc hl
        cp ROUTE_17
        jr nc, .routeRegion3
        cp ROUTE_9
        jr z, .nuzRoute9
        cp ROUTE_10
        jr z, .nuzRoute10
        cp ROUTE_11
        jr z, .nuzRoute11
        cp ROUTE_12
        jr z, .nuzRoute12
        cp ROUTE_13
        jr z, .nuzRoute13
        cp ROUTE_14
        jr z, .nuzRoute14
        cp ROUTE_15
        jr z, .nuzRoute15
        cp ROUTE_16
        jr z, .nuzRoute16

.nuzRoute9
        bit 0, [hl]
        ret
.nuzRoute10
        bit 1, [hl]
        ret
.nuzRoute11
        bit 2, [hl]
        ret
.nuzRoute12
        bit 3, [hl]
        ret
.nuzRoute13
        bit 4, [hl]
        ret
.nuzRoute14
        bit 5, [hl]
        ret
.nuzRoute15
        bit 6, [hl]
        ret
.nuzRoute16
        bit 7, [hl]
        ret

.routeRegion3
        inc hl
        cp ROUTE_25
        jr nc, .routeRegion4
        cp ROUTE_17
        jr z, .nuzRoute17
        cp ROUTE_18
        jr z, .nuzRoute18
        cp ROUTE_19
        jr z, .nuzRoute19
        cp ROUTE_20
        jr z, .nuzRoute20
        cp ROUTE_21
        jr z, .nuzRoute21
        cp ROUTE_22
        jr z, .nuzRoute22
        cp ROUTE_23
        jr z, .nuzRoute23
        cp ROUTE_24
        jr z, .nuzRoute24

.nuzRoute17
        bit 0, [hl]
        ret
.nuzRoute18
        bit 1, [hl]
        ret
.nuzRoute19
        bit 2, [hl]
        ret
.nuzRoute20
        bit 3, [hl]
        ret
.nuzRoute21
        bit 4, [hl]
        ret
.nuzRoute22
        bit 5, [hl]
        ret
.nuzRoute23
        bit 6, [hl]
        ret
.nuzRoute24
        bit 7, [hl]
        ret

.routeRegion4
        inc hl
        cp MR_FUJIS_HOUSE
        jr nc, .finalRegion
        cp ROUTE_25
        jr z, .nuzRoute25
        cp VIRIDIAN_FOREST
        jr z, .nuzViridianForest
        cp CERULEAN_TRASHED_HOUSE ; This will check all the Mt. Moon floors
        jr c, .nuzMtMoon
        CP ROCK_TUNNEL_1F
        jr z, .nuzRockTunnel
        cp POWER_PLANT
        jr z, .nuzPowerPlant
        cp VICTORY_ROAD_1F
        jr z, .nuzVictoryRoad
        jr .nuzPokemonTower  ; Last remaining option is Pokemon Tower

.nuzRoute25
        bit 0, [hl]
        ret
.nuzViridianForest
        bit 1, [hl]
        ret
.nuzMtMoon
        bit 2, [hl]
        ret
.nuzRockTunnel
        bit 3, [hl]
        ret
.nuzPowerPlant
        bit 4, [hl]
        ret
.nuzVictoryRoad
        bit 5, [hl]
        ret
.nuzPokemonTower
        bit 6, [hl]
        ret

.finalRegion
        inc hl
        cp VERMILION_OLD_ROD_HOUSE
        jr c, .nuzSeafoamIslands  ; This checks B1F, B2F, B3F, and B4F
        cp POKEMON_MANSION_1F
        jr z, .nuzPokemonMansion
        cp SEAFOAM_ISLANDS_1F
        jr z, .nuzSeafoamIslands
        cp DIGLETTS_CAVE
        jr z, .nuzDiglettsCave
        cp ROCKET_HIDEOUT_B1F ; Checks for victory road 2F and 3F
        jr c, .nuzVictoryRoad
        cp SAFARI_ZONE_EAST ; Check pokemon mansion 2F, 3F, and B1F
        jr c, .nuzPokemonMansion
        cp SAFARI_ZONE_CENTER_REST_HOUSE
        jr c, .nuzSafariZone
        jr .nuzRockTunnel  ; Last remaining zone for nuzlocke is rock tunnel B1F

.nuzSeafoamIslands
        bit 0, [hl]
        ret
.nuzDiglettsCave
        bit 1, [hl]
        ret
.nuzPokemonMansion
        bit 2, [hl]
        ret
.nuzSafariZone
        bit 3, [hl]
        ret
```
Since we are adding a new file, we also need to include it in `main.asm`. So head to
[main.asm](https://github.com/pret/pokered/blob/master/main.asm#L39h) and add the line
```diff
...
INCLUDE "engine/menus/players_pc.asm"
INCLUDE "engine/pokemon/remove_mon.asm"
INCLUDE "engine/events/display_pokedex.asm"
+INCLUDE "engine/nuzlocke.asm"

...
```

There are few things to mention about this code. The ordering of the different locations
is based on the ordering in `constants/map_constants.asm`. The code also handles regions
like `MT_MOON`; that is, it considers all the different floors that you could be on and
treats it as a single location. 

The second thing you may notice is that the very first bit in `wNuzlockeRegions` is not
specified. This bit will be used in order to initialize the Nuzlocke mode after acquiring
Pokeballs. I personally, believe a Nuzlocke doesn't start until one acquires a Pokeball,
so we will add some more changes to reset the Nuzlocke flags for `ROUTE 1` and `ROUTE 2`
as these two regions can be explored before acquiring Pokeballs.

### Reset Route 1 and Route 2 for Nuzlocke mode

Head to [engine/items/inventory.asm](https://github.com/pret/pokered/blob/master/engine/items/inventory.asm#L53h) and make the following changes:
```diff
...
	ld c, a
        ld b, 0
        add hl, bc ; hl = address to store the item
        ld a, [wcf91]
+
+       cp POKE_BALL
+	push hl
+	jr nz, .noNuzlockeReset
+
+.startNuzlocke
+       ld hl, wNuzlockeRegions
+       bit 0, [hl] ; Check if we have already aquired pokeballs
+       jr nz, .noNuzlockeReset
+       set 0, [hl] ; Set the flag declaring the start of the Nuzlocke
+       inc hl      ; Increment to the next byte which points to the routes
+       res 0, [hl] ; Reset Route 1 Nuzlocke flag
+       res 1, [hl] ; Reset Route 2 Nuzlocke flag
+
+.noNuzlockeReset
+       pop hl
	ld [hli], a ; store item ID
        ld a, [wItemQuantity]
        ld [hli], a ; store item quantity
        ld [hl], $ff ; store terminator
...
```
This code checks to see if we are adding a Pokeball to our inventory (which would happen
at the first Pokemart in Viridian City). It then checks to see if this is the first time
we are getting a Pokeball and if it is the first time, then we reset Routes 1 and 2. 

That does it for all the initializing; we now need to handle the Pokemon encounters and a
few edge cases.

### Handling Nuzlocke encounters

For wild Nuzlocke encounters there are essentially four
cases to handle. 
1. The wild Pokemon flees.
2. You defeat the wild Pokemon.
2. You run away from the wild Pokemon.
4. You or the wild Pokemon casts Roar, Whirlwind, or
   Teleport.

For the first case head to
[engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/battle/core.asm#L264h)
and set the Nuzlocke flag,
```diff
...
; link battle
        xor a
        ld [wBattleResult], a
        ld hl, EnemyRanText
.printText
+       push hl
+       callfar setNuzlockeFlag
+       pop hl
        call PrintText
        ld a, SFX_RUN
...
```
Note we needed to push and pop `hl` before calling `setNuzlockeFlag`
as this subroutine modifies `hl`.  Head down a bit to about line 792
and add the set the Nuzlocke flag defeating the wild Pokemon,
```diff
...
.wild_win
        call EndLowHealthAlarm
+       callfar setNuzlockeFlag
        ld a, MUSIC_DEFEATED_WILD_MON
        call PlayBattleVictoryMusic
...
```
For the third case, in the same
file, head down to about line 1583 and make the following change,
```diff
...
	and a ; reset carry
        ret
.canEscape
+       callfar setNuzlockeFlag
        ld a, [wLinkState]
        cp LINK_STATE_BATTLING
...
```
This handles the case for fleeing from battle.  Finally, we need to
account for the case when roar, whirlwind, or teleport is used. We
make the following change in
[engine/battle/effects.asm](https://github.com/pret/pokered/blob/master/engine/battle/effects.asm#L908h),
```diff
...
cp ROAR
        jr z, .printText
        ld hl, WasBlownAwayText
.printText
+       push hl
+       callfar setNuzlockeFlag
+       pop hl
        jp PrintText
...
```

### Indicator for catchable Pokemon
We need to let the player know that a Pokemon is or is not catchable,
as the player may not be keeping track of all the locations. To do
this, we will simply display some extra text letting the player know
that they can catch the Pokemon.

First, we will create the text that is displayed when the Pokemon is
catchable. Open up
[data/text/text_2.asm](https://github.com/pret/pokered/blob/master/data/text/text_2.asm#L1242h) and add the following,
```diff
...
+_WildMonCatchableText::
+	text "@"
+	text_ram wEnemyMonNick
+	text_start
+	line "is catchable!"
+	prompt

_HookedMonAttackedText::
 	text "The hooked"
...
```
Now we display this text if the Pokemon is catchable, otherwise, no
additional text is displayed. Open up
[engine/battle/common_text.asm](https://github.com/pret/pokered/blob/master/engine/battle/common_text.asm#L29h)
and add the following,
```diff
...
	callfar DrawAllPokeballs
 	pop hl
 	call PrintText
+       ld a, [wIsInBattle]
+       dec a 
+       jr nz, .done ; Check if trainer battle or not
+	callfar checkNuzlockeStatus
+	jr nz, .done
+	ld hl, WildMonCatchableText
+	call PrintText
 	jr .done
 .pokemonTower
 	ld b, SILPH_SCOPE
...
```
and a bit further down add
```diff
...
WildMonAppearedText:
        text_far _WildMonAppearedText
        text_end

+WildMonCatchableText:
+       text_far _WildMonCatchableText
+       text_end
...
```
And that covers it for this section. I'd prefer a visual cue, like a
some kind of Pokeball next to the Pokemon name or health bar for
indicating the catchable status. But currently that is beyond my
ability. Edit this wiki if you have a way to do that. 

## 3. Edge cases (UNDER CONSTRUCTION)

This section mainly concerns gifted Pokemon or Pokemon attained
through the Gamecorner. Some people allow these Pokemon to be attained
independently of the Nuzlocke rules, but we will not be giving any
freebies. This section details how to actually handle these cases for
the Nuzlocke rules.

### Magikarp salesman at Mt. Moon

For the Magikarp salesman, we will check if the Pokemon has been
encountered already on Route 3. If the player has, then they will be
unable to purchase the Magikarp and a different text will be
displayed.

First, lets add the alternative text for when the Route 3 flag has
been set. Make the following changes to
[text/MtMoonPokecenter.asm](https://github.com/pret/pokered/blob/master/text/MtMoonPokecenter.asm#L29h)
```diff
...
+_MagikarpSalesmanNoPokemon::
+	text "What do I look"
+        line "like? A MAGIKARP"
+        cont "salesman?"
+
+        para "Get outa' here!"
+        done
...
```
You're free to make him say whatever. Also this text can be added
anywhere in this file (except in the middle of a subroutine!)

Now open up
[scripts/MtMoonPokecenter.asm](https://github.com/pret/pokered/blob/master/scripts/MtMoonPokecenter.asm#L27h) and make the following changes,

```diff
...
MagikarpSalesmanText:
        text_asm
        CheckEvent EVENT_BOUGHT_MAGIKARP, 1
        jp c, .alreadyBoughtMagikarp
+       ; Since our current position is not in one of the regions defined 
+       ; in checkNuzlockeStatus, we manually check the status.
+       ld hl, wNuzlockeRegions
+       inc hl
+       bit 2, [hl] ; This bit corresponds to Route 3.
+       jr nz, .noPokemon
        ld hl, .Text1
        call PrintText
...
```
and
```diff
...
        jr .printText
.enoughMoney
        lb bc, MAGIKARP, 5
+       ; Hard set Route 3 when purchasing Pokemon.
+       ld hl, wNuzlockeRegions
+       inc hl
+       set 2, [hl] ; Third bit in the second byte corresponds to Route  
        call GivePokemon
        jr nc, .done
...
```
I also recommend changing the Pokemon from `MAGIKARP` to something like
`GOLDEEN` as Gyarados is often considered overpowered in Nuzlockes. But
that's entirely up to you. 

**UPCOMING CHANGES (UNDER CONSTRUCTION)**

### Goldenrod (Gamecorner)

### Saffron City (Lapras, Hitmonlee, Hitmonchan)

### Cinnabar Island (Fossil Pokemon)

## 4. Game over and delete save (UNDER CONSTRUCTION)
Delete the save if the player faints.

## 5. Balancing (UNDER CONSTRUCTION)
In this section, I present a few ideas and solutions for balancing the Nuzlocke game mode.

### Old rod catches Goldeens

This is an easy change. Open up [engine/items/item_effects.asm](https://github.com/pret/pokered/blob/master/engine/items/item_effects.asm#L1823)
and make the following change,
```diff
ItemUseOldRod:
	call FishingInit
	jp c, ItemUseNotTime
-       lb bc, 5, MAGIKARP
+       lb bc, 5, GOLDEEN
	ld a, $1 ; set bite
	jr RodResponse
```

### Remove legendary birds from world map
`TBD`

### Soft level cap

A common rule for balancing Nuzlocke runs is to impose a level cap
based on the next gym leaders highest level Pokemon. I've personally
chosen to implement a soft level cap. That is to repurpose the
"loafing around" mechanic for traded Pokemon. 
Head to [engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/battle/core.asm#L3966h) and make the following changes,
```diff
...
	call AddNTimes
        ld a, [wPlayerID]
        cp [hl]
-	jr nz, .monIsTraded
-	inc hl
-	ld a, [wPlayerID + 1]
-	cp [hl]
-	jp z, .canUseMove
; it was traded
.monIsTraded
; what level might disobey?
+	CheckEvent EVENT_BEAT_CHAMPION_RIVAL
+	ld a, 101
+	jr nz, .next
        ld hl, wObtainedBadges
        bit BIT_EARTHBADGE, [hl]
-	ld a, 101
+	ld a, 65 ; Venasaur/Charizard/Blastoise's level
        jr nz, .next
+	bit BIT_VOLCANOBADGE, [hl]
+	ld a, 50 ; Rhydon's level
+	jr nz, .next
        bit BIT_MARSHBADGE, [hl]
-	ld a, 70
+	ld a, 47 ; Arcanine's level
        jr nz, .next
+	bit BIT_SOULBADGE, [hl]
+	ld a, 43 ; Alakazam's level
+	jr nz, .next
        bit BIT_RAINBOWBADGE, [hl]
-	ld a, 50
+	ld a, 43 ; Weezing's level
        jr nz, .next
+	big BIT_THUNDERBADGE, [hl]
+	ld a, 29 ; Vileplume's level
+	jr nz, .next
        bit BIT_CASCADEBADGE, [hl]
-       ld a, 30
+       ld a, 24 ; Raichu's level
        jr nz, .next
+	bit BIT_BOULDERBADGE, [hl]
+	ld a, 21 ; Starmie's level
+	jr nz, .next
-	ld a, 10
+	ld a, 14 ; Onix's level
.next
	ld b, a
...
```
At the beginning we remove the check to see if the Pokemon is traded
so that the level check applys to all Pokemon. Then as might be
evident, we check for which badge we have and set the level
requirement accordingly. You are free to change the level cap to
whatever you'd like. I've chosen the values to be the highest levels
of the gym leaders' Pokemon.

An alternative to this would be a strict level cap. That could be
implemented by stopping experience gain once the Pokemon has attained
the restricted level. We could do this by implementing this bitwise
check in the routine where experience is awarded. Feel free to update
this tutorial if you've done this.