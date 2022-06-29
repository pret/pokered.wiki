In Generation I, an oversight exists where the WRAM register `wd372` isn't cleared when you start a new game and your previous save is at Cycling Road. This is because during development, `wd372` was a WRAM register responsible for debug flags used for testing.

This behavior of `wd372` can be relegated to the debug ROM by making this tweak to [engine/movie/oak_speech/oak_speech.asm](https://github.com/pret/pokered/blob/master/engine/movie/oak_speech/oak_speech.asm):

```diff
 SetDefaultNames:
 	ld a, [wLetterPrintingDelayFlags]
 	push af
 	ld a, [wOptions]
 	push af
+IF DEF(_DEBUG)
 	ld a, [wd732]
 	push af
+ENDC
 	ld hl, wPlayerName
... 
 	call FillMemory
+IF DEF(_DEBUG)
 	pop af
 	ld [wd732], a
+ENDC
 	pop af
 	ld [wOptions], a
 	pop af
 	ld [wLetterPrintingDelayFlags], a
```
