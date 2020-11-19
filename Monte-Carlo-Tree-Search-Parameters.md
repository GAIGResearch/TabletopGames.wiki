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

### rolloutLength

### maxTreeDepth

### openLoop

### redeterminise

### selectionPolicy

### treePolicy

### opponentTreePolicy

### exploreEpsilon