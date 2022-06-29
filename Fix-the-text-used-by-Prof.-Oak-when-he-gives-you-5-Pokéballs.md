In Generation I, there exists a minor text issue where the last line of Prof. Oak's text when he gives you 5 Pokéballs overwrites the previous line.

To fix, edit [text/OaksLab.asm](https://github.com/pret/pokered/blob/master/text/OaksLab.asm):

```diff
	para "Just throw a #"
	line "BALL at it and try"
-	line "to catch it!"
+	cont "to catch it!"
```