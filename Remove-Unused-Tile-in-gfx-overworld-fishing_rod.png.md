[engine\overworld\player_animations.asm](https://github.com/pret/pokered/blob/master/engine/overworld/player_animations.asm):

``` diff
...
	fishing_gfx RedFishingTilesFront, 2, $02
	fishing_gfx RedFishingTilesBack,  2, $06
	fishing_gfx RedFishingTilesSide,  2, $0a
-	fishing_gfx RedFishingRodTiles,   3, $fd
+	fishing_gfx RedFishingRodTiles,   2, $fd

_HandleMidJump::
	ld a, [wPlayerJumpingYScreenCoordsIndex]
...
```

## Change [gfx\overworld\fishing_rod.png](https://github.com/pret/pokered/blob/master/gfx/overworld/fishing_rod.png):

![image](https://user-images.githubusercontent.com/71769330/232162527-3abc28a9-f45c-4065-bf42-56d077950a5e.png)

## To This:

![image](https://user-images.githubusercontent.com/71769330/232162539-777f11b2-8864-4ddc-b50f-bf7fda7d9f08.png)

