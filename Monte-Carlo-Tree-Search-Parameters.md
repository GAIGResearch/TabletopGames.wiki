`MCTSParams` currently supports the following variants of MCTS (as of November 2020):

* UCB exploration constant, [K](#k)
* The maximum length of each rollout [rolloutLength](#rolloutlength)
* The maximum depth to grow the tree [maxTreeDepth](#maxtreedepth)
* Open or Closed Loop variants, [openLoop](#openloop)
* Information Set MCTS, [redeterminise](#redeterminise)
* The final action selection policy, [selectionPolicy](#selectionpolicy)
* The tree policy to use, [treePolicy](#treepolicy)
* The policy that other players should use in the tree [opponentTreePolicy](#opponenttreepolicy)
* The exploration constant to use for EXP3 and RegretMatchin tree policies, [exploreEpsilon](#exploreepsilon)

### K
The weighting to give the the exploration term in the UCB equation. This should be scaled to the game score - if the result of a game is 1 for a win, and 0 or -1 for a draw then a value of about 1.0 or sqrt(2) is the standard choice.

### rolloutLength
The maximum number of actions to take during the rollout phase of MCTS, i.e. once we leave the tree.

### maxTreeDepth
The maximum depth to grow the tree. If an MCTS iteration reaches this depth, then it will not expand any nodes beyond this level, and will move to the rollout phase.

### openLoop
If set to `true` then Open Loop MCTS is used. In this case the set of actions taken from the root defines the current state from the perspective of MCTS, but allows for the underlying state to be different due, for example, to a stochastic environment or actions of other players that are not tracked in the tree.
On every iteration of MCTS the forward model is applied to the game state to advance it from the root through the tree. 

If set to `false` then Closed Loop MCTS is used. This assumes that the environment is deterministic, and that the same sequence of actions will always lead to exactly the same underlying state (as might be true in Chess, Go, or TicTacToe). Hence the forward model is *not* applied as we descend the tree. When a node is expanded, the state stored on its parent node is copied, and the forward model applied once to generate the new state for the expanded node, which is then stored. This approach significantly reduces the number of forward model calls made compared to Open Loop - but will generally perform less well despite more iterations if the game is stochastic.

The rollout phase is the same for both forms, with the forward model applied for each rollout step.

[Transposition Table forms of MCTS are not supported...yet.]

### redeterminise

### selectionPolicy

### treePolicy

### opponentTreePolicy

### exploreEpsilon