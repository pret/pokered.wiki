In vanilla, we can fly only **from** certain maps (the ones in the "open": cities, routes, but for example from the top of the Celadon Condominiums or from the top of the Celadon Store) and **to** certain maps (namely, only cities, even though Route 4 and Route 10 have Pokémon Centers).
We can modify both of these behaviours.

# Fly TO any map

Let's use Route 4's and Route 10's Pokecenters as example destinations, if nothing else because that makes a lot of sense and they are already "prepared" in vanilla code (one could speculate that GF intended to indeed be able to fly there).
The following procedure can be applied to any destination map, as long as you add the appropriate entries in [data/maps/special_warps.asm](../blob/master/data/maps/special_warps.asm).
The idea is to expand the allowed destinations. This is achieved by editing the code that handles the fly action.

## Edit [engine/items/town_map.asm](../blob/master/engine/items/town_map.asm)

```diff
.wrapToEndOfList
-	ld hl, wFlyLocationsList + NUM_CITY_MAPS
+	ld hl, wFlyLocationsList + NUM_CITY_MAPS + 2
	jr .pressedDown
```
The `+2` allows to hold 2 more destinations. Modify it according to your needs; as a reminder, this tutorial covers how to add exactly 2 fly destinations.

```diff
BuildFlyLocationsList:
	ld hl, wFlyAnimUsingCoordList
	ld [hl], $ff
-	inc hl
+	inc hl ; it's wFlyLocationsList
	ld a, [wTownVisitedFlag]
	ld e, a
	ld a, [wTownVisitedFlag + 1]
	ld d, a
-	lb bc, 0, NUM_CITY_MAPS
+	ld b, 0
+	ld c, NUM_CITY_MAPS + 2
.loop
	srl d
	rr e
	ld a, NOT_VISITED
	jr nc, .notVisited
	ld a, b ; store the map number of the town if it has been visited
+; new for Route 4 and Route 10
+	cp 13
+	jr nz, .notRoute4
+	ld a, ROUTE_4
+.notRoute4
+	cp 14
+	jr nz, .notRoute10
+	ld a, ROUTE_10
+; back to vanilla
+.notRoute10
.notVisited
	ld [hl], a
	inc hl
	inc b
	dec c
	jr nz, .loop
	ld [hl], $ff
	ret
```
What's happening here is that we are looping over "visited" locations to add new targets.
This list gets created every time we open the map.
The vanilla code expects only city-like entries, hence the value of `b` corresponds exactly to the index value of the city we want to add.
This is NOT the case for ROUTE_4 and ROUTE_10. Thus, we need some more hacky way to handle these two entries.
There are for sure other options, but this is what I came up with. Feel free to improve on this approach!
Btw, the very first edit is of course not necessary since it's a mere comment, but I personally think it helps a lot for clarity.
Incidentally, the `notRoute10` sublabel is not necessary, but I added it for clarity, once again.

## Edit [ram/wram.asm](../blob/master/ram/wram.asm)

```diff
-wFlyLocationsList:: ds NUM_CITY_MAPS + 2
+wFlyLocationsList:: ds NUM_CITY_MAPS + 4 ; edited, to allow fly to Route 4 and Route 10
```
We need to allocate 2 more bytes for the wram variable we use in the code above.
Again, if you add more than 2 destinations, modify this 2 accordingly.

```diff
-wTownVisitedFlag:: flag_array NUM_CITY_MAPS
+wTownVisitedFlag:: flag_array NUM_CITY_MAPS + 2
```
This is not terribly necessary, but it's good habit to have it.
What happens here is that `flag_array` allocates a number of bytes equal to the number on its right divided by 8.
In our specific case, adding 2 more bits does not make us require 1 extra byte.
If that was the case for you because you add more fly destinations, remember you'll end up with 1 more byte here, so be careful.

## Edit [engine/events/pokecenter.asm](../blob/master/engine/events/pokecenter.asm)

```diff
DisplayPokemonCenterDialogue_::
+; new, for setting Route 4 and Route 10 Pokecenters fly locations
+	ld a, [wCurMap]
+	cp MT_MOON_POKECENTER
+	jr nz, .checkRockTunnelPokecenter
+	ld c, 13
+	ld b, FLAG_SET
+	ld hl, wTownVisitedFlag   ; mark town as visited (for flying)
+	predef FlagActionPredef
+	jr .regularCenter
+.checkRockTunnelPokecenter
+	cp ROCK_TUNNEL_POKECENTER
+	jr nz, .regularCenter
+	ld c, 14
+	ld b, FLAG_SET
+	ld hl, wTownVisitedFlag   ; mark town as visited (for flying)
+	predef FlagActionPredef
+.regularCenter
+; back to vanilla
	call SaveScreenTilesToBuffer1 ; save screen
	ld hl, PokemonCenterWelcomeText
	call PrintText
```
We're done!
We need to make these locations being registered.
There are many ways to do so, but what I ended up with (just in case FLY was acquired earlier in the game, to avoid cheesing a route), is to have these fly destinations registered upon talking with the nurse in their respective Pokecenters.
Btw, some of the code above it inspired from pokeyellow, so you can take a look there for other special behaviours you may want to give to your nurses.

# Fly FROM any map

Why can't we fly from the top of the Celadon Store Center? Or from the top of the Celadon Condominiums? Or, well, Viridian Forest?
Let's handle this!
(be careful if you make the Safari Zone flyable from, as it may mess up with the Safari Game)
It's as simple as it follows.

## Edit [engine/menus/start_sub_menus.asm](../blob/master/engine/menus/start_sub_menus.asm)

```diff
.fly
	bit BIT_THUNDERBADGE, a
	jp z, .newBadgeRequired
	call CheckIfInOutsideMap
	jr z, .canFly
+; new block to make "open-air" maps flyable
+	ld a, [wCurMap]
+	cp CELADON_MART_ROOF
+	jr z, .canFly
+	cp CELADON_MANSION_ROOF
+	jr z, .canFly
+	cp VERMILION_DOCK
+	jr z, .canFly
+	cp SS_ANNE_BOW
+	jr z, .canFly
+; end of new block to make "open-air" maps flyable
	ld a, [wWhichPokemon]
	ld hl, wPartyMonNicks
	call GetPartyMonName
	ld hl, .cannotFlyHereText
	call PrintText
	jp .loop
.canFly
```

And we are done!