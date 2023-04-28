This code made the Elite Four members (Lorelei, Bruno, Agatha and Lance) play the Battle! Vs. Gym Leader instead Normal Trainer Battle.
## go to PlayBattleMusic.notGymLeaderBattle in [audio/play_battle_music.asm](https://github.com/pret/pokered/blob/master/audio/play_battle_music.asm)
``` diff
.notGymLeaderBattle
	ld a, [wCurOpponent]
	cp OPP_ID_OFFSET
	jr c, .wildBattle
+	cp OPP_LORELEI
+	jr z, .Elite4Battle
+	cp OPP_BRUNO
+	jr z, .Elite4Battle
+	cp OPP_AGATHA
+	jr z, .Elite4Battle
+	cp OPP_LANCE
+	jr z, .Elite4Battle
	cp OPP_RIVAL3
-	jr z, .finalBattle
-	cp OPP_LANCE
-	jr nz, .normalTrainerBattle
-	ld a, MUSIC_GYM_LEADER_BATTLE ; lance also plays gym leader theme
+	jr nz, .normalTrainerBattle
+	ld a, MUSIC_FINAL_BATTLE
	jr .playSong
+.Elite4Battle
+	ld a, MUSIC_GYM_LEADER_BATTLE
+	jr .playSong
.normalTrainerBattle
        ld a, MUSIC_TRAINER_BATTLE
        jp PlayMusic
-.finalBattle
-	ld a, MUSIC_FINAL_BATTLE
-	jr .playSong
.wildBattle
	ld a, MUSIC_WILD_BATTLE
.playSong
	jp PlayMusic

```
For edit Defeated Music:

## TrainerBattleVictory.gymleader in [engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/battle/core.asm)
``` diff
...
.gymleader
	ld a, [wTrainerClass]
	cp RIVAL3 ; final battle against rival
-	jr nz, .notrival
+	jr z, .special1998
+	cp ELITE_FOUR1
+	jr z, .special1998
+	cp ELITE_FOUR2
+	jr z, .special1998
+	cp ELITE_FOUR3
+	jr z, .special1998
+	cp ELITE_FOUR4
+	jr nz, .nadaespecial
.special1998
	ld b, MUSIC_DEFEATED_GYM_LEADER
+	cp RIVAL3 ; final battle against rival
+	jr nz, .nadaespecial
	ld hl, wFlags_D733
	set 1, [hl]
-.notrival
+.nadaespecial
	ld a, [wLinkState]
	cp LINK_STATE_BATTLING
	ld a, b
...
```



