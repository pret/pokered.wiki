In RBY, there are three unused entries for a Professor Oak fight, each based on the starter the player picks. However, in the final game, this was removed. This tutorial restores it, adapting from a commit I produced for my own ROM Hack [here](https://github.com/PlagueVonKarma/kep-hack/commit/d31edda1da4a59ffd31f26ea7ae4c1ef3458fed6). 

In this tutorial, we will be adding Professor Oak to Route 1. In the interests of consistency, I had Oak pick his team in a similar way to the Rival. Therefore, he will look at the Rival's stored choice, and then choose the starter that is good against him. By process of elimination, this means he'll pick the starter that was left behind at the lab, which seems thematically appropriate. 

## Contents
- [Laying down the groundwork](#laying-down-the-groundwork)
- [Let him speak!](#let-him-speak)
- [Placing the Professor](#placing-the-professor)
- [Extra: Making Oak a post-game fight](#extra-making-oak-a-post-game-fight)
- [Conclusion](#conclusion)

## Laying down the groundwork
In `scripts/Route 1.asm`, at the top...
```diff
Route1_Script:
	jp EnableAutoTextBoxDrawing
+	ld hl, Route1_ScriptPointers
+	ld a, [wRoute1CurScript]
+	jp CallFunctionInTable

Route1_TextPointers:
	dw Route1Text1
	dw Route1Text2
	dw Route1Text3
+	dw Route1OakText
```

Now to add the actual script! Put this at the end of `scripts/Route 1.asm`. There's also a neat Yes/No function so the player can prepare.
```diff
+Route1OakText:
+	text_asm
+	ld hl, OakBeforeBattleText
+	call PrintText

+	call YesNoChoice ; this whole bit doesn't work for some reason
+	ld a, [wCurrentMenuItem]
+	and a
+	jr nz, .refused
+	
+	ld hl, OakYes
+	call PrintText
+	ld c, BANK(Music_MeetMaleTrainer)
+	ld a, MUSIC_MEET_MALE_TRAINER
+	call PlayMusic

+	ld hl, wd72d
+	set 6, [hl]
+	set 7, [hl]
	
+	call Delay3
+	ld a, OPP_PROF_OAK
+	ld [wCurOpponent], a

+	; select which team to use during the encounter
+	ld a, [wRivalStarter]
+	cp STARTER2
+	jr nz, .NotSquirtle
+	ld a, $3
+	jr .done
+.NotSquirtle
+	cp STARTER3
+	jr nz, .Charmander
+	ld a, $1
+	jr .done
+.Charmander
+	ld a, $2
+.done
+	ld [wTrainerNo], a
+	ld a, 1
+	ld [wIsTrainerBattle], a

+	ld a, $2
+	ld [wRoute1CurScript], a
	
+	ld hl, OakDefeatedText
+	ld de, OakWonText
+	call SaveEndBattleTextPointers
+	jp TextScriptEnd

+OakBeforeBattleText:
+	text_far _OakBeforeBattleText
+	text_end

+OakDefeatedText:
+	text_far _OakDefeatedText
+	text_end

+OakWonText:
+	text_far _OakWonText
+	text_end
```

## Let him speak!
If you try to load Oak now, he will just speak in glitch, as he has no text. Let's add that in!

In `text/Route 1.asm`, chuck this in at the end. Edit at your leisure - I'm terrible at this part. Note that the limit of characters per line is 18!
```diff
+_OakBeforeBattleText::
+	text "OAK: Oh, my!"
+	
+	para "It seems you"
+	line "caught me during"
+	cont "during my lunch"
+	cont "hour!"
	
+	para "<PLAYER>, you"
+	line "have truly come"
+	cont "into your own!"
	
+	para "Your #MON"
+	line "LEAGUE challenge"
+	cont "has reignited"
+	cont "a spirit that"
+	cont "left me a long"
+	cont "time ago..."
	
+	para "How about we"
+	line "spar a bit?"
+	cont "What say you?"
	
+	done

+_OakDefeatedText::
+	text "Hmm..."
+	
+	para "I still have a"
+	line "lot to learn!"
+	prompt

+_OakWonText::
+	text "Back in my day,"
+	line "I was a serious"
+	cont "TRAINER!"
+	prompt
```

## Placing the Professor
You have him functioning now, but you'll need to actually place him somewhere!

In `data/maps/objects/Route 1.asm`...
```diff
def_object_events
	object_event  5, 24, SPRITE_YOUNGSTER, WALK, UP_DOWN, 1 ; person
	object_event 15, 13, SPRITE_YOUNGSTER, WALK, LEFT_RIGHT, 2 ; person
+	object_event 10, 25, SPRITE_OAK, STAY, RIGHT, 4 ; oak

def_warps_to ROUTE_1
```

And that's it! You now have Prof. Oak restored.

# Extras
There's a lot you can do with Oak, so let's go over a few more bits.

## Making Oak a post-game fight
With how strong Oak's team is, it's commonly theorised that Oak was to be a post-game boss fight. In my implementation, I had it so his Route 1 appearance was hidden until you beat the Rival, so you could see and talk to him in the post-game. Here's how that works!

In `constants/hide_show_constants.asm`...
```diff
+	const HS_ROUTE_1_OAK				; EB
DEF NUM_HS_OBJECTS EQU const_value
```
Put this at the end of the file. 

In `data/maps/hide_show_constants.asm`...
```diff
dw NoHS
	dw SaffronCityHS
	dw NoHS
-	dw NoHS
+	dw Route1HS
	dw Route2HS
	dw NoHS
	dw Route4HS

...

+Route1HS:
+	db ROUTE_1, $03, HIDE ; PROF OAK fight. To test, change to SHOW. - PvK
assert_table_length NUM_HS_OBJECTS + 1
```
This basically "turns on" the ability to hide and show sprites on the map. 

In `ram/wram.asm`...
```diff
wRoute5GateCurScript:: db
wPowerPlantCurScript:: ; overload
wRoute7GateCurScript:: db
-	ds 1
+wRoute1CurScript:: db
wSSAnne2FCurScript:: db
wSeafoamIslandsB3FCurScript:: db
```

With this, you've now set Oak up for being shown and hidden as needed. Now, you'll want to have him switched on by some event. 

In my case, I did it like the Cerulean Cave Guard, at the same time in fact. To do this, go to `scripts/HallOfFame.asm`...
```diff
ld a, HS_CERULEAN_CAVE_GUY
	ld [wMissableObjectIndex], a
	predef HideObject
+	ld a, HS_ROUTE_1_OAK
+	ld [wMissableObjectIndex], a
+	predef ShowObject
	ld a, $2
	ld [wHallOfFameCurScript], a
	ret
```
This'll have Oak show himself right after you beat the Rival and see the end credits.

# Make Oak play the Champion theme
Bit awkward having just a trainer battle theme, innit? 

In `audio/play_battle_audio.asm`...
```diff
.notGymLeaderBattle
	ld a, [wCurOpponent]
	cp OPP_ID_OFFSET
	jr c, .wildBattle
	cp OPP_LORELEI ; elite four now play the gym leader battle theme
	jr z, .Elite4Battle
	cp OPP_BRUNO
	jr z, .Elite4Battle
	cp OPP_AGATHA
	jr z, .Elite4Battle
+	cp OPP_PROF_OAK ; may as well, right?
+	jr z, .finalBattle 
```
This is amongst a ton of silly cp functions, as long as it's something like that you're fine.

## Conclusion
And that's that! There is definitely a few other things you could do, such as;
* Improving Oak's team. You'll be looking for `data/trainers/parties.asm`. You could also implement the special moves function that pokeyellow uses if you're crazy.
* Giving him dedicated AI using items; you'll be looking for using `engine/battle/trainer_ai.asm`.

Hope this helps!