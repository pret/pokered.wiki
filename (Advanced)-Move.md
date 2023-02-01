This tutorial offers a collection of tutorials for implementing a variety of moves which have more complicated effects than those given in Pokemon Red/Blue.
If you haven't done so already, make sure you understand the basics of how to add new move to the game by following [Add a new (basic)
move](https://github.com/pret/pokered/wiki/Add-a-new-move). 
This is largely a work in progress, and if you've already implemented a more advanced move, feel free to add it to this tutorial.

**DISCLAIMER**: Keep in mind that modifcations to the battle engine could have unintended side effects.
Debugging attempts have been made, but there could always be oversights. 
If you discover any bugs with these implementations, please let me know on the Pret Discord channel (@Xillicis).

# Contents

1. [Moves that conditionally double power](#1-handling-fainted-pokemon)
   - [Double power effect](#double-power-effect)
   - [Payback](#payback)
   - [Assurance](#assurance)
   - [Venoshock](#venoshock)
2. [Fake out](#2-fake-out)

# 1. Moves that conditionally double power
These moves have a conditional effect of doubling the base power of the move. 
We will begin by first implementing the move effect and then on how to handle each condition for the listed moves. The structure of the following code assumes you will be implementing all of the moves
that have a double power effect. You will need to modify your code accordingly if you only want some 
of the new moves.

## Double power effect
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
You can use any available location with `const_skip`, but the order does matter in *some* cases. In our case, we keep in mind that the new move effect follows `TWINEEDLE_EFFECT`. All new moves in this tutorial will need to be added in following this tutorial: [Add a new
move](https://github.com/pret/pokered/wiki/Add-a-new-move) and make sure to set the move effect to
`DOUBLE_POWER_EFFECT`.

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
This new move effect must come at the end.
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

Assurance is a dark type move with power 60, accuracy 100%, and PP 10. The power of this move doubles if the target has already received damage that turn. 
This is similar to Payback, in that, the opponent needs to move first so that they receive damage from some secondary effect. 
In the base game this can happen in 3 situations:
1. The opponent receives damage from Poison, Burn, or Leech Seed. 
2. The opponent hurts itself in confusion.
3. The opponent receives damage from a move which inflicts recoil damage (e.g. Take Down, Submission, Double Edge).

Remark: In generation 1, poison, burn, and leech seed occurs immediately after the affected Pokemon's turn, hence Assurance works for these statuses.

We will start by making use of an unused bit in `wPlayerBattleStatus2` and `wEnemyBattleStatus2`. These variables hold bit information about the player's or enemy's status.
Open up [constants/battle_constants.ams](https://github.com/pret/pokered/blob/master/constants/battle_constants.asm#L89) and make the change,
```diff
...
	const PROTECTED_BY_MIST   ; 1
	const GETTING_PUMPED      ; 2 ; Focus Energy
-	const_skip                ; 3 ; unused
+	const RECEIVED_DAMAGE     ; 3 ; for checking Assurance
	const HAS_SUBSTITUTE_UP   ; 4
	const NEEDS_TO_RECHARGE   ; 5 ; Hyper Beam
...
```
We'll now add the check in the subroutine `DoublePowerEffect`.
Open [engine/battle/effects.asm](https://github.com/pret/pokered/blob/master/engine/battle/effects.asm#L968)
and assuming you have already implemented Payback, go ahead and add the following lines below that move effect,
```diff
...
	jr nz, .double
        jr .noDouble

.noPayback
+	cp ASSURANCE
+       jr nz, .noAssurance
+       ldh a, [hWhoseTurn]
+       and a
+       ld hl, wEnemyBattleStatus2
+       jr z, .playerUsedAssurance
+       ld hl, wPlayerBattleStatus2
+.playerUsedAssurance
+       bit RECEIVED_DAMAGE, [hl]
+       jr nz, .double
+       jr .noDouble
+
+.noAssurance

.noDouble
	xor a ; if no doubling, make sure the 'z' flag is set to zero
.double
        ret
...
```
The idea for this is simple, we first check if the move is Assurance, then determine who is using the move. Then check if the player has received damage based on the bit stored in either `wEnemyBattleStatus2` or `wPlayerBattleStatus2`. We also need to make sure this bit is set to 0 at the beginning of each turn. Open up [engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/battle/core.asm#L292) and add the following,
```diff
...
	call SaveScreenTilesToBuffer1
	xor a
	ld [wFirstMonsNotOutYet], a
-	ld a, [wPlayerBattleStatus2]
+	ld hl, wEnemyBattleStatus2
+	res RECEIVED_DAMAGE, [hl] ; reset the bit for start of turn
+       ld hl, wPlayerBattleStatus2
+       res RECEIVED_DAMAGE, [hl] ; reset the bit for start of turn
+       ld a, [hl]
	and (1 << NEEDS_TO_RECHARGE) | (1 << USING_RAGE) ; che     ck if the player is using Rage or needs to recharge
	jr nz, .selectEnemyMove
...
```
Now we need to work through the 3 different cases for setting the `RECEIVED_DAMAGE` bit. Now head down to around line 515 or so and add the following,
```diff
...
	ld a, BURN_PSN_ANIM
        call PlayMoveAnimation   ; play burn/poison animati
+	ldh a, [hWhoseTurn]
+       and a
+       ld hl, wPlayerBattleStatus2
+       jr z, .playerTakesDamage
+       ld hl, wEnemyBattleStatus2
+.playerTakesDamage
+       set RECEIVED_DAMAGE, [hl]
	pop hl
        call HandlePoisonBurnLeechSeed_DecreaseOwnHP

...
```
This accounts for Poison and Burn effects. Head down a few lines and add the following to account for Leech Seed,
```diff
...
	jr nc, .notLeechSeeded
        push hl
+	ld h, d 
+	ld l, e 
+	set RECEIVED_DAMAGE, [hl] 
        ldh a, [hWhoseTurn]
        push af
...
```
No for hitting oneself in confusion. 
There are two different subroutines which handle the confusion check, one for the player and one for the enemy.
They are `CheckPlayerStatusConditions` and `CheckEnemyStatusConditions`.
For the player, go down to around line 3470 or so, and add the following,
```diff
...
	cp 50 percent + 1 ; chance to hurt itself
        jr c, .TriedToUseDisabledMoveCheck
+	ld hl, wPlayerBattleStatus2
+	set RECEIVED_DAMAGE, [hl]
        ld hl, wPlayerBattleStatus1
        ld a, [hl]
...
```
For the enemy, go to around line 6050 and add the lines,
```diff
...
	cp $80
        jr c, .checkIfTriedToUseDisabledMove
+	ld hl, wEnemyBattleStatus2
+	set RECEIVED_DAMAGE, [hl]
        ld hl, wEnemyBattleStatus1
        ld a, [hl]
...
```
Finally, for recoil damage open up, [engine/battle/move_effects/recoil.asm](https://github.com/pret/pokered/blob/master/engine/battle/move_effects/recoil.asm#L3) and add the following,
```diff
RecoilEffect_:
	ldh a, [hWhoseTurn]
        and a
+	ld hl, wPlayerBattleStatus2
+	jr z, .whoRecoiled
+	ld hl, wEnemyBattleStatus2
+.whoRecoiled
+	set RECEIVED_DAMAGE, [hl]
        ld a, [wPlayerMoveNum]
        ld hl, wBattleMonMaxHP
...
```
And that covers all of the damaging effects. If you incorporated other new moves that would damage the Pokemon at the beginning of the turn, then you would also need to set the bit for Assurance.

## Venoshock
This move has double the base power if the opponent is Poisoned. It is easier to implement than the other two moves. 
Add the following additions to the subroutine `DoublePowerEffect`,
```diff
...
.noAssurance
+       cp VENOSHOCK
+       jr nz, .noVenoshock
+       ld hl, wEnemyMonStatus
+       ldh a, [hWhoseTurn]
+       and a
+       jr z, .checkPoisonCondition
+       ld hl, wBattleMonStatus
+.checkPoisonCondition
+       ld a, [hl]
+       and (1 << PSN)
+       jr nz, .double
+       jr .noDouble

+.noVenoshock

.noDouble
        xor a ; if no doubling, make sure the 'z' flag is set to zero
.double
        ret
...
```
This code loads in the opponents status and checks if they are poisoned. That's all for Venoshock.

# 2. Fake out

