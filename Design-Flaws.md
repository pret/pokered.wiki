# Design Flaws

These are parts of the code that do not work *incorrectly*, like [bugs and glitches](https://github.com/pret/pokered/wiki/Bugs-and-Glitches), but that clearly exist just to work around a problem. In other words, with a slightly different design, the code would not need to exist at all. Design flaws may be exceptions to a usual rule, or an inefficient way to do something the standard does 'better'. These usually are subjective improvements.

## Contents

- [_JumpMoveEffect overflows after 128 or more move effects](#_jumpmoveeffect-overflows-after-128-or-more-effects)


### _JumpMoveEffect overflows after 128 or more move effects

This design flaw prevents you from using more than 128 move effects.

**Fix:** Edit `_JumpMoveEffect` in [engine/battle/effects.asm](https://github.com/pret/pokered/blob/master/engine/battle/effects.asm):

```diff
 _JumpMoveEffect:
     ldh a, [hWhoseTurn]
     and a
     ld a, [wPlayerMoveEffect]
     jr z, .next1
     ld a, [wEnemyMoveEffect]
 .next1
     dec a
-    add a
-    ld hl, MoveEffectPointerTable
-    ld b, 0
-    ld c, a
+    ld bc, MoveEffectPointerTable
+    ld h, 0
+    ld l, a
+    add hl, hl
     add hl, bc
     ld a, [hli]
     ld h, [hl]
     ld l, a
     jp hl
```

