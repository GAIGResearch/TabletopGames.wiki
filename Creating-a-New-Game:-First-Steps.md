Implement core classes:
- Game (initialisation of all elements, calls main game loop)
- GameState (container class for components part of the game, describing one moment in time)
- ForwardModel (logic class, contains all rules the game should follow to set up the initial game state, and any rules applied after player actions)
- GameParameters (contains any parameters for the game, e.g. number of cards a player has to draw in their turn, number of bad things that happen to the player etc.)
- GUI (displays the components for the player and allows human interaction with the game)
- GameData (contains all data read automatically by the components from Json files, if any, e.g. card effects, tile patterns, board nodes connections)
- Constants (contains caches of hashes of string keys for the game, or any other constant definitions)