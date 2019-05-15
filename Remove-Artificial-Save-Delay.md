Pokemon Red saves quicker than Pokemon Crystal on its own. However, it is still putting in an artificial delay. This is a much simpler fix than Pokemon Crystal's, and here it is: 

Open up [engine/save.asm](https://github.com/pret/pokered/blob/master/engine/save.asm) and scroll down to about line 160, and you will have to remove these lines: 

```diff
SaveSAV: 
...

.save
	call SaveSAVtoSRAM
	coord hl, 1, 13
	lb bc, 4, 18
	call ClearScreenArea
	coord hl, 1, 14
-	ld de, NowSavingString
-	call PlaceString
-	ld c, 120
-	call DelayFrames
	ld hl, GameSavedText
	call PrintText
	ld a, SFX_SAVE
	call PlaySoundWaitForCurrent
	call WaitForSoundToFinish
-	ld c, 30
+	ld c, 10 ; Shorter time than before (removing this and the line below causes errors)
	jp DelayFrames

-NowSavingString:
-	db "Now saving...@"

SaveSAVConfirm:
	call PrintText
	coord hl, 0, 7
...
```
and [/engine/menu/main_menu.asm](https://github.com/pret/pokered/blob/master/engine/menu/main_menu.asm), line 389:
```diff
	ld [H_AUTOBGTRANSFERENABLED], a
-	ld c, 30
+	ld c, 5 ; shorter time while displaying stats
	jp DelayFrames
```

Optionally, if you want to remove the "Would you like to save the game?" part, you could also remove these: 

[engine/save.asm](https://github.com/pret/pokered/blob/master/engine/save.asm):
```diff

SaveSAV: 
	callba PrintSaveScreenText
-	ld hl, WouldYouLikeToSaveText
-	call SaveSAVConfirm
-	and a   ;|0 = Yes|1 = No|
-	ret nz
	ld a, [wSaveFileStatus]
	dec a
...

-WouldYouLikeToSaveText:
-	TX_FAR _WouldYouLikeToSaveText
-	db "@"
```
and [text.asm](https://github.com/pret/pokered/blob/master/text.asm) (about line 2012):
```diff
-_WouldYouLikeToSaveText::
-	text "Would you like to"
-	line "SAVE the game?"
-	done
```
There! It's as simple as that! The game should save quickly without having to say "Now saving...". Enjoy!