# Introduction
Believe it or not, Generation 1 has no damaging moves at all that are guaranteed to drop an opponent's stats (like Rock Tomb's Speed drop) or guaranteed to inflict status (like Zap Cannon's paralysis). This tutorial shows how to introduce these effects into the game so that you can then assign them to whatever moves you like!

**This tutorial will NOT cover the following:**
* Moves that drop the user's stats (like Close Combat)
* Damaging moves that **sharply** drop the target's stats (like Acid Spray)
* Damaging moves with multiple side effects (like Poison Fang's high crit rate + chance to poison)

That said, let's get started.
## Creating the Effect Constants
Open up `constants\move_effect_constants.asm` and make the following additions:
```diff
; MoveEffectPointerTable indexes (see data/moves/effects_pointers.asm)
	const_def
	const NO_ADDITIONAL_EFFECT       ; $00
-	const EFFECT_01                  ; $01 unused
+	const POISON_SIDE_EFFECT3        ; $01 this will be our 'guaranteed Poison' side effect
	const POISON_SIDE_EFFECT1        ; $02
	const DRAIN_HP_EFFECT            ; $03
	const BURN_SIDE_EFFECT1          ; $04
	const FREEZE_SIDE_EFFECT1        ; $05
	const PARALYZE_SIDE_EFFECT1      ; $06
	const EXPLODE_EFFECT             ; $07 Explosion, Self Destruct
	const DREAM_EATER_EFFECT         ; $08
	const MIRROR_MOVE_EFFECT         ; $09
	const ATTACK_UP1_EFFECT          ; $0A
	const DEFENSE_UP1_EFFECT         ; $0B
	const SPEED_UP1_EFFECT           ; $0C
	const SPECIAL_UP1_EFFECT         ; $0D
	const ACCURACY_UP1_EFFECT        ; $0E
	const EVASION_UP1_EFFECT         ; $0F
	const PAY_DAY_EFFECT             ; $10
	const SWIFT_EFFECT               ; $11
	const ATTACK_DOWN1_EFFECT        ; $12
	const DEFENSE_DOWN1_EFFECT       ; $13
	const SPEED_DOWN1_EFFECT         ; $14
	const SPECIAL_DOWN1_EFFECT       ; $15
	const ACCURACY_DOWN1_EFFECT      ; $16
	const EVASION_DOWN1_EFFECT       ; $17
	const CONVERSION_EFFECT          ; $18
	const HAZE_EFFECT                ; $19
	const BIDE_EFFECT                ; $1A
	const THRASH_PETAL_DANCE_EFFECT  ; $1B
	const SWITCH_AND_TELEPORT_EFFECT ; $1C
	const TWO_TO_FIVE_ATTACKS_EFFECT ; $1D
	const EFFECT_1E                  ; $1E unused
	const FLINCH_SIDE_EFFECT1        ; $1F
	const SLEEP_EFFECT               ; $20
	const POISON_SIDE_EFFECT2        ; $21
	const BURN_SIDE_EFFECT2          ; $22
	const FREEZE_SIDE_EFFECT2        ; $23 unused (Blizzard in JP Red/Green)
	const PARALYZE_SIDE_EFFECT2      ; $24
	const FLINCH_SIDE_EFFECT2        ; $25
	const OHKO_EFFECT                ; $26 moves like Horn Drill
	const CHARGE_EFFECT              ; $27 moves like Solar Beam
	const SUPER_FANG_EFFECT          ; $28
	const SPECIAL_DAMAGE_EFFECT      ; $29 Seismic Toss, Night Shade, Sonic Boom, Dragon Rage, Psywave
	const TRAPPING_EFFECT            ; $2A moves like Wrap
	const FLY_EFFECT                 ; $2B
	const ATTACK_TWICE_EFFECT        ; $2C
	const JUMP_KICK_EFFECT           ; $2D Jump Kick and Hi Jump Kick effect
	const MIST_EFFECT                ; $2E
	const FOCUS_ENERGY_EFFECT        ; $2F
	const RECOIL_EFFECT              ; $30 moves like Double Edge
	const CONFUSION_EFFECT           ; $31 Confuse Ray, Supersonic (not the move Confusion)
	const ATTACK_UP2_EFFECT          ; $32
	const DEFENSE_UP2_EFFECT         ; $33
	const SPEED_UP2_EFFECT           ; $34
	const SPECIAL_UP2_EFFECT         ; $35
	const ACCURACY_UP2_EFFECT        ; $36
	const EVASION_UP2_EFFECT         ; $37
	const HEAL_EFFECT                ; $38 Recover, Softboiled, Rest
	const TRANSFORM_EFFECT           ; $39
	const ATTACK_DOWN2_EFFECT        ; $3A
	const DEFENSE_DOWN2_EFFECT       ; $3B
	const SPEED_DOWN2_EFFECT         ; $3C
	const SPECIAL_DOWN2_EFFECT       ; $3D
	const ACCURACY_DOWN2_EFFECT      ; $3E
	const EVASION_DOWN2_EFFECT       ; $3F
	const LIGHT_SCREEN_EFFECT        ; $40
	const REFLECT_EFFECT             ; $41
	const POISON_EFFECT              ; $42
	const PARALYZE_EFFECT            ; $43
	const ATTACK_DOWN_SIDE_EFFECT    ; $44
	const DEFENSE_DOWN_SIDE_EFFECT   ; $45
	const SPEED_DOWN_SIDE_EFFECT     ; $46
	const SPECIAL_DOWN_SIDE_EFFECT   ; $47
-	const_skip                       ; $48
-	const_skip                       ; $49
-	const_skip                       ; $4A
-	const_skip                       ; $4B
+	const ATTACK_DOWN_MOVE_EFFECT    ; $48 guaranteed Attack drop after dealing damage
+	const DEFENSE_DOWN_MOVE_EFFECT   ; $49 guaranteed Defense drop
+	const SPEED_DOWN_MOVE_EFFECT     ; $4A and Speed...
+	const SPECIAL_DOWN_MOVE_EFFECT   ; $4B and Special...
	const CONFUSION_SIDE_EFFECT      ; $4C
	const TWINEEDLE_EFFECT           ; $4D
	const_skip                       ; $4E
	const SUBSTITUTE_EFFECT          ; $4F
	const HYPER_BEAM_EFFECT          ; $50
	const RAGE_EFFECT                ; $51
	const MIMIC_EFFECT               ; $52
	const METRONOME_EFFECT           ; $53
	const LEECH_SEED_EFFECT          ; $54
	const SPLASH_EFFECT              ; $55
	const DISABLE_EFFECT             ; $56
+	const BURN_SIDE_EFFECT3          ; $57 guaranteed Burn
+	const PARALYZE_SIDE_EFFECT3      ; $58 guaranteed Paralysis
DEF NUM_MOVE_EFFECTS EQU const_value - 1
```
You can make a `const FREEZE_SIDE_EFFECT3` for guaranteed Freeze if you want, but that just seems a teensy bit overpowered if you ask me...

Also, adding guaranteed Confusion (for something like DynamicPunch) is tricky. I'm still trying to figure that one out, and I'll be sure to update this when I do!

## Removing `EFFECT_01` from Various Places
Note how we overwrote `EFFECT_01` in favor of `POISON_SIDE_EFFECT3`. We now need to eliminate all mentions of `EFFECT_01` in order to keep rgb.asm happy.

First, open `data\battle\residual_effects_2.asm` and delete:
```diff
ResidualEffects2:
; non-side effects not included in ResidualEffects1
; stat-affecting moves, sleep-inflicting moves, and Bide
; e.g., Meditate, Bide, Hypnosis
-	db EFFECT_01
	db ATTACK_UP1_EFFECT
	db DEFENSE_UP1_EFFECT
...
```
Next, open `engine\battle\trainer_ai.asm` and go down to line 148 or so:
```diff
...
StatusAilmentMoveEffects:
-	db EFFECT_01 ; unused sleep effect
	db SLEEP_EFFECT
	db POISON_EFFECT
	db PARALYZE_EFFECT
	db -1 ; end
...
```
And that's that. On to the next step:
## Setting Up the Effects Pointers
Our next destination is `data\moves\effects_pointers.asm`, where we will insert the following information:
```diff
MoveEffectPointerTable:
; entries correspond to *_EFFECT constants
	table_width 2
-	dw SleepEffect               ; EFFECT_01
+	dw PoisonEffect              ; POISON_SIDE_EFFECT3
	dw PoisonEffect              ; POISON_SIDE_EFFECT1
	dw DrainHPEffect             ; DRAIN_HP_EFFECT
	dw FreezeBurnParalyzeEffect  ; BURN_SIDE_EFFECT1
	dw FreezeBurnParalyzeEffect  ; FREEZE_SIDE_EFFECT1
	dw FreezeBurnParalyzeEffect  ; PARALYZE_SIDE_EFFECT1
	dw ExplodeEffect             ; EXPLODE_EFFECT
	dw DrainHPEffect             ; DREAM_EATER_EFFECT
	dw NULL                      ; MIRROR_MOVE_EFFECT
	dw StatModifierUpEffect      ; ATTACK_UP1_EFFECT
	dw StatModifierUpEffect      ; DEFENSE_UP1_EFFECT
	dw StatModifierUpEffect      ; SPEED_UP1_EFFECT
	dw StatModifierUpEffect      ; SPECIAL_UP1_EFFECT
	dw StatModifierUpEffect      ; ACCURACY_UP1_EFFECT
	dw StatModifierUpEffect      ; EVASION_UP1_EFFECT
	dw PayDayEffect              ; PAY_DAY_EFFECT
	dw NULL                      ; SWIFT_EFFECT
	dw StatModifierDownEffect    ; ATTACK_DOWN1_EFFECT
	dw StatModifierDownEffect    ; DEFENSE_DOWN1_EFFECT
	dw StatModifierDownEffect    ; SPEED_DOWN1_EFFECT
	dw StatModifierDownEffect    ; SPECIAL_DOWN1_EFFECT
	dw StatModifierDownEffect    ; ACCURACY_DOWN1_EFFECT
	dw StatModifierDownEffect    ; EVASION_DOWN1_EFFECT
	dw ConversionEffect          ; CONVERSION_EFFECT
	dw HazeEffect                ; HAZE_EFFECT
	dw BideEffect                ; BIDE_EFFECT
	dw ThrashPetalDanceEffect    ; THRASH_PETAL_DANCE_EFFECT
	dw SwitchAndTeleportEffect   ; SWITCH_AND_TELEPORT_EFFECT
	dw TwoToFiveAttacksEffect    ; TWO_TO_FIVE_ATTACKS_EFFECT
	dw TwoToFiveAttacksEffect    ; EFFECT_1E
	dw FlinchSideEffect          ; FLINCH_SIDE_EFFECT1
	dw SleepEffect               ; SLEEP_EFFECT
	dw PoisonEffect              ; POISON_SIDE_EFFECT2
	dw FreezeBurnParalyzeEffect  ; BURN_SIDE_EFFECT2
	dw FreezeBurnParalyzeEffect  ; FREEZE_SIDE_EFFECT2
	dw FreezeBurnParalyzeEffect  ; PARALYZE_SIDE_EFFECT2
	dw FlinchSideEffect          ; FLINCH_SIDE_EFFECT2
	dw OneHitKOEffect            ; OHKO_EFFECT
	dw ChargeEffect              ; CHARGE_EFFECT
	dw NULL                      ; SUPER_FANG_EFFECT
	dw NULL                      ; SPECIAL_DAMAGE_EFFECT
	dw TrappingEffect            ; TRAPPING_EFFECT
	dw ChargeEffect              ; FLY_EFFECT
	dw TwoToFiveAttacksEffect    ; ATTACK_TWICE_EFFECT
	dw NULL                      ; JUMP_KICK_EFFECT
	dw MistEffect                ; MIST_EFFECT
	dw FocusEnergyEffect         ; FOCUS_ENERGY_EFFECT
	dw RecoilEffect              ; RECOIL_EFFECT
	dw ConfusionEffect           ; CONFUSION_EFFECT
	dw StatModifierUpEffect      ; ATTACK_UP2_EFFECT
	dw StatModifierUpEffect      ; DEFENSE_UP2_EFFECT
	dw StatModifierUpEffect      ; SPEED_UP2_EFFECT
	dw StatModifierUpEffect      ; SPECIAL_UP2_EFFECT
	dw StatModifierUpEffect      ; ACCURACY_UP2_EFFECT
	dw StatModifierUpEffect      ; EVASION_UP2_EFFECT
	dw HealEffect                ; HEAL_EFFECT
	dw TransformEffect           ; TRANSFORM_EFFECT
	dw StatModifierDownEffect    ; ATTACK_DOWN2_EFFECT
	dw StatModifierDownEffect    ; DEFENSE_DOWN2_EFFECT
	dw StatModifierDownEffect    ; SPEED_DOWN2_EFFECT
	dw StatModifierDownEffect    ; SPECIAL_DOWN2_EFFECT
	dw StatModifierDownEffect    ; ACCURACY_DOWN2_EFFECT
	dw StatModifierDownEffect    ; EVASION_DOWN2_EFFECT
	dw ReflectLightScreenEffect  ; LIGHT_SCREEN_EFFECT
	dw ReflectLightScreenEffect  ; REFLECT_EFFECT
	dw PoisonEffect              ; POISON_EFFECT
	dw ParalyzeEffect            ; PARALYZE_EFFECT
	dw StatModifierDownEffect    ; ATTACK_DOWN_SIDE_EFFECT
	dw StatModifierDownEffect    ; DEFENSE_DOWN_SIDE_EFFECT
	dw StatModifierDownEffect    ; SPEED_DOWN_SIDE_EFFECT
	dw StatModifierDownEffect    ; SPECIAL_DOWN_SIDE_EFFECT
-	dw StatModifierDownEffect    ; unused effect
-	dw StatModifierDownEffect    ; unused effect
-	dw StatModifierDownEffect    ; unused effect
-	dw StatModifierDownEffect    ; unused effect
+	dw StatModifierDownEffect    ; ATTACK_DOWN_MOVE_EFFECT
+	dw StatModifierDownEffect    ; DEFENSE_DOWN_MOVE_EFFECT
+	dw StatModifierDownEffect    ; SPEED_DOWN_MOVE_EFFECT
+	dw StatModifierDownEffect    ; SPECIAL_DOWN_MOVE_EFFECT
	dw ConfusionSideEffect       ; CONFUSION_SIDE_EFFECT
	dw TwoToFiveAttacksEffect    ; TWINEEDLE_EFFECT
	dw NULL                      ; unused effect
	dw SubstituteEffect          ; SUBSTITUTE_EFFECT
	dw HyperBeamEffect           ; HYPER_BEAM_EFFECT
	dw RageEffect                ; RAGE_EFFECT
	dw MimicEffect               ; MIMIC_EFFECT
	dw NULL                      ; METRONOME_EFFECT
	dw LeechSeedEffect           ; LEECH_SEED_EFFECT
	dw SplashEffect              ; SPLASH_EFFECT
	dw DisableEffect             ; DISABLE_EFFECT
+	dw FreezeBurnParalyzeEffect  ; BURN_SIDE_EFFECT3
+	dw FreezeBurnParalyzeEffect  ; PARALYZE_SIDE_EFFECT3
	assert_table_length NUM_MOVE_EFFECTS

```
Note that the list order for the Move Effect Constants and the Move Effect Pointers must be the same. This is important if you want to add some new effects of your own. Next up:
## Incorporating New Effects Into the Battle Engine
Open up `engine\battle\effects.asm`. This is the last file we'll need to work with, but there's quite a bit to do here. We'll start at the top and work our way down.

First, we'll get guaranteed poison up and running. Find the `.poisonEffect` subroutine (around line 88) and insert these two lines:
```diff
...
.poisonEffect
	call CheckTargetSubstitute
	jr nz, .noEffect ; can't poison a substitute target
	ld a, [hli]
	ld b, a
	and a
	jr nz, .noEffect ; miss if target is already statused
	ld a, [hli]
	cp POISON ; can't poison a poison-type target
	jr z, .noEffect
	ld a, [hld]
	cp POISON ; can't poison a poison-type target
	jr z, .noEffect
	ld a, [de]
+	cp POISON_SIDE_EFFECT3	; is 'guranteed poison' the current move's side effect?
+	jr z, .inflictPoison	; if so, bypass RNG and jump straight to .inflictPoison
	cp POISON_SIDE_EFFECT1
	ld b, 20 percent + 1 ; chance of poisoning
	jr z, .sideEffectTest
...
```
Now to do Paralysis and Burn. Move on down to the `FreezeBurnParalyzeEffect` routine (around line 198).
```diff
FreezeBurnParalyzeEffect:
	xor a
	ld [wAnimationType], a
	call CheckTargetSubstitute
	ret nz ; return if they have a substitute, can't effect them
	ldh a, [hWhoseTurn]
	and a
	jp nz, .opponentAttacker
	ld a, [wEnemyMonStatus]
	and a
	jp nz, CheckDefrost ; can't inflict status if opponent is already statused
	ld a, [wPlayerMoveType]
	ld b, a
	ld a, [wEnemyMonType1]
	cp b ; do target type 1 and move type match?
	ret z  ; return if they match (an ice move can't freeze an ice-type, body slam can't paralyze a normal-type, etc.)
	ld a, [wEnemyMonType2]
	cp b ; do target type 2 and move type match?
	ret z  ; return if they match
	ld a, [wPlayerMoveEffect]
+	cp PARALYZE_SIDE_EFFECT3
+	jr z, .paralyze1
+	cp BURN_SIDE_EFFECT3
+	jr z, .burn1
	cp PARALYZE_SIDE_EFFECT1 + 1
	ld b, 10 percent + 1
	jr c, .regular_effectiveness
; extra effectiveness
	ld b, 30 percent + 1
	ASSERT PARALYZE_SIDE_EFFECT2 - PARALYZE_SIDE_EFFECT1 == BURN_SIDE_EFFECT2 - BURN_SIDE_EFFECT1
	ASSERT PARALYZE_SIDE_EFFECT2 - PARALYZE_SIDE_EFFECT1 == FREEZE_SIDE_EFFECT2 - FREEZE_SIDE_EFFECT1
	sub PARALYZE_SIDE_EFFECT2 - PARALYZE_SIDE_EFFECT1 ; treat extra effective as regular from now on
.regular_effectiveness
	push af
	call BattleRandom ; get random 8bit value for probability test
	cp b
	pop bc
	ret nc ; do nothing if random value is >= 1A or 4D [no status applied]
	ld a, b ; what type of effect is this?
	cp BURN_SIDE_EFFECT1
	jr z, .burn1
	cp FREEZE_SIDE_EFFECT1
	jr z, .freeze1
-; .paralyze1
+.paralyze1 ; we're just un-commenting this
	ld a, 1 << PAR
	ld [wEnemyMonStatus], a
	call QuarterSpeedDueToParalysis ; quarter speed of affected mon
	ld a, ENEMY_HUD_SHAKE_ANIM
	call PlayBattleAnimation
	jp PrintMayNotAttackText ; print paralysis text
.burn1
	ld a, 1 << BRN
	ld [wEnemyMonStatus], a
	call HalveAttackDueToBurn ; halve attack of affected mon
	ld a, ENEMY_HUD_SHAKE_ANIM
	call PlayBattleAnimation
	ld hl, BurnedText
	jp PrintText
```
That takes care of auto-burn and auto-paralysis for player moves. Now we implement the same for opponent moves. Find the `.opponentAttacker` subroutine just a bit further down (around line 264):
```diff
.opponentAttacker
	ld a, [wBattleMonStatus] ; mostly same as above with addresses swapped for opponent
	and a
	jp nz, CheckDefrost
	ld a, [wEnemyMoveType]
	ld b, a
	ld a, [wBattleMonType1]
	cp b
	ret z
	ld a, [wBattleMonType2]
	cp b
	ret z
	ld a, [wEnemyMoveEffect]
+	cp PARALYZE_SIDE_EFFECT3
+	jr z, .paralyze2
+	cp BURN_SIDE_EFFECT3
+	jr z, .burn2
	cp PARALYZE_SIDE_EFFECT1 + 1
	ld b, 10 percent + 1
	jr c, .regular_effectiveness2
; extra effectiveness
	ld b, 30 percent + 1
	sub BURN_SIDE_EFFECT2 - BURN_SIDE_EFFECT1 ; treat extra effective as regular from now on
.regular_effectiveness2
	push af
	call BattleRandom
	cp b
	pop bc
	ret nc
	ld a, b
	cp BURN_SIDE_EFFECT1
	jr z, .burn2
	cp FREEZE_SIDE_EFFECT1
	jr z, .freeze2
-; .paralyze2
+.paralyze2 ; un-commenting this, same as before
	ld a, 1 << PAR
	ld [wBattleMonStatus], a
	call QuarterSpeedDueToParalysis
	jp PrintMayNotAttackText
.burn2
	ld a, 1 << BRN
	ld [wBattleMonStatus], a
	call HalveAttackDueToBurn
	ld hl, BurnedText
	jp PrintText
```
Almost done! Now to take care of guaranteed stat drops. Jump down to `.statModifierDownEffect`, around line 552, and make these insertions:
```diff
StatModifierDownEffect:
	ld hl, wEnemyMonStatMods
	ld de, wPlayerMoveEffect
	ld bc, wEnemyBattleStatus1
	ldh a, [hWhoseTurn]
	and a
	jr z, .statModifierDownEffect
	ld hl, wPlayerMonStatMods
	ld de, wEnemyMoveEffect
	ld bc, wPlayerBattleStatus1
	ld a, [wLinkState]
	cp LINK_STATE_BATTLING
	jr z, .statModifierDownEffect
+	ld a, [de]						; we need to add this check in order to bypass the 25% chance for
+	cp ATTACK_DOWN_MOVE_EFFECT		; NPC stat-down moves to miss... otherwise, their "guaranteed"
+	jr nc, .statModifierDownEffect	; stat drops will fail to trigger 25% of the time.
	call BattleRandom
	cp 25 percent + 1 ; chance to miss by in regular battle
	jp c, MoveMissed
.statModifierDownEffect
	call CheckTargetSubstitute ; can't hit through substitute
	jp nz, MoveMissed
	ld a, [de]
	cp ATTACK_DOWN_SIDE_EFFECT
	jr c, .nonSideEffect
+	cp ATTACK_DOWN_MOVE_EFFECT ; is our current move effect index ID greater than or equal to ATTACK_DOWN_MOVE_EFFECT?
+	jr nc, .guaranteedSideEffect ; if so, bypass RNG call and jump to .guaranteedSideEffect
	call BattleRandom
	cp 33 percent + 1 ; chance for side effects
	jp nc, CantLowerAnymore
	ld a, [de]
	sub ATTACK_DOWN_SIDE_EFFECT ; map each stat to 0-3
	jr .decrementStatMod
+.guaranteedSideEffect
+	ld a, [de]
+	sub ATTACK_DOWN_MOVE_EFFECT ; same concept, map each stat to 0-3
+	jr .decrementStatMod
.nonSideEffect ; non-side effects only
...
```
# Conclusion
I hope you find this tutorial helpful. I'm considering this something of a work in progress; I'd love to be able to come back and update as I figure more stuff out regarding move effects. However, if someone more capable than me would like to take the reins on this, be my guest!

Thanks for reading!