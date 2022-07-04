In Generation I, there exists a bug with the CoolTrainerF AI where the action she is supposed to do (in this case, switch out Pokémon when between 10-20% HP) only 25% of the time she does without fail (as long as this condition is met).

To fix, edit [engine/battle/trainer_ai.asm](https://github.com/pret/pokered/blob/master/engine/trainer_ai.asm):

```diff
	; The intended 25% chance to consider switching will not apply.
	; Uncomment the line below to fix this.
	cp 25 percent + 1
-	; ret nc
+	ret nc
```