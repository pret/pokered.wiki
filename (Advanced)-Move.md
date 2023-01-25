This tutorial offers a collection of tutorials for implementing a variety of moves which have more complicated effects than those given in Pokemon Red/Blue.
If you haven't done so already, make sure you understand the basics of how to add new move to the game by following [Add a new (basic)
move](https://github.com/pret/pokered/wiki/Add-a-new-move). 

**DISCLAIMER**: Keep in mind that modifications to the battle engine could have unintended side effects.
Debugging attempts have been made, but there could always be oversights. 
If you discover any bugs with these implementations, please let me know on the Pret Discord channel (@Xillicis).

This is largely a work in progress, and if you've already implemented a more advanced move, feel free to add it to this tutorial.

# Contents

1. [Moves that conditionally double power](#1-handling-fainted-pokemon)
   - [Payback](#payback)
   - [Assurance](#assurance)
   - [Venoshock](#venoshock)
2. [Fake out](#2-fake-out)

# 1. Moves that conditionally double power
These moves have a conditional effect of doubling the base power of the move. 
We will begin by first implementing the move effect and then on how to handle each condition for the listed moves. 

To start, we will define our new move effect as `DOUBLE_POWER_EFFECT`.
Open up [constants/move_effect_constants.asm](https://github.com/pret/pokered/blob/master/constants/move_effect_constants.asm#L85) and add the new effect towards the bottom,
```diff
...
	const CONFUSION_SIDE_EFFECT      ; $4C
	const TWINEEDLE_EFFECT           ; $4D
-	const_skip                       ; $4E
+	const DOUBLE_POWER_EFFECT        ; $4E
	const SUBSTITUTE_EFFECT          ; $4F
	const HYPER_BEAM_EFFECT          ; $50
...
```
You can use any available location with `const_skip`, but the order does matter in *some* cases. In our case, we keep in mind that the new move effect follows `TWINEEDLE_EFFECT`.
Now we will add the pointer to the new move effect.
Open up [data/moves/effects_pointers.asm](https://github.com/pret/pokered/blob/master/data/moves/effects_pointers.asm#L81)
and make the change,
```diff
...
	dw ConfusionSideEffect       ; CONFUSION_SIDE_EFFECT
	dw TwoToFiveAttacksEffect    ; TWINEEDLE_EFFECT
-	dw NULL                      ; unused effect
+	dw DoublePowerEffect         ; DOUBLE_POWER_EFFECT
	dw SubstituteEffect          ; SUBSTITUTE_EFFECT
	dw HyperBeamEffect           ; HYPER_BEAM_EFFECT
...
```
Again, notice that this move effect comes after `TWINEEDLE_EFFECT`.
Next open up
[data/battle/special_effects.asm](https://github.com/pret/pokered/blob/master/data/battle/special_effects.asm#L18)
and add the following line
```diff
...
	db JUMP_KICK_EFFECT
	db RECOIL_EFFECT
+	db DOUBLE_POWER_EFFECT
	; fallthrough
SpecialEffectsCont:
; damaging moves whose effect is executed prior to damage calculation
...
```
This new move effect should come at the end.
Lastly, we'll create an empty subroutine `DoublePowerEffect`, which will be filled depending on the moves you want to add.
Open up [engine/battle/effects.asm](https://github.com/pret/pokered/blob/master/engine/battle/effects.asm#L968)
```diff
...
	ld [hl], a ; set Twineedle's effect to poison effect
	jr .saveNumberOfHits

+DoublePowerEffect:
+       ; Determine what move is being used
+       ldh a, [hWhoseTurn]
+       and a
+       ld hl, wPlayerSelectedMove
+       jr z, .gotTheMove
+       ld hl, wEnemySelectedMove
+.gotTheMove
+       ld a, [hl]
+
+       ret

FlinchSideEffect:
	call CheckTargetSubstitute
	ret nz
...
```
You can put this subroutine anywhere in the `effects.asm` but we put it after the `TwoToFiveAttacksEffect` for clarity.
As we may want to implement many moves that have this effect, we first determine who is using the move. We load register `a` with the value 
stored in `hWhoseTurn`. If that value is 0, then the player used the move; otherwise, the enemy used the move.
The purpose of this subroutine is to determine whether the base power should be doubled. 
This will be done through the `z` flag. If `z` is 0, then t he base power will not be doubled. 
If `z` is 1, then we do double the base power.

## Payback

The first move we implement with this new move effect is Payback. Payback is a dark
type move introduced in generation IV which has a base power 50 with
the effect that, if the opponent attacks first, then the base power is doubled.
This doubling also applies if the opponent uses an item or switches Pokemon. 

If you haven't done so already, go ahead and add the `DARK` type to the
game by following this tutorial: [Add a new type](https://github.com/pret/pokered/wiki/Add-a-new-Type).
Then go ahead add the move `PAYBACK` by following this tutorial: [Add a new
move](https://github.com/pret/pokered/wiki/Add-a-new-move) but give it
the move effect, `DOUBLE_POWER_EFFECT`. 

In order to track who used a move first, we will define a new variable in [ram/wram.asm](https://github.com/pret/pokered/blob/master/ram/wram.asm#L1277) called `wBattleInformation`,
```diff
...
; bit 0 - toxic
; bit 1 - light screen
; bit 2 - reflect
; bit 3 - transformed
wPlayerBattleStatus3:: db

+; bit 0 - Player went first
+wBattleInformation:: db

; always 0
wEnemyStatsToDouble:: db
...
```
This variable can be used for other moves in the future.

Next define the following constant in [constants/battle_constants.asm](https://github.com/pret/pokered/blob/master/constants/battle_constants.asm#L100)
```diff
...
	const HAS_LIGHT_SCREEN_UP ; 1
        const HAS_REFLECT_UP      ; 2
        const TRANSFORMED         ; 3


+; wBattleInformation bit flags
+       const_def
+       const PLAYER_WENT_FIRST ; 0 ; If 1, then player went first
```
Thus, if the first bit of `wBattleInformation` is 0, then we know the
enemy went first. If the bit is 1, then the player went first. Open up [engine/battle/effects.asm](https://github.com/pret/pokered/blob/master/engine/battle/effects.asm#L968) and added the following to the subroutine `DoublePowerEffect`,
```diff
DoublePowerEffect:
        ; Determine what move is being used
        ldh a, [hWhoseTurn]
        and a
        ld hl, wPlayerSelectedMove
	jr z, .gotTheMove
        ld hl, wEnemySelectedMove
.gotTheMove
        ld a, [hl]

+cp PAYBACK
+       jr nz, .noPayback
+       ld hl, wBattleInformation
+       ldh a, [hWhoseTurn]
+       and a
+       jr nz, .enemyUsedPayback
+
+.playersUsedPayback
+	bit PLAYER_WENT_FIRST, [hl]
+	; if player went first, then no double
+       jr nz, .noDouble
+	inc a ; this turns off the "z" flag since register "a" won't be zero
+       jr .double
+.enemyUsedPayback
+	bit PLAYER_WENT_FIRST, [hl]
+	; if the player did not go first, there shouldn't be a double
+       jr nz, .double
+	jr .noDouble
+
+.noPayback
+
+.noDouble
+	xor a ; this assures us that the z flag is set
+.double
	ret
```

Now we move onto incorporating the effect into the engine. Open up
[engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/battle/core.asm#L413)
and add the lines,
```diff
...
	jr c, .enemyMovesFirst
	jr .playerMovesFirst
.enemyMovesFirst
+	ld hl, wBattleInformation
+	res PLAYER_WENT_FIRST, [hl]
	ld a, $1
	ldh [hWhoseTurn], a
...
```
Head down a little bit more and add the following lines,
```diff
...
	call CheckNumAttacksLeft
        jp MainInBattleLoop
.playerMovesFirst
+	ld hl, wBattleInformation
+	set PLAYER_WENT_FIRST, [hl]
	call ExecutePlayerMove
        ld a, [wEscapedFromBattle]
...
```
We now know if the player or the enemy went first based on the bit in
`wBattleInformation`. Now we will modify the subroutine
`CalculateDamage`. Head to about line 4432 and add the following,
```diff
...
	jr z, .effect
        ld a, [wEnemyMoveEffect]
.effect

+	cp DOUBLE_POWER_EFFECT
+	jr nz, .powerDone
+       push bc
+       call JumpMoveEffect ; this modifies the bc and hl registers
+       pop bc
+       jr z, .powerDone
+.doubleThePower
+       sla d
+
+.powerDone

; EXPLODE_EFFECT halves defense.
        cp EXPLODE_EFFECT
        jr nz, .ok
...
```

**DISCLAIMER**: Further testing is required to check if payback
applies double damage when the opponent uses an item or switches
Pokemon.

## Assurance

## Venoshock

# 2. Fake out

