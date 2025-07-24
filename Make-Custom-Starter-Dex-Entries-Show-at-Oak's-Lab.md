# 1. Introduction

When receiving your starter Pokemon at Oak's Lab, the game temporarily sets the "pokedex owned" bits for Bulbasaur, Charmander, Squirtle, and for some reason, Ivysaur to 1. This allows the game to then show the Pokedex Entry as if you have already caught the Pokemon. 

If you try to change your starter to any other Pokemon, the game will run just fine, but during this scene, the Pokedex entry will show without the Dex Entry text and other information (in other words, as if it was just "seen").

# 2. Changing the StarterDex Function

Navigate to [engine/events/starter_dex.asm](https://github.com/pret/pokered/blob/master/engine/events/starter_dex.asm)

Upon seeing this file, it may seem like you could just change the entries such as "DEX_BULBASAUR" to "DEX_LICKITUNG" for example, but this will not work beyond the first eight Pokemon (Bulbasaur to Wartortle). 

The following change makes it so that the **entire pokedex** is temporarily set to owned instead.

```diff
+DEF DATA_SIZE EQU (NUM_POKEMON + 7) / 8
+
 ; this function temporarily makes the starters (and Ivysaur) owned
 ; so that the full Pokedex information gets displayed in Oak's lab
 StarterDex:
-    ld a, 1 << (DEX_BULBASAUR - 1) | 1 << (DEX_IVYSAUR - 1) | 1 << (DEX_CHARMANDER - 1) | 1 << (DEX_SQUIRTLE - 1)
-    ld [wPokedexOwned], a
+    push hl
+    ld hl, wPokedexOwned
+    ld b, DATA_SIZE ; pokedex data length
+    ld a, $ff ; $ff functions to set pokedex the data to fully completed
+.markAsOwned
+    ld [hli], a
+    dec b
+    jr nz, .markAsOwned
     predef ShowPokedexData
-    xor a
-    ld [wPokedexOwned], a
+    ld hl, wPokedexOwned
+    ld b, DATA_SIZE ; pokedex data length
+    xor a ; 0, functions to set pokedex the data back to blank
+.clearOwned
+    ld [hli], a
+    dec b
+    jr nz, .clearOwned
+    pop hl
     ret
+
+PURGE DATA_SIZE
```

Please note the value of b is set to DATA_SIZE, which is $13 (=19 bytes) by default. The actual value is dependent on the length of your own Pokedex data. For example if your pokedex has between 153 and 160 Pokemon, this value will be $14 instead. Beyond that, for each 8 pokemon added, this value will increase. But since DATA_SIZE is dynamic, you won't need to change it manually when adding a pokemon. Since we don't use it anywhere else and its name is generic, we just purge it at the end of the file.