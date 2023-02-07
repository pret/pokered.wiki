If you tried to implement more than 200 Pokemon, then you probably
encountered some weird bugs with trainers being loaded in instead of
the new Pokemon. The reason for this is that the ID which identifies
the Pokemon species is also used for the trainers if that ID is larger
than 200. The purpose of this tutorial is to provide a workaround to 
avoid these weird glitches.

This tutorial has been modified from the commit
[TrainersAreNotPokemon](https://github.com/Rangi42/redstarbluestar/commit/48c0b4fe41064fc1456226654b682c4328e288c6)
by JustRegularLuna.

## Define new bytes in WRAM
Open up
[ram/wram.asm](https://github.com/pret/pokered/blob/master/ram/wram.asm)
and define the following new bytes of RAM. Most likely, you might have
an overflow in this particular section of WRAM, so you can delete the
`ds 2` to make space.
```diff
...
wPseudoItemID:: db

wUnusedD153:: db

-	ds 2
+wIsTrainerBattle::
+	ds 1
+
+wWasTrainerBattle::
+	ds 1

wEvoStoneItemID:: db

wSavedNPCMovementDirections2Index:: db
...
```

## Modify the engine
In the code, to check whether a trainer or Pokemon is used, is
done by comparing the value of `wCurOpponent` with `OPP_ID_OFFSET`
(which is 200). Instead of this logic, we simply check if the byte
`wIsTrainerBattle` is zero or one to indicate a trainer battle. We now
need to make the following modifications to a host of files. Open
[audio/play_battle_music.asm](https://github.com/pret/pokered/blob/master/audio/play_battle_music.asm#L16) and make the change,
```diff
...
.notGymLeaderBattle
	ld a, [wCurOpponent]
-	cp OPP_ID_OFFSET
-	jr c, .wildBattle
+	ld a, [wIsTrainerBattle]
+	and a
+	jr z, .wildBattle
        cp OPP_RIVAL3
        jr z, .finalBattle
...
```
Next open up [engine/battle/battle_transitions.asm](https://github.com/pret/pokered/blob/master/engine/battle/battle_transitions.asm#L84) and make the change,
```diff
...
GetBattleTransitionID_WildOrTrainer:
-	ld a, [wCurOpponent]
-	cp OPP_ID_OFFSET
-	jr nc, .trainer
+	ld a, [wIsTrainerBattle]
+	and a
+	jr nz, .trainer
	res 0, c
	ret
...
```
Next, open the file [engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/items/item_effects.asm#L945) and make the following modification.
```diff
...
	call PrintEndBattleText
; win money
	ld hl, MoneyForWinningText
	call PrintText
+
+	xor a
+	ld [wIsTrainerBattle], a
+	ld a, 1
+	ld [wWasTrainerBattle], a
+
	ld de, wPlayerMoney + 2
	ld hl, wAmountMoneyWon + 2
	ld c, $3
...
```
Head own down about 200 lines or so and make the change,
```diff
...
HandlePlayerBlackOut:
+	xor a
+	ld [wIsTrainerBattle], a
	ld a, [wLinkState]
	cp LINK_STATE_BATTLING
	jr z, .notSony1Battle
...
```
Continue down to `InitBattleCommon` which is around line 6780 and make the changes,
```diff
...
InitBattleCommon:
	ld a, [wMapPalOffset]
	push af
	ld hl, wLetterPrintingDelayFlags
	ld a, [hl]
	push af
	res 1, [hl]
	callfar InitBattleVariables
+	ld a, [wIsTrainerBattle]
+	and a
+	jp z, InitWildBattle
	ld a, [wEnemyMonSpecies2]
	sub OPP_ID_OFFSET
-	jp c, InitWildBattle
	ld [wTrainerClass], a
	call GetTrainerInformation
...
```
Next open, [engine/battle/wild_encounters.asm](https://github.com/pret/pokered/blob/master/engine/battle/wild_encounters.asm#L101) and add the following line,
```diff
...
	and a
	ret
.willEncounter
	xor a
+	ld [wIsTrainerBattle], a
	ret

INCLUDE "data/wild/probabilities.asm"
```
Next is, [home/trainers.asm](https://github.com/pret/pokered/blob/master/home/trainers.asm#L191)
```diff
...
	ld hl, wFlags_0xcd60
	res 0, [hl]                  ; player is no longer engaged by any trainer
	ld a, [wIsInBattle]
	cp $ff
-	jp z, ResetButtonPressedAndMapScript
+	jr z, EndTrainerBattleWhiteout
	ld a, $2
	call ReadTrainerHeaderInfo
	ld a, [wTrainerHeaderFlagBit]
	ld c, a
	ld b, FLAG_SET
	call TrainerFlagAction   ; flag trainer as fought
-	ld a, [wEnemyMonOrTrainerClass]
-	cp OPP_ID_OFFSET
-	jr nc, .skipRemoveSprite    ; test if trainer was fought (in that case skip removing the corresponding sprite)
+	ld a, [wWasTrainerBattle]
+	and a
+	jr nz, .skipRemoveSprite ; test if trainer was fought (in that case skip removing 
+				 ; the corresponding sprite)
+	ld a, [wCurMap]
+	cp POKEMON_TOWER_7F
+	jr z, .skipRemoveSprite ; the two 7f scripts call EndTrainerBattle manually after
+				; wIsTrainerBattle has been unset
	ld hl, wMissableObjectList
	ld de, $2
 	ld a, [wSpriteIndex]
 	call IsInArray              ; search for sprite ID
 	inc hl
 	ld a, [hl]
 	ld [wMissableObjectIndex], a   ; load corresponding missable object index and remove it
 	predef HideObject
 .skipRemoveSprite
+	xor a
+	ld [wWasTrainerBattle], a
 	ld hl, wd730
 	bit 4, [hl]
 	res 4, [hl]
 	ret nz
 
+EndTrainerBattleWhiteout:
+	xor a
+	ld [wIsTrainerBattle], a
+	ld [wWasTrainerBattle], a
+	; fallthrough to original routine
+
...
```
Head down a bit further to around and modify `InitBattleEnemyParameters`
```diff
...
InitBattleEnemyParameters::
 	ld a, [wEngagedTrainerClass]
 	ld [wCurOpponent], a
 	ld [wEnemyMonOrTrainerClass], a
-	cp OPP_ID_OFFSET
+	ld a, [wIsTrainerBattle]
+	and a
+	jr z, .noTrainer
 	ld a, [wEngagedTrainerSet]
-	jr c, .noTrainer
 	ld [wTrainerNo], a
 	ret
 .noTrainer
+	ld a, [wEngagedTrainerSet]
 	ld [wCurEnemyLVL], a
 	ret
...
```
And now to `EngageMapTrainer` and make the changes,
```diff
...
	add hl, de     ; seek to engaged trainer data
 	ld a, [hli]    ; load trainer class
 	ld [wEngagedTrainerClass], a
 	ld a, [hl]     ; load trainer mon set
+	bit 7, a
+	jr nz, .pokemon
+	ld [wEngagedTrainerSet], a
+	ld a, 1
+	ld [wIsTrainerBattle], a
+	jp PlayTrainerMusic
+.pokemon
+	and $7F
 	ld [wEngagedTrainerSet], a
+	xor a
+	ld [wIsTrainerBattle], a
 	jp PlayTrainerMusic
...
```

## Modify the Scripts for Rival
Finally, we need to modify all the scripts which handle the Rival
fights. We'll just go down the list. Start with
[scripts/OaksLab.asm](https://github.com/pret/pokered/blob/master/scripts/OaksLab.asm#L378)
```diff
...
OaksLabScript11:
 	ld a, [wd730]
 	bit 0, a
 	ret nz
 
 	; define which team rival uses, and fight it
+	ld a, 1
+	ld [wIsTrainerBattle], a
 	ld a, OPP_RIVAL1
 	ld [wCurOpponent], a
...
```
then
[scripts/Route22.asm](https://github.com/pret/pokered/blob/master/scripts/Route22.asm#L32)
```diff
...
	jr .asm_50eda
 .asm_50ee1
 	ld a, [hl]
 	ld [wTrainerNo], a
+	ld a, 1
+	ld [wIsTrainerBattle], a
 	ret
...
```
Head down a bit further and add,
```diff
...
Route22Script2:
 	ld a, [wIsInBattle]
 	cp $ff
 	jp z, Route22Script_50ece
+	xor a
+	ld [wIsTrainerBattle], a
 	ld a, [wSpritePlayerStateData1FacingDirection]
...
```
and farther down to add,
```diff
...
Route22Script5:
 	ld a, [wIsInBattle]
 	cp $ff
 	jp z, Route22Script_50ece
+	xor a
+	ld [wIsTrainerBattle], a
 	ld a, $2
...
```


[scripts/CeruleanCity.asm](https://github.com/pret/pokered/blob/master/scripts/CeruleanCity.asm#L157)
```diff
...
.Charmander
 	ld a, $9
 .done
 	ld [wTrainerNo], a
+	ld a, 1
+	ld [wIsTrainerBattle], a
 
 	xor a
 	ldh [hJoyHeld], a
	call CeruleanCityScript_1955d
 	ld a, $2
 	ld [wCeruleanCityCurScript], a
 	ret
 
 CeruleanCityScript2:
 	ld a, [wIsInBattle]
 	cp $ff
 	jp z, CeruleanCityScript_1948c
+	xor a
+	ld [wIsTrainerBattle], a
 	call CeruleanCityScript_1955d
 	ld a, $f0
...
```
[scripts/SSAnne2F.asm](https://github.com/pret/pokered/blob/master/scripts/SSAnne2F.asm#L115)
```diff
...
.Charmander
 	ld a, $3
 .done
 	ld [wTrainerNo], a
+	ld a, 1
+	ld [wIsTrainerBattle], a
 
 	call SSAnne2Script_61416
 	ld a, $2
 	ld [wSSAnne2FCurScript], a
 	ret
 
 SSAnne2Script2:
 	ld a, [wIsInBattle]
 	cp $ff
 	jp z, SSAnne2Script_613ab
+	xor a
+	ld [wIsTrainerBattle], a
 	call SSAnne2Script_61416
...
```
[scripts/PokemonTower2F.asm](https://github.com/pret/pokered/blob/master/scripts/PokemonTower2F.asm#L65)
```diff
...
PokemonTower2Script1:
 	ld a, [wIsInBattle]
 	cp $ff
 	jp z, PokemonTower2Script_604fe
+	xor a
+	ld [wIsTrainerBattle], a
 	ld a, $f0
 	ld [wJoyIgnore], a
...
```
and down a bit further
```diff
...
.Charmander
 	ld a, $6
 .done
 	ld [wTrainerNo], a
+	ld a, 1
+	ld [wIsTrainerBattle], a
 
 	ld a, $1
 	ld [wPokemonTower2FCurScript], a
...
```

[scripts/SilphCo7F.asm](https://github.com/pret/pokered/blob/master/scripts/SilphCo7F.asm#L200)
```diff
...
.asm_51cc0
 	ld [wTrainerNo], a
+	ld a, 1
+	ld [wIsTrainerBattle], a
 	ld a, $4
 	jp SilphCo7Text_51c10
 
 SilphCo7Script4:
 	ld a, [wIsInBattle]
 	cp $ff
 	jp z, SilphCo7Text_51c0c
+	xor a
+	ld [wIsTrainerBattle], a
 	ld a, $f0
...
```

[scripts/ChampionsRoom.asm](https://github.com/pret/pokered/blob/master/scripts/ChampionsRoom.asm#L85)
```diff
...
.saveTrainerId
 	ld [wTrainerNo], a
+	ld a, 1
+	ld [wIsTrainerBattle], a
 
 	xor a
 	ldh [hJoyHeld], a
 	ld a, $3
 	ld [wChampionsRoomCurScript], a
 	ret
 
 GaryScript3:
 	ld a, [wIsInBattle]
 	cp $ff
 	jp z, ResetGaryScript
+	xor a
+	ld [wIsTrainerBattle], a
 	call UpdateSprites
...
```

## Modify the Scripts for Snorlax
Lastly, we need to change the scripts for the Snorlax encounters so
make the changes to [scripts/Route12.asm](https://github.com/pret/pokered/blob/master/scripts/Route12.asm#L35)
```diff
...
	ld [wCurOpponent], a
 	ld a, 30
 	ld [wCurEnemyLVL], a
+	xor a
+	ld [wIsTrainerBattle], a
 	ld a, HS_ROUTE_12_SNORLAX
 	ld [wMissableObjectIndex], a
...
```
and [scripts/Route16.asm](https://github.com/pret/pokered/blob/master/scripts/Route16.asm#L35)
```diff
...
	ld [wCurOpponent], a
 	ld a, 30
 	ld [wCurEnemyLVL], a
+	xor a
+	ld [wIsTrainerBattle], a
 	ld a, HS_ROUTE_16_SNORLAX
 	ld [wMissableObjectIndex], a
...
```

