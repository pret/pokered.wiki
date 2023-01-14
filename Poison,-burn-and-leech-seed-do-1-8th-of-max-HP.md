In generation 1, poison, burn and leech seed to 1/16th of the users
max hp. This was changed in later generations to be 1/8th of the users
max hp. This is an easy fix, head to
[engine/battle/core.asm](https://github.com/pret/pokered/blob/master/engine/items/item_effects.asm#L565)
and make the following changes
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
