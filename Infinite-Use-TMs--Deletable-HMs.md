This tutorial will show how to have TMs be infinite use in game, as well as delete HMs with TMs or other level up moves.

First we need to go into where using TMs are stored. Go into **Engine/Items/Item_Effects.asm.**

Around line 2298 you should see .checkIfAlreadyLearnedMove. This is showing a portion of the code that allows the Pokemon to learn the move. After it learns the move, it removes it. So we need to remove the code that checks for it next. Remove the lines and just "ret" it instead.
```diff
.checkIfAlreadyLearnedMove
    callfar CheckIfMoveIsKnown ; check if the pokemon already knows the move
    jr c, .chooseMon
    predef LearnMove ; teach move
    pop af
    ld [wCurItem], a
    pop af
    ld [wWhichPokemon], a
-   ld a, b
-   and a
-   ret z
-   ld a, [wCurItem]
-   call IsItemHM
-   ret c
-   jp RemoveUsedItem
+   ret
```

And now you should have infinite TM use in game.


FOR DELETABLE HM MOVES: First we need to find the file that contains HMs not being able to be deletable. Go into ***Engine/Pokemon/Learn_Move.asm.**

In section: "TryingToLearn:" around line 112, you should see this. Make the following changes below to remove the check for HMs.

```diff
TryingToLearn:
	push hl
	ld hl, TryingToLearnText
	call PrintText
	hlcoord 14, 7
	lb bc, 8, 15
	ld a, TWO_OPTION_MENU
	ld [wTextBoxID], a
	call DisplayTextBoxID ; yes/no menu
	pop hl
	ld a, [wCurrentMenuItem]
	rra
	ret c
	ld bc, -NUM_MOVES
	add hl, bc
	push hl
	ld de, wMoves
	ld bc, NUM_MOVES
	call CopyData
	callfar FormatMovesString
	pop hl
.loop
	push hl
	ld hl, WhichMoveToForgetText
	call PrintText
	hlcoord 4, 7
	ld b, 4
	ld c, 14
	call TextBoxBorder
	hlcoord 6, 8
	ld de, wMovesString
	ldh a, [hUILayoutFlags]
	set BIT_SINGLE_SPACED_LINES, a
	ldh [hUILayoutFlags], a
	call PlaceString
	ldh a, [hUILayoutFlags]
	res BIT_SINGLE_SPACED_LINES, a
	ldh [hUILayoutFlags], a
	ld hl, wTopMenuItemY
	ld a, 8
	ld [hli], a ; wTopMenuItemY
	ld a, 5
	ld [hli], a ; wTopMenuItemX
	xor a
	ld [hli], a ; wCurrentMenuItem
	inc hl
	ld a, [wNumMovesMinusOne]
	ld [hli], a ; wMaxMenuItem
	ld a, A_BUTTON | B_BUTTON
	ld [hli], a ; wMenuWatchedKeys
	ld [hl], 0 ; wLastMenuItem
	ld hl, hUILayoutFlags
	set BIT_DOUBLE_SPACED_MENU, [hl]
	call HandleMenuInput
	ld hl, hUILayoutFlags
	res BIT_DOUBLE_SPACED_MENU, [hl]
	push af
	call LoadScreenTilesFromBuffer1
	pop af
	pop hl
	bit BIT_B_BUTTON, a
	jr nz, .cancel
	push hl
	ld a, [wCurrentMenuItem]
	ld c, a
	ld b, 0
	add hl, bc
	ld a, [hl]
	push af
	push bc
	call IsMoveHM
	pop bc
	pop de
	ld a, d
-	jr c, .hm
+;       jr c, .hm
	pop hl
	add hl, bc
	and a
	ret
-.hm
-	ld hl, HMCantDeleteText
-	call PrintText
-	pop hl
-	jr .loop
+;.hm
+;	ld hl, HMCantDeleteText
+;	call PrintText
+;	pop hl
+;	jr .loop
.cancel
	scf
	ret
```

And finally for a little bit more space, at the end of the file you can remove these lines as well:
```diff
-HMCantDeleteText:
-	text_far _HMCantDeleteText
-	text_end
+;HMCantDeleteText:
+;	text_far _HMCantDeleteText
+;	text_end
```


And there you have it! You should now have Infinite TMs and Deletable HMs.
