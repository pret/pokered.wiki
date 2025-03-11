This increases Bag Space from original 20 limit to 50.

All credit goes to Vortiene for showing me how to do this!

**constants/menu_constants.asm**
```
-       DEF BAG_ITEM_CAPACITY EQU 20
+       DEF BAG_ITEM_CAPACITY EQU 20
        DEF PC_ITEM_CAPACITY  EQU 50
```

Go to Wram and down to line 1750 and make the following changes
**ram/wram.asm**
```
-       wNumBagItems:: db
-       ; item, quantity
-       wBagItems:: ds BAG_ITEM_CAPACITY * 2 + 1

TO
+	ds 42
```
The reason we make this ds 42 is bag space equation is NUM ITEM X 2 + 1 (20 X 2 + 1) = 41 + the byte for NumBagItems (1) which equals 42

Now still in Wram go further down to line 1827 and make the following changes
**ram/wram.asm**
``` 
-       ds 128

  TO
+	;;;;;;;;; note: CHANGED: this empty space is now used for bigger bag space
+	UNION
+	 original size of this empty space
+	ds 128

+	NEXTU
+	:: db
+	; item, quantity
+       wBagItems:: ds BAG_ITEM_CAPACITY * 2 + 1 ; now holds 50 items
+       ;;;;
+       ; 26 bytes left to use
+       ENDU
+       ;;;;;;;;;;
```
Same equation as above applies: NUM ITEM X 2 + 1 (50 X 2 + 1) = 101 + the byte for NumBagItems (1) which equals 102.  128-102 = 26 bytes of free space left.
