Listen to Dice being rolled:

`
@EventHandler
public void diceRoll(DiceRollEvent event) {
    // Set the modifier of dice to always be 5 if it's > 5
    if(event.getModifier() > 5) {
        event.setModifier(5);
    }
}
`