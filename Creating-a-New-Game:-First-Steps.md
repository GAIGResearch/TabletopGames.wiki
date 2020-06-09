To get started, create a new package for the game with the same name in the `games` package (e.g. `"games.pandemic"`). Then follow these steps:

## Define basic game information and data

1. **GameParameters** 
 - What are the parameters (numerical configuration) for the game? e.g. number of cards a player has to draw in their turn, number of bad things that happen to the player etc.). These manage the balance and sometimes behaviour of the game and adjusting numerical values in this class (and sometimes other variable types) should still allow the game to be playable (although in a different version).
 - Create a class that contains a variable for each parameter, extending the `core.GameParameters.java` class (e.g. `"pandemic.PandemicParameters.java"`).
 - **Note:** Game parameters classes may extend the `core.interfaces.TunableParameters.java` interface - implementing all of the required methods, according to the code documentation, would allow game parameters to be randomized or tuned.

2. **GameData** (optional)
 - Does your game need data? What data does the game rely on? e.g. card effects, tile patterns, board nodes connections.
 - Set up one json file for each component type (component classes can read these automatically - check the examples in the `data/pandemic` folder); or implement your own file format and data reading class.
 - Add a class that will store all of the data read from these files (e.g. `"pandemic.PandemicData.java"`), implementing the `core.GameData.java` interface.
 - Colt Express is an example of a game implementation using the GameParameters and a special ColtExpressTypes class in order to define the game data/parameters instead (`games.coltexpress.ColtExpressParameters.java`).

3. **TurnOrder**
 - What is the order the players are going to execute their actions in?
 - The package `core.turnorder` contains several generic options with default functionality, which can be overriden in subclasses (or used as-is).

4. **Constants** 
 - Create a class (e.g. `"pandemic.PandemicConstants.java"`) that contains hashes of string keys for the game, definitions of categorical variables or any other game-specific constant definitions. Use these throughout the game for better efficiency.

5. **GamePhase** (optional)
 - What are the phases of your game (that have different rules and/or actions available for the players)? e.g. main, player reactions, drawing cards etc.
 - Create a game state class (e.g. `"pandemic.PandemicGameState.java"`) extending the `core.AbstractGameState.java` class.
 - Add an inner-class enum in your game state class containing all of your game-specific phases (you can make use of the public ones in core.gamephase.DefaultGamePhase.java). 

## Implement core classes

6. **GameState** 
 - In your game state class, implement the `_getAllComponents()` method. This should return a list of all (parents, and those nested as well) components in your game state. The method is called after game setup, so you may assume all components are already created. Decks and Areas have all of their nested components automatically added.
 - In the `_copy(int playerId)` method, define a reduced, player-specific, copy of your game state. This includes only those components (or parts of the components) which the player with the given ID can see. For example, some decks may be face down and unobservable to the player. All of the components in the observation should be copies of those in the game state (pay attention to any references that need reassigning).
 - In the `_reset()` method, reset any variables that would have been changed (and not directly reset in the ForwardModel._setup() method) to their initial state.
 - In the `_getScore(int playerId)` method, implement a heuristic function that returns a numerical value for the current game state, given a specific player - the bigger this value, the better the state.
 - **Note:** Game state classes can implement the `core.interfaces.IFeatureRepresentation.java` interface - implementing all of the methods required according to the code documentation allows AI players to extract further generic information about the game state, in terms of abstract features.
 - **Note:** Game state classes can implement the `core.interfaces.IVectorObservation.java` interface - implementing all of the methods required according to the code documentation allows AI players to receive a vector observation from the game state (enabling methods that require such linear representations).

8. **ForwardModel** 
 - Create a new class (e.g. `"pandemic.PandemicForwardModel.java"`) that extends the `core.ForwardModel.java` class.
 - In the `_setup(AbstractGameState firstState)` method, perform the initial game setup according to the game rules, initialising all components in the given game state (e.g. give each player their starting hand, place tokens on the board etc.). If your game doesn't start in the "Main" phase, initialise the `gamePhase` variable in your game state constructor accordingly.
 - In the `_next(AbstractGameState currentState, AbstractAction action)` method, do the following:
     - Apply the given action to the game state
     - Execute any other required game rules (e.g. define who goes next).
     - Check for game end.
     - Move to the next player (if required, and if the game has not ended).
 - In the `_computeAvailableActions(AbstractGameState gameState)` method, return a list with all actions available for the current player, in the context of the game state object.
 - In the `_copy()` method, return a new instance of the Forward Model object with any variables copied.
 - You may override the `endGame()` method if your game requires any extra end of game computation (e.g. to update the status of players still in the game to winners).
 - **Note:** Forward model classes can instead extend from the `core.rules.AbstractRuleBasedForwardModel.java` abstract class instead, if they wish to use the rule-based system instead; this class provides basic functionality and documentation for using rules and an already implemented `_next()` function.

9. **GUI** (optional)
 - **Note:** For easily getting your game up and running, simply create an instance of the `gui.PrototypeGUI.java` class to use directly with your game. This gives functionality for observing game state information, components in the game state and interaction with the game (if a `HumanGUIPlayer` is added) through a list of all available actions.
 - For further customization, create a class (e.g. `"pandemic.PandemicGUI.java"`) extending the `core.AbstractGUI.java` class and put together JPanels to display all of your components (have a look at the `pandemic.gui` package for an example).
 - Make use of generic functionality already provided in the super GUI class to add the game state information panel already defined, or the buttons that allow humans to immediately interact with the game (a HumanPlayer should be included when running for interactive functionality to work).

10. **Game** (optional)
 - You can have a class extending `Game.java` with a main method that runs your specific instance of the game.
 - Initialise all elements (GUI, parameters, game state, forward model etc.)
 - Call super class main game loop (`Game.run(GUI gui)` - can be called with a null value for the GUI, in which case no visuals would be displayed).

11. **GameType**
 - Register your game in the framework's collection!
 - In the class `GameType.java`, add a new enum value for your game, definining minimum and maximum number of players, a list of categories the game belongs to, and a list of mechanics the game uses (feel free to add new ones if needed!)
 - In the method `GameType.stringToGameType(String game)`, add a new case for your game so that the string name can be converted to the correct game type.
 - In the method `GameType.createGameInstance(int nPlayers, long seed)`, add a new case for your game, creating the appropriate instances of the game state and forward model needed to run, given the number of players taking part in the game and the random seed.
 - (optional) In the method `GameType.createGUI(AbstractGameState gameState, ActionController ac)`, add a new case for your game (if GUI is implemented), creating the appropriate instance of GUI given an initial game state and the action controller managing user interactions with the GUI.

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
