In generation 1, poison, burn and leech seed deals 1/16th of the users
max hp. This was changed in later generations to be 1/8th of the users
max hp. Changing this is simple, head to
[engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/items/item_effects.asm#L565)
and make the following change:
```diff
...
        ld [wHPBarMaxHP], a
        ld c, a
        srl b
        rr c
        srl b
        rr c
        srl c
-       srl c         ; c = max HP/16 (assumption: HP < 1024)
        ld a, c
        and a
        jr nz, .nonZeroDamage
...
```
That's it, `srl c` halves the value in register `c`, so by commenting it
out, the value of `c` stays at (max HP)/8.
