Observe: this only reads one SECTION, limited to 1024 tiles (127 pokémon icons + 1 null). So, Pinsir is the last pokémon whose icon will load correctly. Pokémon after that have garbage icons, but dont crash the game.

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

ZIP file of all the 151 (+ null) pokemon icons shown below, named and separated: https://file.io/p6t6qwhggPtp


![null](https://user-images.githubusercontent.com/71769330/233809887-150caf18-6016-4181-9a46-4b48c211eece.png)
![abra](https://user-images.githubusercontent.com/71769330/233808821-639a2cdd-f80c-4dfd-8cd6-a993b38a4093.png)
![aerodactyl](https://user-images.githubusercontent.com/71769330/233808872-44b19b87-ea4a-4d10-b464-a96b0cae2afd.png)
![alakazam](https://user-images.githubusercontent.com/71769330/233808874-14cbbb77-b19d-4dfd-8b1a-789966c9dcb6.png)
![arbok](https://user-images.githubusercontent.com/71769330/233808875-1aac75cb-632e-49d4-bdd8-afd356c9dffc.png)
![arcanine](https://user-images.githubusercontent.com/71769330/233808877-9e1a62d3-2554-44d8-94d1-572b7b22125c.png)
![articuno](https://user-images.githubusercontent.com/71769330/233808878-ebadbe7c-9773-45fa-ae57-31ce101551e0.png)
![beedrill](https://user-images.githubusercontent.com/71769330/233808880-f3e5ddfd-7691-4cd0-9937-dadfd7fe93f8.png)
![bellsprout](https://user-images.githubusercontent.com/71769330/233808881-d9e70c3f-9472-4636-b22d-fee36ab8555d.png)
![blastoise](https://user-images.githubusercontent.com/71769330/233808883-9d5a5ac7-b464-4549-b741-42aa357f04db.png)
![bulbasaur](https://user-images.githubusercontent.com/71769330/233808886-81b8c059-e054-4c2c-a001-aa852d44a9ea.png)
![butterfree](https://user-images.githubusercontent.com/71769330/233808887-5d1053a0-6d28-4ccc-a101-447ffd9a0a24.png)
![caterpie](https://user-images.githubusercontent.com/71769330/233808888-9e7f310c-beac-4fb7-9a11-48b248b1532f.png)
![chansey](https://user-images.githubusercontent.com/71769330/233808889-1af86e15-a5b8-4d42-9b80-8b73b9766d20.png)
![charizard](https://user-images.githubusercontent.com/71769330/233808891-8301b571-972b-484b-95c8-1bfe1c1027d7.png)
![charmander](https://user-images.githubusercontent.com/71769330/233808892-9568b513-4c4b-40bc-89f8-20372564ebe0.png)
![charmeleon](https://user-images.githubusercontent.com/71769330/233808893-889c92f8-4f86-4800-890a-1cb48d5912da.png)
![clefable](https://user-images.githubusercontent.com/71769330/233808894-6112be89-cde4-4e2e-b36e-7d00322a8c6a.png)
![clefairy](https://user-images.githubusercontent.com/71769330/233808895-237f7842-a1bb-4dba-b68a-c2ab2856ed85.png)
![cloyster](https://user-images.githubusercontent.com/71769330/233808898-b7f19c7a-3059-4f93-9585-4483d65e3091.png)
![cubone](https://user-images.githubusercontent.com/71769330/233808899-36d70607-09d8-4bbf-9071-5adc43bf450f.png)
![dewgong](https://user-images.githubusercontent.com/71769330/233808900-1fa90830-b094-401f-98bf-0643bb44d380.png)
![diglett](https://user-images.githubusercontent.com/71769330/233808901-2b731b76-4d59-4c9f-8ee7-2e9136cee706.png)
![ditto](https://user-images.githubusercontent.com/71769330/233808902-f3a40396-0c03-4cdc-bcb9-efd70091c3ea.png)
![dodrio](https://user-images.githubusercontent.com/71769330/233808903-26ea382b-ddc2-429e-b767-ea2b84f16a2f.png)
![doduo](https://user-images.githubusercontent.com/71769330/233808904-fcb7138f-50aa-4e60-a9ec-ea8a1664950a.png)
![dragonair](https://user-images.githubusercontent.com/71769330/233808905-2d8bbd3b-143e-4b1b-bea2-d93c14fd54a6.png)
![dragonite](https://user-images.githubusercontent.com/71769330/233808906-ac572b5a-b1b6-4bee-a023-7274ce4f92eb.png)
![dratini](https://user-images.githubusercontent.com/71769330/233808907-b174ea39-13b5-4ab0-bef5-c062423fb46e.png)
![drowzee](https://user-images.githubusercontent.com/71769330/233808908-80f345a2-11d9-4ad1-999f-e37ae87f855f.png)
![dugtrio](https://user-images.githubusercontent.com/71769330/233808909-c702662d-de5a-49c8-8bcf-3380730bbd18.png)
![eevee](https://user-images.githubusercontent.com/71769330/233808910-11bb08ed-72e4-4dc5-888c-c83c400eae70.png)
![ekans](https://user-images.githubusercontent.com/71769330/233808911-23d23b8c-5332-473a-ab9f-461eb91248d0.png)
![electabuzz](https://user-images.githubusercontent.com/71769330/233808912-59f3d0de-ce68-4d38-9ca1-8797a533fe0b.png)
![electrode](https://user-images.githubusercontent.com/71769330/233808913-aec38a97-1daa-4d26-80fe-c972502f1756.png)
![exeggcute](https://user-images.githubusercontent.com/71769330/233808914-2932078d-86cd-4f75-93e3-9fbdfc0e2d63.png)
![exeggutor](https://user-images.githubusercontent.com/71769330/233808916-1b3279a0-34ea-4185-a9f3-8a7cdf851cea.png)
![farfetchd](https://user-images.githubusercontent.com/71769330/233808917-b6c8166f-7587-4b4c-92b1-e697fb6bb9d0.png)
![fearow](https://user-images.githubusercontent.com/71769330/233808918-df4e39ff-117d-4626-95a5-f4a47270249f.png)
![flareon](https://user-images.githubusercontent.com/71769330/233808919-753a505c-1d48-466f-8739-1dfe2a5ce7fc.png)
![gastly](https://user-images.githubusercontent.com/71769330/233809688-fb20b1d1-0324-48c7-ba25-60b400607e2c.png)
![gengar](https://user-images.githubusercontent.com/71769330/233809694-526eb636-438c-4756-a655-6e6ce66a788a.png)
![geodude](https://user-images.githubusercontent.com/71769330/233809698-c0302b97-278a-42f9-a0e6-5af9bac379d1.png)
![gloom](https://user-images.githubusercontent.com/71769330/233809702-14836872-0305-4ddd-a68d-afa838cb321b.png)
![golbat](https://user-images.githubusercontent.com/71769330/233809707-bdae4ae4-cc1a-49e3-ad8a-5b028749417d.png)
![goldeen](https://user-images.githubusercontent.com/71769330/233809710-96a76927-f302-4102-9c30-804474e98698.png)
![golduck](https://user-images.githubusercontent.com/71769330/233809715-252a2ead-1c9f-4a16-a871-6c8fd9405fe2.png)
![golem](https://user-images.githubusercontent.com/71769330/233809718-02f29793-81f9-463a-b60c-8152b38d1a6d.png)
![graveler](https://user-images.githubusercontent.com/71769330/233809722-cf534cca-1fc8-4ba8-a9b3-27da1106d6ef.png)
![grimer](https://user-images.githubusercontent.com/71769330/233809725-3a862018-d776-426d-ba79-f29314e79f26.png)
![growlithe](https://user-images.githubusercontent.com/71769330/233809728-6c66ff22-0f27-497c-94f8-15b00178201c.png)
![gyarados](https://user-images.githubusercontent.com/71769330/233809732-bde42877-1249-4772-acdd-11e90cef84d1.png)
![haunter](https://user-images.githubusercontent.com/71769330/233809736-597069e7-d7a2-48de-bbe5-1907660ea6ad.png)
![hitmonchan](https://user-images.githubusercontent.com/71769330/233809739-3e64552b-d964-4bb3-a264-f3e2f3f6d762.png)
![hitmonlee](https://user-images.githubusercontent.com/71769330/233809742-987d3c56-209b-4b74-ad1d-c858923f2553.png)
![horsea](https://user-images.githubusercontent.com/71769330/233809744-d6a6498c-1070-4ceb-ac9a-99c7c5f87b33.png)
![hypno](https://user-images.githubusercontent.com/71769330/233809748-f782ee46-bb8f-4490-8f68-de3463732b5b.png)
![ivysaur](https://user-images.githubusercontent.com/71769330/233809751-bba470e6-5655-4061-ac5f-5a48e1b9c039.png)
![jigglypuff](https://user-images.githubusercontent.com/71769330/233809754-3a2454a8-d43d-4467-93dc-d314b472f3a8.png)
![jolteon](https://user-images.githubusercontent.com/71769330/233809758-3f943474-186f-4667-ac1b-a28ee8b7d847.png)
![jynx](https://user-images.githubusercontent.com/71769330/233809761-f9c11e24-b70c-42e0-a082-70ccfb916637.png)
![kabuto](https://user-images.githubusercontent.com/71769330/233809764-04974cff-5b2d-4202-9d33-b259f0c4fbca.png)
![kabutops](https://user-images.githubusercontent.com/71769330/233809767-9fbb8e5e-b97b-437f-9efa-d7322960dc54.png)
![kadabra](https://user-images.githubusercontent.com/71769330/233809772-d608e90e-0833-4e2a-87b0-f40bf9e38d90.png)
![kakuna](https://user-images.githubusercontent.com/71769330/233809776-62c0ff49-d9ce-4293-af3b-649acf79de9a.png)
![kangaskhan](https://user-images.githubusercontent.com/71769330/233809780-23c2b693-1882-4807-8ce3-849c9516ee04.png)
![kingler](https://user-images.githubusercontent.com/71769330/233809783-ad49f786-04da-49d7-b1d8-848708fdaeee.png)
![koffing](https://user-images.githubusercontent.com/71769330/233809789-d1d2e977-c3af-407f-a0b3-25552ac48e3f.png)
![krabby](https://user-images.githubusercontent.com/71769330/233809793-20e913a8-be50-4b21-8a94-8bdb2c64e89b.png)
![lapras](https://user-images.githubusercontent.com/71769330/233809797-5eb60e6c-9b99-463d-a719-2977cc6e8586.png)
![lickitung](https://user-images.githubusercontent.com/71769330/233809800-de82d7b7-0ff7-41c8-b463-a95b9ea1fb06.png)
![machamp](https://user-images.githubusercontent.com/71769330/233809803-96b418b4-d9cb-4df1-90ea-4a6abe62d5a8.png)
![machoke](https://user-images.githubusercontent.com/71769330/233809807-fb34f57f-eac6-4821-a2b0-038b9e9064d3.png)
![machop](https://user-images.githubusercontent.com/71769330/233809811-40c35095-cedd-4cd7-ac9e-4eff54e77c2b.png)
![magikarp](https://user-images.githubusercontent.com/71769330/233809813-a5b5c086-b44a-435d-8f42-9c8920b13e9f.png)
![magmar](https://user-images.githubusercontent.com/71769330/233809815-11d07fd0-1a57-42c8-bede-75b910465d41.png)
![magnemite](https://user-images.githubusercontent.com/71769330/233809818-06c1a03b-99be-4f4e-8798-1b46b8b8ee0b.png)
![magneton](https://user-images.githubusercontent.com/71769330/233809821-c1763b09-0e44-4521-b890-255da0a45a21.png)
![mankey](https://user-images.githubusercontent.com/71769330/233809824-04e5df6d-6faf-4c34-a902-0707ede5af8f.png)
![marowak](https://user-images.githubusercontent.com/71769330/233809829-25b6d02a-6061-435e-bc81-6730c93601c7.png)
![meowth](https://user-images.githubusercontent.com/71769330/233809832-7e7cbcd6-3468-4889-b3b4-f2503e671a1b.png)
![metapod](https://user-images.githubusercontent.com/71769330/233809837-85df6371-21d8-482e-a295-4309c91660bf.png)
![mew](https://user-images.githubusercontent.com/71769330/233809841-9c9a1981-9397-464b-876e-6b6005934a55.png)
![mewtwo](https://user-images.githubusercontent.com/71769330/233809846-503f5b04-2adb-4f38-9d59-a5c072274518.png)
![moltres](https://user-images.githubusercontent.com/71769330/233809850-114fa59d-8ae8-4c72-8862-32516e93c6db.png)
![mr mime](https://user-images.githubusercontent.com/71769330/233809854-8f116df8-86f6-45f9-9782-deee6d48441f.png)
![muk](https://user-images.githubusercontent.com/71769330/233809858-e284ceb1-e8e8-4a62-83cd-958b4f90c3a9.png)
![nidoking](https://user-images.githubusercontent.com/71769330/233809861-a1982464-3e44-4545-bf1f-8c51b5c6f2b8.png)
![nidoqueen](https://user-images.githubusercontent.com/71769330/233809865-d56d241e-8f5e-40fe-b78e-a46d3e200ce8.png)
![nidoran_f](https://user-images.githubusercontent.com/71769330/233809868-b75cc39d-551f-4b71-9d17-8362ecb2192a.png)
![nidoran_m](https://user-images.githubusercontent.com/71769330/233809873-a24faf7c-6e43-4fdb-b307-47904e55b0eb.png)
![nidorina](https://user-images.githubusercontent.com/71769330/233809877-3eac7827-04b4-4a39-9062-dfea97451a10.png)
![nidorino](https://user-images.githubusercontent.com/71769330/233809882-5f431629-d7e3-4750-8010-ceab4afb9c5a.png)
![ninetales](https://user-images.githubusercontent.com/71769330/233809885-b4670db1-a295-44f4-b7a6-f44ed36960ab.png)
![oddish](https://user-images.githubusercontent.com/71769330/233809890-75ac4c20-e4c2-49a5-99f6-c451ed0bcf0d.png)
![omanyte](https://user-images.githubusercontent.com/71769330/233809894-a60e7697-d113-4a4d-a7a9-2152a6e0bc27.png)
![omastar](https://user-images.githubusercontent.com/71769330/233809900-64e16a91-a9c7-4190-ba0a-ede55bd2201e.png)
![onix](https://user-images.githubusercontent.com/71769330/233809903-b979f4c0-e2b8-4f0c-aa75-e0184a67ccb2.png)
![paras](https://user-images.githubusercontent.com/71769330/233817112-a432421b-5cc5-4e7b-8211-9509006b317b.png)
![parasect](https://user-images.githubusercontent.com/71769330/233817113-da80a8ee-8b40-4c39-92df-1582ac15dc05.png)
![persian](https://user-images.githubusercontent.com/71769330/233817114-960ae359-2642-483b-b562-cef3934e45b7.png)
![pidgeot](https://user-images.githubusercontent.com/71769330/233817117-c4449fa9-b053-4765-99b7-cc1db0413a3a.png)
![pidgeotto](https://user-images.githubusercontent.com/71769330/233817118-b42346b3-05dd-467d-abec-588b30313d12.png)
![pidgey](https://user-images.githubusercontent.com/71769330/233817119-2a7d9048-89b2-40d7-841e-cdc5e163b386.png)
![pikachu](https://user-images.githubusercontent.com/71769330/233817120-e808bce9-4b2f-43ea-98f8-5d6e2dcccb02.png)
![pinsir](https://user-images.githubusercontent.com/71769330/233817121-8bdca47e-01d6-42a6-bd4f-a3a34e452cdc.png)
![poliwag](https://user-images.githubusercontent.com/71769330/233817122-d8513de5-9b2e-4e42-b05e-db0ba2ec9e0a.png)
![poliwhirl](https://user-images.githubusercontent.com/71769330/233817123-413fe6a9-8ee2-4ec1-a805-af7ceb8767d9.png)
![poliwrath](https://user-images.githubusercontent.com/71769330/233817124-5130549d-e889-42bc-b25b-48e126fe2c75.png)
![ponyta](https://user-images.githubusercontent.com/71769330/233817125-2ec52390-c5e9-4d78-af9c-4044a0b1f5a9.png)
![porygon](https://user-images.githubusercontent.com/71769330/233817126-b6e2b82f-6f20-4ea9-acdd-1e0942633185.png)
![primeape](https://user-images.githubusercontent.com/71769330/233817128-0a99b35a-a408-4e0a-8905-a31eaabe515c.png)
![psyduck](https://user-images.githubusercontent.com/71769330/233817130-d36a2a10-eb39-49eb-93f3-98778c3ac04e.png)
![raichu](https://user-images.githubusercontent.com/71769330/233817131-2a70ea31-24b1-4c28-b376-7d28d1d9579b.png)
![rapidash](https://user-images.githubusercontent.com/71769330/233817132-eb0042cf-2686-4afd-86c0-02d5cbc63b2b.png)
![raticate](https://user-images.githubusercontent.com/71769330/233817134-bcef8f0c-fc49-4882-85d5-7f3dfd24044e.png)
![rattata](https://user-images.githubusercontent.com/71769330/233817135-26eecf26-3de0-4c4b-8444-52d5537d5658.png)
![rhydon](https://user-images.githubusercontent.com/71769330/233817136-0f8485b3-5cf6-4a3f-aea1-e427171ce844.png)
![rhyhorn](https://user-images.githubusercontent.com/71769330/233817137-9f758358-953a-4d26-9d25-518dd67b1ade.png)
![sandshrew](https://user-images.githubusercontent.com/71769330/233817138-23063679-0e33-41f7-9d58-55b1c688043f.png)
![sandslash](https://user-images.githubusercontent.com/71769330/233817139-e50f787b-22e8-4df6-b74f-732ead0269af.png)
![scyther](https://user-images.githubusercontent.com/71769330/233817140-79e352fe-eeaa-4060-bab3-e643e983a78e.png)
![seadra](https://user-images.githubusercontent.com/71769330/233817141-4306b827-30c7-47e7-8b91-a8a984ae8557.png)
![seaking](https://user-images.githubusercontent.com/71769330/233817142-65c87511-157b-4cc2-bc63-4797b5e605ef.png)
![seel](https://user-images.githubusercontent.com/71769330/233817143-9e583237-6a4e-4b5a-b00e-fcd72084134b.png)
![shellder](https://user-images.githubusercontent.com/71769330/233817144-013e3abb-a939-43b4-88a2-7351b54bc063.png)
![slowbro](https://user-images.githubusercontent.com/71769330/233817145-34db7b15-64f9-4b4b-8126-0c349b82630c.png)
![slowpoke](https://user-images.githubusercontent.com/71769330/233817147-1cbcc0a0-5359-48f2-b5ee-898a9ff0b5a1.png)
![snorlax](https://user-images.githubusercontent.com/71769330/233817148-fa7eda3b-c11f-4480-be51-8dc2fae64f24.png)
![spearow](https://user-images.githubusercontent.com/71769330/233817149-ceb87dbf-7889-440b-b453-a53b4a735ab8.png)
![squirtle](https://user-images.githubusercontent.com/71769330/233817150-47aca05f-09fc-458f-ac4e-9ee701c6c519.png)
![starmie](https://user-images.githubusercontent.com/71769330/233817152-5c4ca14d-931b-4e13-b328-9d43044b1a1a.png)
![staryu](https://user-images.githubusercontent.com/71769330/233817153-edf99196-967b-4a3b-9efb-d925f0181f3d.png)
![tangela](https://user-images.githubusercontent.com/71769330/233817155-20b643d6-eb4d-43c9-a102-e4d6c1ce497e.png)
![tauros](https://user-images.githubusercontent.com/71769330/233817156-1acc2c74-8f9d-4abd-8d29-2127cf240e0c.png)
![tentacool](https://user-images.githubusercontent.com/71769330/233817157-29310741-178d-4ec8-99cb-2769f1a12473.png)
![tentacruel](https://user-images.githubusercontent.com/71769330/233817158-a3b9b6c2-528d-40aa-879c-9708cab6f5ed.png)
![vaporeon](https://user-images.githubusercontent.com/71769330/233817159-bf97a836-ff61-42ef-b47d-69a1f296019d.png)
![venomoth](https://user-images.githubusercontent.com/71769330/233817161-cf9020ee-cdd1-4602-8c89-916a711e9661.png)
![venonat](https://user-images.githubusercontent.com/71769330/233817162-71c2dc17-ebab-4776-b6b2-b6669671ebbc.png)
![venusaur](https://user-images.githubusercontent.com/71769330/233817163-a7ab2cd4-2973-4cae-bd69-517996e48ea8.png)
![victreebel](https://user-images.githubusercontent.com/71769330/233817164-e65b72e5-93f1-4b60-a65d-2ce334381e98.png)
![vileplume](https://user-images.githubusercontent.com/71769330/233817165-fc40f662-cd18-46fd-9a9e-87b091bd8be1.png)
![voltorb](https://user-images.githubusercontent.com/71769330/233817166-2cf12809-a337-4b2f-ab39-aaff7ab2ca33.png)
![vulpix](https://user-images.githubusercontent.com/71769330/233817167-40efd78c-6548-4555-adfb-fd5e72ffb744.png)
![wartortle](https://user-images.githubusercontent.com/71769330/233817168-b8d7c059-4f6b-4f5e-b2ad-5c1366bc86ae.png)
![weedle](https://user-images.githubusercontent.com/71769330/233817169-9b2b6dcb-553b-4435-b5f3-341a18d474f0.png)
![weepinbell](https://user-images.githubusercontent.com/71769330/233817170-e564c5ec-e071-4ac4-81e0-2c866f0ee570.png)
![weezing](https://user-images.githubusercontent.com/71769330/233817171-afb57e35-cbce-4e24-8756-9f45050ec97a.png)
![wigglytuff](https://user-images.githubusercontent.com/71769330/233817172-9e54f9c1-9d96-436b-8c1e-913e6bb4ee4b.png)
![zapdos](https://user-images.githubusercontent.com/71769330/233817173-eddfcb18-d239-4c51-9bc9-671448a23899.png)
![zubat](https://user-images.githubusercontent.com/71769330/233817174-48bc5be7-e555-4695-b0c5-79b92dc1a59a.png)

