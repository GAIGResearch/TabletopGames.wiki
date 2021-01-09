
# Performance
We want games to run fast. This is true whether using statistical forward planning techniques such as MCTS, or Reinforcement Learning (once we get around to implementing a clear interface for this). The ForwardModel.next() and GameState.copy() methods are called multiple times, and should not be too slow. However, the usual software engineering adage of write a good solution first, and only optimise for performance when you have a problem, still holds.

To quote Donald Knuth
> We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil.

As a guide to times for the next and copy methods, compare the games outlined below (an exhaustive list as of January 2021):

|Game|Copy (ms)|Next(ms)|
|---|---|---|
| | |

These are example stats from a rather old desktop computer, but give rough order of magnitudes. They are averages calculated with Random agent play using GameReport.

## Using lambdas, method references and streams



# AbstractAction hashcodes