In this tutorial we will add a new trainer to the map. Specifically, we will add a ``YOUNGSTER`` to ``ROUTE_1``. We start by defining the event for when we beat this trainer so that we cannot fight him again:

## [constants\event_constants.asm](https://github.com/pret/pokered/blob/master/constants/event_constants.asm)

``` diff
...
; Pallet Town events
	const_def
	const EVENT_FOLLOWED_OAK_INTO_LAB
-	const_skip 2
+	const_skip 1
+	const EVENT_BEAT_ROUTE_1_TRAINER_0
	const EVENT_HALL_OF_FAME_DEX_RATING
	const_skip 2
	const EVENT_PALLET_AFTER_GETTING_POKEBALLS
...
```
We now would like to place the character into the game map. 

## [data\maps\objects\Route1.asm](https://github.com/pret/pokered/blob/master/data/maps/objects/Route1.asm)

``` diff
...
	def_object_events
	object_event  5, 24, SPRITE_YOUNGSTER, WALK, UP_DOWN, 1 ; person
	object_event 15, 13, SPRITE_YOUNGSTER, WALK, LEFT_RIGHT, 2 ; person
+	object_event 10, 20, SPRITE_YOUNGSTER, STAY, RIGHT, 4, OPP_YOUNGSTER, 1

	def_warps_to ROUTE_1
...
```
The first two numbers after `object_event` are the `x` and `y` coordinates where the trainer will appear. We count tiles from the top left tile of the map. That is, the top left tile of the map is represented by `0, 0`. So this new trainer will appear `10` tiles to the right and `20` tiles down.

 `SPRITE_YOUNGSTER` indicates that the Youngster overworld sprite is used. The overworld sprites graphics are found in [gfx\sprites](https://github.com/pret/pokered/tree/master/gfx/sprites) (the graphics itself) and [gfx\sprites.asm](https://github.com/pret/pokered/tree/master/gfx/sprites.asm) (the graphics in-game memory), the constants are found in [constants\sprite_constants.asm](https://github.com/pret/pokered/tree/master/constants/sprite_constants.asm) and the `SpriteSheetPointerTable` are found in [data\sprites\sprites.asm](https://github.com/pret/pokered/tree/master/data/sprites/sprites.asm). 

`STAY` indicates that the NPC character will not move and `RIGHT` indicates the direction the trainer faces. The `4` after `RIGHT` indicates that this is the fourth object defined. 

`OPP_<trainer class>` determines the trainer class, so we use `OPP_YOUNGSTER` for adding the Youngster. Lastly,
the number after `OPP_YOUNGSTER` indicates which team this trainer will use and can be found in [data\trainers\parties.asm](https://github.com/pret/pokered/blob/master/data/trainers/parties.asm). Specifically, this will be the team of the first Youngster in that file.

Writing "Challenge to Battle", Defeated and Post Battle texts:

## [text\Route1.asm](https://github.com/pret/pokered/blob/master/text/Route1.asm)

``` diff
...
	line "PALLET TOWN -"
	cont "VIRIDIAN CITY"
	done

+_Route1BattleText1::
+	text "Hi! I like shorts!"
+	line "They're comfy and"
+	cont "easy to wear!"
+	done

+_Route1EndBattleText1::
+	text "BEEEH!"
+	line "Wrong!"
+	prompt

+_Route1AfterBattleText1::
+	text "I lost, but I'm"
+	line "training hard to"
+	cont "defeated you in"
+       cont "the next round!"
+	done
```

Now, add `_Route1BattleText1`,`_Route1EndBattleText1` and `_Route1AfterBattleText1` to the game's memory in [scripts\Route1.asm](https://github.com/pret/pokered/blob/master/scripts/Route1.asm).

In case of `Route1`, also we need to add `<map>TrainerHeaders`, `<map>_ScriptPointers` and write a `w<map>CurScript` in [ram\wram.asm](https://github.com/pret/pokered/blob/master/ram/wram.asm).

The number after `EVENT_BEAT_ROUTE_1_TRAINER_0` determines the range to trainer see the player. This means that will be `4` the max to `UP`, `DOWN` and `RIGHT`, and `5` the max to `LEFT`.

## [scripts\Route1.asm](https://github.com/pret/pokered/blob/master/scripts/Route1.asm)

``` diff
Route1_Script:
-	jp EnableAutoTextBoxDrawing
+	call EnableAutoTextBoxDrawing
+	ld hl, Route1TrainerHeaders
+	ld de, Route1_ScriptPointers
+	ld a, [wRoute1CurScript]
+	call ExecuteCurMapScriptInTable
+	ld [wRoute1CurScript], a
+	ret

+Route1_ScriptPointers:
+	dw CheckFightingMapTrainers
+	dw DisplayEnemyTrainerTextAndStartBattle
+	dw EndTrainerBattle

Route1_TextPointers:
	dw Route1Text1
	dw Route1Text2
	dw Route1Text3
+	dw Route1Text4

+Route1TrainerHeaders:
+	def_trainers 2
+Route1TrainerHeader0:
+	trainer EVENT_BEAT_ROUTE_1_TRAINER_0, 4, Route1BattleText1, Route1EndBattleText1, Route1AfterBattleText1
+	db -1 ; end

Route1Text1:
	text_asm
...
...
Route1Text3:
	text_far _Route1Text3
	text_end

+Route1Text4:
+	text_asm
+	ld hl, Route1TrainerHeader0
+	call TalkToTrainer
+	jp TextScriptEnd

+Route1BattleText1:
+	text_far _Route1BattleText1
+	text_end

+Route1EndBattleText1:
+	text_far _Route1EndBattleText1
+	text_end

+Route1AfterBattleText1:
+	text_far _Route1AfterBattleText1
+	text_end
```

## [ram\wram.asm](https://github.com/pret/pokered/blob/master/ram/wram.asm)

``` diff
...
	ds 1
wBluesHouseCurScript:: db
wViridianCityCurScript:: db
-	ds 2
+wRoute1CurScript:: db
+	ds 1
wPewterCityCurScript:: db
wRoute3CurScript:: db
wRoute4CurScript:: db
...
```
