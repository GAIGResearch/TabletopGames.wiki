This page describes what to implement in all of the classes required for a new game. If you prefer to read about a more dynamic approach to implementing a game (adding functionality incrementally in various classes), check out [this page](https://github.com/martinballa/TabletopGames/wiki/Creating-a-New-Game:-dynamic-workflow) instead.

To get started, create a new package for the game with the same name in the `games` package (e.g. `"games.pandemic"`). Then follow these steps:

## Define basic game information and data

[How-to](https://github.com/martinballa/TabletopGames/wiki/Creating-a-New-Game:-basic-game-information-and-data)

## Implement core classes

[How-to](https://github.com/martinballa/TabletopGames/wiki/Creating-a-New-Game:-core-classes)

## Implement game-specific actions and/or rules

### Actions 

Actions extend the `core.actions.AbstractAction.java` abstract class (or any of the generic actions available in the `core.actions` package). 
- Implement the `execute(AbstractGameState gameState)` method, which should modify the given game state according to the purpose of the action, and return true if the action was executed successfully, or false otherwise.
- Implement the `copy()` method, copying all variables in your class. **Do not** hold any references in your actions, primitive types only! This is important for the correct objects to be updated by the AI when copying game states (use the `AbstractGameState.getComponentById(int componentId)` method to retrieve components, passing the `Component.getComponentId()` method result as a parameter).
- If your action requires a card to be played, implement the `getCard(AbstractGameState gameState)` method as well, which should return the card used for this action (usually discarded afterwards).
- Override the `equals`, `hashCode` and `toString` methods, including all variables in your class in the implementations and a short informative message in the toString method.

### Rules

Rules extend the `core.engine.RuleNode.java` abstract class (or any of the generic classes available in the `core.engine` package). You may use these in the forward model to set up and more easily control the game flow.
- Implement things.
- Use visualisation.

## Run!

Run your *Game.main method (or check out [more ways of running the framework](https://github.com/martinballa/TabletopGames/wiki/Running-the-Framework))!
