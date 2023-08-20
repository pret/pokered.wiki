Just add this piece into \engine\battle\core.asm

I set it here for the unused japanese opening quote (you can edit it on gfx\font\font_battle_extra.png)

I took this piece from Red++

```diff
...

		DrawEnemyHUDAndHPBar:
		xor a
		ldh [hAutoBGTransferEnabled], a
		hlcoord 0, 0
		lb bc, 4, 12
		call ClearScreenArea
		callfar PlaceEnemyHUDTiles
+	;==============================start of caught code
+	push hl
+	ld a, [wEnemyMonSpecies2]
+	ld [wd11e], a
+	ld hl, IndexToPokedex
+	ld b, BANK(IndexToPokedex)
+	call Bankswitch
+	ld a, [wd11e]
+	dec a
+	ld c, a
+	ld b, FLAG_TEST
+	ld hl, wPokedexOwned
+	predef FlagActionPredef
+	ld a, c
+	and a
+	jr z, .notOwned
+	coord hl, 1, 1;horizontal/vertical
+	ld [hl], $72;replace this with your Poké Ball icon or other character
+	.notOwned
+	pop hl
+	;==============================end
		ld de, wEnemyMonNick
		hlcoord 1, 0
		call CenterMonName
		call PlaceString
		hlcoord 4, 1
		push hl
		inc hl
...
```