## HandleLedges in [engine\overworld\ledges.asm](https://github.com/pret/pokered/blob/master/engine/overworld/ledges.asm)

``` diff
HandleLedges::
...
	inc hl
	jr .loop
.foundMatch
+	ld a, [wSpritePlayerStateData1FacingDirection]
+	cp SPRITE_FACING_DOWN
+	lda_coord  8, 13
+	jr z, .checkCollision
+	ld a, [wSpritePlayerStateData1FacingDirection]
+	cp SPRITE_FACING_LEFT
+	lda_coord  4,  9
+	jr z, .checkCollision
+	ld a, [wSpritePlayerStateData1FacingDirection]
+	cp SPRITE_FACING_RIGHT
+	lda_coord 12,  9
+	jr z, .checkCollision
+.noCollisionTile
	ldh a, [hJoyHeld]
	and e
	ret z
...
...
	ld a, SFX_LEDGE
	call PlaySound
	ret
+.checkCollision
+	cp $00
+	jr z, .noCollisionTile
+	cp $10
+	jr z, .noCollisionTile
+	ret

	coll_tiles $00, $10, $1b, $20, $21, $23, $2c, $2d, $2e, $30, $31, $33, $39, $3c, $3e, $52, $54, $58, $5b

INCLUDE "data/tilesets/ledge_tiles.asm"

...
```