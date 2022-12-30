First, this code not has development for me. This code is from Dannye, Rangi42 (in Red Star/Blue Star) and I think others persons from iimarckus, but I don't remenber who.

WORK IN PROGESS

Use [charmap.asm](https://github.com/pret/pokered/blob/master/charmap.asm) to know tile's number in the VRAM.

## Subtitles:

![unused](https://user-images.githubusercontent.com/71769330/210027099-dd925961-1954-47f4-9b73-47fcf3f24dda.png)
A 8x8 tile complete unused in vanilla.

![opcion](https://user-images.githubusercontent.com/71769330/210027116-cff97a5d-0553-48a0-9c1c-9317674e3639.png)
A 8x8 tile with limited use, you choose if want to remove.

## [gfx/font/font.png](https://github.com/pret/pokered/blob/master/gfx/font/font.png)

![font](https://user-images.githubusercontent.com/71769330/210029781-35e6328b-f760-4181-ba3d-e99539a20a63.png)

Limited use: `[` and `]` are only used in the Naming Screen ([data/text/alphabets.asm](https://github.com/pret/pokered/blob/master/data/text/alphabets.asm)).

`(` and `)` only are used in [data/text/alphabets.asm](https://github.com/pret/pokered/blob/master/data/text/alphabets.asm) and `_Museum2FText7` in [text/Museum2F.asm](https://github.com/pret/pokered/blob/master/text/Museum2F.asm):

``` diff
...
_Museum2FText7::
	text "Meteorite that"
	line "fell on MT.MOON."
-	cont "(MOON STONE?)"
	done
```

`;` only used in [data/text/alphabets.asm](https://github.com/pret/pokered/blob/master/data/text/alphabets.asm) and `_Mansion4Text7` in [text/PokemonMansionB1F.asm](https://github.com/pret/pokered/blob/master/text/PokemonMansionB1F.asm), one diary in Cinnabar's Mansion. This is odd, because the others diarys use `:` (typo?):

``` diff
...
_Mansion4Text7::
-	text "Diary; Sept. 1"
+       text "Diary: Sept. 1"
	line "MEWTWO is far too"
	cont "powerful."

	para "We have failed to"
	line "curb its vicious"
	cont "tendencies..."
	done
```
That second `.` (next to `/`, known in [charmap.asm](https://github.com/pret/pokered/blob/master/charmap.asm) as `<DOT>`) is used in [data/text/alphabets.asm](https://github.com/pret/pokered/blob/master/data/text/alphabets.asm), beyond [engine/movies/trade2.asm](https://github.com/pret/pokered/blob/master/engine/movie/trade2.asm):

``` diff
...
Trade_MonInfoText:
-	db   "──№<DOT>"
+       db   "──№."
	next ""
	next "OT/"
-	next "<ID>№<DOT>@"
+       next "<ID>№.@"
```
in [engine/menus/pokedex.asm](https://github.com/pret/pokered/blob/master/engine/menus/pokedex.asm):

``` diff
...
ShowPokedexDataInternal:
...
	call IndexToPokedex

	hlcoord 2, 8
	ld a, "№"
	ld [hli], a
-	ld a, "<DOT>"
+       ld a, "."
	ld [hli], a
	ld de, wd11e
	lb bc, LEADING_ZEROES | 1, 3
	call PrintNumber ; print pokedex number

	ld hl, wPokedexOwned
...
...
	jr nc, .next
	ld [hl], "0" ; if the weight is less than 10, put a 0 before the decimal point
.next
	inc hl
	ld a, [hli]
	ld [hld], a ; make space for the decimal point by moving the last digit forward one tile
-	ld [hl], "<DOT>" ; decimal point tile
+       ld [hl], "."
	pop af
	ldh [hDexWeight + 1], a ; restore original value of [hDexWeight + 1]
	pop af
	ldh [hDexWeight], a ; restore original value of [hDexWeight]
	pop hl
	inc hl ; hl = address of pokedex description text
	bccoord 1, 11
	ld a, %10
	ldh [hClearLetterPrintingDelayFlags], a
	call TextCommandProcessor ; print pokedex description text
```
and finally in  [engine/pokemon/status_screen.asm](https://github.com/pret/pokered/blob/master/engine/pokemon/status_screen.asm):

``` diff
...
StatusScreen:
...
	ldh [hTileAnimations], a
	hlcoord 19, 1
	lb bc, 6, 10
	call DrawLineBox ; Draws the box around name, HP and status
	ld de, -6
	add hl, de
-	ld [hl], "<DOT>"
+       ld [hl], "."
	dec hl
	ld [hl], "№"
...
```

Unused tiles: `ァ` (katakana small "a"), `ゥ` (katakana small "u"), `ェ` (katakana small "e").

the empty space below `z` is `の` (hiragana "no") in the japanese version and it remains in the nickname screen, as you can see in PrintNamingText in [engine/menus/naming_screen.asm](https://github.com/pret/pokered/blob/master/engine/menus/naming_screen.asm): 

![i](https://user-images.githubusercontent.com/71769330/210029763-7057161b-0870-48e1-9bf3-be0daa428e18.png)

``` diff
...
PrintNamingText:
	hlcoord 0, 1
	ld a, [wNamingScreenType]
	ld de, YourTextString
	and a
	jr z, .notNickname
	ld de, RivalsTextString
	dec a
	jr z, .notNickname
	ld a, [wcf91]
	ld [wMonPartySpriteSpecies], a
	push af
	farcall WriteMonPartySpriteOAMBySpecies
	pop af
	ld [wd11e], a
	call GetMonName
	hlcoord 4, 1
	call PlaceString
-	ld hl, $1
-	add hl, bc
-	ld [hl], "の" ; leftover from Japanese version; blank tile $c9 in English
	hlcoord 1, 3
	ld de, NicknameTextString
	jr .placeString
.notNickname
...
```
To delete this code, just delete the red lines above, but, thanks to this code, can make print `'s` after Mon's name with this change:

``` diff
...
	hlcoord 4, 1
	call PlaceString
-	ld hl, $1
-	add hl, bc
-	ld [hl], "の" ; leftover from Japanese version; blank tile $c9 in English
+       ld hl, $0
+       add hl, bc
+       ld [hl], "'s"
	hlcoord 1, 3
	ld de, NicknameTextString
	jr .placeString
.notNickname
...
```

## [gfx/font/font_battle_extra.png](https://github.com/pret/pokered/blob/master/gfx/font/font_battle_extra.png)

This font is load in Battle Scene, Pokémon Party, Mon's Status Screens, when you Startup the PC and Naming Screen.

![font_battle_extra](https://user-images.githubusercontent.com/71769330/210029917-981e0130-98f9-45f7-b3fe-fbf2b96f76b0.png)

Limited use: `『` (japanese opening quote) this tile itself is unused, but when you see the 2nd page in Status Screen the BOLD P to print `PP` is load above this one. You can make [this tutorial](https://github.com/pret/pokered/wiki/Remove-Japanese-Opening-Quote-and-put-BOLD-P-in-gfx-font-font_battle_extra.png) to remove [gfx/font/P.png](https://github.com/pret/pokered/blob/master/gfx/font/P.png) and move his to [gfx/font/font_battle_extra.png](https://github.com/pret/pokered/blob/master/gfx/font/font_battle_extra.png).

`┌`, `─`, `┐`, `│`, `└`, `┘` and ` ` (tiles for Text Box and the empty space) that ones are complete desnecessary and they are load above the ones from [gfx/font/font_extra.png](https://github.com/pret/pokered/blob/master/gfx/font/font_extra.png).

Unused tiles: `…` (japanese ellipsis). 

The two others indent/hyphen are underscore tiles used in [engine/menus/naming_screen.asm](https://github.com/pret/pokered/blob/master/engine/menus/naming_screen.asm). There's no charmap for they.

![ii](https://user-images.githubusercontent.com/71769330/210035034-704df74a-bc7f-47cf-bba5-26ac6361debe.png)

If your [gfx/font/font_extra.png](https://github.com/pret/pokered/blob/master/gfx/font/font_extra.png) become like above, your [engine/menus/naming_screen.asm](https://github.com/pret/pokered/blob/master/engine/menus/naming_screen.asm) need to be supposed like this:

``` diff
...
PrintNicknameAndUnderscores:
	call CalcStringLength
	ld a, c
	ld [wNamingScreenNameLength], a
	hlcoord 10, 2
	lb bc, 1, 10
	call ClearScreenArea
	hlcoord 10, 2
	ld de, wStringBuffer
	call PlaceString
	hlcoord 10, 3
	ld a, [wNamingScreenType]
	cp NAME_MON_SCREEN
	jr nc, .pokemon1
	ld b, 7 ; player or rival max name length
	jr .playerOrRival1
.pokemon1
	ld b, 10 ; pokemon max name length
.playerOrRival1
-	ld a, $76 ; underscore tile id
+       ld a, $75 ; underscore tile id
.placeUnderscoreLoop
	ld [hli], a
	dec b
	jr nz, .placeUnderscoreLoop
	ld a, [wNamingScreenType]
	cp NAME_MON_SCREEN
	ld a, [wNamingScreenNameLength]
	jr nc, .pokemon2
	cp 7 ; player or rival max name length
	jr .playerOrRival2
.pokemon2
	cp 10 ; pokemon max name length
.playerOrRival2
	jr nz, .emptySpacesRemaining
	; when all spaces are filled, force the cursor onto the ED tile
	call EraseMenuCursor
	ld a, $11 ; "ED" x coord
	ld [wTopMenuItemX], a
	ld a, $5 ; "ED" y coord
	ld [wCurrentMenuItem], a
	ld a, [wNamingScreenType]
	cp NAME_MON_SCREEN
	ld a, 9 ; keep the last underscore raised
	jr nc, .pokemon3
	ld a, 6 ; keep the last underscore raised
.pokemon3
.emptySpacesRemaining
	ld c, a
	ld b, $0
	hlcoord 10, 3
	add hl, bc
-	ld [hl], $77 ; raised underscore tile id
+       ld [hl], $76 ; raised underscore tile id
	ret

; calculates the length of the string at wStringBuffer and stores it in c
CalcStringLength:
...
```

## [gfx/font/font_extra.png](https://github.com/pret/pokered/blob/master/gfx/font/font_extra.png)

This font is load in Overworld.

![font_extra](https://user-images.githubusercontent.com/71769330/210024806-2067036c-d7d9-4bd9-9a0f-df4f9e7f96e3.png)

Unused tiles: the BOLD incomplete alphabet `A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `L`, `M`. Probably this has come from Yoshi no Tamago (JP)/Yoshi (US)/Mario & Yoshi (EU), who too has developt earlier by Game Freak. 

`ぃ` (hiragana small "i"), `ぅ` (hiragana small "u"), `‘`, `’`, `“`, `”`, `·`, `…`, `ぁ` (hiragana small "a"), `ぇ` (hiragana small "e") and `ぉ` (hiragana small "o").

The Bold `V` and `S` has used in the Link Battle Screen ([engine/battle/link_battle_versus_text.asm](https://github.com/pret/pokered/blob/master/engine/battle/link_battle_versus_text.asm)):

``` diff
; display "[player] VS [enemy]" text box with pokeballs representing their parties next to the names
DisplayLinkBattleVersusTextBox:
	call LoadTextBoxTilePatterns
	hlcoord 3, 4
	ld b, 7
	ld c, 12
	call TextBoxBorder
	hlcoord 4, 5
	ld de, wPlayerName
	call PlaceString
	hlcoord 4, 10
	ld de, wLinkEnemyTrainerName
	call PlaceString
; place bold "VS" tiles between the names
	hlcoord 9, 8
-       ld a, $69
+	ld a, "<BOLD_V>"
	ld [hli], a
-       ld [hl], $6a
+	ld [hl], "<BOLD_S>"
	xor a
	ld [wUpdateSpritesEnabled], a
	callfar SetupPlayerAndEnemyPokeballs
	ld c, 150
	jp DelayFrames
```

The alternative `:` (known in [charmap.asm](https://github.com/pret/pokered/blob/master/charmap.asm) as `<COLON>`) is used to print Time in [engine/movie/hall_of_fame.asm](https://github.com/pret/pokered/blob/master/engine/movie/hall_of_fame.asm):

``` diff
...
HoFDisplayPlayerStats:
	SetEvent EVENT_HALL_OF_FAME_DEX_RATING
	predef DisplayDexRating
	hlcoord 0, 4
	ld b, 6
	ld c, 10
	call TextBoxBorder
	hlcoord 5, 0
	ld b, 2
	ld c, 9
	call TextBoxBorder
	hlcoord 7, 2
	ld de, wPlayerName
	call PlaceString
	hlcoord 1, 6
	ld de, HoFPlayTimeText
	call PlaceString
	hlcoord 5, 7
	ld de, wPlayTimeHours
	lb bc, 1, 3
	call PrintNumber
-	ld [hl], $6d
+       ld [hl], "<COLON>"
	inc hl
	ld de, wPlayTimeMinutes
...
```

and in [engine/menus/main_menu.asm](https://github.com/pret/pokered/blob/master/engine/menus/main_menu.asm):

``` diff
...
PrintPlayTime:
	ld de, wPlayTimeHours
	lb bc, 1, 3
	call PrintNumber
-	ld [hl], $6d
+       ld [hl], "<COLON>"
	inc hl
	ld de, wPlayTimeMinutes
	lb bc, LEADING_ZEROES | 1, 2
	jp PrintNumber
...
```

## [gfx/battle/battle_hud_2.png](https://github.com/pret/pokered/blob/master/gfx/battle/battle_hud_2.png)

This is one of three Battle Huds who obviously load in Battle Scene.

![battle_hud_2](https://user-images.githubusercontent.com/71769330/210024809-d7fdc0e2-9674-4619-989c-9052219926c7.png)

Unused tiles: `…` (japanese ellipsis).

I'm marking this because you can replace `…` with a character [engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/battle/core.asm):

``` diff
...
LoadHudTilePatterns:
	ldh a, [rLCDC]
	add a ; is LCD disabled?
	jr c, .lcdEnabled
.lcdDisabled
	ld hl, BattleHudTiles1
	ld de, vChars2 tile $6d
	ld bc, BattleHudTiles1End - BattleHudTiles1
	ld a, BANK(BattleHudTiles1)
	call FarCopyDataDouble
	ld hl, BattleHudTiles2
	ld de, vChars2 tile $73
	ld bc, BattleHudTiles3End - BattleHudTiles2
	ld a, BANK(BattleHudTiles2)
	jp FarCopyDataDouble
.lcdEnabled
	ld de, BattleHudTiles1
	ld hl, vChars2 tile $6d
	lb bc, BANK(BattleHudTiles1), (BattleHudTiles1End - BattleHudTiles1) / $8
	call CopyVideoDataDouble
	ld de, BattleHudTiles2
	ld hl, vChars2 tile $73
	lb bc, BANK(BattleHudTiles2), (BattleHudTiles3End - BattleHudTiles2) / $8
	jp CopyVideoDataDouble
...
```

[gfx/font.asm](https://github.com/pret/pokered/blob/master/gfx/font.asm):

``` diff
PokemonLogoGraphics: INCBIN "gfx/title/pokemon_logo.2bpp"
FontGraphics:: INCBIN "gfx/font/font.1bpp"
FontGraphicsEnd::

ABTiles: INCBIN "gfx/font/AB.2bpp"

HpBarAndStatusGraphics:: INCBIN "gfx/font/font_battle_extra.2bpp"
HpBarAndStatusGraphicsEnd::

BattleHudTiles1: INCBIN "gfx/battle/battle_hud_1.1bpp"
BattleHudTiles1End:
BattleHudTiles2: INCBIN "gfx/battle/battle_hud_2.1bpp"
BattleHudTiles3: INCBIN "gfx/battle/battle_hud_3.1bpp"
BattleHudTiles3End:
...
```


