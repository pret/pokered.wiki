Game Freak changed the spawn tile from 8,9 (bottom left tile) to 9,9 (bottom right tile) in the international releases (compare here [pokered-jp](https://github.com/luckytyphlosion/pokered-jp/blob/master/engine/battle/wild_encounters.asm) and [pokered](https://github.com/pret/pokered/blob/master/engine/battle/wild_encounters.asm))

This cause two issues:

1. When Star Grass ($34) is the bottom right tile in the Forest Tileset (Block $01), it cannot spawn Pokémon as it is not the Grass Tile ($20), the only tile that can spawn Pokémon, determined in [data\tilesets\tileset_headers.asm](https://github.com/pret/pokered/blob/master/data/tilesets/tileset_headers.asm).

![Sem título 2](https://github.com/pret/pokered/assets/71769330/b8da79ad-e347-416d-9bc8-f614d12b8da7)

![Sem título 3](https://github.com/pret/pokered/assets/71769330/9577a02e-6d68-4543-9178-bd1316f3b442)

2. Left Shore ($32) in Overworld Tileset load grass encounter.


![Sem título 4](https://github.com/pret/pokered/assets/71769330/5e105279-ce19-4e64-9f96-e36ea4127bbc)

![Sem título 5](https://github.com/pret/pokered/assets/71769330/a5867525-1e18-4069-83b0-b0b5b6b6140b)


## [engine\battle\wild_encounters.asm](https://github.com/pret/pokered/blob/master/engine/battle/wild_encounters.asm)

``` diff
	ld [wRepelRemainingSteps], a
.next
; determine if wild pokemon can appear in the half-block we're standing in
-; is the bottom right tile (9,9) of the half-block we're standing in a grass/water tile?
-	hlcoord 9, 9
+; is the bottom left tile (8,9) of the half-block we're standing in a grass/water tile?
+	hlcoord 8, 9
	ld c, [hl]
	ld a, [wGrassTile]
	cp c
	ld a, [wGrassRate]
	jr z, .CanEncounter
	ld a, $14 ; in all tilesets with a water tile, this is its id
	cp c
	ld a, [wWaterRate]
	jr z, .CanEncounter
+	ld a, $32 ; left shore id
+	cp c
+	ld a, [wWaterRate]
+	jr z, .CanEncounter ; left shore can spawn pokémon
; even if not in grass/water, standing anywhere we can encounter pokemon
; so long as the map is "indoor" and has wild pokemon defined.
; ...as long as it's not Viridian Forest or Safari Zone.
...
...
	ld hl, wGrassMons
	lda_coord 8, 9
	cp $14 ; is the bottom left tile (8,9) of the half-block we're standing in a water tile?
-	jr nz, .gotWildEncounterType ; else, it's treated as a grass tile by default
+	jr z, .water
+	cp $32
+	jr nz, .gotWildEncounterType
+.water
	ld hl, wWaterMons
-; since the bottom right tile of a "left shore" half-block is $14 but the bottom left tile is not,
-; "left shore" half-blocks (such as the one in the east coast of Cinnabar) load grass encounters.
.gotWildEncounterType
	ld b, 0
	add hl, bc
...
```

Since Route 20 has no grass encounter date, buggy Pokémon are carries in left shores. So this fix Missingno. glitch.
