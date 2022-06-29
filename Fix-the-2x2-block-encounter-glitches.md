In Generation I, there exists a bug where the left-facing shore tiles of Cinnabar Island can be surfed on to access an unused encounter table containing completely invalid Pokémon. This bug was also responsible for the discovery of Missingno. back in the day.

To fix this bug, it requires a small change to [engine/battle/wild_encounters.asm](https://github.com/pret/pokered/blob/master/engine/battle/wild_encounters.asm):

```diff
.next
; determine if wild pokemon can appear in the half-block we're standing in
; is the bottom right tile (9,9) of the half-block we're standing in a grass/water tile?
-	hlcoord 9, 9
+	hlcoord 8, 9
```

After this, the Cinnabar Island left-facing shore tiles will allow you to encounter the usual Pokémon on that route.