The framework has some automatic optimisation facilities built in (and there are plans to add more at some point in the future). To use these facilities there are two core components to understand, and one optional component:
* TunableParameters
* ParameterSearch
* A JSON search space definition [the optional part]

### TunableParameters
A set of parameters to be optimised must implement the ```ITunableParameters``` interface. To make this as easy as possible, the following implementation hierarchy is useful:

* `ITunableParameters` The main interface.
    * `TunableParameters`  This is an abstract class.
        * `PlayerParameters` This is an abstract class that includes parameters settings around computational budgets for players - whether this is by ForwardModel calls, wall-clock time or number of iterations. Two example concrete sub-classes of this are:
            * `MCTSParameters` for Monte Carlo Tree Search (`MCTSPlayer`)
            * `RMHCParameters` for Random Mutation Hill Climbing (`RMHCPlayer`)
        * `TicTacToeParameters` is an example of a Game Parameters class that supports `ITunableParameters`.

For the detail of the interface methods have a look at the code; the emphasis of this page is to explain how to quickly add new tunable parameters to an AI agent, and to then tune it for a specific game or environment.

