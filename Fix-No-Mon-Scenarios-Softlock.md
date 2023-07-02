1. No spawn Pokémon if the player not have any mon.

## TryDoWildEncounter in [engine\battle\wild_encounter.asm](https://github.com/pret/pokered/blob/master/engine/battle/wild_encounters.asm)

``` diff
; try to initiate a wild pokemon encounter
; returns success in Z
TryDoWildEncounter:
+	ld a, [wPartyCount]
+	and a
+	jp z, .CantEncounter
	ld a, [wNPCMovementScriptPointerTableNum]
	and a
	ret nz
...
```

2. Can't heal party if the player not have any mon.

## DisplayPokemonCenterDialogue_ in [engine\events\pokecenter.asm](https://github.com/pret/pokered/blob/master/engine/events/pokecenter.asm)

``` diff
DisplayPokemonCenterDialogue_::
	call SaveScreenTilesToBuffer1 ; save screen
	ld hl, PokemonCenterWelcomeText
	call PrintText
+	ld a, [wPartyCount]
+	and a
+	jp z, .naotenho
	ld hl, wd72e
	bit 2, [hl]
	set 1, [hl]
...
...
	ld hl, PokemonCenterFarewellText
	call PrintText
	jp UpdateSprites
+.naotenho
+	ld hl, TemPokemonOuNao
+	jp PrintText

+TemPokemonOuNao:
+	text_far _TemPokemonOuNao
+	text_end

PokemonCenterWelcomeText:
	text_far _PokemonCenterWelcomeText
...
```

## [data\text\text_4.asm](https://github.com/pret/pokered/blob/master/data/text/text_4.asm)

``` diff
...
_NeedYourPokemonText::
	text "OK. We'll need"
	line "your #MON."
	done

+_TemPokemonOuNao::
+	text "You don't have"
+	line "any #MON!"
+	done

_PokemonFightingFitText::
	text "Thank you!"
	line "Your #MON are"
...
```
3.1. Trainers: don't engage a trainer when not have mon.

## CheckFightingMapTrainers in [home\trainers.asm](https://github.com/pret/pokered/blob/master/home/trainers.asm)

``` diff
...
; checks if any trainers are seeing the player and wanting to fight
CheckFightingMapTrainers::
IF DEF(_DEBUG)
	call DebugPressedOrHeldB
	jr nz, .trainerNotEngaging
ENDC
+	ld a, [wPartyCount]
+	and a
+	jp z, .trainerNotEngaging
	call CheckForEngagingTrainers
	ld a, [wSpriteIndex]
	cp $ff
...
```

3.2 When talk to a trainer, display your `AfterBattleText` instead start battle

``` diff
TalkToTrainer::
	call StoreTrainerHeaderPointer
	xor a
	call ReadTrainerHeaderInfo     ; read flag's bit
	ld a, $2
	call ReadTrainerHeaderInfo     ; read flag's byte ptr
+	ld a, [wPartyCount]
+	and a
+	jr z, .SeNaoTemMonAfterBattleText
	ld a, [wTrainerHeaderFlagBit]
	ld c, a
	ld b, FLAG_TEST
	call TrainerFlagAction      ; read trainer's flag
	ld a, c
	and a
	jr z, .trainerNotYetFought     ; test trainer's flag
+.SeNaoTemMonAfterBattleText
	ld a, $6
	call ReadTrainerHeaderInfo     ; print after battle text
	jp PrintText
...
```