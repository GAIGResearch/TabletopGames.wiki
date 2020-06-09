# **GameState** 

Create a game state class named e.g. `"pandemic.PandemicGameState.java"` which extends from the `core.AbstractGameState.java` class.

 - In the `_getAllComponents()` method, return a list of all (parents, and those nested as well) components in your game state. The method is called after game setup, so you may assume all components are already created. Decks and Areas have all of their nested components automatically added.
 - In the `_copy(int playerId)` method, define a reduced, player-specific, copy of your game state. This includes only those components (or parts of the components) which the player with the given ID can see. For example, some decks may be face down and unobservable to the player. All of the components in the observation should be copies of those in the game state (pay attention to any references that need reassigning).
 - In the `_reset()` method, reset any variables that would have been changed (and not directly reset in the ForwardModel._setup() method) to their initial state.
 - In the `_getScore(int playerId)` method, implement a heuristic function that returns a numerical value for the current game state, given a specific player - the bigger this value, the better the state.

**Note:**
 - Game state classes can implement the `core.interfaces.IFeatureRepresentation.java` interface - implementing all of the methods required according to the code documentation allows AI players to extract further generic information about the game state, in terms of abstract features.
 - Game state classes can implement the `core.interfaces.IVectorObservation.java` interface - implementing all of the methods required according to the code documentation allows AI players to receive a vector observation from the game state (enabling methods that require such linear representations).

# **ForwardModel** 

Create a new class (e.g. `"pandemic.PandemicForwardModel.java"`) that extends the `core.ForwardModel.java` class.
 - In the `_setup(AbstractGameState firstState)` method, perform the initial game setup according to the game rules, initialising all components in the given game state (e.g. give each player their starting hand, place tokens on the board etc.). If your game doesn't start in the "Main" phase, initialise the `gamePhase` variable in your game state constructor accordingly.
 - In the `_next(AbstractGameState currentState, AbstractAction action)` method, do the following:
     - Apply the given action to the game state
     - Execute any other required game rules (e.g. define who goes next).
     - Check for game end.
     - Move to the next player (if required, and if the game has not ended).
 - In the `_computeAvailableActions(AbstractGameState gameState)` method, return a list with all actions available for the current player, in the context of the game state object.
 - In the `_copy()` method, return a new instance of the Forward Model object with any variables copied.
 - You may override the `endGame()` method if your game requires any extra end of game computation (e.g. to update the status of players still in the game to winners).

**Note:** Forward model classes can instead extend from the `core.rules.AbstractRuleBasedForwardModel.java` abstract class instead, if they wish to use the rule-based system instead; this class provides basic functionality and documentation for using rules and an already implemented `_next()` function.

# **GUI** (optional)

For easily getting your game up and running, simply create an instance of the **`gui.PrototypeGUI.java`** class to use directly with your game. This gives functionality for observing game state information, components in the game state and interaction with the game (if a `HumanGUIPlayer` is added) through a list of all available actions.

For further customization, create a class (e.g. `"pandemic.PandemicGUI.java"`) extending the `core.AbstractGUI.java` class and put together JPanels to display all of your components (have a look at the `pandemic.gui` package for an example).

You can make use of generic functionality already provided in the super GUI class to add the game state information panel already defined, or the buttons that allow humans to immediately interact with the game (a HumanPlayer should be included when running for interactive functionality to work).

# **Game** (optional)

You can have a class extending `Game.java` with a main method that runs your specific instance of the game.
 - Initialise all elements in a main method (GUI, parameters, game state, forward model etc.)
 - Call super class main game loop (`Game.run(GUI gui)` - can be called with a null value for the GUI, in which case no visuals would be displayed).

# **GameType**

Register your game in the framework's collection!
 - In the class `GameType.java`, add a new enum value for your game, definining minimum and maximum number of players, a list of categories the game belongs to, and a list of mechanics the game uses (feel free to add new ones if needed!)
 - In the method `GameType.stringToGameType(String game)`, add a new case for your game so that the string name can be converted to the correct game type.
 - In the method `GameType.createGameInstance(int nPlayers, long seed)`, add a new case for your game, creating the appropriate instances of the game state and forward model needed to run, given the number of players taking part in the game and the random seed.
 - (optional) In the method `GameType.createGUI(AbstractGameState gameState, ActionController ac)`, add a new case for your game (if GUI is implemented), creating the appropriate instance of GUI given an initial game state and the action controller managing user interactions with the GUI.
