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



