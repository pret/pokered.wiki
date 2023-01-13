# Remove 25% chance for enemy stat down moves to miss

In generation I, the enemy has a 25% chance to miss a stat down move. Some "stat down" moves are: Tail Whip, Growl, String Shot, etc... If you want to make the game a little bit more challenging, its a good idea to remove this effect. Head to [engine/battle/effects.asm](https://github.com/pret/pokered/blob/master/engine/battle/effects.asm#L551) and delete (or comment out) the following lines:
```diff
...
        ld de, wEnemyMoveEffect
	ld bc, wPlayerBattleStatus1
-       ld a, [wLinkState]
-       cp LINK_STATE_BATTLING
-       jr z, .statModifierDownEffect
-       call BattleRandom
-       cp 25 percent + 1 ; chance to miss by in regular battle
-       jp c, MoveMissed
.statModifierDownEffect
	call CheckTargetSubstitute ; can't hit through substitute
...
```
That's it.