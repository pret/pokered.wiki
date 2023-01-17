In this tutorial we will implement the move Payback. Payback is a dark
type move introduced in generation IV which has a base power 50 with
the effect that, if the opponent attacks first, then the base power is doubled.
This doubling also applies if the opponent uses an item or switches Pokemon. 

If you haven't done so already, go ahead and add the `DARK` type to the
game by following this tutorial: [Add a new type](https://github.com/pret/pokered/wiki/Add-a-new-Type).

Then go ahead add the move `PAYBACK` by following this tutorial: [Add a new
move](https://github.com/pret/pokered/wiki/Add-a-new-move) but give it
the move effect, `PAYBACK_EFFECT`. The goal is to implement this new
effect.

Open up [constants/move_effect_constants.asm](https://github.com/pret/pokered/blob/master/constants/move_effect_constants.asm#L85) and add the new effect towards the bottom,
```diff
...
	const CONFUSION_SIDE_EFFECT      ; $4C
	const TWINEEDLE_EFFECT           ; $4D
-	const_skip                       ; $4E
+	const PAYBACK_EFFECT             ; $4E
	const SUBSTITUTE_EFFECT          ; $4F
	const HYPER_BEAM_EFFECT          ; $50
...
```
If you already have a move effect in that position, find another `const_skip` to replace.
Next open up
[data/battle/special_effects.asm](https://github.com/pret/pokered/blob/master/data/battle/special_effects.asm#L18)
and add the following line
```diff
...
	db JUMP_KICK_EFFECT
	db RECOIL_EFFECT
+	db PAYBACK_EFFECT
	; fallthrough
SpecialEffectsCont:
; damaging moves whose effect is executed prior to damage calculation
...
```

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
To make the code more readable at the following lines to [constants/battle_constants.asm](https://github.com/pret/pokered/blob/master/constants/battle_constants.asm#L100)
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
enemy went first. If the bit is 1, then the player went first.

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
`CalculateDamage` change the base power of payback based on who went
first. Head to line 4432 and add the following,
```diff
...
	jr z, .effect
        ld a, [wEnemyMoveEffect]
.effect

+	cp PAYBACK_EFFECT
+	jr nz, .noPayback

+	ld hl, wBattleInformation
+	ldh a, [hWhoseTurn]
+	and a
+	jr nz, .enemyUsedPayback

+.playersUsedPayback
+	bit PLAYER_WENT_FIRST, [hl]
+	jr nz, .noDouble
+	jr .double
+.enemyUsedPayback
+	bit PLAYER_WENT_FIRST, [hl]
+	jr z, .noDouble

+.double
+	sla d
+.noDouble
+	jr .ok

+.noPayback

; EXPLODE_EFFECT halves defense.
        cp EXPLODE_EFFECT
        jr nz, .ok
...
```

**DISCLAIMER**: Further testing is required to check if payback
applies double damage when the opponent uses an item or switches
Pokemon.

And that's it, you can now use the move Payback. There are a few
remarks to be had. First, we don't need to add in the
`PAYBACK_EFFECT`, we could have just alternatively checked what move
was being used rather than the effect in `core.asm`. The second thing
is, the other bits of `wBattleInformation` can be used for
incorporating other more complicated move effects. 