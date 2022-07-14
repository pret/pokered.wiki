# Bugs and Glitches

These are known bugs and glitches in the original Pokémon Red and Blue games: code that clearly does not work as intended, or that only works in limited circumstances but has the possibility to fail or crash.

Fixes are written in the `diff` format. If you've used Git before, this should look familiar:

```diff
 this is some code
-delete red - lines
+add green + lines
```
Fixes in the [multi-player battle engine](#multi-player-battle-engine) category will break compatibility with standard Pokémon Red/Blue/Yellow for link battles, unless otherwise noted.

## Contents
- [Multi-player battle engine](#multi-player-battle-engine)
  - [Moves that have 100% accuracy will miss in 1/256 uses](#moves-that-have-100-accuracy-will-miss-in-1256-uses)
  - [Focus Energy quarters the critical hit chance instead of doubling it when used](#focus-energy-quarters-the-critical-hit-chance-instead-of-doubling-it-when-used)
  - [Substitute may leave the user with 0 HP after it's used](#substitute-may-leave-the-user-with-0-hp-after-its-used)
- [Single-player battle engine](#single-player-battle-engine)
  - [CoolTrainerFAI switches all the time at 10-20% health instead of 25%](#cooltrainerfai-switches-all-the-time-at-10-20%-health-instead-of-25)
- [Game engine](#game-engine)
  - [Cinnabar Island's left-facing shore tiles point to invalid Pokémon](#cinnabar-islands-left-facing-shore-tiles-point-to-invalid-pokémon)
  - [`wd372` isn't cleared when starting a new game at the Cycling Road](#wd372-isnt-xleared-when-starting-a-new-game-at-the-cycling-road)
- [Text](#text)
  - [The text used by Prof. Oak when he gives you 5 Pokéballs overwrites the second line with the last line](#the-text-used-by-prof-oak-when-he-gives-you-5-pokéballs-overwrites-the-second-line-with-the-last-line)
- [Internal engine routines](#internal-engine-routines)
  - [Saves corrupted by mid-save shutoff are not handled](#saves-corrupted-by-mid-save-shutoff-are-not-handled)


## Multi-player battle engine


### Moves that have 100% accuracy will miss in 1/256 uses

Moves that are coded as having 100% accuracy, due to an oversight in the game's accuracy checking code, will miss roughly 0.4% of the time making the accuracy in reality ~99.6%.

**Fix:** Edit `.doAccuracyCheck` in [engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/battle/core.asm):

```diff
.doAccuracyCheck
; if the random number generated is greater than or equal to the scaled accuracy, the move misses
; note that this means that even the highest accuracy is still just a 255/256 chance, not 100%

+	; The following snippet is taken from Pokemon Crystal, it fixes the above bug.
+	ld a, b
+	cp $FF ; Is the value $FF?
+	ret z ; If so, we need not calculate, just so we can fix this bug.

	call BattleRandom
	cp b
	jr nc, .moveMissed
	ret
```


### Focus Energy quarters the critical hit chance instead of doubling it when used

Focus Energy quarters the critical hit chance when it should be quadrupling the critical hit chance instead because the bits are being shifted in the wrong direction for the effect to work properly.

**Fix:** Edit `CriticalHitTest` in [engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/battle/core.asm):

```diff
-	jr nz, .focusEnergyUsed      ; bug: using focus energy causes a shift to the right instead of left,
-	                             ; resulting in 1/4 the usual crit chance
+	jr nz, .focusEnergyUsed
	sla b                        ; (effective (base speed/2)*2)
	jr nc, .noFocusEnergyUsed
	ld b, $ff                    ; cap at 255/256
	jr .noFocusEnergyUsed
.focusEnergyUsed
-	srl b
+	sla b
```


### Substitute may leave the user with 0 HP after it's used

Due to an oversight in the substitute health-checking code, in rare circumstances it may leave the user with 0 HP after the substitute is raised.

**Fix:** Edit `SubstituteEffect_` in [engine/battle/move_effects/substitute.asm](https://github.com/pret/pokered/blob/master/engine/battle/move_effects/substitute.asm):

```diff
	ld a, [hld]
; subtract [max hp / 4] to current HP
	sub b
	ld d, a
	ld a, [hl]
	sbc 0
	pop bc
	jr c, .notEnoughHP ; underflow means user would be left with negative health
-                           ; bug: since it only branches on carry, it will possibly leave user with 0 HP
+	jr z, .notEnoughHP
```


## Single-player battle engine


### CoolTrainerFAI switches all the time at 10-20% health instead of 25%

Due to a bug in the CoolTrainerFAI routines, the CooltrainerF AI will always switch when their current Pokémon out has between 10-20% health rather than only 25% of the time.

**Fix:** Edit [engine/battle/trainer_ai.asm](https://github.com/pret/pokered/blob/master/engine/trainer_ai.asm):

```diff
	; The intended 25% chance to consider switching will not apply.
	; Uncomment the line below to fix this.
	cp 25 percent + 1
-	; ret nc
+	ret nc
```


## Game engine


### Cinnabar Island's left-facing shore tiles point to invalid Pokémon

Due to an oversight in the localizations of Red/Blue/Yellow, the left-facing shore tiles of Cinnabar Island will allow players to encounter Pokémon from a glitched table rather than the normal table for the route. This oversight [was responsible for the discovery of Missingno.](https://github.com/pret/pokered/wiki/Trivia) as well as other various glitch Pokémon.

**Fix:** Edit [engine/battle/wild_encounters.asm](https://github.com/pret/pokered/blob/master/engine/battle/wild_encounters.asm):

```diff
.next
; determine if wild pokemon can appear in the half-block we're standing in
; is the bottom right tile (9,9) of the half-block we're standing in a grass/water tile?
-	hlcoord 9, 9
+	hlcoord 8, 9
```


### `wd372` isn't cleared when starting a new game at the Cycling Road

Due to an oversight, the game doesn't clear `wd372` when you start a game with your previous save at the Cycling Road. This is a leftover from development when `wd372` was responsible for holding various debug flags.

**Fix:** Edit `SetDefaultNames` in [engine/movie/oak_speech/oak_speech.asm](https://github.com/pret/pokered/blob/master/engine/movie/oak_speech/oak_speech.asm):

```diff
 SetDefaultNames:
 	ld a, [wLetterPrintingDelayFlags]
 	push af
 	ld a, [wOptions]
 	push af
+IF DEF(_DEBUG)
 	ld a, [wd732]
 	push af
+ENDC
 	ld hl, wPlayerName
... 
 	call FillMemory
+IF DEF(_DEBUG)
 	pop af
 	ld [wd732], a
+ENDC
 	pop af
 	ld [wOptions], a
 	pop af
 	ld [wLetterPrintingDelayFlags], a
```


## Text


### The text used by Prof. Oak when he gives you 5 Pokéballs overwrites the second line with the last line

Due to an oversight when translating the text for Prof. Oak in English Red/Blue, the last line of text used after you speak to Prof. Oak when you get your 5 Pokéballs overwrites the previous line.

**Fix:** Edit [text/OaksLab.asm](https://github.com/pret/pokered/blob/master/text/OaksLab.asm):

```diff
	para "Just throw a #"
	line "BALL at it and try"
-	line "to catch it!"
+	cont "to catch it!"
```


## Internal engine routines


### Saves corrupted by mid-save shutoff are not handled

This allows Pokémon to be duplicated, among other effects. It does not have a simple and accurate fix. A fix would involve redesigning parts of the save system for Pokémon boxes.
