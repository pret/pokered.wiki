From Generation 3 onwards, the save and continue dialog display information on where the player is located at the time of the save.

Let's try implementing it here&mdash;but with an exception: whereas *those* games display the name of the precise map the player was in, here we're enlisting the help of the Town Map mechanism. It may be less precise, since it will display the name of the connecting outdoor map, but we'll go with this for now to keep things simple.

## Preview

![map-legend](https://github.com/user-attachments/assets/93540a0a-a20c-49b9-8236-82766570923d)

## Map name helper

First, let's add a helper in [engine/items/town_map.asm][1]. All it does is provide something to be called easily from the main menu to print the current map name into `wNameBuffer` in RAM, which will then be printed out to the dialog box.

```diff
	ld l, a
	ret
 
+GetMapName::
+	ld a, e
+	ld de, wNameBuffer ; LoadTownMapEntry write in [de], 
+                          ; to avoid any issues that could arise from a random write in a random place 
+                          ; we point DE at an armless address that we are going to overwrite anyway.
+	call LoadTownMapEntry
+	ld de, wNameBuffer
+	ld bc, NAME_BUFFER_LENGTH
+	call CopyData
+	ret
+
 INCLUDE "data/maps/town_map_entries.asm"
 
 INCLUDE "data/maps/names.asm"
```

## Make room for the map name

Next, let's head over to [engine/menus/main_menu.asm][2] and widen the info boxes in both the Continue screen and the Save dialog to make room for the new row (and also make room for the longest map name (UNDERGROUND PATH):

```diff
 DisplayContinueGameInfo:
	xor a
	ldh [hAutoBGTransferEnabled], a
-	hlcoord 4, 7
-	ld b, 8
-	ld c, 14
+	hlcoord 2, 6
+	ld b, 10
+	ld c, 16
	call TextBoxBorder
-	hlcoord 5, 9
+	hlcoord 3, 10
	ld de, SaveScreenInfoText
	call PlaceString
-	hlcoord 12, 9
+	hlcoord 12, 10
	ld de, wPlayerName
	call PlaceString
-	hlcoord 17, 11
+	hlcoord 17, 12
	call PrintNumBadges
-	hlcoord 16, 13
+	hlcoord 16, 14
	call PrintNumOwnedMons
-	hlcoord 13, 15
+	hlcoord 13, 16
	call PrintPlayTime
	ld a, 1
	ldh [hAutoBGTransferEnabled], a
```

```diff
PrintSaveScreenText:
	xor a
	ldh [hAutoBGTransferEnabled], a
-	hlcoord 4, 0
-	ld b, $8
-	ld c, $e
+	hlcoord 2, 0
+	ld b, 10
+	ld c, 16
	call TextBoxBorder
	call LoadTextBoxTilePatterns
	call UpdateSprites
-	hlcoord 5, 2
+	hlcoord 3, 4
	ld de, SaveScreenInfoText
	call PlaceString
-	hlcoord 12, 2
+	hlcoord 12, 4
	ld de, wPlayerName
	call PlaceString
-	hlcoord 17, 4
+	hlcoord 17, 6
	call PrintNumBadges
-	hlcoord 16, 6
+	hlcoord 16, 8
	call PrintNumOwnedMons
-	hlcoord 13, 8
+	hlcoord 13, 10
	call PrintPlayTime
	ld a, $1
	ldh [hAutoBGTransferEnabled], a
```

## Add map name

Finally, in the same file, add in the code to display the map info:

```diff
 DisplayContinueGameInfo:
	xor a
	ldh [hAutoBGTransferEnabled], a
	hlcoord 2, 6
	ld b, 10
	ld c, 16
	call TextBoxBorder
+; show map legend
+	ld a, [wCurMap]
+	ld e, a
+	farcall GetMapName
+	hlcoord 3, 8
+	ld de, wNameBuffer
+	call PlaceString
+
+; show normal info
	hlcoord 3, 10
	ld de, SaveScreenInfoText
	call PlaceString
	hlcoord 12, 10
	ld de, wPlayerName
	call PlaceString
```

```diff
PrintSaveScreenText:
	xor a
	ldh [hAutoBGTransferEnabled], a
	hlcoord 2, 0
	ld b, 10
	ld c, 16
	call TextBoxBorder
	call LoadTextBoxTilePatterns
	call UpdateSprites
+; show map legend
+	ld a, [wCurMap]
+	ld e, a
+	farcall GetMapName
+	hlcoord 3, 2
+	ld de, wNameBuffer
+	call PlaceString
+
+; show normal info
	hlcoord 3, 4
	ld de, SaveScreenInfoText
	call PlaceString
	hlcoord 12, 4
	ld de, wPlayerName
	call PlaceString
```

[1]: https://github.com/pret/pokered/blob/a43398/engine/items/town_map.asm#L586
[2]: https://github.com/pret/pokered/blob/a43398/engine/menus/main_menu.asm#L586