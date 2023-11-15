Listen to Dice being rolled:

```
@EventHandler
public void diceRoll(DiceRollEvent event) {
    // Change modifier to never be greater than 5
    if(event.getModifier() > 5) {
        event.setModifier(5);
    }
}
```

Get a specific Dice:

```
Dice fiveSidedDice = DiceManager.getDice(5);
```

Get all Dice:
```
for(Dice dice : DiceManager.getAllLoadedDice() {
    System.out.println(dice.getSides() + " Sided Dice!!!!);
}
```