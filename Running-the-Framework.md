# Running a game

The `main` method in the `core.Game.java` class allows for running any game registered in the framework (i.e. those available in the `games.GameType.java` enum). 

**1. Choose game to play**

Set the `gameToPlay` variable to the game you wish to play: `GameType gameToPlay = ColtExpress;`

**2. Running with visuals?**

Set the `visuals` variable to true if you wish to play with a GUI, or false otherwise (false by default if no GUI is implemented for the chosen game): `boolean visuals = false;`

**3. Setting the random seed for the game**

Set the `seed` variable to the specific seed you wish to run the game with (or leave to `System.currentTimeMillis()` for a new random value): `long seed = System.currentTimeMillis();`

**4. Choose players for the game**

Add to the players array instances of the agents you wish to run the game with. **`HumanConsolePlayer`** can be used to play as a human interacting with the game via the console. **`HumanGUIPlayer`** can be used to play as a human interacting with the game via the GUI (if implemented).

```
        ArrayList<AbstractPlayer> players = new ArrayList<>();
        players.add(new RandomPlayer(new Random()));
        players.add(new RandomPlayer(new Random()));
        players.add(new RandomPlayer(new Random()));
        players.add(new OSLA());
```

**5. Run!**

Run the `Game.java` class.


# Running multiple games

To do.

Games within a specific category can be obtained by using the `GameType.Category.getAllGames()` method, e.g. `GameType.Category.Strategy.getAllGames()` would return a list of all games in the "Strategy" category.

Games using a specific mechanic can be obtained by using the `GameType.Mechanic.getAllGames()` method, e.g. `GameType.Mechanic.Cooperative.getAllGames()` would return a list of all cooperative games.

# Running tournaments

To do, use any classes available in the `evaluation` package.