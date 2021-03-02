
It is vital to ensure that when an Agent is making a decision it is not able to access any information in the full game state which is invisible to it. This is especially true when running a competition, but also applies when comparing, say, different AI techniques to deal with imperfect information games.

The crucial method to do this that needs to be implemented carefully for any new game is:
```java
@Override
public AbstractGameState _copy(int playerID) {...}
```

This is called by `Game` to get the current game state from the perspective of the agent before it calls the `getAction(AbstractGameState state, List<AbstractAction> availableActions)` method on the AI (or Human GUI) agent.

The convention TAG uses is that the following points are true for any Game State (GS) that is fed to an Agent:
* Any information the player knows is accurate
* Any information the player does not know is randomised across all possible values (possible from the point of view of the player)
* Information is clearly marked as to whether the player knows it accurately or not

This means that the GS an Agent receives is a single 'determinisation' of the true state. It is important to realise that this means that the agent can freely look at the contents of the hidden hand of cards (for example) of another player, but cannot rely on this data being at all accurate.

The third point in the list above is then controlled by the `VisibilityMode` of the Component, which is one of `VISIBLE_TO_ALL, HIDDEN_TO_ALL, VISIBLE_TO_OWNER, FIRST_VISIBLE_TO_ALL, LAST_VISIBLE_TO_ALL`. 
(Well, actually this is only true for Components that implement the `IComponentContainer` interface. If this interface is not implemented, then the default assumption is that the Component is fully visible to all players.)
Beyond this the `PartialObservableDeck` Component provides a much richer interface to define visibility of each individual item in the Deck to each individual player (and a Deck does not need to contain Cards, you can have a Deck of Loot tokens, or a Deck of Dice if you want/need to) - for this reason `PartialObservableDeck` has a `VisibilityMode` of `MIXED_VISIBIILITY`.

 
