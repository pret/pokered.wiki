# Attack after waking up from sleep
This tutorial is for implementing the ability to attack
immediately after waking up from sleep for both you and your enemy. I adapted the
code modifications from Jojobear13's fork of pokered:
[shinpokered](https://github.com/jojobear13/shinpokered).


## Access the menu while still asleep
In Pokemon Red/Blue, when attempting to `FIGHT` while asleep, the
move list is immediately skipped and the check for waking up begins.
The first change is to allow us to pick a move while still asleep.

Open the file [engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/items/item_effects.asm#L311) and make the following modification.
```diff
...
        ret nz ; return if pokedoll was used to escape from battle
        ld a, [wBattleMonStatus]
-       and (1 << FRZ) | SLP_MASK
+       and (1 << FRZ)
        jr nz, .selectEnemyMove ; if so, jump
        ld a, [wPlayerBattleStatus1]
        and (1 << STORING_ENERGY) | (1 << USING_TRAPPING_MOVE) ; check player is using Bide or using a multi-turn attack like wrap
...
```
In order for the move to actually be exectued, we will simply skip
over the `.sleepDone` call when we wake up. Head down to line 3337 and
make the following change,
```diff
...
.WakeUp
        ld hl, WokeUpText
        call PrintText
+       jr .FrozenCheck
.sleepDone
        xor a
...
```
This should also be true for your opponent, so let's change the corresponding code for the opposing Pokemon. Go down to line 2945 (within the SelectEnemyMove section) and remove the following:
```diff
...
.noLinkBattle
	ld a, [wEnemyBattleStatus2]
	and (1 << NEEDS_TO_RECHARGE) | (1 << USING_RAGE) ; need to recharge or using rage
	ret nz
	ld hl, wEnemyBattleStatus1
	ld a, [hl]
	and (1 << CHARGING_UP) | (1 << THRASHING_ABOUT) ; using a charging move or thrash/petal dance
	ret nz
	ld a, [wEnemyMonStatus]
-	and (1 << FRZ) | SLP_MASK
+	and (1 << FRZ)
	ret nz
	ld a, [wEnemyBattleStatus1]
	and (1 << USING_TRAPPING_MOVE) | (1 << STORING_ENERGY) ; using a trapping move like wrap or bide
	ret nz
	ld a, [wPlayerBattleStatus1]
	bit USING_TRAPPING_MOVE, a ; caught in player's trapping move (e.g. wrap)
	jr z, .canSelectMove
...
```
This allows the opponent to choose a new move when waking up from sleep; otherwise, they'll simply repeat the last move they used before being put to sleep (which has some awkward effects when the opponent uses Rest in particualar). Now head to line 5815 and make the following change:
```diff
...
.wokeUp
        ld hl, WokeUpText
        call PrintText
+       jr .checkIfFrozen
.sleepDone
        xor a
...
```
That's it. This is a good fix for how overpowered the sleep mechanic is in generation I.

## (Bonus) Change the number of turns asleep
In Generation II, sleep lasts at most 6 turns. So if you'd like to
change the number of turns asleep, head over to
[engine/battle/effects.asm](https://github.com/pret/pokered/blob/master/engine/battle/effects.asm#L44)
and make the following change.
```diff
...
.setSleepCounter
; set target's sleep counter to a random number between 1 and 7
        call BattleRandom
        and $7
        jr z, .setSleepCounter
+       cp $7
+       jr z, .setSleepCounter
        ld [de], a
        call PlayCurrentMoveAnimation2
        ld hl, FellAsleepText
        jp PrintText
...
```
Its a little tricky to modify the number of turns since we are working
with the bits. `call BattleRandom` generates a random number between 0 and 255
in register `a`. The instruction `and $7` forces the value stored in `a` to be
between 0 and 7. If `a` contains 0, then we jump back and generate a new random number.
The `cp $7` call sets the `z` flag if register `a` contains 7, hence we jump back to
`.setSleepCounter` to generate a new random number.
      