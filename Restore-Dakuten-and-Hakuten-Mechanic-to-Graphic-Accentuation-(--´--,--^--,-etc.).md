To do: Nickname Screen support.

Code edited from Japanese release ([pokered-jp (luckytyphlosion)](https://github.com/luckytyphlosion/pokered-jp)).

## [home\text.asm](https://github.com/pret/pokered/blob/master/home/text.asm)

``` diff
...
	dict "<TARGET>",  PlaceMoveTargetsName
	dict "<USER>",    PlaceMoveUsersName

+	cp "´"
+	jr z, .placeCombiningChar
+	cp "^"
+	jr z, .placeCombiningChar
+	cp "`"
+	jr z, .placeCombiningChar
+	cp "~"
+	jr z, .placeCombiningChar
+	cp "*1" ; ponto do "j"
+	jr z, .placeCombiningChar
+	cp "*2" ; ponto do "i" e "l"
+	jr z, .placeCombiningChar
+	cp "¨"
+	jr nz, .placeChar
+.placeCombiningChar
+	push hl
+	ld bc, -SCREEN_WIDTH
+	add hl, bc
+	ld [hl], a
+	pop hl
+	jr NextChar
+.placeChar

	ld [hli], a
	call PrintLetterDelay

NextChar::
	inc de
	jp PlaceNextChar
...
```

## [charmap.asm](https://github.com/pret/pokered/blob/master/charmap.asm)

``` diff
...
	charmap "'v",        $bf

+	charmap "´",         $c0
+	charmap "^",         $c1
+	charmap "`",         $c2
+	charmap "~",         $c3
+	charmap "¨",         $c4
+	charmap "*1",        $c5 ; "j"
+	charmap "*2",        $c6 ; "i" e "l"

+	charmap "ç",         $c7
+	charmap "Ç",         $c8

	charmap "'",         $e0
...
```

## [font.png](https://github.com/pret/pokered/blob/master/gfx/font/font.png) in [gfx\font](https://github.com/pret/pokered/blob/master/gfx/font) 

![font](https://github.com/pret/pokered/assets/71769330/f9e48de9-748b-4643-bb01-5cbbe0531e3a)


To add accents in letters, you need to put the accents before the letter:

## [data\text\text_2.asm](https://github.com/pret/pokered/blob/master/data/text/text_2.asm)

``` diff
...
_OakSpeechText1::
-	text "Hello there!"
-	line "Welcome to the"
-	cont "world of #MON!"

-	para "My name is OAK!"
-	line "People call me"
-	cont "the #MON PROF!"

+	text "O*2l´a `a todos!"
+	line "Se*1ja bem-v*2indo"
+	cont "ao MUNDO POK´EMON!"

+	para "Meu nome ´e JO~AO!"
+	line "Pessoas me chamam"
+	cont "de L*2ing¨u*2iça!"
	prompt
...
_DoYouWantToNicknameText::
	text "Do you want to"
-       line "give a nickname"
+	line "g*2ive a n*2ickname"
	cont "to @"
	text_ram wcd6d
	text "?"
	done
...
```

## [data\yes_no_menu_strings.asm](https://github.com/pret/pokered/blob/master/data/yes_no_menu_strings.asm)

``` diff
...
	assert_table_length NUM_TWO_OPTION_MENUS

.NoYesMenu:
	db   "NO"
	next "YES@"

.YesNoMenu:
-       db   "YES"
-       next "NO@"

+	db   "SIM"
+	next "N~AO@"

.NorthWestMenu:
	db   "NORTH"
	next "WEST@"
...
```
![bgb00001](https://github.com/pret/pokered/assets/71769330/27e4335c-902e-4fbc-b42e-f02b080803f8)

[Preview in Video](https://www.youtube.com/watch?v=r4Gc-ZLDFkE)