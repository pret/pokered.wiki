This tutorial is a work in progress, and currently covers the topic of increasing the max length of moves to 13 characters. In the near future, it will be upgraded to cover 14 characters.

## Introduction

Greetings. This tutorial will cover the modifications necessary to expand the maximum length of a move name from the vanilla 12 characters to 13 or 14 characters. 

If you only need 13 characters, you can follow the first section and stop. For 14 characters, first follow Section 1, and then apply the additional changes of Section 2 on top.

If you are interested in understanding the full background of what makes longer move names a challenge, read on, otherwise, feel free to jump to Section 1.

### How move names work

Move names are described in [data/moves/names.asm](https://github.com/pret/pokered/blob/master/data/moves/names.asm) where you will see them defines as follows:

```
	li "SKY ATTACK"
```

Here, `li` is a compiler side macro that simply appends an "@" to the end of the move name as a terminal.

In otherwords, the name of the move is stored in the game more like this:
```
	SKY ATTACK@
```
(This is simplifying it slightly, but good enough for this explanation)

When the game needs to display a move, the `GetMoveName` function is called. This function will copy 20 bytes of data from the list of names, into `wNameBuffer`.
In the original game, move names are never more than 12 characters. Therefore, including the final "@", move names never take up more than 13 bytes. This means that `wNameBuffer` is already more than big enough to support longer names.

In the case of using TMs, a different buffer is used: `wTempMoveNameBuffer` this one is only designed to hold 14 bytes, so we'll take care with this one later in the tutorial.

### The limitations of the text box

<img width="480" height="432" alt="image" src="https://github.com/user-attachments/assets/09d0ad3f-456b-4d3c-91bc-384554044802" />

The text box is able to display 18 characters in the first row, and (typically) 17 characters in subsequent rows. The reason for the difference here is the downward facing arrow icon we see at the end of line 2. In some cases, the arrow is not displayed, which allows for 18 characters on line 2.

With this in mind, as we increase the maximum length of move names, we need to account for every case of move names being displayed in the text box.

<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/d4e228c0-ab5d-483e-9379-5d6ce7d457f3" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/135572d4-4341-4a0b-9103-06d428712e66" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/75db2f87-216d-4de3-b1f6-3e6ad2cc4cdc" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/88b44d97-c19c-4199-86a7-72dd3c1b11ec" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/b43200c1-bf40-44e5-997b-f831356231c5" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/e29419c5-43b0-41e4-b1a2-b39d9e16ea0e" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/1cfe2cf4-2d41-486e-9eaf-3b907c1f7651" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/ec294a66-07aa-4386-b0d2-d5734621650b" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/e7dfb03c-c278-46ee-a415-a69b3f1604a4" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/8a4fd761-f495-48f6-a438-b5ec913d1685" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/4ba25a5d-7970-4ebb-a041-45b8f914648f" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/2f8221d8-03d0-4384-8c89-6b95484f8c17" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/21ae17b6-a186-4bd6-8cc2-9b96f38ea28c" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/9d054aa6-fdfe-452a-a705-52b5fe7d9f19" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/1e818ff6-39ad-4e25-ada8-f46ebe6eae5a" />


### Other places that display move names

Aside from text boxes, we can see move names displayed on the following screens:

<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/fa834701-87dc-45fa-aaaa-5b82f8c920c3" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/614a579c-339a-4c91-98ca-375b04c3286a" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/64c49c52-a295-4cfe-9db7-5bce0488c268" />
<img width="320" height="288" alt="image" src="https://github.com/user-attachments/assets/0c64fcf0-303c-4a92-a6b6-0c3bac41f368" />

Interestingly, we can see that move selection boxes always have space for 13 character move names. When we consider that the smallest buffer used for a move name is 14 bytes (13 characters + "@"), we might imagine that at some point during development, Game Freak were planning to have at least one more with a 13 character name. This is purely speculation, but if I had to guess, I think `POISONPOWDER` may have been `POISON POWDER` at one point.

## 1. 13 Characters

The game is already broadly able to deal with 13 character move names. We only need to make changes to deal with two scenarios:

<img width="478" height="431" alt="image" src="https://github.com/user-attachments/assets/e8cde42a-9c4e-499c-9d5e-df20000403ce" />
<img width="478" height="431" alt="image" src="https://github.com/user-attachments/assets/86a0fee1-74c7-44a3-b00f-0c5458c35610" />

### Teach ************* to a Pokemon?

For this one, I recommend simply tweaking the text. To do that, modify [data/text/text_6.asm](https://github.com/pret/pokered/blob/master/data/text/text_6.asm)

```diff
_TeachMachineMoveText::
	text "It contained"
	line "@"
	text_ram wStringBuffer
	text "!"

-	para "Teach @"
+	para "Teach a #MON"
+	line "@"
	text_ram wStringBuffer
+	text "?"
-	text_start
-	line "to a #MON?"
	done
```

The result in game should look like this:

<img width="478" height="431" alt="image" src="https://github.com/user-attachments/assets/b27b283e-c11f-4b18-84fc-79be9a389f37" />

As you can see, this also makes plenty of space for the additional increase to 14 characters.

### Enemy VICTREEBEL used *************!

I chose the title for this section deliberately to highlight a point.

If we look at the example I showed above, it appears we could easily move the "used" portion of the text onto the above line. However, when an enemy uses an attack, "Enemy" is added before the Pokemon's name. The Pokemon's name is up to 10 characters, meaning the first line is pretty full.

There is no one single correct answer to this problem, but before showing what I did, I'll mention all the alternatives that I came up with. One of these options may be more to your taste.
- Split the text over 3 lines 
   - I personally feel this would make the battles feel more sluggish
- Remove the "Enemy" part of the text, and place "used" on the top line 
   - This may be a little confusing during a classic battle of METAPOD vs METAPOD.
- "Foe VICTREEBEL used"
   - Unfortunately, this is still 19 characters, so no good. 
- Change the text, for example to:
```
Enemy VICTREEBEL:
MATCHA GOTCHA
```
or
```
Enemy VICTREEBEL's
MATCHA GOTCHA
```
I just didn't really like these, but there's nothing wrong with this approach.

For my implementation, I ultimately opted for a hybrid approach. If a move name is 12 characters or less, everything will display as per the original game. If the move name exceeds 12 characters, "Enemy" will be omitted and "used" will be appended to line 1.

Modify [constant/charmap.asm](https://github.com/pret/pokered/blob/master/constants/charmap.asm)

```diff
...
	charmap "<ROCKET>",  $5e ; "ROCKET"
	charmap "<DEXEND>",  $5f
+	charmap "<USER2>",   $78 ; Same as <USER> but appends "Enemy" conditionally
...
	charmap "ぁ",         $76 ; hiragana small a, unused
	charmap "ぇ",         $77 ; hiragana small e, unused
-	charmap "ぉ",         $78 ; hiragana small o, unused
```

Modify [home/text.asm](https://github.com/pret/pokered/blob/master/home/text.asm)

```diff
...
	dict "<TARGET>",  PlaceMoveTargetsName
	dict "<USER>",    PlaceMoveUsersName
+	dict "<USER2>",   PlaceMoveUsersName2
...
PlaceMoveTargetsName::
	ldh a, [hWhoseTurn]
	xor 1
	jr PlaceMoveUsersName.place

+PlaceMoveUsersName2::
+	ldh a, [hWhoseTurn]
+
+.place:
+	push de
+	and a
+	jr z, PlaceMoveUsersName.jumpInFrom2
+; enemy: determine if move name is 13 or more characters or not
+	push hl
+	ld hl, wStringBuffer
+	ld a, 13
+	ld d, a
+.loop
+	ld a, [hli]
+	cp $50 ;@
+	jr z, .twelveOrLess
+	dec d
+	jr nz, .loop
+.thirteenOrMore
+	pop hl
+	jr PlaceMoveUsersName.enemy2
+	
+.twelveOrLess
+	pop hl
+	jr PlaceMoveUsersName.enemy

PlaceMoveUsersName::
	ldh a, [hWhoseTurn]

.place:
	push de
	and a
	jr nz, .enemy

+.jumpInFrom2
	ld de, wBattleMonNick
	jr PlaceCommandCharacter

.enemy
	ld de, EnemyText
	call PlaceString
+.enemy2
	ld h, b
	ld l, c
	ld de, wEnemyMonNick
	; fallthrough

PlaceCommandCharacter::
	call PlaceString
	ld h, b
```
Modify [data/text/text2.asm](https://github.com/pret/pokered/blob/master/data/text/text_2.asm)

```diff
...
_MonName1Text::
-	text "<USER>@"
+	text "<USER2>@"
	text_end
_Used1Text::
	text_start
	line "used @"
	text_end

_Used2Text::
	text_start
	line "used @"
	text_end
	
+_UsedSameLineText::
+	text " used"
+	line "@"
+	text_end
```
Modify [engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/battle/core.asm)

```diff
...
MonName1Text:
	text_far _MonName1Text
	text_asm
	ldh a, [hWhoseTurn]
	and a
	ld a, [wPlayerMoveNum]
	ld hl, wPlayerUsedMove
	jr z, .playerTurn
	ld a, [wEnemyMoveNum]
	ld hl, wEnemyUsedMove
.playerTurn
	ld [hl], a
	ld [wMoveGrammar], a
+	push bc
+	ld hl, wStringBuffer
+	ld a, 13
+	ld c, a
+.loop
+	ld a, [hli]
+	cp $50 ;@
+	jr z, .twelveOrLess
+	dec c
+	jr nz, .loop
+.thirteenOrMore
+	pop bc
+	call DetermineExclamationPointTextNum ; useless, eliminate it later
+	ld hl, UsedSameLineText
+	ret
	
+.twelveOrLess
+	pop bc
	call DetermineExclamationPointTextNum
	ld a, [wMonIsDisobedient]
	and a
	ld hl, Used2Text
	ret nz
	ld a, [wMoveGrammar]
	cp 3
	ld hl, Used2Text
	ret c
	ld hl, Used1Text
	ret

+UsedSameLineText:
+	text_far _UsedSameLineText
+	text_asm
+	jr PrintInsteadText

Used1Text:
	text_far _Used1Text
	text_asm
	jr PrintInsteadText
```

The new `<USER2>` text function we just created works identically to `<USER>` when the move user is the player. However, when the enemy is attacking, it checks the length of the move name by searching for the "@" symbol. If "@" if not found in the first 13 characters, the move name is determined to be longer than 12 characters. In this case, it displays the enemy Pokemon name without appending "Enemy" to the beginning.

The second part of what we did is to use alternative "used" text when the move name exceeds 12 characters. The logic is similar, but this one runs in the battle core. Additionally, this is applied for both the player and the opponent.

To test this new functionality, I recommend temporaily changing the name of `LEECH LIFE`, first to an 11 character name, then 12 and then 13. Go to Mt.Moon and battle some Zubats. In the case of 11 characters it should display:
```
Enemy ZUBAT
used ELEVEN CHAR!
```

For 12 characters, it should display like this:
```
Enemy ZUBAT
used TWELVE CHARA!
```

And for 13 characters it should display like this:
```
ZUBAT used
THIRTEEN CHAR!
```

## 2. 14 Characters

COMING SOON


