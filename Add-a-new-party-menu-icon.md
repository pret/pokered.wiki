Obs.: this only read one SECTION, limited to 1024 tiles (127 pokémons icons + 1 null). So, Pinsir is the last pokémon with icon load corretyly. Pokémon aheads have icons garbage, but dont crash the game.

[constants\icon_constants.asm](https://github.com/pret/pokered/blob/master/constants/icon_constants.asm):

``` diff
; party menu icons
-; used in MonPartySpritePointers (see data/icon_pointers.asm)
	const_def
-	const ICON_MON       ; $0
-	const ICON_BALL      ; $1
-	const ICON_HELIX     ; $2
-	const ICON_FAIRY     ; $3
-	const ICON_BIRD      ; $4
-	const ICON_WATER     ; $5
-	const ICON_BUG       ; $6
-	const ICON_GRASS     ; $7
-	const ICON_SNAKE     ; $8
-	const ICON_QUADRUPED ; $9
+	const ICON_NULL
+	const ICON_BULBASAUR
+	const ICON_IVYSAUR
+	const ICON_VENUSAUR
+	const ICON_CHARMANDER
+	const ICON_CHARMELEON
+	const ICON_CHARIZARD
+	const ICON_SQUIRTLE
+	const ICON_WARTORTLE
+	const ICON_BLASTOISE
+	const ICON_CATERPIE
+	const ICON_METAPOD
+	const ICON_BUTTERFREE
+	const ICON_WEEDLE
+	const ICON_KAKUNA
+	const ICON_BEEDRILL
+	const ICON_PIDGEY
+	const ICON_PIDGEOTTO
+	const ICON_PIDGEOT
+	const ICON_RATTATA
+	const ICON_RATICATE
+	const ICON_SPEAROW
+	const ICON_FEAROW
+	const ICON_EKANS
+	const ICON_ARBOK
+	const ICON_PIKACHU
+	const ICON_RAICHU
+	const ICON_SANDSHREW
+	const ICON_SANDSLASH
+	const ICON_NIDORAN_F
+	const ICON_NIDORINA
+	const ICON_NIDOQUEEN
+	const ICON_NIDORAN_M
+	const ICON_NIDORINO
+	const ICON_NIDOKING
+	const ICON_CLEFAIRY
+	const ICON_CLEFABLE
+	const ICON_VULPIX
+	const ICON_NINETALES
+	const ICON_JIGGLYPUFF
+	const ICON_WIGGLYTUFF
+	const ICON_ZUBAT
+	const ICON_GOLBAT
+	const ICON_ODDISH
+	const ICON_GLOOM
+	const ICON_VILEPLUME
+	const ICON_PARAS
+	const ICON_PARASECT
+	const ICON_VENONAT
+	const ICON_VENOMOTH
+	const ICON_DIGLETT
+	const ICON_DUGTRIO
+	const ICON_MEOWTH
+	const ICON_PERSIAN
+	const ICON_PSYDUCK
+	const ICON_GOLDUCK
+	const ICON_MANKEY
+	const ICON_PRIMEAPE
+	const ICON_GROWLITHE
+	const ICON_ARCANINE
+	const ICON_POLIWAG
+	const ICON_POLIWHIRL
+	const ICON_POLIWRATH
+	const ICON_ABRA
+	const ICON_KADABRA
+	const ICON_ALAKAZAM
+	const ICON_MACHOP
+	const ICON_MACHOKE
+	const ICON_MACHAMP
+	const ICON_BELLSPROUT
+	const ICON_WEEPINBELL
+	const ICON_VICTREEBEL
+	const ICON_TENTACOOL
+	const ICON_TENTACRUEL
+	const ICON_GEODUDE
+	const ICON_GRAVELER
+	const ICON_GOLEM
+	const ICON_PONYTA
+	const ICON_RAPIDASH
+	const ICON_SLOWPOKE
+	const ICON_SLOWBRO
+	const ICON_MAGNEMITE
+	const ICON_MAGNETON
+	const ICON_FARFETCHD
+	const ICON_DODUO
+	const ICON_DODRIO
+	const ICON_SEEL
+	const ICON_DEWGONG
+	const ICON_GRIMER
+	const ICON_MUK
+	const ICON_SHELLDER
+	const ICON_CLOYSTER
+	const ICON_GASTLY
+	const ICON_HAUNTER
+	const ICON_GENGAR
+	const ICON_ONIX
+	const ICON_DROWZEE
+	const ICON_HYPNO
+	const ICON_KRABBY
+	const ICON_KINGLER
+	const ICON_VOLTORB
+	const ICON_ELECTRODE
+	const ICON_EXEGGCUTE
+	const ICON_EXEGGUTOR
+	const ICON_CUBONE
+	const ICON_MAROWAK
+	const ICON_HITMONLEE
+	const ICON_HITMONCHAN
+	const ICON_LICKITUNG
+	const ICON_KOFFING
+	const ICON_WEEZING
+	const ICON_RHYHORN
+	const ICON_RHYDON
+	const ICON_CHANSEY
+	const ICON_TANGELA
+	const ICON_KANGASKHAN
+	const ICON_HORSEA
+	const ICON_SEADRA
+	const ICON_GOLDEEN
+	const ICON_SEAKING
+	const ICON_STARYU
+	const ICON_STARMIE
+	const ICON_MR_MIME
+	const ICON_SCYTHER
+	const ICON_JYNX
+	const ICON_ELECTABUZZ
+	const ICON_MAGMAR
+	const ICON_PINSIR
+	const ICON_TAUROS
+	const ICON_MAGIKARP
+	const ICON_GYARADOS
+	const ICON_LAPRAS
+	const ICON_DITTO
+	const ICON_EEVEE
+	const ICON_VAPOREON
+	const ICON_JOLTEON
+	const ICON_FLAREON
+	const ICON_PORYGON
+	const ICON_OMANYTE
+	const ICON_OMASTAR
+	const ICON_KABUTO
+	const ICON_KABUTOPS
+	const ICON_AERODACTYL
+	const ICON_SNORLAX
+	const ICON_ARTICUNO
+	const ICON_ZAPDOS
+	const ICON_MOLTRES
+	const ICON_DRATINI
+	const ICON_DRAGONAIR
+	const ICON_DRAGONITE
+	const ICON_MEWTWO
+	const ICON_MEW

DEF ICON_TRADEBUBBLE EQU $e

DEF ICONOFFSET EQU $40 ; difference between alternating icon frames' tile IDs
```

delete [data\icon_pointers.asm](https://github.com/pret/pokered/blob/master/data/icon_pointers.asm).

[data\pokemon\menu_icons.asm](https://github.com/pret/pokered/blob/master/data/pokemon/menu_icons.asm):

``` diff
MonPartyData:
-	nybble_array MonPartyData
-	nybble ICON_GRASS     ; Bulbasaur
-	nybble ICON_GRASS     ; Ivysaur
-	nybble ICON_GRASS     ; Venusaur
-	nybble ICON_MON       ; Charmander
-	nybble ICON_MON       ; Charmeleon
-	nybble ICON_MON       ; Charizard
-	nybble ICON_WATER     ; Squirtle
-	nybble ICON_WATER     ; Wartortle
-	nybble ICON_WATER     ; Blastoise
-	nybble ICON_BUG       ; Caterpie
-	nybble ICON_BUG       ; Metapod
-	nybble ICON_BUG       ; Butterfree
-	nybble ICON_BUG       ; Weedle
-	nybble ICON_BUG       ; Kakuna
-	nybble ICON_BUG       ; Beedrill
-	nybble ICON_BIRD      ; Pidgey
-	nybble ICON_BIRD      ; Pidgeotto
-	nybble ICON_BIRD      ; Pidgeot
-	nybble ICON_QUADRUPED ; Rattata
-	nybble ICON_QUADRUPED ; Raticate
-	nybble ICON_BIRD      ; Spearow
-	nybble ICON_BIRD      ; Fearow
-	nybble ICON_SNAKE     ; Ekans
-	nybble ICON_SNAKE     ; Arbok
-	nybble ICON_FAIRY     ; Pikachu
-	nybble ICON_FAIRY     ; Raichu
-	nybble ICON_MON       ; Sandshrew
-	nybble ICON_MON       ; Sandslash
-	nybble ICON_MON       ; NidoranF
-	nybble ICON_MON       ; Nidorina
-	nybble ICON_MON       ; Nidoqueen
-	nybble ICON_MON       ; NidoranM
-	nybble ICON_MON       ; Nidorino
-	nybble ICON_MON       ; Nidoking
-	nybble ICON_FAIRY     ; Clefairy
-	nybble ICON_FAIRY     ; Clefable
-	nybble ICON_QUADRUPED ; Vulpix
-	nybble ICON_QUADRUPED ; Ninetales
-	nybble ICON_FAIRY     ; Jigglypuff
-	nybble ICON_FAIRY     ; Wigglytuff
-	nybble ICON_MON       ; Zubat
-	nybble ICON_MON       ; Golbat
-	nybble ICON_GRASS     ; Oddish
-	nybble ICON_GRASS     ; Gloom
-	nybble ICON_GRASS     ; Vileplume
-	nybble ICON_BUG       ; Paras
-	nybble ICON_BUG       ; Parasect
-	nybble ICON_BUG       ; Venonat
-	nybble ICON_BUG       ; Venomoth
-	nybble ICON_MON       ; Diglett
-	nybble ICON_MON       ; Dugtrio
-	nybble ICON_MON       ; Meowth
-	nybble ICON_MON       ; Persian
-	nybble ICON_MON       ; Psyduck
-	nybble ICON_MON       ; Golduck
-	nybble ICON_MON       ; Mankey
-	nybble ICON_MON       ; Primeape
-	nybble ICON_QUADRUPED ; Growlithe
-	nybble ICON_QUADRUPED ; Arcanine
-	nybble ICON_MON       ; Poliwag
-	nybble ICON_MON       ; Poliwhirl
-	nybble ICON_MON       ; Poliwrath
-	nybble ICON_MON       ; Abra
-	nybble ICON_MON       ; Kadabra
-	nybble ICON_MON       ; Alakazam
-	nybble ICON_MON       ; Machop
-	nybble ICON_MON       ; Machoke
-	nybble ICON_MON       ; Machamp
-	nybble ICON_GRASS     ; Bellsprout
-	nybble ICON_GRASS     ; Weepinbell
-	nybble ICON_GRASS     ; Victreebel
-	nybble ICON_WATER     ; Tentacool
-	nybble ICON_WATER     ; Tentacruel
-	nybble ICON_MON       ; Geodude
-	nybble ICON_MON       ; Graveler
-	nybble ICON_MON       ; Golem
-	nybble ICON_QUADRUPED ; Ponyta
-	nybble ICON_QUADRUPED ; Rapidash
-	nybble ICON_QUADRUPED ; Slowpoke
-	nybble ICON_MON       ; Slowbro
-	nybble ICON_BALL      ; Magnemite
-	nybble ICON_BALL      ; Magneton
-	nybble ICON_BIRD      ; Farfetch'd
-	nybble ICON_BIRD      ; Doduo
-	nybble ICON_BIRD      ; Dodrio
-	nybble ICON_WATER     ; Seel
-	nybble ICON_WATER     ; Dewgong
-	nybble ICON_MON       ; Grimer
-	nybble ICON_MON       ; Muk
-	nybble ICON_HELIX     ; Shellder
-	nybble ICON_HELIX     ; Cloyster
-	nybble ICON_MON       ; Gastly
-	nybble ICON_MON       ; Haunter
-	nybble ICON_MON       ; Gengar
-	nybble ICON_SNAKE     ; Onix
-	nybble ICON_MON       ; Drowzee
-	nybble ICON_MON       ; Hypno
-	nybble ICON_WATER     ; Krabby
-	nybble ICON_WATER     ; Kingler
-	nybble ICON_BALL      ; Voltorb
-	nybble ICON_BALL      ; Electrode
-	nybble ICON_GRASS     ; Exeggcute
-	nybble ICON_GRASS     ; Exeggutor
-	nybble ICON_MON       ; Cubone
-	nybble ICON_MON       ; Marowak
-	nybble ICON_MON       ; Hitmonlee
-	nybble ICON_MON       ; Hitmonchan
-	nybble ICON_MON       ; Lickitung
-	nybble ICON_MON       ; Koffing
-	nybble ICON_MON       ; Weezing
-	nybble ICON_QUADRUPED ; Rhyhorn
-	nybble ICON_MON       ; Rhydon
-	nybble ICON_FAIRY     ; Chansey
-	nybble ICON_GRASS     ; Tangela
-	nybble ICON_MON       ; Kangaskhan
-	nybble ICON_WATER     ; Horsea
-	nybble ICON_WATER     ; Seadra
-	nybble ICON_WATER     ; Goldeen
-	nybble ICON_WATER     ; Seaking
-	nybble ICON_HELIX     ; Staryu
-	nybble ICON_HELIX     ; Starmie
-	nybble ICON_MON       ; Mr.Mime
-	nybble ICON_BUG       ; Scyther
-	nybble ICON_MON       ; Jynx
-	nybble ICON_MON       ; Electabuzz
-	nybble ICON_MON       ; Magmar
-	nybble ICON_BUG       ; Pinsir
-	nybble ICON_QUADRUPED ; Tauros
-	nybble ICON_WATER     ; Magikarp
-	nybble ICON_SNAKE     ; Gyarados
-	nybble ICON_WATER     ; Lapras
-	nybble ICON_MON       ; Ditto
-	nybble ICON_QUADRUPED ; Eevee
-	nybble ICON_QUADRUPED ; Vaporeon
-	nybble ICON_QUADRUPED ; Jolteon
-	nybble ICON_QUADRUPED ; Flareon
-	nybble ICON_MON       ; Porygon
-	nybble ICON_HELIX     ; Omanyte
-	nybble ICON_HELIX     ; Omastar
-	nybble ICON_HELIX     ; Kabuto
-	nybble ICON_HELIX     ; Kabutops
-	nybble ICON_BIRD      ; Aerodactyl
-	nybble ICON_MON       ; Snorlax
-	nybble ICON_BIRD      ; Articuno
-	nybble ICON_BIRD      ; Zapdos
-	nybble ICON_BIRD      ; Moltres
-	nybble ICON_SNAKE     ; Dratini
-	nybble ICON_SNAKE     ; Dragonair
-	nybble ICON_SNAKE     ; Dragonite
-	nybble ICON_MON       ; Mewtwo
-	nybble ICON_MON       ; Mew
-	end_nybble_array NUM_POKEMON
+	db ICON_BULBASAUR     ; Bulbasaur
+	db ICON_IVYSAUR       ; Ivysaur
+	db ICON_VENUSAUR      ; Venusaur
+	db ICON_CHARMANDER    ; Charmander
+	db ICON_CHARMELEON    ; Charmeleon
+	db ICON_CHARIZARD     ; Charizard
+	db ICON_SQUIRTLE      ; Squirtle
+	db ICON_WARTORTLE     ; Wartortle
+	db ICON_BLASTOISE     ; Blastoise
+	db ICON_CATERPIE      ; Caterpie
+	db ICON_METAPOD       ; Metapod
+	db ICON_BUTTERFREE    ; Butterfree
+	db ICON_WEEDLE        ; Weedle
+	db ICON_KAKUNA        ; Kakuna
+	db ICON_BEEDRILL      ; Beedrill
+	db ICON_PIDGEY        ; Pidgey
+	db ICON_PIDGEOTTO     ; Pidgeotto
+	db ICON_PIDGEOT       ; Pidgeot
+	db ICON_RATTATA       ; Rattata
+	db ICON_RATICATE      ; Raticate
+	db ICON_SPEAROW       ; Spearow
+	db ICON_FEAROW        ; Fearow
+	db ICON_EKANS         ; Ekans
+	db ICON_ARBOK         ; Arbok
+	db ICON_PIKACHU       ; Pikachu
+	db ICON_RAICHU        ; Raichu
+	db ICON_SANDSHREW     ; Sandshrew
+	db ICON_SANDSLASH     ; Sandslash
+	db ICON_NIDORAN_F     ; NidoranF
+	db ICON_NIDORINA      ; Nidorina
+	db ICON_NIDOQUEEN     ; Nidoqueen
+	db ICON_NIDORAN_M     ; NidoranM
+	db ICON_NIDORINO      ; Nidorino
+	db ICON_NIDOKING      ; Nidoking
+	db ICON_CLEFAIRY      ; Clefairy
+	db ICON_CLEFABLE      ; Clefable
+	db ICON_VULPIX        ; Vulpix
+	db ICON_NINETALES     ; Ninetales
+	db ICON_JIGGLYPUFF    ; Jigglypuff
+	db ICON_WIGGLYTUFF    ; Wigglytuff
+	db ICON_ZUBAT         ; Zubat
+	db ICON_GOLBAT        ; Golbat
+	db ICON_ODDISH        ; Oddish
+	db ICON_GLOOM         ; Gloom
+	db ICON_VILEPLUME     ; Vileplume
+	db ICON_PARAS         ; Paras
+	db ICON_PARASECT      ; Parasect
+	db ICON_VENONAT       ; Venonat
+	db ICON_VENOMOTH      ; Venomoth
+	db ICON_DIGLETT       ; Diglett
+	db ICON_DUGTRIO       ; Dugtrio
+	db ICON_MEOWTH        ; Meowth
+	db ICON_PERSIAN       ; Persian
+	db ICON_PSYDUCK       ; Psyduck
+	db ICON_GOLDUCK       ; Golduck
+	db ICON_MANKEY        ; Mankey
+	db ICON_PRIMEAPE      ; Primeape
+	db ICON_GROWLITHE     ; Growlithe
+	db ICON_ARCANINE      ; Arcanine
+	db ICON_POLIWAG       ; Poliwag
+	db ICON_POLIWHIRL     ; Poliwhirl
+	db ICON_POLIWRATH     ; Poliwrath
+	db ICON_ABRA          ; Abra
+	db ICON_KADABRA       ; Kadabra
+	db ICON_ALAKAZAM      ; Alakazam
+	db ICON_MACHOP        ; Machop
+	db ICON_MACHOKE       ; Machoke
+	db ICON_MACHAMP       ; Machamp
+	db ICON_BELLSPROUT    ; Bellsprout
+	db ICON_WEEPINBELL    ; Weepinbell
+	db ICON_VICTREEBEL    ; Victreebel
+	db ICON_TENTACOOL     ; Tentacool
+	db ICON_TENTACRUEL    ; Tentacruel
+	db ICON_GEODUDE       ; Geodude
+	db ICON_GRAVELER      ; Graveler
+	db ICON_GOLEM         ; Golem
+	db ICON_PONYTA        ; Ponyta
+	db ICON_RAPIDASH      ; Rapidash
+	db ICON_SLOWPOKE      ; Slowpoke
+	db ICON_SLOWBRO       ; Slowbro
+	db ICON_MAGNEMITE     ; Magnemite
+	db ICON_MAGNETON      ; Magneton
+	db ICON_FARFETCHD     ; Farfetch'd
+	db ICON_DODUO         ; Doduo
+	db ICON_DODRIO        ; Dodrio
+	db ICON_SEEL          ; Seel
+	db ICON_DEWGONG       ; Dewgong
+	db ICON_GRIMER        ; Grimer
+	db ICON_MUK           ; Muk
+	db ICON_SHELLDER      ; Shellder
+	db ICON_CLOYSTER      ; Cloyster
+	db ICON_GASTLY        ; Gastly
+	db ICON_HAUNTER       ; Haunter
+	db ICON_GENGAR        ; Gengar
+	db ICON_ONIX          ; Onix
+	db ICON_DROWZEE       ; Drowzee
+	db ICON_HYPNO         ; Hypno
+	db ICON_KRABBY        ; Krabby
+	db ICON_KINGLER       ; Kingler
+	db ICON_VOLTORB       ; Voltorb
+	db ICON_ELECTRODE     ; Electrode
+	db ICON_EXEGGCUTE     ; Exeggcute
+	db ICON_EXEGGUTOR     ; Exeggutor
+	db ICON_CUBONE        ; Cubone
+	db ICON_MAROWAK       ; Marowak
+	db ICON_HITMONLEE     ; Hitmonlee
+	db ICON_HITMONCHAN    ; Hitmonchan
+	db ICON_LICKITUNG     ; Lickitung
+	db ICON_KOFFING       ; Koffing
+	db ICON_WEEZING       ; Weezing
+	db ICON_RHYHORN       ; Rhyhorn
+	db ICON_RHYDON        ; Rhydon
+	db ICON_CHANSEY       ; Chansey
+	db ICON_TANGELA       ; Tangela
+	db ICON_KANGASKHAN    ; Kangaskhan
+	db ICON_HORSEA        ; Horsea
+	db ICON_SEADRA        ; Seadra
+	db ICON_GOLDEEN       ; Goldeen
+	db ICON_SEAKING       ; Seaking
+	db ICON_STARYU        ; Staryu
+	db ICON_STARMIE       ; Starmie
+	db ICON_MR_MIME       ; Mr.Mime
+	db ICON_SCYTHER       ; Scyther
+	db ICON_JYNX          ; Jynx
+	db ICON_ELECTABUZZ    ; Electabuzz
+	db ICON_MAGMAR        ; Magmar
+	db ICON_PINSIR        ; Pinsir
+	db ICON_TAUROS        ; Tauros
+	db ICON_MAGIKARP      ; Magikarp
+	db ICON_GYARADOS      ; Gyarados
+	db ICON_LAPRAS        ; Lapras
+	db ICON_DITTO         ; Ditto
+	db ICON_EEVEE         ; Eevee
+	db ICON_VAPOREON      ; Vaporeon
+	db ICON_JOLTEON       ; Jolteon
+	db ICON_FLAREON       ; Flareon
+	db ICON_PORYGON       ; Porygon
+	db ICON_OMANYTE       ; Omanyte
+	db ICON_OMASTAR       ; Omastar
+	db ICON_KABUTO        ; Kabuto
+	db ICON_KABUTOPS      ; Kabutops
+	db ICON_AERODACTYL    ; Aerodactyl
+	db ICON_SNORLAX       ; Snorlax
+	db ICON_ARTICUNO      ; Articuno
+	db ICON_ZAPDOS        ; Zapdos
+	db ICON_MOLTRES       ; Moltres
+	db ICON_DRATINI       ; Dratini
+	db ICON_DRAGONAIR     ; Dragonair
+	db ICON_DRAGONITE     ; Dragonite
+	db ICON_MEWTWO        ; Mewtwo
+	db ICON_MEW           ; Mew
```
[engine\gfx\mon_icons.asm](https://github.com/pret/pokered/blob/master/engine/gfx/mon_icons.asm):

``` diff
...
	ld bc, $10
	ld a, [wCurrentMenuItem]
	call AddNTimes
-	ld c, ICONOFFSET
-	ld a, [hl]
-	cp ICON_BALL << 2
-	jr z, .editCoords
-	cp ICON_HELIX << 2
-	jr nz, .editTileIDS
-; ICON_BALL and ICON_HELIX only shake up and down
-.editCoords
-	dec hl
-	dec hl ; dec hl to the OAM y coord
-	ld c, $1 ; amount to increase the y coord by
-; otherwise, load a second sprite frame
-.editTileIDS
-	ld b, $4
-	ld de, $4
-.loop
-	ld a, [hl]
-	add c
+	ld a, [hl] ; contains tile number
+	bit 2, a
+	jr z, .firstFrame
+	sub 8
+.firstFrame
+	add 4
+	ld bc, 4
+rept 3
	ld [hl], a
-	add hl, de
-	dec b
-	jr nz, .loop
+	add hl, bc
+	inc a
+endr
+	ld [hl], a
+.done
	pop bc
	ld a, c
	jr .incTimer

; Party mon animations cycle between 2 frames.
; The members of the PartyMonSpeeds array specify the number of V-blanks
; that each frame lasts for green HP, yellow HP, and red HP in order.
; On the naming screen, the yellow HP speed is always used.
PartyMonSpeeds:
	db 5, 16, 32

-LoadMonPartySpriteGfx:
-; Load mon party sprite tile patterns into VRAM during V-blank.
-	ld hl, MonPartySpritePointers
-	ld a, $1c

LoadAnimSpriteGfx:
...
...
-LoadMonPartySpriteGfxWithLCDDisabled:
+LoadMonPartySpriteGfx: ; nickname screen, etc
+	call DisableLCD
+	ld a, [wcf91] ; contains mon id
+	ld [wd11e], a
+	push de
+	predef IndexToPokedex
+	pop de
+	ld a, [wd11e]
+	dec a
+	ld hl, MonPartyData
+	ld e, a
+	ld d, 0
+	add hl, de
+	ld a, [hl] ; read the icon id
+	ld hl, MonIcons
+	ld bc, $80
+	call AddNTimes ; hl now contains pointer to mon icon
+	ld a, BANK(MonIcons)
+	ld de, vSprites
+	call FarCopyData2
+	ld de, vSprites + $38 * $10
+	ld hl, TradeBubbleIconGFX
+	ld bc, $40
+	call CopyData
+	ld de, vSprites + $78 * $10
+	ld hl, TradeBubbleIconGFX + $40
+	ld bc, $40
+	call CopyData
+	jp EnableLCD

+LoadMonPartySpriteGfxWithLCDDisabled: ; party menu
; Load mon party sprite tile patterns into VRAM immediately by disabling the
; LCD.
	call DisableLCD
-	ld hl, MonPartySpritePointers
-	ld a, $1c
-	ld bc, $0
-.loop
+	xor a
	push af
-	push bc
+	ld hl, wPartySpecies
+.loop
+	; load the correct mon icon into each subsequent OAM slot
+	ld a, [hli] ; contains mon id
	push hl
-	add hl, bc
-	ld a, [hli]
-	ld e, a
-	ld a, [hli]
-	ld d, a
+	ld [wd11e], a
	push de
-	ld a, [hli]
-	ld c, a
-	swap c
-	ld b, $0
-	ld a, [hli]
-	ld e, [hl]
-	inc hl
-	ld d, [hl]
+	predef IndexToPokedex
+	pop de
+	ld a, [wd11e]
+	dec a
+	ld hl, MonPartyData
+	ld e, a
+	ld d, 0
+	add hl, de
+	ld a, [hl] ; read the icon id
+	ld hl, MonIcons
+	ld bc, $80
+	call AddNTimes
+	ld d, h
+	ld e, l
+	pop hl
+	pop af
+	push af
+	push hl
+	ld h, d
+	ld l, e
+	push hl
+	ld hl, vSprites
+	ld bc, $80
+	call AddNTimes
+	ld d, h
+	ld e, l
+	ld a, BANK(MonIcons)
+	ld bc, $80
	pop hl
	call FarCopyData2
	pop hl
-	pop bc
-	ld a, $6
-	add c
-	ld c, a
+	ld a, [wPartyCount]
+	ld b, a
	pop af
-	dec a
-	jr nz, .loop
+	inc a
+	cp b
+	jr z, .done
+	push af
+	jr .loop
+.done
	jp EnableLCD

-INCLUDE "data/icon_pointers.asm"

WriteMonPartySpriteOAMByPartyIndex:
; Write OAM blocks for the party mon in [hPartyMonIndex].
	push hl
	push de
	push bc
-	ldh a, [hPartyMonIndex]
-	ld hl, wPartySpecies
-	ld e, a
-	ld d, 0
-	add hl, de
-	ld a, [hl]
	call GetPartyMonSpriteID
-	ld [wOAMBaseTile], a
	call WriteMonPartySpriteOAM
	pop bc
	pop de
...
...
	ldh [hPartyMonIndex], a
	ld a, [wMonPartySpriteSpecies]
	call GetPartyMonSpriteID
-	ld [wOAMBaseTile], a
-	jr WriteMonPartySpriteOAM

-UnusedPartyMonSpriteFunction:
-; This function is unused and doesn't appear to do anything useful. It looks
-; like it may have been intended to load the tile patterns and OAM data for
-; the mon party sprite associated with the species in [wcf91].
-; However, its calculations are off and it loads garbage data.
-	ld a, [wcf91]
-	call GetPartyMonSpriteID
-	push af
-	ld hl, vSprites tile $00
-	call .LoadTilePatterns
-	pop af
-	add $54
-	ld hl, vSprites tile $04
-	call .LoadTilePatterns
-	xor a
-	ld [wMonPartySpriteSpecies], a
-	jr WriteMonPartySpriteOAMBySpecies

-.LoadTilePatterns
-	push hl
-	add a
-	ld c, a
-	ld b, 0
-	ld hl, MonPartySpritePointers
-	add hl, bc
-	add hl, bc
-	add hl, bc
-	ld a, [hli]
-	ld e, a
-	ld a, [hli]
-	ld d, a
-	ld a, [hli]
-	ld c, a
-	ld a, [hli]
-	ld b, a
-	pop hl
-	jp CopyVideoData

WriteMonPartySpriteOAM:
; Write the OAM blocks for the first animation frame into the OAM buffer and
; make a copy at wMonPartySpritesSavedOAM.
	push af
	ld c, $10
	ld h, HIGH(wShadowOAM)
	ldh a, [hPartyMonIndex]
	swap a
	ld l, a
	add $10
	ld b, a
	pop af
-	cp ICON_HELIX << 2
-	jr z, .helix
-	call WriteSymmetricMonPartySpriteOAM
-	jr .makeCopy
-.helix
	call WriteAsymmetricMonPartySpriteOAM
; Make a copy of the OAM buffer with the first animation frame written so that
; we can flip back to it from the second frame by copying it back.
.makeCopy
	ld hl, wShadowOAM
	ld de, wMonPartySpritesSavedOAM
	ld bc, $60
	jp CopyData

GetPartyMonSpriteID:
-	ld [wd11e], a
-	predef IndexToPokedex
-	ld a, [wd11e]
-	ld c, a
-	dec a
-	srl a
-	ld hl, MonPartyData
-	ld e, a
-	ld d, 0
-	add hl, de
-	ld a, [hl]
-	bit 0, c
-	jr nz, .skipSwap
-	swap a ; use lower nybble if pokedex num is even
-.skipSwap
-	and $f0
-	srl a ; value == ICON constant << 2
-	srl a
+	ld a, [hPartyMonIndex]
+	add a
+	add a
+	add a
+	ld [wOAMBaseTile], a
	ret

INCLUDE "data/pokemon/menu_icons.asm"

-DEF INC_FRAME_1 EQUS "0, $20"
-DEF INC_FRAME_2 EQUS "$20, $20"

-BugIconFrame1:       INCBIN "gfx/icons/bug.2bpp", INC_FRAME_1
-PlantIconFrame1:     INCBIN "gfx/icons/plant.2bpp", INC_FRAME_1
-BugIconFrame2:       INCBIN "gfx/icons/bug.2bpp", INC_FRAME_2
-PlantIconFrame2:     INCBIN "gfx/icons/plant.2bpp", INC_FRAME_2
-SnakeIconFrame1:     INCBIN "gfx/icons/snake.2bpp", INC_FRAME_1
-QuadrupedIconFrame1: INCBIN "gfx/icons/quadruped.2bpp", INC_FRAME_1
-SnakeIconFrame2:     INCBIN "gfx/icons/snake.2bpp", INC_FRAME_2
-QuadrupedIconFrame2: INCBIN "gfx/icons/quadruped.2bpp", INC_FRAME_2

TradeBubbleIconGFX:  INCBIN "gfx/trade/bubble.2bpp"
```

[engine\menus\party_menu.asm](https://github.com/pret/pokered/blob/master/engine/menus/party_menu.asm):

``` diff
...
	ldh [hAutoBGTransferEnabled], a
	call ClearScreen
	call UpdateSprites

+RedrawPartyMenu__::
	farcall LoadMonPartySpriteGfxWithLCDDisabled ; load pokemon icon graphics

RedrawPartyMenu_::
...
```

[engine\menus\start_sub_menus.asm](https://github.com/pret/pokered/blob/master/engine/menus/start_sub_menus.asm):

``` diff
...
	call SwitchPartyMon_ClearGfx
	ld a, [wCurrentMenuItem]
	call SwitchPartyMon_ClearGfx
-	jp RedrawPartyMenu_
+	jp RedrawPartyMenu__

SwitchPartyMon_ClearGfx:
	push af
...
```
[engine\movie\trade.asm](https://github.com/pret/pokered/blob/master/engine/movie/trade.asm):

``` diff
...
Trade_AnimLeftToRight:
; Animates the mon moving from the left GB to the right one.
-	call Trade_InitGameboyTransferGfx
	ld a, $1
	ld [wTradedMonMovingRight], a
	ld a, %11100100
	ldh [rOBP0], a
	ld a, $54
	ld [wBaseCoordX], a
	ld a, $1c
	ld [wBaseCoordY], a
	ld a, [wLeftGBMonSpecies]
-	ld [wMonPartySpriteSpecies], a
+	ld [wcf91], a
+	call Trade_InitGameboyTransferGfx
	call Trade_WriteCircledMonOAM
	call Trade_DrawLeftGameboy
	call Trade_CopyTileMapToVRAM
	call Trade_DrawCableAcrossScreen
	ld hl, vBGMap1 + $8c
	call Trade_CopyCableTilesOffScreen
	ld b, $6
	call Trade_AnimMonMoveHorizontal
	ld a, $1
	ldh [hAutoBGTransferEnabled], a
	call Trade_DrawCableAcrossScreen
	ld b, $4
	call Trade_AnimMonMoveHorizontal
	call Trade_DrawRightGameboy
	ld b, $6
	call Trade_AnimMonMoveHorizontal
	xor a
	ldh [hAutoBGTransferEnabled], a
	call Trade_AnimMonMoveVertical
	jp ClearSprites

Trade_AnimRightToLeft:
; Animates the mon moving from the right GB to the left one.
-	call Trade_InitGameboyTransferGfx
	xor a
	ld [wTradedMonMovingRight], a
	ld a, $64
	ld [wBaseCoordX], a
	ld a, $44
	ld [wBaseCoordY], a
	ld a, [wRightGBMonSpecies]
-	ld [wMonPartySpriteSpecies], a
+	ld [wcf91], a
+	call Trade_InitGameboyTransferGfx
	call Trade_WriteCircledMonOAM
	call Trade_DrawRightGameboy
	call Trade_CopyTileMapToVRAM
...
...
	xor $3c ; make link cable flash
	ldh [rBGP], a
	ld hl, wShadowOAMSprite00TileID
+	ld a, [hl]
+	bit 2, a
+	jr z, .firstFrame
+	sub 8
+.firstFrame
+	add 4
+	ld bc, 4
+rept 3
+	ld [hl], a
+	add hl, bc
+	inc a
+endr
+	ld [hl], a
+	add hl, bc
	ld de, $4
-	ld c, $14
+	ld c, $10
.loop
	ld a, [hl]
	xor ICONOFFSET
...
```
[gfx\sprites.asm](https://github.com/pret/pokered/blob/master/gfx/sprites.asm):

``` diff
...
SeelSprite::             INCBIN "gfx/sprites/seel.2bpp"


+SECTION "NAMEHERE1", ROMX

+MonIcons::
+INCBIN "gfx/icons/null.2bpp"
+INCBIN "gfx/icons/bulbasaur.2bpp"
+INCBIN "gfx/icons/ivysaur.2bpp"
+INCBIN "gfx/icons/venusaur.2bpp"
+INCBIN "gfx/icons/charmander.2bpp"
+INCBIN "gfx/icons/charmeleon.2bpp"
+INCBIN "gfx/icons/charizard.2bpp"
+INCBIN "gfx/icons/squirtle.2bpp"
+INCBIN "gfx/icons/wartortle.2bpp"
+INCBIN "gfx/icons/blastoise.2bpp"
+INCBIN "gfx/icons/caterpie.2bpp"
+INCBIN "gfx/icons/metapod.2bpp"
+INCBIN "gfx/icons/butterfree.2bpp"
+INCBIN "gfx/icons/weedle.2bpp"
+INCBIN "gfx/icons/kakuna.2bpp"
+INCBIN "gfx/icons/beedrill.2bpp"
+INCBIN "gfx/icons/pidgey.2bpp"
+INCBIN "gfx/icons/pidgeotto.2bpp"
+INCBIN "gfx/icons/pidgeot.2bpp"
+INCBIN "gfx/icons/rattata.2bpp"
+INCBIN "gfx/icons/raticate.2bpp"
+INCBIN "gfx/icons/spearow.2bpp"
+INCBIN "gfx/icons/fearow.2bpp"
+INCBIN "gfx/icons/ekans.2bpp"
+INCBIN "gfx/icons/arbok.2bpp"
+INCBIN "gfx/icons/pikachu.2bpp"
+INCBIN "gfx/icons/raichu.2bpp"
+INCBIN "gfx/icons/sandshrew.2bpp"
+INCBIN "gfx/icons/sandslash.2bpp"
+INCBIN "gfx/icons/nidoran_f.2bpp"
+INCBIN "gfx/icons/nidorina.2bpp"
+INCBIN "gfx/icons/nidoqueen.2bpp"
+INCBIN "gfx/icons/nidoran_m.2bpp"
+INCBIN "gfx/icons/nidorino.2bpp"
+INCBIN "gfx/icons/nidoking.2bpp"
+INCBIN "gfx/icons/clefairy.2bpp"
+INCBIN "gfx/icons/clefable.2bpp"
+INCBIN "gfx/icons/vulpix.2bpp"
+INCBIN "gfx/icons/ninetales.2bpp"
+INCBIN "gfx/icons/jigglypuff.2bpp"
+INCBIN "gfx/icons/wigglytuff.2bpp"
+INCBIN "gfx/icons/zubat.2bpp"
+INCBIN "gfx/icons/golbat.2bpp"
+INCBIN "gfx/icons/oddish.2bpp"
+INCBIN "gfx/icons/gloom.2bpp"
+INCBIN "gfx/icons/vileplume.2bpp"
+INCBIN "gfx/icons/paras.2bpp"
+INCBIN "gfx/icons/parasect.2bpp"
+INCBIN "gfx/icons/venonat.2bpp"
+INCBIN "gfx/icons/venomoth.2bpp"
+INCBIN "gfx/icons/diglett.2bpp"
+INCBIN "gfx/icons/dugtrio.2bpp"
+INCBIN "gfx/icons/meowth.2bpp"
+INCBIN "gfx/icons/persian.2bpp"
+INCBIN "gfx/icons/psyduck.2bpp"
+INCBIN "gfx/icons/golduck.2bpp"
+INCBIN "gfx/icons/mankey.2bpp"
+INCBIN "gfx/icons/primeape.2bpp"
+INCBIN "gfx/icons/growlithe.2bpp"
+INCBIN "gfx/icons/arcanine.2bpp"
+INCBIN "gfx/icons/poliwag.2bpp"
+INCBIN "gfx/icons/poliwhirl.2bpp"
+INCBIN "gfx/icons/poliwrath.2bpp"
+INCBIN "gfx/icons/abra.2bpp"
+INCBIN "gfx/icons/kadabra.2bpp"
+INCBIN "gfx/icons/alakazam.2bpp"
+INCBIN "gfx/icons/machop.2bpp"
+INCBIN "gfx/icons/machoke.2bpp"
+INCBIN "gfx/icons/machamp.2bpp"
+INCBIN "gfx/icons/bellsprout.2bpp"
+INCBIN "gfx/icons/weepinbell.2bpp"
+INCBIN "gfx/icons/victreebel.2bpp"
+INCBIN "gfx/icons/tentacool.2bpp"
+INCBIN "gfx/icons/tentacruel.2bpp"
+INCBIN "gfx/icons/geodude.2bpp"
+INCBIN "gfx/icons/graveler.2bpp"
+INCBIN "gfx/icons/golem.2bpp"
+INCBIN "gfx/icons/ponyta.2bpp"
+INCBIN "gfx/icons/rapidash.2bpp"
+INCBIN "gfx/icons/slowpoke.2bpp"
+INCBIN "gfx/icons/slowbro.2bpp"
+INCBIN "gfx/icons/magnemite.2bpp"
+INCBIN "gfx/icons/magneton.2bpp"
+INCBIN "gfx/icons/farfetchd.2bpp"
+INCBIN "gfx/icons/doduo.2bpp"
+INCBIN "gfx/icons/dodrio.2bpp"
+INCBIN "gfx/icons/seel.2bpp"
+INCBIN "gfx/icons/dewgong.2bpp"
+INCBIN "gfx/icons/grimer.2bpp"
+INCBIN "gfx/icons/muk.2bpp"
+INCBIN "gfx/icons/shellder.2bpp"
+INCBIN "gfx/icons/cloyster.2bpp"
+INCBIN "gfx/icons/gastly.2bpp"
+INCBIN "gfx/icons/haunter.2bpp"
+INCBIN "gfx/icons/gengar.2bpp"
+INCBIN "gfx/icons/onix.2bpp"
+INCBIN "gfx/icons/drowzee.2bpp"
+INCBIN "gfx/icons/hypno.2bpp"
+INCBIN "gfx/icons/krabby.2bpp"
+INCBIN "gfx/icons/kingler.2bpp"
+INCBIN "gfx/icons/voltorb.2bpp"
+INCBIN "gfx/icons/electrode.2bpp"
+INCBIN "gfx/icons/exeggcute.2bpp"
+INCBIN "gfx/icons/exeggutor.2bpp"
+INCBIN "gfx/icons/cubone.2bpp"
+INCBIN "gfx/icons/marowak.2bpp"
+INCBIN "gfx/icons/hitmonlee.2bpp"
+INCBIN "gfx/icons/hitmonchan.2bpp"
+INCBIN "gfx/icons/lickitung.2bpp"
+INCBIN "gfx/icons/koffing.2bpp"
+INCBIN "gfx/icons/weezing.2bpp"
+INCBIN "gfx/icons/rhyhorn.2bpp"
+INCBIN "gfx/icons/rhydon.2bpp"
+INCBIN "gfx/icons/chansey.2bpp"
+INCBIN "gfx/icons/tangela.2bpp"
+INCBIN "gfx/icons/kangaskhan.2bpp"
+INCBIN "gfx/icons/horsea.2bpp"
+INCBIN "gfx/icons/seadra.2bpp"
+INCBIN "gfx/icons/goldeen.2bpp"
+INCBIN "gfx/icons/seaking.2bpp"
+INCBIN "gfx/icons/staryu.2bpp"
+INCBIN "gfx/icons/starmie.2bpp"
+INCBIN "gfx/icons/mr.mime.2bpp"
+INCBIN "gfx/icons/scyther.2bpp"
+INCBIN "gfx/icons/jynx.2bpp"
+INCBIN "gfx/icons/electabuzz.2bpp"
+INCBIN "gfx/icons/magmar.2bpp"
+INCBIN "gfx/icons/pinsir.2bpp"


+SECTION "NAMEHERE2", ROMX

+INCBIN "gfx/icons/tauros.2bpp"
+INCBIN "gfx/icons/magikarp.2bpp"
+INCBIN "gfx/icons/gyarados.2bpp"
+INCBIN "gfx/icons/lapras.2bpp"
+INCBIN "gfx/icons/ditto.2bpp"
+INCBIN "gfx/icons/eevee.2bpp"
+INCBIN "gfx/icons/vaporeon.2bpp"
+INCBIN "gfx/icons/jolteon.2bpp"
+INCBIN "gfx/icons/flareon.2bpp"
+INCBIN "gfx/icons/porygon.2bpp"
+INCBIN "gfx/icons/omanyte.2bpp"
+INCBIN "gfx/icons/omastar.2bpp"
+INCBIN "gfx/icons/kabuto.2bpp"
+INCBIN "gfx/icons/kabutops.2bpp"
+INCBIN "gfx/icons/aerodactyl.2bpp"
+INCBIN "gfx/icons/snorlax.2bpp"
+INCBIN "gfx/icons/articuno.2bpp"
+INCBIN "gfx/icons/zapdos.2bpp"
+INCBIN "gfx/icons/moltres.2bpp"
+INCBIN "gfx/icons/dratini.2bpp"
+INCBIN "gfx/icons/dragonair.2bpp"
+INCBIN "gfx/icons/dragonite.2bpp"
+INCBIN "gfx/icons/mewtwo.2bpp"
+INCBIN "gfx/icons/mew.2bpp"
```

