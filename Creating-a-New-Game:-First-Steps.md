# Getting started

To get started, create a new package for the game with the same name (e.g. "pandemic"). Then follow these steps:

## Define basic game information and data

1. **GameParameters** 
 - What are the parameters (numerical configuration) for the game? e.g. number of cards a player has to draw in their turn, number of bad things that happen to the player etc.)
 - Create a class that contains a variable for each parameter, extending the `core.GameParameters.java` class (e.g. `"pandemic.PandemicParameters.java"`).
2. **GameData** 
 - Does your game need data? What data does the game rely on? e.g. card effects, tile patterns, board nodes connections.
 - Set up one json file for each component type (component classes can read these automatically - check the examples in the `data/pandemic` folder); or implement your own file format and data reading class.
 - Add a class that will store all of the data read from these files (e.g. `"pandemic.PandemicData.java"`), implementing the `core.GameData.java` interface.
3. **TurnOrder**
 - What is the order the players are going to execute their actions in?
 - The package `core.turnorder` contains several generic options with default functionality, which can be overriden in subclasses (or used as-is).
4. **Constants** 
 - Create a class (e.g. `"pandemic.PandemicConstants.java"`) that contains hashes of string keys for the game, definitions of categorical variables or any other game-specific constant definitions. Use these throughout the game for better efficiency.
5. **GamePhase** 
 - What are the phases of your game (that have different rules and/or actions available for the players)? e.g. main, player reactions, drawing cards etc.
 - Create a game state class (e.g. `"pandemic.PandemicGameState.java"`) extending the `core.AbstractGameState.java` class.
 - Add an inner-class enum in your game state class containing all of your game-specific phases (you can make use of the public ones in core.gamephase.DefaultGamePhase.java). 
 - If your game doesn't start in the "Main" phase, initialise the `gamePhase` variable (from the super class) in your game state constructor accordingly.


## Implement core classes

6. **GameState** 
 - In your game state class, implement the `setComponents()` method. This initialises all of the components part of your game state. 
 - If using external data (e.g. json files), retrieve the components and add them to variables in the game state class, together with any new empty components required (e.g. discard decks).
 - At this point you can further group your components into Areas (see `core.Area.java`), which maps an ID to a list of components. This is useful in case players own several components (decks, cards etc.), for easier retrieval later on.
7. **Observation**
 - Define a reduced, player-specific, version of your game state. This includes only those components (or parts of the components) which the player with the given ID can see. For example, some decks may be face down and unobservable to the player.
 - All of the components in the observation should be copies of those in the game state (pay attention to any references that need reassigning).
8. **ForwardModel** 
 - Create a new class (e.g. `"pandemic.PandemicForwardModel.java"`) that extends the `core.ForwardModel.java` class.
 - In the `setup(AbstractGameState firstState)` method, perform the initial game setup according to the game rules (e.g. give each player their starting hand, place tokens on the board etc.).
 - In the `next(AbstractGameState currentState, IAction action)` method, apply the given action to the game state and execute any other required game rules (e.g. define who goes next).
9. **GUI** 
 - Create a class (e.g. `"pandemic.PandemicGUI.java"`) extending the `core.GUI.java` class and put together JPanels to display all of your components (have a look at the `pandemic.gui` package for an example).
 - Make use of generic functionality already provided in the super GUI class to add the game state information panel already defined, or the buttons that allow humans to immediately interact with the game (a HumanPlayer should be included when running for interactive functionality to work).
10. **Game**
 - Initialise all elements (GUI, game state, forward model etc.)
 - Call super class main game loop

## Implement game-specific actions and/or rules

- Actions extend the `core.actions.IAction.java` interface. 

## Run!

Run your Game.main class!
