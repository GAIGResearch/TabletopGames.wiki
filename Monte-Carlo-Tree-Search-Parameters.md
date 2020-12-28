`MCTSParams` currently supports the following variants of MCTS (as of November 2020):

* UCB exploration constant, [K](#k)
* The maximum length of each rollout [rolloutLength](#rolloutlength)
* The maximum depth to grow the tree [maxTreeDepth](#maxtreedepth)
* Open or Closed Loop variants, [openLoop](#openloop)
* Information Set MCTS, [redeterminise](#redeterminise)
* The final action selection policy, [selectionPolicy](#selectionpolicy)
* The tree policy to use, [treePolicy](#treepolicy)
* The policy that other players should use in the tree [opponentTreePolicy](#opponenttreepolicy)
* The exploration constant to use for EXP3 and RegretMatching tree policies, [exploreEpsilon](#exploreepsilon)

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
If `true` then a simple form of Information Set MCTS is used. At the start of each iteration the root state is 'redeterminised' before the tree phase starts. Redeterminisation shuffles all the unknown information in the state to be a valid full state - or, if you prefer, it samples a full state that is in the current Information Set (i.e. consistent with everything that we can see). 
This is implemented using the `AbstractGameState.copy(playerId)` method, which should shuffle any decks we can't see.
See the reference below for more details.

> Whitehouse, Daniel, Edward J. Powley, and Peter I. Cowling. 2011. ‘Determinization and Information Set Monte Carlo Tree Search for the Card Game Dou Di Zhu’. In 2011 IEEE Conference on Computational Intelligence and Games (CIG’11), 87–94. Seoul, Korea (South): IEEE. [https://doi.org/10.1109/CIG.2011.6031993](https://doi.org/10.1109/CIG.2011.6031993).

If `false` then the same root state is used for all iterations. Note that this will not be the fully correct game state (unless the game is a perfect information one), and will have been redeterminised once by the `copy(playerId)` method. However the same consistent full state will be used for all iterations.

### selectionPolicy
This determines how the final action is selected after MCTS is complete.

`ROBUST` will pick the action from the root node that has been visited most often.

`SIMPLE` will pick the action from the root node that has the highest expected score (ignoring any exploration term).

### treePolicy
This determines how MCTS makes decions as it descends the tree. There are four supported options:

1. **UCB**
The default Upper Confidence Bound for Trees algorithm.: 

    ![formula](https://render.githubusercontent.com/render/math?math=V(a)=\bar{X}_a%2BK\sqrt{\frac{\log(N)}{n_a}})

Where [K](#k) is the exploration constant, N is the total number of iterations through the node, and n<sub>a</sub> is the number of times action *a* has been picked from this node. X(*a*) is the mean value of taking the action *a* from the node.

2. **AlphaGo**
Uses a slight tweak on the UCB formula as used by AlphaGo: 

    ![formula](https://render.githubusercontent.com/render/math?math=V(a)=\bar{X}_a%2BK\sqrt{\frac{N}{1%2Bn_a}})

3. **EXP3**
Uses the EXP3 bandit algorithm. This constructs a SoftMax distribution over all possible actions using:

    ![formula](https://render.githubusercontent.com/render/math?math=V(a)=\frac{e^{-\bar{X}_a}}{Z})

Where Z is the required normalisation constant.

4. **RegretMatching**
Uses Regret Matching as the bandit algorithm. For details on this (plus the EXP3 algorithm) see:

>Lisy, Viliam. 2014. ‘Alternative Selection Functions for Information Set Monte Carlo Tree Search’. Acta Polytechnica 54 (5): 333–340. [https://dspace.cvut.cz/handle/10467/67160](https://dspace.cvut.cz/handle/10467/67160)

### opponentTreePolicy
This has three possible values
1. **Paranoid**
This assumes that all other players are acting to minimise our score (so with two players this is Minimax). At opponent nodes in the tree decisions are made using the negative game score.

2. **SelfOnly**
This ignores other players completely, and only constructs the MCTS tree using our actions. Hence on each node transition there are implied, but unrecorded, opponent actions taken using the specified opponent mode. (As of November 2020, the only supported opponent model is `RandomPlayer`.)
This has the advantage of exploring much deeper forward in the game for a given budget, especially if the branching factor of opponent actions is high. 
The downside comes in not being able to account for opponent actions that could interfere with the detailed forward plan being constructed.

3. **MaxN**
This maintains a vector of rewards/node values during back-propagation so that each node records the value of a decision to each player independently. Hence a decision at a node is made just using the value to the deciding player. This is a much less conservative, and potentially more realistic, approach than Paranoid. (Especially in non-zero sum games, or with 3+ players).

### exploreEpsilon
This is only used for EXP3 and RegretMatching [Tree Policies](#treePolicy). 
It is used to define an &epsilon;-greedy exploration policy. I.e. with probability of exploreEpsilon a random decision will be taken at each node instead of using the EXP3 or Regret Matching formulae.

## Computational Budget
MCTS (and RMHC) support three types of computational budget, with the following parameters:

#### budgetType

* `BUDGET_TIME` means we have N milliseconds of elapsed wall time to make each decision.
* `BUDGET_FM_CALLS` means we have N forward model calls to make each decision.
* `BUDGET_ITERATIONS` means we have N iterations of MCTS to make each decision.

The former two are the most common for comparison of different algorithms. For cross-game comparison it may be better to use a forward model budget as different games can have widely varying forward model efficiencies.

#### timeBudget
Used only if budgetType is `BUDGET_TIME`.
#### fmCallsBudget
Used only if budgetType is `BUDGET_FM_CALLS`.
#### iterationsBudget
Used only if budgetType is `BUDGET_ITERATIONS`.

#### breakMS
Given a `timeBudget`, this will break off processing this number of milliseconds before the timer actually elapses. This is to cater for games that Disqualify an entrant if they take longer than the budgeted time to make a decision. If this is not implemented, then just set this to zero.
