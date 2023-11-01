Listen to Dice being rolled:

```
@EventHandler
    public void diceRoll(DiceRollEvent event) {
        // Modifier is never greater than 5
        if(event.getModifier() > 5) {
            event.setModifier(5);
        }
    }
```