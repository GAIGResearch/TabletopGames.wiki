
It is vital to ensure that when an Agent is making a decision it is not able to access any information in the full game state which is invisible to it. This is especially true when running a competition, but also applies when comparing, say, different AI techniques to deal with imperfect information games.

The crucial method to do this that needs to be implemented carefully for any new game is:
```java
@Override
public AbstractGameState _copy(int playerID) {...}
```