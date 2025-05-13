This tutorial will show how to have TMs be infinite use in game, as well as delete HMs with TMs or other level up moves.

First we need to go into where using TMs are stored. Go into **Engine/Items/Item_Effects.asm.**

Around line 2298 you should see .checkIfAlreadyLearnedMove. This is showing a portion of the code that allows the Pokemon to learn the move. After it learns the move, it removes it. So we need to remove the code that checks for it next. Remove the lines and just "ret" it instead.
```diff
.checkIfAlreadyLearnedMove
    callfar CheckIfMoveIsKnown ; check if the pokemon already knows the move
    jr c, .chooseMon
    predef LearnMove ; teach move
    pop af
    ld [wCurItem], a
    pop af
    ld [wWhichPokemon], a
-   ld a, b
-   and a
-   ret z
-   ld a, [wCurItem]
-   call IsItemHM
-   ret c
-   jp RemoveUsedItem
+   ret
```

And now you should have infinite TM use in game.